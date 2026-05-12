# Troubleshooting

## Garage oeffnet nicht

Pruefe:

- laeuft `es_extended`?
- ist die Resource mit `ensure` gestartet?
- ist `Config.ESXResource` korrekt?

## Creator oeffnet nicht

Pruefe:

- ist der Spieler in `Config.CreatorGroups`?
- stimmt `Config.CreatorCommand`?
- sind die Server-Callbacks geladen?

## Fahrzeuge erscheinen nicht

Pruefe:

- sind die SQL-Tabellen importiert?
- stimmt der Fahrzeugtyp?
- ist die Garage aktiv?
- stimmt `rw_state`?

## Abschlepphof / Verwahrung klappt nicht

Pruefe:

- bist du nah genug am Abschlepphof?
- stimmt `Config.ImpoundCommandDistance`?
- ist dein Job in `Config.TowJobs` erlaubt?

## Vehicle Keys machen Probleme

Pruefe:

- stimmt der Resource-Name in `Config.VehicleKeysResource`?
- ist `Config.UseVehicleKeys` gewollt aktiv?
- blockiert die externe Keys-Resource den Lock-Zustand?

## Bilder fehlen in der NUI

Pruefe:

- liegen die Fahrzeugbilder in `html/img/vehicles/`?
- gibt es fuer das Modell ein `default.png`-Fallback?
- stimmt der Dateiname genau?

