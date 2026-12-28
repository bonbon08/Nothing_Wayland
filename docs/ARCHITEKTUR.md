# Architektur

Der Nothing Desktop besteht aus drei Programmen. Sie tauschen sich über einen Unix-Socket und eine
gemeinsame JSON-Datei aus.

```mermaid
flowchart LR
    subgraph Session["Sitzung (nothing-session)"]
        WM["nothing-wm<br/>Compositor · C · wlroots 0.20"]
        Shell["nothing-shell<br/>Python · GTK4 · gtk4-layer-shell"]
        Settings["nothing-settings<br/>Python · libadwaita"]
    end
    Apps["Wayland-Apps"] -- xdg-shell --> WM
    X11["X11-Apps"] -- XWayland --> WM
    Shell -- layer-shell / session-lock --> WM
    Shell <-- "IPC-Socket<br/>$NOTHING_WM_SOCK" --> WM
    Settings -- schreibt --> Config[("~/.config/nothing-de/config.json")]
    Config -- Datei-Überwachung --> Shell
    Shell -- "config …" --> WM
```

## Sitzungsstart

1. Der Anmeldebildschirm startet `nothing-session` (`data/sessions/nothing.desktop`). Das Skript setzt
   Umgebungsvariablen wie `XDG_CURRENT_DESKTOP=Nothing` und Toolkit-Hinweise für Qt, SDL und Electron.
   Außerdem liest es Tastaturbelegung und Anzahl der Arbeitsflächen aus der Konfiguration.
2. `nothing-wm -s nothing-session-start` startet den Compositor. Sobald das Wayland-Socket bereit ist,
   führt er das Startkommando aus und übergibt `WAYLAND_DISPLAY`, `DISPLAY`, `NOTHING_WM_SOCK` und
   `NOTHING_WM_PID`.
3. `nothing-session-start` exportiert diese Variablen an D-Bus und systemd, startet den Polkit-Agenten und
   den Schlüsselbund und hält `nothing-shell` am Leben. Stürzt die Shell ab, startet die Schleife sie neu,
   und zwar nur so lange, wie *ihr* Compositor läuft (`NOTHING_WM_PID`).

## Compositor (`compositor/nothing-wm.c`)

Eine einzige C-Datei auf Basis von wlroots 0.20 und dessen Szenengraph (`wlr_scene`).

**Ebenen im Szenengraph**, von unten nach oben:

| Ebene | Inhalt |
|---|---|
| `LYR_BACKGROUND` | layer-shell „background“: Schreibtisch mit Wallpaper und Widgets |
| `LYR_BOTTOM` | layer-shell „bottom“ |
| `LYR_WINDOWS` | ein Teilbaum je Arbeitsfläche (`ws_tree[0..9]`); nur der aktive ist eingeschaltet |
| `LYR_ONTOP` | Fenster, die immer oben bleiben sollen (`ontop`): über den normalen Fenstern, unter Leiste und Dock |
| `LYR_TOP` | layer-shell „top“: Leiste und Dock, dazu Popups unterer Ebenen |
| `LYR_UNMANAGED` | X11-Override-Redirect-Fenster (Menüs, Tooltips) |
| `LYR_FULLSCREEN` | Vollbildfenster, damit sie über Leiste und Dock liegen |
| `LYR_OVERLAY` | layer-shell „overlay“: App-Suche, Kontrollzentrum, Benachrichtigungen |
| `LYR_DRAG` | Symbol beim Drag & Drop; folgt dem Mauszeiger und ist von der Treffersuche ausgenommen |
| `LYR_LOCK` | Sperrbildschirm (schwarzer Hintergrund plus Lock-Surfaces) |
| `LYR_ABOVE_LOCK` | nur der Lichtpunkt eines optischen Fingerabdrucksensors (layer-shell-Namespace `tetris-fp`); von der Treffersuche ausgenommen |

**Fenster** (`struct view`) sind entweder xdg-Toplevels oder XWayland-Fenster. `v->x`/`v->y` ist immer die
linke obere Ecke des *sichtbaren* Fensters. Die Schatten von CSD-Fenstern gleicht der xdg-Szenenbaum von
wlroots selbst aus. X11-Fenster ohne eigene Dekoration bekommen eine schlichte Titelleiste aus
`wlr_scene_rect`s (drei Knöpfe, der Schließen-Knopf in der Kontrastfarbe). Wayland-Apps zeichnen ihre
Dekoration selbst.

**Arbeitsflächen:** Jedes Fenster gehört zu einer Arbeitsfläche (`v->ws`). Ein Wechsel schaltet nur Teilbäume
um. Vollbildfenster liegen in `LYR_FULLSCREEN`, ihre Sichtbarkeit wird deshalb einzeln gesetzt
(`view_set_visible`).

**Fokus:** `server.views` ist nach dem zuletzt fokussierten Fenster sortiert. Layer-Surfaces mit
`keyboard_interactivity = exclusive` (App-Suche, Kontrollzentrum) behalten die Tastatur, bis sie sich
schließen. Bei aktivem Sperrbildschirm erhalten nur Lock-Surfaces Eingaben.

**Prozesse:** Programme startet der Compositor über einen Double-Fork. `SIGCHLD` bleibt absichtlich auf dem
Standardwert. Ein ignoriertes `SIGCHLD` würde vererbt und bricht dann z. B. Xwaylands Aufruf von `xkbcomp`.
Ambient-Capabilities werden im Kind gelöscht: Android-HAL-Bibliotheken (libhybris auf Telefonen) hinterlassen
sonst eine, und bubblewrap (glycin-Bildlader der Symbole) verweigert dann den Start.

**Bildschirm aus:** Die Ein-/Aus-Taste (`XF86PowerOff`), `blank_timeout` oder der IPC-Befehl `screen` schalten
die Panels ab, die Bildschirme bleiben dabei im Layout. Dunkel nimmt der Compositor keine Berührungen an;
Lautstärke- und Medientasten wirken weiter, auch auf dem Sperrbildschirm. Jede Eingabe meldet sich bei
idle-notify und startet den Countdown neu.

**Bildschirmtastatur:** text-input-v3 (Textfelder der Apps) wird zu input-method-v2 (squeekboard)
weitergereicht; virtual-keyboard-v1 liefert dessen Sondertasten. Aktiv ist die Eingabemethode, solange die
fokussierte Fläche ein eingeschaltetes Textfeld hat, nie auf dem Sperrbildschirm (`im_update`). Die Leisten der
Shell (`nothing-*`) bekommen ihre Exklusivzone zuerst, damit die Tastatur über der Home-Leiste liegt.

**Drag & Drop:** `request_start_drag` wird gegen die Seriennummer des Pointer-Grabs geprüft, danach
übernimmt `wlr_seat_start_pointer_drag`. Unter Wayland läuft jedes Ziehen über den Compositor, auch
innerhalb einer App, also auch das Umsortieren im Dock.

**Touch & Stift:** Touch-Punkte bleiben an der Fläche hängen, auf der sie begonnen haben (`touch_down` merkt
sich deren Ursprung in Layout-Koordinaten, spätere `touch_motion`-Events werden relativ dazu umgerechnet).
Tablet-Werkzeuge (Stift) laufen über `wlr_tablet_v2`; Apps, die das Protokoll nicht unterstützen
(`wlr_surface_accepts_tablet_v2` liefert `false`), bekommen stattdessen einen normalen Maus-Klick emuliert,
damit der Stift auch dort funktioniert.

**Weitere Protokolle:** Zwischenablage (data-device, primary-selection, wlr/ext-data-control), Viewporter,
Presentation-Time, Fractional-Scale, Cursor-Shape, xdg-activation, screencopy, ext-image-copy-capture,
export-dmabuf, linux-dmabuf (für Sunshine und andere Aufnahme-Clients), gamma-control, idle-notify und
idle-inhibit, xdg-output, Relative-Pointer, Pointer-Constraints (Spiele sperren oder begrenzen die Maus; der
Compositor hält den Zeiger dann an, die relative Bewegung geht weiter an den Client; endet die Sperre,
springt der Cursor an den vom Spiel gewünschten Punkt), Tablet-v2.

## Shell (`shell/nothing_de/`)

| Modul | Aufgabe |
|---|---|
| `shell.py` | Einstiegspunkt: erzeugt Fenster je Monitor, verarbeitet Aktionen, XDG-Autostart |
| `ipc.py` | Client für den Compositor-Socket (`state`- und `action`-Ereignisse) |
| `config.py` | Laden, Speichern und Überwachen von `config.json`, Standardwerte |
| `theme.py` | Erzeugt das CSS aus Palette und Kontrastfarbe und synchronisiert GNOMEs `color-scheme`/`accent-color` |
| `layer.py` | Hilfen für gtk4-layer-shell, `Overlay` (Vollbild-Ebene mit schwebendem Panel) |
| `bar.py` | Leiste oben |
| `dock.py` | Dock: Gruppierung, Ziehen zum Umsortieren und Anheften, automatische Symbolgröße. Das Ausblenden übernimmt `nothing-wm`, der das Dock am Namespace `nothing-dock` erkennt; es reserviert deshalb keinen Platz. Fenster von Einträgen mit `NoDisplay` oder `Hidden` bekommen kein Symbol |
| `desktop.py` | Hintergrund und Widget-Fläche (Verschieben, Rechtsklick-Menü) |
| `widgets.py` | Die Widgets |
| `audio.py` | Tonabgriff (GStreamer oder cava) und Zeichnen des Audio-Visualizers |
| `media.py` | Gemeinsamer Blick auf die MPRIS-Player: Titel, Cover, Fortschritt (läuft zwischen den Abfragen mit der Uhr weiter), Steuerung |
| `equalizer.py` | Systemweiter 10-Band-Equalizer: eigener `pipewire -c`-Prozess mit filter-chain, Verstärkung live per `pw-cli set-param` |
| `widgets_audio.py` | Musik-Widgets: Equalizer-Karte, Dot-Visualizer (sechs Modi, numpy), Kassette |
| `island.py` | Die Island unter der Leiste (Layer-Surface, wächst beim Aufklappen mit) |
| `splash.py` | Start-Animation der Sitzung (Punkt-Logo, Layer-Surface über jedem Bildschirm) |
| `handwriting.py` | Das handschriftliche „hallo“ der Island als Bézier-Strich |
| `styles.py` | Themes: Vorlagen, Zufallstheme, Theme-Codes (`NOTHING1:` + Base64-JSON) |
| `wallswitch.py` | Hintergrund-Karussell (Overlay, Karten per 2D-Transformation gedreht) |
| `livewall.py` | Live-Hintergründe (cairo-Szenen mit zwischengespeichertem Standbild) und Videos als Hintergrund |
| `visualizer_app.py` | Die App *Visualizer* (`nothing-visualizer`) mit sechs Szenen |
| `dotmatrix.py` | Punktmatrix-Schrift (5×7) mit cairo |
| `launcher.py` | App-Suche mit Rechner; Kacheln lassen sich ins Dock ziehen oder per Rechtsklick anheften. Das Overlay lässt den Bereich des Docks frei |
| `control.py` | Kontrollzentrum |
| `notifications.py` | Benachrichtigungsdienst |
| `lockscreen.py` | Sperrbildschirm über `Gtk4SessionLock`; das Passwort prüft `unix_chkpwd`. Mit eigener Bildschirmtastatur (⇧: nächster Buchstabe groß, zweimal: Feststelltaste) |
| `phone.py` | Telefon-Oberfläche: Startbildschirm, Statusleiste, Home-Leiste |
| `phone_extras.py` | Telefon: Lautstärke- und Helligkeitsanzeige, Ausschalt-Menü, automatisches Drehen |
| `overview.py` | Übersicht aller Fenster als Kacheln |
| `alt_tab.py` | Fensterwechsler für Alt + Tab |
| `desktop_icons.py` | Apps als Symbole auf dem Schreibtisch |
| `tray.py` | System-Tray (StatusNotifierItem) in der Leiste |
| `thumbs.py` | Lädt verkleinerte Bilder im Hintergrund |
| `widget_sdk.py` | Basis für eigene Widgets, siehe [Widget-SDK](WIDGET_SDK.md) |
| `system.py` | Lautstärke (wpctl/pactl), Helligkeit (logind), Netzwerk (NM), Bluetooth, Energie (logind) |
| `icons.py` | Nothing-Symbole: leitet aus dem App-Symbol ein einfarbiges Motiv ab (symbolische Variante, Motiv auf einfarbiger Fläche oder Silhouette) und zeichnet es auf einen runden Grund |
| `apps.py` | Index der `.desktop`-Dateien: ordnet App-IDs und X11-Klassen den Apps zu |
| `settings.py` | Die Einstellungs-App (eigener Prozess) |
| `settings_net.py` | Einstellungsseiten für WLAN, LAN, Bluetooth und Mobilfunk |

`bin/nothing-shell` lädt `libgtk4-layer-shell.so` per `LD_PRELOAD`. Das ist nötig, weil die Bibliothek
vor `libwayland-client` geladen werden muss.

## Datenfluss bei einer Einstellung

1. Die Einstellungs-App schreibt `config.json` atomar (temporäre Datei, dann `os.replace`).
2. Die Shell bemerkt die Änderung über `Gio.FileMonitor`, lädt neu und sendet `changed`.
3. Theme, Widgets, Dock und Leiste aktualisieren sich. `push_wm_config` gibt Arbeitsflächen,
   Tastaturbelegung, Kontrastfarbe und Hell/Dunkel per IPC an den Compositor weiter.
