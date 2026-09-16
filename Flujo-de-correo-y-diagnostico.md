# Flujo de correo y diagnóstico

## «No me llegó / no le llegó»

![Rastreo de mensajes](images/panel-rastreo.png)

1. **Rastreo de mensajes**: escriba el correo (remitente o destinatario), el Queue ID o el Message-ID. Estados: *Enviado* (entregado al destino), *Rebotado* (devuelto), *Diferido* (reintentará), *Rechazado* (bloqueado en la entrada). Muestra los 100 registros más recientes del filtro.
2. Si está *Diferido*: **Colas de correo → Flush** fuerza el reintento. La columna «razón» dice por qué espera (DNS, destino caído, saludo lento).
3. Si está *Rebotado*: **Correos rebotados** elige la cuenta, recupera el original (del propio rebote o de Enviados) y lo reenvía solo a quienes no lo recibieron, una vez corregida la causa. «No recuperable» significa que ni el rebote ni Enviados traen el mensaje (típico de sistemas externos como el ERP).
4. Si llegó a spam: **Cuarentena → Carpeta Spam de usuario → Liberar**. La cabecera `X-Maquita-Spam-Reasons` del correo dice qué regla lo puntuó.
5. Si el usuario lo borró: **Recuperación** lo restaura desde su papelera (Trash, Papelera, Elementos eliminados) a INBOX, uno a uno o en bloque.

## Colas de correo

![Colas](images/panel-colas.png)

- **Flush**: reintento inmediato, de un correo o de toda la cola. Primera opción ante un problema temporal.
- **Hold**: retiene un correo. **Requeue todo**: reencola tras cambiar la configuración de Postfix.
- **Eliminar**: el destinatario nunca lo recibirá. Solo en emergencias. Todo queda auditado (`queue_*`).
- Por consola: `maquita-mailadm queue list|flush|delete-all`.

## «Nuestro correo cae en spam en los destinos»

![Verificación DNS](images/panel-dns.png)

**Verificación DNS**: nota A–F del dominio (MX 25, SPF 20, DKIM 20, DMARC 20, PTR 10, autoconfig 5 puntos) y detalle de cada registro con los que faltan. Comprueba los selectores DKIM habituales y avisa si escribió el nombre del servidor en vez del dominio. Ver `docs/CONFIGURAR-DNS.md` y `docs/ENTREGABILIDAD.md`. El **guardián de entregas** avisa cuando un correo lleva más de 6 h sin salir, antes de que rebote.

## Visor de buzones
Abre cualquier buzón en **solo lectura** (carpetas, cuota, búsqueda por asunto, scroll de 50 en 50) sin marcar nada como leído. Cada mensaje abierto queda en auditoría (`mail_read`); mover o eliminar (a Papelera) también.

## Servicios y estado del sistema

![Servicios](images/panel-servicios.png)

Estado, PID y memoria de cada servicio; **Reiniciar / Detener / Iniciar / Reload / Ver logs** (superadmin). PostgreSQL y nginx no se pueden detener. La pestaña **Configuración** permite editar una lista cerrada de parámetros de Postfix (tamaño máximo, límites, TLS, nombres); pide la contraseña del administrador y hace reload. **Estado del sistema**: CPU, memoria, discos (`/` y `/var/vmail`), jails y conexiones.

## Clientes de escritorio y móvil
Outlook (clásico y nuevo), iPhone/iPad y Android se configuran solos por autodiscover/autoconfig y usan **contraseña de aplicación**. Puertos: 993 IMAPS, 465 SMTPS, 587 STARTTLS. La pestaña **Configurar mi correo** del webmail da los datos y el perfil para iPhone. Ver `docs/CERTIFICADO-Y-AUTOCONFIG.md` y `docs/CLIENTES-ACTIVESYNC.md`.

## Migración desde otro servidor (lecciones)
- Los buzones copiados en dos pasadas quedan con UID fuera de orden: el webmail ordena por fecha en el servidor (`UID SORT`), así que no importa.
- Los nombres visibles, los reenvíos personales y los miembros de grupos del servidor anterior hay que revisarlos tras el corte (Buzones, Reenvíos, Grupos).
- La sincronización incremental no propaga borrados: lo que se borró en el origen entre la copia inicial y el corte puede reaparecer.
