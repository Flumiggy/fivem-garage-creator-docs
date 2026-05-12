# Konfiguration

Die zentrale Konfiguration liegt in `shared/config.lua`.

## Wichtige Werte

- `Config.ESXResource`
- `Config.VehicleKeysResource`
- `Config.UseVehicleKeys`
- `Config.CreatorCommand`
- `Config.OpenKey`
- `Config.Blips`
- `Config.State`
- `Config.WarpIntoVehicle`
- `Config.SpawnVehicleLocked`
- `Config.ImpoundCommandDistance`
- `Config.TowJobs`
- `Config.DefaultGarageByType`

## Fahrzeugschluessel

Wenn `Config.UseVehicleKeys = true`, prueft die Resource neben dem Fahrzeugbesitzer auch die Schluessel-Logik der externen Vehicle-Keys-Resource.

## Auspark-Verhalten

- `Config.RespawnOutVehiclesAfterRestart` steuert, ob ausgeparkte Fahrzeuge persistent bleiben.
- `Config.OutVehiclePositionSaveInterval` sichert den Zustand waehrend der Fahrt.
- `Config.RecoverOutVehiclesOnStart` sollte fuer persistente Out-Fahrzeuge `false` bleiben.

## Blips

Mit `Config.Blips` kannst du die Anzeige fuer:

- Garage
- Abschlepphof
- Versicherung

steuern.

