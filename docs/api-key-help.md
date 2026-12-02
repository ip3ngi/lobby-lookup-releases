# Advanced: use your own stats key (optional)

**You don't need this.** Lobby Lookup shows every player's hours, wins and controller / keyboard out of the box, with no key, no account and no Discord. This page is only for people who want their own free fortnite-api.com key as a backup for the rare times the Lobby Lookup stats service is busy. It takes about 3 minutes and needs a free Discord account (that is fortnite-api.com's sign-in, not ours).

*Installing and Windows says "Windows protected your PC"? See [SmartScreen: More info → Run anyway](smartscreen.md).*

## ▶ Watch how (1 minute)

<!-- VIDEO: walkthrough clip (50 s, no sound). GitHub does not embed repo-hosted videos inline; the animation below plays on this page; clicking it opens the sharp mp4 (served by jsDelivr from this repo so it plays in the browser; GitHub itself only downloads mp4s). -->
[![1-minute walkthrough: how to get your free Fortnite API key (plays right here)](img/api-key-walkthrough.gif)](https://cdn.jsdelivr.net/gh/ip3ngi/lobby-lookup-releases@702b5cea7fc872694910f99588b5472720bf3329/docs/api-key-walkthrough.mp4)


The animation above plays by itself. For the sharp version: **[Watch the video (plays in your browser)](https://cdn.jsdelivr.net/gh/ip3ngi/lobby-lookup-releases@702b5cea7fc872694910f99588b5472720bf3329/docs/api-key-walkthrough.mp4)** · [Download the video (mp4)](https://github.com/ip3ngi/lobby-lookup-releases/raw/main/docs/api-key-walkthrough.mp4)

*(In the video the numbers start once the key page is open, so its "1" is step 2 below.)*

---

## The steps

In Lobby Lookup, open **Support** (top of the window) and click the small **Advanced: own stats key** link at the very bottom. This window opens.

![The Lobby Lookup setup window](img/wizard.png)

### 1. Click the green "Get my free key" button
It opens the key page, <https://dash.fortnite-api.com/account>, in your browser.

### 2. Click "Login via Discord" and allow it
No Discord account? You can make a free one on that screen.

![Click LOGIN VIA DISCORD](img/step2-login-via-discord.png)

### 3. Be quick: copy the command and join their Discord
A **login code** appears. **It expires in about a minute**, so do steps 3 and 4 right away.

1. Click **COPY COMMAND**. Keep this page open.

   ![Click COPY COMMAND](img/step3-copy-command.png)
2. Click **Join here**.

   ![Click Join here](img/step3-join-here.png)
3. Click **Accept Invite** (joining is free).

   ![Click Accept Invite](img/step3-accept-invite.png)

### 4. In Discord: paste the command in #commands and press Enter
1. Discord opens in the #info channel. Click **#commands** in the list on the left.

   ![Open the #commands channel](img/step4-commands-channel.png)
2. Click the message box at the bottom and press **Ctrl+V**. The `/login code: …` command fills in by itself.

   ![Paste the command](img/step4-paste.png)
3. Press **Enter**. Wait for the reply **"Successfully logged in, you can continue on the dashboard."**

   ![Press Enter and wait for Successfully logged in](img/step4-press-enter.png)

### 5. Go back to the key page and copy your key
Go back to the browser tab with the key page. Your **API key** appears (refresh the page if it doesn't). Click **COPY**.

![Click COPY next to your API key](img/step5-copy-key.png)

Lobby Lookup fills the key in by itself, tests it and shows a green check. Press **Save and continue**. Done!

![Key found and working](img/wizard-key-found.png)

---

## Stuck?

* **"Your login code expired."** You took longer than about a minute. Click **RETRY** on the key page, then do steps 3 and 4 again with the new command.
* **The app says "That's the Discord login command, not your key."** You copied the command. Paste it in Discord's **#commands** channel (step 4), then come back for the key.

  ![The app reminds you where the command goes](img/wizard-login-command.png)
* **The key didn't fill in by itself.** Update to the latest version (2.1.15 fixed a bug where it never filled in). Or click **Paste key** next to the box (or click in the box and press **Ctrl+V**); it tests the key right away.
* **"This key isn't valid."** Copy it again with the **COPY** button, so you get the whole key.
* **Can't find #commands?** Scroll the channel list on the left of the Fortnite-API.com server.
* Still stuck? In Lobby Lookup use **Support → Report a bug**, or message [@ip3ngi](https://x.com/ip3ngi) on X. **Never post your API key** anywhere.

Your key stays on your PC and is only sent to fortnite-api.com. Each person uses their own free key.

[← Back to Lobby Lookup](../README.md)
