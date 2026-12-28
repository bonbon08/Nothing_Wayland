# Development and tests

[Deutsch](../ENTWICKLUNG.md) | **English**

## Structure of the repository

```
compositor/         nothing-wm (C, wlroots 0.20) + meson.build + layer-shell protocol
shell/nothing_de/   Python package: shell, widgets, settings
bin/                launchers: nothing-session(-start), nothing-shell, nothing-settings, nothing-msg
data/               session and app entries, portal configuration, wallpapers
docs/               this documentation and screenshots
tools/vm-test.sh    test in a disposable VM
install.sh          build + install
PKGBUILD            Arch package
```

## Building

```sh
meson setup build/compositor compositor
ninja -C build/compositor
```

This requires `wlroots0.20`, `wayland-protocols`, `xkbcommon` and `xcb`. The Python parts need no build step, but they do need
`python-gobject`, `python-cairo` and `python-numpy` (for the Nothing icons). They start directly from the repository:

```sh
bin/nothing-shell        # finds ../shell automatically
bin/nothing-settings --page widgets
```

## Trying it quickly

**As a window in the running session** (GNOME, KDE, Sway …):

```sh
WLR_BACKENDS=wayland build/compositor/nothing-wm -s bin/nothing-shell
```

**Without a screen**, e.g. in CI or over SSH: the headless backend of wlroots with software rendering. Screenshots then work with `grim`, which
the compositor supports through screencopy:

```sh
WLR_BACKENDS=headless WLR_RENDERER=pixman WLR_HEADLESS_OUTPUTS=1 GSK_RENDERER=cairo \
NOTHING_NO_GSETTINGS=1 NOTHING_NO_AUTOSTART=1 \
dbus-run-session -- build/compositor/nothing-wm -s 'bin/nothing-shell & sleep 8; grim /tmp/shot.png'
```

`dbus-run-session` makes sure that the shell's notification service does not take over that of the real session. `NOTHING_NO_GSETTINGS`
prevents the test from changing your GNOME colours.

## Automated tests

```sh
pip install pytest         # or pacman -S python-pytest
pytest                     # everything: unit, static and integration tests (~25 s)
pytest -m "not integration"  # only unit and static tests (~2 s, without the compositor)
```

- `tests/test_config.py`, `test_theme.py`, `test_widget_sdk.py`: pure logic (configuration, colours, widget SDK)
- `tests/test_audio.py`, `test_music.py`, `test_themes.py`, `test_input_devices.py`: visualiser, equaliser and media, themes and theme codes, detection of keyboard and touchscreen
- `tests/test_ipc.py`: IPC client against a real Unix socket (events, commands, reconnecting)
- `tests/test_static.py`: compile and import all Python files, check shell scripts and `.desktop` files
- `tests/test_compositor.py`: builds `nothing-wm`, starts it headless, checks IPC, workspaces, exiting and that the shell runs

The tests never write to your own `~/.config/nothing-de`. An existing binary can be used with `NOTHING_WM_BIN=/path/nothing-wm pytest`; the
build is then skipped.

## Test in a VM (recommended before releases)

`tools/vm-test.sh` creates an Arch Linux VM with QEMU/KVM, installs the current state with `install.sh` and logs straight into the Nothing
session by autologin. The session runs there on a real DRM device (virtio-gpu), just as after a real login. Keyboard, mouse and screenshots
go through the QEMU monitor.

```sh
tools/vm-test.sh create            # download cloud image (~550 MB), disk + cloud-init
tools/vm-test.sh start 1920x1080   # start the VM without a window
tools/vm-test.sh provision         # packages, this repo, autologin → session starts
tools/vm-test.sh shot desktop.png

tools/vm-test.sh key meta_l-spc            # Super + Space
tools/vm-test.sh key n o t h i n g ret     # type (password of the VM: nothing)
tools/vm-test.sh click 960 1030            # left click
tools/vm-test.sh click 1100 300 right      # right click
tools/vm-test.sh drag 939 1026 1140 1020   # drag (e.g. reorder a dock icon)
tools/vm-test.sh ssh 'tail /tmp/session.log'

# after code changes:
tools/vm-test.sh deploy && tools/vm-test.sh ssh 'sudo systemctl restart getty@tty1'
tools/vm-test.sh stop
```

To control windows in the VM:

```sh
tools/vm-test.sh ssh 'export NOTHING_WM_SOCK=$(ls /run/user/1000/nothing-wm.*.sock);
                      nothing-msg state'
```

The screenshots in `docs/screenshots/` were made this way (1920×1080, German locale).

### Checklist for a manual run

- [ ] The session starts; bar, dock and widgets are visible
- [ ] Super + Enter opens a terminal; Super + Space, typing and Enter start an app
- [ ] `DISPLAY=:0 xterm` appears with a Nothing title bar; the red button closes it
- [ ] Super + 2 switches the workspace; a click in the dock brings the window back
- [ ] Esc closes app search and control centre
- [ ] Drag a dock icon: a red line shows the position; it works to the front, the back and the middle
- [ ] Drag an app from the search to the dock, or right-click "Im Dock behalten" (Keep in dock)
- [ ] Settings → Dock & Leiste (Dock & bar): "App-Symbole" (App icons) and "App-Menü-Knopf" (App menu button) take effect immediately
- [ ] Alt + Tab jumps to the previous window; holding Alt and pressing Tab again reaches all of them
- [ ] Settings → Bildschirme (Displays): scaling and "Aktiv" (Active) take effect immediately, windows move along
- [ ] With two screens: "Dock auf allen Bildschirmen" (Dock on all screens) takes effect immediately
- [ ] App search: the dimming reaches the bottom edge, the dock stays bright and usable
- [ ] GTK 3 and Electron apps (e.g. Codium) start from dock and app search
- [ ] A window cannot be pushed under the bar; dragged to the bar it shows a preview and is maximised on release
- [ ] A window dragged to the left or right edge fills half the screen, dragged to a corner a quarter; four windows fill the screen; dragging it out restores the old size
- [ ] If a window lies over the dock, the dock slides away; moving the mouse to the bottom edge brings it back, and it stays while the mouse is on it
- [ ] Super + L locks; a wrong password is rejected, the right one unlocks
- [ ] Accent colour and light/dark in the settings take effect immediately
- [ ] End the shell (`pkill -f '[n]othing_de.shell'`): it comes back exactly once

## Notes for code changes

- **wlroots version:** the code targets the API of wlroots 0.20. For an update, compile first and read the wlroots release notes. Typical places
  are event names of xdg-shell/XWayland and `wlr_output_state`.
- **No `SIG_IGN` for `SIGCHLD`** in the compositor. Child processes inherit it, and then Xwayland, for example, fails to create the keyboard
  layout. `spawn()` starts new programs with a double fork.
- **Layer windows do not shrink by themselves.** After rebuilding one, for example in the dock, call `set_default_size(1, 1)`.
- **Escape in overlays:** input fields swallow Escape. The key controller of `layer.Overlay` therefore runs in the capture phase.
- **No layout change as drag feedback:** a gap in the dock would widen and re-centre it, shifting the mouse position relative to the dock. That is
  why there is a marker drawn with `box-shadow`.
- **Nothing icons:** `icons.py` converts each icon once per session, when it is first drawn. New special cases are quickest to check with a contact
  sheet: call `glyph_for()` for a list of apps and draw the masks side by side into a PNG with cairo.
- **`LD_PRELOAD`:** the shell needs gtk4-layer-shell preloaded, but its child processes must not inherit it. `main()` in `shell.py` therefore
  removes the variable from the environment.
- **Window ↔ app:** the dock maps windows to `.desktop` files by `app_id` (Wayland) or X11 class, among other things through `StartupWMClass`.
  Your own apps should set this.
- **Ending processes in tests:** `pkill -f "python3 -m nothing_de.shell"` also matches its own command line, such as an SSH shell. Better:
  `pkill -f '[p]ython3 -m nothing_de.shell'`.
