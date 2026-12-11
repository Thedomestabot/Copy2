<h1 align="center">OpenRAC: Going Commando for iPhone and iPad</h1>

<p align="center">
  <strong>Ratchet &amp; Clank: Going Commando on your iPhone and iPad, running natively.</strong><br>
  The PS2 game, decompiled back into C and built for iOS with Metal. Not an emulator.
</p>

<p align="center">
  <a href="https://github.com/Thedomestabot/OpenRAC-iOS/actions/workflows/ios-release.yml"><img src="https://github.com/Thedomestabot/OpenRAC-iOS/actions/workflows/ios-release.yml/badge.svg" alt="iOS IPA build"></a>
  <a href="https://github.com/OpenRAC/OpenRAC"><img src="https://img.shields.io/badge/based%20on-OpenRAC-e8a317" alt="Based on OpenRAC"></a>
  <a href="https://github.com/OpenRAC/rac2-decomp"><img src="https://img.shields.io/badge/decomp-rac2--decomp-e8a317" alt="rac2-decomp"></a>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="port/ios/README.md">Build it yourself</a> ·
  <a href="#add-your-game">Add your game</a> ·
  <a href="#playing">Playing</a> ·
  <a href="#credits">Credits</a>
</p>

## What is this?

This is an iPhone and iPad port of [OpenRAC](https://github.com/OpenRAC/OpenRAC) adapted for **Ratchet & Clank: Going Commando** (using [rac2-decomp](https://github.com/OpenRAC/rac2-decomp), which is 100% matched in C), based on [SubhanHabib/OpenRAC-iOS](https://github.com/SubhanHabib/OpenRAC-iOS). It runs the actual game code natively on your device. No emulator involved.

- **Supported targets:**
  - `rac2-ntsc2` (default): *Going Commando* NTSC-U v2.00 Greatest Hits (`SCUS_972.68`)
  - `rac2-ntsc`: *Going Commando* NTSC-U v1.01 (`SCUS_972.68`)
  - `rac2-pal`: *Ratchet & Clank 2: Locked and Loaded* PAL (`SCES_516.07`)
  - `rac1-ntsc`: *Ratchet & Clank* NTSC-U (`SCUS_971.99`)
- **Game files are not included.** You bring your own disc image (`.iso`) and the app sets it up on your device.

## Install

It's not on the App Store. There are two ways to get it on your iPhone or iPad:

- **Sideload the IPA.** Every build produces `OpenRAC_rac2-ntsc2_<version>_ios.ipa` in [GitHub Actions](https://github.com/Thedomestabot/OpenRAC-iOS/actions/workflows/ios-release.yml) (and on tagged [releases](https://github.com/Thedomestabot/OpenRAC-iOS/releases)). Install it with [AltStore](https://altstore.io), [SideStore](https://sidestore.io) or [Sideloadly](https://sideloadly.io), which sign it with your Apple ID.
- **Build it yourself.** Build it on a Mac and install it signed with your own Apple ID. [port/ios/README.md](port/ios/README.md) walks you through it.

Either way you need iOS 16.6 or newer. On a free Apple ID the app stops opening after 7 days. Re-sign or rebuild it with the same tool/bundle ID, and your saves and game data stay.

## Add your game

You need a disc image of *Ratchet & Clank: Going Commando* matching the build you installed (by default NTSC-U v2.00 Greatest Hits, `SCUS_972.68`) as a `.iso` file, plus about 7–9 GB free on your device during setup.

1. Put your `.iso` on your device (AirDrop, iCloud Drive, Files, or the Finder / Apple Devices app)
2. Open OpenRAC
3. Tap **Choose disc image…** and pick your `.iso`
   - If you copied it into the app's folder (Files → On My iPhone → Ratchet & Clank: Going Commando (NTSC)), you'll get a **Use** button for it instead
4. Wait while it extracts the disc and builds the levels. Keep the app open while it's working (the screen stays on by itself).
5. The game starts when it's done.

If it says it's the wrong disc revision (`setup-error: this disc is rac2/ntsc; this app plays rac2/ntsc2` or vice versa), trigger a build for `rac2-ntsc` or `rac2-pal` from Actions → `ios-release` → **Run workflow**.

If something goes wrong, check `setup.log` in Files → On My iPhone → OpenRAC → `data`.

## Playing

- Hold it sideways
- Touch the screen to bring up the touch controls
- Or connect a controller: MFi, Xbox, DualShock 4 and DualSense all work

## Build it yourself

See [port/ios/README.md](port/ios/README.md). You need a Mac with Xcode and an Apple ID.

For technical details (simulator builds, how the `.ipa` is made, what every flag does), see [docs/port/IOS.md](docs/port/IOS.md).

## Credits

Built on top of [OpenRAC](https://github.com/OpenRAC/OpenRAC) and [SubhanHabib/OpenRAC-iOS](https://github.com/SubhanHabib/OpenRAC-iOS).

Also uses:

- [rac2-decomp](https://github.com/OpenRAC/rac2-decomp), the Going Commando decompilation
- [Lombyte Project](https://github.com/lombyte-project/Lombyte), the Ratchet & Clank NTSC decompilation
- [MoltenVK](https://github.com/KhronosGroup/MoltenVK), to run Vulkan on Metal
- [SDL](https://github.com/libsdl-org/SDL)
- [Python-Apple-support](https://github.com/beeware/Python-Apple-support) by BeeWare, to run the disc setup on the device

**See:** [CREDITS.md](CREDITS.md) · [LICENSE.md](LICENSE.md) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

This is an unofficial fan project. It isn't affiliated with or endorsed by the owners of Ratchet & Clank. All trademarks belong to their owners.
