# Events & Exports

## Client Events

- `rw_garage:receiveGarageCache`
- `vehicles_keys:vehicleLockChanged`
- `rw_garage:updateOutVehiclePosition`

## Server Callbacks

- `rw_garage:getVehicles`
- `rw_garage:getOutVehiclesToRespawn`
- `rw_garage:takeOutVehicle`
- `rw_garage:storeVehicle`
- `rw_garage:claimImpound`
- `rw_garage:claimInsurance`
- `rw_garage:impoundVehicle`
- `rw_garage:markDestroyed`
- `rw_garage:creator:hasAccess`
- `rw_garage:creator:getData`
- `rw_garage:creator:saveGarage`
- `rw_garage:creator:addPoint`
- `rw_garage:creator:deletePoint`
- `rw_garage:creator:deleteGarage`

## Vehicle Keys Integration

Die Resource nutzt bei aktivierten Schluesseln die externe Vehicle-Keys-Resource ueber deren Exports.

## Cache

Der Server schickt die Garage-Daten per `rw_garage:receiveGarageCache` an die Clients.

