# Installationsdateien und PC

Ist die Heizungssoftware bereits installiert, mit dem Erstzugang auf Seite 6 fortfahren. Andernfalls zunächst die Installationsdateien entpacken und den PC für den Firmware-Upload einrichten.

## Firmware-Datei entpacken

Die Firmware-Datei unter [Releases](https://github.com/Hiaslbauer/EBV-Gamma-Hoval-TopTronic-MQTT/releases/latest) herunterladen. Für die Erstinstallation die **BIN-Datei** verwenden. Sie enthält das Betriebssystem, die Heizungssoftware und die erforderlichen Grundeinstellungen.

Firmware-Datei für GL-MT300N-V2 (Version V0.9.0):

Hoval233B-V0.9.0-glinet-gl-mt300n-v2-komplettabbild.bin

## PC nur für das Flashen vorbereiten

1. Heizungsbus und Heimnetz vom neuen Router getrennt lassen. PC ausschließlich mit dem **LAN-Port** des Mango verbinden.

2. Für den Bootloader die IPv4-Adresse des Ethernet-Adapters vorübergehend auf **192.168.1.2** und die Netzmaske auf **255.255.255.0** setzen. Gateway und DNS können leer bleiben.

3. Windows: **Einstellungen → Netzwerk und Internet → Ethernet → IP-Zuweisung bearbeiten → Manuell → IPv4**. Bei einer Abfrage nach Präfixlänge entspricht die Netzmaske der Länge **24**. Administratorbestätigung kann nötig sein.

> Diese manuelle Einstellung gilt **nur für den Bootloader**. Nach dem Einspielen unbedingt wieder auf **Automatisch (DHCP)** stellen. Der normale Einrichtungszugang benötigt keine feste PC-Adresse.

Die vollständige BIN hat 16.449.536 Bytes. Optional kann die Prüfsumme über PowerShell mit **Get-FileHash** und dem Dateipfad geprüft und mit der SHA-256 aus der Release-Beschreibung verglichen werden:

`11ba28acffbe2dce45d16d358f7ac5fbbc30aac09e52706dadb8d2594c5a606a`

[Projektstartseite](../README.md) · [Installationsübersicht](Home.md)
