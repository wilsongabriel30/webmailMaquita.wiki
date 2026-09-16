# Consola `maquita-mailadm`

Herramienta de línea de comandos del servidor, al estilo de `zmprov`/`zmcontrol` de Zimbra. `maquita-mailadm` sin argumentos muestra la ayuda completa. Escribe en las mismas tablas que el panel (`maildb`): lo que se haga por uno se ve en el otro.

## Buzones
```
maquita-mailadm mailbox create  <correo> [cuota_GB]   crear (pide contraseña)
maquita-mailadm mailbox delete  <correo>              borrar (pide confirmación)
maquita-mailadm mailbox passwd  <correo> [nueva]      restablecer contraseña
maquita-mailadm mailbox quota   <correo> <GB>         cuota (0 = ilimitada)
maquita-mailadm mailbox enable|disable <correo>       activar / bloquear
maquita-mailadm mailbox info    <correo>
maquita-mailadm mailbox list    [dominio]
```

## Administradores y panel
```
maquita-mailadm admin passwd <usuario> [nueva]   restablecer (desbloquea)
maquita-mailadm admin unlock <usuario>           desbloquear tras intentos fallidos
maquita-mailadm admin list
maquita-mailadm panel diag                       diagnóstico del panel (servicio, workers, tiempos)
maquita-mailadm panel restart                    reiniciar el panel
```

## Alias, reenvíos y autorrespuesta
```
maquita-mailadm alias create <alias> <destino> | alias delete <alias> | alias list [dominio]
maquita-mailadm forward set <buzón> <destino> [keep] | forward off <buzón> | forward list
maquita-mailadm autoresponder set <correo> "<asunto>" "<mensaje>" [días] [desde] [hasta]
maquita-mailadm autoresponder off|show <correo> | autoresponder list
```

## Servicios, cola y seguridad
```
maquita-mailadm service status
maquita-mailadm queue list | queue flush | queue delete-all
maquita-mailadm fail2ban status | fail2ban unban <ip>
maquita-mailadm risky-login status | auto-block on|off | enable|disable | events [N]
maquita-mailadm domain list
maquita-mailadm voice diag | voice mode <whisper|browser|whisperlive>
```

## Otras herramientas
- `maquita-contener lock|unlock|status <correo>` — contención de una cuenta comprometida (desactiva, cierra sesiones, vacía su cola).
- `doveadm` — operaciones directas sobre buzones: `doveadm search -u <correo> mailbox INBOX SINCE 2026-01-01`, `doveadm mailbox status -u <correo> messages INBOX`, `doveadm acl get -u <correo> INBOX`.
- `postqueue -p`, `postsuper -r ALL` — cola de Postfix.
- `/usr/local/sbin/depurar-adjuntos-peligrosos --dias N [--borrar]` — lo mismo que el botón de Filtro Avanzado.
