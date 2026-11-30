# Fortnite Lobby Lookup

See what happened in your last Fortnite match in one window: **who eliminated you** (and their squad), **who you eliminated**, your squad, and a **lobby breakdown** (real players by platform, bots, NPCs). Optional: add a free key to also see each player's **hours, wins and last-used input**.

It reads the replay file Fortnite already saves on your PC. Nothing is injected into Fortnite and nothing touches the game's files or anti-cheat.

> Unofficial fan tool. Not affiliated with or endorsed by Epic Games.

## What it looks like

| With a free stats key | Without a key |
|---|---|
| ![With a key](screenshots/with-key.png) | ![Without a key](screenshots/no-key.png) |

(Example screenshots use made-up player names and stats.)

## Install (Windows 10/11, 64-bit)

1. Go to **[Releases](https://github.com/ip3ngi/lobby-lookup-releases/releases/latest)** and download **`FortniteLobbyLookup-win-Setup.exe`**.
2. Run it. It installs just for you (no admin password needed) and starts the app. A Start menu / desktop shortcut is created.
3. **Windows SmartScreen may say "Windows protected your PC / Unknown publisher".** The installer isn't code-signed yet. Click **More info -> Run anyway**. (Brand-new apps show this until Windows has seen enough downloads.)
4. In Fortnite turn on **Settings -> Game -> Replays -> Record Replays** (it is off by default). Play a match; the app shows the newest finished one. It also reloads by itself when a new replay finishes.

**Open replays** (at the top) drops a list of the `.replay` files in that folder so you can pick an older match. It also has **Open folder in Explorer**. This does not freeze the app.

A green **by ip3ngi** link next to the title opens the maker's X profile.

Prefer no installer? `FortniteLobbyLookup-win-Portable.zip` runs from any folder (it won't auto-update).

## Updates

When you open the app it checks GitHub quietly. If there is a newer version, a green **Update now** button appears at the top (and the app asks "A new version is available: Update now / Later"). Update now downloads only what changed, installs, and restarts; your settings and key are kept. You can also use **Settings (the gear) -> Check for updates**, and turn the automatic check off there.

![Update available: the green Update now button](screenshots/update-available.png)

## Optional: get your own free stats key (about 2 minutes)

Without a key the app still shows the whole lobby, kills, squads, platforms and eliminations. A free **fortnite-api.com** key adds *hours played, wins and last-used input* for every player.

fortnite-api.com signs you in with **Discord**, so you need a free Discord account (make one at [discord.com](https://discord.com) if you don't have one).

1. Open the app -> **Settings (the gear)** -> click **Get a free API key for additional stats**. It opens <https://dash.fortnite-api.com/account>.
2. Click **Login via Discord** and sign in / authorize with your Discord account.
3. Once you're signed in, copy your **API key** from that account page (it looks like `1a2b3c4d-1234-abcd-5678-1a2b3c4d5e6f`).
4. Paste it into the box in Settings and press **Test**. If it works it is saved and the stats appear.

Your key stays on your PC (`%APPDATA%\FortniteLobbyLookup\apikey.txt`) and is only sent to fortnite-api.com. The app is gentle with the service: one request at a time, results are remembered for 6 hours, and it stops at 150 lookups per hour (the service allows far more, per key). Each person uses their own key, so nobody shares a limit.

## Privacy

* Replays are read from your PC and never uploaded.
* Without a key the app makes no stats requests at all. With a key it sends the Epic account IDs of the players in your last match to fortnite-api.com to get their public stats.
* The update check contacts GitHub only.
* Settings, key, cache and a local log live in `%APPDATA%\FortniteLobbyLookup`. The log is only on your PC unless you send a bug report. Report a bug copies a redacted log (no API key, no Epic account IDs, no Windows user name in paths) into a zip on your Desktop — it does not upload anything by itself.
* Uninstalling the app keeps that folder; delete it to remove everything.

## Support

Enjoying the app? Donations help with future updates and support. Press **Donate** at the top of the window or in Settings, or use **[this link](https://buymeacoffee.com/ip3ngi)**. Completely optional.

## Troubleshooting

* *"No replays found"*: turn on Record Replays in Fortnite and finish a match. Replays are in `%LOCALAPPDATA%\FortniteGame\Saved\Demos`.
* *"Newest replay is still being recorded"*: Fortnite is still writing the current match. The app shows the previous one and refreshes when it finishes.
* *A yellow "Format check" banner after a Fortnite update*: Fortnite changed its replay format; some columns may be wrong until the app is updated. Use Check for updates.
* *Stats show a dash*: add a key (above), or the player's stats are private.
* *Something else went wrong*: Settings (the gear) → **Report a bug**. That saves a zip to your Desktop and opens a short form on GitHub. Drag the zip onto the page and describe what happened. Don't paste your API key. If you don't have a GitHub account, send the same zip to [@ip3ngi](https://x.com/ip3ngi) on X.

## License

Fortnite Lobby Lookup is free to download and use. All rights reserved. Not affiliated with Epic Games.
