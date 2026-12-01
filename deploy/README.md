# Despliegue en el NAS

`docker-compose.yml` y `.env` en `/volume1/docker/energia-monitor`. Cambiar el
`.env` exige `docker compose up -d` (un `restart` no relee las variables).

## Formulario de batería (servicio `formulario`)

Página HTTPS para el móvil: https://rdv-nas.tail1aac93.ts.net:8421/

- **Solo dentro del tailnet; nunca detrás de Tailscale Funnel.** No tiene
  usuario ni contraseña: cualquiera que llegue al puerto puede anotar lecturas.
  El puerto se publica solo en la IP del NAS en el tailnet (`FORMULARIO_BIND`)
  y conviene limitarlo con una ACL (abajo).
- Solo responde a `FORMULARIO_HOST` (otro `Host`: 421) y solo acepta POST del
  mismo origen. La página no consulta el cargador.
- Rol de PostgreSQL `formulario_rw`; su contraseña (`FORMULARIO_DB_PASSWORD`)
  la fija el colector al arrancar.

Variables de `.env` (obligatorias para `docker compose up`):

```sh
FORMULARIO_DB_PASSWORD=...
FORMULARIO_BIND=100.102.118.77
FORMULARIO_HOST=rdv-nas.tail1aac93.ts.net:8421
FORMULARIO_GRAFANA_URL=          # opcional
```

### Certificado: primera copia

El contenedor lee `server.crt` y `server.key` de
`/volume1/docker/energia-monitor/certs` (montado en solo lectura en `/certs`) y
corre como el usuario `app` de la imagen, UID/GID **10001**. El directorio está
en `.gitignore`.

Primera vez, como root en el NAS. Como en `renew-ts-cert.sh`, `tailscale cert`
escribe el certificado vigente en un directorio temporal y de ahí se instala con
su dueño y sus permisos:

```sh
cd /volume1/docker/energia-monitor
mkdir -p certs
T=$(mktemp -d)
/var/packages/Tailscale/target/bin/tailscale cert --cert-file $T/c.crt --key-file $T/c.key rdv-nas.tail1aac93.ts.net
install -m 0444 -o 10001 -g 10001 $T/c.crt certs/server.crt
install -m 0400 -o 10001 -g 10001 $T/c.key certs/server.key
rm -rf $T
chown 10001:10001 certs && chmod 0750 certs
```

La clave solo la puede leer el UID 10001. Si el servicio no la puede leer, no
arranca (`formulario sin arrancar: no se puede cargar ...` en
`docker compose logs formulario`).

### Renovación

tailscaled renueva el certificado por su cuenta. `/volume1/scripts/renew-ts-cert.sh`,
que está fuera del repositorio y se lanza desde el Programador de tareas de DSM, lo
propaga a cada servicio. Para este, con:

```sh
deploy_ct /volume1/docker/energia-monitor/certs energia-formulario
```

Esa línea no estuvo en el script hasta el 30/11/2026: antes de esa fecha, el
certificado del formulario no se renovaba solo. `deploy_ct` copia los ficheros si el
certificado ha cambiado, conservando el dueño y los permisos de los que ya hay, y
reinicia el contenedor. Al final, el script comprueba que el contenedor sirve el
certificado desplegado. Lo hace por su IP de la red de Docker y el puerto 8443, porque
desde el propio NAS el 8421 publicado en la IP del tailnet no responde. El script está
versionado en el repo `homelab/nas-scripts`.

`energia-formulario` es el `container_name` fijo del servicio. El servidor
recarga el certificado en cuanto cambian los ficheros (no hace falta reiniciar;
si `deploy_ct` reinicia el contenedor, también vale). La copia debe conservar el
dueño 10001 y los permisos de arriba: si el certificado nuevo no se puede leer,
el servidor sigue con el anterior y lo deja en el log.

Comprobación tras renovar:

```sh
docker compose exec formulario python -m energia_monitor formulario salud
docker inspect --format '{{.State.Health.Status}}' energia-formulario
```

### Healthcheck

`formulario salud` pide `https://127.0.0.1:8443/salud` validando el certificado
con el nombre del tailnet y las CA del sistema. El servicio queda **no sano**
si el certificado está caducado, es de otro nombre o falta (en este caso el
servidor no arranca), si la base de datos no responde o si falta la migración
que espera la imagen. `/salud` no comprueba el `Host` y devuelve JSON con la
versión, la migración, la antigüedad de la última muestra y el último recálculo.

### Arranque del NAS: Docker antes que Tailscale

El puerto se publica en la IP del tailnet. Si al arrancar el NAS Docker levanta
el contenedor antes de que exista la interfaz `tailscale0`, la publicación falla
(«cannot assign requested address») y Docker **no lo reintenta**. Dos remedios
(basta uno):

1. **Tarea de arranque de DSM** (Panel de control → Programador de tareas →
   Crear → Tarea activada → Script definido por el usuario; evento: arranque;
   usuario: root):

   ```sh
   #!/bin/sh
   # Espera a que Tailscale tenga su IP y levanta el stack.
   for i in $(seq 1 60); do
       ip -4 addr show tailscale0 2>/dev/null | grep -q '100.102.118.77' && break
       sleep 5
   done
   cd /volume1/docker/energia-monitor && docker compose up -d
   ```

2. **Permitir enlazar una IP que aún no existe** (misma tarea de arranque, antes
   de que arranque Docker si es posible):

   ```sh
   sysctl -w net.ipv4.ip_nonlocal_bind=1
   ```

   Afecta a todo el NAS; las actualizaciones de DSM pueden no conservar
   `/etc/sysctl.conf`, por eso va en la tarea de arranque.

Tras reiniciar el NAS: `docker compose ps formulario` debe mostrar `healthy`.

### Limitar el puerto 8421 a tus dispositivos (ACL de Tailscale)

En la consola de administración de Tailscale (Access controls), la política
(HuJSON) decide qué dispositivos llegan a qué puertos. Las ACL son una lista de
permisos: si la política aún tiene la regla por defecto que lo permite todo
(`"src": ["*"], "dst": ["*:*"]`), hay que sustituirla, porque si no el resto de
reglas no limita nada. Ejemplo, con tu usuario del tailnet en lugar de
`tu-usuario@ejemplo.com`:

```jsonc
{
  "hosts": {
    "rdv-nas": "100.102.118.77",
  },
  "acls": [
    // Formulario de batería: solo tus dispositivos.
    {"action": "accept", "src": ["tu-usuario@ejemplo.com"], "dst": ["rdv-nas:8421"]},
    // El resto de lo que ya usas del NAS y de los demás equipos: revísalo antes de
    // quitar la regla por defecto (Gitea en 8418, Grafana, SSH...).
    {"action": "accept", "src": ["tu-usuario@ejemplo.com"], "dst": ["*:*"]},
  ],
  // La consola rechaza la política si estas comprobaciones fallan.
  "tests": [
    {"src": "tu-usuario@ejemplo.com", "accept": ["rdv-nas:8421"]},
    {"src": "otro-usuario@ejemplo.com", "deny": ["rdv-nas:8421"]},
  ],
}
```

Para limitarlo a dispositivos concretos y no a todos los de tu usuario, etiqueta
esos dispositivos (`"tagOwners"` y `tag:mios`) y usa `"src": ["tag:mios"]`.
Comprobación: desde un dispositivo no permitido,
`curl -m 5 https://rdv-nas.tail1aac93.ts.net:8421/salud` no debe conectar. Esta
sección no está verificada en tu tailnet: revisa la política con la vista
previa de la consola antes de guardarla.

## Avisos por correo (vigilancia, paso 3d)

`vigilancia.sh` comprueba cada 15 minutos los avisos marcados con correo en el
catálogo (pantalla Avisos → «Tipos de aviso»; tabla `aviso_tipo`): todos los
ERROR (planificador parado, guardiana ausente o inactiva, ninguna tarea activa,
cargador distinto del plan, cargador no accesible...), escritura fallida, el
plan no cubre una salida y base de datos no accesible. Corre fuera de los
contenedores del servicio, así que avisa también con el muestreo o la base
caídos.

- Solo escribe algo, y termina con 1, cuando cambia algo: un aviso nuevo (en la
  primera pasada), uno resuelto (cuando falta en dos pasadas seguidas) o, una
  vez al día, un ERROR que sigue activo tras 24 h. Si nada cambia, termina con
  0 sin salida.
- El correo lo manda DSM con su SMTP («solo si el script termina de forma
  anómala»): no hay credenciales nuevas. Lleva el aviso, desde cuándo, el
  detalle y el enlace a la pantalla (`https://FORMULARIO_HOST/...`), nada más.
- La lógica está en la imagen (servicio `vigilancia` del compose, con el perfil
  `vigilancia`: `docker compose up` no lo arranca). Usa el rol de solo lectura
  `grafana_ro` (`GRAFANA_DB_PASSWORD` del `.env`, la misma que Grafana).
- El estado va en `vigilancia/vigilancia.json`. Si docker no puede ejecutar la
  vigilancia, el script avisa una vez (`vigilancia/docker-fallo`) y otra cuando
  vuelve a funcionar.

Instalación, como root en el NAS, desde /volume1/docker/energia-monitor:

1. Copiar `deploy/docker-compose.yml` de la versión desplegada (v0.8.0 o
   posterior: trae el servicio `vigilancia`; sin él, «no such service:
   vigilancia») y `deploy/vigilancia.sh` junto a él, y crear el directorio
   del estado, del usuario de la imagen:

   ```sh
   docker compose --profile vigilancia config --services | grep -x vigilancia   # debe imprimirlo
   chmod 755 vigilancia.sh
   mkdir -p vigilancia && chown 10001:10001 vigilancia && chmod 750 vigilancia
   ```

2. Comprobar a mano (con la versión con la migración 0023 ya desplegada):

   ```sh
   sh vigilancia.sh --prueba; echo "código $?"   # mensaje de prueba y código 1
   sh vigilancia.sh; echo "código $?"            # 1 con los avisos activos la primera vez
   sh vigilancia.sh; echo "código $?"            # 0 sin salida
   ```

3. Panel de control → Programador de tareas → Crear → Tarea programada →
   Script definido por el usuario:
   - General: nombre «energia-monitor vigilancia», usuario **root** (docker lo
     exige).
   - Programar: diariamente, cada 15 minutos, de 00:00 a 23:45.
   - Configuración de tareas: marcar «Enviar detalles de ejecución por correo
     electrónico» con tu dirección y «Solo enviar detalles de ejecución cuando
     el script termine de forma anómala». Script:

     ```sh
     sh /volume1/docker/energia-monitor/vigilancia.sh
     ```

   Requiere las notificaciones por correo de DSM configuradas (Panel de control
   → Notificación → Correo electrónico).

4. Probar el correo: cambiar temporalmente el script de la tarea a
   `sh /volume1/docker/energia-monitor/vigilancia.sh --prueba`, «Ejecutar», y
   volver a dejarlo como estaba. Debe llegar el mensaje «Prueba: si te llega
   este correo...».

Si cambias `FORMULARIO_HOST` o `GRAFANA_DB_PASSWORD` en el `.env`, la vigilancia
lo lee en la siguiente pasada (cada `docker compose run` crea el contenedor de
nuevo).

## Actualizar a una versión con migraciones

Probado con v0.6.0 (migración 0020) el 18/11/2026. Desde
/volume1/docker/energia-monitor, con el coche sin cargar (si hay que parar el
muestreo, se pierde lo que cargue mientras):

1. Copia de seguridad con fecha:
   `docker compose exec -T db pg_dump -U energia -d energia -Fc > backups/energia-AAAA-MM-DD-antes-vX.Y.Z.dump`.
2. Comprobar que se lee restaurándola en una base temporal (tarda uno o dos
   minutos: rehace `mv_precio_final`; no interrumpir):
   `docker compose cp backups/<copia>.dump db:/tmp/verif.dump` y
   `docker compose exec db sh -c 'createdb -U energia -T template0 energia_verif && pg_restore -U energia -d energia_verif --no-owner --no-privileges /tmp/verif.dump && psql -U energia -d energia_verif -Atc "SELECT max(version) FROM schema_migrations" && dropdb -U energia energia_verif && rm /tmp/verif.dump && echo VERIFICADO'`.
   Con `-T template0`: si `template1` tuviera la colación desfasada (abajo),
   `createdb` sin él falla.
3. Si `deploy/docker-compose.yml` ha cambiado desde la versión anterior
   (`git diff vA.B.C vX.Y.Z -- deploy/docker-compose.yml`), copiarlo antes
   (v0.8.0 añade el servicio `vigilancia`).
   `COLLECTOR_TAG=vX.Y.Z` en `.env`, `docker compose pull`,
   `docker compose run --rm --no-deps collector python -m energia_monitor migrar`
   y `docker compose up -d`.

## Colación de PostgreSQL al cambiar de imagen

El 14/11/2026 la imagen pasó de `postgres:17` (Debian bookworm, glibc 2.36) a
`postgres:17-trixie` (glibc 2.41), con los datos creados en la anterior.
PostgreSQL avisa con «collation version mismatch»: los índices de texto se
ordenaron con otra versión de glibc. El 18/11/2026 `energia` ya estaba en
2.41 y `amcheck` dio por buenos sus 40 índices B-tree; `postgres` y
`template1` estaban en 2.36 y se corrigieron sin parar servicios:

```sh
docker compose exec db psql -U energia -d energia -c "SELECT datname, datcollversion, pg_database_collation_actual_version(oid) AS actual FROM pg_database WHERE datallowconn"
docker compose exec db psql -U energia -d energia -c "CREATE EXTENSION IF NOT EXISTS amcheck" -c "SELECT count(*) FROM pg_index i JOIN pg_class c ON c.oid = i.indexrelid JOIN pg_am a ON a.oid = c.relam, LATERAL bt_index_check(c.oid, true) WHERE a.amname = 'btree' AND c.relnamespace = 'public'::regnamespace" -c "DROP EXTENSION amcheck"
docker compose exec db psql -U energia -d postgres -c "REINDEX DATABASE postgres" -c "ALTER DATABASE postgres REFRESH COLLATION VERSION"
docker compose exec db psql -U energia -d template1 -c "REINDEX DATABASE template1" -c "ALTER DATABASE template1 REFRESH COLLATION VERSION"
```

Si alguna vez es `energia` la desfasada: parar `collector`, `muestreo` y
`formulario`, `REINDEX DATABASE energia` y `ALTER DATABASE energia REFRESH
COLLATION VERSION` (conectado a `energia`), y `docker compose up -d`. Antes
de cambiar la imagen de PostgreSQL a otra versión de Debian, revisar esto.
