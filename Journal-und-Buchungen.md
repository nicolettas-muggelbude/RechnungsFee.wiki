# Journal & Buchungen

Das Journal erfasst alle Einnahmen und Ausgaben GoBD-konform. Einträge sind nach dem Tagesabschluss unveränderlich.

---

## Buchung erstellen

1. **Journal → „+ Buchung"**
2. Felder:

| Feld | Hinweis |
|------|---------|
| Art | Einnahme oder Ausgabe |
| Betrag (brutto) | Gesamtbetrag inkl. USt |
| USt-Satz | Wird automatisch aus der Kategorie vorgeschlagen |
| Datum | Buchungsdatum |
| Zahlungsart | Bar / Karte / PayPal / Überweisung |
| Kategorie | Pflicht – bestimmt die steuerliche Zuordnung |
| Beschreibung | Freitext |
| Belegnummer | Wird automatisch vergeben |
| Externe Belegnr. | Eigene Referenz (z. B. Lieferanten-Belegnummer) |

3. **„Speichern"**

### Splitbuchung
Für Einkäufe mit mehreren Kategorien (z. B. Büromaterial + Hardware):
- **„Splitbuchung"** aktivieren
- Mehrere Zeilen mit je Betrag und Kategorie anlegen
- Summe muss dem Gesamtbetrag entsprechen

---

## Buchung stornieren

Buchung öffnen → **„Stornieren"** → Gegenbuchung wird automatisch angelegt. Die Original-Buchung bleibt sichtbar (GoBD: Unveränderlichkeit).

---

## Rechnungsbezug

Zahlungsbuchungen die aus dem Rechnungs-Dialog stammen, zeigen die Rechnungsnummer als Verweis. Diese Einträge können **nicht** manuell storniert oder per Mail versendet werden – Storno nur über die Rechnung selbst.

---

## Tagesabschluss

Pflicht für GoBD-konforme Kassenbücher (gilt nur für Bar-Buchungen).

1. **Journal → „Tagesabschluss"**
2. Gezählten Kassenbestand eingeben
3. Differenz zu Soll-Bestand wird angezeigt
4. Bei Differenz: Begründung eingeben (Pflicht)
5. **„Abschluss erstellen"** → unveränderlich gesperrt, PDF-Export möglich

Nach dem Abschluss können keine Bar-Buchungen für diesen Tag mehr geändert werden.

---

## Filter & Suche

Das Journal lässt sich filtern nach:
- Monat
- Art (Einnahme / Ausgabe)
- Kategorie
- Zahlungsart
