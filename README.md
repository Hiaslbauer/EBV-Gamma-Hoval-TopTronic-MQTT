# Heizung Hoval 233B

[![Lad mich auf ein Bier ein](https://img.shields.io/badge/Lad%20mich%20auf%20ein%20Bier%20ein-PayPal-f6a400?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=ThomasTemmel%40gmx.at&item_name=Lad+mich+auf+ein+Bier+ein+-+Heizung+Hoval+233B&currency_code=EUR)

**Heizungsübersicht und Steuerung für Hoval TopTronic 233B / Gamma / RS-10.**

Für die **EbV-GAMMA-Reglerfamilie**: EBV Gamma 2B / 23B / 233B, auch als **Hoval TopTronic 233B**, **ROTEX Gamma**, **Intercal RG** und **Oertli** gebaut. Getestet an Hoval TopTronic 233B mit RS-10, siehe [Kompatibilität](#verwandte-regler-und-kompatibilität).

Lokale Weboberfläche und mobile Ansicht auf dem GL.iNet Mango GL-MT300N-V2, mit direkter UART-/RS485-Anbindung. Mit MQTT für ioBroker und Home Assistant.

**Version V0.9.4** · Thomas Temmel

> [!NOTE]
> **Firmware-Download:** [Komplettabbild V0.9.4 für GL.iNet GL-MT300N-V2](https://github.com/Hiaslbauer/EBV-Gamma-Hoval-TopTronic-MQTT/releases/latest) unter „Releases“. Einspielen laut [Installationsanleitung](docs/Firmware-installieren.md). Wer V0.9.3 schon hat, nimmt die [Update-Datei](docs/Update-einspielen.md), dabei bleiben die Einstellungen erhalten.
> Unabhängiges Projekt, kein offizielles Hoval-Produkt.

> [!WARNING]
> **Nutzung auf eigene Gefahr – keine Haftung.** Eingriffe in Heizungsregler, RS-485-Bus und Router-Firmware erfolgen auf eigene Verantwortung. Ich übernehme keine Haftung für Schäden an Heizung, Hardware oder Gebäude, Folgeschäden oder Datenverlust und keine Gewährleistung für Funktion oder Eignung. Details im [Haftungsausschluss](HAFTUNGSAUSSCHLUSS.md).

> [!TIP]
> **In Arbeit: Version für Hoval TopTronic-T / EbV THETA T2B** (mit Raumstation RS-T bzw. RFF-T)
> Gleicher Funktionsumfang wie bei der 233B: Web-App, Handy-Ansicht, MQTT für Home Assistant und ioBroker und **Nachbildung der Raumstation**, z. B. mit Shelly-Temperatursensoren statt einer RS-T. Dazu kommen **deutlich mehr einstellbare Parameter** und ein **wesentlich schnellerer Bus**, also flottere Anzeige und Reaktion.
> 🍺 **Du hast eine TopTronic-T oder T2B?** [Lad mich auf ein Bier ein](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=ThomasTemmel%40gmx.at&item_name=Lad+mich+auf+ein+Bier+ein+-+TopTronic-T+T2B&currency_code=EUR), damit die Version schneller fertig wird.

**Inhalt:** [Funktionen](#funktionen) · [Bildschirmansichten](#bildschirmansichten) · [Kompatibilität](#verwandte-regler-und-kompatibilität) · [Hardware](#hardware) · [Installation und Handbücher](#installation-und-handbücher) · [Projekt unterstützen](#projekt-unterstützen)

## Funktionen

- Übersicht über Temperaturen, Brenner oder Wärmepumpe, Pumpen und Heizkreise.
- Reglertyp wählbar: Hoval TopTronic 233B oder Gamma 23B.
- Raum- und Warmwasser-Sollwerte sowie Heizungsparameter und Zeitprogramme.
- Anzeige von Zentralregler-Störungen und Brennerüberwachung.
- Mobile Ansicht für Smartphone und Home-Bildschirm.
- MQTT-Anbindung für ioBroker und Home Assistant, mit optionaler Schreibfreigabe und Discovery.
- Protokollierung mit RAM-Puffer, USB-Speicherverwaltung und Datensicherung.
- Einrichtungsassistent für Gerätename, Administratorzugang und Heimnetz.

## Bildschirmansichten

### Raumansicht in Aktion

Übersicht → Raum öffnen → Tag- und Nacht-Sollwerte ansehen → zurück zur Übersicht.

<img src="docs/bilder/raum-oeffnen-demo.gif" alt="Animierte Bedienfolge: Raumdetails öffnen und zur Übersicht zurückkehren" width="360">

### Handy-App und mobile Ansicht

| Übersicht | Räume und Kreise |
| --- | --- |
| <img src="docs/bilder/handy-uebersicht.png" alt="Handy-App: Heizungsübersicht" width="300"> | <img src="docs/bilder/handy-raeume.png" alt="Mobile Ansicht: Räume und Heizkreise" width="300"> |

### Webansicht am PC

![Webansicht am PC](docs/bilder/web-uebersicht.png)

### Weitere Ansichten

<details>
<summary>Einstellungsseite</summary>

![Einstellungsseite](docs/bilder/einstellungen.png)

</details>

<details>
<summary>Zeitprogramme</summary>

![Zeitprogramme](docs/bilder/zeitprogramme.png)

</details>

<details>
<summary>Zeitprogramm bearbeiten</summary>

![Editor für Heizzeiten und Wochentage](docs/bilder/zeitprogramm-editor.png)

</details>

<details>
<summary>Temperaturverlauf und Schaltzeiten in der Handy-App</summary>

<img src="docs/bilder/handy-verlauf.png" alt="Handy-App: Temperaturverlauf und Schaltzeiten" width="430">

</details>

<details>
<summary>Raumdetails und Sollwerte in der Handy-App</summary>

| Raumfenster | Heizkreise und Sollwerte |
| --- | --- |
| <img src="docs/bilder/handy-raumdetails.png" alt="Raumfenster mit Tag- und Nacht-Solltemperatur" width="300"> | <img src="docs/bilder/handy-sollwerte.png" alt="Heizkreise mit Raumtemperaturen und Sollwerten" width="300"> |

</details>

<details>
<summary>Brennerüberwachung</summary>

![Brennerüberwachung und Startalarm](docs/bilder/brennerueberwachung.png)

</details>

<details>
<summary>Einrichtungsassistent</summary>

![Einrichtungsassistent](docs/bilder/01-assistent-zugang.jpg)

</details>

### Parameteransichten

Originalaufnahmen der laufenden Heizung mit ausgelesenen Einstellwerten und den verfügbaren Schaltflächen zum Einstellen.

<details>
<summary>Hausebene (17 Parameter)</summary>

![Geöffnete Hausebene mit allen 17 Parametern](docs/bilder/parameter-hausebene-live.jpg)

</details>

<details>
<summary>Fachmann (36 Parameter)</summary>

![Geöffnete Fachmannebene mit allen 36 Parametern](docs/bilder/parameter-fachmann-live.jpg)

</details>

<details>
<summary>OEM (17 Parameter)</summary>

![Geöffnete OEM-Ebene mit allen 17 Parametern](docs/bilder/parameter-oem-live.jpg)

</details>

## Verwandte Regler und Kompatibilität

**Entwickelt und getestet an Hoval TopTronic 233B mit RS-10.**

Das Projekt untersucht den RS-485-Datenbus der EbV-GAMMA-Reglerfamilie. Die folgenden Geräte gehören zur dokumentierten Familie beziehungsweise sind als Herstellerausführungen belegt. Ihre Verwandtschaft macht sie zu möglichen Kandidaten; die Kompatibilität dieser Software ist damit noch nicht bestätigt.

| Hersteller | Regler / Suchbegriffe | Stand dieser Software |
| --- | --- | --- |
| Hoval | TopTronic 233B, TopTronic 233 B, RS-10 / RS 10 | ✅ An der Hausanlage getestet |
| EbV / EBV elektronik | GAMMA 2B, GAMMA 23B, GAMMA 233B | Verwandte Reglerfamilie; nicht getestet |
| Intercal | RG 2B, RG 23B, RG 233B (GAMMA) | Dokumentierte GAMMA-Ausführungen; nicht getestet |
| ROTEX | GAMMA 23B | In ROTEX-Unterlagen dokumentiert; nicht getestet |
| Oertli | GAMMA 2233BK / 2233 BK | Verwandter Mehrkesselregler mit RS-10; nicht getestet |

Hersteller- und Firmwarevarianten können sich bei Datenblöcken, Parameterzuordnung und Schreibbefehlen unterscheiden. Die Liste ist keine Freigabe für unveränderten Betrieb an anderen Reglern. Erfahrungsberichte mit genauer Typbezeichnung und Firmwareversion helfen bei der Prüfung weiterer Geräte.

**Hinweis:** Die THETA-Reihe (z. B. Hoval TopTronic-T, EbV T2B) nutzt ein anderes Busprotokoll als GAMMA und wird von dieser Version nicht unterstützt. Eine eigene Version dafür ist in Arbeit.

## Hardware

| Bauteil | Produktlink |
| --- | --- |
| GL.iNet Mango GL-MT300N-V2 | [Router bei Amazon](https://www.amazon.de/dp/B073TSK26W) |
| TTL-RS485-Modul mit automatischer Richtungsumschaltung | [RS485-Modul bei Amazon](https://www.amazon.de/dp/B0HBF86KS9) |

Die genaue Verdrahtung und die Hinweise zu Versorgung und Logikpegeln stehen in der [Installationsanleitung](docs/Material-und-UART.md).

## Installation und Handbücher

| Handbuch | Inhalt | |
| --- | --- | --- |
| **Installationsanleitung** (12 Seiten) | Hardwareanschluss, Firmware-Installation über den Bootloader, erster Zugang, Einrichtungsassistent, Busprüfung, USB-Speicher und Notfallzugang | [PDF](downloads/Installationsanleitung.pdf) · [online lesen](docs/Home.md) |
| **Benutzerhandbuch** (24 Seiten) | Handy-App und Webansicht, Zeitprogramme, Einstellungen, MQTT / ioBroker / Home Assistant, Datensicherung | [PDF](downloads/Benutzerhandbuch.pdf) |

Einzelne Kapitel der Installationsanleitung online:
[Material und UART-Anschluss](docs/Material-und-UART.md) ·
[RS485-Verbindung zur Heizung](docs/RS485-und-Heizungsbus.md) ·
[Firmware installieren](docs/Firmware-installieren.md) ·
[Einrichtungsassistent](docs/Assistent-Zugang.md) ·
[Fehlerhilfe und Notfallzugang](docs/Fehlerhilfe.md)

Die fachliche Auslegung der einzelnen Heizungsparameter ist nicht Bestandteil der Handbücher.

## Projekt unterstützen

Wenn dir das Projekt hilft, kannst du die Weiterentwicklung mit einem freiwilligen Beitrag unterstützen:

[**🍺 Lad mich auf ein Bier ein – mit PayPal unterstützen**](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=ThomasTemmel%40gmx.at&item_name=Lad+mich+auf+ein+Bier+ein+-+Heizung+Hoval+233B&currency_code=EUR)

Ein freiwilliger Beitrag enthält keinen Freischaltcode. Wie die 30-€-Unterstützung mit Freischaltcode für den Unterstützerbalken funktioniert, steht unter [Projekt unterstützen](UNTERSTUETZEN.md).

---

© 2026 Thomas Temmel · Unabhängiges Projekt, kein offizielles Hoval-Produkt · [Haftungsausschluss](HAFTUNGSAUSSCHLUSS.md) · [Copyright und Nutzungsrechte](COPYRIGHT.md) · [Drittanbieter und Lizenzhinweise](THIRD_PARTY_NOTICES.md)
