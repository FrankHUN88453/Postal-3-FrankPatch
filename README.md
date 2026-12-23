# Postal 3 - FrankPatch

An addon for **Postal III Ultrapatch Angel** that fixes mouse lag, crashes, frame drops and some visual problems. It is one small plugin. It patches the running game in memory and leaves the game's own DLLs alone.

## What is fixed

**Mouse**
- Mouse look uses Raw Input on its own thread, so fast turns no longer lag. Made for high polling rates and tested with an 8000 Hz mouse.

**Crashes**
- Crash while a map or save is loading, if the game had lost the graphics device (for example after switching to another window during start-up).
- Crash or freeze when quitting from the main menu or from a map.
- The causes are described in [CRASHES.md](CRASHES.md).

**Display**
- Borderless window at desktop resolution, so Alt+Tab is instant.

**Frame rate**
- The game searched through every menu panel in every frame. That search is now cached, which removes some of the drops during play.
- `.bik` videos update at most 30 times per second. While a video plays on the whole screen, the game runs at the video's own frame rate.

**Visuals**
- Character shadows follow the sun and are darker and longer. On many maps they pointed straight down and were hardly visible.
- The Dude's legs no longer stick through his coat, even on fast turns. The game has a coat collision, but it was switched off and had two mistakes in its data. This patch replaces it.
- The Dude's left hand stays on the M16 and the other long guns when he changes direction. The game's animations contain a wrong hand correction that threw the hand off the gun, sometimes even behind his back.
- The impact effects of bullets and melee weapons (smoke, chips, sparks, blood) are 75% of their size.

**Sound**
- Fire extinguishers have their sounds: metal impacts when hit, a hiss while leaking (it was the hum of the Segway) and a bang when they explode. The explosion effect is a quarter of its size, it used to fill the whole room. The patch only connects sounds that the game already contains.
- Punching with bare hands no longer makes the smoke, sparks and impact sound of a bullet, nor the hit effect on people. Only the game's own punch sound is heard. Damage and other melee weapons are unchanged.

**HUD**
- Ammo, health, the selected item, the objective list and the notification icon had a fixed pixel size, so they were tiny above 1080p. They now follow the resolution automatically, for example 133% at 2560x1440.

**Memory**
- Checks that `p3.exe` can use 4 GB of memory. The Ultrapatch Angel `p3.exe` I tested already can. If the flag is ever missing, the patch sets it in the file and keeps a backup.

## Requirements

- Windows
- Postal III (Steam)
- [Postal III Ultrapatch Angel](https://github.com/Kizoky/postal-iii-ultrapatch-angel). Tested with v1.3.0 BETA, build 1079. The original game without Ultrapatch Angel is not tested.

There is nothing else to install.

## Install

1. Close the game.
2. Download the zip from [Releases](../../releases).
3. Extract it into the Postal III folder, the one with `p3.exe`. The three files belong in `p3\addons`.
4. Start the game. `p3\addons\frankpatch.log` lists which fixes are on.

The very first start is still in full screen for a moment. From the second start on, the game opens as a window right away.

**Updating from 1.0.0:** delete the old `p3rawinput.*` files from `p3\addons` first. The patch is now called `frankpatch`, and it stays off while the old one is still there.

**Uninstall:** delete the `frankpatch.*` files from `p3\addons`, then choose full screen again in the game's video options if you want it.

## Settings

Most fixes can be switched off in `p3\addons\frankpatch.ini` (0 = off). The left hand, fire extinguisher, punch and impact effect changes have no setting. Restart the game afterwards.

| Setting | What it does |
|---|---|
| `RawInput`, `SkipMouseMessages`, `NoLegacyMouse` | mouse fixes |
| `Borderless` | borderless window |
| `ExitFix` | crashes when quitting |
| `LoadFix` | crash while loading |
| `Patch4GB` | 4 GB check |
| `MenuScanFix` | cached menu search |
| `HudScaleFix` | HUD size follows the resolution automatically |
| `HudScale` | optional extra HUD size in percent, 50-300 |
| `VideoMaxFps`, `VideoLockFps` | video frame rate |
| `DynamicShadows` | shadows |
| `CoatFix`, `CoatRadius` | coat; the radius is in percent |
| `Measure`, `Profile` | diagnostics, off by default |

`Borderless=1` also sets the game's own video option to windowed. It is stored in the registry under `HKCU\Software\Valve\Source\p3\Settings`.

## Known issues

- One of my test starts crashed in `Server.dll` while the map was loading. I have not found the cause, and it did not happen again.
- If you minimise the game during the first seconds of start-up, the picture can stay black. Normal Alt+Tab is fine.
- There is a rare crash in `p3soundchannelsexpanded.dll`, another addon that comes with Ultrapatch Angel. I have not found its cause.
- After a game update a fix may not recognise the code any more. It then turns itself off and says so in the log.

## Build

Open an "x86 Native Tools Command Prompt for VS" and run `build.bat`. The DLL is written to `out\`.

## Credits

This is an unofficial fan patch. Ultrapatch Angel is made by Kizoky and contributors. The patch was written with the help of [Claude Code](https://claude.com/claude-code).
