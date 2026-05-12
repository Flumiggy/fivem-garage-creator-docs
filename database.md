# Database

Die SQL-Struktur liegt in `Flumiggy_Garage_complete.sql`.

## Tabellen

### `rw_garages`

Speichert die uebergeordneten Garagen, Abschlepphoefe und Versicherungen.

Wichtige Felder:

- `garage_id`
- `label`
- `garage_kind`
- `garage_type`
- `active`

### `rw_garage_points`

Speichert die konkreten Punkte eines Standorts.

Wichtige Felder:

- `garage_id`
- `point_type`
- `x`
- `y`
- `z`
- `heading`
- `radius`
- `sort_order`
- `display_type`
- `ped_model`

### `owned_vehicles`

Hier werden die Fahrzeuginfos erweitert.

Wichtige Felder:

- `rw_state`
- `rw_garage`
- `rw_impound_price`
- `rw_insurance_price`
- `rw_last_position`
- `rw_fuel`
- `damage`
- `body_damage`
- `engine_damage`

## Datenlogik

- `rw_state = stored` bedeutet in der Garage
- `rw_state = out` bedeutet draussen
- `rw_state = impounded` bedeutet abgeschleppt
- `rw_state = destroyed` bedeutet zerstört

## Warum das wichtig ist

Mit dieser Trennung kann die Resource:

- Fahrzeuge nur in der richtigen Garage zeigen
- draussen stehende Fahrzeuge persistent halten
- Kosten fuer Verwahrung und Versicherung sauber berechnen

