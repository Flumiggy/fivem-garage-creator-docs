# Garage Creator

Der Creator wird ueber den Ingame-Command `garagecreator` geoeffnet, wenn der Spieler in `Config.CreatorGroups` berechtigt ist.

## Funktionen

- Garagen erstellen
- Abschlepphoefe erstellen
- Versicherungen erstellen
- Open Points setzen
- Store Points setzen
- Spawn Points setzen
- Radius pro Punkt anpassen
- Open Point als Marker oder NPC darstellen
- NPC-Model fuer Open Points setzen

## Wichtige Dateien

- `html/creator.js`
- `html/creator.css`
- `client/client.lua`
- `server/server.lua`

## Hinweise

- Punkte werden serverseitig gespeichert.
- Creator-Aenderungen aktualisieren die Garage-Cache-Daten.
- Der Creator ist fuer kleine, nachvollziehbare Anpassungen gebaut und nicht fuer ein komplett neues UI-System.

