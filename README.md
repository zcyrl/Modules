# Modules

Root modules for Infinix XOS 16, by **Softbrick**. Tap a name to download, or get them from [Releases](https://github.com/zcyrl/Modules/releases).

| Module | What it does | Needs |
|---|---|---|
| **[Lockscreen Enhanced](https://github.com/zcyrl/Modules/raw/main/Lockscreen-Enhanced-v1.1.zip)** | Clear glass clock on the lock screen and always-on display, with a depth effect: digits go behind what stands in front in your wallpaper. Notifications stack at the bottom | Vector / LSPosed, 64-bit ARM |
| **[Global Glass](https://github.com/zcyrl/Modules/raw/main/Global-Glass-v1.0.zip)** | Glass home screen: dock, icons (coloured, clear, tinted), Find & Ask pill, app open and close animation, clock and photo widgets | Vector / LSPosed |
| **[Editable Control Panel](https://github.com/zcyrl/Modules/raw/main/Editable-Control-Panel-v1.0.zip)** | Glass control panel with tiles you can move, resize, add and remove. Glass notifications and volume panel | Vector / LSPosed |
| **[Apps Glass](https://github.com/zcyrl/Modules/raw/main/Apps-Glass-v1.0.zip)** | Glass inside Claude, Gemini, WhatsApp, Telegram Gold, Reddit, X, Pinterest and Discord | Vector / LSPosed |
| **[Music Bar](https://github.com/zcyrl/Modules/raw/main/Music-Bar-v1.0.zip)** | Glass music bar on the lock screen and always-on display, with a full player. Synced lyrics need BitChord | Vector / LSPosed |
| **[Notifications Compact](https://github.com/zcyrl/Modules/raw/main/Notifications-Compact-v1.2.zip)** | Only the stacked lock screen notifications. Not needed with Lockscreen Enhanced or Music Bar, they include it | Vector / LSPosed |
| **[Signal Icon Switch](https://github.com/zcyrl/Modules/raw/main/Signal-Icon-Switch-v1.2.zip)** | Shows or hides the signal bars: Settings > Status Bar > Mobile Signal | Vector |
| **[iOS Status Bar](https://github.com/zcyrl/Modules/raw/main/iOS-Status-Bar-v1.3.zip)** | iOS-style wifi, signal, bluetooth and battery icons | Root only |

All of them are **beta**. Flash one at a time and restart after each.

## Install

1. Root with KernelSU or Magisk, and install Vector or LSPosed if the table says so.
2. Flash the zip in your root manager and restart.

The glass modules switch themselves off after two starts that did not finish.

## Lockscreen Enhanced: depth

Switch **Depth Effect** on in the lock screen wallpaper editor. Then lock the phone, wake it and keep the screen on for up to a minute. The first time on each wallpaper is slow, then it is remembered.

**Something wrong?** Tap the module's **Action** button and send `Download/lockscreen_report.txt`. Read it before you post it anywhere.

## Credits

Depth model: Depth Anything V2 Small (Apache 2.0). Runtime: ONNX Runtime (MIT).
