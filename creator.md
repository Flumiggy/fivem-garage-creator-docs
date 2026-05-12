# Garage Creator

Der Creator ist das Werkzeug, mit dem du Garagen, Abschlepphoefe und Versicherungen direkt ingame platzierst.

## Zweck

Mit dem Creator kannst du:

- neue Standorte anlegen
- Open Points setzen
- Store Points setzen
- Spawn Points setzen
- die Radius-Groesse pro Punkt anpassen
- Open Points als Marker oder NPC darstellen
- ein Ped-Model fuer den NPC festlegen

## Zugriff

Der Creator wird ueber den konfigurierten Command geoeffnet, meist `garagecreator`.
Der Zugriff wird serverseitig ueber `Config.CreatorGroups` geprueft.

## Typischer Ablauf

1. Creator oeffnen
2. gewünschte Kategorie waehlen
3. Garage oder Punkt anlegen
4. Position setzen
5. Radius oder Sichtbarkeitsart anpassen
6. speichern

## Wichtige Punktarten

- `open` oeffnet die Garage
- `store` parkt Fahrzeuge ein
- `spawn` legt Spawnpunkte fest

## Darstellungsarten fuer Open Points

- `marker`
- `npc`

Wenn `npc` genutzt wird, kann ein Ped-Model gespeichert werden.

## Was im Hintergrund gespeichert wird

Der Creator speichert nicht nur die Position, sondern auch Dinge wie:

- Heading
- Radius
- Sortierfolge
- Display-Typ
- Ped-Model

## UI-Verhalten

Die Creator-Oberflaeche ist so gedacht, dass du Punkte im Blick behalten kannst, ohne die Logik neu schreiben zu muessen.
Darum werden die Daten serverseitig gespeichert und dann an die Clients verteilt.

## Gute Praxis

- erst einen Standort anlegen, dann Punkte setzen
- Namen und Typen konsistent halten
- nur vorhandene Point-Typen verwenden
- bei neuen UIs keine bestehende Creator-Logik entfernen, wenn sie schon funktioniert

