# TFT Lobby Scout Desktop — Releases

Public distribution point for the Windows desktop build of
[TFT Lobby Scout](https://tftlobbyscout.com). The app itself is a small
Electron wrapper that auto-scouts your live TFT lobby by reading the
League client running on your own machine; data is rendered through the
same web backend at tftlobbyscout.com.

**Source code is in a separate private repo.** This repo exists only to
host the compiled installer so anyone can download it without needing a
GitHub account.

## Install

1. Grab the latest **Setup.exe** from
   [Releases → Latest](https://github.com/Zevrov/TftLobbyScoutDesktop-releases/releases/latest).
2. Double-click it.
3. Windows SmartScreen will warn about an unrecognized app; that's
   expected for an unsigned installer. Click **More info → Run anyway**.
4. The app installs per-user (no admin prompt) to
   `%LOCALAPPDATA%\tft-lobby-scout-desktop\` and launches automatically.

Uninstalls cleanly via Windows **Settings → Apps → Installed apps →
TFT Lobby Scout → Uninstall**.

## What it does

- Scout a TFT lobby by Riot ID search (same as the website).
- When the League client is running on the same machine, auto-detects
  your current TFT game and scouts the live 8-player lobby as soon as
  the loading screen finishes.
- Reads the local game client via the standard LCU / liveclientdata
  endpoints on 127.0.0.1. Never sees your Riot credentials.
- All Riot API calls go through tftlobbyscout.com; the app ships with no
  Riot API key.

## System requirements

- Windows 10 / 11 (64-bit)
- League of Legends client installed (for auto-scout; manual Riot ID
  search works without it)
- Active internet connection

Mac and Linux builds are not published yet.

## Bug reports

Open an issue on this repo. Include your app version (Settings menu or
the window title), Windows build, and what you were doing when it broke.

## Riot Games disclaimer

TFT Lobby Scout isn't endorsed by Riot Games and doesn't reflect the
views or opinions of Riot Games or anyone officially involved in
producing or managing Riot Games properties. Riot Games and all
associated properties are trademarks or registered trademarks of
Riot Games, Inc.

## License

MIT. See [LICENSE](./LICENSE).
