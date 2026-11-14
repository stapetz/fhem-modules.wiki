# ThermostatDashboard

ThermostatDashboard stellt kompatible Homematic- und eQ-3 MAX-Heizkörperthermostate
übersichtlich in einem Dashboard dar. Ist- und Solltemperatur sowie Betriebsart,
Ventilstellung und Batteriestatus werden angezeigt. Solltemperatur und unterstützte
Betriebsarten können direkt bedient werden. MAX-Geräte vom Typ `HeatingThermostatPlus`
werden ebenfalls erkannt.

## Funktionen

- Ist- und Solltemperatur, Betriebsart, Ventilstellung und Batteriestatus je Thermostat
- Solltemperatur über einen Schieberegler (Geräteminimum bis maximal 25 °C);
  der Wert wird nach 1,5 Sekunden ohne weitere Eingabe automatisch gesendet
- Betriebsart direkt über das Auswahlfeld änderbar; Ventilstellung und
  Batteriestatus werden grafisch dargestellt
- Im Bearbeitungsmodus lassen sich einzelne Thermostate dauerhaft ein- oder
  ausblenden, per Drag-and-drop sortieren und mit einem eigenen Anzeigenamen
  versehen; ein geleertes Namensfeld verwendet wieder den FHEM-Alias
- Die Modell-/Typzeile lässt sich mit `attr <Name> showDeviceType 0`
  ausblenden; der Raum über dem Thermostatnamen analog mit
  `attr <Name> showRoom 0`

## Dashboard

![ThermostatDashboard](https://raw.githubusercontent.com/wiki/stapetz/fhem-modules/images/thermostatdashboard-dashboard.png)

## Installation

```fhem
update add https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_thermostatdashboard.txt
update all https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_thermostatdashboard.txt
shutdown restart
```

Siehe auch [Installation und Updates](Installation-und-Updates).

## Einrichtung

```fhem
define Thermostate ThermostatDashboard
attr Thermostate room Dashboards
get Thermostate _showDashboard
```

ThermostatDashboard wird auch automatisch im [DashboardHub](DashboardHub)
angezeigt, sobald das ThermostatDashboard-Gerät angelegt ist.

## Weiterführende Dokumentation

- [Installations- und Betriebsdokumentation](https://github.com/stapetz/fhem-modules/blob/main/docs/thermostatdashboard/DOKUMENTATION.md)
- [README des Moduls](https://github.com/stapetz/fhem-modules/blob/main/docs/thermostatdashboard/README.md)
- [Änderungsprotokoll `CHANGED_thermostatdashboard`](https://github.com/stapetz/fhem-modules/blob/main/CHANGED_thermostatdashboard)
- Moduldatei: [`FHEM/50_ThermostatDashboard.pm`](https://github.com/stapetz/fhem-modules/blob/main/FHEM/50_ThermostatDashboard.pm)
