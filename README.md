# CS2 console commands

Useful Counter-Strike 2 console commands, checked against the CS2 game files (patch 1.42.0.2, 16 December 2026).

Turn on the console in Settings, Game, Enable Developer Console, then open it with the `~` key.

- **Old config not working?** See [47 commands that no longer work in CS2](removed-commands.md) and what to use instead.
- **Want to practice?** Get the ready-made [CS2 practice configs](https://github.com/consolecs/cs2-practice-config).

## Basics

| Command | What it does |
| --- | --- |
| `cl_showfps 1` | Shows your FPS |
| `cl_hud_telemetry_ping_show 2` | Keeps your ping on screen |
| `fps_max 0` | Removes the frame limit |
| `bind mwheeldown +jump` | Jump with the scroll wheel |

## Crosshair

Valve rebuilt the crosshair in September 2026, so these names replaced `cl_crosshairsize`, `cl_crosshairgap` and others.

| Command | What it does |
| --- | --- |
| `cl_crosshairstyle 4` | Crosshair that does not move |
| `cl_crosshair_length 6` | Line length in pixels |
| `cl_crosshair_gap 3` | Space in the center |
| `cl_crosshair_thickness 1` | Line width in pixels |
| `cl_crosshairdot 0` | No center dot |

[Every crosshair setting explained](https://consolecs.com/cs2-crosshair-settings.html)

## Radar

| Command | What it does |
| --- | --- |
| `cl_radar_scale 0.4` | Shows more of the map. Lower shows more |
| `cl_radar_always_centered 1` | Keeps you in the middle |
| `cl_hud_radar_scale 1` | Size of the radar, 0.8 to 1.3 |

[Radar guide](https://consolecs.com/cs2-radar-settings.html)

## Viewmodel

| Command | What it does |
| --- | --- |
| `viewmodel_presetpos 2` | Classic position. 1 is Desktop |
| `viewmodel_fov 68` | Widest gun view |
| `cl_prefer_lefthanded 1` | Gun in the left hand |
| `switchhands` | Swaps hands during a match |

[Viewmodel guide](https://consolecs.com/cs2-viewmodel-settings.html)

## Jump throw

The old `+jumpthrow` alias no longer works in matchmaking. Since 19 August 2024, CS2 ignores binds that combine jumping with an attack. [How to jump throw by hand](https://consolecs.com/cs2-jump-throw-bind.html).

## Keep your settings

Put the lines you like in `autoexec.cfg` and add `+exec autoexec` to the launch options. [Autoexec guide](https://consolecs.com/cs2-autoexec-setup.html).

## More

[ConsoleCS](https://consolecs.com/) has the full searchable list for CS2 and CS 1.6, a crosshair maker and a 30-second aim test.

Unofficial fan project. Not affiliated with Valve.
