# ResSwap

A small Windows tray app that switches your resolution on a hotkey. Built mainly for stretched res in Valorant, but it'll work for anything that doesn't have its own in-game toggle.

![platform](https://img.shields.io/badge/platform-Windows%2011-blue) ![license](https://img.shields.io/badge/license-MIT-green)

## Why

Every stretched-res guide online has you digging through the Nvidia Control Panel, hitting apply, alt-tabbing back into the game, and hoping you remembered the right refresh rate. ResSwap just sits in your tray and does it on one keypress, then puts you back to native when you tap it again.

## What it does

- **One hotkey, two resolutions.** Pick your native and your stretched resolution once, then toggle between them with a single key. Default is `F8`/whatever you set — fully rebindable.
- **A searchable resolution list.** Search by size (`1920`, `1440x1080`) or by aspect ratio (`4:3`). Star your favorites so they sort to the top.
- **Custom resolutions.** Type any `WIDTHxHEIGHT` and apply it directly — as long as your GPU driver already knows about it. If it doesn't, ResSwap tells you to add it as a custom resolution in your Nvidia/AMD/Intel panel first; it can't invent a display mode your driver hasn't registered.
- **Monitor control.** Disable or re-enable individual monitor devices from the app, handy if you run a multi-monitor setup and want a clean single-screen stretch without Windows bleeding your desktop onto the second display.
- **Lives in the tray.** Left-click the tray icon to bring it back up, right-click to exit. Optional start-with-Windows and start-minimized settings if you want it to just always be running.

## Is this safe to use with Valorant / Vanguard?

As far as anyone can tell, yes. All ResSwap does is call the same Windows display API that the Nvidia/AMD control panel uses, plus Windows' own device-enable/disable calls for monitors. It never touches Valorant's process, memory, or files — it doesn't know Valorant exists. Riot has confirmed in the past that tools like this (QuickRes specifically) don't interact with Vanguard at all. That said, I'm not Riot and this isn't legal advice — use your own judgment.

## Download

Grab the latest `ResSwap-Setup.exe` from the [Releases](../../releases) page, run it, done. Desktop and Start Menu shortcuts get created automatically.

**Heads up:** the exe is unsigned (code signing costs money and this is a free side project), so Windows SmartScreen or Defender might throw a warning on first run. Click "More info" → "Run anyway." If Smart App Control is turned on in Windows Security, it may block unsigned apps outright rather than just warn — you'd need to turn that off in Settings → Privacy & Security → Windows Security → App & browser control.

## Building it yourself

No Visual Studio needed, just VS Code and the stuff Windows already ships with.

```powershell
git clone https://github.com/<your-username>/ResSwap.git
cd ResSwap
winget install NSIS.NSIS   # one-time, needed to build the installer
```

Open the folder in VS Code and press `Ctrl+Shift+B`, or run it manually:

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

This compiles `ResSwap.exe` with the C# compiler built into Windows and packages `ResSwap-Setup.exe` with NSIS. Both land in `dist\`.

## Project layout

```
ResSwap/
├─ Program.cs        the whole UI, drawn directly with GDI+
├─ Display.cs         the actual resolution-switching logic
├─ Monitors.cs         monitor enable/disable via Windows device APIs
├─ AssemblyInfo.cs     version/publisher info embedded in the exe
├─ resswap.ico
├─ installer.nsi       NSIS installer script
└─ build.ps1           one command to compile + package everything
```

## Known limitations

- Only switches the primary display.
- A truly custom resolution has to already exist in your GPU driver's mode list — ResSwap can apply it, not invent it.
- Unsigned, so first-run security warnings are expected until it builds up some reputation (or someone pays for a certificate).

## License

MIT. Do whatever you want with it.
