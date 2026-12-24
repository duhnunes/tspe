<!--
GitHub Discussions > Announcements. Title: TSPE 1.1 is out
Pending on launch day: the video link (or remove that line).
-->

TSPE 1.1 is out. Plugins get a lot more of the game to work with, and TSPE tells you when a plugin's hotkey is already one of your game controls.

**For players**

- **TSPE warns you when a plugin's hotkey clashes with the game's keys,** and names the game action that has it, in your game's language.
- **Messages from plugins on screen.** A plugin can now show a short message at the top of the screen, always with its name, so you know whose it is.
- **Crash reports.** When TSPE catches a plugin crash, it writes a full report to `tspe.crash.log`. That's the file to send to the plugin's author.

**For plugin authors**

- **Telemetry, with no DLL in the game's `plugins` folder.** The game's telemetry, with the SCS SDK's own channel and event names.
- **Traffic, read only.** The AI vehicles around the player, with their trailers and lanes, plus traffic lights, parked vehicles and road events.
- **Toasts**, in TSPE's look or your own.

Plugins built for TSPE 1.0 keep working on 1.1, with no rebuild.

**Links**

- Download: https://tspe.duhnunes.dev
- Everything that changed: https://tspe.duhnunes.dev/changelog
- Documentation: https://tspe.duhnunes.dev/docs/plugin-authors/overview
- Video: (link on launch day)

Questions or ideas? Reply here. Something broken? Please open an issue: https://github.com/duhnunes/tspe/issues

TSPE is unofficial and not affiliated with SCS Software.
