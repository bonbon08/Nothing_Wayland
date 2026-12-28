# Widget SDK: writing your own widgets

[Deutsch](../WIDGET_SDK.md) | **English**

Nothing desktop widgets are small GTK4 components that can be placed freely on the desktop. With the widget SDK
(`shell/nothing_de/widget_sdk.py`) you can write your own widget in a few lines and have it added automatically to the settings ("Widgets"
page) and the desktop context menu.

## Basic structure

```python
# Example: a widget that shows the current time
from gi.repository import Gtk
from nothing_widget_sdk import DesktopWidget, register_widget


@register_widget
class ClockWidget(DesktopWidget):
    TYPE = "my-clock"                  # unique type key
    NAME = "My clock"                  # display name in the selection
    SIZE = "wide"                      # "small" | "wide" | "large" | "tall" | "deck"
    REFRESH = 1                        # update every second (0 = off)

    def build(self):
        """Called once on creation: build the interface."""
        self.label = Gtk.Label(label="—")
        self.label.set_hexpand(True)
        self.append(self.label)

    def refresh(self):
        """Called periodically (every REFRESH seconds) and on config changes."""
        import datetime
        self.label.set_label(datetime.datetime.now().strftime("%H:%M:%S"))
```

## Class attributes

| Attribute | Meaning |
|----------|-----------|
| `TYPE` | Unique key (e.g. `"my-clock"`). Stored in `config.json`. |
| `NAME` | Display name in the widget selection of the settings. |
| `SIZE` | Initial size: `"small"` (172×172), `"wide"` (360×172), `"large"` (360×360). |
| `REFRESH` | Seconds between automatic updates. `0` turns the timer off. |

## Life cycle methods

- **`build(self)`**: once on creation. Append GTK children, set CSS classes.
- **`refresh(self)`**: periodically and on config changes. Redraw/set contents.
- **`on_config(self)`**: called when the global configuration changes (default: calls `refresh()`).
- **`teardown(self)`**: before removal. Remove timers, disconnect signal handlers.

## Helpers of the base class

| Property / method | Meaning |
|-----------------------|-----------|
| `self.cfg` | The config object (`self.cfg.get("accent")`, `self.cfg.set("key", val)`). |
| `self.spec` | The widget-specific config dict (position, your own options). |
| `self.shell` | Access to the shell (e.g. `self.shell.wm`, `self.shell.apps`). |
| `self.accent` | Current accent colour as an `(r, g, b, a)` tuple. |
| `self.accent_hex` | Current accent colour as a hex string (`"#D71921"`). |
| `self.timeout_add(ms, cb)` / `self.timeout_add_seconds(s, cb)` | Timer that `teardown` removes automatically. |
| `self.remove_timeout(id)` | Remove a timer by hand. |
| `self.idle_add(cb)` | Schedule a call for the next main loop pass. |
| `self.spawn(cmd)` | Run a command detached. |

## Saving configuration

Your own widget settings are easiest to keep in `self.spec`; they are persisted through `self.cfg.set("widgets", ...)` (see `desktop.py: _store`).
Example of a widget that remembers a path:

```python
def refresh(self):
    path = self.spec.get("path", "")
    self.label.set_label(path or "No path set")
```

## Registration and discovery

The `@register_widget` decorator automatically enters the class in `widget_sdk.WIDGET_TYPES`. The shell reads this dict and offers the widget in:

- the settings under "Widgets" → "Widget hinzufügen" (Add widget)
- the desktop context menu → "Widget hinzufügen"

## Adding your own widget (without installing a package)

Save the file, for example, as `~/.config/nothing-de/widgets/my_widget.py`. All `*.py` files there are loaded when the shell and the settings
start; the widget is then available in the selection. Restart the shell after a change: `pkill -f '[n]othing_de.shell'`. A faulty file is only
reported in the log.

```python
from gi.repository import Gtk
from nothing_widget_sdk import DesktopWidget, register_widget

@register_widget
class MyWidget(DesktopWidget):
    ...
```

## Example: complete widget with its own option

```python
from gi.repository import GLib, Gtk
from nothing_widget_sdk import DesktopWidget, register_widget

@register_widget
class NoteWidget(DesktopWidget):
    TYPE = "note"
    NAME = "Note"
    SIZE = "small"

    def build(self):
        self.view = Gtk.TextView()
        self.view.get_buffer().connect("changed", self._changed)
        scroll = Gtk.ScrolledWindow(child=self.view, vexpand=True, hexpand=True)
        self.append(scroll)
        self._save_id = None

    def _changed(self, buf):
        if self._save_id:
            GLib.source_remove(self._save_id)
        self._save_id = GLib.timeout_add(800, self._save)

    def _save(self):
        self._save_id = None
        text = self.view.get_buffer().get_text(
            self.view.get_buffer().get_start_iter(),
            self.view.get_buffer().get_end_iter(), False)
        self.spec["content"] = text
        return False

    def refresh(self):
        self.view.get_buffer().set_text(self.spec.get("content", ""))
```

## Existing widgets as templates

The included widgets in `shell/nothing_de/widgets.py` (clock, weather, battery, system, calendar, notes, media, photo) use exactly this SDK and are
good starting points for your own widgets.
