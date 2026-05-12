# Troubleshooting

## Creator oeffnet nicht

- Pruefe `Config.CreatorGroups`
- Pruefe `Config.CreatorCommand`
- Pruefe, ob der Spieler wirklich berechtigt ist

## Fahrzeuge erscheinen nicht

- Pruefe die SQL-Tabelle `owned_vehicles`
- Pruefe `rw_state`
- Pruefe `rw_garage`
- Pruefe die Fahrzeugkategorie

## Abschleppen / Verwahren funktioniert nicht

- Pruefe die Naehe zum Abschlepphof
- Pruefe `Config.ImpoundCommandDistance`
- Pruefe `Config.TowJobs`

## Fahrzeugbilder fehlen

- Pruefe `html/img/vehicles/*.png`
- Fallback ist `default.png`

