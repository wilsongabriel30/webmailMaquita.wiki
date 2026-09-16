# Panel de administración: mapa de secciones

El panel vive en `https://mail.<dominio>:8443/` (código en `admin-panel/`). Cada pantalla tiene arriba a la derecha el botón **«¿Cómo funciona esta sección?»** con la ayuda de sus campos; esta página es el mapa para saber a dónde ir y qué rol hace falta.

![Entrada al panel](images/panel-login.png)

## General
| Sección | Qué hace | Rol |
|---|---|---|
| **Dashboard** | Buzones, dominios, alias, conexiones, semáforo de servicios, volumen de correo 24 h, almacenamiento por dominio (cacheado por cron). | viewer |

## Flujo de correo
| Sección | Qué hace | Rol |
|---|---|---|
| **Rastreo de mensajes** | Busca en el registro de Postfix (`mail_trace`) por remitente, destinatario, Queue ID o Message-ID. Solo lectura. | viewer |
| **Colas de correo** | Correos que Postfix aún no entregó: Flush, Hold, Requeue, Eliminar. | admin |
| **Correos rebotados** | Recupera el original de un rebote (del DSN o de Enviados) y lo reenvía solo a quienes falló. | admin |
| **Cuarentena** | Historial de Rspamd y carpeta de spam de cada usuario; **Liberar** mueve a INBOX y pone al remitente en lista blanca. | admin |

## Destinatarios
| Sección | Qué hace | Rol |
|---|---|---|
| **Buzones** | Crear, editar, contraseña, bloquear, eliminar (superadmin), abrir buzón (superadmin), cambiar titular, Drive, grupos a los que pertenece. | admin |
| **Dominios** | Alta y baja de dominios; botones **Marca y portales** / **Marca y portal**. Eliminar exige superadmin y que no queden buzones. | admin |
| **Alias** | Direcciones sin buzón que entregan en otro. | admin |
| **Reenvíos** | Copias automáticas de un buzón a otras direcciones; buscador y editor. | admin |
| **Grupos de distribución** | Una dirección que reparte a sus miembros; externos y subgrupos marcados. | admin (eliminar: superadmin) |
| **Firmas de correo** | Plantillas HTML con variables y asignaciones por usuario. | admin (eliminar plantilla: superadmin) |
| **Accesos externos** | Accesos IMAP/POP desde fuera en 24 h; 0 accesos suele ser un problema de clientes. | viewer |
| **Protección de salida** | Límite de envío por usuario, detector de envío masivo, contención. | superadmin para cambiar |

## Herramientas
| Sección | Qué hace | Rol |
|---|---|---|
| **Buzones compartidos** | Qué persona atiende qué cuenta y si puede enviar como ella. | admin (también para ver) |
| **Visor de buzones** | Abre cualquier buzón en solo lectura; cada lectura queda auditada (`mail_read`). | admin |
| **Respuestas automáticas** | Fuera de oficina de cualquier usuario (genera el script Sieve `vacation`). | admin |
| **Verificación DNS** | MX, SPF, DKIM, DMARC, PTR, autoconfig con nota A–F. Solo lectura. | viewer |
| **Recuperación** | Restaura correos de la papelera de un usuario a su INBOX. | admin |
| **Cuentas sin clave válida** | Contraseñas que Dovecot no acepta; genera clave temporal y obliga a cambiarla. | admin |

## Protección
| Sección | Qué hace | Rol |
|---|---|---|
| **Anti-suplantación y políticas** | Anti-spoofing, anti-impersonación por nombre, 2FA obligatoria, impersonar con TOTP, bloqueo de tarjetas. | superadmin para guardar |
| **Filtro Avanzado** | Umbral y pesos del filtro propio, extensiones extra, depuración de adjuntos peligrosos. | admin (borrar: superadmin) |
| **Rspamd Antispam** | Abre la consola nativa de Rspamd. | — |
| **DLP**, **Correo cifrado**, **Protección de enlaces**, **ZAP**, **Análisis de adjuntos** | Capas de protección de entrada y salida. | admin |
| **Panel de amenazas**, **AIR**, **Inicios de sesión riesgosos**, **Acceso condicional**, **Simulación de phishing** | Detección y respuesta. | admin / superadmin |

## Administración
| Sección | Qué hace | Rol |
|---|---|---|
| **Auditoría** | Quién hizo qué, cuándo y desde qué IP; 30 por página, filtro por acción. | viewer |
| **Administradores** | Cuentas del panel: crear, editar rol y estado, contraseña, eliminar. | superadmin |
| **Personalización** | Marca general: logo, icono, color, textos. | admin |
| **Portales por empresa** | Nombre de servidor, logo, icono, color y textos por dominio. | admin |
| **Servicios** | Postfix, Dovecot, Rspamd, Redis, PostgreSQL, nginx, ClamAV, Fail2ban: estado, logs, reinicio, jails, parámetros de Postfix. | superadmin para actuar |
| **Estado del sistema** | CPU, memoria, discos, jails, conexiones. | viewer |

## Cumplimiento e integraciones
Auditoría avanzada, Custodios y retención legal, Riesgo interno, Cumplimiento de comunicaciones, Retención, eDiscovery, Centro de Compliance; Configurar IA, OnlyOffice, Dictado por voz, SSO, Agentes IA, Copiloto, RAG. Ver [Seguridad](Seguridad) para el resumen de cada una.

## Mi cuenta (arriba a la derecha)
Cambiar la contraseña propia (mínimo 8 caracteres; cierra las demás sesiones), activar la **verificación en dos pasos** (contraseña → QR → código de 6 dígitos) y cerrar sesión.
