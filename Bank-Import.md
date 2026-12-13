# Bank CSV-Import

Mit dem Bank CSV-Import importierst du Kontoauszüge direkt in RechnungsFee. RechnungsFee erkennt das Konto automatisch anhand der IBAN im CSV, gleicht Transaktionen mit offenen Rechnungen ab und bucht sie – ohne manuelle Journal-Einträge.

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
| VR-Bank / Sparda-Bank / GLS Gemeinschaftsbank | Standard CSV (Genossenschaftsformat) |
| Commerzbank | Standard CSV |
| Deutsche Bank | Standard CSV |
| Postbank | Standard CSV |
| PayPal | Standard CSV |
| Vivid | Standard CSV |
| Finom | CSV-Export (nicht MT940), sowohl der ausführliche Export als auch der normale Kontoauszug „Finom_statement_….csv“ |
| bunq | CSV-Export „Umsätze“ (nicht MT940) |
| N26 | CSV-Export mit englischen Spalten (Booking Date, Amount (EUR) …) – gebucht wird der Euro-Betrag, Fremdwährungsangaben bleiben unberücksichtigt |
| Finanzguru | Export als Excel (.xlsx) oder CSV, auch mit Buchungen mehrerer Konten in einer Datei (siehe [Mehrere Konten in einer Datei](#mehrere-konten-in-einer-datei)) |

Neben CSV, XML (CAMT) und ZIP liest der Import auch **Excel-Dateien (.xlsx)**. Verwendet wird das erste Arbeitsblatt.

Alle aufgeführten Banken werden automatisch erkannt – das passende Template wird beim Import selbstständig ausgewählt.

Weitere Banken können über eigene **Benutzer-Templates** eingebunden werden. Fehlende Banken gerne als [Issue melden](https://github.com/nicolettas-muggelbude/RechnungsFee/issues).

---

## CSV-Import durchführen

1. **Bank-Import** in der Seitenleiste öffnen
2. Schaltfläche **„+ CSV importieren"** klicken – der Import-Dialog öffnet sich

### Schritt 1 – Datei & Analyse

CSV-Datei hochladen (Klick oder Drag & Drop), dann **„Analysieren"** klicken.

RechnungsFee liest die IBAN aus dem CSV-Header und vergleicht sie mit deinen konfigurierten Konten:

| Ergebnis | Anzeige |
|----------|---------|
| IBAN gefunden, Konto bekannt | ✓ grünes Badge mit Kontoname und Anzahl Transaktionen |
| IBAN gefunden, Konto **nicht** konfiguriert | ⚠ gelbe Warnung: „DE12… ist nicht konfiguriert. Möchtest du das Konto anlegen?" |
| Keine IBAN in der CSV | Dropdown zur manuellen Kontoauswahl |

Bei der gelben Warnung: **„Ja, Konto anlegen"** navigiert direkt zu *Einstellungen → Konten*. Nach dem Anlegen kannst du den Import erneut starten – die IBAN wird dann erkannt.

Das Template (Bankformat) wird ebenfalls automatisch erkannt. Bei Bedarf kann es manuell aus der Liste gewählt werden.

### Schritt 2 – Vorschau

Alle erkannten Transaktionen werden in einer Tabelle angezeigt:

- **↩** = Duplikat (bereits importiert) – ausgegraut, nicht auswählbar
- Einzelne Zeilen per Checkbox ab- oder anwählen
- **„Alle"** / **„Keine"** für Schnellauswahl

> Bei sehr großen Dateien (mehrere Tausend Zeilen) zeigt die Vorschau nur die ersten 500 Zeilen an – importiert werden trotzdem alle. Das schützt vor spürbaren Verzögerungen auf schwächerer Hardware.

### Schritt 3 – Ergebnis

Nach dem Klick auf **„X Transaktionen importieren"** läuft automatisch der Abgleich:

| Kachel | Bedeutung |
|--------|-----------|
| **Automatisch gebucht** | Eindeutige Rechnungstreffer wurden sofort gebucht |
| **Zuordnung nötig** | Transaktionen die noch manuell zugeordnet werden müssen |

---

## Duplikat-Erkennung

Für jede Transaktion wird ein Prüfwert aus **Datum + Betrag + Partner-IBAN + Verwendungszweck** berechnet. Bereits importierte Transaktionen werden automatisch übersprungen – auch bei überlappenden CSV-Exporten.

Liefert das Bankformat zusätzlich eine eindeutige Transaktions-Referenz (z. B. den PayPal-Transaktionscode), fließt diese ebenfalls ein – wichtig bei Formaten ohne IBAN und Verwendungszweck, damit zwei unterschiedliche Zahlungen mit gleichem Datum und Betrag nicht fälschlich als Duplikat erkannt werden.

---

## Konto-Konfiguration für mehrere Bankkonten

Wenn du mehrere Bankkonten nutzt, solltest du für jedes Konto die **IBAN** hinterlegen:

> Einstellungen → Konten → Konto bearbeiten → Feld **IBAN**

RechnungsFee erkennt dann beim Import automatisch welchem Konto der CSV-Auszug gehört.

**PayPal und andere Exporte ohne IBAN:** Hier erkennt RechnungsFee das Konto an deiner **eigenen E-Mail-Adresse**. Sie steht im Export in fast jeder Zeile (Spalte „Absender“ oder „Empfänger E-Mail-Adresse“). Trage sie beim Zahlungsdienstleister als Kennung ein:

> Einstellungen → Konten → Zahlungsdienstleister bearbeiten → Feld **Kennung (E-Mail, Account-ID o.ä.)**

- Passt genau ein Konto, ist es vorausgewählt („Konto … über … erkannt“). Mit **„Anderes Konto wählen“** kannst du trotzdem ein anderes nehmen.
- Passen mehrere Konten (z. B. zwei PayPal-Konten mit derselben Adresse), ist nichts vorausgewählt: Die Liste zeigt nur die passenden Konten, du wählst das richtige aus.
- Konten mit Verwendung „Privat“ werden dabei nie vorgeschlagen. Seit v0.7.16 zählen auch Bankkonten mit derselben Kennung mit.
- Ein Konto kann mehrere Kennungen haben, getrennt durch Komma.
- Enthält die Datei nur eine einzige Buchung, lässt sich die eigene Adresse nicht sicher bestimmen. Dann wählst du das Konto wie bisher von Hand.

(PR #605, Beitrag von gitmacer)

### Mehrere Konten in einer Datei

Manche Exporte, z. B. aus Finanzguru, enthalten die Buchungen mehrerer Konten in einer Datei. Jede Zeile nennt dann ihr Herkunftskonto (IBAN, E-Mail-Adresse oder eine Konto-ID). Der Import-Dialog zeigt in diesem Fall für jedes Herkunftskonto eine eigene Auswahl:

- **Konto wählen:** Erkennt RechnungsFee das Konto über IBAN, Kennung oder Namen, ist es vorausgewählt („erkannt über …“).
- **Privat – nicht übernehmen:** Die Buchungen dieses Kontos werden nicht importiert. Als Privatkonto angelegte Konten stehen automatisch darauf.
- **Fehlendes Konto anlegen …:** öffnet das Kontoformular, IBAN bzw. Kennung und Name sind schon eingetragen.
- **IBAN am Konto hinterlegen / Kennung am Konto ergänzen:** Ist das Häkchen gesetzt, erkennt der nächste Import das Konto von selbst. Eine bereits vorhandene andere IBAN wird nie überschrieben.

Enthält die Datei nur ein Herkunftskonto, gibt es keine eigene Auswahl je Konto. RechnungsFee erkennt das Konto dann wie bei anderen Banken über die IBAN bzw. die E-Mail-Adresse (Kennung) und wählt es vor, über den Kontonamen allein nicht.

Importieren lässt sich erst, wenn jedem Herkunftskonto ein Konto zugeordnet oder „Privat“ gewählt ist. Jedes Konto bekommt einen eigenen Importeintrag, der Abgleich mit offenen Rechnungen läuft je Konto.

Bei Bankkonten zeigt das Kontoformular das Feld **Kennung / Konto-ID** nur, wenn dort schon eine Kennung steht, z. B. aus einem solchen Import.

(PR #637, Beitrag von macer-projects)

Für den DATEV-Export hat jedes Konto eine eigene **DATEV-Kontonummer** (Einstellungen → Konten → Konto bearbeiten). Seit v0.7.15 bekommt jedes neue Konto automatisch die nächste freie Nummer aus dem Bankbereich des Kontenrahmens: SKR03 1200, 1210 … 1250, SKR04 1800, 1810 … 1850 („Bank“, „Bank 1“ … „Bank 5“). Das gilt auch im Einrichtungsassistenten und für PayPal und andere Zahlungsdienstleister. Hat das Steuerbüro global eine Nummer für Bank bzw. PayPal eingetragen, bekommt das erste passende Konto genau diese. Wechselst du später den Kontenrahmen (Einstellungen → Unternehmen), ziehen Nummern aus diesem Bereich mit, an dieselbe Stelle im neuen Rahmen (SKR03 1200 → SKR04 1800, 1210 → 1810 …). Eigene Nummern außerhalb des Bereichs bleiben, wie sie sind. Nennt dir dein Steuerbüro eine andere Nummer, trägst du sie am Konto ein.

**Bestehende PayPal-Konten ohne Nummer** zeigen in der Kontenliste einen Vorschlag mit dem Knopf „… übernehmen“. Ohne eigene Nummer landen PayPal-Umsätze im DATEV-Export in SKR04 sonst auf 1460, dem Konto für Geldtransit. Der Export weist in diesem Fall darauf hin.

Welche Nummer der Export als Gegenkonto nimmt:
1. die Nummer des Kontos an der Buchung (Bank-Import, Buchungsvorlagen), für Bank, Karte und PayPal,
2. sonst die globale Einstellung unter Exporte → DATEV,
3. sonst das Standard-Bankkonto bzw. den einzigen Zahlungsdienstleister aus Einstellungen → Konten,
4. sonst den festen Standard des Kontenrahmens.

Das Feld **Kontoinhaber (optional)** am Konto gehört nicht zum Import: Es bestimmt den Empfängernamen im Überweisungs-QR-Code, siehe [Empfängername im QR-Code](Unternehmen-einrichten#empfängername-im-qr-code-kontoinhaber).

---

## Kontostände und Kontoblatt

Seit v0.7.18 optional: **Einstellungen → Unternehmen → Funktionen → Kontostände der Bank- und Zahlungskonten**. Beim Einschalten fragt RechnungsFee je Konto (Bankkonto, Zahlungsdienstleister, Kassensystem) den **Anfangsbestand** mit **Stichtag** ab. Gemeint ist der Stand zu Beginn des Stichtags, also der Endstand des Vortags laut Kontoauszug. Vorgeschlagen wird der Beginn des Wirtschaftsjahres. Buchungen vor dem Stichtag zählen nicht in den Kontostand. Ein leeres Feld trägst du später beim Konto (✏️) nach.

Unter **Einstellungen → Konten** steht dann bei jedem aktiven Konto der aktuelle Stand, ohne Anfangsbestand der Hinweis „Anfangsbestand fehlt“. **Kontoblatt** öffnet alle Bewegungen mit laufendem Stand, wahlweise für einen Zeitraum, als PDF zum Ablegen oder Drucken und als CSV.

Gibt es zu einer Zahlungsart mehrere Konten (z. B. Giro und Tagesgeld), erscheint im Buchungsformular, bei Split-Buchungen und bei „Zahlung erfassen“ unter der Zahlungsart das Feld **Konto**. Ohne Auswahl gilt das Standardkonto. Hat das gewählte Konto eine eigene DATEV-Nummer, nimmt der DATEV-Export diese.

Welche Buchungen zu welchem Konto gehören:
1. Buchungen mit eigenem Konto (Auswahl beim Buchen, Bank-Import, Buchungsvorlagen) zählen zu diesem Konto.
2. Alle anderen nach Zahlungsart: Bank und Karte zum Standard-Bankkonto (bei nur einem Bankkonto zu diesem), PayPal zum einzigen Zahlungsdienstleister, Kasse zum einzigen Kassensystem.
3. Gibt es mehrere Konten derselben Art ohne Standard, zählt die Buchung zu keinem Konto. Unter den Konten steht dann ein Hinweis mit der Anzahl.
4. Ein Storno zählt immer zum Konto der stornierten Buchung.

Auf dem **Dashboard** lässt sich das Widget **Kontostände** einblenden (Dashboard anpassen). Liefert die CSV deiner Bank einen Kontostand je Umsatz, steht darunter „Laut Bank am …“ mit dem Stand nach dem letzten importierten Umsatz. Weicht RechnungsFee am selben Tag davon ab, erscheint die Differenz. Typische Ursachen sind noch nicht gebuchte Umsätze aus dem Bank-Import, ein falscher Anfangsbestand oder eine Buchung auf dem falschen Konto.

Bereits gebuchte Einträge werden dafür nicht verändert, die Zuordnung passiert nur in der Auswertung. Die Barkasse hat ihren eigenen Kassenbestand und gehört nicht dazu.

---

## Transaktionsliste

Nach dem Import zeigt die Bank-Import-Seite alle Transaktionen des aktiven Kontos. Bei mehreren Konten wechselst du über die **Konto-Tabs** oben.

| Spalte | Inhalt |
|--------|--------|
| Datum | Buchungsdatum der Transaktion |
| Bankbetrag | Grün = Eingang, Rot = Ausgang |
| Partner / Verwendungszweck | Angaben aus dem CSV |
| Art | Klassifizierungs-Badge (Geschäftlich / Privat / Privatentnahme / Einlage / Ignoriert) |
| Buchung / Zuordnung | Status und Aktionen |

### Status-Badges

| Badge | Bedeutung |
|-------|-----------|
| **Bezahlt** + Rechnungsnummer | Transaktion wurde einer Rechnung zugeordnet |
| **Gebucht** | Freie Journal-Buchung ohne Rechnungsbezug |
| **Rückerstattung** | Automatisch als Guthaben-Rückzahlung erkannt |
| **Zuordnung nötig** + [Abgleichen] | Noch nicht gebucht |

---

## Transaktionen filtern

Über der Tabelle stehen drei Filter:

| Filter | Beschreibung |
|--------|-------------|
| **Suche** | Freitext – durchsucht Partner, Verwendungszweck und den **Betrag** (`119` findet 119,00 bis 119,99 €, `119,00` genau diesen Betrag, Vorzeichen egal) |
| **Zeitraum** | Modus **Alle · Jahr · Monat · Tag · Zeitraum**, im Modus Jahr mit Jahresauswahl (wie im [Journal](Journal-und-Buchungen#filter--suche)) – fragt direkt beim Server ab, findet also auch ältere Transaktionen jenseits der aktuell geladenen Liste |
| **Status** | Alle · Offen · Gebucht · Privat · Ignoriert |

Der gewählte Zeitraum bleibt beim Wechsel zu einer anderen Seite und zurück erhalten – nur ein Neustart der App setzt ihn auf „Alle" zurück.

Der Zähler zeigt „X von Y Transaktionen" (Y = tatsächliche Gesamtzahl). Sind mehr Transaktionen vorhanden als geladen, erscheint daneben **„Weitere laden"**.

---

## Transaktionsliste bereinigen

Mit der Zeit sammeln sich gebuchte Transaktionen in der Liste an. Das Zahnrad-Icon ⚙ rechts neben dem Status-Filter öffnet die **Bereinigungseinstellungen**.

### Manuell bereinigen (Standard)

Ohne konfigurierte Regeln erscheint der Button:

> **Jetzt bereinigen (X Einträge)**

Ein Klick löscht alle gebuchten Transaktionen des aktiven Kontos aus der Import-Liste. Die zugehörigen Journal-Einträge und Rechnungen bleiben unverändert – es werden nur die Import-Einträge entfernt.

### Automatische Bereinigung

Im Bereinigungsbereich lassen sich zwei Regeln konfigurieren – einzeln oder kombiniert:

| Einstellung | Wirkung |
|-------------|---------|
| **Automatisch löschen nach X Tagen** | Gebuchte Transaktionen die älter als X Tage sind, werden beim nächsten Seitenaufruf automatisch gelöscht |
| **Maximal N gebuchte behalten** | Überschreitet die Anzahl gebuchter Transaktionen den Wert N, werden die ältesten gelöscht bis N übrig bleibt |

Sind beide Regeln aktiv, löst jede für sich aus – es wird jeweils die größere Menge entfernt.

**Vorschau:** Unter den Eingabefeldern steht „X Einträge würden gelöscht" – so siehst du die Auswirkung der Regeln bevor du speicherst oder bereinigst.

> Die Einstellungen werden im Browser gespeichert (localStorage) und gelten pro Gerät.

### Import abbrechen (Ungebuchte löschen)

Hast du versehentlich die falsche Datei importiert und noch keine Transaktionen gebucht, löscht der Button:

> **Ungebuchte löschen (Y)**

alle Transaktionen des aktiven Kontos ohne Buchung – also den kompletten noch nicht verarbeiteten Import. Dieser Button erscheint nur wenn ungebuchte Transaktionen vorhanden sind.

---

## Zahlungsabgleich mit Rechnungen

### Automatischer Abgleich (Halbautomatik)

RechnungsFee gleicht Transaktionen nach dem Import automatisch ab. Dabei prüft es drei Kriterien:

| Kriterium | Was verglichen wird |
|-----------|---------------------|
| **Betrag** | Restbetrag der Rechnung ≈ Transaktionsbetrag (Toleranz ±0,02 €) – **oder** Rechnungsbetrag abzüglich hinterlegtem Skonto, wenn die Skonto-Frist eingehalten wurde |
| **Rechnungsnummer** | Rechnungsnummer steht im Verwendungszweck – vollständig (`RE-24-0001`) oder nur der Zahlenteil (`240001`). Trennzeichen und Leerzeichen werden ignoriert. |
| **Name** | Kunden-/Lieferantenname ähnelt dem Partnernamen der Transaktion |

Die Richtung wird automatisch bestimmt: positive Transaktionen (Eingang) → Ausgangsrechnungen, negative (Ausgang) → Eingangsrechnungen. Für [Gutschriften](Rechnungen#gutschriften) gilt es umgekehrt: eine positive Transaktion (z. B. Erstattung eines Lieferanten) findet auch eine offene Lieferantengutschrift, eine negative (z. B. Kundenerstattung per Überweisung) auch eine offene Kundengutschrift oder eine [negative Schlussrechnung](Abschlagsrechnungen#negative-schlussrechnung-überdeckung) (seit v0.7.17).

> **Skonto-Zahlungen:** Überweist der Kunde exakt den Betrag mit Skontoabzug innerhalb der auf der Rechnung hinterlegten Skonto-Frist, wird das automatisch erkannt – die Rechnung wird als vollständig bezahlt gebucht, inklusive korrektem Skonto-Journaleintrag. Nach Ablauf der Frist oder bei einem abweichenden Betrag zählt nur noch der volle Restbetrag als Treffer; siehe [Rechnungen → Skonto](Rechnungen#skonto).

| Situation | Was passiert |
|-----------|-------------|
| Genau 1 Treffer, alle 3 Kriterien erfüllt | Direkt gebucht – kein Dialog |
| Mehrere Treffer oder Score < 3 | **Abgleich-Dialog** zur manuellen Auswahl |
| Kein Treffer, Kategorie gesetzt | Direkt als freie Journal-Buchung gebucht |
| Kein Treffer, keine Kategorie | **BuchungForm** öffnet sich (vorausgefüllt) |

### Manueller Abgleich

Klicke in der Transaktionsliste auf **„Abgleichen"** um eine Transaktion manuell zuzuordnen.

Im **Abgleich-Dialog** erscheinen alle passenden Rechnungen als Karten mit:
- Rechnungsnummer, Partner, Datum, offenem Restbetrag
- Chips für zutreffende Kriterien (Betrag / Rechnungsnr. / Name)
- Treffer mit ≥ 2 Kriterien oben, schwache Treffer (1 Kriterium) darunter

Klick auf **„Als bezahlt markieren"** bucht die Transaktion gegen die gewählte Rechnung. Die Rechnung wechselt automatisch auf `bezahlt` (oder `teilweise` bei Anzahlung).

Gilt für die Rechnung am Zahlungstag noch Skonto, steht auf der Karte zusätzlich „mit Skonto bis …“ mit dem Betrag nach Abzug.

### Eine Zahlung für mehrere Rechnungen (ab v0.7.18)

Bezahlt ein Kunde mehrere Rechnungen mit einer Überweisung (oder bezahlst du mehrere Rechnungen eines Lieferanten auf einmal), kreuzt du im Abgleich-Dialog die Rechnungen an. Rechnungen desselben Kunden erscheinen dort meist schon als „mögliche Treffer“, weil der Name passt. Unten zeigt RechnungsFee die Summe der offenen Beträge und wie die Zahlung verteilt wird. **„… Rechnungen als bezahlt markieren“** bucht je Rechnung eine eigene Zahlung.

- **Skonto:** Passt die Zahlung auf die Beträge mit Skonto, wird jede Rechnung mit Skonto bezahlt und der Skonto je Rechnung gebucht. Hat der Kunde nur bei einigen Rechnungen Skonto gezogen, erkennt RechnungsFee auch das, solange genau eine Kombination passt.
- **Passt nichts genau** (oder mehrere Skonto-Kombinationen gleich gut): Die Zahlung wird ohne Skonto verteilt, die älteste Rechnung zuerst. Reicht sie nicht, bleibt die jüngste teilweise offen. Ist sie größer, wird der Rest wie eine Überzahlung erfasst (Mahngebühren, sonst Guthaben).
- Gutschriften und negative Schlussrechnungen lassen sich nicht in eine Sammelzahlung aufnehmen.
- In der Transaktionsliste steht danach die erste Rechnung mit „+ 1 weitere“. Nimmst du eine dieser Zahlungen an der Rechnung zurück, bleibt die Transaktion gebucht, solange noch eine der anderen bezahlt ist. Erst wenn alle zurückgenommen sind, kannst du sie neu abgleichen.

### Ohne Rechnungsbezug buchen

Im Abgleich-Dialog gibt es unten **„Ohne Rechnungsbezug buchen"** – für Transaktionen die keiner Rechnung entsprechen (Gehalt, Miete, Versicherungen …).

Fasst die Bank mehrere Vorgänge in einer Abbuchung zusammen (z. B. Darlehenszinsen und Tilgung), lässt sich die Buchung im Formular als **Splitbuchung** auf mehrere Kategorien aufteilen. Die Transaktion gilt danach wie jede andere als gebucht.

### Zahlung auf eine Mahnung

Steht im Verwendungszweck eine Mahnungsnummer (Format `MHN-YY####`), wird das automatisch erkannt – auch wenn die Mahnung mehrere Rechnungen zusammenfasst. Details dazu unter [Mahnwesen → Zahlungseingänge zuordnen](Mahnwesen#zahlungseingänge-zuordnen).

---

## Mischkonten

Wenn das Konto als **Mischkonto** (privat & geschäftlich) eingerichtet ist, erscheint eine Klassifizierungs-Spalte:

| Badge | Bedeutung |
|-------|-----------|
| Geschäftlich | Betriebseinnahme oder -ausgabe |
| Privat | Private Transaktion, wird nicht gebucht |
| Privatentnahme | Geldentnahme aus dem Betrieb |
| Einlage | Geldeinlage in den Betrieb |
| Ignoriert | Wird bei „Automatisch buchen" übersprungen und taucht nicht mehr als „Zuordnung nötig" auf |

Bei noch nicht gebuchten Transaktionen erscheinen unter dem Badge zwei kleine Aktionen:

| Aktion | Wirkung |
|--------|---------|
| **Privat** | Markiert die Transaktion als privat (wie oben) |
| **Umbuchung** | Geld zwischen deinen eigenen Konten – bucht beide Seiten auf „Geldtransit“, siehe unten |
| **Ignorieren** | Blendet die Transaktion aus dem Abgleich aus, ohne sie einer Kategorie zuzuordnen |

Ist eine Transaktion bereits als Privat oder Ignoriert markiert, erscheint stattdessen **„Zurücksetzen"**, um sie wieder als offene, geschäftliche Buchung zu behandeln. Bei ignorierten Transaktionen steht zusätzlich **„Umbuchung“** daneben.

### Umbuchung zwischen eigenen Konten

Überweist du Geld zwischen deinen eigenen Konten, etwa aufs Rücklagenkonto, zu PayPal oder als Abhebung in die Kasse, ist das weder Einnahme noch Ausgabe. Früher wurde so etwas ignoriert. Dann fehlte aber die Buchung, und im DATEV-Export passten die Kontostände nicht zum Kontoauszug.

Klick bei der Transaktion auf **„Umbuchung“**. RechnungsFee fragt, wo die Gegenseite ist:

| Auswahl | Was passiert |
|---------|--------------|
| **Gegenstück auf einem anderen Konto** | Vorgeschlagen werden Transaktionen auf deinen anderen importierten Konten mit gleichem Betrag und umgekehrtem Vorzeichen, höchstens 5 Tage entfernt. Beide Seiten werden zusammen gebucht. |
| **Abhebung in die Kasse / Einzahlung aus der Kasse** | Die Gegenseite wird als Bar-Buchung im Journal angelegt, der Kassenbestand stimmt dann. Bei einer Einzahlung muss der Kassenbestand reichen. |
| **Nur diese Seite buchen** | Für den Fall, dass das andere Konto noch nicht importiert ist. Dort später ebenfalls „Umbuchung“ wählen. |

Beide Seiten landen auf der Kategorie [Geldtransit](Kategorien#geldtransit-umbuchung-zwischen-eigenen-konten). EÜR, Umsatzsteuer-Voranmeldung, Cockpit und Dashboard-Kacheln zählen sie nicht. Früher ignorierte Umbuchungen lassen sich auf demselben Weg nachträglich buchen.

**Notiz (ab v0.7.16):** Über **„Notiz“** in der Aktionszeile hinterlegst du zu einer Transaktion einen eigenen Hinweis, z. B. was gekauft wurde, solange die Rechnung noch fehlt. Die Notiz steht klein unter dem Verwendungszweck, ein Klick darauf bearbeitet sie, ein leeres Feld löscht sie. Die Suche findet auch Notizen. An der Einordnung der Transaktion ändert die Notiz nichts.

**Umbuchung zurücknehmen (ab v0.7.16):** Bei einer gebuchten Umbuchung steht **„Umbuchung rückgängig“**. Nach einer Rückfrage storniert RechnungsFee genau die Buchungen, die zusammen gebucht wurden: die eigene Seite, das Gegenstück auf dem anderen Konto bzw. die Bar-Buchung in der Kasse. Die Transaktionen sind danach wieder offen. Wurden beide Seiten einzeln mit „Nur diese Seite buchen“ gebucht, oder stammt die Umbuchung von vor v0.7.16, wird nur die eigene Seite storniert, die andere nimmst du dort separat zurück.

> Kontotyp einstellen: Einstellungen → Konten → Konto bearbeiten → **Kontotyp**

---

## Überzahlungen & Guthaben

### Was ist eine Überzahlung?

Eine Überzahlung entsteht wenn der tatsächlich überwiesene Betrag den Rechnungsbetrag übersteigt:

- **Ausgangsrechnung:** Kunde zahlt mehr als gefordert → **Kundenguthaben**
- **Eingangsrechnung:** Du zahlst mehr als gefordert → **Lieferantenguthaben**

RechnungsFee bucht in beiden Fällen den exakten Rechnungsbetrag (mit korrekter USt) und legt den Überschuss als offenen Guthaben-Posten vor.

**Verrechnungskonto (ab v0.7.16):** Der Überschuss selbst wird als eigene Buchung vom Zahlungskonto auf die Kategorie **„Verrechnungskonto Guthaben“** gebucht (SKR03 1371 / SKR04 1486, „Verrechnungskonto Gewinnermittlung § 4 Abs. 3 EStG, nicht ergebniswirksam“). Diese Kategorie zählt weder in der EÜR noch in der Umsatzsteuer. Dadurch passt das Bankkonto im DATEV-Export zum Kontoauszug, und alle späteren Schritte (Verrechnen, Ausbuchen, Rückzahlung) laufen sauber über dieses Konto. Guthaben, die schon vor v0.7.16 offen waren, haben diese Buchung nicht und laufen wie bisher weiter.

### Rest ist privater Anteil statt Guthaben

Nicht jeder Mehrbetrag ist eine Überzahlung. Zwei typische Fälle vom Geschäftskonto:

- **Anteiliger Beleg (Mischnutzung):** Internet 44,93 € wird abgebucht, betrieblich sind 20 % = 8,99 €, die Eingangsrechnung lautet auf 8,99 €.
- **Private Artikel auf dem Bon:** Einkauf 20,48 €, davon 16,20 € betrieblich (Eingangsrechnung), 4,28 € privat.

Ist die Abbuchung größer als der offene Betrag einer Eingangsrechnung, fragt der Zahlungsabgleich unter dem Treffer, was der Rest ist:

- **Guthaben beim Lieferanten** – echte Überzahlung, kommt zurück (vorausgewählt, wie bisher)
- **privater Anteil** – der Rest wird als **Privatentnahme** gebucht, mit dem Datum der Abbuchung und dem Bankkonto der Transaktion. Damit erscheint er im DATEV-Export als Privatentnahme gegen das Bankkonto, und das Bankkonto stimmt mit dem Kontoauszug überein.

### Dashboard-Widget

Das Dashboard zeigt ein oranges Banner für alle offenen Guthaben (Kunden- und Lieferantenguthaben gemeinsam). Jeder Posten zeigt Betrag, Typ (Kunde / Lieferant) und Ursprungsnotiz.

- **Kundenguthaben:** Kein manuelles Ausbuchen möglich – wird durch Verrechnung oder Rücküberweisung geschlossen
- **Lieferantenguthaben:** Button **„Ausbuchen"** verfügbar für Forderungsausfall (z. B. wenn Lieferant nicht zurückzahlt)

### Guthaben auflösen

Es gibt drei Wege ein Guthaben zu schließen:

---

#### Weg 1 – Verrechnung mit nächster Rechnung (empfohlen)

Öffne eine offene Rechnung des betreffenden Kunden oder Lieferanten. Im Zahlungsbereich des Detail-Panels erscheint automatisch ein blaues Badge:

> **Kundenguthaben verfügbar: 31,00 €** &nbsp; [Verrechnen]

bzw.

> **Lieferantenguthaben verfügbar: 31,00 €** &nbsp; [Verrechnen]

Ein Klick auf **„Verrechnen"** bucht den Guthabenbetrag (oder den Restbetrag der Rechnung, falls geringer) als Teilzahlung mit `zahlungsart = Verrechnung`. Die USt wird anteilig korrekt berechnet. Als Kleinunternehmer gibt es dabei wie bei jeder Zahlung keinen Vorsteuerabzug, der volle Betrag zählt als Ausgabe (seit v0.7.16, vorher wurde hier fälschlich Vorsteuer gebucht, Issue #613). Die Forderung wird geschlossen. Im DATEV-Export ist das Verrechnungskonto das Gegenkonto der Buchung. Bei einem Guthaben von vor v0.7.16 nennt der Export zusätzlich die damalige Überzahlung, die das Steuerbüro nachbuchen sollte (siehe [DATEV-Export](Auswertungen-und-Export)).

Der Restbetrag der Rechnung (falls vorhanden) kann dann normal per Bank bezahlt werden.

---

#### Weg 2 – Rücküberweisung (Bank-Import)

Überweist der Lieferant das Guthaben zurück oder erstattest du dem Kunden den Überschuss, erkennt RechnungsFee die Transaktion beim nächsten Bank-Import automatisch.

**Matching-Kriterien für automatische Erkennung:**

| Kriterium | Beschreibung |
|-----------|-------------|
| **Betrag** | Transaktionsbetrag ≈ Guthabenbetrag (±0,02 €) |
| **Name** | Partner-Name im CSV ähnelt dem Kunden-/Lieferantennamen |
| **Keyword** | `ERSTATTUNG`, `RUECKERSTATTUNG` oder `REFUND` im Verwendungszweck (Fallback wenn Name nicht matcht) |

Bei einem Match: Guthaben wird automatisch geschlossen, Transaktion erhält das Badge **„Rückerstattung"**. Ab v0.7.16 wird die Rückzahlung dabei vom Verrechnungskonto zurück aufs Bankkonto gebucht (Journaleintrag, EÜR und Umsatzsteuer bleiben unberührt). Bei Guthaben von vor v0.7.16 entsteht wie bisher keine Buchung.

---

##### Kundenguthaben zurückzahlen (du überweist an den Kunden)

Du erstattest dem Kunden den Überschuss per Banküberweisung. Beim Anlegen der Überweisung in deinem Online-Banking:

| Feld | Empfohlener Inhalt |
|------|--------------------|
| **Empfänger** | IBAN und Name des Kunden (wie im Kundenstamm) |
| **Verwendungszweck** | `ERSTATTUNG RE-XXXXXXXX` (Rechnungsnummer eintragen) |

Wenn der Kundenname exakt übereinstimmt reicht der Name allein – der Keyword-Eintrag `ERSTATTUNG` sorgt aber dafür, dass der Match auch bei leichten Abweichungen im Namen klappt (z. B. „Max Mustermann GmbH" vs. „Mustermann GmbH").

Beim nächsten CSV-Import erscheint die ausgehende Überweisung mit dem Badge **„Rückerstattung"** – das Kundenguthaben wird automatisch geschlossen.

---

##### Lieferantenguthaben erhalten (Lieferant überweist zurück)

Der Lieferant erstattet dir den überzahlten Betrag. Du kannst den Lieferanten bitten, im Verwendungszweck `ERSTATTUNG` oder deine Rechnungsnummer anzugeben. Selbst wenn der Lieferant nichts Eindeutiges einträgt, greift der Name-Abgleich: der Lieferantenname aus deinem Stamm wird gegen den Auftraggeber der eingehenden Überweisung geprüft.

> **Barzahlung ist nicht möglich** – Guthaben können nicht bar ausgezahlt werden, da dies keine korrekte buchhalterische Behandlung wäre.

---

#### Weg 3 – Ausbuchen (nur Lieferantenguthaben)

Falls ein Lieferant das Guthaben weder zurückzahlt noch verrechnet (z. B. Kleinstbetrag, Lieferant nicht mehr erreichbar), kann es über das Dashboard-Widget ausgebucht werden:

1. Dashboard → oranges Guthaben-Banner → **„Ausbuchen"**
2. Kategorie wählen:
   - **Forderungsausfall:** eine Aufwand-Kategorie (z. B. „Sonstige Betriebsausgaben“) – gebucht mit heutigem Datum
   - **Privater Anteil:** z. B. „Privatentnahme“ – für Guthaben, die eigentlich ein privater Anteil waren (siehe oben). Ab v0.7.16 vom Verrechnungskonto mit heutigem Datum (das Geld ist bei der Zahlung schon auf das Verrechnungskonto gebucht worden). Bei Guthaben von vor v0.7.16 gebucht mit Datum und Bankkonto der ursprünglichen Zahlung, damit die Entnahme im richtigen Jahr und im DATEV-Export erscheint
3. Optional: Notiz eingeben
4. **„Buchen & schließen"** – legt den Journal-Eintrag an und schließt das Guthaben

---

## Teilzahlungen

Teilzahlungen werden vollständig unterstützt. Buchst du eine Transaktion über einen Teilbetrag gegen eine Rechnung, setzt RechnungsFee den Zahlungsstatus auf **„Teilweise bezahlt"**. Der nächste Bankeingang über den verbleibenden Restbetrag greift erneut ins Matching – die Rechnung wird dann vollständig bezahlt.

---

## Hinweis zu Privat-Konten

Konten mit dem Typ **Privat** erscheinen im Import-Dialog nicht – sie sind für den betrieblichen CSV-Import nicht vorgesehen.
