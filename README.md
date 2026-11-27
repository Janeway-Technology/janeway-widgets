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
| 1 | Jane on Android in Module gegliedert | in Arbeit |
| 2 | Widget-Engine, Uhr in drei Varianten, Material deckend, transparent, Frosted Glass, Liquid Glass | geplant |
| 3 | Lesezugang je Gerät, dann Weather, Calendar, Tasks, Contacts | geplant |
| 4 | Messenger | geplant |

## Themes

`themes/themes.json` enthält alle Janeway-Themes (je 28 Farben für hell und dunkel), erzeugt aus `janeway-gui-elements`:

```bash
node_modules/.bin/tsx dev/themes-exportieren.ts janeway-widgets/themes/themes.json   # in janeway-suite
```

Ein Widget nimmt das in Jane on gewählte Theme, hell oder dunkel folgt dem System.

## Was Widgets können werden

- **Größe frei ziehbar:** Je nach Größe zeigt ein Widget mehr oder weniger (Uhr 2×1 nur Zeit, 4×2 mit Datum und nächstem Termin), gezeichnet für die echte Pixelgröße.
- **Material:** deckend, transparent, Frosted Glass, Liquid Glass. Ehrliche Grenze: Android lässt ein Widget den Hintergrund hinter sich nicht sehen, Glas wird deshalb nachgebildet (Tönung, Körnung, Kantenlicht), nicht echt weichgezeichnet.
- **Format:** `catalog.json` mit `format` und `engine` wie bei [janeway-wallpapers](https://github.com/Janeway-Technology/janeway-wallpapers), je Widget ein Ordner mit `widget.json`. Die genaue Beschreibung folgt mit der Engine in Phase 2.

## Weiterführend

[janeway-device](https://github.com/Janeway-Technology/janeway-device) (Jane on Android und Linux) · [janeway-wallpapers](https://github.com/Janeway-Technology/janeway-wallpapers) · Spec `docs/superpowers/specs/2026-11-27-jane-on-android-module-und-widgets-design.md` in janeway-suite · [CHANGELOG.md](CHANGELOG.md)

© Janeway Technology, alle Rechte vorbehalten. Signet und Wortmarke sind Marken von Janeway Technology.

---

<p align="center"><sub>Janeway Technology · Neuruppin, Brandenburg</sub></p>
