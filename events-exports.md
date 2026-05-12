# Events & Exports

## Client Events

### `rw_garage:receiveGarageCache`

Empfaengt die aktuelle Garage-Struktur vom Server.

### `vehicles_keys:vehicleLockChanged`

Reagiert auf Aenderungen am Fahrzeugschloss aus der externen Keys-Resource.

### `rw_garage:updateOutVehiclePosition`

Speichert die Position eines ausgeparkten Fahrzeugs.

## Server Callbacks

### `rw_garage:getVehicles`

Liefert Fahrzeuge fuer Garage, Impound oder Insurance.

### `rw_garage:getOutVehiclesToRespawn`

Liefert ausgeparkte Fahrzeuge, die nach einem Restart wiederhergestellt werden koennen.

### `rw_garage:takeOutVehicle`

Setzt ein Fahrzeug auf `out` und laesst es ausparken.

### `rw_garage:storeVehicle`

Speichert ein Fahrzeug wieder in einer Garage.

### `rw_garage:claimImpound`

Erlaubt das Freikaufen aus dem Abschlepphof.

### `rw_garage:claimInsurance`

Erlaubt die Wiederherstellung ueber die Versicherung.

### `rw_garage:impoundVehicle`

Setzt ein Fahrzeug auf Verwahrung.

### `rw_garage:markDestroyed`

Markiert ein Fahrzeug als zerstört.

### Creator Callbacks

- `rw_garage:creator:hasAccess`
- `rw_garage:creator:getData`
- `rw_garage:creator:saveGarage`
- `rw_garage:creator:addPoint`
- `rw_garage:creator:deletePoint`
- `rw_garage:creator:deleteGarage`

## Vehicle Keys

Wenn die Schluessel-Integration aktiv ist, spricht die Resource mit der externen Keys-Resource ueber ihre Exports.

Das ist wichtig fuer:

- Eigentumspruefung
- Copy-Keys
- geteilte Schluessel

## Warum diese Trennung sinnvoll ist

- der Client kuemmert sich um UI und Interaktion
- der Server sichert Daten und Rechte ab
- externe Systeme wie Keys werden nur an der Stelle angesprochen, wo sie gebraucht werden

