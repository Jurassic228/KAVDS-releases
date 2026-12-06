# KAVDS

**Kernel for Advanced Vehicle Dynamics Simulation** — by KAMIKAZE

A physics engine for games in which you can drive vehicles.

KAVDS replaces the way a game's vehicles move. The engine calculates the tyres, engine, clutch, gearbox, differentials, weight transfer and the force you feel in the steering wheel. The game only reports what is under the wheels and shows the result.

[Русский](README_RU.md)

## Games

| Game | State |
|---|---|
| Project Zomboid (Build 42) | early version, drivable · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3851900291) |

More games will follow.

## What you get in Project Zomboid

- **Every car has its own physics**: rear-, front- and all-wheel drive, a real clutch (you can stall the engine), a gearbox, weight transfer and tyres that slide.
- **Your devices**: steering wheels with force feedback, pedals, H-shifters, handbrakes, button boxes and gamepads. Bind and test them in one window, KAVDS.exe.
- **In the car**: a steering wheel and gear lever in the cabin, a camera that moves with the car, dashboards.
- **Roads that look like roads**: scanned asphalt and ground, ruts on dirt roads, tyre marks and smoke. This needs the Project Viewpoint mod.
- **Any car can go back to its author's physics** in the menu, at any time.

## What you need

- Windows 10 or 11, 64-bit
- Project Zomboid Build 42 (42.22 or newer)
- The [**ZombieBuddy**](https://steamcommunity.com/sharedfiles/filedetails/?id=3619862853) mod (2.3.0 or newer) from the Steam Workshop
- Optional: the **Project Viewpoint** mod, for the road look

## Install

1. Download `KAVDS-<version>.zip` from [Releases](../../releases) and unpack it anywhere.
2. Start `KAVDS.exe`. Bind your devices on the **Devices** page.
3. On the **Games** page, connect Project Zomboid. KAVDS puts the mod into the game and keeps it up to date.
4. In the game's mod list, switch on **ZombieBuddy** and **KAVDS**. The first time, ZombieBuddy asks you to allow KAVDS. Allow it.
5. Keep `KAVDS.exe` running while you play. In a car, press **F7** for the menu.

**The mod is also in the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3851900291).** You can subscribe to it there instead of step 3, but subscribing alone does nothing: `KAVDS.exe` from this page is still needed, it reads your devices and brings the engine. If you subscribed, do not connect the game on the Games page as well, or you get two copies.

Changing gear needs the clutch, or perfectly matched revs. If you let the clutch out too fast in gear, the engine stalls.

## Problems

Open an [issue](../../issues). Say what you did and what happened, and attach `console.txt` from your `Zomboid` folder.

## Terms

KAVDS is free. You may not change it, or upload it again in whole or in part under any name. You may make profiles, dashboards and road styles for it and share them. The full terms are in [LICENSE.txt](LICENSE.txt).

The scanned asphalt and ground come from [Poly Haven](https://polyhaven.com) (CC0).
