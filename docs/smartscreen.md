# "Windows protected your PC" when installing? Here's why (and the 2 clicks)

When you run `FortniteLobbyLookup-win-Setup.exe`, Windows may show a blue box that says **"Windows protected your PC"**. This is **Windows SmartScreen**, and it's normal for a new free app.

**Why it pops up:** Lobby Lookup doesn't have a paid code-signing certificate yet, so Windows doesn't recognize the publisher and shows **"Unknown publisher"**. Brand-new apps get this box until Windows has seen enough downloads. **It is not a virus warning.**

**Is the app safe?** Yes. It never injects anything into Fortnite and never touches the game's files or anti-cheat. Every [release](https://github.com/ip3ngi/lobby-lookup-releases/releases/latest) lists the **SHA-256** fingerprint of the installer, so you can check that your download is exactly the one published here.

## The 2 clicks

**1. Click "More info"** (the small link under the text, top left).

![Windows protected your PC: click More info](img/smartscreen-1-more-info.png)

**2. Click "Run anyway"** (bottom right). You'll see *App: FortniteLobbyLookup-win-Setup.exe* and *Publisher: Unknown publisher*.

![Click Run anyway](img/smartscreen-2-run-anyway.png)

That's it. The installer sets the app up just for you (no admin password needed) and opens it. Next, it walks you through your [free stats key](api-key-help.md).

## Want to double-check the download? (optional)

Open PowerShell in your Downloads folder and run:

```
Get-FileHash .\FortniteLobbyLookup-win-Setup.exe -Algorithm SHA256
```

The long number it shows should match the **SHA-256** listed on the release page.

[← Back to Lobby Lookup](../README.md)
