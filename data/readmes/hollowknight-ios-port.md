# Hollow Knight iOS port

This turns your own PC copy of Hollow Knight into an iPhone/iPad app (an IPA) that you sideload. It comes with the Hollow Knight Modding API, so mods from the PC (the same ones Scarab or Lumafly install) work by dropping them into the Files app.

There's no game in this repo. You need to own Hollow Knight on Steam or GOG. The scripts rip your copy into a Unity project, apply the port and build the IPA on your Mac.

```
./setup "/path/to/Hollow Knight"     # once, about an hour
./build                              # makes output/HollowKnight.ipa, 30-45 minutes
```

### Common questions

**Do I need the PC version?** Yes, the Windows files (Steam or GOG). The Mac, Switch and console versions can't be used.

**How do I add mods?** Tap **MODS** on the title screen, then **ADD MODS** and pick the mod's PC download (the .zip or the .dll) from the Files app. The same screen turns mods off and on and deletes them. Or do it by hand: put each mod in its own folder in `Files > On My iPhone > Hollow Knight > Mods` (`Mods/Benchwarp/Benchwarp.dll`), and move a folder into `Mods/Disabled` to turn it off. Either way, restart the game afterwards. No rebuild needed.

**How do I add Custom Knight skins?** MODS > **GET SKINS** downloads and installs Custom Knight (the skin mod). After that the button is **ADD SKINS**: pick the skin's zip (ADD MODS takes skin zips too). It goes into Custom Knight's `Skins` folder by itself, and a zip with several skins in it works too. Restart, then choose the skin in Custom Knight's menu. Custom Knight's "generate default skin" option is always off on iPhone: copying the Knight's textures ran the game out of memory.

**Which mods work?** Most of them. Tested: Randomizer 4, ItemChanger, MenuChanger, Benchwarp, DebugMod, QoL, HKMP. MonoMod `IL.` hooks (mods editing the game's code directly) run too, as interpreted copies of the edited methods. The game's code in this port is rebuilt from a decompiled copy, though, so now and then a hook's search pattern doesn't match it. That hook is skipped and listed in `ModLog.txt` next to the Mods folder, and the rest of the mod works.

**Can I play multiplayer?** Yes, with [HKMP](https://github.com/Extremelyd1/HKMP). Download `HKMP.zip` from [HKMP's releases](https://github.com/Extremelyd1/HKMP/releases/latest) and add it with MODS > ADD MODS. Restart, load a save and pause: HKMP's panel is on the right.
- **Hosting:** type a username and tap **Start Hosting**. Friends on the same Wi-Fi type your phone's IP address (Settings > Wi-Fi > the network > IP Address) and the port (26950 unless you changed it), then **Connect**. iOS asks once for permission to use the local network.
- **Over the internet:** HKMP has no lobby codes, so the host needs UDP port 26950 forwarded on their router, or everyone uses a VPN like Tailscale and connects to the host's Tailscale address. A PC can also run HKMP's own server program and everyone joins that.
- Everyone needs the same HKMP version and the same HKMP addons (they're added with ADD MODS like other mods). PC and iPhone players can play together. The host's game is the server, so the others drop out when the host quits.

**What about Pale Court?** Add it like any other mod (with its dependencies FrogCore, SFCore and Vasi already built in, Pale Court's own zip is all you need). Its art comes in Unity asset bundles made for PC, which an iPhone can't load, so `./build` converts them for iOS and puts them in the app; that adds about half an hour to the first build and a few hundred MB to the IPA. This works for Pale Court 1.1.1.7 (Mac, Windows or Linux download). Other mods with asset bundles of their own can be added to `modding/mod-assets.txt` the same way; ModLog.txt names any mod whose bundles weren't converted.

**Do I have to install Satchel, Vasi, etc.?** No. These libraries are built into the app: Satchel, Vasi, SFCore, WavLib, MagicUI, HKMirror, Osmi, KorzUtils, FrogCore, MenuChanger and ItemChanger. If you copy one of them into Mods anyway, it's ignored. Anything else a mod needs goes in Mods like a normal mod. Randomizer 4, for example, also needs RandomizerCore, RandomizerCore.Json, Benchwarp and QoL. If one is missing, the MODS screen says which and the mod isn't loaded (the list of what needs what comes from the Modding API's mod list when you build).

**Where are my saves?** In `Files > Hollow Knight`, the same `user1.dat` files as on PC. You can copy PC saves in and out.

---

## What you need

- **A Mac** with Xcode 16 or newer, preferably Apple Silicon. Building an iPhone app needs Xcode, so Windows and Linux are out.
- **About 60 GB of free space** during setup. Afterwards the project takes about 15 GB, and each build needs another 20 or so while it runs.
- **Hollow Knight for PC** (Windows version), version 1.5.78.11833. That's the current one on Steam and GOG, and the one the Modding API is made for.
- **An iPhone or iPad** on iOS 15 or newer, and an Apple ID to sign the app with (a free one works).
- [Xcode](https://apps.apple.com/app/xcode/id497799835), [Unity Hub](https://unity.com/download) with a free Personal license, and [Sideloadly](https://sideloadly.io).
- [Homebrew](https://brew.sh) and `brew install innoextract`, only if you use the GOG installer.

setup downloads the rest itself: AssetRipper, the Modding API, the .NET 8 SDK (into `~/.dotnet`, no password needed), UnityPy, and Unity 2022.3.62f3 if you don't have it. The first `./build` also downloads HybridCLR and the built-in libraries, so it needs internet.

## Steps

1. **Xcode.** Install it from the App Store, open it once so it finishes installing, then run `xcode-select --install` in Terminal.
2. **Unity.** Install Unity Hub, sign in, and add a free license under Preferences > Licenses. Then install **2022.3.62f3** with **iOS Build Support** (Installs > Install Editor > Archive). setup can also download it for you if you skip that part, but the license has to come from the Hub.
3. **The game files.** Any one of these:
   - GOG: download the Windows **offline backup installer** (`setup_hollow_knight_....exe`) from your library.
   - Steam: let setup fetch it with `./setup --steam your_username`. It asks for your password and Steam Guard code in the terminal.
   - A Windows game folder you already have (the one with `hollow_knight.exe` and `Hollow Knight_Data`). If it has a mod loader installed, that's fine. setup puts its own Modding API over it.
4. **Run setup** from this folder:
   ```
   ./setup ~/Downloads/setup_hollow_knight_1.5.78.11833_\(64bit\)_\(50884\).exe
   ```
   If it stops, it tells you why. Fix that and run the same command again; finished steps are skipped.
5. **Run `./build`.** When it's done, the IPA is in `output/HollowKnight.ipa`.
6. **Install** it with Sideloadly. With a free Apple ID the app expires after 7 days. Reinstalling keeps your saves.

`./build --sim` makes a Simulator version instead, for testing.

## Playing

- On-screen buttons for everything: jump, attack, dash, focus/cast, quick cast, super dash, dream nail, map, inventory and pause. Movement can be a joystick, a D-pad or arrow keys (the gear on the title screen opens the settings).
- **Export controls** and **Import controls** (the gear's settings panel) save the touch button layout as a JSON file and load it back, so a new copy of the app (or another phone) gets your layout without rearranging it. The Silksong port's layout files aren't taken.
- Hold MENU and INV together to rearrange things: drag buttons around, tap one to change what it does or its shape, add or delete buttons. The HUD (masks, soul vessel, geo) can be moved the same way.
- **Ability buttons** in the settings can hide the buttons for abilities you don't have yet. A new save then starts with just the movement control, jump, attack, focus and the menu buttons, and Dash, Quick Cast, Crystal Dash and Dream Nail each appear when that save gets the ability (it reads whichever save you're playing). It's off by default.
- Controllers: pair one in Settings > Bluetooth and it works in the game. Xbox, PlayStation, Switch Pro, Joy-Cons, MFi and clip-on ones like the Backbone all work, with their own button prompts. The touch buttons hide while one is in use. Rumble goes to the controller, or to the phone when playing with touch.
- Tap to skip cutscenes.
- **FN** opens a row of F1-F12 and ESC keys for mods that use keyboard shortcuts (DebugMod's F1 menu, for example).
  To add other keys, open the layout editor (MENU + INV), tap the key bar and pick **ADD KEYS**. Tap any key there to put it on the bar or take it off; tapping a key on the bar lets you move it along or remove it. CustomKnight's skin list, for example, needs **DEL**: add it, then pause and tap FN, DEL.

## Known issues

- With mods that preload objects (Randomizer, some boss mods), startup takes a few seconds longer.
- Now and then an `IL.` hook doesn't match this port's rebuilt game code and that feature is skipped, as described above.
- HKMP's chat needs a keyboard, so it can't be opened on the phone yet.
- Mods with Unity asset bundles of their own (new bosses, areas) need them converted when the app is built, as described for Pale Court above. Without that, those parts of the mod are missing.
- Mods that ship their own native libraries (`.dll` files that aren't .NET, or `.dylib`) can't work on iPhone.

## How it works, briefly

AssetRipper turns the PC game into a Unity project. The port's scripts patch it for iOS: touch controls, the shaders rebuilt for Metal, ASTC textures and the frame rate. Unity 2022 then builds it with IL2CPP. Mods run through [HybridCLR](https://github.com/focus-creative-games/hybridclr), an interpreter for .NET code on iOS. Hooks need the game methods prepared at build time. `On.` hooks and `MonoMod.RuntimeDetour` hooks are rerouted to those spots, since iOS doesn't let apps generate code while running. For `IL.` hooks the mod edits a copy of the method's original code (kept in the app), which then runs through HybridCLR in place of the original.
