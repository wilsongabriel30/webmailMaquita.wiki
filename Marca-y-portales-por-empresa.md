# Marca y portales por empresa

## Marca general (Administración → Personalización)

![Personalización](images/panel-personalizacion.png)

Logo, icono (favicon), color principal, nombre, eslogan, correo, web, teléfono y pie. Los archivos (imagen, máximo 2 MB) se aplican al instante; los textos y el color al pulsar **Guardar cambios**. Es la marca que ve todo el mundo en `mail.<dominio>`. La pantalla de entrada lee `GET /api/branding`, que es público y solo expone esas claves.

## Marca por empresa (Administración → Portales por empresa)

![Portales por empresa](images/panel-portales-invertiagro.png)

Cuando varias empresas comparten el servidor, cada una puede tener su propio portal. Hay una tarjeta por dominio:

- **Nombres de servidor** por los que entra la empresa (`mail.<empresa>`): quien entre por ese nombre solo podrá usar cuentas de ese dominio y, si escribe solo su usuario, se le completa con ese dominio. El portal padre nunca restringe. Se pueden activar, desactivar o quitar.
- **Logo** e **icono** propios (PNG, JPG, SVG o WebP, máximo 2 MB). Si no hay, se muestra el general.
- **Color principal** (`#RRGGBB`) y textos: nombre visible, eslogan, web, email, teléfono, pie. Un campo vacío vuelve a heredar de Personalización.
- Se aplica al instante (hasta 1 minuto si el portal es nuevo). Cada alta, baja, cambio y archivo queda en auditoría.

Desde **Dominios**, el botón **Marca y portales** abre la sección completa y el botón **Marca y portal** de cada fila abre directamente la tarjeta de ese dominio.

![Dominios](images/panel-dominios.png)

### Consejo para el logo
Si el logo llega en PDF, conviértalo a PNG con fondo transparente y recorte al contenido; para el icono use el isotipo (la marca gráfica) en un cuadrado de 256×256.

## Cómo lo ve la gente

| Portal padre | Portal de una empresa |
|---|---|
| ![Entrada general](images/webmail-login.png) | ![Entrada de Invertiagro](images/portal-invertiagro-login.png) |

## Lo que el panel NO hace: publicar el nombre en internet
Para que `mail.<empresa>` funcione hacen falta además, por parte de Tecnología:
1. Registro DNS **A** de `mail.<empresa>` apuntando a este servidor (si ese nombre es el MX del dominio, eso *es* el corte de la migración).
2. Ampliar el certificado con ese nombre (`certbot --expand`; el reto ACME ya está en el puerto 80).
3. Un bloque de nginx para ese nombre (copiar el de otra empresa) que incluya `snippets/webmail-portal-comun.conf`, y en Dovecot un bloque `local_name` para que IMAP presente el certificado correcto.

Ver `docs/CERTIFICADO-Y-AUTOCONFIG.md` y `docs/CONFIGURAR-DNS.md`.
