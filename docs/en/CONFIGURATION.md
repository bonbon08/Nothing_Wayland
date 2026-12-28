# Configuration

[Deutsch](../KONFIGURATION.md) | **English**

All settings are in **`~/.config/nothing-de/config.json`**. The settings app writes this file. You can also edit it by hand: the shell notices
changes and applies them immediately. It fills in missing keys with the default values (`shell/nothing_de/config.py`, `DEFAULTS`).

## Keys

| Key | Type | Default | Meaning |
|---|---|---|---|
| `theme` | `"dark"` \| `"light"` | `"dark"` | dark or light design |
| `accent` | `"#RRGGBB"` | `"#D71921"` | accent colour |
| `wallpaper` | path | `…/wallpapers/dots-dark.svg` | wallpaper; empty means colour only. A video (`.mp4`, `.webm`, `.mkv`, `.mov`) loops without sound; `live:<scene>` shows a live wallpaper: `live:snow-forest` (snowy forest), `live:blue-hour` (blue hour), `live:black-hole` (event horizon), `live:ember` (embers) |
| `wallpaper_fps` | 10, 20, 30 | `20` | frames per second of a live wallpaper |
| `accent_auto` | bool | `false` | accent colour from the wallpaper: the most striking colour of the image, or for live wallpapers their own. Choosing a colour by hand turns this off |
| `wallpaper_fit` | `"cover"` \| `"contain"` \| `"fill"` | `"cover"` | fill / fit / stretch |
| `background_color` | `"#RRGGBB"` | `"#000000"` | colour behind or instead of the image |
| `workspaces` | 1–10 | `4` | number of workspaces |
| `terminal` | command | `""` | terminal for Super + Enter; empty means automatic (kgx, gnome-terminal, foot, …) |
| `files` | command | `""` | file manager for Super + E; empty means the default app for folders |
| `keyboard.layout` / `.variant` / `.options` | XKB | `"us"`, `""`, `""` | keyboard layout |
| `display.scale` | number, 0.5–4 | `1.0` | scaling of all screens without their own value |
| `form` | `auto`, `phone`, `desktop` | `auto` | interface: `auto` uses the phone view if the first screen is in portrait orientation. `phone` also works on a computer: in landscape, clock and search are to the left of the app grid, app search and control centre keep their desktop width, and with a keyboard connected there is no on-screen keyboard |
| `phone.scale` | number, 0.5–4, or `0` | `0` | scaling in the phone view if no `outputs.<NAME>.scale` is set. `0` calculates it from the pixel density (160 dpi per logical pixel; `2` if the size is unknown), suitable for phones and tablets. Screens with a diagonal of 13" or more (monitors, laptops) and the test window (`WLR_BACKENDS=wayland`) keep `display.scale` |
| `phone.screen_timeout` | seconds | `60` | phone: after this long without a touch, the screen turns off and the phone locks (`0` = never) |
| `phone.auto_rotate` | `true` \| `false` | `true` | phone: rotate the screen with the orientation sensor (always portrait when locked) |
| `phone.wallpaper` | path | `""` | phone: wallpaper behind the app grid, slightly dimmed; empty = black |
| `outputs.<NAME>.scale` | number, 0.5–4 | `display.scale` | scaling of this screen; `NAME` is the connector, such as `DP-1` |
| `outputs.<NAME>.enabled` | bool | `true` | use the screen; the last active one cannot be turned off |
| `bar.clock_24h` | bool | `true` | 24-hour clock |
| `bar.show_seconds` | bool | `false` | seconds in the bar |
| `bar.show_date` | bool | `true` | date in the bar |
| `bar.show_workspaces` | bool | `true` | dots for the workspaces |
| `icons` | `"nothing"` \| `"original"` | `"nothing"` | app icons in dock and app search: single colour on a round base, or original |
| `dock.launcher` | `"left"` \| `"right"` | `"left"` | position of the app search button in the dock |
| `dock.all_monitors` | bool | `false` | dock on every screen instead of only the first |
| `dock.icon_size` | px | `48` | icon size in the dock (maximum; automatically smaller with many apps, at least 24) |
| `dock.pinned` | list of `.desktop` IDs | Files, Firefox, Console, Text Editor, Settings | pinned apps in dock order (also changed by dragging in the dock) |
| `weather.city` / `.lat` / `.lon` | text / number | Berlin | location of the weather widget |
| `widgets` | list | clock, weather, battery, calendar | widgets on the desktop, see below |
| `notes` | text | `""` | contents of the notes widget |
| `photo` | path | `""` | image for the photo widget |
| `dnd` | bool | `false` | *Do not disturb*: hides normal notifications |
| `desktop.visualizer` | `off`, `wave`, `bars`, `dots` | `off` | audio visualiser at the bottom of the screen (wave, bars, dot matrix) |
| `desktop.visualizer_height` | px, 40–600 | `140` | height of the visualiser band |
| `desktop.visualizer_color` | `"#RRGGBB"` | `""` | colour of the band; empty = accent colour |
| `desktop.visualizer_opacity` | 0–1 | `0.9` | opacity of the band |
| `lock.wallpaper` | bool | `true` | the lock screen shows the wallpaper (dimmed) |
| `lock.avatar` | bool | `true` | the lock screen shows the user picture or the initial |
| `lock.media` | bool | `true` | the lock screen shows what is playing below the password field (with controls) |
| `style.radius` | number 0…1.6 | `1.0` | rounding of all corners (0 = square); pills and circles stay round |
| `style.glass` | number 0…0.8 | `0.0` | transparency of widgets, dock, menus and panels |
| `style.font` | `sans`, `mono` | `sans` | font of the shell |
| `splash.enabled` | bool | `true` | start animation (dot logo) once per session; `NOTHING_SPLASH=1` shows it on every start of the shell |
| `splash.greeting` | bool | `true` | the island writes "hallo" after the start animation |
| `eq.enabled` | bool | `false` | system-wide equaliser: creates the output "Nothing Equalizer" through PipeWire (filter-chain) and makes it the default output; off = back to the previous output |
| `eq.gains` | 10 numbers, dB (−12…12) | all `0` | gain for 31, 63, 125, 250, 500 Hz, 1, 2, 4, 8, 16 kHz; changes take effect immediately without dropouts |
| `island.enabled` | bool | `true` | island: black pill below the bar with the current track; under the pointer and on a track change it expands to a card with progress and buttons |
| `dotvis.mode` | `face`, `pulse`, `ripple`, `torus`, `clock`, `ticker` | `face` | mode of the dot visualiser (clicking or scrolling on the widget changes it) |

### Widgets

```json
"widgets": [
  {"type": "clock",    "x": 48,  "y": 72},
  {"type": "weather",  "x": 48,  "y": 260},
  {"type": "notes",    "x": 424, "y": 448}
]
```

`x`/`y` are pixels from the top left corner of the screen. Possible types:

| Type | Size | Widget |
|---|---|---|
| `clock` | wide | dot matrix clock with date |
| `clock-stacked` | small | dot matrix clock, hours above minutes |
| `clock-ring` | small | round clock; the ring fills with the seconds |
| `analog` | small | analogue clock |
| `weather` | small | weather (open-meteo.com) |
| `battery` | small | battery level or "AC" |
| `system` | small | CPU and RAM usage |
| `calendar` | wide | month calendar |
| `notes` | large | notes (the text is saved) |
| `media` | wide | control of the current player (MPRIS) |
| `media-round` | small | round media button: click = play/pause, scroll = change track, ring = progress |
| `visualizer` | wide | audio visualiser as a dot matrix (needs GStreamer or `cava`) |
| `equalizer` | tall | current track with cover, progress and buttons above a 10-band equaliser with presets (Flat, Bass, Treble, Vocal, Pop, Rock, Jazz, Classic). Drag sliders (also across several), scroll, or double-click (= 0 dB) |
| `dot-visualizer` | large, round | dot matrix with six modes: face (looks at the pointer, sings along), pulse, waves in time, torus, clock, ticker with spectrum |
| `cassette` | deck | cassette: the reels turn and the tape winds over with the progress; next to it an oscilloscope and LOW/MID/HIGH. Click = play/pause, scroll = change track |
| `photo` | large | a photo (`photo`) |

Small = 172×172, wide = 360×172, large = 360×360, tall = 360×470, deck = 440×210 pixels.

## Environment variables

| Variable | Effect |
|---|---|
| `NOTHING_WM_SCALE` | initial scaling of all outputs, e.g. `1.5`; `display.scale` and `outputs.<NAME>.scale` override it once the shell is running |
| `XKB_DEFAULT_LAYOUT` / `_VARIANT` / `_OPTIONS` | keyboard layout when the compositor starts |
| `XCURSOR_THEME` / `XCURSOR_SIZE` | mouse pointer |
| `NOTHING_WM_DEBUG=1` | detailed compositor logs |
| `NOTHING_DE_DATA` | different data directory (wallpapers) |
| `NOTHING_NO_GSETTINGS=1` | the shell does not write to GNOME's `color-scheme`/`accent-color` |
| `NOTHING_NO_AUTOSTART=1` | do not start XDG autostart entries |
| `NOTHING_NO_AUDIO=1` | the audio visualiser captures no sound (stays flat) |
| `NOTHING_LAYER_SHELL_LIB` | path to `libgtk4-layer-shell.so` if it is not in `/usr/lib` |

## Installed files

| Path | Contents |
|---|---|
| `$PREFIX/bin/nothing-*` | compositor, session scripts, shell, settings, `nothing-msg` |
| `$PREFIX/share/nothing-de/shell/nothing_de/` | Python package |
| `$PREFIX/share/nothing-de/data/wallpapers/` | included wallpapers |
| `$PREFIX/share/applications/nothing-settings.desktop` | launcher for the settings |
| `/usr/share/wayland-sessions/nothing.desktop` | session entry for the login screen |
| `/usr/share/xdg-desktop-portal/nothing-portals.conf` | portal mapping (gtk, wlr for screenshots) |

## Autostart

When the shell first starts in a session, it starts entries from `~/.config/autostart` and `/etc/xdg/autostart`, provided they apply to the desktop
environment `Nothing` (`OnlyShowIn`/`NotShowIn`) and neither `Hidden=true` nor `X-GNOME-Autostart-enabled=false` is set. The autostart apps from
GNOME stored there therefore apply too; `X-GNOME-Autostart-Delay` is respected.
