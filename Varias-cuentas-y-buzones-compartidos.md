# Varias cuentas en una sesión y buzones compartidos

Caso típico: una misma persona administra `direccion@` y `presidencia@`, o un equipo atiende `ventas@`. No hace falta abrir otro navegador ni conocer la otra contraseña.

## 1. Asignar la cuenta (panel → Herramientas → Buzones compartidos)

![Buzones compartidos](images/panel-buzones-compartidos.png)

**Otorgar acceso**: buzón (la cuenta a compartir), delegado (la persona), nivel y carpetas.

| Nivel | Derechos IMAP que aplica | En el webmail de la persona |
|---|---|---|
| `read` | lookup, read | **Ve** la cuenta como carpetas adicionales en su barra lateral (solo lectura). |
| `write` | + write, write-seen, write-deleted, insert | Igual, y además marca y mueve. |
| `full` | + expunge, create, delete | **Cambia a esa cuenta** por completo y **envía como ella**. |
| `send-as` | lookup, read | Cambia a esa cuenta y envía como ella. |

Por debajo el panel aplica ACL de Dovecot (`doveadm acl set`) y escribe en `mail_delegation` (`can_send_as` = nivel `full` o `send-as`), que es la tabla que consulta el webmail. **Revocar** quita ambas cosas al instante. Estas acciones se registran en `admin_audit_log` (no aparecen en la pantalla Auditoría).

## 2. Cómo lo ve la persona en el webmail

### Cambio de cuenta, como en Outlook (niveles `full` y `send-as`)

![Selector de cuentas](images/webmail-cuenta-cambiada.png)

Arriba de la barra lateral aparece la sección **Cuentas**: la cuenta principal (con la que entró) y las asignadas, cada una con su color. Al elegir otra:
- el servidor abre una **sesión completa** de esa cuenta (con el usuario maestro de Dovecot, el mismo mecanismo de la impersonación; la clave maestra nunca sale del servidor) y la página se recarga;
- **todo** pasa a ser de esa cuenta: correo, calendario, contactos, archivos, firmas;
- la cuenta activa va marcada con su color y una franja arriba;
- se vuelve a la principal desde la misma lista, sin contraseña, mientras la sesión principal siga viva (si venció, pide entrar de nuevo);
- cada cambio queda en `audit_log` (`cambio_cuenta`, quién, desde y hacia). Una cuenta no asignada o la de un superadministrador se rechaza.

### Cuentas en línea (niveles `read` y `write`)

![Cuenta de solo lectura en la barra lateral](images/webmail-cuenta-solo-lectura.png)

Debajo de «Carpetas» aparece una sección por cuenta con sus carpetas y no leídos; al elegir una carpeta, la bandeja muestra esa cuenta sin cambiar de sesión.

### Enviar desde otra cuenta

![Selector De en el redactor](images/webmail-redactor-de.png)

En el redactor, si la persona tiene más de una cuenta con permiso de envío, aparece la fila **De**. Al redactar o responder desde una carpeta de otra cuenta, sale por defecto desde esa cuenta. La copia queda en los **Enviados** de la cuenta elegida. Postfix aplica la misma regla (`smtpd_sender_login_maps` incluye `mail_delegation.can_send_as`), así que lo que el webmail permite es lo que el servidor acepta.

## 3. Límites conocidos
- No se puede mover un correo de una cuenta asignada a una carpeta de la propia: son buzones distintos. Se reenvía.
- Los borradores se guardan en los Borradores de la cuenta activa.

## Por qué no se usa el namespace `shared` de Dovecot
Con separador «.» (Maildir++) y dominios con puntos, Dovecot 2.4 corta el dueño en el primer punto y no lista nada; cambiar el separador afectaría a todos los buzones, clientes y reglas Sieve. Por eso las cuentas asignadas se abren con el usuario maestro (`backend/app/mail/services/cuentas_delegadas.py`, `backend/app/auth/cambio_cuenta.py`).
