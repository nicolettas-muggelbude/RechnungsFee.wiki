# Journal & Buchungen

Das Journal erfasst alle Einnahmen und Ausgaben GoBD-konform. Einträge sind nach dem Tagesabschluss unveränderlich.

---

> **Tipp – Fixkosten und Daueraufträge:** Nutze [Buchungsvorlagen](Buchungsvorlagen) um wiederkehrende Ausgaben (Miete, Leasing, Telefonrechnung) mit einem Klick zu buchen oder das Eingangsrechnungsformular automatisch vorzufüllen.

---

## Buchung erstellen

1. **Journal → „+ Buchung"**
2. Felder:

| Feld | Hinweis |
|------|---------|
| Art | Einnahme oder Ausgabe |
| Betrag (brutto) | Gesamtbetrag inkl. USt |
| USt-Satz | Wird automatisch aus der Kategorie vorgeschlagen |
| Datum | Buchungsdatum – wird automatisch mit dem heutigen Datum vorbelegt, **außer** wenn der aktuelle Filter einen Zeitraum zeigt, der heute nicht enthält (z. B. Vorjahr, vergangener Monat) – dann bleibt das Feld leer und muss bewusst eingetragen werden |
| Zahlungsart | Bar / Karte / PayPal / Überweisung, bei Ausgaben zusätzlich **Privat bezahlt** (siehe unten). Vorausgewählt ist die zuletzt gebuchte Zahlungsart (außer „Privat bezahlt“) |
| Kategorie | Pflicht – bestimmt die steuerliche Zuordnung; optional mit SKR03/04-Kontonummer (→ [Buchungsanzeige](Unternehmen-einrichten#buchungsanzeige)) |
| Beschreibung | Freitext |
| Kunde | Optional, nur bei Einnahmen |
| Lieferant | Optional, nur bei Ausgaben – auch bei Splitbuchungen |
| Belegnummer | Wird automatisch vergeben |
| Externe Belegnr. | Eigene Referenz (z. B. Lieferanten-Belegnummer) |

3. **„Speichern"**

Kunde bzw. Lieferant erscheinen in der aufgeklappten Buchung und in der Datenauskunft (DSGVO) zum jeweiligen Stammsatz. Bei Zahlungen zu einer Rechnung zeigt die Buchung den Kunden bzw. Lieferanten der Rechnung an.

### Splitbuchung
Für Einkäufe mit mehreren Kategorien (z. B. Büromaterial + Hardware):
- **„Splitbuchung"** aktivieren
- Mehrere Zeilen mit je Betrag und Kategorie anlegen
- Summe muss dem Gesamtbetrag entsprechen

### Belege anhängen

Wie bei Rechnungen lassen sich auch direkt im Journal Belege (PDF, JPEG, PNG oder TIFF) an eine Buchung hängen – über das Feld **„Belege"** im Buchungsformular. Eine Buchung kann **mehrere Belege** tragen, z. B. Vertrag und Monatsabrechnung; über „Weiteren Beleg anhängen“ kommen weitere dazu, im Dateidialog kannst du auch mehrere auf einmal wählen. Nützlich z. B. für:

- Buchhaltung, die Einnahmen/Ausgaben direkt bucht statt über den Eingangsrechnungs-Import
- Darlehenskontoauszug oder Zinsbescheinigung bei Abschlussbuchungen
- eigene Berechnungsnotizen (z. B. Aufstellung der gefahrenen Kilometer, Ermittlung des Eigenverbrauchs, Berechnung des gewerblichen Stromkosten-Anteils) – zur späteren Nachvollziehbarkeit

Bei einer **Splitbuchung** gelten die hochgeladenen Belege für die gesamte Buchung (alle Positionen gemeinsam), da sie fachlich einem einzigen Vorgang entsprechen.

**Belege ansehen:** In der aufgeklappten Buchung stehen unter **„📎 Angehängte Belege"** alle Dateinamen – ein Klick öffnet die jeweilige Datei. „📄 PDF öffnen" und „🖨️ Drucken" zeigen dagegen den von RechnungsFee erzeugten Buchungsbeleg, nicht deinen Anhang.

**Bereits gespeicherte Buchung bearbeiten:** Beim Öffnen einer Buchung zum Bearbeiten (innerhalb des 5-Minuten-Fensters, siehe unten) lassen sich vorhandene Belege ansehen (Klick auf den Dateinamen), einzeln mit **„✕"** entfernen oder weitere anhängen. Ist die Buchung bereits festgeschrieben (`immutable`), kann kein Beleg mehr angehängt oder entfernt werden – GoBD-Buchungen sind unveränderlich, das sichert auch die Datenbank selbst ab. Wird eine Buchung nach Ablauf des Fensters über Storno und Neubuchung korrigiert, wandern alle Belege mit.

---

## Schnellbuchungen

Presets für häufig wiederkehrende, manuelle Bar-Buchungen (z. B. Tankquittung, Parkschein, Portokasse) – ohne Automatik, ohne Termin. Zu unterscheiden von den [Buchungsvorlagen](Buchungsvorlagen), die für terminierte/wiederkehrende Buchungen (Dauerauftrag, erwartete Eingangsrechnungen) gedacht sind.

Bei jeder Schnellbuchung sind **Kategorie, Zahlungsart und Buchungstext** fest hinterlegt – beim eigentlichen Buchen sind nur noch **Betrag und Datum** einzugeben.

### Verwendung

Die Presets erscheinen als kleine Buttons (⚡ Name) direkt neben **„+ Neue Buchung"** im Journal. Ein Klick öffnet den Buchungsdialog bereits ausgefüllt – nur Betrag und Datum fehlen noch.

### Anlegen / Bearbeiten / Löschen

Über das **⚙**-Symbol neben den Presets (oder den Button **„⚡ Schnellbuchung anlegen"**, solange noch keine existieren) öffnet sich die Verwaltung:

| Feld | Bedeutung |
|------|-----------|
| Name | Beschriftung des Buttons (z. B. „Tankquittung") |
| Art | Einnahme oder Ausgabe |
| Kategorie | Steuerliche Zuordnung |
| Zahlungsart | Bar / Karte / Bank / PayPal |
| Buchungstext | Wird als Beschreibung in die Buchung übernommen |

Es gibt keine separate Einstellungsseite – die Verwaltung sitzt bewusst direkt im Journal, wo die Presets auch benutzt werden.

---

## Buchung bearbeiten (5-Minuten-Fenster)

Innerhalb von **5 Minuten** nach dem Speichern kannst du eine Buchung direkt korrigieren:

1. Buchung in der Liste anklicken
2. **„✏️ Bearbeiten"** in der Aktionsleiste
3. Felder anpassen → **„Speichern"**

**Nach Ablauf der 5 Minuten** zeigt der Knopf **„✏️ Bearbeiten (Storno)"**: RechnungsFee erzeugt dann automatisch einen Storno-Gegeneintrag und eine neue korrigierte Buchung – so bleibt die Buchungshistorie lückenlos nachvollziehbar (GoBD).

### Privat bezahlte Betriebsausgaben

Hast du eine betriebliche Ausgabe aus eigener Tasche bezahlt – vom Privatkonto, mit dem privaten PayPal oder bar aus dem eigenen Portemonnaie –, wählst du als Zahlungsart **„Privat bezahlt“**. Das geht im Buchungsformular, bei Split-Buchungen und beim Bezahlen einer Eingangsrechnung.

- Die Ausgabe zählt ganz normal als **Betriebsausgabe**, die Vorsteuer wie gebucht.
- Zusätzlich erscheint der Bruttobetrag in der EÜR als **Einlage** (Zeile 107, ab Vordruck 2026 Zeile 108) – das Geld kam ja aus deinem Privatvermögen in den Betrieb.
- **Kasse und Bank bleiben unberührt**, es wird kein Geld aus dem Betrieb bewegt.
- Im **DATEV-Export** ist das Gegenkonto das Privateinlage-Konto (SKR03 1890, SKR04 2180 – bzw. das Konto, das du bei der Kategorie „Privateinlage“ hinterlegt hast).

**Falsche Zahlungsart (z. B. Bar statt Karte oder Bank):** Einfach über Bearbeiten die Zahlungsart ändern. Das Storno läuft mit der alten Zahlungsart, die Neubuchung mit der neuen – der Kassenbestand stimmt danach wieder. Für Zahlungen auf Rechnungen geht das über [Zahlung korrigieren](Rechnungen#zahlung-korrigieren-datum--betrag).

> Rechnungsbuchungen und bereits stornierte Einträge haben keinen Bearbeiten-Button.

---

## Buchung stornieren

Buchung öffnen → **„Stornieren"** → Gegenbuchung wird automatisch angelegt. Die Original-Buchung bleibt sichtbar (GoBD: Unveränderlichkeit).

---

## Buchungsgruppen

Wird eine Buchung storniert oder nach Ablauf des 5-Minuten-Fensters korrigiert, entstehen mehrere zusammengehörige Journaleinträge: die **Original-Buchung**, der **Storno-Gegeneintrag** und ggf. eine **neue korrigierte Buchung**. RechnungsFee verknüpft diese intern über eine gemeinsame Gruppen-ID, statt sie nur über den Buchungstext zu erkennen.

Als **„storniert“** gilt dabei nur die Buchung, die ein Storno tatsächlich aufhebt (der Storno-Eintrag nennt ihre Belegnummer: „STORNO J-…: …“). Die neue korrigierte Buchung ist ganz normal gültig, erscheint in Journal, UStVA und EÜR ohne Durchstreichung und lässt sich bei Bedarf erneut korrigieren – die Kette wird dann einfach länger.

**„🔗 Kette anzeigen"** – erscheint als blaue Markierung an Buchungen, die Teil einer solchen Korrektur-Kette sind. Ein Klick filtert die Journal-Liste gezielt auf genau diese zusammengehörigen Einträge (unabhängig vom sonst gesetzten Zeitraum-, Kategorie- oder Art-Filter) – so lässt sich eine Korrektur lückenlos nachvollziehen, auch wenn die Neubuchung ein abweichendes Datum trägt. Ein blaues Banner zeigt an, dass der Ketten-Filter aktiv ist; per Klick lässt er sich wieder verlassen.

Anders als im Rechnungs-Detailpanel (→ [Zahlung korrigieren](Rechnungen#zahlung-korrigieren-datum--betrag)) werden Korrektur-Ketten im Journal **nicht** automatisch eingeklappt – die Journal-Ansicht bleibt bewusst die vollständige, tabellarische Ledger-Ansicht mit allen Buchungen einzeln sichtbar.

### Dokumentübergreifende Ketten (Ersatzrechnung)

Wird eine bezahlte Rechnung storniert und über eine [Ersatzrechnung](Rechnungen#ersatzrechnung-erstellen) ersetzt, gehört die Zahlung der Ersatzrechnung zur selben Buchungsgruppe wie die Original-Zahlung und deren Storno – auch wenn es sich um zwei verschiedene Rechnungsdokumente handelt. Das gilt unabhängig davon, ob die Zahlung über „Zahlung erfassen" oder über den Bank-Import gebucht wurde. Im Rechnungs-Detailpanel erscheint diese Kette dann bei **beiden** Rechnungen (Original und Ersatzrechnung) gemeinsam unter „Verknüpfte Journalbuchungen".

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

### Erinnerungs-Banner

RechnungsFee zeigt oben einen gelben Hinweis wenn Bar-Buchungen ohne Tagesabschluss vorhanden sind. **Wer nie bar bucht, bekommt die Meldung nie.** Bei mehreren offenen Tagen wird das älteste Datum angezeigt – nach dem Abschluss erscheint ggf. das nächste.

---

## Filter & Suche

Das Journal lässt sich filtern nach:
- Monat, Tag, Zeitraum oder Jahr (im Modus **Jahr** wählst du das Jahr aus, z. B. 2024 für Nachbuchungen)
- Art (Einnahme / Ausgabe)
- Kategorie
- Zahlungsart (Bar / Unbar)

### Stornierte ausblenden

Nach mehreren Korrekturen stehen für eine einzige Buchung schnell drei, fünf oder mehr Zeilen im Journal (Original, Storno, Neubuchung …). Der Schalter **„Stornierte ausblenden“** blendet jede stornierte Buchung samt ihrem Storno aus, sichtbar bleibt nur die gültige Buchung.

- Das betrifft **nur die Ansicht**. Die Buchungen bleiben unverändert erhalten (GoBD), die Summen oben rechts zählen sie weiterhin mit, und PDF-/CSV-, GoBD- und DATEV-Export enthalten alle Buchungen.
- Ein Hinweis über der Tabelle zeigt, wie viele Buchungen ausgeblendet sind, mit **„Einblenden“** schaltest du direkt zurück.
- Das Ketten-Symbol an der gültigen Buchung zeigt weiterhin die komplette Korrektur-Kette inklusive der Stornos.
- Standard ist **eingeblendet**. Deine Wahl wird pro Gerät gespeichert.

### Suche

Das Suchfeld ganz links (oder **Strg + F**) durchsucht die Buchungen im gewählten Zeitraum nach Beschreibung, Belegnummer, externer Belegnummer, Rechnungsnummer, Kunde, Lieferant und Kategorie.

Du kannst auch nach einem **Betrag** suchen:
- `119` findet alle Buchungen von 119,00 bis 119,99 €
- `119,00` findet genau 119,00 €
- Das Vorzeichen spielt keine Rolle, Brutto- und Nettobetrag werden beide geprüft

Die Summen oben rechts zeigen dann nur die gefundenen Buchungen. Suchst du über mehrere Jahre, stelle vorher den Modus **Zeitraum** ein. Ab v0.7.18 enthält auch der PDF-/CSV-Export nur die Suchtreffer, der Suchbegriff steht dann in der Filterzeile (vorher wurde der ganze Zeitraum exportiert).

### Sortierung

Ein Klick auf die Spaltenüberschrift **„Datum"** oder **„Belegdatum"** wechselt zwischen absteigend (↓, Standard – neueste Buchung oben) und aufsteigend (↑ – älteste oben, wie auf einem Kontoauszug). Praktisch beim Abgleich mit Bankunterlagen, die meist chronologisch aufsteigend sortiert sind. Es ist immer nur eine der beiden Spalten aktiv sortiert.

### Belegdatum

Neben dem Buchungsdatum (Zahlungs-/Erfassungsdatum) zeigt die Spalte **„Belegdatum"** bei rechnungsverknüpften Buchungen das Rechnungsdatum der zugehörigen Rechnung. Bei freien Buchungen ohne Rechnungsbezug bleibt sie leer (–). Hilfreich, um bei rückwirkend erfassten Zahlungen zwischen dem tatsächlichen Buchungsdatum und dem ursprünglichen Rechnungsdatum zu unterscheiden.

### Nachbuchungen zum Jahreswechsel

Wenn du im neuen Jahr noch Buchungen für das Vorjahr erfassen musst (z. B. AfA, Eigenverbrauch, 10-Tages-Regel), stelle den Filter zuerst auf den entsprechenden Vorjahreszeitraum ein. Das Datumsfeld bleibt dann beim Erstellen einer neuen Buchung **leer** – so kannst du das korrekte Vorjahres-Datum nicht versehentlich vergessen.

### Nur bebuchte Kategorien

Direkt neben dem Kategorie-Dropdown sitzt der Toggle **„Nur bebuchte"**. Wenn aktiv, zeigt die Auswahlliste nur Kategorien die mindestens eine Buchung haben – leere Kategorien werden ausgeblendet. Das erleichtert Prüf- und Abstimmarbeiten (z. B. vor der UStVA oder EÜR), weil du dich nur durch tatsächlich verwendete Konten klickst.

> Stornierte Buchungen zählen mit – eine Kategorie bleibt sichtbar auch wenn der Saldo null ist.

Alle aktiven Filter werden beim Export übernommen.

---

## Journal-Export (PDF / CSV)

Die Buttons **📄 PDF** und **CSV** sind immer oben rechts im Journal sichtbar – unabhängig vom gesetzten Filter.

### Was wird exportiert?

Es werden genau die Buchungen exportiert, die der aktuellen Filterauswahl entsprechen: Zeitraum, Art, Kategorie, Zahlungsart und (ab v0.7.18) die Suche werden berücksichtigt.

### Filterangaben im Export

Der Export dokumentiert welche Filter beim Erstellen aktiv waren:

- **PDF:** Graue Zeile direkt unter dem Zeitraum-Titel, z. B.  
  `Filter: Nur Einnahmen · Kategorie: Betriebseinnahmen · Nur Unbar · Suche: „RE-260042“`
- **CSV:** Die ersten beiden Zeilen vor dem Spalten-Header nennen Zeitraum und Filter:  
  `Zeitraum:;Dezember 2026`  
  `Filter:;Nur Einnahmen · Kategorie: Betriebseinnahmen · Nur Unbar · Suche: „RE-260042“`

Sind keine Filter gesetzt, steht **„Alle Buchungen"**.

### PDF-Inhalt

| Spalte | Beschreibung |
|--------|-------------|
| Datum | Buchungsdatum |
| Beleg-Nr. | Interne Belegnummer |
| Beschreibung | Buchungstext |
| Kategorie | Steuerliche Kategorie |
| Zahlung | Zahlungsart |
| Netto | Nettobetrag |
| USt % | Steuersatz |
| USt | Umsatzsteuer-Betrag |
| Brutto | Bruttobetrag (Vorzeichen: − bei Ausgaben) |

Am Ende des PDFs: **Einnahmen · Ausgaben · Saldo** über die volle Seitenbreite.

### CSV-Inhalt

Semikolon-getrennt, UTF-8 mit BOM (direkt in Excel öffnen).  
Spalten: Datum, Beleg-Nr., Beschreibung, Kategorie, Zahlungsart, Art, Netto (EUR), USt %, USt (EUR), Brutto (EUR).

---

## Kassenbuch-Export (Bar-Kasse)

Für das Steuerbüro kann ein druckfertiges Kassenbuch als **PDF** oder **CSV** exportiert werden.

**Voraussetzung:** Filter **„Nur Bar"** muss aktiv sein – der Button **„Kassenbuch"** erscheint dann in der Aktionsleiste.

### Export starten

1. Zeitraum einstellen (Monat, Datum oder Jahr)
2. Zahlungsart-Filter auf **„Nur Bar"** setzen
3. **„Kassenbuch"** → **PDF** oder **CSV** wählen

### Inhalt des Exports

| Spalte | Beschreibung |
|--------|-------------|
| Datum | Buchungsdatum |
| Beleg-Nr. | Interne Belegnummer |
| Beschreibung | Buchungstext |
| Kategorie | Steuerliche Kategorie |
| Einnahme | Betrag bei Einnahme |
| Ausgabe | Betrag bei Ausgabe |
| Kassenstand | Laufender Kassenstand |

Das PDF enthält außerdem:
- **Anfangsbestand** (aus dem letzten Tagesabschluss vor dem Zeitraum)
- **Endbestand**
- **Betriebssitz und Exportdatum** vorausgefüllt
- **Unterschrift:** gezeichnete Unterschrift aus den Unternehmenseinstellungen – oder Unterschriftslinie als Fallback

### Unterschrift hinterlegen

Die Unterschrift wird in den **Unternehmenseinstellungen → Unterschrift** einmalig gezeichnet und danach automatisch in alle PDFs übernommen (Kassenbuch, Tagesabschluss, EKS).
