# Stammdaten

---

## Kunden

Erreichbar über **Stammdaten → Kunden**.

| Feld | Hinweis |
|------|---------|
| Kundennummer | Wird automatisch vergeben (überschreibbar) |
| Firmenname / Name | Erscheint auf Rechnungen |
| Adresse | Für Rechnungsanschrift |
| E-Mail | Für E-Mail-Versand |
| USt-ID | Aktiviert automatisch ZUGFeRD/Nettorechnung (B2B) |
| z. Hd. | Ansprechpartner (erscheint auf Rechnung) |
| Skonto % / Frist | Kundenspezifischer Skonto – überschreibt den Unternehmens-Standard |
| ZUGFeRD aktiv | Rechnung als strukturierte E-Rechnung (ZUGFeRD) ausgeben |
| Verein / gemeinnützig | Für Vereins-Rechnungen |

### Netto- vs. Bruttorechnung
- Kunden **mit** USt-ID oder aktivem ZUGFeRD → **Nettorechnung** (Einzelpreise netto, USt separat)
- Kunden **ohne** USt-ID → **Bruttorechnung** (Einzelpreise brutto, enthaltene USt als Info)

---

## Lieferanten

Erreichbar über **Stammdaten → Lieferanten**.

Gleiche Felder wie Kunden, zusätzlich:
- **Standard-Kategorie** – wird beim Import von Eingangsrechnungen dieses Lieferanten vorgeschlagen

---

## Artikel

Erreichbar über **Stammdaten → Artikel**.

Artikelstamm für Schnellauswahl in Rechnungspositionen.

| Feld | Hinweis |
|------|---------|
| Artikelnummer | Wird automatisch vergeben (`ART-####`) |
| Bezeichnung | Erscheint als Positions-Beschreibung |
| Einheit | z. B. Stück, Stunden, Pauschal |
| VK-Netto | Verkaufspreis netto |
| VK-Brutto | Verkaufspreis brutto (wird aus Netto berechnet) |
| USt-Satz | Steuersatz für diesen Artikel |

---

## Kategorien

Erreichbar über **Einstellungen → Kategorien**.

Kategorien steuern die steuerliche Zuordnung jeder Buchung.

| Kontenart | Verwendung |
|-----------|-----------|
| Einnahmen | Ausgangsrechnungen und Einnahme-Buchungen |
| Aufwand | Eingangsrechnungen und Ausgabe-Buchungen |
| Anlage | Investitionen (Abschreibung) |

### SKR03 / SKR04
Jede Kategorie hat ein DATEV-Konto (SKR03 und SKR04). Die Standardwerte entsprechen dem DATEV-Kontenrahmen 2026. Anpassen: Kategorie öffnen → Kontonummer eingeben → **„Speichern"**. Reset auf Standard: **„Zurücksetzen"**.

### Eigene Kategorien
**„+ Kategorie"** → Name, Kontenart, USt-Satz, SKR03/04-Konto eingeben.

Kategorien die in Buchungen verwendet werden, können nicht gelöscht werden.

---

## Nummernkreise

Erreichbar über **Einstellungen → Nummernkreise**.

Steuert Präfixe und Zähler für automatisch vergebene Nummern:

| Typ | Standard-Format | Beispiel |
|-----|----------------|---------|
| Ausgangsrechnung | `RE-YY####` | RE-260001 |
| Eingangsrechnung | `ER-YY####` | ER-260001 |
| Journal | `KB-YYYYMMDD-NNN` | KB-20260527-001 |
