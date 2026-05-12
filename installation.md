# Installation

## Voraussetzungen

- FiveM Server
- ESX
- `mysql-async`
- passende Fahrzeugschluessel-Resource, wenn `Config.UseVehicleKeys = true`

## Dateien

Die Resource liegt als Ordner `Flumiggy_CreatorGarage` vor und enthaelt:

- `fxmanifest.lua`
- `shared/config.lua`
- `client/client.lua`
- `server/server.lua`
- `html/`
- `Flumiggy_Garage_complete.sql`

## Setup

1. Resource in den `resources`-Ordner legen.
2. SQL aus `Flumiggy_Garage_complete.sql` importieren.
3. `shared/config.lua` an den Server anpassen.
4. Resource in der `server.cfg` starten:

```cfg
ensure Flumiggy_CreatorGarage
```

## Wichtige Hinweise

- Die Resource erwartet `es_extended`.
- Fuer Fahrzeugbilder wird `html/img/vehicles/*.png` genutzt.
- Creator-Zugriff wird ueber `Config.CreatorGroups` gesteuert.

