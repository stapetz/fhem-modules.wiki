# GavazziEM24

GavazziEM24 bindet einen Gavazzi-EM24-Energiezähler über Modbus in FHEM ein.
Das Modul unterstützt passive RTU-Konfigurationen, aktives Polling, Modbus TCP
und ein Web-Dashboard. Für passende Holding-Register können auch Schreibzugriffe
verwendet werden.

## Funktionen

- Spannungen und Ströme für alle drei Phasen
- Phasenleistung, Gesamtleistung und Energiezähler
- Modbus-Funktionen 03 (Holding Register) und 04 (Input Register)
- Passives Mithören eines externen Modbus-Masters
- Optionales aktives Polling mit getrenntem Intervall für Phasenleistung
- Modbus TCP über ein natives TCP-Gerät oder ein RTU-zu-TCP-Gateway wie `mbusd`
- Schreibzugriffe auf vom Zähler unterstützte Holding-Register
- Konfigurierbare Registerauswahl und integriertes Dashboard
- Langsam pulsierender grüner Verbindungs-/Statuspunkt bei einem aktiven
  beziehungsweise ordnungsgemäßen Zustand

## Dashboard

![GavazziEM24-Dashboard](https://raw.githubusercontent.com/wiki/stapetz/fhem-modules/images/gavazzi-dashboard.png)

## Installation

```fhem
update add https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_gavazzi.txt
update all https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_gavazzi.txt
shutdown restart
```

Siehe auch [Installation und Updates](Installation-und-Updates).

## Weiterführende Dokumentation

- [Installations- und Betriebsdokumentation](https://github.com/stapetz/fhem-modules/blob/main/docs/gavazzi/DOKUMENTATION.md)
- [README des Moduls](https://github.com/stapetz/fhem-modules/blob/main/docs/gavazzi/README.md)
- [Änderungsprotokoll `CHANGED_gavazzi`](https://github.com/stapetz/fhem-modules/blob/main/CHANGED_gavazzi)
- Moduldatei: [`FHEM/70_GavazziEM24.pm`](https://github.com/stapetz/fhem-modules/blob/main/FHEM/70_GavazziEM24.pm)
