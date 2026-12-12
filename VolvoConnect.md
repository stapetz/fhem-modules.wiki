# VolvoConnect

VolvoConnect verbindet ein FHEM-Gerät mit den offiziellen Volvo Cars APIs. Das
Modul liest Energie-, Fahrzeug-, Diagnose- und Standortdaten und stellt
ausgewählte Fahrzeugbefehle bereit. Es handelt sich um ein Community-Modul,
nicht um ein von Volvo Cars herausgegebenes Produkt.

## Funktionen

- OAuth2 Authorization Code mit PKCE, manueller Übergabe des Autorisierungscodes und automatischer Token-Erneuerung
- Konfigurierbare API-Bereiche für Fahrzeug-, Energie-, Diagnose-, Befehls- und Standortdaten
- Getrennte Abrufrhythmen für schnell veränderliche, langsam veränderliche und statische Endpunkte
- Fahrzeugbefehle für Verriegelung, Klimatisierung, Laden, Ladelimit, Hupe und Vorkonditionierung
- Eigenständiges Dashboard mit Messwerten, Fahrzeugstatus und optionaler Standortkarte
- Dashboard-Bearbeitung mit gespeicherter Tile-Reihenfolge, Sichtbarkeit und Labels
  beim Aufruf über `get <name> _showDashboard`; die isolierte Dashboard-URL ist
  nicht editierbar

## Dashboard

Das modul-eigene Dashboard gruppiert alle verfügbaren Readings in Kacheln und
bietet die unterstützten Fahrzeugaktionen direkt an:

![VolvoConnect-Dashboard des Moduls](https://raw.githubusercontent.com/wiki/stapetz/fhem-modules/images/volvoconnect-dashboard.png)

## Installation

```fhem
update add https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_volvo.txt
update all https://raw.githubusercontent.com/stapetz/fhem-modules/main/controls_volvo.txt
shutdown restart
```

Siehe auch [Installation und Updates](Installation-und-Updates).

## Einrichtung

Die Einrichtung erfordert eine Anwendung im Volvo Cars Developer Portal, die
OAuth2/PKCE-Anmeldung und die Auswahl der Berechtigungen (Scopes). Die
[ausführliche Dokumentation](https://github.com/stapetz/fhem-modules/blob/main/docs/volvo/DOKUMENTATION.md)
führt Schritt für Schritt durch Einrichtung, laufenden Betrieb, Dashboard,
Fahrzeugbefehle, Backups und Fehlerbehebung. Für eine neue Installation sollte
sie vollständig gelesen werden.

## Volvo-ID-Migration (Keycloak)

Volvo stellt die Volvo-ID-Anmeldung bis zum 31. Januar 2027 auf eine
Keycloak-basierte IAM um. Neue Anwendungen im Developer Portal erhalten
Client-IDs mit dem Präfix `vid-dc-`. Das Modul unterstützt beide Dienste; für
den neuen Dienst wird am Device das Attribut `keycloakService 1` gesetzt.

**Hinweis für Modulversionen bis 1.1.2:** Beim Keycloak-Dienst wurde der
Berechtigungsumfang `energy:state:read` nicht angefordert. Die Energy API
antwortete mit `AUTHORIZATION_ERROR`, und die `state_*`-Readings (z. B.
`state_batteryChargeLevel`) fehlten. Seit **Version 1.1.3** ist das behoben
und Fehlerantworten der Energy API erscheinen im Reading `lastError`. Nach
dem Update auf 1.1.3 einmal `set <name> reauth` ausführen und die Anmeldung
wiederholen; danach gegebenenfalls die Pseudo-Readings `state_code` und
`state_message` mit `deletereading` entfernen.

## Darstellung im fhem-cms

Wer seine FHEM-Oberfläche mit [fhem-cms](https://github.com/stapetz/fhem-cms)
gestaltet, kann die VolvoConnect-Daten mit dem dort enthaltenen
**VolvoConnect-Widget** darstellen – dokumentiert im
[fhem-cms-Wiki (VolvoConnect-Widget)](https://github.com/stapetz/fhem-cms/wiki/VolvoConnect-Widget).
Das Widget baut direkt auf diesem Modul auf und bietet gegenüber der
Rohansicht einige Vorzüge:

- Readingnamen, Einheiten und Gruppen des Modul-Dashboards werden automatisch
  übernommen; ein manuelles Mapping ist nicht erforderlich.
- Kompakte Hauptkachel mit Akkustand und Restreichweite; die vollständige
  Fahrzeugansicht öffnet sich als Popup.
- Einzelne Readings lassen sich ein-/ausblenden, Reihenfolge und Sichtbarkeit
  werden im CMS gespeichert – die Readings im Modul bleiben unverändert.
- Bildergalerie mit Außen- und Innenansicht des Fahrzeugs sowie
  Verbindungsstatus-Anzeige, eingebettet in das Design der CMS-Seite.

![VolvoConnect-Widget im fhem-cms](https://raw.githubusercontent.com/wiki/stapetz/fhem-modules/images/volvoconnect-fhem-cms.png)

## Weiterführende Dokumentation

- [Installations- und Betriebsdokumentation](https://github.com/stapetz/fhem-modules/blob/main/docs/volvo/DOKUMENTATION.md)
- [README des Moduls](https://github.com/stapetz/fhem-modules/blob/main/docs/volvo/README.md)
- [FHEM-Wiki-Kopiervorlage (MediaWiki)](https://github.com/stapetz/fhem-modules/blob/main/docs/volvo/volvoconnect-fhem-wiki.mediawiki)
- [Änderungsprotokoll `CHANGED_volvo`](https://github.com/stapetz/fhem-modules/blob/main/CHANGED_volvo)
- Moduldatei: [`FHEM/50_VolvoConnect.pm`](https://github.com/stapetz/fhem-modules/blob/main/FHEM/50_VolvoConnect.pm)
