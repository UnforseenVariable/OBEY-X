# OBEY-X

**Live client thumbnails, hotkeys and combat insight for EVE Online multiboxers.** Black & red, built for fleets of 5 to 30+ clients.

## Download

**[Download the latest release →](../../releases/latest)**

- **`OBEY-X-Setup-<version>.exe`**: the installer (recommended). It needs no admin rights and can add a desktop shortcut and start with Windows. Running a newer installer updates in place and keeps your settings.
- **`OBEY-X-REDLINE-<version>.zip`**: a portable version. Unzip it anywhere and run `OBEYX.exe`.

Requires Windows 10 or 11 (64-bit). Everything it needs is included.

> **"Windows protected your PC"?** OBEY-X isn't code-signed yet, so Windows SmartScreen warns about new downloads. Click **More info → Run anyway**.

## Features

- **Live thumbnails** of every EVE client, with a combat HUD: DPS, event tags (Scram, Pointed, Jammed, Neut…), system name and hotkey.
- **HUD Builder:** drag every HUD element where you want it, with presets.
- **Hotkeys and cycle groups:** jump to any pilot, or cycle through ordered groups. Drag-and-drop rotation editor.
- **Combat Logs:** after-action reports from your game logs. DPS per pilot and for the whole fleet, damage dealt and taken, reps, charts, a Discord summary and CSV export.
- **Intel:** wormhole and system intel for every pilot you run. Class, effect, statics, kills and residents, plus Local threat alerts (CYNO, BLOPS, SUPER…) read from your chat logs, with a tray alert and an optional tag on your thumbnails. Optional local killmail history.
- **New Eden map:** an interactive map of every region. Sovereignty, traffic, ratting, incursions and more as filters you turn on, a skyhook raid list with time left and estimated value, likely ratting targets from public killmails (optional download), your pilots on the map, and a right-click menu for destinations and cyno range.
- **Characters:** link your pilots through EVE's official login to see location, ship, skill queue and wallet for all of them, logged in or not.
- **Fleet Command:** run your fleet from one page. Invite, move, promote and kick pilots, and save whole fleet setups to form again.
- **Assets:** search everything your linked pilots own, by place, pilot or item.
- **EVE Settings:** copy EVE's own settings (overview, windows, chat, shortcuts and more) from one pilot to others, and build custom probe formations. Every copy makes a backup first.
- **Borders and highlights** for the active client, per-pilot colours, and a tray panel.
- **Profiles** for different setups.

Linking characters is optional. You sign in on EVE's own site, OBEY-X never sees your password, and logins are stored encrypted on your PC.

## Privacy

OBEY-X has no ads, no tracking and no account. We don't collect anything about you.

**Stays on your PC**

- Your profiles, combat reports and intel notes, in folders next to `OBEYX.exe`.
- Your EVE logins and your Claude API key, if you add them. Both are encrypted for your Windows account.
- Backups of your EVE settings. They can hold chat channel passwords, so don't share them.

**Read on your PC**

- EVE's game and chat logs, for the HUD, Combat Logs and Intel.
- The clipboard, to spot a pilot list or structure copied from EVE. Other text is ignored. Turn it off with **Watch the Clipboard** in the Intel settings.

**Sent over the internet**

| Service | What for | When |
|---|---|---|
| EVE Online (CCP) | Pilot, system and market lookups, pictures, and your linked characters | Intel, map and market features; characters only if you link them |
| zKillboard | Kills for the systems and pilots you look at, and the live kill feed | While **zKillboard** is on in the Intel settings |
| EVE Ref | Public history files | The map's past hours, and killmail history if you turn it on |
| GitHub | Update check and planet templates | When you use them |
| A raid server | Downloads raid history; nothing about you is sent | Only if you paste a raid server link |
| Claude (Anthropic) | Your question and the OBEY-X data needed to answer it, which can include pilot names | Only if you add your own API key and ask something. You choose what it can read |

Like any website, these services see your IP address. **Network Intel** in the Intel settings turns off Intel's online lookups.

## Built with AI

OBEY-X was built with the help of AI. Most of its code, design and testing were done by AI coding agents (Claude by Anthropic), directed and reviewed by a human. Every release passes an automated test suite, but please [report anything that looks off](../../issues/new).

## Credits

- Wormhole statics data: [Anoikis](https://anoik.is).

OBEY-X is based on [EVE-APM-Preview](https://github.com/mrmjstc/eve-apm-preview) by mrmjstc (MIT). It uses the Qt framework (LGPL v3). See `LICENSE.txt` in the download.

EVE Online and the EVE logo are the registered trademarks of CCP hf. OBEY-X is not affiliated with or endorsed by CCP hf.
