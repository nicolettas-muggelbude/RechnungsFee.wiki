# Auswertungen & Export

---

## GoBD-Export

Erreichbar über **Exporte → GoBD-Export**.

Erzeugt ein ZIP-Archiv mit allen buchhalterisch relevanten Daten für ein Kalenderjahr:

| Datei | Inhalt |
|-------|--------|
| `journal.csv` | Alle Buchungen mit Belegnummer, Datum, Betrag, USt, Kategorie |
| `rechnungen.csv` | Alle Rechnungen |
| `kunden.csv` | Kundenstammdaten |
| `lieferanten.csv` | Lieferantenstammdaten |
| `tagesabschluesse.csv` | Kassenabschlüsse |
| `belege.csv` | Index aller angehängten Belege mit SHA256-Prüfsumme |
| `belege/` | Die zugehörigen Dateien (PDF/A wenn verfügbar, sonst Original) |
| `prüfbericht.pdf` | Übersicht mit Summen und Validierungsergebnis |

**Verwendung:** Für Steuerberater, Betriebsprüfung oder eigene Archivierung. Jährlich exportieren und sicher aufbewahren (GoBD: 10 Jahre Aufbewahrungspflicht).

---

## Anlage EKS (Einkommenserklärung für Selbstständige)

Erreichbar über **Auswertungen → Anlage EKS**.

Für Selbstständige die Bürgergeld oder ALG II beziehen und dem Jobcenter monatlich Einnahmen und Ausgaben nachweisen müssen.

### Abschließend (monatlich)
Summiert alle Buchungen des gewählten Zeitraums aus dem Journal nach EKS-Kategorien. Ergebnis: Anlage A (Einnahmen), B (Ausgaben), C (Ergebnis).

### Vorläufig (Prognose)
Wenn noch keine Buchungen für den Zeitraum vorliegen: Hochrechnung aus dem Vorjahres-Halbjahr.

### PDF-Export
**„PDF erstellen"** → druckfertiges Dokument im EKS-Format.

---

## EÜR (Einnahmen-Überschuss-Rechnung)

> Noch in Entwicklung – geplant für v0.4

Die EÜR summiert alle Einnahmen und Ausgaben nach den Zeilen der **Anlage EÜR 2025** (Finanzamt-Formular). Kontonummern und EÜR-Zeilennummern sind bereits in allen Standardkategorien hinterlegt.

---

## UStVA (Umsatzsteuer-Voranmeldung)

Erreichbar über **Exporte → UStVA**.

RechnungsFee berechnet alle Voranmeldungs-Kennziffern automatisch aus dem Journal und stellt sie als **Anzeigehilfe** bereit – zum manuellen Eintragen ins [ELSTER-Portal](https://www.elster.de).

### Zeitraum wählen

Monatlich oder quartalsweise – abhängig vom Voranmeldungsrhythmus, den du unter **Einstellungen → Unternehmen** hinterlegt hast.

### Berechnete Kennziffern

| KZ | Beschreibung | Quelle |
|----|--------------|--------|
| **81** | Umsätze 19 % (Netto / Marge §25a) | Journal: `netto_betrag` bei 19 %, bei §25a: `marge_25a_brutto` |
| **83** | Umsatzsteuer 19 % | Auto aus KZ 81 |
| **86** | Umsätze 7 % | Journal: `netto_betrag` bei 7 % |
| **88** | Umsatzsteuer 7 % | Auto aus KZ 86 |
| **41** | Innergemeinschaftliche Lieferungen (0 %) | Kategorie „Innergemeinschaftliche Lieferung" |
| **89** | Innergemeinschaftlicher Erwerb | Journal: `ust_sonderfall = ig_erwerb` |
| **93** | USt aus ig. Erwerb | Auto aus KZ 89 |
| **61** | Vorsteuer aus ig. Erwerb | = KZ 93 (selbst liquidierend) |
| **35** | §13b Bauleistungen (Leistungsempfänger) | Journal: `ust_sonderfall = 13b_abs1` |
| **36** | §13b EU-Dienstleistungen | Journal: `ust_sonderfall = 13b_abs2` |
| **66** | Vorsteuer Inland | Journal: `vorsteuer_betrag` (Ausgaben) |

### §25a Differenzbesteuerung

Bei Rechnungen mit §25a-Positionen (Gebrauchtwarenhandel) wird die USt nur auf die **Handelsmarge** berechnet. RechnungsFee speichert die Brutto-Marge je Buchung und verwendet sie automatisch für KZ 81/83 – kein manuelles Umrechnen nötig.

### PDF-Export

**„PDF erstellen"** → Anzeigehilfe mit allen KZ-Werten, Zeitraum und Steuernummer zum Ausdrucken oder Archivieren.

### Workflow

1. Zeitraum wählen → KZ-Tabelle prüfen
2. PDF speichern (Dokumentation)
3. [ELSTER-Portal](https://www.elster.de) öffnen → Werte manuell eintragen → absenden

> **Kleinunternehmer §19 UStG:** Keine UStVA erforderlich – der UStVA-Bereich ist bei Kleinunternehmer-Einstellung ausgeblendet.

---

## ZM – Zusammenfassende Meldung (§18a UStG)

Erreichbar über **Exporte → ZM** – erscheint nur wenn eine Meldung fällig ist.

> **Kleinunternehmer §19 UStG:** Von der ZM befreit – der Bereich ist ausgeblendet.

### Was ist die ZM?

Die Zusammenfassende Meldung ist eine gesetzliche Meldepflicht für Unternehmer, die innergemeinschaftliche Lieferungen oder Dienstleistungen in andere EU-Länder erbringen. Sie wird beim **Bundeszentralamt für Steuern (BZSt)** über ELSTER eingereicht.

### Wann ist sie fällig?

| ig. Lieferungen im Quartal | Rhythmus | Frist |
|----------------------------|----------|-------|
| **unter 50.000 €** | quartalsweise | 25. des Folgemonats nach Quartalsende |
| **50.000 € oder mehr** | monatlich | 25. des Folgemonats |

RechnungsFee zeigt automatisch einen **Hinweis im Dashboard** und in den **Exporten**, sobald eine Meldung für das abgelaufene Quartal noch aussteht.

### Was wird gemeldet?

| Kennzeichen | Bedeutung |
|-------------|-----------|
| **L** | Innergemeinschaftliche Lieferung (steuerfreie Warenlieferung an EU-Unternehmer mit gültiger USt-IdNr.) |
| **D** | Innergemeinschaftliche Dienstleistung nach §13b Abs. 1 UStG (z.B. Google Ads, AWS aus EU) |

RechnungsFee gruppiert automatisch nach **USt-IdNr. des Empfängers** und **Land**.

### Workflow

1. **Dashboard-Hinweis** anklicken oder **Exporte → ZM** öffnen
2. Zeitraum (Quartal oder Monat) wählen → **„Berechnen"**
3. Tabelle prüfen: Land, USt-IdNr., Kennzeichen, Betrag
4. [ELSTER-Portal](https://www.elster.de) öffnen → **„Zusammenfassende Meldung"** → Werte eintragen → absenden

### Hinweise

- Die USt-IdNr. des Empfängers muss im **Kundenstamm** hinterlegt sein, damit sie in der ZM erscheint
- Lieferungen ohne USt-IdNr. werden mit „—" angezeigt – vor Abgabe der ZM korrigieren
- Die ZM ersetzt **nicht** die UStVA – beide Meldungen sind separat einzureichen

---

## DATEV-Export

> Noch in Entwicklung – geplant für v0.4

Export der Buchungen als DATEV-Buchungsstapel CSV (EXTF-Format) zur Übergabe an den Steuerberater.
