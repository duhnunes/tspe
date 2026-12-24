---
version: '1.1.0'
date: 'YYYY-MM-DD'
title: 'Telemetry, traffic and toasts for plugins'
links:
  - label: Telemetry
    href: /docs/api-reference/telemetry
  - label: Traffic
    href: /docs/api-reference/traffic
  - label: Toasts
    href: /docs/api-reference/toast
  - label: Release on GitHub
    href: https://github.com/duhnunes/tspe/releases/tag/v1.1.0
---

## For players

- **Plugin hotkeys no longer fight with the game's keys.** A plugin hotkey that
  your game controls already use is refused, and a message names the game's
  action, in the game's language. When you assign a key in the game's controls
  screen, plugin hotkeys do not fire while the game waits for it.
- **Messages from plugins** show at the top of the screen, always with the
  plugin's name, and stay a few seconds once you are looking or driving.
- **Crash reports.** When a plugin crashes, the full report goes to
  `tspe.crash.log`, next to `tspe.log`: the file to send to its author. See
  [The log](/docs/players/console-and-log#the-log).
- **After a game update**, `tspe.log` says in plain words what is off until TSPE
  is updated.
- **The game's SDK features notice** shows at start when a plugin reads the
  game's telemetry. See
  [Troubleshooting](/docs/players/troubleshooting#the-game-shows-an-sdk-features-notice-at-start).
- **The package** adds `THIRD_PARTY_NOTICES.txt`, the licences of the open-source
  parts, and `TERMS.txt` a new item about them.

To update, close the game and extract the new zip over the old files: see
[Update TSPE](/docs/players/installation#update-tspe).

## For plugin authors

Plugins built for 1.0 keep working on 1.1, with no rebuild. To use what is new,
build with SDK 1.1.0 and see
[Use a newer function safely](/docs/plugin-authors/versions#use-a-newer-function-safely).

- **[`tspe.telemetry`](/docs/api-reference/telemetry):** the game's telemetry
  channels, configurations, pause and gameplay events, by the SCS SDK's own
  names, with no DLL in the game's `plugins` folder.
- **[`tspe.traffic`](/docs/api-reference/traffic):** the AI vehicles, their
  trailers and lanes, the traffic lights, the parked vehicles and the road events
  around the player, read only.
- **[`tspe.toast`](/docs/api-reference/toast):** short messages to the player,
  with your plugin's name, and
  [`on_toast_draw`](/docs/api-reference/ui#on_toast_draw) to draw them in your own
  look.
- **[`on_hotkey_lost`](/docs/api-reference/input#on_hotkey_lost)** and
  `TSPE_HOTKEY_GAME`: know when the player's game controls take one of your
  hotkeys, and pick another.

## Fixes

- The hotkey field's message showed `{plugin}` instead of the other plugin's
  name.
