# Buzones y personas

Panel → **Destinatarios → Buzones**. Cada fila es una cuenta real que envía y recibe correo. Arriba hay un buscador por correo o por nombre de la persona.

![Buzones](images/panel-buzones.png)

## Crear un buzón
**+ Nuevo buzón**: correo (`usuario@dominio`), contraseña, **nombre completo** (obligatorio) y cuota en MB (0 = sin límite).
- El dominio debe existir antes: si no, el panel responde «El dominio X no existe. Créelo primero desde Dominios».
- La contraseña se guarda como SHA512-CRYPT (`doveadm pw`) y se crea el alias propio del buzón.
- Por consola: `maquita-mailadm mailbox create <correo> [cuota_GB]`.

## El nombre de la persona
El **nombre visible** (`mailbox.name`) se usa en todo el sistema: panel, directorio de contactos (GAL), grupos de distribución, selector de cuentas y remitente al enviar desde una cuenta asignada. Si un buzón muestra solo la parte local del correo (por ejemplo tras una migración), edítelo y ponga el nombre real: se refleja en todas partes.

## Editar, cuota y estado
- **Editar** cambia nombre, cuota, teléfono y correo alternativo. Al guardar, si la contraseña cambió, el panel la verifica contra Dovecot (`doveadm auth test`) y avisa si no se aplicó.
- **Uso** muestra cuánto ocupa el buzón; la barra se pone amarilla sobre 70 % y roja sobre 90 %.
- **Bloquear** deja el buzón inactivo: no envía ni recibe, pero conserva todo. Es la forma de suspender sin borrar.
- **Eliminar** (solo superadmin) borra el buzón, sus alias y todos sus correos de forma permanente.

## Contraseñas
- **Cambiar contraseña** desde la fila (mínimo 6 caracteres en el panel). El cambio invalida las sesiones del webmail de esa persona.
- Los clientes de escritorio y móvil usan **contraseñas de aplicación** que cada persona genera en el webmail (Configuración → Seguridad); desde fuera del servidor IMAP y SMTP solo aceptan esas. Ver `docs/CONTRASENAS-APLICACION.md`.
- **Herramientas → Cuentas sin clave válida** lista las cuentas sin contraseña, con texto plano o con hash roto; **Resetear clave temporal** genera una clave fuerte, la muestra una sola vez, cierra las sesiones de la persona y le obliga a cambiarla al entrar.

## Cambiar de titular
Cuando una persona sale y otra toma su correo: **Cambiar titular** pide nombre, cargo, teléfono y contraseña del nuevo titular, actualiza la firma personalizada si la hay y, si se marca, avisa a los contactos internos (destinatarios de los últimos 30 días de Enviados más los buzones activos del dominio, máximo 200 avisos). Queda en auditoría con todo el detalle.

## Abrir el buzón de otra persona (impersonación)
**Abrir buzón** entra al webmail de esa cuenta como administrador, sin conocer su contraseña, para soporte, firmas o envíos en su nombre.
- Solo **superadmin**. El panel emite un vale para ese buzón, de 5 minutos y un solo uso; el webmail lo canjea.
- Por omisión exige haber entrado al panel con **segundo factor (TOTP)**. La dirección puede desactivar esa exigencia en **Protección → Anti-suplantación y políticas → «Impersonar buzones exige segundo factor»**; se aplica al guardar.
- Nunca contra un superadministrador del correo. La sesión vence a la hora. Cada impersonación queda en auditoría.

Si alguien administra **varias cuentas de forma habitual**, no use impersonación: asígnele las cuentas. Ver [Varias cuentas en una sesión](Varias-cuentas-y-buzones-compartidos).

## Respuestas automáticas
**Herramientas → Respuestas automáticas**: usuario, asunto, mensaje, fechas de inicio y fin, «responder una vez al día». Genera el script Sieve `vacation` del buzón; Desactivar lo pausa y Eliminar lo borra. Por consola: `maquita-mailadm autoresponder set <correo> "<asunto>" "<mensaje>" [días] [desde] [hasta]`.

![Respuestas automáticas](images/panel-autorespuestas.png)

## Drive de la persona
En la fila del buzón, **Drive** enlaza la cuenta con el Almacén y fija su cuota en GB (requiere el canal con el Almacén configurado en el servidor).
