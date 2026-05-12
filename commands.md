# Commands

## `garagecreator`

Oeffnet den Creator fuer berechtigte Spieler.

## `garagecreatorclose`

Schliesst den Creator wieder und setzt die NUI sauber zurueck.

## `verwahren`

Verwahrt das naechste Fahrzeug am Abschlepphof.

Was dabei passiert:

- die Naehe zum Abschlepphof wird geprueft
- das naechste Fahrzeug wird gesucht
- Fahrzeugdaten werden gelesen
- eine kurze Animation laeuft
- die Verwahrung wird serverseitig bestaetigt
- das Fahrzeug wird aus der Welt entfernt

## `gc_reload`

Laedt den Garage-Cache neu.
Das ist praktisch, wenn du Creator-Daten geaendert hast und direkt testen willst.

## Hinweise

- Commands werden im Client oder Server dort registriert, wo die Logik hingehört
- Berechtigungen sollten immer serverseitig abgesichert werden
- bei Force-Commands nie nur auf UI oder Anzeige vertrauen

