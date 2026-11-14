# SolaxModbus

SolaxModbus bindet einen SolaX-X-Hybrid-Wechselrichter über Modbus TCP in FHEM
ein. Das Modul ist ein logisches Modbus-Gerät für das FHEM-Modbus-Toolkit und
liest Wechselrichter-, Batterie-, Netz- und PV-Werte.

## Funktionen

- PV-Spannung, PV-Strom und PV-Leistung für zwei Strings
- Netzspannung, Netzstrom, Netzleistung und Netzfrequenz
- Batterie-Spannung, -Strom, -Leistung und Ladezustand
- Wechselrichterstatus, Temperatur und Fehlerbitmaske
- Energiezähler für Bezug, Einspeisung, Tages- und Gesamtertrag
- Schreibbefehle für Betriebsart, Ladegrenzen, Einspeisebegrenzung und
  Zeitfenster
- Integriertes Live-Dashboard
- Langsam pulsierender grüner Statuspunkt bei bestehender Modbus-Verbindung

## Installation

```fhem
update add https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_solax.txt
update all https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_solax.txt
shutdown restart
```

Siehe auch [Installation und Updates](Installation-und-Updates).

## Weiterführende Dokumentation

- [Installations- und Betriebsdokumentation](https://github.com/stapetz/fhem-modules/blob/main/docs/solax/DOKUMENTATION.md)
- [README des Moduls](https://github.com/stapetz/fhem-modules/blob/main/docs/solax/README.md)
- [Änderungsprotokoll `CHANGED_solax`](https://github.com/stapetz/fhem-modules/blob/main/CHANGED_solax)
- Moduldatei: [`FHEM/70_SolaxModbus.pm`](https://github.com/stapetz/fhem-modules/blob/main/FHEM/70_SolaxModbus.pm)
