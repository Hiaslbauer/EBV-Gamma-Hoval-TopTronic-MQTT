# Update von V0.9.3 auf V0.9.4

Für alle, die **V0.9.3 schon installiert** haben. WLAN, Benutzer, Bus-ID, Reglertyp, MQTT und Anlagenkonfiguration bleiben erhalten. Bei einem neuen Router oder einer älteren Version das [Komplettabbild](Firmware-installieren.md) verwenden.

1. Unter [Releases](https://github.com/Hiaslbauer/EBV-Gamma-Hoval-TopTronic-MQTT/releases/latest) die Datei **Hoval233B-Update-V0.9.4.tar.gz** herunterladen. Nicht entpacken.

2. Im Browser am Router als **root** anmelden und **Heizung → Einstellungen → LuCI · Routerverwaltung öffnen** wählen.

3. **System → Backup / Flash Firmware → Restore backup → Upload archive ...** wählen und die Datei hochladen.

4. Es werden 25 Dateien angezeigt. Mit **Continue** bestätigen. Der Router startet neu, das dauert etwa 1 bis 2 Minuten.

5. Neu anmelden und die Seite einmal mit **Umschalt + F5** laden. Unten auf der Einstellungsseite muss **V0.9.4** stehen.

> [!IMPORTANT]
> Die Update-Datei **nicht** über die Bootloader-Seite und nicht über „Flash image“ einspielen.

## Danach einstellen

- **Wärmepumpe statt Ölbrenner:** Einstellungen → Einrichtung → Wärmeerzeuger.
- **Gamma 23B:** Einstellungen → Einrichtung → Reglertyp.
- **Nur ein Mischerkreis:** den nicht vorhandenen Heizkreis unter Anlagenkonfiguration abhaken.

[Projektstartseite](../README.md) · [Installationsübersicht](Home.md)
