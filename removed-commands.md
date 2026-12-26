# CS2 commands that no longer work

47 old CS:GO and early CS2 commands that are gone, hidden or for developers only, with the replacement where there is one. Checked against the command list in the CS2 game files, patch 1.42.0.2 (16 December 2026).

"Removed" means the name is not in the game files at all. "Hidden" means it is still there, but Valve hides it and the settings menu uses the new one.

## Crosshair

| Old command | Use this instead | In CS2 now |
| --- | --- | --- |
| `cl_crosshairsize` | `cl_crosshair_length` | Hidden |
| `cl_crosshairgap` | `cl_crosshair_gap` | Removed |
| `cl_crosshairthickness` | `cl_crosshair_thickness` | Hidden |
| `cl_crosshairalpha` | `cl_crosshaircolor_a` | Hidden |
| `cl_crosshaircolor` | `cl_crosshaircolor_r`, `cl_crosshaircolor_g`, `cl_crosshaircolor_b` | Removed |
| `cl_crosshairusealpha` | `cl_crosshaircolor_a` | Removed |
| `cl_crosshair_outlinethickness` | `cl_crosshair_drawoutline` | Removed |
| `cl_crosshairgap_useweaponvalue` | No replacement | Removed |
| `cl_fixedcrosshairgap` | No replacement | Removed |

## Gun position and movement

| Old command | Use this instead | In CS2 now |
| --- | --- | --- |
| `cl_righthand` | `cl_prefer_lefthanded` | Removed |
| `viewmodel_recoil` | No replacement | Removed |
| `cl_bobamt_vert` | No replacement | Removed |
| `cl_bobamt_lat` | No replacement | Removed |
| `cl_bob_lower_amt` | No replacement | Removed |
| `cl_viewmodel_shift_left_amt` | No replacement | Removed |
| `cl_viewmodel_shift_right_amt` | No replacement | Removed |

## HUD and names

| Old command | Use this instead | In CS2 now |
| --- | --- | --- |
| `net_graph` | `cl_showfps`, `cl_hud_telemetry_ping_show` | Removed |
| `cq_netgraph` | `cl_showfps`, `cl_hud_telemetry_ping_show` | Removed |
| `cl_hud_background_alpha` | `cl_hud_radar_background_alpha` (radar only) | Removed |
| `cl_teamid_overhead_always` | `cl_teamid_overhead_mode` | Removed |
| `cl_hud_healthammo_style` | No replacement | Removed |
| `cl_hud_playercount_pos` | No replacement | Removed |
| `cl_hud_bomb_under_radar` | No replacement | Removed |
| `cl_showhelp` | `cl_autohelp` | Removed |

## Mouse, video and network

| Old command | Use this instead | In CS2 now |
| --- | --- | --- |
| `m_rawinput` | No replacement | Removed |
| `m_customaccel` | No replacement | Removed |
| `zoom_sensitivity_ratio_mouse` | `zoom_sensitivity_ratio` | Removed |
| `fps_max_menu` | `fps_max_ui` | Removed |
| `mat_queue_mode` | No replacement | Removed |
| `mat_monitorgamma` | `r_fullscreen_gamma` | Removed |
| `r_dynamic` | No replacement | Removed |
| `r_eyegloss` | No replacement | Removed |
| `cl_forcepreload` | No replacement | Removed |
| `cl_cmdrate` | No replacement | Removed |
| `cl_updaterate` | No replacement | Removed |
| `cl_lagcompensation` | No replacement | Removed |
| `cl_predictweapons` | No replacement | Removed |
| `cl_disablehtmlmotd` | No replacement | Removed |
| `cl_downloadfilter` | No replacement | Removed |

## Sound

| Old command | Use this instead | In CS2 now |
| --- | --- | --- |
| `snd_headphone_pan_exponent` | No replacement | Developers only |
| `snd_front_headphone_position` | No replacement | Developers only |
| `snd_headphone_pan_radial_weight` | No replacement | Developers only |

## Practice

| Old command | Use this instead | In CS2 now |
| --- | --- | --- |
| `sv_grenade_trajectory` | `sv_grenade_trajectory_prac_trailtime` | Removed |
| `cl_grenadepreview` | `sv_grenade_trajectory_prac_pipreview` | Removed |
| `weapon_recoil_scale` | No replacement | Removed |
| `view_recoil_tracking` | No replacement | Removed |
| `r_cleardecals` | `cl_removedecals` | Removed |

## Also changed

- Jump throw binds stopped working on 19 August 2024. CS2 ignores binds that combine more than one movement or attack action. [How to jump throw by hand](https://consolecs.com/cs2-jump-throw-bind.html).
- Crosshair codes that start with `CSGO-` no longer import since September 2026. [How the new codes work](https://consolecs.com/cs2-crosshair-codes.html).

This list comes from the [removed commands guide on ConsoleCS](https://consolecs.com/cs2-removed-commands.html). Found one that is missing? Open an issue.
