# TemperatureCollector

TemperatureCollector ist ein Meta-Modul für FHEM. Es erkennt automatisch
numerische Temperatur-Readings anderer Geräte und stellt sie in einem
aufklappbaren Dashboard dar. Wenn ein `DbLog`-Gerät vorhanden ist, werden
zusätzlich historische Temperaturwerte als Verlauf angezeigt. Optionale
Feuchte-Readings werden als zweite Datenreihe und in der Messwerttabelle
berücksichtigt.

## Dashboard

![TemperatureCollector-Dashboard](https://raw.githubusercontent.com/wiki/stapetz/fhem-modules/images/temperaturecollector-dashboard.png)

## Installation

```fhem
update add https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_temperaturecollector.txt
update all https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_temperaturecollector.txt
shutdown restart
```

Siehe auch [Installation und Updates](Installation-und-Updates).

## Einrichtung

```fhem
define TemperatureOverview TemperatureCollector
attr TemperatureOverview room Klima
```

Das Dashboard kann anschließend über die Detailansicht oder mit folgendem
Befehl geöffnet werden:

```fhem
get TemperatureOverview _showDashboard
```

Die Sensorreihenfolge kann dort mit dem Stift bearbeitet werden. Sie wird
serverseitig gespeichert und steht dadurch auf anderen Browsern und Geräten
zur Verfügung. Neu erkannte Sensoren werden automatisch am Ende angefügt.

## Weiterführende Dokumentation

- [Installations- und Betriebsdokumentation](https://github.com/stapetz/fhem-modules/blob/main/docs/temperaturecollector/DOKUMENTATION.md)
- [README des Moduls](https://github.com/stapetz/fhem-modules/blob/main/docs/temperaturecollector/README.md)
- [Änderungsprotokoll `CHANGED_temperaturecollector`](https://github.com/stapetz/fhem-modules/blob/main/CHANGED_temperaturecollector)
- Moduldatei: [`FHEM/50_TemperatureCollector.pm`](https://github.com/stapetz/fhem-modules/blob/main/FHEM/50_TemperatureCollector.pm)
