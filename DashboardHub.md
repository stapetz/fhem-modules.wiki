# DashboardHub

DashboardHub ist ein Meta-Modul für alle Dashboards dieses Repositories. Es erkennt
automatisch die vorhandenen Dashboard-Geräte (TemperatureCollector, GavazziEM24,
SolaxModbus, VolvoConnect, ThermostatDashboard und künftige Module), zeigt sie links als
Navigation an und stellt rechts das gewählte Dashboard dar.

## Funktionen

- Automatische Erkennung aller Geräte mit Dashboard (`_dashboardEmbedURL`)
- Navigation links, Dashboard-Inhalt rechts
- Menüname standardmäßig der `alias` des Geräts, ersatzweise der Gerätename
- Bearbeitungsmodus (Stift) zum Umbenennen und Umsortieren der Menüpunkte
  sowie zum Umbenennen der Überschrift
- Serverseitige Speicherung, dadurch auf allen Browsern und Geräten gleich
- Neue Dashboards erscheinen automatisch am Ende der Navigation

## Installation

```fhem
update add https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_dashboardhub.txt
update all https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_dashboardhub.txt
shutdown restart
```

Siehe auch [Installation und Updates](Installation-und-Updates).

## Einrichtung

```fhem
define Dashboards DashboardHub
get Dashboards _showDashboard
```

## Weiterführende Dokumentation

- [Installations- und Betriebsdokumentation](https://github.com/stapetz/fhem-modules/blob/main/docs/dashboardhub/DOKUMENTATION.md)
- [README des Moduls](https://github.com/stapetz/fhem-modules/blob/main/docs/dashboardhub/README.md)
- [Änderungsprotokoll `CHANGED_dashboardhub`](https://github.com/stapetz/fhem-modules/blob/main/CHANGED_dashboardhub)
- Moduldatei: [`FHEM/50_DashboardHub.pm`](https://github.com/stapetz/fhem-modules/blob/main/FHEM/50_DashboardHub.pm)
