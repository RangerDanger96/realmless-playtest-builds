# Realmless — Public Alpha

**Realmless v0.1.0-alpha** is available as a Windows playtest build.

## Install and play

1. Open the [latest Realmless release](../../releases/tag/v0.1.0-alpha).
2. Download `RealmlessLauncher-Portable.zip`, extract it, and run `RealmlessLauncher.exe`.
3. The launcher checks this repository for game updates. Click **INSTALL / UPDATE** and then **PLAY REALMLESS**.
4. When the developer publishes a new release, reopen the launcher and install the new version.

**No GitHub login or Unity Editor is required for players.** The first game download is approximately 967 MiB. Extracted game files require additional disk space.

The launcher currently updates the game, not its own executable. For launcher updates, download a fresh launcher ZIP from a newer release.

## Developer notes

The compiled Windows game asset must be named exactly `Realmless-Windows.zip`, with the executable and game data at the archive root. Each new game update needs a fresh GitHub release tag.

This public repository is for **compiled builds only**. Do not commit the Unity project, raw Synty asset packs, source textures/models, `.unitypackage` archives, API keys, or credentials. Keep development sources private.

The game is an alpha and online multiplayer is not yet validated for all networking scenarios. Please report issues to the developer.
