# Rechnungen

RechnungsFee unterscheidet zwischen **Ausgangsrechnungen** (an Kunden) und **Eingangsrechnungen** (von Lieferanten).

---

## Ausgangsrechnung erstellen

<!-- screenshot: Ausgangsrechnung Formular mit ausgefüllten Positionen -->

1. **Rechnungen → Ausgang → „+ Neu"**
2. Felder ausfüllen:

| Feld | Hinweis |
|------|---------|
| Rechnungsnummer | Wird automatisch vergeben (Nummernkreis `RE-YY####`) |
| Datum | Rechnungsdatum |
| Leistungszeitraum | Optional: Von–Bis statt Einzeldatum (z. B. „Mai 2026") |
| Fällig am | Wird aus Datum + Zahlungsziel berechnet |
| Skonto % / Frist | Optional – wird aus Kundenprofil vorgeschlagen |
| Kunde | Aus Kundenliste wählen oder frei eingeben |
| Positionen | Beschreibung, Menge, Einheit, Einzelpreis, USt-Satz |

3. **„Entwurf speichern"** oder **„Rechnung erstellen"**

### Brutto- oder Nettoeingabe
Der Umschalter oberhalb der Positionstabelle wechselt zwischen:
- **Brutto**: Preis inkl. USt eingeben → Netto wird automatisch berechnet
- **Netto**: Preis exkl. USt eingeben → Brutto wird automatisch berechnet

### Artikel-Schnellauswahl
In der Beschreibungsspalte kann über die Suche ein Artikel aus dem Artikelstamm ausgewählt werden – Preis und USt-Satz werden automatisch übernommen.

---

## Eingangsrechnung erfassen

1. **Rechnungen → Eingang → „+ Neu"** (manuell) oder **„Importieren"** (aus PDF/XML)
2. Lieferant wählen, Betrag und Positionen eingeben
3. Kategorie: wird beim **Bezahlen** zugewiesen (nicht beim Anlegen)

---

## Rechnung importieren (PDF / ZUGFeRD / XRechnung)

<!-- screenshot: Import-Workflow mit amber-markierten Feldern -->

1. **„Importieren"** klicken → Datei wählen
2. RechnungsFee erkennt automatisch: Lieferant, Datum, Betrag, Positionen, USt
3. Erkannte Felder werden vorausgefüllt (amber markiert = niedrige Konfidenz → prüfen)
4. Originaldatei wird automatisch als Beleganhang gespeichert
5. **„Rechnung erstellen"** zum Speichern

Unterstützte Formate: ZUGFeRD, XRechnung (UBL/CII), PDF (Texterkennung), POS-Kassenbons

---

## Zahlung buchen

1. Rechnung öffnen → **„Zahlung buchen"**
2. Betrag, Datum, Zahlungsart (Bar / Karte / PayPal / Überweisung) wählen
3. Bei Eingangsrechnungen: Kategorie auswählen (oder Splitbuchung auf mehrere Kategorien)
4. **„Bestätigen"**

Die Rechnung wechselt den Status: `offen → teilweise → bezahlt`

### Teilzahlungen
Mehrere Zahlungen auf eine Rechnung möglich. Der Restbetrag wird automatisch berechnet.

---

## Skonto

<!-- screenshot: ZahlungsDialog mit grüner Skonto-Hinweis-Box -->
<!-- screenshot: PDF-Ausschnitt mit Skonto-Zeile und zwei QR-Codes -->

Wenn auf der Rechnung Skonto hinterlegt ist und das Zahlungsdatum **innerhalb der Skonto-Frist** liegt, erscheint im Zahlungs-Dialog eine **grüne Hinweis-Box**:

> „2% Skonto verfügbar (bis 03.06.2026) – Netto: 98,00 € statt 100,00 €"

Buttons:
- **„Skonto anwenden"** → Betrag wird auf den reduzierten Wert gesetzt, Skonto als eigener Journaleintrag gebucht
- **„Ohne Skonto"** → Vollbetrag bleibt

**Auf der Rechnung** erscheint eine Skonto-Zeile: `2% Skonto bei Zahlung bis 03.06.2026: 98,00 €`

**Giro-Code mit Skonto:** zwei QR-Codes nebeneinander – links Skonto-Betrag, rechts Vollbetrag.

---

## PDF erstellen & versenden

In der Rechnungsdetailansicht:

| Aktion | Beschreibung |
|--------|-------------|
| **PDF** | PDF öffnen / herunterladen |
| **Kopie** | PDF mit „KOPIE"-Stempel |
| **E-Mail** | E-Mail-Client öffnen mit Rechnung im Anhang |
| **ZUGFeRD** | Strukturierte E-Rechnung (nur bei aktiviertem ZUGFeRD-Kunden) |

---

## Storno

1. Rechnung öffnen → **„Stornieren"**
2. Begründung auswählen:

| Schnellauswahl | Beschreibung |
|----------------|-------------|
| Doppelt ausgestellt | Rechnung wurde versehentlich zweimal erstellt |
| Falsche Adresse | Empfänger oder Rechnungsadresse war falsch |
| Kundenwiderspruch | Kunde hat die Rechnung reklamiert oder storniert |
| Sonstiges… | Freitexteingabe |

3. **„Stornieren"** – der Button ist erst aktiv wenn eine Begründung gewählt wurde.

**Was passiert im Hintergrund:**
- Die Rechnung wird als `Storniert` markiert und ist nicht mehr bearbeitbar
- Hat die Rechnung bereits gebuchte Zahlungen, werden automatisch **GoBD-konforme Gegenbuchungen** im Journal erstellt
- Die Begründung erscheint in der Journal-Buchung und im Rechnungs-Detail

> **Hinweis:** Ein Storno ist **irreversibel**. Die ursprüngliche Rechnung bleibt im System erhalten (GoBD-Anforderung).

---

## Beleganhang

An Eingangsrechnungen kann ein Beleg (PDF, JPG, PNG) angehängt werden:
- Drag & Drop auf die Rechnung oder **„Beleg hochladen"**
- **„Beleg öffnen"** → Inline-Viewer
- SHA256-Hash wird gespeichert (GoBD-Anforderung)
