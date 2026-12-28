# Nothing Desktop

Eine Wayland-Desktopumgebung im Stil von **Nothing OS**. Sie ist aufgebaut wie macOS: oben eine Leiste,
unten ein Dock und dazwischen ein Schreibtisch mit Widgets. X11-Programme laufen über **XWayland**.

![Schreibtisch mit Widgets](docs/screenshots/desktop.png)

| Fenster (Wayland + X11) | Helles Design, blaue Kontrastfarbe |
|---|---|
| ![Fenster](docs/screenshots/windows.png) | ![Hell](docs/screenshots/light.png) |
| **App-Suche** (Super + Leertaste) | **Kontrollzentrum** (Super + A) |
| ![App-Suche](docs/screenshots/launcher.png) | ![Kontrollzentrum](docs/screenshots/control.png) |
| **App aus der Suche ins Dock ziehen** | **Im Dock umsortieren** (rote Linie = Ablagestelle) |
| ![Ziehen ins Dock](docs/screenshots/launcher-drag.png) | ![Dock umsortieren](docs/screenshots/dock-drag.png) |
| **Einstellungen** | **Online-Konten** (Google, Microsoft, Nextcloud …) |
| ![Einstellungen](docs/screenshots/settings-appearance.png) | ![Online-Konten](docs/screenshots/settings-accounts.png) |

| **Audio-Visualizer, runde Widgets, Wellen-Hintergrund** | **Sperrbildschirm mit Hintergrund und Benutzerbild** |
|---|---|
| ![Visualizer](docs/screenshots/visualizer.png) | ![Sperrbildschirm](docs/screenshots/lock-wallpaper.png) |
| **Live-Hintergrund, Dot-Visualizer, Equalizer, Kassette** | **App „Visualizer“** |
| ![Live-Hintergrund](docs/screenshots/live-desktop.png) | ![Visualizer-App](docs/screenshots/visualizer-app.png) |

Weitere Bilder: [Sperrbildschirm](docs/screenshots/lock.png) · [Rechtsklick-Menü](docs/screenshots/menu.png) ·
[Rechner in der Suche](docs/screenshots/calc.png) · [Widgets](docs/screenshots/settings-widgets.png) ·
[Dock & Leiste](docs/screenshots/settings-dock.png) · [Standard-Apps](docs/screenshots/settings-apps.png) ·
[Benutzer](docs/screenshots/settings-users.png) · [Info](docs/screenshots/settings-about.png)

## Funktionen

- **Eigener Wayland-Compositor** (`nothing-wm`, C, wlroots 0.20) mit XWayland, virtuellen Arbeitsflächen,
  Drag & Drop zwischen Apps, Sperrbildschirm (ext-session-lock), Bildschirmfotos (screencopy) und
  Zwischenablage-Protokollen.
- **Design im Nothing-Stil:** Schwarz/Weiß, Punktmatrix-Ziffern (selbst gezeichnet, keine Schriftart nötig),
  runde Karten, Beschriftungen in Monospace-Großbuchstaben. Helles und dunkles Design.
- **Wählbare Kontrastfarbe:** neun Vorgaben oder eine eigene Farbe. Sie gilt für Shell, X11-Titelleisten und
  libadwaita-Apps.
- **Hintergrundbild:** mitgelieferte Nothing-Motive (darunter sanfte Wellen), Systemhintergründe oder ein eigenes Bild.
- **Widgets:** Uhr (Punktmatrix), gestapelte Uhr (Stunden über Minuten), Ring-Uhr (rund, der Ring füllt sich
  mit den Sekunden), Analoguhr, Wetter (open-meteo, ohne Konto), Akku, System (CPU/RAM), Kalender, Notizen,
  Medien (MPRIS), runde Medien-Taste (Punktmatrix-Symbol, Ring zeigt den Fortschritt, Scrollen wechselt
  den Titel), Audio-Visualizer und Foto. Sie lassen sich frei verschieben.
- **Audio-Visualizer:** Auf Wunsch schlägt am unteren Bildschirmrand, hinter dem Dock, ein Band im Takt der
  laufenden Musik aus: als Welle, Balken oder Punktmatrix, in der Kontrastfarbe oder einer eigenen Farbe
  (Einstellungen → Widgets). Abgegriffen wird der Ton aller Apps über GStreamer oder `cava`.
- **Musik:** systemweiter **10-Band-Equalizer** über PipeWire mit Voreinstellungen (Flat, Bass, Treble, Vocal,
  Pop, Rock, Jazz, Classic) als Widget mit Cover und Player-Tasten; **Dot-Visualizer** (rund, sechs Modi: ein
  Gesicht, das zum Mauszeiger schaut und mitsingt, Puls, Wellen im Takt, Torus, Uhr, Laufschrift);
  **Kassetten-Deck** mit drehenden Spulen und Oszilloskop; die **Island**, eine schwarze Pille unter der Leiste
  mit dem laufenden Titel. Beim Darüberfahren klappt sie auf: Reiter **Musik** (Cover, Tasten, Fortschritt,
  Zufall, Lautstärke, Wiederholen) und **Geräte** (Audio-Ausgabe wechseln, auch mit Equalizer); und die App
  **Visualizer** mit sechs Szenen (Horizon, Nebula, Orbit, Phosphor, Contour, Ember).
- **Sitzungsstart:** Das Punkt-Logo setzt sich aus umherfliegenden Punkten zusammen, danach schreibt die
  Island ein handschriftliches „hallo“.
- **Themes** (Einstellungen → Themes): Vorlagen, die Farbe, Hintergrund, Ecken, Transparenz, Schrift und den
  Look der Musik-Widgets auf einmal setzen; „Überrasch mich“ würfelt ein Theme; per **Theme-Code** lässt sich
  ein Look kopieren und teilen.
- **Hintergrund-Karussell** (Super + Umschalt + W oder Rechtsklick → „Hintergrund wechseln“): alle
  Hintergründe als Karten in einer Reihe, Reiter Bilder, Fotos und Live.
- **Live-Hintergründe:** Schneewald, Blaue Stunde, Ereignishorizont (ein schwarzes Loch) und Glut, oder ein
  eigenes Video. Auf Wunsch folgt die **Kontrastfarbe dem Hintergrund**.
- **Sperrbildschirm:** große Punktmatrix-Uhr vor dem abgedunkelten Hintergrundbild, darunter das Benutzerbild
  (aus AccountsService oder `~/.face`, sonst der Anfangsbuchstabe auf der Kontrastfarbe). Während Musik läuft,
  zeigt eine Karte Titel, Cover und Steuerung.
- **Telefon-Ansicht:** Bei hochkantem Bildschirm (oder mit `form: phone`) gibt es stattdessen einen Startbildschirm mit
  App-Raster, Statusleiste und Home-Leiste, Wischgesten, automatisches Drehen und eine Bildschirmtastatur mit
  Umschalttaste auf dem Sperrbildschirm. So läuft sie auch auf dem
  [CMF Phone 1](https://github.com/bonbon08/cmf-phone1-arch).
- **Leiste:** Systemmenü, Name der aktiven App mit Fenstermenü, Punkte für die Arbeitsflächen, Netzwerk,
  Lautstärke, Akku, Uhr mit Kalender.
- **App-Symbole im Nothing-Stil:** Jede App bekommt automatisch ein einfarbiges Symbol auf einem runden,
  dunklen Grund, auch Apps ohne passendes Symbol. Das Motiv wird aus dem normalen Symbol herausgerechnet.
  Auf Wunsch lassen sich die Originalsymbole einschalten.
- **Dock:** angeheftete und laufende Apps, nach App gruppiert, mit Punkt für laufende Apps und Kontrastfarbe für
  die aktive. Anheften und Sortieren geht direkt, ohne Einstellungen:
  - Symbole im Dock **per Ziehen umsortieren**; eine Linie in Kontrastfarbe zeigt die Ablagestelle
  - Apps aus der **App-Suche ins Dock ziehen** oder dort per **Rechtsklick → „Im Dock behalten“** anheften
  - laufende Apps per Rechtsklick anheften; „Nach links/rechts verschieben“ und „Aus dem Dock entfernen“
  - bei vielen Apps werden die Symbole automatisch kleiner, damit alles auf den Bildschirm passt
  - **blendet sich aus**, sobald ein Fenster darüberliegt, und kommt zurück, wenn die Maus an den unteren Rand geht
  - Dialoge, Hilfsfenster und Apps mit `NoDisplay` in der `.desktop`-Datei bekommen kein Symbol
  - der Knopf für die App-Suche sitzt wahlweise links oder rechts (Einstellungen → Dock & Leiste)
- **Kontrollzentrum:** WLAN, Bluetooth, Dunkelmodus, *Nicht stören*, Lautstärke, Helligkeit, Kontrastfarbe, Ein/Aus.
- **Kacheln wie bei GNOME:** Fenster an die Leiste ziehen maximiert, an den linken oder rechten Rand ziehen ergibt
  eine Hälfte, an eine Ecke ein Viertel, also bis zu vier Fenster pro Bildschirm. Eine Vorschau zeigt die Zielfläche.
  Unter die Leiste lassen sich Fenster nicht schieben.
- **Einstellungs-App:** Darstellung, Widgets, Dock und Leiste, Arbeitsflächen, Standard-Apps, Tastatur,
  Benutzer (AccountsService) und Online-Konten (GNOME Online Accounts).
- **Benachrichtigungen** (`org.freedesktop.Notifications`).

## Installation (Arch Linux)

```sh
./install.sh --deps      # Abhängigkeiten per pacman (wlroots0.20, gtk4-layer-shell, …)
./install.sh             # bauen und nach /usr/local installieren
# oder als Paket:
makepkg -si
```

Danach abmelden und im Anmeldebildschirm (GDM/SDDM) die Sitzung **Nothing** wählen.

Ausprobieren ohne Abmelden, als Fenster innerhalb einer laufenden Wayland-Sitzung:

```sh
WLR_BACKENDS=wayland nothing-wm -s nothing-shell
```

> In diesem Modus ändert ein Wechsel von Kontrastfarbe oder Hell/Dunkel auch die GNOME-Einstellungen der
> umgebenden Sitzung, denn darüber folgen libadwaita-Apps dem Design.

## Tastenkürzel

| Kürzel | Aktion |
|---|---|
| Super + Leertaste | Apps und Suche (mit Rechner: `12*7`) |
| Super + A | Kontrollzentrum |
| Super + Eingabe / E / , | Terminal / Dateien / Einstellungen |
| Super + 1 … 0 | Arbeitsfläche wechseln |
| Super + Umschalt + 1 … 0 | Fenster auf Arbeitsfläche verschieben |
| Super + Strg + ← / → | Vorherige / nächste Arbeitsfläche |
| Super + Q / F / M | Schließen / Vollbild / Minimieren |
| Super + ↑ / ↓ | Maximieren / Wiederherstellen |
| Super + Ziehen links / rechts | Fenster verschieben / Größe ändern |
| Super + D | Schreibtisch anzeigen |
| Super + Umschalt + W | Hintergrund wechseln (Karussell) |
| Super + L | Sperren |
| Alt + Tab | Fenster wechseln; Alt halten und Tab erneut drücken blättert weiter, Umschalt rückwärts |
| Druck | Bildschirmfoto (`grim`) |
| Super + Umschalt + Esc | Abmelden |

Eigene Kürzel und Skripte steuern den Compositor über `nothing-msg`, siehe [IPC](docs/IPC.md).

## Dokumentation

| Seite | Inhalt |
|---|---|
| [Architektur](docs/ARCHITEKTUR.md) | Wie Compositor, Shell und Einstellungen zusammenspielen |
| [Konfiguration](docs/KONFIGURATION.md) | Alle Schlüssel von `config.json`, Umgebungsvariablen, Dateipfade |
| [IPC](docs/IPC.md) | Socket-Protokoll und `nothing-msg` |
| [Widget-SDK](docs/WIDGET_SDK.md) | Eigene Widgets schreiben |
| [Entwicklung & Tests](docs/ENTWICKLUNG.md) | Bauen, Code-Aufbau, Testen ohne Bildschirm und in einer VM |

## Stand und Grenzen

Getestet unter Arch Linux in einer QEMU/KVM-VM: Sitzung auf DRM, Wayland- und X11-Apps, Tastenkürzel,
Maus, Sperrbildschirm, Dock, App-Suche, Kontrollzentrum und Einstellungen. Ton, Bluetooth und WLAN konnten
mangels Hardware in der VM nicht geprüft werden, ebenso wenig ein echter Google-Login.

- Zum **Hinzufügen** von Google- oder Microsoft-Konten öffnet sich `gnome-control-center online-accounts`,
  weil GNOMEs Anmeldedialog nur dort steckt. Auflisten, Dienste schalten und Entfernen geht direkt in den
  Nothing-Einstellungen.
- Mehrere Monitore werden automatisch nebeneinander gesetzt; die Anordnung lässt sich nicht ändern.
  Skalieren und Abschalten geht unter Einstellungen → Bildschirme.
- X11-Fenster bekommen eine schlichte Titelleiste mit drei Knöpfen und ohne Titeltext.
- Kacheln geht nur durch Ziehen an den Rand; ein automatisches Kacheln gibt es nicht.

## Lizenz

MIT, siehe [LICENSE](LICENSE). `compositor/protocols/wlr-layer-shell-unstable-v1.xml` stammt aus
[wlr-protocols](https://gitlab.freedesktop.org/wlroots/wlr-protocols) und hat eigene Copyright-Angaben im Kopf.
„Nothing“ und Nothing OS sind Marken von Nothing Technology Ltd. Dieses Projekt ist eine inoffizielle
Hommage an deren Design und steht in keiner Verbindung zu dem Unternehmen.
