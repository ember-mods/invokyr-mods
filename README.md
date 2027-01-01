# Invokyr Mods

Fan-made mods for the co-op horror game **Invokyr**, and a small Windows app that installs and updates them. Made by **Ember**.

> **Unofficial fan mods. Not made or approved by the makers of Invokyr.**

| Mod | What it does |
|---|---|
| **Words of Power** | Spells you cast by saying them out loud |
| **Poltergeist** | Things to do as a ghost while you're dead |
| **Invokyr VR** (experimental) | Play in VR. Off unless you choose it. Tested only on a Quest 3 with Virtual Desktop |

**In testing, coming later: Dead Man's Dice.** A spooky slot machine for the shop. Pull the bone lever and see what the mouth spits out. It's still being tested, so it isn't in the download yet.

## Playing together? Everyone has to update

Words of Power 3.1.1 and Poltergeist 1.18 don't work properly with older versions. **Everyone in your lobby needs both new versions.** Open the app and press **Update mods**. These two are new and haven't been played with friends yet, so tell us if something is odd.

## Install

1. Download **Invokyr-Mods-1.6.1.zip** from the [newest release](../../releases/latest).
2. Right-click the zip and pick **Extract All**.
3. Close Invokyr, then open **Invokyr Mods.exe** in the new folder. Keep the `Mods` folder next to it.
4. Press **Install the mods** or **Update mods**, then **Play**.

After that, the app tells you when there are new mods. Everyone in a lobby needs the same versions, with the same mods switched on.

**No app?** The zip with **no-app** in its name has the same mods to copy in by hand.

## What the app does on your PC

- Puts the mods into your Invokyr folder. Old ones go to `BepInEx\ModBackup`.
- Gets the mod loader [BepInEx](https://github.com/BepInEx/BepInEx) from its official site if you don't have it, and checks it.
- Looks for new mods on this page, and downloads them only when you press the button. It checks that they come from us and aren't damaged.
- Keeps its colors, choices and last download in `%LOCALAPPDATA%\InvokyrMods`.
- It doesn't collect anything, and has no accounts or ads. Like any website, GitHub sees your internet address when the app looks for updates.

## Windows warnings

The app isn't signed, so Windows may say **"Unknown publisher"**. That only means Windows doesn't know it. Each release lists the SHA-256 of its files, so you can check your download.

If your antivirus says a file is **harmful**, leave it blocked, don't switch the protection off, and tell us.

## Take it off again

Switch the mods off in the app, or switch off "Steam's Play button starts the mods" to get the normal game from Steam. To remove everything, delete `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`, `BepInEx` and `dotnet` from the Invokyr folder. `BepInEx` also holds your mod settings and learned pages.

[Versions](CHANGELOG.md) · [Licenses and credits](LICENSES.md)