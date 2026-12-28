# IPC

[Deutsch](../IPC.md) | **English**

`nothing-wm` listens on a Unix socket. Its path is in `$NOTHING_WM_SOCK` (`$XDG_RUNTIME_DIR/nothing-wm.<WAYLAND_DISPLAY>.sock`). The protocol
is line-based: **commands are text, responses and events are JSON**, one line each.

The easiest way is the included tool:

```sh
nothing-msg state                  # print the current state as JSON
nothing-msg ws 2                   # switch to workspace 2
nothing-msg action launcher        # open app search (like Super + Space)
nothing-msg geometry 5 100 80 1200 800
```

Without `nothing-msg`, you can use `socat`, for example:

```sh
echo state | socat - UNIX-CONNECT:"$NOTHING_WM_SOCK"
```

## Commands

Window IDs (`ID`) come from `state`. Workspaces are counted from 1.

| Command | Effect |
|---|---|
| `subscribe` | This connection receives all events from now on (`state` once immediately) |
| `state` | Send the state once |
| `focus ID` | Focus a window (switches the workspace, restores minimised windows) |
| `toggle ID` | Like a click in the dock: minimise the active window, otherwise focus it |
| `close ID` | Politely close a window |
| `minimize ID` | Minimise |
| `maximize ID` | Toggle maximised |
| `fullscreen ID` | Toggle fullscreen |
| `ontop ID 0\|1` | Turn always-on-top on or off; the window stays above other windows but below bar and dock |
| `geometry ID X Y B H` | Place a window at position X/Y with width B and height H (layout coordinates) |
| `ws N` | Switch to workspace N |
| `move ID N` | Move a window to workspace N |
| `show_desktop` | Minimise all windows of the current workspace |
| `output NAME scale F` | Scale a screen (0.5–4) |
| `output NAME enabled 0\|1` | Turn a screen off or on; the last active one stays on |
| `output NAME position X Y` | Arrange a screen in the layout (logical pixels) |
| `output NAME transform 0\|90\|180\|270` | Rotate a screen; assigned touchscreens rotate with it |
| `osk hide\|show` | Close or allow the on-screen keyboard; once closed, it stays closed until a tap in a text field or a new text field opens it again |
| `screen on\|off\|toggle` | Turn the screen on or off (phone: like the power key); the screens stay in the layout |
| `action NAME` | Send an action to all subscribers (see below) |
| `config KEY VALUE` | Set a runtime setting (see below) |
| `exit` | End the compositor, i.e. log out |

### `config` keys

| Key | Value |
|---|---|
| `workspaces` | number 1–10 |
| `accent` | `#RRGGBB`, affects the X11 title bars |
| `dark` | `1` or `0` |
| `kb_layout`, `kb_variant`, `kb_options` | XKB values, e.g. `de`, `nodeadkeys`, `caps:escape` |
| `cursor_theme` | name of the cursor theme (sets `XCURSOR_THEME` for programs started afterwards) |
| `blank_timeout` | seconds without input until the screen turns off (`0` = never); idle inhibitors (videos) keep it on |
| `scale` | scale factor of all outputs, e.g. `1.5`; takes effect immediately. The shell uses `output NAME scale F` per screen instead |

The shell sends these values when connecting and on every change of `config.json`.

## Events

**`state`** arrives on every change, combined per pass of the event loop:

```json
{"event":"state","workspace":1,"workspaces":4,"focused":3,"locked":false,"screen_off":false,"osk":false,
 "windows":[{"id":3,"app_id":"org.gnome.Console","title":"~","ws":1,
             "minimized":false,"maximized":false,"fullscreen":false,"ontop":false,"x11":false,"taskbar":true,"pid":1234}],
 "outputs":[{"name":"DP-1","description":"Dell U2720Q","width":3840,"height":2160,
             "scale":1.500,"transform":0,"enabled":true}]}
```

Windows are sorted by ID. X11 windows with `skip_taskbar` are left out. `taskbar` is `false` for windows without their own dock icon: dialogs with a
parent window, X11 helper windows (such as splash screens or toolbars) and windows with an edge length of at most 1 px.

**`action`** arrives for keyboard shortcuts handled by the shell, or after `action NAME`:

```json
{"event":"action","name":"launcher"}
```

Known names: `launcher`, `control`, `terminal`, `files`, `settings`, `lock`, `screenshot`, `overview`, `wallpapers`, `alt_tab` and `alt_tab_end`
(start/step and end of window switching), `screen_off` and `screen_on` (power key, `blank_timeout` or `screen`; the phone view locks on
`screen_off`), `power_menu` (power key held), `osd_volume` and `osd_brightness` (after volume or brightness keys). `osk` in the state says whether
the on-screen keyboard is currently active.

## Example: your own line for a status bar

```sh
nothing-msg state | python3 -c '
import json, sys
s = json.load(sys.stdin)
print(f"Workspace {s[\"workspace\"]}/{s[\"workspaces\"]} · {len(s[\"windows\"])} windows")'
```
