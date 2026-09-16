# Seguridad

## Anti-suplantación y políticas (Protección)

![Anti-suplantación y políticas](images/panel-politicas.png)

- **Anti-spoofing de dominio propio** (siempre activo): rechaza correo que dice venir de los dominios propios pero llega desde fuera sin SPF/DKIM/DMARC válidos.
- **Verificación en dos pasos obligatoria** para los usuarios del webmail, con fecha límite opcional: hasta esa fecha solo se avisa; después no se puede usar el correo sin activarla.
- **Impersonar buzones exige segundo factor**: si está activado, un superadministrador solo puede abrir el buzón de otra persona habiendo entrado al panel con TOTP. Desactivarlo es una decisión de la dirección; la auditoría registra cada impersonación igual. Se aplica al guardar, sin reiniciar (`security_config.impersonar_admin_exige_totp`).
- **Anti-impersonación por nombre visible**: pone en cuarentena correos de dominios ajenos cuyo nombre visible imita la marca («Dirección Maquita» desde un gmail). Los términos protegidos se editan ahí.
- **Bloqueo de tarjetas**: rechaza correo a destinatarios externos con números de tarjeta válidos (Luhn).
- Guardar exige superadmin. Estas políticas no escriben en la auditoría del panel.

## Segundo factor de los administradores del panel
Menú de usuario → **Mi cuenta → Verificación en dos pasos**: contraseña, escanear el QR con Google/Microsoft Authenticator, código de 6 dígitos. Tras activarlo hay que **cerrar sesión y volver a entrar**. Tras 5 intentos fallidos el panel bloquea la cuenta 15 minutos (`maquita-mailadm admin unlock <usuario>`).

## Protección de salida (Destinatarios → Protección de salida)

![Protección de salida](images/panel-proteccion-salida.png)

Límite de envío por usuario (ráfaga y por minuto) con lista blanca; detección automática de envío masivo anómalo (ventana 1–120 min, umbral 3–5000 destinatarios, acción `lock` o `alert`); **Bloquear** contiene una cuenta (bloquea el envío, cierra sesión y vacía su cola) y **Desbloquear** la libera. Guardar y contener exigen superadmin. Por consola: `maquita-contener lock|unlock|status <correo>`. Las listas de exentos deben mantenerse al mínimo.

## Filtro de correo propio, Rspamd y cuarentena
- El **filtro propio** (`spam-filter-service.py`, content_filter de Postfix) puntúa palabras, listas y heurísticas; al alcanzar el umbral (3 por defecto) marca `X-Maquita-Spam: YES` y Sieve lo lleva a Junk. Los remitentes de dominios de la casa que llegan por un relé interno o autenticados reciben un descuento (no exención): `remitentes_propios.py`, listas en `/etc/maquita-mail/dominios-propios.txt` y `reles-confianza.txt`. La regla de «muchos enlaces» sola no alcanza el umbral.
- **Filtro Avanzado** (Protección): umbral (1–15), peso de macros (0–6), peso de la neurona (0–5), extensiones extra, familias de adjuntos peligrosos y **depuración** de correos con adjuntos dañinos de los últimos N días (simular con admin; borrar solo superadmin).
- **Cuarentena** (Flujo de correo): historial de Rspamd (IP, remitente, asunto, puntaje, acción) y carpeta de spam por usuario; **Liberar** mueve el correo a INBOX y añade al remitente a la lista blanca de Rspamd.

![Cuarentena](images/panel-cuarentena.png)

## Otras capas de protección (resumen)
- **DLP**: detecta cédula, RUC, tarjeta, IBAN, cuenta y palabras clave en el correo saliente; acción `warn`, `block` o `audit` por tipo; aplicación también en el servidor SMTP (`milter_enforce`) para Outlook y móvil; dominios de confianza y remitentes exentos.
- **Correo cifrado**: mensajes que el destinatario abre por enlace con clave; caducidad (0–365 días) y vistas máximas; revocar desde el panel.
- **Protección de enlaces**: reescritura y análisis de enlaces al hacer clic; lista negra por dominio, URL o palabra.
- **ZAP**: retira a cuarentena correos maliciosos ya entregados (ventana 1–720 h); no borra, mueve.
- **Análisis de adjuntos**: motor ClamAV + tipo real + oletools + YARA; arranca apagado y en simulación. Sus acciones exigen el rol `admin` literal.
- **Panel de amenazas**, **AIR** (investigación y contención), **Inicios de sesión riesgosos** (marcar como bloqueado desactiva el buzón), **Acceso condicional** (condición → bloquear, exigir 2FA o alertar), **Simulación de phishing**.

## Fail2ban y accesos
- **Servicios → Fail2ban**: ver si una IP está baneada, banear o desbanear (valida la IP y el jail). Por consola: `maquita-mailadm fail2ban status` / `fail2ban unban <ip>`.
- **Accesos externos**: alerta si no hay accesos IMAP/POP externos en 24 h (suele indicar puertos, certificado o contraseñas de aplicación).

## Auditoría
**Administración → Auditoría** (y Auditoría avanzada, con filtros, facetas y exportación): quién, qué, cuándo y desde qué IP. Rojo = destructivo, verde = creación, azul = inicio de sesión. Excepciones documentadas: Personalización, Políticas de seguridad, el borrado de plantillas de firma y Buzones compartidos (estos van a `admin_audit_log`) no aparecen en esta pantalla.

![Auditoría](images/panel-auditoria.png)
