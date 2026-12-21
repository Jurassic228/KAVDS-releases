[Русский](README_RU.md) · [Download KAVDS_SDK.zip](https://github.com/Jurassic228/KAVDS-releases/releases/download/sdk-1/KAVDS_SDK.zip)

# KAVDS SDK

KAVDS is a driving physics mod for Project Zomboid B42 (in the Steam Workshop: [Initial Z](https://steamcommunity.com/sharedfiles/filedetails/?id=3851900291)). With this package you can:

1. give **your car** physics of its own with one text file;
2. draw **your own dashboard, map or gauge** in Lua, in a window the player can move, resize and switch off;
3. add **styles of asphalt and ground** to Surface FX: numbers in a text file, or your own GLSL shader;
4. **change a car while it drives** from Lua: power, clutch, gearbox, brakes, tyres, load. For mods with wear, parts or cargo.

Your mod does not have to depend on KAVDS. Without KAVDS the game ignores these files, and the car drives as its vehicle script says.

| In the package | What it is |
|---|---|
| `template.ini` | every physics setting, explained |
| `template_surface.ini` | every setting of a surface style, explained |
| `kavds.bat` | finds mistakes in a profile and test-drives the car without the game |
| `profiles/` | the cars KAVDS ships with, to start from |
| `example/KAVDS_Example/` | a small working mod: one car, one widget, one dashboard |
| `tools/` | what the checker needs to run |
| `LICENSE.txt` | what is allowed |

## 1. Physics for your car

**Step 1.** Find the name of your vehicle script. For `vehicle myRoadster { ... }` it is `myRoadster`.

**Step 2.** Make a file with this name in your mod:

```
MyMod/42/media/kavds/myRoadster.ini
```

```ini
kavds = 1
#      kg  | front % | hp@rpm   | Nm@rpm   | redline | gears                    | final | wheel radius | CdA  | kind
real = 1200 | 51     | 168@5800 | 222@4300 | 6400    | 3.83 2.20 1.40 1.00 0.81 | 3.73  | 0.305        | 0.72 | street
```

That is already a whole car. Take the numbers from the brochure of the real one: kerb weight, engine power, gearbox ratios. `kind` is one of `classic, street, sport, truck, offroad, heavy`; add `turbo` and `diesel` where they apply. A car that is not rear-wheel drive also gets one of the words from the table below, for example `street fwd`.

| Word | Drive |
|---|---|
| nothing | rear |
| `fwd` | front |
| `awd` | all four, always |
| `awd_rear` | rear, and the front joins by itself when the rear slips (Skyline GT-R) |
| `awd_front` | front, and the rear joins by itself (Golf Syncro) |
| `4x4` | rear, and the driver connects the front axle with a button (pickups, Jeep) |

**Step 3.** Check it. Drop the file on `kavds.bat`:

```
=== myRoadster.ini   for: myRoadster
  rwd, 1280 kg, 51% on the front axle; at the wheels 148 hp @ 5800, 195 Nm @ 4300
  km/h at the limiter in gear 1: 52, 2: 90, 3: 141, 4: 197, 5: 244
  0-100 km/h 9.2 s, top speed 216 km/h
  brakes: 8.7 m/s2 (44 m from 100 km/h); the front wheels lock first, as it should be (at 84% of the pedal)
  handbrake: locks the rear wheels at 36% of the lever
  cornering at 70 km/h: up to 0.97 g, at the limit the nose runs wide (understeer)
  OK
```

Compare 0-100 and top speed with the real car. `ERROR` is a mistake in the file, `look` is a number that seems unusual.

**Step 4.** Drive it. Get into the car and press **F7**: the badge in the upper right shows whose physics is in use. Save the file while driving, and the new values are in the car a second later.

### Going further

Open `template.ini` and copy the lines you want to change. A line of your own always wins over `real` and `base`.

| You want | Write |
|---|---|
| start from a ready car | `base = 90bmwE30` instead of `real` (list: `kavds cars`) |
| one file for several variants | `applies_to = myRoadsterCabrio, myRoadsterGT` |
| many cars, one line each | `media/kavds/cars.ini`, the same format as `profiles/cars.ini` |
| a more lively rear | less `roll_stiffness_front`, or `diff_type = lsd` |
| another kind of drive | `drive_layout = rwd`, `fwd`, `awd` or `4x4`; for `awd` also `awd_front`, `centre_diff` |
| more or less grip | `tyre_mu` |
| smoke from the right place | `exhaust`, if KAVDS did not find your pipe |
| keep the steering wheel of your model | `steering_wheel = 0` |

The checker from a console:

```
kavds check FILE or FOLDER
kavds new myRoadster              makes myRoadster.ini from the template
kavds new myRoadster 90bmwE30     the same, on top of a ready car
kavds cars bmw                    ready cars with "bmw" in the name
kavds keys                        all settings
```

If it cannot find the game, set `PZ_HOME` to the game's folder.

### Whose numbers win

1. the player's own file in `Zomboid/KAVDS_profiles`;
2. a profile from an active mod, that is yours;
3. the one that comes with KAVDS.

If two mods have a file for the same vehicle, the first one in the mod list counts. The player can always switch a car back to the physics of the game in F7.

### Limits today

- Four wheels: cars with more are driven as if they had four.
- Up to 6 forward gears.
- Wheelbase and track come from your 3D model. To set them yourself, write `geometry = profile`.

## 2. Your own widgets and dashboards

A widget is a Lua table with a function that draws. Put it into the queue:

```lua
-- MyMod/42/media/lua/client/MyMod_HUD.lua
KAVDS_HUD_QUEUE = KAVDS_HUD_QUEUE or {}
table.insert(KAVDS_HUD_QUEUE, {
  id = "myMod.speed",
  name = "My speed",
  w = 120, h = 50,
  render = function(ui, car)
    ui:rect(0, 0, 120, 50, {0, 0, 0}, 0.5)
    ui:text(math.floor(car.kmh + 0.5), 60, 8, 32, {1, 1, 1}, "center")
  end })
```

The player finds it in **F7 - dash - Widgets**: on/off, size, and a pin to move it. The place is remembered. Mod order does not matter, and without KAVDS nothing happens.

If your code fails, only your widget is switched off, and the error is in `console.txt` after `[KAVDS HUD]`.

### The table

| Field | Meaning |
|---|---|
| `id` | required, unique: `yourMod.something`, only letters, digits, dots, `_` and `-` |
| `render(ui, car)` | required, called every frame |
| `name`, `author` | `name` is what the player sees in F7; `author` is for your information |
| `w`, `h` | size in your own units; the engine scales them to the screen |
| `place = {x, y}` | where it appears first, 0..1 of the screen |
| `kind = "dash"` | a whole dashboard: replaces the one of KAVDS; only one is shown at a time |
| `on = true` | switched on from the start |
| `show(car)` | optional; return false to hide it for now, for example when parked |
| `file` | path of your Lua file, such as `"media/lua/client/MyMod_HUD.lua"`; then off and on again in F7 reads it anew, without a restart |

### Drawing: `ui`

Coordinates are in your units from the upper left corner. A colour is `{r, g, b}` from 0 to 1, `a` is opacity. Angles are in degrees, clockwise, 0 = right.

| Call | Draws |
|---|---|
| `ui:rect(x, y, w, h, colour, a)` | filled rectangle |
| `ui:border(x, y, w, h, colour, a)` | outline |
| `ui:line(x1, y1, x2, y2, width, colour, a)` | line |
| `ui:quad(x1, y1, x2, y2, x3, y3, x4, y4, colour, a, texture)` | any four corners |
| `ui:arc(cx, cy, r1, r2, from, to, colour, a)` | part of a ring between two radii |
| `ui:disc(cx, cy, r, colour, a)` | circle |
| `ui:needle(cx, cy, angle, length, colour, width, tail)` | needle of a dial |
| `ui:text(text, x, y, size, colour, align, a)` | text; align is `left`, `center` or `right`; returns the width |
| `ui:digits(value, x, y, height, colour, align, a)` | figures of a digital display |
| `ui:image("media/ui/myMod/face.png", x, y, w, h, colour, a)` | picture |
| `ui:roads{...}` | the roads around the car, see below |

| Helper | Does |
|---|---|
| `ui:smooth("name", value, seconds)` | returns a value that follows with a little inertia |
| `ui:button(x, y, w, h, function(ui, car) ... end, "tip")` | a place to click; draw it yourself; returns true under the mouse. Works while the widget is pinned |
| `ui.night` | true when the headlights are on |
| `ui.dt` | seconds since the last frame |

### Road map

The roads come from the game's own street data, so the map works on every map that has `streets.xml`.

```lua
ui:roads{ x = 0, y = 0, w = 200, h = 200, across = 250, round = true, carY = 0.7, colour = {1, 1, 1}, outline = 1.5 }
```

`across` is how many metres fit in the width. `carY` is where the car stands: 0 top, 1 bottom. The car always looks up. The built-in round map is made with this one call: see the end of `KAVDS_HUD.lua` in the KAVDS mod.

### Numbers: `car`

A value can be missing, so write `car.rpm or 0`. Numbers marked * are there only with KAVDS physics; when the player has chosen the physics of the game they are 0 or missing.

| Field | Meaning |
|---|---|
| `kmh` | real speed |
| `dashKmh` * | speed at the gearbox: a real speedometer shows wheelspin |
| `rpm`, `redRpm` * | engine speed, start of the red zone |
| `gear` | -1 reverse, 0 neutral, 1, 2, ... |
| `gears` *, `vmax` * | number of gears, top speed for the choice of a scale |
| `engineOn` * | the engine is running |
| `boost` * | turbo, 0..1 |
| `thr`, `brk`, `clu`, `hb` | pedals and handbrake, 0..1 |
| `steerDeg` | angle of the steering wheel |
| `ffb` *, `ffbClip` * | force on the wheel -1..1, and whether it is at its limit |
| `gLong`, `gLat` * | g-forces: + speeding up, + pushed to the right |
| `drift` *, `yawRate` * | angle of the slide in degrees, turning speed in degrees per second |
| `slip1` ... `slip4` * | how hard each tyre works, 1 = the limit; front left, front right, rear left, rear right |
| `surface` * | what is under the front left wheel |
| `fuel`, `battery` | 0..1 |
| `headlights` | true or false |
| `hp`, `nm`, `mass` * | data of the car |
| `drive` * | `rwd`, `fwd`, `awd` or `4x4` |
| `frontDriven`, `rearDriven` * | which axles the engine turns now |
| `x`, `y`, `heading` | place on the map in squares; direction in radians, 0 = east, clockwise |
| `street` | name of the street, or `""` |
| `script` | full name of the vehicle, such as `Base.myRoadster`: draw different dials for different cars |
| `physics` | `"kavds"` or `"game"` |
| `vehicle` | the game's own `BaseVehicle`, for everything else |
| `api` | version of this interface, now 1 |

### Doing something: `car:act(name)`

`headlights, heater, heater_up, heater_down, radio, window, lockdoors, trunk, lightbar, siren, seats, radial, mechanic, exit`, and `engine`, which switches the engine off.

```lua
ui:button(10, 10, 30, 30, function(ui, car) car:act("headlights") end, "Headlights")
```

## 3. Surface styles

Surface FX draws the asphalt, grass, earth, sand and gravel in its own way. In the KAVDS menu every kind of surface has a list of styles. Your mod can add styles to these lists, with or without a shader.

### A style without code

```
MyMod/42/media/kavds/surfaces/autumn_grass.ini
```

```ini
kind    = grass
name    = Autumn grass
name_ru = Осенняя трава
base    = 1
tint_r  = 1.25
tint_g  = 1.02
tint_b  = 0.70
bare    = 0.45
```

`kind` is `asphalt`, `grass`, `earth`, `sand` or `gravel`. `base` is one of our styles (1..3, in the order of the menu). Your style starts from its numbers, and the holes, manholes, pits and stones on it are the ones of that style. Every number is explained in `template_surface.ini`.

To try a style without making a mod, put it into `Zomboid/KAVDS_surfaces/`. A file saved while you play is on the road a second later.

### A style with a shader

Add `shader = my_style.glsl` and write one GLSL function into that file:

```glsl
void surface(inout Surface s) {
    s.colour *= vec3(1.1, 0.95, 0.8);
}
```

KAVDS calls it for every pixel of the surface of your kind while your style is chosen. It is called after our own work, so `s` already holds what KAVDS has drawn. Change what you want. The light of the sun and of the sky, the shine and the rain are added after your function.

| Read | Meaning |
|---|---|
| `pos` | where the pixel is, in metres on the map (x east, y south); it repeats every 4096 m |
| `kind` | 0 asphalt, 1 grass, 2 earth, 3 sand, 4 gravel |
| `pixel` | how many metres one pixel covers here: hide details smaller than that, `seen(size, s.pixel)` does it |
| `ground` | 0 asphalt .. 1 ground: where the edge of a road meets the grass it is in between |
| `game` | the colour that the game itself has drawn here |
| `way`, `along`, `across`, `half_width` | direction of the road (unit vector in `pos`), metres along it, metres from its middle, half its width; `half_width` < 1 off the roads |
| `wet`, `puddles`, `rain` | 0..1: wet ground, puddles, rain |
| `time` | seconds, for anything that moves |
| `rubber` | 0..1: tyre marks or ruts here |
| `sun`, `sun_dir`, `eye` | strength of the sun, direction to the sun, direction to the camera |
| `relief` | the player's "relief" slider, 0..2: multiply your slopes by it |

| Change | Meaning |
|---|---|
| `colour` | the colour of the surface, 0..1 |
| `shade` | brightness multiplier, 1 = as it is |
| `normal` | which way the surface faces (y is up). `s.normal = tilted(s.normal, slope)` tilts it by a slope: how many metres the height grows for a metre along `pos.x` and `pos.y` |
| `height` | metres up (+) or down (-); water stands in the low places when it rains |
| `rough` | 0 mirror .. 1 matte; -1 = leave ours |
| `metal` | 0..1, for iron lids and plates |
| `water` | 0..1: how much water may stand here; -1 = leave ours |

These functions of ours can be used: `hash(vec2)`, `hash2(vec2)`, random numbers 0..1; `noise(vec2)`, smooth noise 0..1; `clouds(vec2)`, soft spots -1..1; `cells(vec2)`, 1 in the cracks between cells; `seen(size, pixel)`, how much of a pattern of this size is still visible; `bright(vec3)`; `tar(vec3)`, 1 = grey like asphalt, 0 = paint, grass or sand; `tilted(normal, slope)`.

Every style's shader is put into one program, so give your own functions and constants a word of your mod: `myMod_bricks()`, not `bricks()`. If your shader has a mistake, the style is drawn without it, and `console.txt` says which file and which line: `surface styles: the shader did not compile: my_style.glsl line 12 : error ...`. Fix it, save, and it is tried again.

The example mod has both kinds: `example_autumn_grass.ini` and `example_cobbles.ini` with `example_cobbles.glsl`, cobblestones instead of asphalt.

### Limits today

- Surface FX works in the 3D view of Viewpoint. In the game's own view from above there are only tyre marks and smoke.
- No textures of your own yet: patterns are made from the functions above.
- If two mods have a style file of the same name, the first one in the mod list counts.
- The player's choice is remembered by its place in the list: a new mod with styles of the same kind can move it.

## 4. Changing a car while it drives

For mods with wear, parts, fluids, tyre pressure, cargo or tuning. Your Lua code says what is different about this car right now, and the physics takes it on the move: speed, revs and the gear stay as they were. The car's own numbers are never overwritten. Take your values off and it is the old car again.

```lua
if KAVDS_API then
  KAVDS_API.set(vehicle, "MyMod", { power = 0.7, clutch = 0.5, load_kg = 200 })
end
```

| Function | What it does |
|---|---|
| `KAVDS_API.set(vehicle, mod, values)` | all the values of your mod for this car; what you leave out is the car's own again |
| `KAVDS_API.change(vehicle, mod, values)` | only the values you name, the others of your mod stay |
| `KAVDS_API.clear(vehicle, mod)` | takes everything of your mod off |
| `KAVDS_API.get(vehicle, mod)` | what your mod has said, or `nil` |
| `KAVDS_API.base(vehicle)` | the car's own numbers without anybody's changes, or `nil` if it is not being driven with KAVDS physics now: `hp, hpRpm, nm, nmRpm, mass, front, rev_limit, idle, clutch_nm, brake_nm, gear_ratios, final_drive, reverse_ratio, drive, diff` |
| `KAVDS_API.version` | now 1 |

`vehicle` is the game's own `BaseVehicle`, `mod` is any name of yours. Call it as often as you like: the same values again cost nothing. New ones reach the car at most ten times a second.

### Shares: 1 = as it is, 0.7 = 70 %

| Name | Range | What |
|---|---|---|
| `power` | 0..5 | engine torque at all revs |
| `engine_friction` | 0..5 | how hard the engine brakes the car without throttle |
| `clutch` | 0..5 | torque the clutch can hold; below what the engine gives it slips |
| `driveline` | 0..1 | what the gearbox and shafts let through; 0 = broken: the engine runs, the car rolls |
| `brakes`, `brakes_front`, `brakes_rear`, `handbrake` | 0..5 | braking torque |
| `grip`, `grip_fl`, `grip_fr`, `grip_rl`, `grip_rr` | 0.1..2 | tyre grip, all or one: front left, front right, rear left, rear right |
| `springs` | 0.3..4 | less = the body leans and dives more |
| `steering_weight` | 0..5 | weight of the steering wheel |
| `air_drag` | 0..5 | air resistance |

### Numbers

| Name | What |
|---|---|
| `load_kg` | extra weight: cargo, passengers |
| `load_front` | where it lies: 1 = over the front axle, 0 = over the rear one; left out, it is spread like the car's own weight |
| `drag_fl`, `drag_fr`, `drag_rl`, `drag_rr` | extra rolling resistance as a share of the load on that wheel: soft tyre about 0.02, flat about 0.06, bare rim 0.1 and more |
| `rev_limit` | lower rev limit, rpm |
| `gear_ratios` | another gearbox: `{3.8, 2.2, 1.4, 1.0}`, up to 6 gears |
| `final_drive`, `reverse_ratio` | ratios |
| `dead_gears` | gears that no longer take: `{3}`, reverse is `-1` |

### Words

| Name | What |
|---|---|
| `gearbox` | `"h"`, `"seq"` or `"auto"`; if the player has chosen another one for this car in F7, the player's choice counts |
| `drive` | `"rwd"`, `"fwd"`, `"awd"`, `"4x4"` |
| `diff` | `"open"`, `"lsd"`, `"welded"` |

### Good to know

- Several mods at once: shares multiply, loads and drags add up, the lower rev limit counts. Of words, gearboxes and ratios, the one from the mod whose name comes last in the alphabet counts. The gearbox the player has chosen in F7 always wins.
- A mistake in a name or value is written to the game's log once and left out; the car drives on.
- The API is client side. KAVDS counts the physics on the driver's computer, so on a server your mod has to bring its state to the driver's client, for example with `transmitModData`.
- `KAVDS_API.base(vehicle)` answers from 0.7.4 on. In 0.7.3 and older call `KAVDS_API.base()` without the vehicle: it answers for the car being driven.
- Values are not saved. Say them again after loading, when the player gets in.
- From 0.7.4 on KAVDS weighs the trunk, the seats and the people in the car itself, and `KAVDS_API.counts_cargo` is `true`. Then use `load_kg` only for what the game does not know, or it counts twice. In 0.7.3 and older say all of it with `load_kg`.

## 5. Terms

Profiles, widgets, dashboards and surface styles are free to make and to publish, and they are yours. The KAVDS core may not be changed, copied into other mods or uploaded again. The full text is in `LICENSE.txt`.
