# Bank CSV-Import

Mit dem Bank CSV-Import importierst du Kontoauszüge direkt in RechnungsFee. RechnungsFee gleicht die Transaktionen automatisch mit offenen Rechnungen ab und setzt sie auf bezahlt – ohne manuellen Journal-Eintrag.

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
- Buchungsstatus (offen / Gebucht / Bezahlt)

---

## Zahlungsabgleich mit Rechnungen

Klickst du auf **„Als Buchung übernehmen"**, sucht RechnungsFee zuerst nach passenden offenen Rechnungen – bevor ein Journal-Eintrag angelegt wird.

### Matching-Kriterien

RechnungsFee prüft drei Kriterien. **Mindestens 2 von 3 müssen zutreffen**, damit eine Rechnung als Treffer gilt:

| Kriterium | Was verglichen wird |
|-----------|---------------------|
| **Betrag** | Restbetrag der Rechnung ≈ Transaktionsbetrag (Toleranz ±0,02 €) |
| **Rechnungsnummer** | Rechnungsnummer steht im Verwendungszweck |
| **Name** | Kundenname bzw. Lieferantenname ähnelt dem Partnernamen der Transaktion |

Die Richtung wird automatisch bestimmt: Positive Transaktionen (Eingang) werden mit Ausgangsrechnungen verglichen, negative Transaktionen (Ausgang) mit Eingangsrechnungen.

### Abgleich-Dialog

Werden Treffer gefunden, öffnet sich der **Abgleich-Dialog**:

- Jede passende Rechnung erscheint als Karte mit Rechnungsnummer, Partner, Datum und offenem Betrag
- Farbige Chips zeigen welche Kriterien übereinstimmen (Betrag / Rechnungsnr. / Name)
- Treffer mit ≥ 2 Kriterien stehen oben, schwache Treffer (1 Kriterium) darunter

Ein Klick auf **„Als bezahlt markieren"** bucht die Transaktion mit `zahlungsart = Bank` gegen die gewählte Rechnung. Die USt wird korrekt aus den Rechnungspositionen berechnet. Die Rechnung wechselt automatisch auf `bezahlt` (oder `teilweise` bei Anzahlung).

In der Transaktionsliste erscheint danach ein **„Bezahlt"-Badge**.

### Teilzahlungen

Teilzahlungen werden vollständig unterstützt. Buchst du eine Transaktion über einen Teilbetrag gegen eine Rechnung, setzt RechnungsFee den Zahlungsstatus auf **„Teilweise bezahlt"**. Beim nächsten Bankeingang – jetzt über den verbleibenden Restbetrag – greift das Betrag-Kriterium wieder und die Rechnung wird vollständig bezahlt.

### Ohne Rechnungsbezug buchen

Falls keine passende Rechnung gefunden wird oder du keine Zuordnung willst, klicke im Abgleich-Dialog auf **„Ohne Rechnungsbezug buchen"**:

| Situation | Was passiert |
|-----------|-------------|
| Kategorie bereits zugeordnet (Auto-Filter oder manuell) | Buchung wird **automatisch** als freier Journal-Eintrag erstellt |
| Keine Kategorie gesetzt | **BuchungForm** öffnet sich, vorausgefüllt mit Datum, Betrag, Zahlungsart „Bank" |

---

## Halbautomatik & Manueller Modus

RechnungsFee arbeitet standardmäßig im **Halbautomatik-Modus**:

| Situation | Was passiert |
|-----------|-------------|
| Genau 1 Treffer, alle 3 Kriterien erfüllt (Score 3) | Direkt gebucht – kein Dialog |
| Mehrere Treffer oder Score < 3 | Abgleich-Dialog zur manuellen Auswahl |
| Kein Treffer, Kategorie gesetzt | Direkt als freie Buchung gebucht |
| Kein Treffer, keine Kategorie | BuchungForm öffnet sich |

### Manuellen Modus aktivieren

Im **manuellen Modus** öffnet sich immer der Abgleich-Dialog – auch bei einem einzigen eindeutigen Treffer. Du bestätigst jede Zuordnung explizit.

**Persistent (für alle Sessions):**
Einstellungen → Unternehmen → Tab **Funktionen** → Checkbox **„Manueller Abgleich-Modus"** (erscheint nur wenn CSV-Import aktiviert ist)

**Für diese Session:**
Der Toggle rechts oben in der Transaktionsliste überschreibt die Einstellung temporär für den aktuellen Browser-Tab.

---

## Lieferantenguthaben

Wenn du eine Eingangsrechnung überzahlst (z. B. 550 € für eine 500 €-Rechnung), splittet RechnungsFee die Buchung automatisch:

| Betrag | Was passiert |
|--------|-------------|
| 500 € (Rechnungsbetrag) | Als Betriebsausgabe gebucht, Rechnung auf **bezahlt** gesetzt |
| 50 € (Differenz) | Als **offenes Lieferantenguthaben** vorgemerkt – noch keine EÜR-Wirkung |

Das Guthaben bleibt offen bis es aufgelöst wird:

| Auflösung | Ablauf |
|-----------|--------|
| **Ausgleich** | Lieferant überweist zurück → Bank-Import erkennt den Eingang und bietet Verknüpfung mit dem offenen Posten an → bucht als Betriebseinnahme |
| **Ausbuchen** | Kein Ausgleich erwartet (z. B. Kleinstbetrag, Jahresabschluss) → Dashboard-Button „Ausbuchen" öffnet Dialog zur Kategorie-Auswahl → bucht als Forderungsausfall (Betriebsausgabe) |

> **Jahresend-Abschreibung:** Nicht einbringliche Lieferantenguthaben können als Forderungsausfall abgeschrieben werden. Wähle beim Ausbuchen eine passende Ausgabe-Kategorie (z. B. „Sonstige Betriebsausgaben").

### Dashboard-Widget

Das Dashboard zeigt ein **oranges Banner** für alle offenen Lieferantenguthaben. Pro Posten gibt es einen **„Ausbuchen"**-Button der direkt einen Forderungsausfall bucht.

Das Banner verschwindet automatisch sobald alle offenen Posten ausgeglichen oder ausgebucht sind.

---

## Überzahlungen

Wenn der Transaktionsbetrag den Restbetrag der Rechnung übersteigt (z. B. Kunde zahlt 1.200 € für eine 1.190 €-Rechnung), wird die volle Summe gebucht und die Rechnung als bezahlt markiert. Direkt danach erscheint ein **Überzahlungs-Dialog**:

| Option | Was passiert |
|--------|-------------|
| **Gutschrift erstellen** | Öffnet die Rechnung – dort kannst du über den Gutschrift-Button eine Gutschrift über die Differenz ausstellen |
| **Später erinnern** | Dialog schließt sich; die Überzahlung erscheint als offene Aufgabe im **Dashboard** |
| **Kein Handlungsbedarf** | Für bewusste Aufstockungen oder Trinkgelder – die Überzahlung wird nicht mehr angezeigt |

> **Hintergrund:** RechnungsFee arbeitet nach dem EÜR-Prinzip (Zufluss). Der volle Betrag gilt im Moment des Eingangs als Einnahme. Die korrekte buchhalterische Behandlung einer Überzahlung ist eine **Gutschrift** über den Differenzbetrag.

### Dashboard-Widget

Das Dashboard zeigt ein **oranges Banner** für alle offenen Überzahlungen. Es verschwindet automatisch, sobald:

- Eine Gutschrift zur Rechnung erstellt wurde, oder
- Du **„Kein Handlungsbedarf"** gewählt hast

Über den **„OK"-Button** im Widget kannst du eine Überzahlung direkt als erledigt markieren, ohne zur Rechnung navigieren zu müssen.

---

## Hinweis zu Privat-Konten

Konten mit dem Typ **Privat** erscheinen im Import-Dialog nicht – sie sind für den betrieblichen CSV-Import nicht vorgesehen.
