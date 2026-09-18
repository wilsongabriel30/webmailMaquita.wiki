# Manual de usuario del webmail

Guía para quien usa el correo todos los días. No hace falta instalar nada: todo funciona en el navegador (Chrome, Edge o Firefox actualizados) y con una sola sesión se entra al correo, el calendario, los contactos, las tareas, los archivos y el chat. Las capturas son de pantallas reales con datos de ejemplo.

## 1. Entrar y salir

![Pantalla de entrada](images/webmail-login.png)

1. Abra `https://mail.<dominio>/webmail/` (si su empresa tiene portal propio, `https://mail.<empresa>/webmail/`).
2. Escriba su correo completo y su contraseña, y pulse **Iniciar sesión**.
3. Si tiene activada la **verificación en dos pasos**, se le pedirá el código de 6 dígitos de su aplicación de autenticación; si no tiene el teléfono a mano, use un código de respaldo.
4. La primera vez, o cuando Tecnología le entregue una clave temporal, el sistema le pedirá **crear su propia contraseña**.
5. Para salir: avatar arriba a la derecha → **Cerrar sesión**.

## 2. La pantalla principal

![Bandeja de entrada](images/webmail-bandeja.png)

| Zona | Qué hay |
|---|---|
| Barra de iconos (izquierda) | Correo, Calendario, Contactos, Tareas, Archivos, asistente. |
| Panel lateral | **Cuentas** (si tiene más de una), carpetas con no leídos, cuentas compartidas, «Mi actividad». |
| Barra superior | Búsqueda (tecla `/`), tema claro/oscuro, notificaciones, configuración, ayuda, su estado de presencia y su avatar. |
| Cinta (Inicio, Vista, Ayuda) | Botones estilo Office: Nuevo, Ignorar, Bloquear, Eliminar, Archivar, Informar, Responder, Limpiar, Mover, Reglas, Leído, Clasificar, Marcar, Chincheta, Posponer, Imprimir, Más. |
| Lista y panel de lectura | Pestañas **Prioritarios / Otros**, filtros **Todos / No leídos / Marcados**, y el mensaje abierto a la derecha. |

Cuando llega correo nuevo suena un aviso, aparece una notificación y la pestaña del navegador muestra los pendientes.

## 3. Leer y organizar

![Correo abierto](images/usuario-leer-correo.png)

- **Abrir**: clic en el mensaje. En **Vista** elige dónde leerlo (derecha, abajo, ventana aparte), el modo **conversaciones** (agrupa el hilo), la densidad y las líneas de vista previa. La lista llega en **orden de llegada** y sin agrupar; el botón de la cinta muestra el modo actual («Mensajes» o «Conversaciones»).
- **Tamaño de la interfaz**: en laptops de 1366×768 el webmail arranca al 90 % para que quepa más en pantalla. En **Vista → Zoom** se cambia (80, 90, 100 o 110 %) y la elección se recuerda en ese navegador.
- **Pantallas pequeñas**: al desplazar un correo largo, la cabecera (remitente, destinatarios, botones) se pliega y queda solo el asunto con el remitente y la fecha; el botón con la flecha junto al asunto la despliega o la pliega cuando quieras. Al volver arriba se despliega sola.
- Bajo el remitente: **Descargar .eml**, **Ver origen del mensaje** (lo que pide Tecnología ante un correo sospechoso) e **Imprimir**. El signo **+** junto a una dirección la agrega a sus contactos. Las imágenes remotas vienen bloqueadas por seguridad; **Cargar imágenes** las muestra.
- Abajo: **Responder** (`R`), **Responder a todos**, **Reenviar** (`F`), **Respuesta IA** (tres borradores de respuesta) y **Resumir** (resumen del mensaje o del hilo). La IA corre en los servidores de la organización.
- **Bandeja priorizada**: en «Prioritarios» están todos, con los importantes arriba; en «Otros», los de menor prioridad. El **escudo** de la lista analiza la carpeta o el mensaje y mueve a Correo no deseado lo que confirme como spam.
- **Organizar**: seleccione uno o varios (casillas, `Ctrl`, `Shift`) y use Mover, Archivar (`E`), Eliminar (`Supr`), Leído, Marcar con bandera, **Chincheta** (fijar arriba), **Clasificar** (categorías de color) o **Posponer**. También puede arrastrar mensajes a una carpeta. Mover y eliminar son inmediatos: el correo desaparece de la lista al instante y, si algo fallara en el servidor, vuelve a aparecer con un aviso.
- **Posponer** oculta el correo y lo devuelve a la bandeja: en 1 hora, en 4 horas, mañana a las 9:00, el próximo lunes, la próxima semana o en fecha y hora personalizada. Los pospuestos quedan en la carpeta **Pospuestos**.

![Posponer](images/usuario-posponer.png)

- **Carpetas**: clic derecho sobre una carpeta para crear subcarpeta, renombrar, mover, marcar todo como leído, vaciar o eliminar; arrastre una carpeta sobre otra para anidarla.
- **Invitaciones de reunión** muestran un banner con Aceptar, Rechazar o Tentativo; la respuesta llega al organizador.
- **Reportar phishing**: botón **Informar**. **Bloquear remitente** crea una regla permanente hacia Correo no deseado.
- **Recuperar un correo enviado** (carpeta Enviados): comprueba destinatario por destinatario si aún es posible retirarlo; solo funciona con destinatarios del mismo servidor.
- La lista carga más mensajes sola al bajar, hasta el último correo.

## 4. Buscar

![Búsqueda](images/usuario-busqueda.png)

Escriba en la barra superior (o pulse `/`) y pulse Intro. Con tres letras basta; la búsqueda no se lanza letra a letra sino cuando deja de escribir.

- **Dónde busca**: junto a la lupa hay un interruptor **«Todas las carpetas» / «Esta carpeta»**. Por omisión busca en **todo su correo**: entrada, enviados, borradores, papelera, no deseado y carpetas propias. El encabezado lo indica («Buscando «x» en todo el correo») y, al borrar la búsqueda, vuelve a la carpeta en la que estaba.
- **Mientras busca** verá «Buscando… un momento, por favor». En un buzón muy grande la primera búsqueda puede tardar unos segundos; las siguientes son inmediatas.
- **Si no hay resultados**, el webmail le saluda por su nombre, le dice qué buscó y dónde, y le sugiere cómo afinar (ampliar a todas las carpetas, usar operadores, buscar por adjunto o dentro del texto).

Al escribir un operador se convierte en una etiqueta azul que puede quitar con su equis. Se puede escribir en inglés o en español:

| Para buscar… | Escriba |
|---|---|
| Por remitente / destinatario | `de:ana` · `para:contabilidad` |
| En el asunto / en el contenido | `asunto:factura` · `contenido:contrato` |
| Solo con adjuntos | `tiene:adjunto` |
| **Por nombre o tipo de archivo adjunto** | `adjunto:factura` (parte del nombre) · `adjunto:.pdf`, `adjunto:.zip`, `adjunto:.xlsx` (extensión) |
| Por fecha | `despues:2026-08-01`, `antes:2026-09-01`, `entre:2026-01-01,2026-03-31`, o `hoy`, `ayer`, `semana`, `mes` |
| No leídos / marcados | `es:noleido` · `es:marcado` |
| Por tamaño | `mayor:5M` · `menor:500K` |
| Por dominio del remitente | `de-dominio:gob.ec` |
| Frase exacta | `"orden de compra"` |

Los operadores se combinan: `de:hotel adjunto:.pdf semana`. Por omisión se busca en las cabeceras, que es instantáneo. La casilla **buscar en el contenido** entra en el texto de los mensajes y tarda un poco más. El icono de embudo abre la **búsqueda avanzada** guiada, que incluye el campo **Archivo adjunto**.

## 5. Redactar y enviar

![Redactor](images/webmail-redactor-de.png)

- **Nuevo correo** (`N`). Puede tener varias ventanas abiertas, minimizarlas y restaurarlas. Los borradores se guardan solos.
- **De**: aparece si usted atiende más de una cuenta; elija desde cuál sale el correo (ver sección 9).
- **Para / CC / CCO** con autocompletado desde sus contactos y el directorio de la organización. El sistema no deja enviar a una dirección mal escrita. Cada destinatario queda en un «cuadrito»:
  - Al pasar el ratón se ve su **nombre y su correo**.
  - **Clic derecho**: copiar la dirección, ver o editar en Contactos, agregar a Contactos, mover a Para/CC/CCO o quitar.
  - **Arrastre** los cuadritos entre Para, CC y CCO, o dentro del mismo campo para cambiar el orden. Si son muchos, se acomodan en varias líneas.
- Cinta del redactor: **Mensaje** (fuente, negrita, color, estilos, adjuntar, vincular, firma, imágenes, emoji, tabla, aplicaciones, dictar, importancia, cambiar a texto sin formato, imprimir, guardar borrador, descargar), **Insertar**, **Aplicar formato**, **Opciones**.
- **Adjuntos**: botón Adjuntar o arrastre los archivos; hasta 25 MB por correo. Los archivos grandes se envían como enlace del **Almacén**, y puede adjuntar archivos que ya estén en el Almacén. Los **borradores conservan sus adjuntos**: puede cerrar y seguir después desde Borradores.
- **Archivos no permitidos**: por seguridad no se aceptan ejecutables, scripts ni archivos de sistema (`.exe`, `.bat`, `.cmd`, `.js`, `.vbs`, `.ps1`, `.msi`, `.jar`, `.lnk`, `.iso`, `.dat`, entre otros). Si de verdad hay que enviar uno, comprímalo en `.zip` con contraseña.
- **Firma** automática (se configura en Configuración → Firmas).
- **Cifrar**: junto a Enviar. El destinatario abre el contenido en una página segura con un código que recibe por correo (válido 10 minutos, 5 intentos); el mensaje caduca a los 7 días. En modo cifrado solo cuentan los destinatarios de «Para» y no hay «deshacer envío».
- **Programar envío**: elija fecha y hora y el correo sale solo.
- **Deshacer envío**: tras pulsar Enviar hay unos segundos para cancelarlo. Un doble clic en Enviar no manda el correo dos veces.
- **Firma con imágenes**: los logos de la firma viajan dentro del texto; ni usted ni el destinatario los verán como archivos para descargar.
- **Dictar**: pulse el micrófono y hable con normalidad en español; el texto aparece **mientras habla** y se procesa en los servidores de la organización (el audio no sale de Maquita). Pulse de nuevo para terminar. Si el servidor de dictado no responde, el webmail pasa solo al dictado del navegador (Chrome o Edge) y sigue escribiendo.
- **Asistente de IA**: sugiere asunto, autocompleta y **mejora la redacción** en cuatro niveles (ortografía, claridad, tono institucional, pulido ejecutivo).
- **Datos sensibles**: si el correo lleva cédulas, RUC, tarjetas o cuentas bancarias, el sistema avisa o lo bloquea según la política; cuando está permitido continuar, pide un motivo.

## 6. Configuración

![Configuración](images/webmail-configuracion.png)

Rueda dentada arriba a la derecha (o avatar → Configuración).

| Pestaña | Para qué |
|---|---|
| **General** | Nombre para mostrar, mensajes por página, opciones de lectura. |
| **Firmas** | Varias firmas y una predeterminada; «Cargar plantilla corporativa» trae la firma oficial con sus datos. |
| **Identidades** | Otras direcciones suyas (alias) con su nombre y firma. |
| **Respuesta automática** | Fuera de oficina con asunto, mensaje y fechas; responde una vez al día a cada remitente. |
| **Reglas de correo** | Filtros automáticos: si el remitente, destinatario o asunto contiene algo → mover a una carpeta, marcar, reenviar o eliminar. Antes de guardar muestra cuántos correos coincidirían. |
| **Contraseña** | Cambio de contraseña (cierra las demás sesiones). |
| **Seguridad** | Verificación en dos pasos, sesiones abiertas y contraseñas de aplicación (ver sección 7). |
| **Certificados S/MIME** | Firmar y cifrar con certificado propio. |
| **Integraciones** | Claves de API y webhooks para sistemas propios. |
| **Configurar mi correo** | Datos para Outlook y el celular, y perfil automático para iPhone (sección 8). |
| **Espacio en el equipo** | Cuánto ocupa el correo guardado en el navegador para el modo sin conexión. |

| Firmas | Reglas de correo |
|---|---|
| ![Firmas](images/usuario-config-firmas.png) | ![Reglas](images/usuario-config-reglas.png) |

## 7. Seguridad de su cuenta

![Seguridad](images/usuario-config-seguridad.png)

- **Verificación en dos pasos**: Configuración → Seguridad → escriba su contraseña, escanee el QR con Google Authenticator o Microsoft Authenticator, escriba el código de 6 dígitos y **guarde los códigos de respaldo**. Desde entonces, al entrar se pide el código. La organización puede hacerla obligatoria a partir de una fecha.
- **Sesiones abiertas**: vea desde qué dispositivos está conectado y cierre una sesión o todas.
- **Contraseñas de aplicación**: para Outlook, iPhone, Android o cualquier programa de correo. Cree una por dispositivo; se muestra **una sola vez** (cópiela en ese momento) y se puede escribir con o sin guiones. Los programas de correo aceptan su contraseña habitual; la de aplicación es opcional y recomendable, porque se puede revocar sin cambiar la principal si pierde el dispositivo.
- Consejos: nunca comparta su contraseña; ante un correo sospechoso use **Informar**; si recibe algo «de la dirección» desde un gmail, es suplantación y el sistema lo marca.

## 8. El correo en el celular y en Outlook

![Configurar mi correo](images/usuario-config-celular.png)

Configuración → **Configurar mi correo**.
- **iPhone / iPad**: pulse **Descargar perfil para iPhone**, ábralo en Safari e instálelo. iOS dirá «perfil sin firmar»: es normal, es de su propia organización.
- **Outlook (clásico y nuevo), Android, Thunderbird**: agregue una cuenta de tipo **IMAP** con su correo completo como usuario y su contraseña habitual (o una **contraseña de aplicación**, sección 7); el programa encuentra el servidor solo. Si pide los datos: servidor entrante IMAP puerto 993 (SSL), servidor saliente SMTP puerto 465 (SSL) o 587 (STARTTLS), el mismo nombre de servidor que usa en el navegador.
- Guía paso a paso con capturas: `Manual-Usuario-Correo-Outlook-y-Movil.pdf` (documentación interna).

### Instalar la aplicación de Android desde el correo web

![Descargar la app para Android](images/usuario-descargar-app-android.png)

Hay una aplicación oficial para Android. Se descarga desde el mismo correo web, con la sesión iniciada:

1. Abra el correo en el **navegador del teléfono Android** e inicie sesión.
2. Toque su **inicial o avatar, arriba a la derecha**, y elija **Descargar app para Android**. También está en **Configuración → Configurar mi correo**, en la tarjeta **App para Android**.
3. El navegador descarga el archivo de instalación. Ábralo.
4. La primera vez, Android pedirá **permitir instalar aplicaciones de esta fuente**: acéptelo. Es normal, la aplicación es de su propia organización.
5. Instale y abra. Se entra con su correo completo y la misma contraseña del webmail.

Notas:
- La opción de descarga solo aparece con la sesión iniciada, y no se muestra si ya está dentro de la aplicación.
- Desde entonces la aplicación **se actualiza sola** cuando se publica una versión nueva; no hay que volver a descargarla.
- Debe hacerse **desde el teléfono**, no desde la computadora, porque el archivo se instala en Android.

## 9. Trabajar con varias cuentas

![Cambio de cuenta](images/webmail-cuenta-cambiada.png)

Si Tecnología le asignó otras cuentas (por ejemplo, la de un área o la de una jefatura):
- Arriba del panel lateral está la sección **Cuentas**. Al elegir otra, **todo el webmail pasa a esa cuenta** (correo, calendario, contactos, archivos, firma) y la cuenta activa se ve con su color. Para volver, elija su cuenta en la misma lista. No hace falta otra contraseña.
- Las cuentas asignadas **solo para leer** aparecen debajo de «Carpetas» con sus propias carpetas.
- Al redactar, la fila **De** permite elegir desde qué cuenta sale el correo; la copia queda en los Enviados de esa cuenta.

## 10. Calendario

| Calendario | Nuevo evento |
|---|---|
| ![Calendario](images/webmail-calendario.png) | ![Nuevo evento](images/usuario-calendario-evento.png) |

- Vistas **Mes, Semana, Semana laboral, Día y Agenda**; mini calendario y filtros en el panel lateral; «Mi día» dentro del correo.
- **Crear evento**: clic en un hueco o **Nuevo evento**: título, fechas, ubicación (sugiere direcciones), descripción, color, recordatorios (varios), asistentes requeridos y opcionales con vista de **disponibilidad**, **reunión virtual** con enlace automático, adjuntos.
- Arrastre un evento para moverlo o su borde para alargarlo. Los asistentes reciben la invitación por correo y pueden aceptar, rechazar o marcar tentativo.
- Varios calendarios, y calendarios **compartidos** con permiso de lectura o de escritura.

## 11. Contactos

![Contactos](images/webmail-contactos.png)

Libreta personal con favoritos, categorías, listas de distribución, notas, relaciones y recordatorios; **directorio de la organización** con todas las personas sin tener que guardarlas; importación y exportación (CSV, vCard); sincronización **CardDAV** para tenerlos en el celular; detección de duplicados; y enriquecimiento automático a partir de las firmas de los correos que recibe.

## 12. Tareas

![Tareas](images/webmail-tareas.png)

- Vistas **Mi día, Importante, Planeado, Asignado y Marcados** (correos con bandera).
- Cree tareas con fecha, recordatorio, repetición, pasos y notas; al poner fecha se crea un evento en su calendario.
- **Tareas asignadas** entre personas con tablero **Kanban**: convierta un correo en tarea con **Asignar**, siga el avance y reciba los cambios en tiempo real.

## 13. Archivos (Almacén)

![Archivos](images/webmail-archivos.png)

Su nube dentro del correo: subir archivos y carpetas, vista previa, **edición en línea** de Word, Excel y PowerPoint (varias personas a la vez), papelera con 90 días, cuota visible, compartir. Desde un correo, **Guardar en el Almacén** guarda un adjunto; desde el Almacén, **Enviar por correo** lo adjunta. «Correos grandes» ayuda a liberar espacio del buzón.

## 14. Chat

Botón redondo azul disponible en todas las secciones. Parpadea y muestra un contador cuando llega un mensaje; converse con cualquier persona activa de la organización en tiempo real. Si no ve el botón, está deshabilitado por la organización.

## 15. Atajos de teclado

| Tecla | Acción |
|---|---|
| `/` | Ir a la búsqueda |
| `N` | Nuevo correo |
| `R` · `Shift+R` · `F` | Responder · Responder a todos · Reenviar |
| `E` | Archivar |
| `A` | Seleccionar todos (con la lista enfocada) |
| `Supr` | Eliminar |
| `Esc` | Cerrar el mensaje o el cuadro abierto |
| `Ctrl+P` | Imprimir |

También hay una **paleta de comandos** (`Ctrl+K`) para llegar a cualquier acción escribiendo su nombre.

## 16. Sin conexión

El webmail guarda en el navegador el correo reciente (30 días por omisión, con adjuntos pequeños) y, si se cae la red, permite seguir leyendo; lo que escriba queda en la **Bandeja de salida** y sale solo al recuperar la conexión. «Espacio en el equipo» muestra cuánto ocupa.

## 17. Preguntas frecuentes

- **No veo un correo que me dijeron que enviaron.** Revise Correo no deseado y la pestaña «Otros». Si no está, Tecnología puede rastrearlo en el servidor.
- **Me llegan copias de correos de otra cuenta.** Es un reenvío configurado en esa cuenta; Tecnología lo quita desde el panel.
- **Outlook o el celular no aceptan mi contraseña.** Compruebe que el usuario es el correo completo y que la contraseña es la misma con la que entra al webmail. Si tiene verificación en dos pasos y el programa sigue sin entrar, cree una **contraseña de aplicación** (sección 7).
- **Se me olvidó la contraseña.** Tecnología le entrega una temporal y el sistema le pedirá crear la suya al entrar.
- **Perdí el teléfono con la verificación en dos pasos.** Use un código de respaldo; si no los tiene, Tecnología puede desactivarla para que la vuelva a configurar.
- **Aparecen errores 429 y la lista no carga más.** Cierre otras pestañas del webmail, espere un minuto y recargue con `Ctrl+F5`.
- **La búsqueda «no encuentra» un correo.** Compruebe que el interruptor esté en «Todas las carpetas» y pruebe con menos letras o con `adjunto:` si busca un archivo.
- **Al reabrir un borrador la firma quedó abajo o el correo se ve raro.** Recargue el webmail (`Ctrl+F5`): las versiones actuales muestran la cita fuera del editor y la firma en su sitio.
- **No veo la barra de búsqueda.** Recargue con `Ctrl+F5`; si sigue sin verse, pruebe en una ventana de incógnito (alguna extensión del navegador puede ocultarla).
