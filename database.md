# Datenbank

Die SQL-Definition liegt in `Flumiggy_Garage_complete.sql`.

## Tabellen

- `rw_garages`
- `rw_garage_points`
- `owned_vehicles`

## `rw_garages`

Speichert die Garagenarten:

- `garage`
- `impound`
- `insurance`

Wichtige Felder:

- `garage_id`
- `label`
- `garage_kind`
- `garage_type`
- `active`

## `rw_garage_points`

Speichert die Punkte:

- `open`
- `store`
- `spawn`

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

## `owned_vehicles`

Zusatzspalten fuer den Garage-Workflow:

- `rw_state`
- `rw_garage`
- `rw_impound_price`
- `rw_insurance_price`
- `rw_last_position`
- `rw_fuel`
- `damage`
- `body_damage`
- `engine_damage`

