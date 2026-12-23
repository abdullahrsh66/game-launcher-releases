# VIST

One place to start every game on your Windows PC, whichever store it came from.

[![Virus scan of the newest release](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fabdullahrsh66%2Fgame-launcher-releases%2Fmain%2Fscans%2Frelease.json)](https://github.com/abdullahrsh66/game-launcher-releases/releases/latest)
[![Virus scan of the newest test build](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fabdullahrsh66%2Fgame-launcher-releases%2Fmain%2Fscans%2Fbeta.json)](https://github.com/abdullahrsh66/game-launcher-releases/releases)

This page is where you download VIST. It also delivers VIST's updates. The source code is kept in a separate private repository.

VIST used to be called Game Launcher. Version 0.3.0 renamed it. If you had Game Launcher, the update replaces it with VIST and keeps your games, settings and sign-ins.

## What it does

- Finds your games from Steam, Epic Games, GOG, Xbox / Microsoft Store, Ubisoft Connect, the EA app, Battle.net, Riot, Rockstar, Amazon Games and itch.io, plus games with no store in your games folders. A **Scan whole PC** button looks everywhere else.
- Lets you add any other game by hand, including ones you made yourself.
- Shows your library with cover art, filters and search. It can also show the games you own but haven't installed.
- Home shows what you played recently, what to continue, free games this week and games that fit the time you have.
- Each game has its own page with an overview, trophies and performance measuring.
- Play time and trophy stats, a yearly recap, a wishlist with prices in Saudi riyals, price history and deal alerts.
- Steam account switching, Epic sign-in and faster Epic downloads, save backups after each session, a tray icon, start with Windows and the Ctrl+Alt+A shortcut to show or hide it.
- Optional rank tracking for VALORANT, Dota 2, Overwatch, Apex Legends and Marvel Rivals.
- English and Arabic.

It doesn't include any games, and it never asks for your store passwords. You sign in once in each store's own app, and VIST opens your games from there. Epic sign-in happens on Epic's own page.

## Download and install

You need Windows 10 or 11.

1. Open the [latest release](https://github.com/abdullahrsh66/game-launcher-releases/releases/latest).
2. Under **Assets**, download the file that ends in **`-setup.exe`**. You don't need the other files.
3. Run it and follow the steps.

**Windows may show "Windows protected your PC".** That appears because the installer isn't signed with a paid Windows certificate yet. If you downloaded it from this page, click **More info**, then **Run anyway**. If you got it anywhere else, delete it and download it here.

**Virus scan.** Each release, test builds included, is scanned by VirusTotal when it comes out. The badge at the top of the release shows how many scanners flagged it and links to the full report for that exact installer. New apps sometimes get a false alarm from one or two of them; the report shows which ones.

## Updates

VIST checks this page for a new version when it starts. With **Install updates automatically** on, which is the default, it downloads the update in the background and installs it at a quiet moment. You can also press **Update now** in Settings. Each update is signed, and VIST refuses any update whose signature doesn't match.

## What it sends over the internet

Used by everyone, unless you turn it off:

| What for | What is sent, and where | Turn it off |
| --- | --- | --- |
| Cover art | Names or Steam app ids of games without a cover, to Steam | Settings > Download missing cover art |
| How long games take | Game names, to HowLongToBeat | Settings > Look up how long games take to beat |
| Games you own but haven't installed | Your Steam ID, to Steam, only when you show uninstalled games | Settings > Ask Steam for my full games list |
| Names of those games, when the full list is off or private | Steam app ids, to Steam | Don't show uninstalled games |
| Trophies | Your Steam ID and the ids of your games, to Steam; the ids of your Epic games, to Epic | Settings > Keep trophies up to date (they are still looked up when you open them or play) |
| Game pages | The game's Steam app id, to Steam, for its description, pictures, trailers and news | Don't open a game's page |
| Wishlists | The Steam IDs of the accounts signed in on this PC and any you add, to Steam | Settings > Use the Steam accounts signed in on this PC |
| Prices | The ids of wishlisted games, to Steam and CheapShark | Settings > Check prices every 6 hours |
| Currency rates for those prices | Nothing about you or your games; it reads open.er-api.com | |
| Where games keep their saves, for save backups | Nothing about you or your games; it downloads a public list from GitHub | Settings > Back up saves after each play session |
| Free games on Home | Nothing about you or your games; it reads Epic's and Steam's public lists | |
| VIST updates | Nothing about you or your games; it reads GitHub's release list | Settings > Check for updates when the launcher starts |

Only used if you set it up yourself:

| What for | What is sent, and where |
| --- | --- |
| Epic sign-in | You sign in on Epic's own page. VIST gets a sign-in token, never your password, and uses it with Epic to list your games |
| Fast Epic downloads | The Legendary tool is downloaded from GitHub and signs in to Epic with your account |
| Performance measuring | The PresentMon tool is downloaded from GitHub; measurements stay on your PC |
| Price history | Ids of wishlisted games and your own key, to IsThereAnyDeal |
| Steam Web API key | Your key and Steam ID, to Steam |
| VALORANT rank | Your Riot sign-in from the running Riot Client, to Riot only |
| Other ranks | Your player name or id to the service for that game: OpenDota (Dota 2), OverFast (Overwatch), Apex Legends Status (Apex) and Marvel Rivals API, the last two with your own key |
| Discord status | The name of the game you're playing, to the Discord app on your PC, which shows it to others |

As with any website, those services also see your internet address.

Your Epic sign-in and any keys you add are kept in Windows Credential Manager. The fast download tool keeps its own Epic sign-in in VIST's data folder. VIST's backups contain none of these.

## What the files in a release are

| File | What it's for |
| --- | --- |
| `…-setup.exe` | The installer. This is the one to download. |
| `…-setup.exe.sig` | The signature VIST uses to check an update. |
| `latest.json` | Tells installed copies which version is newest. |

## Problems or ideas

[Open an issue](https://github.com/abdullahrsh66/game-launcher-releases/issues) and say which version you have and what happened.
