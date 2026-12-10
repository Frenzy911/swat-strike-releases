# SWAT Strike privacy policy

Effective 10 December 2026. This covers the SWAT Strike game for Android and Windows, made by Frenzy911, whether it was installed from Google Play or from this repository's releases.

## The short version

SWAT Strike has no accounts, no ads, no in-app purchases, no analytics and no crash reporting. Your progress stays on your device. Online play goes through Unity's multiplayer services, which need your device's IP address and an anonymous player ID to connect you to a room.

## What stays on your device

The game saves your coins, skins, bags, missions, campaign progress, settings, your chat choices (the word filter, whose messages to show, and the players you blocked) and the player name you choose on the device itself. None of it is sent to us. Uninstalling the game, or clearing its data in Android settings, deletes all of it. There is no copy elsewhere to restore it from.

## Install ID

The first time it runs, the game makes a random install ID (16 characters). It is not tied to an account and says nothing about your device; reinstalling the game, or clearing its data, makes a new one. When you join a room (online or on the same Wi-Fi) it goes to the room's host with your player name, and the host shares it with the other players in the room. When you host a listed online room, it is also part of the room's public listing, alongside your player name, so the game of a player who blocked you can leave your room out of their list. It lets others block you whatever name you use next time, and lets a room keep your place if its host changes. We never receive it.

## Playing online

Online rooms use Unity Gaming Services, run by Unity Technologies:

- **Authentication:** the game signs in anonymously and gets a random player ID. It is not tied to your name, email or phone number.
- **Lobby:** hosting or joining a room sends the room's name and code, its settings and your player name (and, for the host, the install ID), so other players can find and join it.
- **Relay:** match traffic between players passes through Unity's servers, which see your device's IP address while you play.
- **Host migration:** if a room's host leaves, Unity's services pick another player in the room to host it, and that player's game carries the room on from its own copy (player names, install IDs, teams and scores). The services keep only a one-byte marker for this, and nothing once the room closes.

Unity handles that data under its own policy: [Unity Game Player and App User Privacy Policy](https://unity.com/legal/game-player-and-app-user-privacy-policy).

## Playing on the same Wi-Fi

LAN games find each other on your local network. Your player name and the room's details are broadcast to devices on that network. Nothing goes over the internet.

## What other players see

Players in your room see your player name and your fighter, skins and score, plus any chat message you send; their games also receive your install ID (see above). The host's copy of the game passes chat on to the room. Messages are not stored after the match, and we never receive them. Muting and blocking happen only on the device of the player who chooses them: nobody is told, and nothing is sent to us. There is no way to report a player, because there is no server for reports to go to.

## Update check

Copies installed from this repository check once per launch for a newer version by downloading [`version.json`](version.json) from GitHub, which sees your IP address like any web request. Nothing about you is sent. Copies from Google Play skip this check, because Play updates them.

## Children

SWAT Strike is not directed at children under 13, and we do not knowingly collect personal information from anyone.

## Changes and contact

If this policy changes, the new version will be posted here with a new date. For questions, open an issue in this repository: [github.com/Frenzy911/swat-strike-releases/issues](https://github.com/Frenzy911/swat-strike-releases/issues).
