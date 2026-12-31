# ResSwap

A Windows tray app that switches your resolution on a hotkey. Built mainly for stretched res in Valorant, though it works for anything without an in-game toggle.

![platform](https://img.shields.io/badge/platform-Windows%2011-blue)

## Why

Switching stretched res usually means digging through your GPU control panel, hitting apply, alt-tabbing back, and hoping your refresh rate stuck. ResSwap sits in your tray and flips between native and stretched on one key.

## What it does

- **One hotkey, two resolutions.** Set your native and stretched resolutions and toggle between them with one key (rebindable).
- **Searchable resolutions.** Filter by size or aspect ratio, favorite the ones you use most, or type a custom `WIDTHxHEIGHT` (must already exist in your GPU driver).
- **Monitor control.** Enable or disable individual monitors from the app.
- **Tray behavior.** Runs in the system tray with optional startup, minimize-to-tray, and saved-hotkey autostart.

## Download

Grab `ResSwap-Setup.exe` from [Releases](../../releases).

It isn't signed, so Windows SmartScreen or Defender may warn on first run. If Smart App Control blocks it completely, turn it off in **Settings → Privacy & Security → Windows Security → App & browser control**.

## Known limitations

- Only switches the primary display's resolution.
- Custom resolutions still need to exist in your GPU driver first.
- Unsigned, so expect first-run security prompts.
- Uses standard Windows display and device APIs; it doesn't touch Valorant's files or memory.
