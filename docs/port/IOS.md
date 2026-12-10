# iPhone and iPad

OpenRAC runs on iPhones and iPads with:

- a 64-bit Apple GPU with Metal (every device iOS 16 runs on),
- iOS or iPadOS 16.6 or newer.

The iPhone 8, 8 Plus and X (A11) run iOS 16 but not 17. They are the oldest and
slowest devices the app installs on, and the least tested.

There is no emulation. The app holds the same translated game code as the
desktop build, compiled with Xcode's iOS SDK, and the game data comes from
your own disc. It draws with the Vulkan renderer on Metal
through [MoltenVK](https://github.com/KhronosGroup/MoltenVK) (Apache-2.0),
linked statically into the program (`port/cmake/IOS.cmake`).

## At a glance

- One standalone app per game target (`OpenRAC.app`), with the game's name and
  icon on the home screen.
- Supported targets: `rac2-ntsc2` (*Going Commando* NTSC-U v2.00), `rac2-ntsc`
  (*Going Commando* NTSC-U v1.01), `rac2-pal` (*Locked and Loaded* PAL), and
  `rac1-ntsc` (*Ratchet & Clank* NTSC-U).
- The `.ipa` (`OpenRAC_<game>_<version>_ios.ipa`) has no game data in it: on
  its first start it asks for your `.iso` disc image and sets it up on the
  device (`port/game/common/program/ios_setup.mm`).
- A build of your own can also preload a data folder prepared on a Mac
  (`tools/build_ios.py --data`, or via Files / Finder / Apple Devices).
- Held sideways, full screen; touch controls appear when you touch the screen,
  and MFi, Xbox, DualShock 4, and DualSense controllers work everywhere.
- Saves, settings, and logs live in the app's `Documents` folder, visible in
  Files under On My iPhone → OpenRAC.

## Installing the `.ipa`

iOS installs only signed apps. The release `.ipa` is signed ad hoc; a
sideloading tool re-signs it with your Apple ID and installs it:

- [AltStore](https://altstore.io) or [SideStore](https://sidestore.io)
- [Sideloadly](https://sideloadly.io) (Mac or Windows, over USB)

A free Apple ID expires after 7 days; refreshing/re-signing with the same tool
preserves saves and extracted game data.

## Setting up your disc on the device

1. Place your `.iso` in Files → On My iPhone → OpenRAC (it appears as a **Use**
   button), or tap **Choose disc image…** to pick one from Files / iCloud Drive.
2. The app runs `tools/extractor.py` and `extractor/extract.py port --jobs 1`
   in-process via embedded CPython (`Python-Apple-support` 3.14).
3. Once `Documents/data/iso_data/<game>/SYSTEM.CNF`, `sectors.tsv`, and
   `Documents/data/port/<version>/levels-*.json` exist, the game launches.

Logs from setup are written to `Documents/data/setup.log`.

## Building

On a Mac with Xcode, CMake 3.24+, Ninja, and Python 3.14:

```bash
git submodule update --init --depth 1 -- games/rac2/decomp
python3 tools/sources.py apply rac2/decomp
```

Simulator build with pre-extracted data:

```bash
python3 tools/build_ios.py rac2-ntsc2 --install --data ~/openrac-data --launch
```

Device build with on-device setup:

```bash
python3 tools/build_ios.py rac2-ntsc2 --device --setup --install --bundle-id com.example.openrac
```

Ad-hoc `.ipa` for sideloading:

```bash
python3 tools/build_ios.py rac2-ntsc2 --device --ipa build/ios/ipa/OpenRAC.ipa
```

Manual CMake presets (`ios-simulator` / `ios-device`):

```bash
cd port
export OPENRAC_MOLTENVK_XCFRAMEWORK=/path/to/MoltenVK/MoltenVK/static/MoltenVK.xcframework
cmake --preset ios-simulator -DPython3_EXECUTABLE=$(command -v python3) -DOPENRAC_IOS_GAME=rac2-ntsc2
cmake --build build/ios-simulator --target openrac-rac2-ntsc2
```
