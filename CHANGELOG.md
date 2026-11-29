# Changelog

## 0.1.9 · 2026-11-29

Engine-5-Gestaltungen wieder da (`kalender_termine`, `rechner_rund`, `aufgaben_heute` und `kalender_heute` mit `aktion`/`stern`): der gui-Renderer kennt Engine 5 (gui-elements 0e794894).

## 0.1.7 · 2026-11-29

Engine 5 (Jane on Android ab 0.4.34): `kalender_termine` (Monat mit Punkten an Tagen mit Terminen, dazu die nächsten Termine) und `rechner_rund` (runde Tasten, Anzeige in Nevan). Neue Felder: `monat.termine`, `aktion` (aufgaben: abhaken|stern|oeffnen, termine: oeffnen), `aufgaben.stern`, `rechner.stil` (flach|rund) und auf Gestaltungsebene `farben` (mono|akzent|farbig). `aufgaben_heute` und `kalender_heute` nutzen `aktion` und den Stern und brauchen jetzt Engine 5.

## 0.1.6 · 2026-11-28

Fünf neue Gestaltungen mit `engine` 4 (Jane on Android ab 0.4.33): Digitaluhr (Nevan), Uhr gestapelt (Punkte, Minuten im Akzent), Kalender Monat (mit Zahlen, ohne Kontodaten), Kalender Heute (Datum groß, Termine aus Calendar) und Aufgaben (Zahl der offenen Aufgaben groß, dazu die Liste). Neu in Engine 4: die Schrift wählt die Person je Widget (Nevan oder Punkte), `aufgaben` mit `stil` `zahl`.

## 0.1.5 · 2026-11-28

Sechs Daten-Widgets (`engine` 3, Jane on Android ab 0.4.30): Termine (Calendar), Aufgaben (Tasks), Wetter breit und rund (Weather), Favoriten (Contacts) und Tag (Calendar und Weather). Neue Elemente `termine`, `aufgaben`, `wetter`, `favoriten`, Feld `zeilen`. Die Gestaltungen enthalten nie Daten und nie Adressen, abgerufen wird allein in der App.

## 0.1.4 · 2026-11-28

Je Widget ein Vorschaubild (`preview.png`, aus der Engine gerendert) und die Vorschauen in der README.

## 0.1.3 · 2026-11-28

Vierzehn neue Widgets „Nothing, aber Janeway“ ersetzen die dreizehn der ersten Fassung: Punktmatrix-Schrift mit runden Punkten, Punktringe (Akku, Tag, Jahr), Punktraster (Monat, Jahr mit 365 Punkten), runde Widgets, ein Rechner. Alle `engine` 2 (Jane on Android ab 0.4.29). Neue Elemente `punktring`, `punktraster`, `rechner`, Schrift `punkte`, `form`, `versalien`, `gitter`.

## 0.1.2 · 2026-11-27

Dreizehn Widgets ohne Kontodaten (Uhren, Wortuhr, Datum, Monat, Weltzeit, Akku, Jahr, Signet, Kombinationen), je mit Stufen nach Größe.

## 0.1.1 · 2026-11-27

README-Kopf mit Wortmarke „Janeway Widgets“ und Brotkrume, erzeugt aus `docs/architecture/abhaengigkeiten.json`.

## 0.1.0 · 2026-11-27

Repo angelegt: README mit Phasen, `themes/themes.json` (45 Janeway-Themes aus gui-elements), leerer `catalog.json`.
