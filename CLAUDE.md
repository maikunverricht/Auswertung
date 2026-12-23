# Auswertung

> Gemeinsame Regeln aller Werkzeuge stehen in `.claude/rules/` (Kette L1–L4, Schritte 1–11, gemeinsame Blöcke, Beispielmodus, Arbeitsweise). Werkzeug mit Maik durchgehen: Skill `werkzeug-durchgehen`. Ruhiger Aufbau, Bewegung und Lesbarkeit: Skill `usability`.

## Was es ist

Auswertungen über die Planungsdaten und Zeitbuchungen (Rohdaten `wb-ausw-raw`, Einstellungen `wb-ausw-cfg`, Stand `wb-ausw-stand`/`wb-auswertung-stand` für das Dashboard des Arbeitsplatzes). Kein eigener Schritt der Kette, liest aber deren Lesekopien.

## Hinweise

- Block `WBDockUnterpunkte`: Ansichten als Unterpunkte im Dock des Arbeitsplatzes.
- Filter, Sortierung und Reihen liegen in `wb-ausw-*`; nur Lesekopien anderer Werkzeuge lesen, nie schreiben.

## Immer

- Gemergt wird erst nach Maiks ausdrücklichem „Merge“.
- Allein geöffnet und im Arbeitsplatz (`?im=arbeitsplatz`) prüfen, mit Beispieldaten und mit echten Daten.
