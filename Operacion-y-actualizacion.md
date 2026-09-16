# Operación y actualización

## Desplegar cambios del webmail
Usar **siempre** el script; nunca borrar `www/` a mano:
```
cd /opt/maquita-webmail
bash deploy-webmail.sh                  # build + backup + deploy + reinicio del backend
bash deploy-webmail.sh --solo-frontend  # solo React/HTML/CSS: no reinicia el backend
```
- El backend del webmail corre en dos instancias (`maquita-webmail` en :8000 y `maquita-webmail-respaldo` en :8002, que nginx usa como `backup`). Tras un cambio de backend hay que reiniciar **las dos**, o el respaldo seguirá sirviendo código viejo.
- El **panel** (`admin-panel/`) se compila con `npm run build` en `admin-panel/frontend` (nginx sirve `dist/` directo) y su backend se reinicia con `systemctl restart maquita-admin`.
- Las personas deben recargar con **Ctrl+F5** para tomar la versión nueva del frontend.

## Servicios
Panel → **Administración → Servicios**: estado, reiniciar, detener, reload, logs, Fail2ban y configuración. Por consola: `systemctl status postfix dovecot rspamd maquita-webmail maquita-webmail-respaldo maquita-admin`.

![Estado del sistema](images/panel-estado.png)

## Actualizar a una nueva versión
`UPGRADING.md` tiene los pasos de cada versión. En general:
```
git pull
bash deploy-webmail.sh
cd backend && venv/bin/pip install -r requirements.txt && cd ..
psql -U mailserver -d maildb -f migrations/<archivo>.sql   # las migraciones son idempotentes
systemctl restart maquita-webmail maquita-webmail-respaldo maquita-admin
```

## Migraciones que hay que aplicar a mano en cada instalación
- `migrations/2026-09-14-portales-por-empresa.sql` y `GRANT SELECT, INSERT, UPDATE, DELETE ON portal_empresa, branding_empresa TO <usuario de la aplicación>;`
- `migrations/2026-09-15-impersonar-exige-totp.sql`.

## Respaldos y restauración
`docs/BACKUP-RESTAURACION.md`: base `maildb`, buzones en `/var/vmail`, configuración de Postfix/Dovecot/Rspamd, `/etc/maquita-mail/` y `uploads/`.

## Qué vigilar
`OPERACION.md` describe la superficie expuesta, las alertas (guardián de entregas, accesos externos, vigilante de malware) y qué hacer cuando avisan.

## Límites de peticiones
nginx limita la API a 3000 peticiones/min por equipo (ráfaga 200). El webmail está afinado para no superarlo (tandas del scroll, etiquetas incrementales, descarga sin conexión pausada); si aparecen errores **429** en la consola del navegador, cerrar pestañas antiguas del webmail, esperar un minuto y recargar.

## Cosas que conviene saber del código
- Tres pantallas del panel no usan el backend del panel: **Accesos externos** y **Cuentas sin clave válida** llaman a `/api/admin/*` del webmail; **Protección de salida** llama al helper `/usr/local/sbin/maquita-outbound`.
- El panel corre como el usuario `maquita-admin` y ejecuta `systemctl`, `doveadm`, `postconf`, `postqueue`, `postsuper`, `fail2ban-client`, `nginx` y `sendmail` a través de `sudo -n /usr/local/sbin/maquita-sudo`.
- El webmail incluye además un panel de administración embebido (`frontend/src/components/admin/`), distinto del panel del puerto 8443.


## Búsqueda de texto completo (FTS Xapian) y buzón virtual «Todo el correo» (16/09/2026)

- **Buzón virtual** `Virtual.Todo` (`dovecot-config/96-virtual.conf` del repo → `/etc/dovecot/conf.d/`, más `/etc/dovecot/virtual/Todo/dovecot-virtual` con `*`, `-Virtual.*`, `all`): reúne todas las carpetas de la persona sin listarse. El webmail lo usa cuando la barra está en «Todas las carpetas». Requiere `mailbox_list_index = no` en ese espacio de nombres (su `mail_path` está en `/etc`, de solo lectura).
- **FTS Xapian** (`/etc/dovecot/conf.d/97-fts-xapian.conf`, paquete `dovecot-fts-xapian`): sin índice, buscar por remitente o asunto en un buzón de 120 000 mensajes tarda 39 s; con índice, milisegundos. `fts_autoindex = yes` indexa cada correo nuevo o importado; `fts_search_add_missing = body-search-only`; `service indexer-worker { process_limit = 2 }`. En Dovecot 2.4 no existen `fts_enforced` ni `process_limit = 0`.
- **Indexación inicial** solo de noche: `/usr/local/sbin/fts-indexar-todos.sh` (un buzón a la vez, `nice`/`ionice`, `doveadm fts rescan` + `doveadm index`), controlado por `/usr/local/sbin/fts-indexar-control.sh iniciar|parar|estado` y `/etc/cron.d/fts-indexar-noche` (19:00 → 06:30). Pasada semanal `doveadm index -A '*'` (domingos 02:00) y compactación diaria `doveadm fts optimize -A` (03:15). **Nunca indexar en horario laboral**: con dos trabajadores la carga subió a 15 y el Almacén respondió 504.
- **Al migrar un buzón** (por ejemplo desde Zimbra): `doveadm index -u <cuenta> '*'` antes de entregarlo, para que la primera búsqueda ya sea instantánea.
- **Dictado por voz**: modo `whisperlive` en :8443 → Dictado; nginx publica `/whisperlive/` (con sesión) hacia WhisperLive en la VM de IA (puerto 9090, Tesla P40, modelo `small`).
