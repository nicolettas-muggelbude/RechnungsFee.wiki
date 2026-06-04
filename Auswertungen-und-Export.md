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

> Noch in Entwicklung – geplant für v0.4

---

## DATEV-Export

> Noch in Entwicklung – geplant für v0.4

Export der Buchungen als DATEV-Buchungsstapel CSV (EXTF-Format) zur Übergabe an den Steuerberater.
