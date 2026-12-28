# Architecture

[Deutsch](../ARCHITEKTUR.md) | **English**

The Nothing desktop consists of three programs. They communicate through a Unix socket and a shared JSON file.

```mermaid
flowchart LR
    subgraph Session["Session (nothing-session)"]
        WM["nothing-wm<br/>Compositor · C · wlroots 0.20"]
        Shell["nothing-shell<br/>Python · GTK4 · gtk4-layer-shell"]
        Settings["nothing-settings<br/>Python · libadwaita"]
    end
    Apps["Wayland apps"] -- xdg-shell --> WM
    X11["X11 apps"] -- XWayland --> WM
    Shell -- layer-shell / session-lock --> WM
    Shell <-- "IPC socket<br/>$NOTHING_WM_SOCK" --> WM
    Settings -- writes --> Config[("~/.config/nothing-de/config.json")]
    Config -- file monitoring --> Shell
    Shell -- "config …" --> WM
```

## Session start

1. The login screen starts `nothing-session` (`data/sessions/nothing.desktop`). The script sets environment variables such as
   `XDG_CURRENT_DESKTOP=Nothing` and toolkit hints for Qt, SDL and Electron. It also reads the keyboard layout and the number of
   workspaces from the configuration.
2. `nothing-wm -s nothing-session-start` starts the compositor. As soon as the Wayland socket is ready, it runs the start command and
   passes `WAYLAND_DISPLAY`, `DISPLAY`, `NOTHING_WM_SOCK` and `NOTHING_WM_PID`.
3. `nothing-session-start` exports these variables to D-Bus and systemd, starts the Polkit agent and the keyring, and keeps
   `nothing-shell` alive. If the shell crashes, the loop restarts it, but only as long as *its* compositor is running (`NOTHING_WM_PID`).

## Compositor (`compositor/nothing-wm.c`)

A single C file based on wlroots 0.20 and its scene graph (`wlr_scene`).

**Layers in the scene graph**, from bottom to top:

| Layer | Contents |
|---|---|
| `LYR_BACKGROUND` | layer-shell "background": desktop with wallpaper and widgets |
| `LYR_BOTTOM` | layer-shell "bottom" |
| `LYR_WINDOWS` | one subtree per workspace (`ws_tree[0..9]`); only the active one is enabled |
| `LYR_ONTOP` | windows that should always stay on top (`ontop`): above normal windows, below bar and dock |
| `LYR_TOP` | layer-shell "top": bar and dock, plus popups of lower layers |
| `LYR_UNMANAGED` | X11 override-redirect windows (menus, tooltips) |
| `LYR_FULLSCREEN` | fullscreen windows, so that they cover bar and dock |
| `LYR_OVERLAY` | layer-shell "overlay": app search, control centre, notifications |
| `LYR_DRAG` | icon during drag and drop; follows the pointer and is excluded from hit testing |
| `LYR_LOCK` | lock screen (black background plus lock surfaces) |
| `LYR_ABOVE_LOCK` | only the light spot of an optical fingerprint sensor (layer-shell namespace `tetris-fp`); excluded from hit testing |

**Windows** (`struct view`) are either xdg toplevels or XWayland windows. `v->x`/`v->y` is always the top left corner of the *visible*
window. The xdg scene tree of wlroots compensates for the shadows of CSD windows itself. X11 windows without their own decoration get a plain
title bar made of `wlr_scene_rect`s (three buttons, the close button in the accent colour). Wayland apps draw their own decoration.

**Workspaces:** each window belongs to a workspace (`v->ws`). Switching only toggles subtrees. Fullscreen windows are in `LYR_FULLSCREEN`,
so their visibility is set individually (`view_set_visible`).

**Focus:** `server.views` is sorted by most recently focused window. Layer surfaces with `keyboard_interactivity = exclusive` (app search,
control centre) keep the keyboard until they close. While the lock screen is active, only lock surfaces receive input.

**Processes:** the compositor starts programs with a double fork. `SIGCHLD` is deliberately left at its default. An ignored `SIGCHLD` would be
inherited and break, for example, Xwayland's call to `xkbcomp`. Ambient capabilities are cleared in the child: Android HAL libraries (libhybris
on phones) otherwise leave one behind, and bubblewrap (glycin image loader for the icons) then refuses to start.

**Screen off:** the power key (`XF86PowerOff`), `blank_timeout` or the IPC command `screen` switch the panels off; the screens stay in the
layout. While dark, the compositor accepts no touches; volume and media keys keep working, also on the lock screen. Every input notifies
idle-notify and restarts the countdown.

**On-screen keyboard:** text-input-v3 (text fields of the apps) is forwarded to input-method-v2 (squeekboard); virtual-keyboard-v1 delivers its
special keys. The input method is active as long as the focused surface has an enabled text field, and never on the lock screen (`im_update`).
The shell's bars (`nothing-*`) get their exclusive zone first, so that the keyboard sits above the home bar.

**Drag and drop:** `request_start_drag` is checked against the serial number of the pointer grab, then `wlr_seat_start_pointer_drag` takes over.
On Wayland every drag goes through the compositor, even within an app, and therefore also reordering in the dock.

**Touch and pen:** touch points stay attached to the surface on which they started (`touch_down` remembers its origin in layout coordinates;
later `touch_motion` events are converted relative to it). Tablet tools (pen) use `wlr_tablet_v2`; apps that do not support the protocol
(`wlr_surface_accepts_tablet_v2` returns `false`) get an emulated normal mouse click instead, so the pen works there too.

**Further protocols:** clipboard (data-device, primary-selection, wlr/ext-data-control), viewporter, presentation-time, fractional-scale,
cursor-shape, xdg-activation, screencopy, ext-image-copy-capture, export-dmabuf, linux-dmabuf (for Sunshine and other capture clients),
gamma-control, idle-notify and idle-inhibit, xdg-output, relative-pointer, pointer-constraints (games lock or confine the mouse; the compositor
then stops the pointer while relative motion still goes to the client; when the lock ends, the cursor jumps to the point the game asked for),
tablet-v2.

## Shell (`shell/nothing_de/`)

| Module | Task |
|---|---|
| `shell.py` | entry point: creates windows per monitor, handles actions, XDG autostart |
| `ipc.py` | client for the compositor socket (`state` and `action` events) |
| `config.py` | loading, saving and monitoring `config.json`, default values |
| `theme.py` | generates the CSS from palette and accent colour and synchronises GNOME's `color-scheme`/`accent-color` |
| `layer.py` | helpers for gtk4-layer-shell, `Overlay` (fullscreen layer with a floating panel) |
| `bar.py` | bar at the top |
| `dock.py` | dock: grouping, dragging to reorder and pin, automatic icon size. Hiding is done by `nothing-wm`, which recognises the dock by the namespace `nothing-dock`; it therefore reserves no space. Windows of entries with `NoDisplay` or `Hidden` get no icon |
| `desktop.py` | background and widget area (moving, context menu) |
| `widgets.py` | the widgets |
| `audio.py` | sound capture (GStreamer or cava) and drawing of the audio visualiser |
| `media.py` | common view of the MPRIS players: title, cover, progress (runs on with the clock between queries), control |
| `equalizer.py` | system-wide 10-band equaliser: its own `pipewire -c` process with filter-chain, gain changed live with `pw-cli set-param` |
| `widgets_audio.py` | music widgets: equaliser card, dot visualiser (six modes, numpy), cassette |
| `island.py` | the island below the bar (layer surface, grows when it expands) |
| `splash.py` | start animation of the session (dot logo, layer surface over every screen) |
| `handwriting.py` | the handwritten "hallo" of the island as a Bézier stroke |
| `styles.py` | themes: presets, random theme, theme codes (`NOTHING1:` + Base64 JSON) |
| `wallswitch.py` | wallpaper carousel (overlay, cards rotated by 2D transformation) |
| `livewall.py` | live wallpapers (cairo scenes with a cached still image) and videos as wallpaper |
| `visualizer_app.py` | the *Visualizer* app (`nothing-visualizer`) with six scenes |
| `dotmatrix.py` | dot matrix font (5×7) with cairo |
| `launcher.py` | app search with calculator; tiles can be dragged to the dock or pinned by right-click. The overlay leaves the dock area free |
| `control.py` | control centre |
| `notifications.py` | notification service |
| `lockscreen.py` | lock screen via `Gtk4SessionLock`; the password is checked by `unix_chkpwd`. With its own on-screen keyboard (⇧: next letter upper case, twice: caps lock) |
| `phone.py` | phone interface: home screen, status bar, home bar |
| `phone_extras.py` | phone: volume and brightness display, power menu, automatic rotation |
| `overview.py` | overview of all windows as tiles |
| `alt_tab.py` | window switcher for Alt + Tab |
| `desktop_icons.py` | apps as icons on the desktop |
| `tray.py` | system tray (StatusNotifierItem) in the bar |
| `thumbs.py` | loads scaled-down images in the background |
| `widget_sdk.py` | base for your own widgets, see [Widget SDK](WIDGET_SDK.md) |
| `system.py` | volume (wpctl/pactl), brightness (logind), network (NM), Bluetooth, power (logind) |
| `icons.py` | Nothing icons: derives a single-colour motif from the app icon (symbolic variant, motif on a plain area, or silhouette) and draws it on a round base |
| `apps.py` | index of the `.desktop` files: maps app IDs and X11 classes to apps |
| `settings.py` | the settings app (separate process) |
| `settings_net.py` | settings pages for Wi-Fi, LAN, Bluetooth and mobile data |

`bin/nothing-shell` loads `libgtk4-layer-shell.so` through `LD_PRELOAD`. This is necessary because the library must be loaded before
`libwayland-client`.

## Data flow of a setting

1. The settings app writes `config.json` atomically (temporary file, then `os.replace`).
2. The shell notices the change through `Gio.FileMonitor`, reloads and emits `changed`.
3. Theme, widgets, dock and bar update. `push_wm_config` passes workspaces, keyboard layout, accent colour and light/dark to the compositor
   over IPC.
