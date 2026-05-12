## SA-MP/open.mp Dialog Timer Plugin

This plugin adds a dialog with a countdown timer. The player cannot close or interact with the dialog buttons until the specified time expires.
The button text shows the remaining time in seconds.tenths format (e.g., 5.0, 3.5, 0.5).
After the time expires, the plugin automatically shows the original dialog with the specified buttons.

```
native ShowPlayerDialogTime(playerid, dialogid, style, caption[], info[], button1[], button2[], time);
```

> [!WARNING]
> Since the plugin is in the pre-release version, there may be bugs and imperfections
