# Fortnite Lobby Lookup

See who eliminated you — and the rest of the lobby — in one click. Free.

**[Website](https://lobbylookup.com)** · **[⬇ Download the latest version](https://github.com/ip3ngi/lobby-lookup-releases/releases/latest)** (Windows 10/11)

> Unofficial fan tool. Not affiliated with or endorsed by Epic Games.

## Why I built it

I kept getting eliminated and wondering: who was that? Were they on controller? Are they a sweat with thousands of hours, or did I just get unlucky? Finding out was a chore every single time.

**Without Lobby Lookup:**
1. Remember the player's name, or open the replay in Fortnite and scrub through it to find it.
2. Type the name into a tracker website.
3. Hunt for their input (controller or keyboard), hours and wins.
4. Do it all again for their teammates.

**With Lobby Lookup:** one click. That's it.

I built this to solve that problem for myself, and it completely did. Now it's free for everyone.

## What Lobby Lookup does

It automatically reads the replay Fortnite already saved on your PC and shows who eliminated you, their squad, your squad, and the whole lobby, with stats, right on one screen. No remembering names, no hunting through the replay, no websites, no typing.

It never injects anything into Fortnite and never touches the game's files or anti-cheat. It runs on your PC; you don't need an account to use it.

**After a match, you get:**

* A banner naming who eliminated you, and their platform. The killer's row is highlighted. If you won, it says Victory Royale.
* **In Duos, Trios and Squads: the whole squad that eliminated you, plus everyone on your own team**, so you can look up anyone you played with or against.
* Who you eliminated.
* A lobby breakdown: how many real players (by platform — PC, PlayStation, Xbox, Switch, Switch 2, and Mobile), plus bots and NPCs.
* Platform, squad, and kills this match for those players, all from the replay.
* Click a player name to open them on Fortnite Tracker.
* Your own line at the top: name, kills, squad, hours and wins. When Fortnite's log has it, also the match server and your ping.

**Player stats work out of the box: no key, no account, no Discord.** Each player's Battle Royale hours and wins, how they compare to you, and last-used input (KBM, Controller, or Touch, when available) come from the Lobby Lookup stats service (lobbylookup.com), which gets them from [fortnite-api.com](https://fortnite-api.com). Lookups are cached for 6 hours and capped at 150 per hour. (Optional [advanced backup key](#advanced-your-own-stats-key-optional) below.)

**Also in the app:**

* Opens your newest finished replay automatically, and reloads when a new one finishes. Turn on Fortnite → Settings → Game → Replays → Record Replays first (it's off by default).
* **Open replays** lists saved matches, newest first, so you can pick an older one. It also has **Open folder in Explorer**.
* **Delete replays** asks for confirmation before removing the `.replay` files in that folder.
* **Keeps up with Fortnite.** The app updates itself from GitHub (a green **Update now** button pops up when a new version is out). When a Fortnite season or patch changes how replays work, the fix ships through that same one-click update, so you never have to reinstall.
* Custom colors in Settings, with **Reset colors to default**.
* **Support** button at the top (also Settings → **Open Support**): help pages ("Windows protected your PC"), **Report a bug**, **Request a feature**, donate, and a small Testing area.
* **Report a bug** (in Support) saves a log zip to your Desktop and opens a short form on GitHub. The zip never includes your cache, saved settings, or replay files, and personal details are redacted.
* **Request a feature** (in Support) opens a short form on GitHub. Nothing from your PC is attached. Don't paste anything private. No GitHub account? Send the idea to [@ip3ngi](https://x.com/ip3ngi) on X.
* A green **[by ip3ngi](https://x.com/ip3ngi)** link next to the title opens the maker's X profile.
* **Donate** at the top of the window or in Support ([Buy Me a Coffee](https://buymeacoffee.com/ip3ngi)). Completely optional.
* Optional: minimize and close to the system tray.
* **Reset to new user** (small link in Support → Testing) starts over like a fresh install: it removes your settings, cache and log (never your replays).

## What it looks like

![Lobby Lookup main window](screenshots/with-key.png)

(Example screenshots use made-up player names and stats.)

## Install (Windows 10/11, 64-bit)

1. Go to **[Releases](https://github.com/ip3ngi/lobby-lookup-releases/releases/latest)** and download **`FortniteLobbyLookup-win-Setup.exe`**.
2. Run it. It installs just for you (no admin password needed) and starts the app. A Start menu / desktop shortcut is created.
3. **Blue "Windows protected your PC" box?** That's Windows SmartScreen, and it's normal for a new free app. It shows up because the app doesn't have a paid code-signing certificate yet, so Windows doesn't know the publisher ("Unknown publisher"). It is **not** a virus warning. Click **More info**, then **Run anyway**. [See it with pictures](docs/smartscreen.md).
4. In Fortnite turn on **Settings -> Game -> Replays -> Record Replays** (it is off by default). Play a match; the app shows the newest finished one. It also reloads by itself when a new replay finishes.

Is it safe? Yes. Each release lists the SHA-256 fingerprint of the installer, so you can check your download matches the one published here.

Prefer no installer? `FortniteLobbyLookup-win-Portable.zip` runs from any folder (it won't auto-update).

## Updates

When you open the app it checks GitHub quietly. If there is a newer version, a green **Update now** button appears at the top (and the app asks "A new version is available: Update now / Later"). Update now downloads only what changed, installs, and restarts; your settings are kept. You can also use **Settings (the gear) -> Check for updates**, and turn the automatic check off there.

![Update available: the green Update now button](screenshots/update-available.png)

## Advanced: your own stats key (optional)

Almost everyone can skip this. Stats work out of the box with no key, no account and no sign-in. If you ever want a backup for when the Lobby Lookup stats service is busy, there is a small **Advanced: own stats key** link at the very bottom of the Support window. It opens a short guided setup for your own free fortnite-api.com key (a free Discord account is needed there). Step-by-step help: [docs/api-key-help.md](docs/api-key-help.md). Your own key stays on your PC and is never sent to Lobby Lookup.

## Privacy

* Replays are read from your PC and never uploaded.
* To show stats, the app sends the Epic account IDs of the players in your last match to the Lobby Lookup stats server (lobbylookup.com), which looks up their public stats on fortnite-api.com. Nothing else is sent, and the server keeps no history (answers are only held in memory for a few hours). If you added your own backup key and the server can't be reached, the IDs go straight to fortnite-api.com instead.
* The update check contacts GitHub only.
* Settings, cache and a local log live in `%APPDATA%\FortniteLobbyLookup`. The log is only on your PC unless you send a bug report. Report a bug copies a redacted log (no saved key, no Epic account IDs, no Windows user name in paths) into a zip on your Desktop — it does not upload anything by itself.
* Uninstalling the app keeps that folder (so a reinstall keeps your settings). To start over, use Support → Testing → **Reset to new user**, or delete the folder.

## Support

If you find this tool useful and it solves the same problem for you, please consider donating. Donations are never required, but they're always appreciated and help with future updates. Press **Donate** at the top of the window or in Support, or use **[this link](https://buymeacoffee.com/ip3ngi)**.

Thank you for your support!

## Troubleshooting

* *"No replays found"*: turn on Record Replays in Fortnite and finish a match. Replays are in `%LOCALAPPDATA%\FortniteGame\Saved\Demos`.
* *"Newest replay is still being recorded"*: Fortnite is still writing the current match. The app shows the previous one and refreshes when it finishes.
* *A yellow "Format check" banner after a Fortnite update*: Fortnite changed its replay format; some columns may be wrong until the app is updated. Use Check for updates.
* *Stats show a dash, or say "temporarily unavailable"*: the stats service is busy for a moment, or that player's stats are private. Press Refresh in a few minutes.
* *"Windows protected your PC" when installing*: click **More info**, then **Run anyway** ([pictures](docs/smartscreen.md)).
* *Something else went wrong*: **Support** (top of the window) → **Report a bug**. That saves a zip to your Desktop and opens a short form on GitHub. Drag the zip onto the page and describe what happened. Don't paste anything private. If you don't have a GitHub account, send the same zip to [@ip3ngi](https://x.com/ip3ngi) on X.

## License

Fortnite Lobby Lookup is free to download and use. All rights reserved. Not affiliated with Epic Games.
