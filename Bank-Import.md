# Bank CSV-Import

Mit dem Bank CSV-Import importierst du Kontoauszüge direkt in RechnungsFee. Die Transaktionen werden geprüft, Duplikate erkannt und können anschließend als Journal-Buchungen übernommen werden.

> **Aktivierung:** Einstellungen → Unternehmen → Tab **Funktionen** → Checkbox **„Bank CSV-Import aktivieren"**

---

## Unterstützte Banken

RechnungsFee enthält System-Templates für folgende Banken:

| Bank | Format |
|------|--------|
| Sparkasse | MT940 (klassisch) |
| Sparkasse | CAMT (XML-basiert, neueres Format) |
| DKB | Standard CSV |
| ING | Standard CSV |
| Volksbank / Raiffeisenbank | Standard CSV |
| Commerzbank | Standard CSV |
| PayPal | Standard CSV |

Andere Banken können über eigene **Benutzer-Templates** eingebunden werden (→ [Eigene Templates](#eigene-templates)).

---

## CSV-Import durchführen

1. **Bank-Import** in der Seitenleiste öffnen
2. Schaltfläche **„+ CSV importieren"** klicken – der Import-Dialog öffnet sich
3. **Schritt 1 – Datei:** Konto auswählen und CSV-Datei hochladen (Klick oder Drag & Drop)
4. **Schritt 2 – Template:** RechnungsFee erkennt das Format automatisch; bei Bedarf manuell aus der Liste wählen
5. **Schritt 3 – Vorschau:** Alle erkannten Transaktionen werden angezeigt
   - ↩ **Bereits importiert** (Duplikat) – automatisch markiert, nicht auswählbar
   - Einzelne Zeilen per Checkbox ab- oder anwählen
6. **Schritt 4 – Zusammenfassung:** Anzahl importieren / ignorieren / Duplikate auf einen Blick
7. **Schritt 5 – Fertig:** Bestätigen → Transaktionen werden gespeichert

---

## Duplikat-Erkennung

Beim Import berechnet RechnungsFee für jede Transaktion einen **Prüfwert** aus:

- Datum
- Betrag
- Partner-IBAN
- Verwendungszweck

Bereits importierte Transaktionen werden automatisch übersprungen – auch wenn sie erneut in einem überlappenden CSV-Export enthalten sind.

---

## Mischkonten

Wenn das gewählte Konto als **Mischkonto** (privat & geschäftlich) eingerichtet ist, erscheint in der Transaktionsliste nach dem Import eine Klassifizierungs-Spalte:

| Badge | Bedeutung |
|-------|-----------|
| 🟢 Geschäftlich | Betriebseinnahme oder -ausgabe |
| ⚪ Privat | Private Transaktion, wird nicht gebucht |
| 🟡 Privatentnahme | Geldentnahme aus dem Betrieb |
| 🟣 Einlage | Geldeinlage in den Betrieb |

Die Klassifizierung lässt sich in der Transaktionsliste jederzeit nachträglich ändern.

> Kontoart einstellen unter: Einstellungen → Konten → Konto bearbeiten → **Kontotyp**

---

## Eigene Templates

Wenn deine Bank nicht in der Liste ist, kannst du ein eigenes Template anlegen:

1. **Bank-Import → Einstellungen** (noch nicht verfügbar – folgt in einem der nächsten Updates)

Alternativ: Issue mit dem Bankformat im [GitHub-Tracker](https://github.com/nicolettas-muggelbude/RechnungsFee/issues) melden – wir nehmen die Bank gerne als System-Template auf.

---

## Transaktionsliste

Nach dem Import sind alle Transaktionen in der **Bank-Import-Seite** sichtbar.

Bei mehreren Konten wechselst du über die **Konto-Tabs** oben.

Die Liste zeigt je Transaktion:
- Datum
- Betrag (grün = Eingang, rot = Ausgang)
- Partner-Name
- Verwendungszweck
- Klassifizierungs-Badge (bei Mischkonten)

---

## Hinweis zu Privat-Konten

Konten mit dem Typ **Privat** erscheinen im Import-Dialog nicht – sie sind für den betrieblichen CSV-Import nicht vorgesehen.
