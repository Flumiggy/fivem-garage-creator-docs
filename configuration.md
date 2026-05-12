# Configuration

Die zentrale Konfiguration liegt in `shared/config.lua`.

## Core Settings

- `Config.ESXResource` bestimmt, welche ESX-Resource genutzt wird.
- `Config.VehicleKeysResource` ist der Name der externen Schluessel-Resource.
- `Config.UseVehicleKeys` aktiviert die Schluessel-Pruefung.
- `Config.CreatorCommand` definiert den Creator-Befehl.
- `Config.OpenKey` ist die Interaktionstaste.

## Verhalten der Fahrzeuge

- `Config.WarpIntoVehicle` steuert, ob der Spieler beim Spawn direkt ins Fahrzeug gesetzt wird.
- `Config.SpawnVehicleLocked` steuert, ob das Fahrzeug nach dem Spawn verschlossen ist.
- `Config.RespawnOutVehiclesAfterRestart` bestimmt, ob draussen stehende Fahrzeuge nach einem Restart wiederhergestellt werden.
- `Config.OutVehiclePositionSaveInterval` definiert, wie oft die Position im Hintergrund gesichert wird.
- `Config.RecoverOutVehiclesOnStart` sollte fuer persistente Out-Fahrzeuge deaktiviert bleiben.

## Open Point Verhalten

- `Config.OpenPoint.DefaultDisplayType` legt fest, ob Punkte standardmaessig als Marker oder NPC erscheinen.
- `Config.OpenPoint.DefaultPedModel` ist das Standard-Ped fuer NPC-Open-Points.
- `Config.OpenPoint.PedSpawnDistance` bestimmt, ab wann NPCs geladen werden.
- `Config.OpenPoint.PedZOffset` hilft, wenn NPCs zu hoch oder zu tief stehen.

## Blips

`Config.Blips` steuert die Kartenmarkierungen fuer:

- Garage
- Abschlepphof
- Versicherung

## Preise

`Config.Prices` enthaelt die Kosten fuer:

- Impound
- Insurance

jeweils getrennt nach Fahrzeugtyp.

## Berechtigungen

`Config.CreatorGroups` bestimmt, wer den Creator oeffnen darf.

## Tow Jobs

`Config.TowJobs` legt fest, welche Jobs Fahrzeuge verwahren duerfen.

## Empfehlung fuer den Alltag

- Aendere zuerst nur Werte in `config.lua`
- teste jede Aenderung ingame
- schreibe nur dann tiefer in den Code, wenn das Verhalten wirklich angepasst werden muss

