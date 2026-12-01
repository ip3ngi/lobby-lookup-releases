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

**Free stats key (needed).** Set up your own free [fortnite-api.com](https://dash.fortnite-api.com/account) key once (about 3 minutes). It gives you each player's Battle Royale hours and wins, how they compare to you, and last-used input (KBM, Controller, or Touch, when the API has it). Lookups are cached for 6 hours and capped at 150 per hour. The first time you open the app, a short setup walks you through getting one (steps are also below).

**Also in the app:**

* Opens your newest finished replay automatically, and reloads when a new one finishes. Turn on Fortnite → Settings → Game → Replays → Record Replays first (it's off by default).
* **Open replays** lists saved matches, newest first, so you can pick an older one. It also has **Open folder in Explorer**.
* **Delete replays** asks for confirmation before removing the `.replay` files in that folder.
* **Keeps up with Fortnite.** The app updates itself from GitHub (a green **Update now** button pops up when a new version is out). When a Fortnite season or patch changes how replays work, the fix ships through that same one-click update, so you never have to reinstall.
* Custom colors in Settings, with **Reset colors to default**.
* **Support** button at the top (also Settings → **Open Support**): help pages (key setup, video, "Windows protected your PC"), **Report a bug**, donate, and a small Testing area.
* **Report a bug** (in Support) saves a log zip to your Desktop and opens a short form on GitHub. The zip never includes your API key, cache, or replay files.
* A green **[by ip3ngi](https://x.com/ip3ngi)** link next to the title opens the maker's X profile.
* **Donate** at the top of the window or in Support ([Buy Me a Coffee](https://buymeacoffee.com/ip3ngi)). Completely optional.
* Optional: minimize and close to the system tray.
* **Reset to new user** (small link in Support → Testing) starts over like a fresh install: it removes your key, settings, cache and log (never your replays) and reopens the key setup.

## What it looks like

![Lobby Lookup with a free stats key: find a player in this match, your squad, the squad that eliminated you, and every time you were eliminated (1st, 2nd)](screenshots/with-key.png)

(Example screenshots use made-up player names and stats.)

## Install (Windows 10/11, 64-bit)

1. Go to **[Releases](https://github.com/ip3ngi/lobby-lookup-releases/releases/latest)** and download **`FortniteLobbyLookup-win-Setup.exe`**.
2. Run it. It installs just for you (no admin password needed) and starts the app. A Start menu / desktop shortcut is created.
3. **Blue "Windows protected your PC" box?** That's Windows SmartScreen, and it's normal for a new free app. It shows up because the app doesn't have a paid code-signing certificate yet, so Windows doesn't know the publisher ("Unknown publisher"). It is **not** a virus warning. Click **More info**, then **Run anyway**. [See it with pictures](docs/smartscreen.md).
4. In Fortnite turn on **Settings -> Game -> Replays -> Record Replays** (it is off by default). Play a match; the app shows the newest finished one. It also reloads by itself when a new replay finishes.

Is it safe? Yes. Each release lists the SHA-256 fingerprint of the installer, so you can check your download matches the one published here.

Prefer no installer? `FortniteLobbyLookup-win-Portable.zip` runs from any folder (it won't auto-update).

## Updates

When you open the app it checks GitHub quietly. If there is a newer version, a green **Update now** button appears at the top (and the app asks "A new version is available: Update now / Later"). Update now downloads only what changed, installs, and restarts; your settings and key are kept. You can also use **Settings (the gear) -> Check for updates**, and turn the automatic check off there.

![Update available: the green Update now button](screenshots/update-available.png)

## Get your free stats key (needed, about 3 minutes)

Everyone sets up their own free **fortnite-api.com** key once. It's what shows *hours played, wins and last-used input* for every player, so please don't skip it. (Each person needs their own key: keys are tied to your Discord account and each key has its own limit, so one key can't be shared inside the app.)

fortnite-api.com signs you in with **Discord**, so you need a free Discord account (make one at [discord.com](https://discord.com) if you don't have one).

**The first time you open the app it walks you through this.** A short setup window opens with a big **Get my free key** button; after you copy your key it fills it in by itself, tests it and shows a green check. Press **Save and continue** and the stats appear. If you skip it for now, the amber **Set up your free API key** link at the top of the app (or Settings -> **Set up API key step by step**) opens it again.

Doing it by hand:

1. Open the app -> **Settings (the gear)** -> click **Open the key page** (or the green **Set up API key step by step**). It opens <https://dash.fortnite-api.com/account>.
2. Click **Login via Discord** and allow it.
3. A login code appears. It expires in about a minute, so be quick: click **COPY COMMAND**, then **Join here** and **Accept Invite** to join their Discord.
4. In Discord, click **#commands** in the left list, paste the command into the message box and press **Enter**. Wait for "Successfully logged in".
5. Go back to the key page: your **API key** appears (it looks like `1a2b3c4d-1234-abcd-5678-1a2b3c4d5e6f`). Copy it, paste it into Settings and press **Test**. If the page says the code expired, click **RETRY** and repeat steps 3-4.

Stuck? See the [step-by-step help page](docs/api-key-help.md) (also linked from the app: **Stuck? Watch how**).

Your key stays on your PC (`%APPDATA%\FortniteLobbyLookup\apikey.txt`) and is only sent to fortnite-api.com. The app is gentle with the service: one request at a time, results are remembered for 6 hours, and it stops at 150 lookups per hour (the service allows far more, per key). Each person uses their own key, so nobody shares a limit.

## Privacy

* Replays are read from your PC and never uploaded.
* Without a key the app makes no stats requests at all. With a key it sends the Epic account IDs of the players in your last match to fortnite-api.com to get their public stats.
* The update check contacts GitHub only.
* Settings, key, cache and a local log live in `%APPDATA%\FortniteLobbyLookup`. The log is only on your PC unless you send a bug report. Report a bug copies a redacted log (no API key, no Epic account IDs, no Windows user name in paths) into a zip on your Desktop — it does not upload anything by itself.
* Uninstalling the app keeps that folder (so a reinstall keeps your key and settings). To start over, use Support → Testing → **Reset to new user**, or delete the folder.

## Support

If you find this tool useful and it solves the same problem for you, please consider donating. Donations are never required, but they're always appreciated and help with future updates. Press **Donate** at the top of the window or in Support, or use **[this link](https://buymeacoffee.com/ip3ngi)**.

Thank you for your support!

## Troubleshooting

* *"No replays found"*: turn on Record Replays in Fortnite and finish a match. Replays are in `%LOCALAPPDATA%\FortniteGame\Saved\Demos`.
* *"Newest replay is still being recorded"*: Fortnite is still writing the current match. The app shows the previous one and refreshes when it finishes.
* *A yellow "Format check" banner after a Fortnite update*: Fortnite changed its replay format; some columns may be wrong until the app is updated. Use Check for updates.
* *Stats show a dash*: set up your free key (above), or the player's stats are private.
* *"Windows protected your PC" when installing*: click **More info**, then **Run anyway** ([pictures](docs/smartscreen.md)).
* *Something else went wrong*: **Support** (top of the window) → **Report a bug**. That saves a zip to your Desktop and opens a short form on GitHub. Drag the zip onto the page and describe what happened. Don't paste your API key. If you don't have a GitHub account, send the same zip to [@ip3ngi](https://x.com/ip3ngi) on X.

## License

Fortnite Lobby Lookup is free to download and use. All rights reserved. Not affiliated with Epic Games.
