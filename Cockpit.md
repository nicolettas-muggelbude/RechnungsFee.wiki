# Unternehmer-Cockpit

Erreichbar über **Auswertungen → Cockpit**.

Das Cockpit ist eine betriebswirtschaftliche Auswertung (BWA light) – verständlich gestaltet, ohne Fachbegriffe und mit interaktiven Grafiken. Im Gegensatz zur EÜR (immer das volle Wirtschaftsjahr) kannst du hier jeden Monat, jedes Quartal oder jedes Jahr einzeln betrachten.

> **Alle Beträge netto** (ohne Umsatzsteuer). Die USt, die du auf Rechnungen ausweist, gehört dem Finanzamt – sie ist kein Gewinn. Jede Zahl im Cockpit trägt ein ℹ-Symbol mit einer kurzen Erklärung.

---

## Zeitraum wählen

Oben rechts befinden sich zwei Dropdowns:

| Dropdown | Auswahl |
|----------|---------|
| **Zeitraum-Art** | Monat / Quartal / Jahr |
| **Monat** | Jan – Dez (bei Auswahl „Monat") |
| **Quartal** | Q1–Q4 (bei Auswahl „Quartal") |
| **Jahr** | Aktuelles und bis zu 5 Vorjahre |

Vorauswahl: immer der aktuelle Monat.

---

## KPI-Kacheln

Vier Kacheln oben zeigen die wichtigsten Kennzahlen für den gewählten Zeitraum:

| Kachel | Bedeutung |
|--------|-----------|
| **Einnahmen** | Summe aller Zahlungseingänge (netto) |
| **Ausgaben** | Summe aller Betriebsausgaben (netto, ohne abzugsfähige Vorsteuer) |
| **Gewinn** | Einnahmen − Ausgaben. Entspricht dem Überschuss in deiner EÜR für den Zeitraum. |
| **Gewinnmarge** | Gewinn ÷ Einnahmen in Prozent |

---

## Grafiken

### Einnahmen & Ausgaben – Jahresverlauf (Balkendiagramm)

Zeigt alle Monate des gewählten Jahres als nebeneinanderstehende Balken:

- 🟢 **Grün** = Einnahmen
- 🔴 **Rot** = Ausgaben
- Helle Farben = Monate außerhalb des gewählten Zeitraums
- Satte Farben = Monate innerhalb des gewählten Zeitraums

Beim Hovern über einen Balken erscheint ein Tooltip mit den genauen Beträgen.

### Gewinnverlauf (Liniendiagramm)

Zeigt den Gewinn (Einnahmen − Ausgaben) pro Monat als Linie über das Jahr. Sinkt die Linie unter null, war der Monat ein Verlustmonat.

### Ausgaben nach Kategorie (Donut-Chart)

Zeigt die Verteilung der Ausgaben auf Kategorien als Kreisdiagramm. Rechts daneben erscheint die Legende mit Betrag pro Kategorie. Mehr als 8 Kategorien werden zusammengefasst angezeigt.

---

## Einnahmen nach Umsatzsteuersatz

Zeigt wie sich deine Einnahmen auf die Steuersätze verteilen:

| Satz | Bedeutung |
|------|-----------|
| **19 %** | Umsatzsteuerpflichtige Einnahmen zum Regelsatz |
| **7 %** | Ermäßigt besteuerte Einnahmen |
| **0 % / §19** | Steuerfreie Einnahmen oder Kleinunternehmer-Einnahmen ohne USt-Ausweis |

Diese Aufschlüsselung ist nützlich, um zu prüfen ob deine UStVA-Werte plausibel sind.

---

## Detailansicht (aufklappbare Tabelle)

Ganz unten befindet sich eine Tabelle mit einer vollständigen Aufschlüsselung – **zugeklappt** per Standard, Klick auf die Titelzeile öffnet sie:

| Spalte | Inhalt |
|--------|--------|
| **Kategorie** | Name der Buchungskategorie |
| **Betrag (netto)** | Summe aller Buchungen in dieser Kategorie |
| **Anteil** | Prozent der Einnahmen – zeigt wie viel jede Ausgabe-Kategorie von den Einnahmen „auffrisst" |

Am Ende der Tabelle: **Ausgaben gesamt** und **Gewinn / Verlust** als Summenzeilen.

---

## Dashboard-Widget: Cockpit

Das Cockpit-Widget ist optional im Dashboard verfügbar (→ [Dashboard konfigurieren](Dashboard#dashboard-konfigurieren)).

Es zeigt auf einen Blick die drei Hauptkennzahlen des **aktuellen Monats** mit einem **Vorjahresvergleich**:

| Kennzahl | Anzeige |
|----------|---------|
| Einnahmen | Betrag + Trendpfeil vs. Vorjahresmonat |
| Ausgaben | Betrag + Trendpfeil vs. Vorjahresmonat |
| Gewinn | Betrag + Trendpfeil vs. Vorjahresmonat |

**Trendpfeile:**

| Symbol | Farbe | Bedeutung |
|--------|-------|-----------|
| ↑ | Grün | Mehr als Vorjahr (bei Einnahmen/Gewinn positiv) |
| ↓ | Rot | Weniger als Vorjahr |
| → | Grau | Kein wesentlicher Unterschied (< 0,5 %) |
| — | Grau | Kein Vorjahreswert vorhanden |

> Im ersten Nutzungsjahr erscheint `—` statt eines Trendpfeils, da noch kein Vergleichsmonat existiert.

Ein Klick auf **„Zum Cockpit →"** öffnet direkt die vollständige Cockpit-Auswertung.

---

## Datengrundlage

Das Cockpit verwendet ausschließlich die **Journalbuchungen** (wie die EÜR) nach dem **Zuflussprinzip**: Es zählt der Zeitpunkt der tatsächlichen Zahlung, nicht das Rechnungsdatum.

Ausgeschlossen sind:
- Privatentnahmen und Privateinlagen (erscheinen nicht als Einnahmen/Ausgaben)
- Anlage-Buchungen mit ihrem Kaufpreis (KFZ-Kauf, EDV-Kauf, Software). Sie zählen stattdessen über die Abschreibung, siehe unten.
- USt-Buchungen (werden separat im Abschnitt „Einnahmen nach USt-Satz" dargestellt)

### Anschaffungen und Abschreibung (AfA)

Anschaffungen wie Software, Computer oder Fahrzeuge sind steuerlich keine normale Ausgabe, sondern werden abgeschrieben. Seit v0.7.15 übernimmt das Cockpit die Abschreibung aus dem [Anlagenverzeichnis](Anlage-AVEÜR) als eigene Ausgabe **„Abschreibungen (AfA)“**, genau wie die EÜR in Zeile 33:

- **Voller Abzug im Kaufjahr** (z. B. Software mit einem Jahr Nutzungsdauer): der ganze Betrag im Kaufmonat.
- **Lineare AfA:** der Jahresbetrag gleichmäßig verteilt auf die Monate, in denen das Gut im Jahr genutzt wird.

Damit stimmt der Jahresgewinn im Cockpit mit der EÜR überein.

**Noch nicht eingetragen?** Steht eine Anschaffung noch nicht im Anlagenverzeichnis, fehlt sie im Cockpit und in der EÜR als Ausgabe. Cockpit und EÜR zeigen solche Buchungen dann in einem gelben Hinweis. Über **„Jetzt eintragen“** öffnet sich das Anlagenverzeichnis mit Bezeichnung, Kaufdatum und Betrag aus der Buchung. Bei EDV/Software sind ein Jahr Nutzungsdauer und der volle Abzug schon gewählt. Prüfen und bestätigen genügt (Issue #607).
