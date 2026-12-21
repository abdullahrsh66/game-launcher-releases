# Game Launcher

One place to start every game on your Windows PC, whichever store it came from.

This page is where you download Game Launcher. It also delivers the launcher's updates. The source code is kept in a separate private repository.

## What it does

- Finds your installed games from Steam, Epic Games, GOG, Xbox / Microsoft Store, Ubisoft Connect, the EA app and Battle.net.
- Finds games with no store in your games folders, such as `C:\Games`, and lets you add any other game by hand, including ones you made yourself.
- Shows cover art, with search, favourites and recently played games.

It doesn't include any games, and it never asks for your store passwords. You sign in once in each store's own app, and Game Launcher opens your games from there.

## Download and install

You need Windows 10 or 11.

1. Open the [latest release](https://github.com/abdullahrsh66/game-launcher-releases/releases/latest).
2. Under **Assets**, download the file that ends in **`-setup.exe`**. You don't need the other files.
3. Run it and follow the steps.

**Windows may show "Windows protected your PC".** That appears because the installer isn't signed with a paid Windows certificate yet. If you downloaded it from this page, click **More info**, then **Run anyway**. If you got it anywhere else, delete it and download it here.

## Updates

Game Launcher checks this page for a new version when it starts. When there is one, it asks before installing it. Each update is signed, and the launcher refuses any update whose signature doesn't match.

## What it sends over the internet

- To find missing cover art, it sends game names or Steam game numbers to Steam.
- To look for updates, it contacts GitHub.

It has no accounts, ads or tracking of its own.

## What the files in a release are

| File | What it's for |
| --- | --- |
| `…-setup.exe` | The installer. This is the one to download. |
| `…-setup.exe.sig` | The signature the launcher uses to check an update. |
| `latest.json` | Tells installed launchers which version is newest. |

## Problems or ideas

[Open an issue](https://github.com/abdullahrsh66/game-launcher-releases/issues) and say which version you have and what happened.
