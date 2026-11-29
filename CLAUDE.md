# janeway-widgets

Öffentliches Daten-Repo: Widget-Gestaltungen und Janeway-Themes für Jane on (Android, später Linux). Kein Code.
Jane on lädt von `raw.githubusercontent.com/Janeway-Technology/janeway-widgets/main/`. Spec:
`docs/superpowers/specs/2026-11-27-jane-on-android-module-und-widgets-design.md` (janeway-suite).

- **Öffentlich:** nur Gestaltung, nie Geheimnisse, keine Daten von Personen. Adressen für Daten und Tipp-Ziele
  kommen aus der App, nie aus diesem Repo.
- **`themes/themes.json` nie von Hand:** `node_modules/.bin/tsx dev/themes-exportieren.ts janeway-widgets/themes/themes.json`
  in janeway-suite (Quelle `janeway-gui-elements/src/lib/themes.ts`).
- `format`/`engine` wie bei janeway-wallpapers: `engine` nur anheben, wenn ältere APKs etwas nicht können.
- **Neue `engine` erst pushen, wenn der gui-Renderer (`janeway-gui-elements/src/startwidget/`) sie kennt:** dessen Tests
  lesen dieses Repo, sonst ist gui main für alle rot (2026-11-29, Engine 5).
- README ohne Gedankenstriche; Kopf erzeugt `python3 -I dev/readme-kopf.py schreibe janeway-widgets janeway-widgets`.
- VERSION + CHANGELOG bei jeder Änderung (Patch).
