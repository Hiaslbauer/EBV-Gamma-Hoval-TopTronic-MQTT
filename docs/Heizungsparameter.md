# Heizungsparameter

Die Heizungssoftware stellt **70 Parameter** bereit: 17 in der Hausebene, 36 in der Fachmannebene und 17 in der OEM-Ebene. Die Übersicht zeigt Bezeichnungen, Einstellbereiche und Beschreibungen der Softwareversion V0.9.1.

Die tatsächlich verwendeten Einstellungen hängen von Reglerausführung und Anlage ab. Es werden hier keine aktuellen Anlagenwerte angezeigt. Fachmann- und OEM-Einstellungen sind für die fachkundige Einrichtung bestimmt. Eine Einstellung wird erst nach Rückmeldung des Reglers als übernommen angezeigt; nicht jeder Parameter wurde an jeder Reglerausführung praktisch geprüft.

Die Zuordnung der Heizkreise kann in der Anlagenkonfiguration angepasst werden. In dieser Referenz werden die allgemeinen Namen Kesselkreis, Mischerkreis 1 und Mischerkreis 2 verwendet.


## Hausebene (17 Parameter)

| Bereich | Parameter | Einstellbereich / Auswahl |
| --- | --- | --- |
| Mischerkreis 2 | Raum-Soll Tag | 5 °C bis 30 °C |
| Mischerkreis 2 | Raum-Soll Nacht / Absenken | 5 °C bis 30 °C |
| Warmwasser | Warmwasser-Soll | 40 °C bis 65 °C |
| Warmwasser | Warmwasser-Nachladung | Aus / Start |
| Mischerkreis 1 | Raum-Soll Tag | 5 °C bis 30 °C |
| Mischerkreis 1 | Raum-Soll Nacht / Absenken | 5 °C bis 30 °C |
| Kesselkreis | Raum-Soll Tag | 5 °C bis 30 °C |
| Kesselkreis | Raum-Soll Nacht / Absenken | 5 °C bis 30 °C |
| Heizkurven | Steilheit Kesselkreis | 0,2 bis 3,5 |
| Heizkurven | Steilheit Mischerkreis 1 | 0,2 bis 3,5 |
| Heizkurven | Steilheit Mischerkreis 2 | 0,2 bis 3,5 |
| Zeitprogramm-Auswahl | Programm Kesselkreis | 1 / 2 / 3 |
| Zeitprogramm-Auswahl | Programm Mischerkreis 1 | 1 / 2 / 3 |
| Zeitprogramm-Auswahl | Programm Mischerkreis 2 | 1 / 2 / 3 |
| Zeitprogramm-Auswahl | Programm Warmwasser | 1 / 2 / 3 |
| Allgemein | Reduzierter Betrieb | ECO / ABS |
| Warmwasser | Legionellenschutz (Tag) | AUS / Mo / Di / Mi / Do / Fr / Sa / So / täglich |

### Beschreibungen

<details>
<summary>Mischerkreis 2 · Raum-Soll Tag</summary>

**Einstellbereich:** 5 °C bis 30 °C

Raumtemperatur, die Mischerkreis 2 während der Heizzeiten im Zeitprogramm anstrebt. Werk 21 °C, Bereich 5–30 °C.

</details>

<details>
<summary>Mischerkreis 2 · Raum-Soll Nacht / Absenken</summary>

**Einstellbereich:** 5 °C bis 30 °C

Raumtemperatur außerhalb der Heizzeiten (Absenkbetrieb). Wirkt nur, wenn „Reduzierter Betrieb“ auf ABS steht; bei ECO wird ganz abgeschaltet und nur der Frostschutz gehalten. Werk 16 °C.

</details>

<details>
<summary>Warmwasser · Warmwasser-Soll</summary>

**Einstellbereich:** 40 °C bis 65 °C

Temperatur, auf die der Warmwasserspeicher während der Warmwasser-Zeiten geladen wird. Werk 50 °C. Unter 55 °C nur mit Legionellenschutz.

</details>

<details>
<summary>Warmwasser · Warmwasser-Nachladung</summary>

**Einstellbereich:** Aus / Start

Einmalige Speicherladung außerhalb der Warmwasser-Zeiten, z. B. wenn mehr Warmwasser gebraucht wird. „Aus“ bricht eine laufende Nachladung ab.

</details>

<details>
<summary>Mischerkreis 1 · Raum-Soll Tag</summary>

**Einstellbereich:** 5 °C bis 30 °C

Tages-Raumsollwert für Mischerkreis 1. Werk 21 °C.

</details>

<details>
<summary>Mischerkreis 1 · Raum-Soll Nacht / Absenken</summary>

**Einstellbereich:** 5 °C bis 30 °C

Absenk-Raumsollwert für Mischerkreis 1. Werk 16 °C.

</details>

<details>
<summary>Kesselkreis · Raum-Soll Tag</summary>

**Einstellbereich:** 5 °C bis 30 °C

Tages-Raumsollwert für den Kesselkreis (direkter Heizkreis). Werk 21 °C.

</details>

<details>
<summary>Kesselkreis · Raum-Soll Nacht / Absenken</summary>

**Einstellbereich:** 5 °C bis 30 °C

Absenk-Raumsollwert für den Kesselkreis. Werk 16 °C.

</details>

<details>
<summary>Heizkurven · Steilheit Kesselkreis</summary>

**Einstellbereich:** 0,2 bis 3,5

Heizkurve des Kesselkreises: wie stark die Vorlauftemperatur steigt, wenn es draußen kälter wird. Höher = wärmere Heizkörper bei Kälte. Werk 1,50, Bereich 0,20–3,50.

</details>

<details>
<summary>Heizkurven · Steilheit Mischerkreis 1</summary>

**Einstellbereich:** 0,2 bis 3,5

Heizkurve von Mischerkreis 1. Fußbodenheizung typisch 0,3–0,8, Heizkörper 1,0–1,6. Werk 1,00.

</details>

<details>
<summary>Heizkurven · Steilheit Mischerkreis 2</summary>

**Einstellbereich:** 0,2 bis 3,5

Heizkurve von Mischerkreis 2. Wird es bei Kälte zu kühl, Kurve leicht erhöhen; ist es bei mildem Wetter zu warm, Raum-Soll senken. Werk 1,00.

</details>

<details>
<summary>Zeitprogramm-Auswahl · Programm Kesselkreis</summary>

**Einstellbereich:** 1 / 2 / 3

Welches der drei Zeitprogramme der Kesselkreis verwendet. Die Heizzeiten selbst stehen unter „Zeitprogramme“. Werk 2.

</details>

<details>
<summary>Zeitprogramm-Auswahl · Programm Mischerkreis 1</summary>

**Einstellbereich:** 1 / 2 / 3

Zeitprogramm-Auswahl für Mischerkreis 1. Werk 2.

</details>

<details>
<summary>Zeitprogramm-Auswahl · Programm Mischerkreis 2</summary>

**Einstellbereich:** 1 / 2 / 3

Zeitprogramm-Auswahl für Mischerkreis 2 (deine RS-10). Werk 2.

</details>

<details>
<summary>Zeitprogramm-Auswahl · Programm Warmwasser</summary>

**Einstellbereich:** 1 / 2 / 3

Zeitprogramm-Auswahl für die Warmwasserbereitung. Werk 2.

</details>

<details>
<summary>Allgemein · Reduzierter Betrieb</summary>

**Einstellbereich:** ECO / ABS

Was außerhalb der Heizzeiten passiert: ECO = Heizkreis aus, nur Frostschutz; ABS = Regelung auf den Absenk-Raumsollwert. Werk ECO.

</details>

<details>
<summary>Warmwasser · Legionellenschutz (Tag)</summary>

**Einstellbereich:** AUS / Mo / Di / Mi / Do / Fr / Sa / So / täglich

Wochentag, an dem der Speicher zum Schutz vor Legionellen einmal hoch aufgeheizt wird (AUS, Mo–So, 8 = täglich). Uhrzeit unter OEM „Legionellenschutz Uhrzeit“.

</details>

## Fachmann (36 Parameter)

| Bereich | Parameter | Einstellbereich / Auswahl |
| --- | --- | --- |
| Anlage | Frostschutz | -20 °C bis 10 °C |
| Anlage | Sommerabschaltung | 10 °C bis 30 °C |
| Anlage | Klimazone | -20 °C bis 0 °C |
| Anlage | Raum-Minimaltemperatur | 5 °C bis 20 °C |
| Anlage | Sommer-/Winterzeit automatisch | AUS / EIN |
| Anlage | Pumpenkick | AUS / EIN |
| Kessel | Kessel-Maximaltemperatur | 10 °C bis 95 °C |
| Kessel | Kessel-Minimaltemperatur | 10 °C bis 95 °C |
| Kessel | Kesselanfahrentlastung | AUS / EIN |
| Kessel | Kesselrücklauftemperatur | 0 °C bis 70 °C |
| Kessel | Abgas-Maximaltemperatur | 70 °C bis 250 °C |
| Kessel | Kesselkreisüberhöhung | 0 K bis 20 K |
| Kessel | Pumpennachlauf Kesselkreis | 0 min bis 15 min |
| Brenner | Brennerschaltdifferenz | 2 K bis 30 K |
| Brenner | Brennerlaufzeitverlängerung | 0 min bis 20 min |
| Warmwasser | WW-Betriebsart | Parallel / Vorrang / bedingter Vorrang |
| Warmwasser | WW-Maximaltemperatur | 40 °C bis 80 °C |
| Warmwasser | WW-Fühlerart | Thermostat / Fühler |
| Warmwasser | WW-Parallelverschiebung | 0 K bis 50 K |
| Kesselkreis | Raumeinfluss | 0 % bis 250 % |
| Kesselkreis | Adaption | AUS / EIN |
| Kesselkreis | Vorhaltezeit | 0 h bis 6 h |
| Kesselkreis | Außenfühlerzuordnung | Mittelwert / AF1 / AF2 |
| Kesselkreis | Konstanttemperatur | 0 °C bis 95 °C |
| Mischerkreis 1 | Raumeinfluss | 0 % bis 250 % |
| Mischerkreis 1 | Adaption | AUS / EIN |
| Mischerkreis 1 | Minimalbegrenzung | 0 °C bis 95 °C |
| Mischerkreis 1 | Maximalbegrenzung | 10 °C bis 95 °C |
| Mischerkreis 1 | Vorhaltezeit | 0 h bis 6 h |
| Mischerkreis 2 | Raumeinfluss | 0 % bis 250 % |
| Mischerkreis 2 | Adaption | AUS / EIN |
| Mischerkreis 2 | Minimalbegrenzung | 0 °C bis 95 °C |
| Mischerkreis 2 | Maximalbegrenzung | 10 °C bis 95 °C |
| Mischerkreis 2 | Vorhaltezeit | 0 h bis 6 h |
| Mischerkreis 2 | Festwertregler | 0 °C bis 95 °C |
| Mischerkreis 2 | Konstantbetrieb | 0 °C bis 95 °C |

### Beschreibungen

<details>
<summary>Anlage · Frostschutz</summary>

**Einstellbereich:** -20 °C bis 10 °C

Unter dieser Außentemperatur schalten Pumpen auch im Abschaltbetrieb ein, damit nichts einfriert. Werk 0 °C (233B), Bereich –20…+10 °C.

</details>

<details>
<summary>Anlage · Sommerabschaltung</summary>

**Einstellbereich:** 10 °C bis 30 °C

Liegt die Außentemperatur darüber, wird die Heizung abgeschaltet; Warmwasser bleibt. Werk 17 °C. Niedriger = früher Sommerbetrieb, spart Öl.

</details>

<details>
<summary>Anlage · Klimazone</summary>

**Einstellbereich:** -20 °C bis 0 °C

Kälteste erwartete Außentemperatur am Standort. Grundlage für die Heizkurve. Werk –10 bis –12 °C.

</details>

<details>
<summary>Anlage · Raum-Minimaltemperatur</summary>

**Einstellbereich:** 5 °C bis 20 °C

Mindest-Raumtemperatur im frostgeschützten Abschaltbetrieb (z. B. Urlaub, ECO). Schützt vor Auskühlen und Kondensation. Werk 5–10 °C.

</details>

<details>
<summary>Anlage · Sommer-/Winterzeit automatisch</summary>

**Einstellbereich:** AUS / EIN

Automatische Umstellung zwischen Sommer- und Winterzeit.

</details>

<details>
<summary>Anlage · Pumpenkick</summary>

**Einstellbereich:** AUS / EIN

Lässt stillstehende Pumpen regelmäßig kurz laufen, damit sie nicht festsitzen (Antiblockierschutz). Werk EIN.

</details>

<details>
<summary>Kessel · Kessel-Maximaltemperatur</summary>

**Einstellbereich:** 10 °C bis 95 °C

Höchste Kesseltemperatur, die der Regler zulässt. Werk 85 °C.

</details>

<details>
<summary>Kessel · Kessel-Minimaltemperatur</summary>

**Einstellbereich:** 10 °C bis 95 °C

Kessel wird nicht unter dieser Temperatur betrieben (Schutz vor Kondensat im Kessel). Werk 48 °C.

</details>

<details>
<summary>Kessel · Kesselanfahrentlastung</summary>

**Einstellbereich:** AUS / EIN

Kesselanfahrentlastung: Beim Aufheizen eines kalten Kessels werden zuerst die Heizkreise gedrosselt, damit der Kessel schnell über die Mindesttemperatur kommt.

</details>

<details>
<summary>Kessel · Kesselrücklauftemperatur</summary>

**Einstellbereich:** 0 °C bis 70 °C

Mindest-Rücklauftemperatur des Kessels (Rücklaufanhebung). Werk 38 °C.

</details>

<details>
<summary>Kessel · Abgas-Maximaltemperatur</summary>

**Einstellbereich:** 70 °C bis 250 °C

Abgas-Höchsttemperatur, bei Überschreitung wird gewarnt bzw. begrenzt. Werk 250 °C.

</details>

<details>
<summary>Kessel · Kesselkreisüberhöhung</summary>

**Einstellbereich:** 0 K bis 20 K

Um diesen Betrag liegt die Kesseltemperatur über dem höchsten Vorlauf-Sollwert der Mischerkreise. Werk 8 K.

</details>

<details>
<summary>Kessel · Pumpennachlauf Kesselkreis</summary>

**Einstellbereich:** 0 min bis 15 min

Wie lange die Kesselkreispumpe nach dem Abschalten des Brenners weiterläuft, um die Restwärme abzuführen. Werk 5 min.

</details>

<details>
<summary>Brenner · Brennerschaltdifferenz</summary>

**Einstellbereich:** 2 K bis 30 K

Temperaturunterschied zwischen Ein- und Ausschalten des Brenners. Größer = weniger Brennerstarts, längere Laufzeiten (schont Brenner, spart Öl). Werk 6 K.

</details>

<details>
<summary>Brenner · Brennerlaufzeitverlängerung</summary>

**Einstellbereich:** 0 min bis 20 min

Mindestlaufzeit des Brenners nach dem Start, damit er nicht nur kurz taktet. Werk 10 min.

</details>

<details>
<summary>Warmwasser · WW-Betriebsart</summary>

**Einstellbereich:** Parallel / Vorrang / bedingter Vorrang

Parallel = Heizung und Warmwasser gleichzeitig; Vorrang = während der Speicherladung keine Heizung; bedingter Vorrang = Heizung läuft weiter, wenn genug Leistung da ist. Werk 3.

</details>

<details>
<summary>Warmwasser · WW-Maximaltemperatur</summary>

**Einstellbereich:** 40 °C bis 80 °C

Höchste einstellbare Warmwassertemperatur. Werk 60 °C.

</details>

<details>
<summary>Warmwasser · WW-Fühlerart</summary>

**Einstellbereich:** Thermostat / Fühler

Ob der Speicher mit Thermostat oder mit Temperaturfühler geregelt wird. Bei dir: Fühler.

</details>

<details>
<summary>Warmwasser · WW-Parallelverschiebung</summary>

**Einstellbereich:** 0 K bis 50 K

Um diesen Betrag liegt die Kesseltemperatur beim Laden über dem Warmwasser-Soll (z. B. 60 °C + 25 K = 85 °C Kessel). Kleiner = langsameres, aber sparsameres Laden.

</details>

<details>
<summary>Kesselkreis · Raumeinfluss</summary>

**Einstellbereich:** 0 % bis 250 %

Wie stark die gemessene Raumtemperatur die Heizkurve korrigiert. 100 % = 1 K zu kalt verschiebt die Kurve um 2 K. 0 % = nur nach Außentemperatur.

</details>

<details>
<summary>Kesselkreis · Adaption</summary>

**Einstellbereich:** AUS / EIN

Heizkurven-Adaption: der Regler passt die Steilheit selbst an, wenn eine Raumstation die Raumtemperatur liefert.

</details>

<details>
<summary>Kesselkreis · Vorhaltezeit</summary>

**Einstellbereich:** 0 h bis 6 h

Einschaltoptimierung: so viele Stunden vor Beginn der Heizzeit darf der Regler frühestens anfangen, damit es pünktlich warm ist.

</details>

<details>
<summary>Kesselkreis · Außenfühlerzuordnung</summary>

**Einstellbereich:** Mittelwert / AF1 / AF2

Welcher Außenfühler gilt: Mittelwert beider, nur AF1 oder nur AF2.

</details>

<details>
<summary>Kesselkreis · Konstanttemperatur</summary>

**Einstellbereich:** 0 °C bis 95 °C

Wenn eingestellt (nicht 0), regelt der Kesselkreis auf diese feste Vorlauftemperatur statt nach der Heizkurve.

</details>

<details>
<summary>Mischerkreis 1 · Raumeinfluss</summary>

**Einstellbereich:** 0 % bis 250 %

Raumeinfluss für Mischerkreis 1, siehe Kesselkreis.

</details>

<details>
<summary>Mischerkreis 1 · Adaption</summary>

**Einstellbereich:** AUS / EIN

Heizkurven-Adaption für Mischerkreis 1.

</details>

<details>
<summary>Mischerkreis 1 · Minimalbegrenzung</summary>

**Einstellbereich:** 0 °C bis 95 °C

Vorlauftemperatur von Mischerkreis 1 sinkt nicht unter diesen Wert.

</details>

<details>
<summary>Mischerkreis 1 · Maximalbegrenzung</summary>

**Einstellbereich:** 10 °C bis 95 °C

Höchste Vorlauftemperatur von Mischerkreis 1. Bei Fußbodenheizung wichtig als Schutz. Werk 80 °C.

</details>

<details>
<summary>Mischerkreis 1 · Vorhaltezeit</summary>

**Einstellbereich:** 0 h bis 6 h

Einschaltoptimierung Mischerkreis 1 (Vorlaufzeit in Stunden).

</details>

<details>
<summary>Mischerkreis 2 · Raumeinfluss</summary>

**Einstellbereich:** 0 % bis 250 %

Raumeinfluss für Mischerkreis 2: wie stark deine RS-10-Raumtemperatur die Heizkurve korrigiert.

</details>

<details>
<summary>Mischerkreis 2 · Adaption</summary>

**Einstellbereich:** AUS / EIN

Heizkurven-Adaption für Mischerkreis 2.

</details>

<details>
<summary>Mischerkreis 2 · Minimalbegrenzung</summary>

**Einstellbereich:** 0 °C bis 95 °C

Vorlauftemperatur von Mischerkreis 2 sinkt nicht unter diesen Wert.

</details>

<details>
<summary>Mischerkreis 2 · Maximalbegrenzung</summary>

**Einstellbereich:** 10 °C bis 95 °C

Höchste Vorlauftemperatur von Mischerkreis 2. Bei dir 45 °C.

</details>

<details>
<summary>Mischerkreis 2 · Vorhaltezeit</summary>

**Einstellbereich:** 0 h bis 6 h

Einschaltoptimierung Mischerkreis 2 (Vorlaufzeit in Stunden).

</details>

<details>
<summary>Mischerkreis 2 · Festwertregler</summary>

**Einstellbereich:** 0 °C bis 95 °C

Festwertregelung: Mischerkreis 2 hält diese feste Vorlauftemperatur (0 = aus).

</details>

<details>
<summary>Mischerkreis 2 · Konstantbetrieb</summary>

**Einstellbereich:** 0 °C bis 95 °C

Konstantbetrieb Mischerkreis 2 (0 = aus).

</details>

## OEM (17 Parameter)

| Bereich | Parameter | Einstellbereich / Auswahl |
| --- | --- | --- |
| Warmwasser | Legionellenschutz Uhrzeit | 0:00 Uhr bis 23:00 Uhr |
| Warmwasser | Pumpennachlauf Warmwasser | 0 min bis 60 min |
| Warmwasser | Hysterese Warmwasser | 1 K bis 20 K |
| Warmwasser | WW-Ladung gemeinsam | 0 / 1 |
| Warmwasser | Stufenwahl Warmwasser | 1 / 2 |
| Kaskade | AT-Sperre Kaskade | 0 °C bis 30 °C |
| Brenner | Sperrzeit | 0 min bis 60 min |
| Brenner | Einschalt-Schaltdifferenz | 2 K bis 10 K |
| Brenner | Abschalt-Schaltdifferenz | 0 K bis 10 K |
| Kessel | K-Gradient | 1 K bis 9 K |
| Mischerkreis 1 | P-Bereich | 10 K bis 50 K |
| Mischerkreis 2 | P-Bereich | 10 K bis 50 K |
| Allgemein | HF-Sperre | AUS / EIN |
| Allgemein | Variabel Soll (Soll je Heizzeit) | AUS / EIN |
| Kesselkreis | Raumsensor | AUS / EIN |
| Mischerkreis 1 | Raumsensor | AUS / EIN |
| Mischerkreis 2 | Raumsensor | AUS / EIN |

### Beschreibungen

<details>
<summary>Warmwasser · Legionellenschutz Uhrzeit</summary>

**Einstellbereich:** 0:00 Uhr bis 23:00 Uhr

Uhrzeit, zu der die Legionellenschutz-Aufheizung startet.

</details>

<details>
<summary>Warmwasser · Pumpennachlauf Warmwasser</summary>

**Einstellbereich:** 0 min bis 60 min

Wie lange die Speicherladepumpe nach der Ladung weiterläuft, um den heißen Kessel zu entladen. Schützt vor Überhitzung.

</details>

<details>
<summary>Warmwasser · Hysterese Warmwasser</summary>

**Einstellbereich:** 1 K bis 20 K

Speicher-Schaltdifferenz: Fällt das Warmwasser so weit unter das Soll, wird nachgeladen. Größer = seltener laden.

</details>

<details>
<summary>Warmwasser · WW-Ladung gemeinsam</summary>

**Einstellbereich:** 0 / 1

Reglerspezifische Auswahl 0 / 1. Die Funktion ist nicht eindeutig dokumentiert.

</details>

<details>
<summary>Warmwasser · Stufenwahl Warmwasser</summary>

**Einstellbereich:** 1 / 2

Reglerspezifische Auswahl 1 / 2. Die Bedeutung der Stufenwahl ist nicht abschließend bestätigt.

</details>

<details>
<summary>Kaskade · AT-Sperre Kaskade</summary>

**Einstellbereich:** 0 °C bis 30 °C

Außentemperatursperre für Kaskade bzw. Stufe 2: erst unter dieser Außentemperatur wird zugeschaltet.

</details>

<details>
<summary>Brenner · Sperrzeit</summary>

**Einstellbereich:** 0 min bis 60 min

Sperrzeit in Minuten (Hoval-Sonderparameter), was genau gesperrt wird, ist noch offen.

</details>

<details>
<summary>Brenner · Einschalt-Schaltdifferenz</summary>

**Einstellbereich:** 2 K bis 10 K

Einschalt-Schaltdifferenz (Hoval-Sonderparameter), Wirkung noch offen.

</details>

<details>
<summary>Brenner · Abschalt-Schaltdifferenz</summary>

**Einstellbereich:** 0 K bis 10 K

Abschalt-Schaltdifferenz (Hoval-Sonderparameter), Wirkung noch offen.

</details>

<details>
<summary>Kessel · K-Gradient</summary>

**Einstellbereich:** 1 K bis 9 K

Kessel-Gradient: wie schnell die Kesseltemperatur steigen darf. Nur mit Fachkenntnis ändern.

</details>

<details>
<summary>Mischerkreis 1 · P-Bereich</summary>

**Einstellbereich:** 10 K bis 50 K

Proportionalbereich des Mischers 1: zu klein = Mischer pendelt, zu groß = langsames Ausregeln. Werk 20 K.

</details>

<details>
<summary>Mischerkreis 2 · P-Bereich</summary>

**Einstellbereich:** 10 K bis 50 K

Proportionalbereich des Mischers 2. Werk 20 K.

</details>

<details>
<summary>Allgemein · HF-Sperre</summary>

**Einstellbereich:** AUS / EIN

Hoval-Sonderparameter HF-Sperre, Wirkung noch offen.

</details>

<details>
<summary>Allgemein · Variabel Soll (Soll je Heizzeit)</summary>

**Einstellbereich:** AUS / EIN

EIN: jede Heizzeit im Zeitprogramm bekommt einen eigenen Raum-Sollwert (Abweichung). AUS: es gilt der Tag-Soll der Hausebene.

</details>

<details>
<summary>Kesselkreis · Raumsensor</summary>

**Einstellbereich:** AUS / EIN

Ob die Raumtemperatur der Raumstation für den Kesselkreis verwendet wird.

</details>

<details>
<summary>Mischerkreis 1 · Raumsensor</summary>

**Einstellbereich:** AUS / EIN

Ob die Raumtemperatur der Raumstation für Mischerkreis 1 verwendet wird.

</details>

<details>
<summary>Mischerkreis 2 · Raumsensor</summary>

**Einstellbereich:** AUS / EIN

Ob die Raumtemperatur deiner RS-10 für Mischerkreis 2 verwendet wird. Bei AUS regelt der Kreis nur nach Außentemperatur.

</details>

[Projektstartseite](../README.md) · [Installationsanleitung](Home.md)
