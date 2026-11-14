# fhem-modules – das Anwenderhandbuch

**FHEM-Module für Fahrzeug, Energie, Temperatur und Heizung – mit eigenen Dashboards.**

Dieses Repository enthält FHEM-Module samt Controls-Dateien für das
FHEM-Update. Jedes Modul bringt ein eigenes Dashboard mit; das Meta-Modul
DashboardHub fasst alle Dashboards unter einer gemeinsamen Navigation zusammen.

![VolvoConnect-Dashboard als Beispiel](https://raw.githubusercontent.com/wiki/stapetz/fhem-modules/images/volvoconnect-dashboard.png)

*Beispiel: das Dashboard des VolvoConnect-Moduls.*

## Die Module

| Modul | Aufgabe |
|---|---|
| [VolvoConnect](VolvoConnect) | Volvo-Fahrzeug über die offiziellen Volvo Cars APIs anbinden: Energie-, Fahrzeug-, Diagnose- und Standortdaten, Fahrzeugbefehle |
| [TemperatureCollector](TemperatureCollector) | Temperatur-Readings anderer Geräte automatisch erkennen und als aufklappbares Dashboard mit Verlauf darstellen |
| [GavazziEM24](GavazziEM24) | Gavazzi-EM24-Energiezähler über Modbus (RTU passiv/aktiv, TCP) einbinden |
| [SolaxModbus](SolaxModbus) | SolaX-X-Hybrid-Wechselrichter über Modbus TCP einbinden |
| [ThermostatDashboard](ThermostatDashboard) | Homematic- und eQ-3-MAX-Heizkörperthermostate anzeigen und bedienen |
| [DashboardHub](DashboardHub) | Meta-Modul: alle Dashboards dieses Repositories unter einer Navigation |

## Neu hier?

1. [Installation und Updates verstehen](Installation-und-Updates)
2. Das gewünschte Modul abonnieren und `shutdown restart` ausführen
3. Auf der jeweiligen Modulseite die Einrichtung durchführen
4. Dashboard öffnen: `get <gerät> _showDashboard`

## Drei wichtige Hinweise

- **Controls-Dateien statt Einzeldateien.** FHEM bezieht die Module über
  `update add .../controls_<modul>.txt`; nach jedem Update ist ein
  `shutdown restart` nötig.
- **Jedes Modul hat eine eigene Version.** Die installierte Version steht im
  Internal `VERSION` des Geräts (`list <gerät>`).
- **Änderungsprotokolle je Modul.** Die `CHANGED_<modul>`-Dateien werden
  automatisch aus den Git-Commits erzeugt.

## Projekt und Hilfe

- [Quellcode und README](https://github.com/stapetz/fhem-modules)
- [Dokumentation im Repository](https://github.com/stapetz/fhem-modules/tree/main/docs)
- [Fehler oder Ideen melden](https://github.com/stapetz/fhem-modules/issues)
- [Gemeinsames Änderungsprotokoll](https://github.com/stapetz/fhem-modules/blob/main/CHANGED)

Keine Zugangsdaten, Tokens, privaten Adressen oder unbereinigten
Konfigurationsdateien in öffentliche Issues oder Wiki-Beispiele übernehmen.
