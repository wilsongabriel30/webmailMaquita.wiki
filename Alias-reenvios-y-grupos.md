# Alias, reenvíos y grupos de distribución

## Alias (Destinatarios → Alias)
Un alias es una dirección **sin buzón propio**: lo que llega se entrega en el buzón de destino. Ejemplo: `info@dominio` → `juan.perez@dominio`. Úselo para direcciones genéricas (info, ventas, contacto).
- **+ Nuevo alias**: dirección virtual y buzón de destino; funciona de inmediato.
- **Eliminar**: la dirección deja de existir y el correo que le llegue rebota; el buzón de destino no se toca.
- Por consola: `maquita-mailadm alias create <alias> <destino>` / `alias delete <alias>` / `alias list [dominio]`.

![Alias](images/panel-alias.png)

## Reenvíos (Destinatarios → Reenvíos)
Un reenvío copia el correo que llega a un **buzón real** hacia otras direcciones, internas o externas.

![Editor de reenvío](images/panel-reenvios-editor.png)

- **Buscador**: filtra por cuenta de origen, **nombre de la persona** o dirección de destino.
- **Clic en una fila** (o «Editar») abre el editor:
  - **Agregar** más cuentas que lo reciban (Enter o «Agregar»).
  - **Corregir** un destino escribiendo sobre él, o **Quitar** uno.
  - **Conservar copia en el buzón de origen**: marcado, el correo queda también en el buzón; desmarcado, solo llega a los destinos.
  - **Eliminar reenvío** completo.
  - **Guardar** aplica los cambios. Rechaza direcciones mal escritas («Destino no válido») y un reenvío sin destinos y sin copia («el correo se perdería»).
- **+ Nuevo reenvío**: origen, destino y si se conserva copia.
- Todo queda en auditoría (`forward_create`, `forward_update` con el valor anterior, `forward_delete`).
- Por consola: `maquita-mailadm forward set <buzón> <destino> [keep]` / `forward off <buzón>` / `forward list`.

**Tras una migración** desde otro servidor, los reenvíos personales que existían allí se replican tal cual. Si alguien recibe copias que no quiere, se corrige aquí.

## Grupos de distribución (Destinatarios → Grupos)
Un grupo es una dirección (`todos@dominio`) que reparte cada correo a todos sus miembros. Postfix lo resuelve mediante un alias que el panel regenera con los miembros que tienen **Recibir**; si ninguno recibe, el alias se elimina y el grupo deja de recibir correo.

![Grupos de distribución](images/panel-grupos-detalle.png)

- **Lista de grupos** con buscador; clic para ver el detalle.
- **Miembros**: la tabla muestra **Persona** (nombre) y **Correo**, ordenados por nombre; el buscador de miembros funciona por nombre o correo.
- **Agregar miembro**: escriba el **nombre de la persona** o su correo; desde 2 letras aparecen sugerencias (nombre en grande, correo debajo; primero las coincidencias por nombre, solo buzones activos). Enter o «Agregar».
- **Enviar / Recibir** por miembro: clic sobre el Sí/No para invertirlo al instante.
- **Miembros externos** (rojo): solo se admiten si el grupo tiene marcado «Permitir miembros externos»; el panel pide confirmación porque la información sale de la organización. Los dominios considerados internos están definidos en el backend (`groups/router.py`).
- **Grupos anidados** (morado): un grupo puede ser miembro de otro; el correo se expande a todos sus miembros. Se pide confirmación.
- **Auditar grupos** revisa todos de una vez y reporta externos y anidados.
- No se puede desactivar «permitir externos» mientras queden miembros externos. **Eliminar** un grupo exige superadmin.

El nombre que se muestra es siempre el vigente del buzón: si se corrige en Buzones, cambia en los grupos.
