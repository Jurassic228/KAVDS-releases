[Русский](README_RU.md) · [Download KAVDS_SDK.zip](https://github.com/Jurassic228/KAVDS-releases/releases/download/sdk-2/KAVDS_SDK.zip)

# KAVDS SDK

KAVDS is a driving physics mod for Project Zomboid B42 (in the Steam Workshop: [Initial Z](https://steamcommunity.com/sharedfiles/filedetails/?id=3851900291)). With this package you can:

1. give **your car** physics of its own with one text file;
2. draw **your own dashboard, map or gauge** in Lua, in a window the player can move, resize and switch off;
3. add **styles of asphalt and ground** to Surface FX: numbers in a text file, or your own GLSL shader;
4. **change a car while it drives** from Lua: power, clutch, gearbox, brakes, tyres, load. For mods with wear, parts or cargo.

From version **0.7.6** on also:

5. make **your own PostFX filter**: with numbers, in a picture editor or with a shader;
6. share **photo presets**;
7. hear from Lua about **events**: drift, jump, hit, gear, start and finish of a stage;
8. put together a **stage recipe**, and give a friend one exact stage as a **code**;
9. give a car **its own sounds**: engine, turbo, tyres, and replace **the sounds of the ground**;
10. bring **your own spectators**: outfits, posters, lines, voices, reactions;
11. write **stories for the zombie co-driver**: who he was, his road stories and how he died.

Much of this needs no code and not even a mod: a text file in a folder, and a second later it is in the game. Older versions of KAVDS just do not notice the new files.

| Without a mod, for yourself | Where it goes |
|---|---|
| physics of a car | `Zomboid/KAVDS_profiles/` |
| surface | `Zomboid/KAVDS_surfaces/` |
| filter | `Zomboid/KAVDS_filters/` |
| photo presets | `Zomboid/KAVDS_photo/` |
| stage recipe | `Zomboid/KAVDS_stages/` |
| sounds | `Zomboid/KAVDS_sounds/` |
| spectators | `Zomboid/KAVDS_fans/` |
| co-driver stories | `Zomboid/KAVDS_mate/` |

The `Zomboid` folder is in your user folder: `C:\Users\name\Zomboid`. KAVDS finds a new folder within ten seconds or so. In a mod the same files lie in `42/media/kavds/`, in the folders `surfaces`, `filters`, `photo`, `stages`, `sounds`, `fans`, `mate`; the physics of cars lies in `kavds` itself.

Your mod does not have to depend on KAVDS. Without KAVDS the game ignores these files, and the car drives as its vehicle script says.

| In the package | What it is |
|---|---|
| `template.ini` | every physics setting, explained |
| `template_surface.ini` | every setting of a surface style, explained |
| `kavds.bat` | finds mistakes in a profile and test-drives the car without the game |
| `profiles/` | the cars KAVDS ships with, to start from |
| `neutral_lut.png` | an untouched table of colours for a filter of yours |
| `example/KAVDS_Example/` | a working mod with a finished example for every section: copy it and change it |
| `tools/` | what the checker needs to run, and `mate_editor.html`, the editor of co-driver stories |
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
| `KAVDS_API.version` | 1; from KAVDS 0.7.6 on 2: there are events (section 7) |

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

## 5. Your own PostFX filters

*From 0.7.6 on.* A filter changes the whole picture, while driving and in the replay. Yours gets a button of its own in the list, in the group "From mods and your folder", and the same sliders as ours.

```
MyMod/42/media/kavds/filters/my_sunset.ini
```

```ini
name     = Sunset drive
name_ru  = Вечерняя поездка
colours  = #2b1430 #a0412c #f08a3c #ffd9a0
base     = cinema
glow     = 160
light    = 12
colour   = 130
frame    = 2.39
text_right_bottom = {speed} KM/H
```

To try it without making a mod, put the file into `Zomboid/KAVDS_filters/`. Save it while you play and the new picture is there a second later, without a restart.

There are three ways, and they can be mixed:

| Way | What it takes | Example |
|---|---|---|
| numbers on top of a filter of ours | `base` and sliders | `example_sunset.ini` |
| a table of colours from a picture editor | `lut` | `example_old_photo.ini` |
| your own shader | `shader` | `example_night_vision.ini` and `.glsl` |

### Lines of the file

| Line | Meaning |
|---|---|
| `name`, `hint`, `effect_name` | name, tip, name of the "Effect" slider; for other languages add `name_ru`, `name_de` and so on |
| `colours` | four colours for the button, `#rrggbb` |
| `base` | the filter of ours to start from: `touge, anime, manga, neon, vhs, cctv, glitch, race, heli, cinema, rally, noir, dawn, arcade, mini, psx` |
| `lut` | table of colours, a PNG beside the file |
| `overlay` | picture on top of everything (PNG with transparency), stretched over the frame |
| `shader` | GLSL file beside it |
| `frame` | shape of the frame: `2.39`, `4:3`, `0` = the whole screen |
| `text_left_top`, `text_right_top`, `text_left_bottom`, `text_right_bottom`, `text_middle` | inscriptions. `{speed}` `{time}` `{clock}` `{date}` `{rpm}` `{gear}` are filled in, `\n` starts a new line |

Sliders: where they stand until the player moves them.

| Slider | Range | Without `base` |
|---|---|---|
| `power` (strength of the filter) | 0..100 | 100 |
| `effect`, `glow`, `colour`, `grain` | 0..200 | 100 |
| `light`, `contrast` | -100..100 | 0 |
| `dark` (dark edges) | 0..200 | 0 |
| `blur` (shutter) | 0..300 | 100 |
| `step` (pictures per second, 0 = all) | 0..60 | 0 |

### A filter from a picture editor (LUT)

1. Take a screenshot of the game and open it in any editor.
2. Paste `neutral_lut.png` from the package on top of it. Do not change its size.
3. Colour the whole picture as you like: curves, hue, contrast. No blur, noise or vignette here: the table keeps only colour.
4. Cut the strip out again, exactly the same pixels, and save it as a PNG beside the `.ini`.
5. Write `lut = name.png`.

Ready-made tables work too: strips of 256 × 16, 1024 × 32, 4096 × 64, or a square of 512 × 512.

### A filter with a shader

The file needs one function: it gets a place on the screen and returns a colour.

```glsl
vec3 picture(vec2 uv, vec2 q) {
    vec3 c = live(uv);
    return mix(c, vec3(luma(c)), iKnob.y);
}
```

`uv` is the place on the screen, 0..1 from the lower left corner. `q` is the same inside the frame. Light, contrast, colour, dark edges and the strength of the filter are added by KAVDS after your function.

| Function | Gives |
|---|---|
| `live(uv)` | the colour the game has drawn |
| `soft(uv, lod)` | the picture blurred; the larger `lod`, the softer |
| `deep(uv)`, `place(uv, deep(uv))` | depth; where in the world this point is |
| `car(place(...))` | true if this point is the car |
| `lamps(uv)`, `lines(uv)` | glow round bright things; long rays |
| `ink(uv, width)` | 1 on the outlines of things |
| `rush(uv, beat, fine)` | speed lines at the edges |
| `gain(want)`, `night(want)` | what to multiply by to lift a night; to darken a day |
| `grain(uv, size, beat)`, `grained(c, n, k)` | noise; noise laid on a colour |
| `luma(c)`, `tint(c, s)`, `bend(c, k)`, `red(c)` | brightness; saturation; contrast; how red it is |
| `hash(vec2)`, `noise(vec2)` | random and smooth, 0..1 |
| `ours(uv, q)` | the picture of the `base` filter, if one is named |
| `graded(c)`, `overlay(q)` | a colour through your `lut`; your `overlay` picture. If you do not call them, KAVDS adds them at the end |
| `sign_(q)` | 0..1: where the inscriptions are. If you do not call it, KAVDS lays them on top in a light colour |

| Number | Meaning |
|---|---|
| `iKnob` | `x` strength, `y` effect, `z` glow, `w` grain; 1 = 100 on the slider |
| `iTime` | seconds |
| `iFast` | speed, 1 = 180 km/h |
| `iJolt` | a blow or hard braking, 0..1 |
| `iSpot` | `xy` is where the car is on the screen |
| `iSize` | width, height, height / 1080, width / height |

A mistake in the shader switches off only this filter, and the picture stays as it is without one. `console.txt` names the file and the line: `filter my.ini (MyMod): switched off: my.glsl line 12 ...`. Fix it, save, and it is tried again.

## 6. Photo presets

*From 0.7.6 on.* A preset is one line in a text file. A file can hold up to a hundred.

```
MyMod/42/media/kavds/photo/my_presets.txt
```

```
Winter morning|film=5,filmpower=70,ev=30,contrast=-10,temp=-35,grain=20
Garage night|film=2,stop=1,contrast=25,flare=50,halo=60,vignette=40
```

You do not have to write them by hand. Make a picture you like in the photo mode, press "Save", and take the line out of `Zomboid/KAVDS/photo_presets.txt`. To share it with a friend, send the file: it goes into `Zomboid/KAVDS_photo/`.

| Name | What | Range |
|---|---|---|
| `film`, `filmpower` | film and its strength | 0..7, 0..100 |
| `ev`, `contrast` | exposure (100 = one stop), contrast | -300..300, -100..100 |
| `light`, `shadow` | bright places, shadows | -100..100 |
| `sat`, `temp`, `tint` | saturation, warmth, tint | -100..100 |
| `stop`, `blades` | aperture and its blades, by their number in the list | 0..10, 0..9 |
| `glow`, `halo`, `flare`, `fringe`, `leak` | glow, halation, flares, colour fringe, light leak | 0..100 |
| `grain`, `vignette` | grain, dark edges | 0..100 |
| `shutter`, `follow` | shutter, and whether it follows the car | as in the window |
| `date` | date in the corner | 0 or 1 |

What you leave out stays as it comes. A preset does not touch the place, the focal length or the focus.

## 7. Events: drift, jump, hit, stage

*From 0.7.6 on.* KAVDS tells your code what has happened. No need to count angles or to look for blows yourself.

```lua
Events.OnGameStart.Add(function()
  if not KAVDS_API or not KAVDS_API.on then return end
  KAVDS_API.on("drift_end", "MyMod", function(e)
    if e.seconds > 3 and not e.spin then
      getPlayer():Say(string.format("%.0f m, %.0f degrees", e.metres, e.angle))
    end
  end)
end)
```

| Function | What it does |
|---|---|
| `KAVDS_API.on(event, mod, fn)` | calls `fn(e)` every time; the same event and mod name again replaces the old function |
| `KAVDS_API.off(event, mod)` | no more calls; `KAVDS_API.off(mod)` for every event |
| `KAVDS_API.on("all", mod, fn)` | all events, the name is in `e.event` |
| `KAVDS_API.car()` | the numbers of the car, as widgets get them (section 2), or `nil` |

| Event | When | What is in `e` |
|---|---|---|
| `enter`, `leave` | got behind the wheel, got out | |
| `engine_start`, `engine_stop`, `stall` | started, switched off, stalled | |
| `shift` | a gear has taken | `from`, `to`, `rpm` |
| `drift_start` | a slide of more than 12° above 22 km/h | `side` (`left` or `right`: where the tail goes), `angle` |
| `drift_switch` | the slide changes sides | `side`, `angle` |
| `drift_end` | the car is straight again | `seconds`, `metres`, `angle` (the largest), `top_kmh`, `spin` (true: it spun round) |
| `jump`, `land` | the wheels leave the ground, and are back; only on stages with land of their own | `land` has `seconds`, `metres`, `take_off_kmh`, `blow` |
| `hit` | a blow | `before_kmh`, `lost_kmh`, `side` (`front`, `back`, `left`, `right`), `power` 0..1 |
| `stage_start` | crossed the start line of a stage from F8 | `stage` (always the same for the same road), `seed`, `metres`, `bends`, `jumps`, `offroad`, `backwards` |
| `stage_finish` | made it to the end | the same and `seconds`, `top_kmh`, `average_kmh` |
| `stage_quit` | gave up | the same and `seconds`, `share` 0..1, `why` (`back`, `left`, `out`) |

Every event also has `event`, `vehicle`, `script`, `x`, `y`, `kmh`, `physics`. With the physics of the game only `enter`, `leave` and the stage events come.

Widgets have two new fields: `car.stage` is how much of the stage is done, 0..1 (-1 = not on a stage), and `car.stageTime` is seconds since the start.

If your function fails, only that function is taken off, and the error is in `console.txt` after `[KAVDS API]`.

The example has two small finished mods: `KAVDS_Example_Drift.lua`, points for drifting, and `KAVDS_Example_Stage.lua`, a stopwatch with the best time of every stage.

## 8. Stage recipes and codes

*From 0.7.6 on.*

### A recipe

A recipe sets all the sliders of the F8 window at once. The player finds it there, under the "Recipes" button.

```
MyMod/42/media/kavds/stages/finland.ini
```

```ini
name          = A thousand jumps
name_ru       = Тысяча прыжков
offroad       = 10
bends         = 25
width         = 7
hills         = 90
jumps         = 100
gravel_packed = 60
gravel_loose  = 30
dirt_dry      = 10
```

| Name | What |
|---|---|
| `offroad` | from rally (0) to off-road (100) |
| `bends`, `hills`, `jumps`, `puddles` | how many bends, crests, jumps, puddles |
| `wild` | trees, bushes and stones beside the road |
| `width` | width in squares, 3..12 |
| `vary` | how much the width changes |
| `shoulders`, `worn` | how dangerous the shoulders are, how worn in the track is |
| `gravel_packed, gravel_loose, gravel_coarse, gravel_wash, dirt_dry, loam_sandy, clay_wet, mud_thick, mud_liquid, sand_loose, sand_quick, tarmac_broken` | how much of each surface. Name one, and there are only the ones you name |

Everything but the width is 0..100. What you leave out stays as the player has it.

Players make recipes right in the window: "Keep as a recipe" puts a file into `Zomboid/KAVDS_stages/`. That file can be sent to a friend or put into a mod.

### A stage code

A recipe is the character of a road. A code is one exact road: the same bends, the same jumps, at the same place of the map.

- "Copy the code" in the F8 window puts the code on the clipboard. Stages that are already built have their own "Code" button.
- "Paste a code" shows that road, ready to build.

A code starts with `KAVDS1.` and fits into one message. Your friend needs the same map and the same version of KAVDS.

## 9. Sounds of the car and of the ground

*From 0.7.6 on.* Engine, turbo, tyres and gear changes from your own recordings. Only the cars you name get them. Cars of other mods are not touched.

```
MyMod/42/media/kavds/sounds/my_roadster.ini
```

```ini
cars        = Base.myRoadster, Base.myRoadsterGT
engine_900  = roadster/idle.ogg
engine_2500 = roadster/mid.ogg
engine_5000 = roadster/high.ogg
coast_3000  = roadster/off.ogg
turbo       = roadster/whistle.ogg
blow_off    = roadster/pshh.ogg
volume      = 90
```

| Line | What |
|---|---|
| `cars` | names of the vehicles, with commas. `*` (every car) is allowed only in the player's own folder |
| `engine_<revs>` | a loop with the throttle open, recorded at these revs; two or three are enough, up to five sound better |
| `coast_<revs>` | a loop with the throttle closed; optional |
| `turbo` | a loop of the whistle, louder with boost |
| `blow_off` | once, when the throttle closes under boost |
| `tyres` | a loop of squealing tyres on a hard road |
| `shift` | once for every gear |
| `volume`, `engine_volume`, `turbo_volume`, `tyres_volume`, `shift_volume` | percent, 0..300 |

What you leave out sounds as before. Formats: ogg, wav, flac, mp3. Use ogg or wav for loops: mp3 leaves a gap at the seam.

**Recording an engine.** Hold the revs steady for two or three seconds, and write them in the name of the line. KAVDS bends the recording to the revs of the moment and fades from one to the next. The loop must close without a click: cut where the wave crosses zero, on a whole number of cycles.

To try it without making a mod, put the files into `Zomboid/KAVDS_sounds/`. The player's volume sliders work on your sounds too. For now only the driver hears them.

### The sounds of the ground

KAVDS makes gravel, earth, asphalt, squeal and blows by itself, without recordings. Each of these sounds can be replaced with a recording of yours. Such a set counts for every car, so it needs no `cars` line.

```ini
roll_gravel     = ground/gravel.ogg
roll_asphalt_50 = ground/road_slow.ogg
roll_asphalt_120 = ground/road_fast.ogg
slide_asphalt   = ground/squeal.ogg
hit_pothole     = ground/hole1.ogg, ground/hole2.ogg
```

| Line | What |
|---|---|
| `roll_<surface>` | a loop: the tyres roll |
| `roll_<surface>_<km/h>` | the same, recorded at this speed. Give two or three, and KAVDS fades from one to the next |
| `slide_<surface>` | a loop: the tyres slide or spin; it can have a speed too, the speed of the slide |
| `hit_<what>` | once; of several with commas one is taken by chance |
| `roll_volume`, `slide_volume`, `hit_volume` | percent, 0..300 |

- **Surfaces:** `asphalt, concrete, gravel, sand, grass, dirt, mud, railway, snow`. More exactly, for stages: `gravel_packed, gravel_loose, gravel_coarse, gravel_wash, dirt_dry, loam_sandy, clay_wet, mud_thick, mud_liquid, sand_loose, sand_quick, tarmac_broken`.
- **Only for `roll_`:** `bush` and `tall_grass` along the sides of the car, `wet` for wet asphalt, `water` for driving through water.
- **Blows:** `stone, clod, crack, pothole, manhole, bump, sleeper, rail, splash`.

If the exact surface is missing, the nearest one is taken: `gravel` for `gravel_loose`, `mud` and then `dirt` for `mud_thick`. What you do not name at all sounds as before. If several sets have the same surface, the player's own folder counts, then the first mod in the list. `tyres` in the file of a car comes before `slide_asphalt`.

The example has a finished set of real recordings: `example_ground.ini`.

## 10. Your own spectators

*From 0.7.6 on.* One file is one sort of people beside the stages: what they wear, what they hold, what they say and how they cheer.

```
MyMod/42/media/kavds/fans/drift_club.ini
```

```ini
share          = 30
together       = yes
behaviour      = jumpers, shouters
outfits        = Punk, Rocker, Young
right_hand     = Base.MyPoster
hold           = up
say_near       = GOOO! | FULL THROTTLE!
say_near_ru    = ДАВАЙ! | ТАПКУ В ПОЛ!
do_drift_start = cheer, fist, jump
do_hit         = cover, back
sound_near     = voices/horn.ogg
```

| Line | What |
|---|---|
| `share` | how many of all the spectators they are, %; 25 if left out. If all mods together want more than 100, each gets its part |
| `together` | `yes`: they stand in whole groups |
| `dates` | `12-20..01-14` (month-day): they come only on these days, across the New Year too; always if left out. From version 0.7.6 |
| `behaviour` | character: `lookers` (watch), `shouters` (shout), `camera` (film), `beer` (with a can), `calm`, `jumpers` (jump) |
| `outfits` | outfits of the game, or your own |
| `women` | share of women, %; if left out, as the player has chosen |
| `right_hand`, `left_hand` | a model from `media/scripts`; `none` is an empty hand |
| `hold` | `up`, `chest`, `low`: held upright and facing the road; `down`: as it lies in the hand |
| `say_<moment>` | lines over the head, with a vertical bar between variants; in another language `say_<moment>_ru` |
| `colour`, `talk` | colour of the lines, `#rrggbb`; how often they speak, % |
| `sound_<moment>` | sounds beside the file, with commas |
| `volume` | volume of the sounds, 0..200 |
| `do_<event>` | what they do, with commas |

**Moments** for `say_` and `sound_`: `comes` (the car is heard), `near` (it rushes by), `gone` (it is away), `bored`, `fear` (jumps out of its way), `any` (always fits). And every event of section 7: `say_drift_start`, `sound_stage_finish`.

**What they can do** in `do_`: `cheer, jump, clap, wave, fist, point, cover, shrug, shout, thumb, nod, back`. Each of them reacts a little later than the others, so a crowd never moves as one.

**A poster.** The handle of the model goes along the Y axis, the hand holds it at zero, and the front looks along the Z axis. A finished one is in the example: `models_X/KAVDS_ExamplePoster.x`, its picture `textures/KAVDS_ExamplePoster.png` (paint over it) and `scripts/KAVDS_Example_Poster.txt`.

How many spectators there are is up to the player, in the F8 window. To try it without making a mod, use `Zomboid/KAVDS_fans/`. Save the file, and the crowd comes together anew. There are no spectators in multiplayer yet.

## 11. Co-driver stories

*From 0.7.6 on.* Honk at the spectators, and one of those nearby may get in beside you: each has a 30 % chance. On the road he tells stories of his life before, and in the end how he became a zombie. Who he was is seen by his clothes. One file is one such man.

```
MyMod/42/media/kavds/mate/firefighter_joe.txt
```

```
# Joe, a fireman from West Point
name_ru = Пожарный
name_en = Fireman
outfits = Fireman, FiremanFullSuit
weight  = 0

[hello]
ru: Привет. Пахнет дымом? Это от меня, не волнуйся.
en: Hi. Smell smoke? That's me, don't worry.

[story]
ru: Снимал я как-то кота с дерева. | Кот слез сам. | А я остался.
en: Once I was getting a cat down from a tree. | The cat came down by itself. | I stayed.

[death]
ru: В июле нас вызвали в Вест-Пойнт: горит аптека. | Горела не аптека. | Кусались.
en: In July they called us to West Point: a pharmacy on fire. | It wasn't the pharmacy. | They were biting.

[drift]
ru: Боком! Как на пожарной лестнице.
en: Sideways! Like on a fire ladder.
```

The name of the file is the name of the man in the code (`firefighter_joe`), so give it one of your own. If two mods have a file of the same name, only one is read, and the log says which was left out.

| Line | What |
|---|---|
| `name_ru`, `name_en` | his name over the subtitles |
| `outfits` | outfits of the game, with commas, as in `media/clothing/clothing.xml`. A spectator in one of them is this man. People in these outfits also stand in the crowd, so the player sees who is who before honking |
| `weight` | how often he is the one when the clothes tell nothing; 10 if left out, `0`: only by his outfits |

Who gets in: first by his outfit; at the New Year the Santas are `santa`; otherwise by chance, with the weights.

**Parts** in square brackets:

| Part | When |
|---|---|
| `[hello]` | once, when he sits down |
| `[story]` | one after another, in an order of his own, with a pause between them |
| `[death]` | once: how he became a zombie. After three stories and four minutes in the car, or when all the stories are told. He remembers that he told it |
| `[drift]`, `[jump]`, `[hit]` | after a drift, a landing, a blow |
| `[start]`, `[finish]`, `[stall]` | start and finish of a stage, a stalled engine |
| `[bye]` | when he gets out |

For a moment he speaks in 65 cases out of 100 and not more often than once in 14 seconds; a story he was telling goes on after it.

**One entry** is a line `ru:` and its `en:` under it. Text after `|` is the next replica: each is shown alone in the subtitles and over his head, up to 11 seconds. Keep a replica under 150 letters. A line starting with `#` is a note. In other languages of the game the `en:` text is shown.

**Common words.** `_all.txt` holds words of any co-driver for `[drift]` … `[bye]`, when his own file has none. A file `_all.txt` in `Zomboid/KAVDS_mate/` replaces ours.

**The editor.** Open `tools/mate_editor.html` in a browser: fields for the lines above, Russian and English side by side, one line one replica. It shows a missing translation and too long replicas, plays a part with the timing of the game, and saves the `.txt`. Drop a file on it to open it.

In the F8 window, on the sounds page, the player chooses whether the co-driver tells stories, how loud his voice is, how often he talks, and how many people of the professions stand in the crowd. To try it without making a mod, use `Zomboid/KAVDS_mate/`: a saved file is read anew at the next co-driver. There is no co-driver in multiplayer yet.

## 12. Terms

Profiles, widgets, dashboards, surface styles, filters, presets, recipes, sounds, spectators and co-driver stories are free to make and to publish, and they are yours. Use only sounds, pictures and models you have the right to use. The KAVDS core may not be changed, copied into other mods or uploaded again. The full text is in `LICENSE.txt`.
