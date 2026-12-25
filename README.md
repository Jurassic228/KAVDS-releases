![KAVDS](guide/en/0_cover.jpg)

# KAVDS: a vehicle physics engine for games

**Kernel for Advanced Vehicle Dynamics Simulation**, by KAMIKAZE · [Русский](README_RU.md)

This is not just a mod. KAVDS is a physics engine that plugs into a game and takes over how its cars move. You drive them with whatever you have: a keyboard, a gamepad, or a steering wheel with pedals, shifter and force feedback.

| Game | State |
|---|---|
| Project Zomboid (Build 42) | early version, drivable · [Steam Workshop: Initial Z](https://steamcommunity.com/sharedfiles/filedetails/?id=3851900291) |

## How to start

You need Windows 10 or 11 (64-bit) and Project Zomboid Build 42.22 or newer. On Linux, see [Linux](#linux-experimental).

### 1. Subscribe to the mods on Steam

[ZombieBuddy](https://steamcommunity.com/sharedfiles/filedetails/?id=3619862853) and [KAVDS](https://steamcommunity.com/sharedfiles/filedetails/?id=3851900291) are both required. In the Steam Workshop the KAVDS mod for Project Zomboid is called **Initial Z**; in the game's mod list it is KAVDS. [Project Viewpoint](https://steamcommunity.com/sharedfiles/filedetails/?id=3809306528) is optional, but recommended.

![Subscribe](guide/en/1_subscribe.jpg)

### 2. Download and start KAVDS.exe

Take `KAVDS-<version>.zip` from [Releases](../../releases/latest), unpack it anywhere and start `KAVDS.exe`. Keep it open while you play; you may minimise it. Without it the cars drive as usual.

![KAVDS.exe](guide/en/2_kavds_exe.jpg)

If you did not subscribe to KAVDS on Steam, press **Connect** on the Games page instead: KAVDS.exe puts the mod into the game itself. Use one way or the other, not both.

### 3. Set up your wheel and pedals

On the **Devices** page press **Set up everything in turn** and do what the app asks. With a gamepad or a keyboard, skip this step.

![Devices](guide/en/3_devices.jpg)

### 4. Switch the mods on in the game

Open **Mods** in the main menu and switch on ZombieBuddy and KAVDS. At the first start ZombieBuddy asks whether KAVDS may run. Tick **Allow** and confirm.

![Mods](guide/en/4_mods.jpg)

### 5. Get in a car and press F7

Choose what you drive with (wheel, gamepad or keyboard) and the driving aids: **Easy**, **Normal** or **Sim** set the gearbox, ABS, TCS and ESC at once, **Set up** opens each of them (H-pattern with a clutch, no clutch, automatic...). If you do not like how a car drives, press **The car's author**: the car goes back to its own physics.

![The menu](guide/en/5_drive.jpg)

With a clutch, let it out gently: too fast, and the engine stalls.

On the keyboard, **Keyboard...** switches on smooth pedals: while you hold W or S the gas and the brake go down bit by bit, as with a foot, so a strong car no longer spins its wheels at the first touch. There you also choose a clutch key (C, Z, X or Alt) for a real H-pattern on the keys.

### 6. Press F8 and build your own track

At the top choose **Rally / offroad** or **Drift pad**. Mark the start and the finish on the map (a pad needs one spot), set the sliders, press **Build**. A drift pad can also take the shape of a known track: DP, KK, YZW, SC, TMD or MH. The **Spectators** button at the top sets up the zombie fans by the road. You can give them your own sounds. Stop by them and honk: one may get in as your co-driver.

![Stages](guide/en/6_stages.jpg)

## Highly recommended

KAVDS works without these mods, but I strongly advise playing with all three.

![Highly recommended](guide/en/7_recommended.jpg)

- **[KI5's vehicle collection](https://steamcommunity.com/sharedfiles/filedetails/?id=2490220997).** Detailed real cars. They are a pleasure to drive with KAVDS.
- **[Project Viewpoint](https://steamcommunity.com/sharedfiles/filedetails/?id=3809306528).** First and third person view. Hills, puddles, replays, the photo mode and the drone need it.
- **[Maskarad's Summer Car](https://steamcommunity.com/sharedfiles/filedetails/?id=3790160840).** Repair the engine part by part. KAVDS feels it: a tired engine pulls less, a worn clutch slips.

## What you get

- **Cars that behave like cars.** Weight, tyres, engine, clutch, gearbox and drivetrain are calculated for every car. They slide, stall and get stuck in mud.
- **Your devices.** Wheels with force feedback, pedals, H-shifters, handbrakes, button boxes, Xbox and DualSense gamepads, a keyboard with smooth pedals.
- **Road, all-terrain and mud tyres.** Change them in F7, Tuning.
- **Track generator.** Rally stages on gravel, sand, clay and mud with jumps, puddles and ruts, or asphalt drift pads with floodlights at night.
- **Cameras.** Cabin, bonnet, bumper and chase views, replays with 16 filters, a drone and a photo mode with presets. Every module can be switched off.

Hills, puddles, replays, the photo mode and the drone need Project Viewpoint. In the usual view from above the ground stays flat.

DLSS 5 in the photo mode is optional and needs an NVIDIA card. KAVDS does not include NVIDIA's file: you have to find `nvngx_dlssnr.dll` yourself and put it into `Zomboid\KAVDS\lab`. Everything else works without it.

## For mod authors: the SDK

Give your car its own physics with one text file, or start from ours: the numbers of every car KAVDS knows are in the package. You can also draw your own dashboards, make road styles, and change a car while it drives from Lua (wear, parts, cargo).

- [Read the guide](sdk/README.md)
- [Download KAVDS_SDK.zip](https://github.com/Jurassic228/KAVDS-releases/releases/download/sdk-2/KAVDS_SDK.zip): the guide, templates, the cars' physics, a working example mod and a checker that test-drives a profile without the game

## Updating

Steam updates the mod by itself. Download the new `KAVDS.exe` from [Releases](../../releases/latest) too: the engine comes with it.

## Linux (experimental)

KAVDS.exe runs on Windows only. For the native Linux version of the game there is the engine file `kavds.so` (mod version 0.7.2 or newer):

1. Download `kavds.so` from [Releases](../../releases/latest).
2. Put it into `~/Zomboid/KAVDS/engine/` (create the folders if they are missing).
3. Start the game. Drive with a keyboard or a gamepad.

It has not been tested on a real Linux machine yet. If it does not work, open an issue and attach `~/Zomboid/console.txt`.

## Problems

Open an [issue](../../issues). Say what you did and what happened, and attach `console.txt` from your `Zomboid` folder.

## Terms

KAVDS is free. You may not change it, or upload it again in whole or in part under any name. You may make profiles, dashboards and road styles for it and share them. The full terms are in [LICENSE.txt](LICENSE.txt). Take `KAVDS.exe` only from this page.

The scanned asphalt and ground come from [Poly Haven](https://polyhaven.com) (CC0).
