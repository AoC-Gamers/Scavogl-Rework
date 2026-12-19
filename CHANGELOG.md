# Changelog

## [Unreleased]

### Cambiado

- El perfil deja de modificar `sv_alltalk`, `sv_voiceenable`, `sv_log_onefile`, `sv_logbans` y `sv_allow_lobby_connect_only`. Configura estos valores en el `autoexec.cfg` o `server.cfg` del servidor.

- El modo respeta los valores del servidor para `coinflip_delay` y `teamflip_delay`. Ambos plugins usan `-1` por defecto, sin tiempo de espera.

- ReadyUp usa los valores del servidor para `l4d_ready_delay`, `l4d_ready_enable_sound` y `l4d_ready_chuckle`. El perfil mantiene `l4d_ready_survivor_freeze 0`.

- Scavenge GameMode 1.2.3 mantiene el título de ScavOgl durante las votaciones de `!scavmode`. La variante seleccionada se guarda en memoria. Se eliminó `sm_scavenge_gamemode_forcename`.

- Confogl gestiona `l4d_ready_enabled 1` y el nombre del perfil (`l4d_ready_cfg_name`) durante la partida. El restablecimiento de la partida recupera el nombre original del servidor en las cuatro variantes.

- El modo deja de iniciar y reiniciar los controles de cliente. Refined los mantiene activos con `anticheat/l4d2_cvar_tracking.smx`.

- El modo usa Player Skills y Player Stats desde la configuración compartida de Refined. Se retiraron las cargas y variables de estadísticas anteriores.

## [2.4.2] - 2026-11-20

### Corregido

- Retirados `l4d2_steady_boost` y sus cvars tras su retirada de la base competitiva.

## [2.4.1] - 2026-11-19

### Cambiado

- ScavOgl usa `fix_pill_pass` con pase por recarga, como ZoneMod.

## [2.4.0] - 2026-11-19

### Añadido

- `scavenge_readyup_meds` bloquea la recogida de píldoras y adrenalina
  durante ReadyUp. La entrega de píldoras al iniciar la ronda conserva su
  configuración. El bloqueo de recogida se comprobó en un servidor local.

### Cambiado

- La extensión Source Scramble se toma de L4D2-Competitive-Rework. El ZIP
  incluye el plugin que la usa y su gamedata.

### Corregido

- Stripper aplica los ajustes de recogida de armas cuerpo a cuerpo, objetos
  genéricos y píldoras por clase de entidad, como en ZoneMod.
- Los perfiles reducidos usan sus límites generales de comunes y prescinden
  de la carga del complemento de Cvars por mapa.
- Los cuatro perfiles de ScavOgl usan Plugin Manager al salir del modo.
- Los plugins gestionan la limpieza de bidones y el cierre de ronda mediante
  eventos de Scavenge. El reinicio tras finalizar la serie cancela cualquier
  temporizador anterior.

### Desarrollo

- Make y GitHub Actions compilan los plugins desde las fuentes y validan el
  ZIP con la configuración, los filtros y los recursos de Scavogl.
