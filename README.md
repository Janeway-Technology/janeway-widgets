<!-- readme-kopf:anfang (erzeugt: dev/readme-kopf.py) -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Janeway-Technology/.github/main/assets/wortmarken/janeway-widgets-dunkel.svg">
    <img alt="Janeway Widgets" src="https://raw.githubusercontent.com/Janeway-Technology/.github/main/assets/wortmarken/janeway-widgets-hell.svg" width="440">
  </picture>
</p>

<p align="center"><b>Widgets für Jane on Android und Linux: Uhr, Weather, Calendar, Tasks und mehr in Janeway-Themes, als reine Daten ohne App-Update</b></p>

<p align="center"><a href="https://github.com/Janeway-Technology">Janeway Technology</a> › <a href="https://github.com/Janeway-Technology/janeway-suite">Janeway Suite</a> › Widgets</p>
<!-- readme-kopf:ende -->

---

## Was es ist

Widgets für den Startbildschirm, geliefert von Jane on Android (später Jane on Linux): Uhr in mehreren Varianten, Weather, Calendar, Contacts, Tasks, Messenger. Dieses Repo enthält **nur Daten**, keinen Code: Gestaltungen und die Janeway-Themes. Jane on lädt sie von hier, ein neues Widget oder Theme braucht also keine neue App-Version. Die schlanken Janeway-Apps und PWAs müssen dafür nichts selbst mitbringen.

## Stand

| Phase | Inhalt | Stand |
|---|---|---|
| 1 | Jane on Android in Module gegliedert | fertig (0.4.26) |
| 2 | Widget-Engine, 13 Widgets ohne Kontodaten, Material deckend, transparent, Frosted Glass, Liquid Glass | in Arbeit |
| 3 | Lesezugang je Gerät, dann Weather, Calendar, Tasks, Contacts | geplant |
| 4 | Messenger | geplant |

## Widgets

| Widget | Was es zeigt |
|---|---|
| Uhr | Die Zeit in Nevan, ab 4×2 mit Datum |
| Uhr groß | Riesige Ziffern, oben klein der Tag |
| Uhr analog | Zifferblatt mit Punkten, breit mit Zeit und Datum daneben |
| Uhr analog, schlicht | Nur Zeiger und Striche |
| Wortuhr | „Es ist viertel nach drei“ |
| Datum | Tag groß, Wochentag darüber |
| Monat | Der ganze Monat, heute hervorgehoben |
| Weltzeit | Berlin, New York, Tokio |
| Akku | Ladestand als Ring oder Balken |
| Jahr | Wie viel vom Jahr schon vorbei ist |
| Signet | Der Janeway-Kopf als Punktraster, breit mit Schriftzug |
| Uhr mit Signet | Kopf links, Zeit und Datum rechts |
| Tag auf einen Blick | Zeit, Datum, Akku, ab 4×4 mit Monat |

Jedes Widget hat Stufen je Größe: kleiner gezogen zeigt es weniger, größer mehr.

## Themes

`themes/themes.json` enthält alle Janeway-Themes (je 28 Farben für hell und dunkel), erzeugt aus `janeway-gui-elements`:

```bash
node_modules/.bin/tsx dev/themes-exportieren.ts janeway-widgets/themes/themes.json   # in janeway-suite
```

Ein Widget nimmt das in Jane on gewählte Theme, hell oder dunkel folgt dem System.

## Was Widgets können werden

- **Größe frei ziehbar:** Je nach Größe zeigt ein Widget mehr oder weniger (Uhr 2×1 nur Zeit, 4×2 mit Datum und nächstem Termin), gezeichnet für die echte Pixelgröße.
- **Material:** deckend, transparent, Frosted Glass, Liquid Glass. Ehrliche Grenze: Android lässt ein Widget den Hintergrund hinter sich nicht sehen, Glas wird deshalb nachgebildet (Tönung, Körnung, Kantenlicht), nicht echt weichgezeichnet.
- **Format:** `catalog.json` mit `format` und `engine` wie bei [janeway-wallpapers](https://github.com/Janeway-Technology/janeway-wallpapers), je Widget ein Ordner mit `widget.json` (Stufen nach Größe in dp, Elemente `zeit`, `datum`, `analog`, `wortuhr`, `monat`, `weltzeit`, `akku`, `jahr`, `signet`, `text`). Genaue Beschreibung: Plan `docs/superpowers/plans/2026-11-27-jane-on-android-widgets.md` in janeway-suite.

## Weiterführend

[janeway-device](https://github.com/Janeway-Technology/janeway-device) (Jane on Android und Linux) · [janeway-wallpapers](https://github.com/Janeway-Technology/janeway-wallpapers) · Spec `docs/superpowers/specs/2026-11-27-jane-on-android-module-und-widgets-design.md` in janeway-suite · [CHANGELOG.md](CHANGELOG.md)

© Janeway Technology, alle Rechte vorbehalten. Signet und Wortmarke sind Marken von Janeway Technology.

---

<p align="center"><sub>Janeway Technology · Neuruppin, Brandenburg</sub></p>
