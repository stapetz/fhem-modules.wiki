# Installation und Updates

Alle Module werden über das FHEM-Update bezogen. Die Controls-Dateien werden
durch GitHub Actions erzeugt und enthalten jeweils nur das zugehörige Modul
sowie dessen Änderungsprotokoll.

## Gesamtes Repository abonnieren

Alle Module auf einmal:

```text
update add https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_all.txt
update all https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_all.txt
```

Danach `shutdown restart` ausführen.

## Einzelne Module abonnieren

| Modul | Befehl |
|---|---|
| [VolvoConnect](VolvoConnect) | `update add https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_volvo.txt` |
| [TemperatureCollector](TemperatureCollector) | `update add https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_temperaturecollector.txt` |
| [GavazziEM24](GavazziEM24) | `update add https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_gavazzi.txt` |
| [SolaxModbus](SolaxModbus) | `update add https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_solax.txt` |
| [ThermostatDashboard](ThermostatDashboard) | `update add https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_thermostatdashboard.txt` |
| [DashboardHub](DashboardHub) | `update add https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_dashboardhub.txt` |

Nach dem `update add` einmal `update all <gleiche URL>` und anschließend
`shutdown restart` ausführen.

## Nach dem Update

- Nach jedem Update ist ein `shutdown restart` nötig; ein `reload` genügt
  nicht zuverlässig.
- Dashboard-Seiten anschließend im Browser vollständig neu laden
  (z. B. Strg+Shift+R).
- Die installierte Version steht im Internal `VERSION` des Geräts
  (`list <gerät>`).

## Versionen und Änderungsprotokolle

Jedes Modul hat eine eigene Versionsnummer nach Semantic Versioning. Die
Änderungsprotokolle werden bei jedem Push automatisch aus den Git-Commits
erzeugt:

- [Gemeinsames Änderungsprotokoll](https://github.com/stapetz/fhem-modules/blob/main/CHANGED)
- [`CHANGED_volvo`](https://github.com/stapetz/fhem-modules/blob/main/CHANGED_volvo)
- [`CHANGED_temperaturecollector`](https://github.com/stapetz/fhem-modules/blob/main/CHANGED_temperaturecollector)
- [`CHANGED_gavazzi`](https://github.com/stapetz/fhem-modules/blob/main/CHANGED_gavazzi)
- [`CHANGED_solax`](https://github.com/stapetz/fhem-modules/blob/main/CHANGED_solax)
- [`CHANGED_thermostatdashboard`](https://github.com/stapetz/fhem-modules/blob/main/CHANGED_thermostatdashboard)
- [`CHANGED_dashboardhub`](https://github.com/stapetz/fhem-modules/blob/main/CHANGED_dashboardhub)
