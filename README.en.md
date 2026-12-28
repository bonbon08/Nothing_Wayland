# Nothing Desktop

[Deutsch](README.md) | **English**

A Wayland desktop environment in the style of **Nothing OS**. It is laid out like macOS: a bar at the
top, a dock at the bottom and a desktop with widgets in between. X11 programs run through **XWayland**.

![Desktop with widgets](docs/screenshots/desktop.png)

| Windows (Wayland + X11) | Light theme, blue accent colour |
|---|---|
| ![Windows](docs/screenshots/windows.png) | ![Light](docs/screenshots/light.png) |
| **App search** (Super + Space) | **Control centre** (Super + A) |
| ![App search](docs/screenshots/launcher.png) | ![Control centre](docs/screenshots/control.png) |
| **Settings** | **Online accounts** (Google, Microsoft, Nextcloud …) |
| ![Settings](docs/screenshots/settings-appearance.png) | ![Online accounts](docs/screenshots/settings-accounts.png) |
| **Audio visualizer, round widgets, wave wallpaper** | **Lock screen with wallpaper and user picture** |
| ![Visualizer](docs/screenshots/visualizer.png) | ![Lock screen](docs/screenshots/lock-wallpaper.png) |

More pictures are in [docs/screenshots](docs/screenshots/).

## Features

- **Its own Wayland compositor** (`nothing-wm`, C, wlroots 0.20) with XWayland, virtual workspaces, drag
  and drop between apps, lock screen (ext-session-lock), screenshots (screencopy) and clipboard protocols.
- **Nothing-style design:** black and white, dot-matrix digits (drawn by the shell, no font needed), round
  cards, labels in monospaced capitals. Light and dark themes.
- **Selectable accent colour:** nine presets or your own. It applies to the shell, X11 title bars and
  libadwaita apps.
- **Wallpapers:** included Nothing designs, system wallpapers or your own picture.
- **Widgets:** several clocks (dot matrix, stacked, ring, analogue), weather (open-meteo, no account),
  battery, system (CPU/RAM), calendar, notes, media (MPRIS), audio visualizer and photo. They can be moved freely.
- **Audio visualizer:** optionally, a band at the bottom of the screen behind the dock moves to the music, as a
  wave, bars or dot matrix. The sound of all apps is captured through GStreamer or `cava`.
- **Music:** system-wide **10-band equalizer** through PipeWire with presets, a round **dot visualizer** with six
  modes, a **cassette deck**, the **Island** (a black pill below the bar showing the current track, which opens
  on hover for music controls and audio output devices), and the **Visualizer** app with six scenes.
- **Session start:** the dot logo assembles itself from flying dots, then the Island writes a handwritten "hallo".
- **Themes:** templates that set colour, wallpaper, corners, transparency, font and the look of the music widgets
  at once. There is a random theme, and a **theme code** lets you copy and share a look.
- **Wallpaper carousel** (Super + Shift + W): all wallpapers as cards in a row, with tabs for pictures, photos and live.
- **Live wallpapers:** snowy forest, blue hour, event horizon (a black hole) and embers, or your own video.
  The **accent colour can follow the wallpaper**.
- **Lock screen:** large dot-matrix clock in front of the dimmed wallpaper, with the user picture below. While music is
  playing, a card shows title, cover and controls.
- **Phone view:** on a portrait screen (or with `form: phone`) there is a home screen with an app grid, status bar and
  home bar, swipe gestures, automatic rotation and an on-screen keyboard on the lock screen. This is how it runs on the
  [CMF Phone 1](https://github.com/bonbon08/cmf-phone1-arch).
- **Bar:** system menu, name of the active app with window menu, workspace dots, network, volume, battery, clock with calendar.
- **Nothing-style app icons:** every app automatically gets a single-colour icon on a round dark background, derived from
  its normal icon. The original icons can be switched on instead.
- **Dock:** pinned and running apps, grouped by app. Drag icons to reorder them, drag apps in from the app search or pin
  them by right-clicking. Icons shrink when there are many apps, and the dock hides when a window covers it.
- **Control centre:** Wi-Fi, Bluetooth, dark mode, do not disturb, volume, brightness, accent colour, power.
- **Tiling as in GNOME:** drag a window to the bar to maximise it, to the left or right edge for half the screen, or to a
  corner for a quarter. A preview shows the target area.
- **Settings app:** appearance, widgets, dock and bar, workspaces, default apps, keyboard, users (AccountsService) and
  online accounts (GNOME Online Accounts).
- **Notifications** (`org.freedesktop.Notifications`).

## Installation (Arch Linux)

```sh
./install.sh --deps      # dependencies via pacman (wlroots0.20, gtk4-layer-shell, …)
./install.sh             # build and install to /usr/local
# or as a package:
makepkg -si
```

Then log out and choose the **Nothing** session on the login screen (GDM/SDDM).

To try it without logging out, as a window inside a running Wayland session:

```sh
WLR_BACKENDS=wayland nothing-wm -s nothing-shell
```

> In this mode, changing the accent colour or switching between light and dark also changes the GNOME settings of the
> surrounding session, because libadwaita apps follow the design through them.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| Super + Space | apps and search (with calculator: `12*7`) |
| Super + A | control centre |
| Super + Enter / E / , | terminal / files / settings |
| Super + 1 … 0 | switch workspace |
| Super + Shift + 1 … 0 | move window to workspace |
| Super + Ctrl + ← / → | previous / next workspace |
| Super + Q / F / M | close / full screen / minimise |
| Super + ↑ / ↓ | maximise / restore |
| Super + drag left / right button | move / resize window |
| Super + D | show desktop |
| Super + Shift + W | change wallpaper (carousel) |
| Super + L | lock |
| Alt + Tab | switch windows; hold Alt and press Tab again to continue, Shift to go back |
| Print | screenshot (`grim`) |
| Super + Shift + Esc | log out |

Your own shortcuts and scripts control the compositor through `nothing-msg`, see [IPC](docs/en/IPC.md).

## Documentation

More documentation:

| Page | Contents |
|---|---|
| [Architecture](docs/en/ARCHITECTURE.md) | how compositor, shell and settings work together |
| [Configuration](docs/en/CONFIGURATION.md) | all keys of `config.json`, environment variables, file paths |
| [IPC](docs/en/IPC.md) | socket protocol and `nothing-msg` |
| [Widget SDK](docs/en/WIDGET_SDK.md) | writing your own widgets |
| [Development and tests](docs/en/DEVELOPMENT.md) | building, code structure, testing headless and in a VM |

## Status and limits

Tested on Arch Linux in a QEMU/KVM VM: session on DRM, Wayland and X11 apps, keyboard shortcuts, mouse, lock screen,
dock, app search, control centre and settings. Sound, Bluetooth and Wi-Fi could not be checked in the VM for lack of
hardware, nor could a real Google login.

- **Adding** Google or Microsoft accounts opens `gnome-control-center online-accounts`, because GNOME's login dialog only
  exists there. Listing accounts, switching services and removing accounts works directly in the Nothing settings.
- Multiple monitors are placed side by side automatically; the arrangement cannot be changed. Scaling and switching off
  is available in the settings under "Bildschirme" (displays).
- X11 windows get a plain title bar with three buttons and no title text.
- Tiling only works by dragging to the edge; there is no automatic tiling.

## License

MIT, see [LICENSE](LICENSE). `compositor/protocols/wlr-layer-shell-unstable-v1.xml` comes from
[wlr-protocols](https://gitlab.freedesktop.org/wlroots/wlr-protocols) and has its own copyright notice in the header.
"Nothing" and Nothing OS are trademarks of Nothing Technology Ltd. This project is an unofficial homage to their design
and is not affiliated with the company.
