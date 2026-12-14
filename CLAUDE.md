# CLAUDE.md – Nord Stage Patches

**Jede Sitzung (lokal auf dem Mac oder in der Cloud) trägt neues, dauerhaftes Wissen hier in CLAUDE.md nach**, im selben PR wie die Arbeit. Lokale Claude-Code-Sitzungen sehen kein Projektgedächtnis, nur diese Datei.

Antworten auf Deutsch, Schweizer Schreibung (ss statt ß).

## Zweck

Freie Programme (Patches) für den Nord Stage 4 (und später Stage 3) zum Herunterladen, mit Hörprobe. Live: https://thwnet.github.io/nord-stage-patches/

Auf dem Mac: `~/dev/music-apps/nord-stage-patches`. Die Kopien unter `~/dev/music-apps/ns4-buddy/nord-stage-patches` und in den Projektdateien sind alt und ohne Git, nicht dort arbeiten.

## Aufbau

- `index.html`: ganze Seite, statisch, ohne Build. Lädt `patches.json` per `fetch` und baut daraus die Liste. Ist die Liste leer, steht ein Hinweis (`#empty`).
- `patches.json`: Liste der Patches (Format im `README.md`).
- `patches/`: die Dateien (`.ns4p` für Stage 4). `audio/`: Hörproben (`.mp3`, `.m4a`, `.wav`). `icons/`: Dateisymbole.
- `datenschutz.html`: Datenschutz. `.nojekyll`: Pages liefert unverändert aus.

## Einen Patch dazulegen

1. Datei nach `patches/`, Hörprobe nach `audio/`.
2. Eintrag in `patches.json` mit `name`, `model` (`stage3` oder `stage4`), `file` (beginnt mit `patches/`, ohne `..`), optional `audio` (beginnt mit `audio/`) und `note` in `de`, `en`, `it`, `es`.

## Sprachen und Darstellung

- Vier Sprachen: Englisch (Standard), Deutsch, Italienisch, Spanisch, über Attribute `data-de`, `data-en`, `data-it`, `data-es`. Neue Texte immer in allen vier.
- Sprache in `localStorage` `nord-patches-lang`, Hell/Dunkel in `ns4-theme` (gleich wie die NS4-Buddy-Website).
- Hinweis auf der Seite: Nord Stage ist eine Marke von Clavia, die Seite gehört nicht zu Clavia. Drinlassen.

## Deploy

GitHub Pages aus `main`, Stammordner, ohne Build. Lokal prüfen mit `python3 -m http.server` (wegen `fetch` nicht per `file://`).

## Bezug zu NS4 Buddy

Geladen werden die Patches mit dem Nord Sound Manager. Auf der Bühne schaltet dann NS4 Buddy (iPad `thwnet/iPad-NS4`, Android `thwnet/NS4-Buddy-Android`) diese Programme um. Gestaltung wie die Produktseite `thwnet/ns4-buddy`.

## Arbeitsweise

- Gearbeitet wird gegen `main`. Änderungen über einen PR gegen `main`.
- Bei einer PR-Nummer immer den Branch dazuschreiben.
