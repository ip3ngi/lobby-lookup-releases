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

Prefer no installer? `FortniteLobbyLookup-win-Portable.zip` runs from any folder (it won't auto-update).

## Updates

The app checks GitHub for a new version quietly when it starts. You can also open **Settings (the gear) -> Check for updates -> Update now**: it downloads only what changed, installs, and restarts. Your settings and key are kept. You can turn the automatic check off in Settings.

## Optional: get your own free stats key (about 2 minutes)

Without a key the app still shows the whole lobby, kills, squads, platforms and eliminations. A free **fortnite-api.com** key adds *hours played, wins and last-used input* for every player.

1. Open the app -> **Settings (gear)** -> click **Get a free API key for additional stats** (opens <https://dash.fortnite-api.com/account>).
2. **Log in with Discord** and copy your key (it looks like `1a2b3c4d-1234-abcd-5678-1a2b3c4d5e6f`).
3. Paste it into the box in Settings and press **Test**. If it works it is saved and the stats appear.

Your key stays on your PC (`%APPDATA%\FortniteLobbyLookup\apikey.txt`) and is only sent to fortnite-api.com. The app is gentle with the service: one request at a time, results are remembered for 6 hours, and it stops at 150 lookups per hour (the service allows far more, per key). Each person uses their own key, so nobody shares a limit.

## Privacy

* Replays are read from your PC and never uploaded.
* Without a key the app makes no stats requests at all. With a key it sends the Epic account IDs of the players in your last match to fortnite-api.com to get their public stats.
* The update check contacts GitHub only.
* Settings, key and cache live in `%APPDATA%\FortniteLobbyLookup`. Uninstalling the app keeps them; delete that folder to remove everything.

## Support

Enjoying the app? Donations help with future updates and support: **[Donate with PayPal](https://paypal.me/kookiesfit)**. Completely optional.

## Troubleshooting

* *"No replays found"*: turn on Record Replays in Fortnite and finish a match. Replays are in `%LOCALAPPDATA%\FortniteGame\Saved\Demos`.
* *"Newest replay is still being recorded"*: Fortnite is still writing the current match. The app shows the previous one and refreshes when it finishes.
* *A yellow "Format check" banner after a Fortnite update*: Fortnite changed its replay format; some columns may be wrong until the app is updated. Use Check for updates.
* *Stats show a dash*: add a key (above), or the player's stats are private.
