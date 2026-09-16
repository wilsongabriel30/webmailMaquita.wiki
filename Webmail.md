# El webmail visto por la persona usuaria

`https://mail.<dominio>/webmail/` (código en `frontend/` y `backend/`). Lo que conviene saber para dar soporte.

![Bandeja de entrada](images/webmail-bandeja.png)

## Barra lateral
- **Cuentas** (solo si hay más de una): cambio de cuenta completo; ver [Varias cuentas](Varias-cuentas-y-buzones-compartidos).
- **Favoritos** y **Carpetas** con no leídos. Clic derecho: crear subcarpeta, renombrar, mover, marcar todo como leído, vaciar, eliminar. Se pueden arrastrar correos a una carpeta.
- Cuentas asignadas de solo lectura, con sus carpetas.
- **Mi actividad**: totales, hoy y semana, almacenamiento, principales remitentes.

## Lista de mensajes
- Pestañas **Prioritarios / Otros** (solo en Bandeja de entrada): *Otros* muestra los de prioridad baja según la clasificación automática.
- Filtros **Todos / No leídos / Marcados**: se resuelven en el servidor (IMAP SEARCH).
- **Scroll infinito**: se cargan tandas de 50 hasta el último correo, ordenados por fecha en el servidor.
- Selección múltiple: eliminar, archivar, marcar leídos, mover a correo no deseado.

### Búsqueda
La caja «Buscar en el correo» acepta texto libre y operadores (`backend/app/mail/search_advanced.py`), en inglés o en español:

| Operador | Ejemplo |
|---|---|
| `de:` / `from:` · `para:` / `to:` · `copia:` / `cc:` | `de:direccion@maquita.com.ec` |
| `asunto:` / `subject:` · `cuerpo:` / `contenido:` / `body:` | `asunto:factura` |
| `tiene:adjunto` / `has:attachment` | `tiene:adjunto asunto:contrato` |
| `antes:` / `before:` · `despues:` / `after:` · `entre:` | `despues:2026-08-01` — atajos `hoy`, `ayer`, `semana`, `mes`, `trimestre`, `año` |
| `es:noleido` · `es:marcado` · `is:read` | `es:noleido de:banco` |
| `mayor:` / `larger:` · `menor:` / `smaller:` | `mayor:5M` |
| `etiqueta:` / `label:` · `dominio:` · `de-dominio:` | `de-dominio:gob.ec` |
| `"frase exacta"` | `"orden de compra"` |

Por omisión se busca en cabeceras (rápido); la casilla **buscar en el contenido** entra en el texto de los mensajes (más lento). Hay una **búsqueda avanzada guiada** para no memorizar operadores.

## Redactor

![Redactor](images/webmail-redactor-de.png)

- **De**: aparece si la persona tiene más de una cuenta con permiso de envío.
- **Adjuntos**: límite de 25 MB por correo (configurable); los archivos grandes se pueden enviar como enlace del **Almacén**, y se pueden adjuntar archivos ya guardados en el Almacén.
- **Firma** automática, **importancia**, **sensibilidad**, **Cifrar** (correo cifrado por enlace, si está habilitado), **Programar envío**, **Dictar** por voz, **asistente de IA** (asunto y redacción), plantillas y formato enriquecido.
- **DLP** antes de enviar: si el correo lleva datos sensibles, avisa o bloquea según la política; si está permitido, pide un motivo para enviarlo igual.
- El envío lo valida también el servidor: nadie puede enviar «como» una dirección que no sea suya, un alias suyo, una identidad suya o una cuenta asignada con envío.

## Configuración (rueda arriba a la derecha)

![Configuración](images/webmail-configuracion.png)

| Pestaña | Para qué |
|---|---|
| General | Preferencias de lectura y carpetas. |
| Firmas | Varias firmas, una predeterminada; «cargar plantilla corporativa». |
| Identidades | Otras direcciones propias (alias) con nombre y firma. |
| Respuesta automática | Fuera de oficina con fechas. |
| Reglas de correo | Filtros Sieve (mover, marcar, reenviar) con previsualización de cuántos correos coinciden. |
| Contraseña | Cambio de contraseña. |
| Seguridad | **Verificación en dos pasos**, **sesiones abiertas** (cerrar una o todas), **contraseñas de aplicación** para Outlook y móviles (se muestran una sola vez). |
| Certificados S/MIME | Firmar y cifrar con certificado propio. |
| Integraciones | Claves de API y webhooks. |
| Configurar mi correo | Datos de servidor y perfil para iPhone. |
| Espacio en el equipo | Uso del almacenamiento local del navegador (modo sin conexión). |

## Calendario, contactos, tareas y archivos

| Calendario | Contactos |
|---|---|
| ![Calendario](images/webmail-calendario.png) | ![Contactos](images/webmail-contactos.png) |

- **Calendario**: vistas mes, semana, día y agenda; invitaciones, asistente de programación, reuniones con el chat.
- **Contactos**: libreta personal, categorías, listas, importación/exportación CSV y vCard, sincronización CardDAV, **directorio de la organización** (GAL) con los nombres de los buzones.
- **Tareas**: listas personales y **asignación de tareas entre personas** (tablero Kanban, convertir un correo en tarea, seguimiento).
- **Archivos (Almacén)**: nube integrada con vista previa y edición Office en línea (OnlyOffice); «Correos grandes» para liberar espacio.
- **Chat** flotante, si está habilitado en el panel.
- Funciona **sin conexión**: guarda el correo reciente en el navegador y encola los envíos.

> Para las personas usuarias existe la guía completa [Manual de usuario del webmail](Manual-de-usuario).
