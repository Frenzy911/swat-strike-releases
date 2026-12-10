# SWAT Strike

A 2D side-view team shooter for **Android phones and Windows PCs**. Phones and PCs play together.

**Download:** [the latest release](https://github.com/Frenzy911/swat-strike-releases/releases/latest). Everyone you play with needs the same version: the game tells you when a new one is out.

## Install on Android

1. Open [the latest release](https://github.com/Frenzy911/swat-strike-releases/releases/latest) in **Chrome** (if you came from Facebook or Messenger, tap ⋮ → *Open in Chrome*: the in-app browser often fails to download).
2. Download the `.apk` file and open it.
3. If Android asks, allow **Install unknown apps** for Chrome, then go back and tap **Install**.
4. If **Play Protect** says the app is unrecognised, tap **More details → Install anyway**. It warns about every app that is not from the Play Store.

Installing a new version over the old one keeps your coins, skins and settings.

## Install on Windows

1. Download the `-Windows.zip` from [the latest release](https://github.com/Frenzy911/swat-strike-releases/releases/latest).
2. Right-click it → **Extract All**, then open the `SwatStrike` folder and run **SwatStrike.exe**. (Running it from inside the zip does not work.)
3. If Windows says **"Windows protected your PC"**, click **More info → Run anyway**. It says this about every game that is not from a store.
4. If Windows Firewall asks, tick **Private networks** and allow it, so matches on your home Wi-Fi work.

Keys: A / D move, W or Space jump, S drop down, J / K fire, R reload, Q swap, G grenade, E pick up. A gamepad works too.

## Play together

**Online (anywhere, phones and PCs mixed):** Multiplayer → **Online**.
- One player taps **Host online**. The room shows a **code**; tap **Invite** to send it.
- Everyone else taps **Join**, then picks the room from the list or types the code.
- **If the host leaves,** another player in the room becomes the host and the match carries on after a short countdown, with the same map, scores and time left. The old host can rejoin with the code as a player. If the host only switches to another app for a moment (a call), the room waits up to about two minutes for them before handing over. (A Wi-Fi or hotspot match still ends when its host leaves.)

**Same Wi-Fi or a phone's hotspot (no internet needed):** Multiplayer → **Host** on one device, **Join** on the others (the match shows up by itself, or type the address shown on the host's screen).

**At school:** use **Online** rooms. School and public Wi-Fi often stop devices from seeing each other, so Wi-Fi rooms may not show up there. Online rooms connect the way web pages do, so they usually work on school Wi-Fi, and on mobile data. A phone's own hotspot is the other option: everyone joins the hotspot, then Host / Join.

**If your connection drops mid-match,** the game says so and takes you back: join again with the same code and you take a bot's place in the running match.

Rooms take up to 10 players (5 v 5); empty places can be filled with bots.

**If something goes wrong:** check that everyone has the same version (the version is in the bottom-left corner of the main menu), and that the host's game is still open. "Could not reach the room" usually means the room has closed, because everyone left it: host a new one, or ask for the new code. If a Wi-Fi match can't be found or joined, play an **Online** room instead: some home setups (a PC plugged into a second router, guest Wi-Fi) keep devices from reaching each other.

---

`version.json` is what the game reads on start to tell players a new version is out. Keep `version` in step with the newest release.
