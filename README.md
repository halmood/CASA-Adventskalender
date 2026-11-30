# CASA-Adventskalender

24 Türchen KI-Wissen mit Augenzwinkern für die Mitarbeitenden der LBS NordWest – vom Team KI-Strategie und Innovation.

Mischung aus allgemeinen KI-Tipps, CASA-Kniffen, überraschender Technik-/KI-Geschichte und einer Prise Humor, viele Türchen mit Mini-Quiz.

## Funktionsweise
- Eine einzige Datei: `index.html` (keine Abhängigkeiten, keine externen Dienste).
- Türchen öffnen sich ab dem jeweiligen Dezembertag, 0:00 Uhr deutscher Zeit (`JAHR` und `ZEITZONE` oben im Skript).
- Geöffnete Türchen merkt sich der Browser lokal (localStorage), es werden keine Daten übertragen.
- **Vorschau aller Türchen:** Seite mit `?vorschau` aufrufen, z. B. `…/index.html?vorschau`.

## CASA-Avatar
Das offizielle Avatar-Bild als `casa-avatar.png` neben `index.html` ablegen. Fehlt die Datei, zeigt der Kalender einen gezeichneten Platzhalter.

## Inhalte anpassen
Alle Texte stehen im Array `TUERCHEN` in `index.html`. Pro Türchen: `art` (`tipp`, `casa`, `wissen`, `humor`, `fest`), `titel`, `text`, optional `prompt`, `quiz` und `zwinker`.

## Veröffentlichen mit GitHub Pages
Settings → Pages → Source: „Deploy from a branch“ → Branch `main`, Ordner `/ (root)` → Save.
Danach ist der Kalender unter `https://halmood.github.io/CASA-Adventskalender/` erreichbar.
