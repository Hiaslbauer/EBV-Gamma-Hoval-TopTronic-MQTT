# Heizungsbus erstmals prüfen

> **Vor dem Anschließen die Stationsadresse prüfen.** Die Standard-Busadresse des Routers ist **21** (hexadezimal). Jeder Teilnehmer benötigt eine eindeutige Adresse. Kein zweiter Router und keine Raumstation darf dieselbe Adresse verwenden.

| Gerät / Beispielkonfiguration | Busadresse (hexadezimal) |
| --- | --- |
| Zentralregler TopTronic 233B | 10 |
| RS-10, Kennzahl 02 / Mischerkreis 2 | 22 |
| Router, Kennzahl 01 / Mischerkreis 1 | 21 |

1. Unter **Einstellungen → Anlagenkonfiguration** Heizkreise, tatsächliche Raumstationen und Router-Bus-ID passend zur eigenen Anlage prüfen. Keine doppelte Stationsadresse zulassen [3].

2. Bisherigen Testadapter oder bisherigen Router vom Bus trennen. Bei ausgeschalteten Geräten das RS485-Modul nach Seiten 2-3 anschließen.

3. Einschalten und zunächst **nur Empfang und Anzeige prüfen**: Übersicht öffnen, auf aktuelle Werte achten und im **Serial Log** Empfangszähler und Fehler beobachten.

4. Temperaturen und Zustände mit der realen Anlage vergleichen. Ein UART-Gerät allein beweist noch keine korrekt angeschlossene Busleitung.

5. Erst nach plausibler Anzeige eine einzelne, bewusst gewählte Sollwertänderung testen und die Rückmeldung des Reglers abwarten. Keine wiederholten Klicks während eines laufenden Auftrags.

## Buskommunikation

Die Firmware enthält UART1-Unterstützung und den Busdienst. Der Router nimmt mit der eingestellten Stationsadresse aktiv am Bus teil. Die Prüfung von Empfang, angezeigten Werten und Schreibfunktion gehört deshalb zur Inbetriebnahme jeder Anlage.

Eine erfolgreiche Netzwerkeinrichtung bestätigt noch keine funktionsfähige Heizungsanbindung. Den Anschluss erst nach erfolgreicher Prüfung der Buskommunikation als betriebsbereit bewerten.

## Kontrolle im Serial Log

Unter **Heizung → Serial Log** zeigt das Gateway, ob der Bus sauber läuft. Die Bilder zeigen eine Anlage mit Regler (10), Gateway (21) und RS-10 (22).

![Abb. 6: Serial Log oben – Schnittstelle und Tabelle „Geräte am Bus“.](bilder/serial-log-geraete-am-bus.jpg)

- **UART1 / RS485:** „Empfang aktiv“, steigende Zähler und **CRC-Fehler 0** bedeuten, dass die Busleitung richtig angeschlossen ist.
- **Geräte am Bus:** Jedes Gerät mit Adresse, Antwortzeit, Senderecht, Busbelegung, Abstand je Byte und Wiederholung ohne Antwort. Regler, Gateway und gegebenenfalls RS-10 sollten mit „zuletzt aktiv vor wenigen Sekunden“ erscheinen. Fehlt ein Gerät, das vorhanden sein sollte, Anschluss und Adresse prüfen.

![Abb. 7: Serial Log Mitte – Bus-Diagnose und Zeiten des Gateways.](bilder/serial-log-zeiten-gateway.jpg)

- **Bus-Diagnose:** ✓ heißt, das Gateway antwortet mit genug Reserve vor dem nächsten Aufruf des Reglers. ⚠ weist auf eine knappe oder zu späte Antwort hin. „Antworten beim Regler angekommen“ sollte fast alle Antworten zählen.
- **Zeiten des Gateways:** Die Werkseinstellung passt zur originalen RS-10 und muss normalerweise nicht geändert werden. Ist eine RS-10 am Bus, schlägt die Seite passende Werte vor. **Empfehlung eintragen** bzw. **Empfehlung Suchlauf eintragen** übernimmt sie, **Speichern** aktiviert sie, **Werkseinstellung** setzt alles zurück.

![Abb. 8: Serial Log unten – empfangene Busdaten.](bilder/serial-log-busdaten.jpg)

- **Empfangene Busdaten:** Live-Ansicht aller Telegramme. „FRAME CRC OK“ steht für ein gültiges Telegramm. Für die Fehlersuche **Busprotokoll herunterladen** und die Datei weitergeben.

[Projektstartseite](../README.md) · [Installationsübersicht](Home.md)
