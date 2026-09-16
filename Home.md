# Maquita Mail — Guía de administración

Esta wiki explica **cómo se administra** una instalación de Maquita Mail desde el panel de administración, el webmail y la consola. Está escrita a partir del código real (`admin-panel/`, `backend/`, `frontend/`) y de la instalación en producción de Maquita; las capturas son de pantallas reales. El `README` cuenta qué es el proyecto y cómo se instala; aquí se cuenta qué hace cada pantalla, qué exige cada botón y cómo se resuelven las tareas del día a día.

![Panel de administración](images/panel-dashboard.png)

## Cómo se entra

| Qué | Dónde | Quién |
|---|---|---|
| Webmail | `https://mail.<dominio>/webmail/` | Cualquier cuenta de correo |
| Portal de una empresa | `https://mail.<empresa>/webmail/` | Solo cuentas de ese dominio ([Marca y portales](Marca-y-portales-por-empresa)) |
| Panel de administración | `https://mail.<dominio>:8443/` | Administradores del panel (no son cuentas de correo) |
| Consola | `maquita-mailadm` en el servidor | Quien tenga acceso por SSH |

## Roles del panel

| Rol | Puede |
|---|---|
| **viewer** | Solo lectura. Cualquier POST/PUT/DELETE recibe «Tu rol es de solo lectura», salvo sobre su propia cuenta (contraseña, 2FA, cerrar sesión). No entra a Cuarentena, Visor de buzones, Recuperación ni Buzones compartidos. Sí puede leer la Auditoría. |
| **admin** | Todo lo operativo: buzones, dominios, alias, reenvíos, grupos, firmas, cuarentena, cola, marca, portales… |
| **superadmin** | Además: eliminar buzones, dominios y grupos; abrir el buzón de otra persona (impersonar); arrancar, parar o reiniciar servicios y editar Postfix; jails de Fail2ban; límites de salida; administradores del panel; Acceso condicional, Retención, RAG y SSO. |

Tras 5 intentos fallidos el panel bloquea la cuenta 15 minutos. Cada acción de un administrador queda en **Administración → Auditoría** (tabla `admin_audit`), salvo las excepciones que se indican en cada guía.

## Guías

1. [Panel de administración: mapa de secciones](Panel-de-administracion)
2. [Buzones y personas](Buzones-y-personas) — crear, nombre visible, contraseñas, bloquear, cambiar titular, abrir un buzón
3. [Alias, reenvíos y grupos](Alias-reenvios-y-grupos)
4. [Varias cuentas en una sesión y buzones compartidos](Varias-cuentas-y-buzones-compartidos)
5. [Marca y portales por empresa](Marca-y-portales-por-empresa)
6. [Seguridad](Seguridad) — políticas, segundo factor, protección de salida, cuarentena, filtro, Fail2ban
7. [Flujo de correo y diagnóstico](Flujo-de-correo-y-diagnostico) — rastreo, colas, rebotados, DNS, recuperación
8. [El webmail visto por la persona usuaria](Webmail)
9. [Manual de usuario del webmail](Manual-de-usuario) — para entregar a las personas usuarias
10. [Consola `maquita-mailadm`](Consola-maquita-mailadm)
11. [Operación y actualización](Operacion-y-actualizacion)

Las capturas usan cuentas de prueba y datos de ejemplo (`ejemplo.com`, «Persona N»); no muestran direcciones reales.

## Documentos del repositorio

`README.md` (instalación y arquitectura) · `OPERACION.md` (vigilancia y alertas) · `UPGRADING.md` (pasos por versión) · `docs/CONFIGURAR-DNS.md` · `docs/CERTIFICADO-Y-AUTOCONFIG.md` · `docs/CONTRASENAS-APLICACION.md` · `docs/GUIA-FIRMAS.md` · `docs/BACKUP-RESTAURACION.md` · `docs/ENTREGABILIDAD.md`.
