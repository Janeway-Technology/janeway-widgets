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
| 2 | Widget-Engine, 14 Widgets ohne Kontodaten, Material deckend, transparent, Frosted Glass, Liquid Glass | fertig (0.4.29) |
| 3 | Lesezugang per API-Schlüssel, Daten-Widgets für Calendar, Tasks, Weather, Contacts (6 Gestaltungen, Engine 3) | fertig (0.4.30) |
| 4 | Neue Uhren, Kalender und Aufgaben, Schrift je Widget wählbar (Nevan oder Punkte, Engine 4) | fertig (0.4.33) |
| 5 | Kalender mit Terminen, runder Rechner, Stern bei Aufgaben, Farbmodus je Widget (Engine 5) | fertig (0.4.34) |
| 6 | Messenger | geplant |

## Widgets

Gestaltung „Nothing, aber Janeway“: Punktmatrix mit runden Punkten, Monochrom aus dem Theme mit einem Akzent (`primary`), große runde Formen. Die Uhren und Rechner brauchen Engine 2, die sechs Daten-Widgets (Termine, Aufgaben, Wetter, Favoriten, Tag) Engine 3 (Jane on Android ab 0.4.30). Die fünf neuen (Digitaluhr, Uhr gestapelt, Kalender Monat, Kalender Heute, Aufgaben) brauchen Engine 4 (ab 0.4.33). Ab Engine 4 wählt man je Widget die Schrift: wie gestaltet, Nevan oder Punkte; getauscht wird jedes Element, das die Gestaltung in Nevan oder Punkten setzt.

| Vorschau | Widget |
|:---:|---|
| <img src="widgets/uhr_punkte/preview.png" width="120" alt="Uhr Punktmatrix"> | **Uhr Punktmatrix**<br>Die Uhrzeit in runden Punkten, ab 4×2 mit Datum. |
| <img src="widgets/uhr_rund/preview.png" width="120" alt="Uhr rund"> | **Uhr rund**<br>Runde Analoguhr mit Punkten, die aktuelle Stunde im Akzent. |
| <img src="widgets/uhr_gross_punkte/preview.png" width="120" alt="Uhr groß Punktmatrix"> | **Uhr groß Punktmatrix**<br>Riesige Punktziffern, klein gezogen Stunde über Minute. |
| <img src="widgets/wortuhr/preview.png" width="120" alt="Wortuhr"> | **Wortuhr**<br>Die Zeit in Worten: „Es ist viertel nach drei“. |
| <img src="widgets/datum_rund/preview.png" width="120" alt="Datum rund"> | **Datum rund**<br>Der Tag als Punktziffer im Kreis, Wochentag und Monat klein. |
| <img src="widgets/monat_punkte/preview.png" width="120" alt="Monat Punktraster"> | **Monat Punktraster**<br>Der Monat als Punkte, heute im Akzent. |
| <img src="widgets/jahr_punkte/preview.png" width="120" alt="Jahr 365 Punkte"> | **Jahr 365 Punkte**<br>Jeder Tag des Jahres ein Punkt, heute im Akzent. |
| <img src="widgets/tag_ring/preview.png" width="120" alt="Tag Punktring"> | **Tag Punktring**<br>Wie viel vom Tag vorbei ist, als Ring aus Punkten. |
| <img src="widgets/akku_ring/preview.png" width="120" alt="Akku Punktring"> | **Akku Punktring**<br>Ladestand als runder Punktring. |
| <img src="widgets/weltzeit/preview.png" width="120" alt="Weltzeit"> | **Weltzeit**<br>Berlin, New York und Tokio in Punktziffern. |
| <img src="widgets/signet/preview.png" width="120" alt="Signet"> | **Signet**<br>Der Janeway-Kopf als Punktraster. |
| <img src="widgets/uhr_signet/preview.png" width="120" alt="Uhr und Signet"> | **Uhr und Signet**<br>Janeway-Kopf links, Zeit und Datum rechts. |
| <img src="widgets/tag_blick/preview.png" width="120" alt="Tag auf einen Blick"> | **Tag auf einen Blick**<br>Zeit, Datum, Akku und der Monat in Punkten. |
| <img src="widgets/rechner/preview.png" width="120" alt="Rechner"> | **Rechner**<br>Rechnen auf dem Startbildschirm: Ziffern, + − × ÷, Komma, Prozent. |
| <img src="widgets/termine_liste/preview.png" width="120" alt="Termine (Calendar)"> | **Termine (Calendar)**<br>Deine nächsten Termine aus Calendar, mit Uhrzeit in Punkten. |
| <img src="widgets/aufgaben_liste/preview.png" width="120" alt="Aufgaben (Tasks)"> | **Aufgaben (Tasks)**<br>Offene Aufgaben aus Tasks, heute Fälliges zuerst. |
| <img src="widgets/wetter_breit/preview.png" width="120" alt="Wetter breit (Weather)"> | **Wetter breit (Weather)**<br>Temperatur in Punkten, Wetterbild, Tiefst- und Höchstwert. |
| <img src="widgets/wetter_rund/preview.png" width="120" alt="Wetter rund (Weather)"> | **Wetter rund (Weather)**<br>Das Wetter deines Ortes als runder Punkt-Kreis. |
| <img src="widgets/favoriten_ring/preview.png" width="120" alt="Favoriten (Contacts)"> | **Favoriten (Contacts)**<br>Bis zu sechs Favoriten aus Contacts, Initialen in Punktringen. |
| <img src="widgets/tag_daten/preview.png" width="120" alt="Tag (Calendar und Weather)"> | **Tag (Calendar und Weather)**<br>Nächster Termin und das Wetter auf einen Blick. |
| <img src="widgets/digitaluhr/preview.png" width="120" alt="Digitaluhr"> | **Digitaluhr**<br>Die Uhrzeit groß in Nevan oder Punkten, darunter das Datum. |
| <img src="widgets/uhr_gestapelt/preview.png" width="120" alt="Uhr gestapelt"> | **Uhr gestapelt**<br>Stunden über Minuten, groß in Punkten oder Nevan. |
| <img src="widgets/kalender/preview.png" width="120" alt="Kalender Monat"> | **Kalender Monat**<br>Der Monat mit allen Tagen, heute hervorgehoben, dazu das Datum groß. |
| <img src="widgets/kalender_heute/preview.png" width="120" alt="Kalender Heute"> | **Kalender Heute**<br>Das Datum groß, daneben deine nächsten Termine aus Calendar. |
| <img src="widgets/aufgaben_heute/preview.png" width="120" alt="Aufgaben"> | **Aufgaben**<br>Wie viel offen ist, groß, und die nächsten Aufgaben aus Tasks. |
| <img src="widgets/kalender_termine/preview.png" width="120" alt="Kalender mit Terminen"> | **Kalender mit Terminen**<br>Der Monat mit Punkten an Tagen mit Terminen, darunter die nächsten Termine. |
| <img src="widgets/rechner_rund/preview.png" width="120" alt="Rechner rund"> | **Rechner rund**<br>Runde Tasten in Theme-Farben, die Anzeige groß in Nevan oder Punkten. |

Die Daten-Widgets enthalten nie Daten: Jane on holt sie mit dem Lesezugang der Person selbst, die Vorschaubilder zeigen erfundene Beispiele. Neu in Engine 3: Elemente `termine`, `aufgaben`, `wetter`, `favoriten` (Kasten aus `x`, `y`, `breite`, `hoehe`, `zeilen`, bei `wetter` `stil` `voll` oder `kompakt`).

Jedes Widget hat Stufen je Größe (2×2, 4×2, 4×4): kleiner gezogen zeigt es weniger, größer mehr. Neu in Engine 2: Elemente `punktring` und `punktraster`, Rechner (`rechner`), Schrift `punkte`, `form` (eckig oder rund), `versalien` und `gitter`.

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
