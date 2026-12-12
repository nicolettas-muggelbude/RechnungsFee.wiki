# Abschlagsrechnungen

Eine Abschlagsrechnung (auch Anzahlungs- oder Teilrechnung) ist eine **echte, steuerlich wirksame Rechnung** über einen Teilbetrag einer größeren Leistung – anders als eine [Proforma-Rechnung](Proforma-Rechnungen) ist sie kein reines Zahlungsangebot, sondern erscheint ganz normal in EÜR, UStVA, Journal und DATEV-Export, sobald sie bezahlt wird.

Wird die Leistung später vollständig erbracht, rechnet die **Schlussrechnung** alle bereits gestellten Abschlagsrechnungen gegen die Gesamtleistung auf – nur der verbleibende Restbetrag ist dann noch offen.

> **Voraussetzung:** Unter **Einstellungen → Unternehmen → „Abschlagsrechnungen aktivieren"** einschalten. Danach erscheint **„Abschlagsrechnungen"** als eigener Menüpunkt in der Sidebar.

---

## Typischer Ablauf

```
Abschlagsrechnung 1  →  Zahlung      ─┐
Abschlagsrechnung 2  →  Zahlung      ─┼─→  Schlussrechnung (rechnet alle gegen)  →  Restzahlung
Abschlagsrechnung n  →  (unbezahlt)  ─┘
```

Eine Schlussrechnung kann **mehrere** Abschlagsrechnungen gleichzeitig verrechnen – bezahlte, teilweise bezahlte und sogar komplett unbezahlte gemischt.

---

## Abschlagsrechnung erstellen

1. **Abschlagsrechnungen → „+ Neue Abschlagsrechnung"**
2. Felder ausfüllen – identisch zu einer normalen [Rechnung](Rechnungen): Kunde, Datum, Positionen, USt-Satz, Leistungszeitraum, Zahlungsziel
3. **„Entwurf speichern"** oder **„Abschlagsrechnung erstellen“**

Zahlung, Mahnwesen, Storno, Kontokorrent und ZUGFeRD-Export funktionieren danach **genau wie bei einer normalen Rechnung** – eine Abschlagsrechnung ist bis zur Verrechnung ein vollwertiges, eigenständiges Dokument.

### Aus einem Angebot oder Auftrag

Schneller geht es direkt aus dem Projekt: In der Detailansicht eines **Angebots** oder **Auftrags** auf **„→ Abschlagsrechnung“** klicken und entweder einen **Prozentsatz** (z. B. 30 %) oder einen **Bruttobetrag** eintragen.

- Es entsteht ein **Entwurf** mit Kunde, Adressen, Bestellnummer und Leistungszeitraum aus dem Dokument. Die Position heißt z. B. „Abschlag 30 % auf Auftrag AU-260003“ und lässt sich vor dem Finalisieren noch anpassen.
- Hat das Dokument **mehrere Steuersätze**, wird der Abschlag anteilig auf sie verteilt (je Satz eine Position). Ein Rechnungsrabatt ist bereits eingerechnet.
- **Mehrere Abschläge** je Angebot/Auftrag sind möglich, zusammen aber höchstens bis zum Gesamtbetrag.
- Die Detailansicht von Angebot und Auftrag listet alle zugehörigen Abschlagsrechnungen mit Status, dazu abgerechneten und offenen Betrag. Der Auftrag bleibt dabei auf „offen“.
- Wird aus einem Angebot ein Auftrag, laufen weitere Abschläge über den Auftrag. Die Abschläge des Angebots zählen dort mit.
- Ein Angebot oder Auftrag mit Abschlagsrechnungen lässt sich nicht mehr löschen.

Die **Schlussrechnung** entsteht dann wie gewohnt über **„→ Rechnung“** im Angebot bzw. Auftrag. Bezahlte Abschläge des Projekts trägt RechnungsFee dabei **automatisch** als Abzug ein (siehe unten). Noch unbezahlte bleiben außen vor und lassen sich im Formular über die Auswahl von Hand hinzufügen.

> **Leistungszeitraum beachten:** Hat ein Kunde mehrere parallele Projekte, grenzt der Leistungszeitraum der Abschlagsrechnung sie auseinander – die Schlussrechnung zeigt im Auswahl-Dialog später nur Abschlagsrechnungen mit überlappendem Leistungszeitraum an, damit nichts aus einem anderen Projekt versehentlich mitgewählt wird.

---

## Verrechnung in der Schlussrechnung

1. Neue **Rechnung** für den Kunden anlegen (normaler Weg, nicht über „Abschlagsrechnungen“)
2. Sobald der Kunde ausgewählt ist, erscheint – falls offene Abschlagsrechnungen vorliegen – der Block **„Offene Abschlagsrechnungen verrechnen“**
3. Gewünschte Abschlagsrechnung(en) ankreuzen

Beim Ankreuzen passiert automatisch:

- **Ist das Formular noch leer** (keine eigene Position eingetragen), übernimmt RechnungsFee die Original-Position(en) der Abschlagsrechnung als normale, frei editierbare Leistung, samt ihrem Leistungsdatum je Position (seit v0.7.16) – passend für den Normalfall „Schlussrechnung = das, was ursprünglich per Abschlag abgerechnet wurde“. Wurde bereits selbst eine Leistung eingetragen (z. B. weil sich der Umfang geändert hat), bleibt die vorhandene Position unangetastet.
- Eine **Abzugszeile** wird ergänzt – read-only, erkennbar am grauen Hintergrund und einem eigenen „entfernen“-Button statt der üblichen Menge-/Einzelpreis-Felder, da hier kein „Menge × Preis“ gilt, sondern ein fester Betrag

### Abzugsbetrag: tatsächlich gezahlter Betrag, nicht der Rechnungsbetrag

Der Abzug richtet sich nach dem, was **tatsächlich auf die Abschlagsrechnung eingegangen ist** – nicht nach ihrem Rechnungsbetrag:

| Abschlagsrechnung | Abzug in der Schlussrechnung |
|---|---|
| Vollständig bezahlt | Rechnungsbetrag |
| Teilweise bezahlt | nur der tatsächlich gezahlte (geringere) Betrag |
| Überzahlt | der tatsächlich gezahlte (höhere) Betrag, inkl. Überzahlung |
| Gar nicht bezahlt | kein Abzug (0 €) – wird aber trotzdem als „verrechnet“ markiert |

Eine Überzahlung fließt also **vollständig** in den Abzug ein – sie ist genauso Teil der Gesamtrechnung wie eine Unterzahlung. Eine dafür separat bestehende Kundenguthaben-Forderung (sichtbar unter [Kontokorrent → Guthaben verrechnen](Kontokorrent#guthaben-verrechnen)) wird beim Verrechnen automatisch geschlossen, damit dieselbe Überzahlung nicht doppelt verwendet werden kann.

**Überzahlung in der EÜR (ab v0.7.16):** Beim Finalisieren der Schlussrechnung bucht RechnungsFee den zu viel gezahlten Teil vom [Verrechnungskonto](Bank-Import#überzahlungen--guthaben) als Einnahme, mit Umsatzsteuer anteilig nach den Sätzen der Abschlagsrechnung. Vorher fehlte er ganz: Abschlag 1.000 €, gezahlt 1.200 €, die Schlussrechnung zieht 1.200 € ab, in der EÜR standen aber nur 1.000 €. Wird die Schlussrechnung storniert, wird die Einnahme zurückgebucht und das Guthaben wieder geöffnet. Das gilt für Überzahlungen ab v0.7.16; ältere bleiben unverändert.

### So sieht die Schlussrechnung aus (PDF)

In der Schlussrechnung müssen die bereits gezahlten Beträge **mit der darin enthaltenen Umsatzsteuer** abgezogen werden (§ 14 Abs. 5 UStG). Die Abzüge stehen deshalb nicht in der Positionstabelle, sondern im Summenblock:

| Zeile | Beispiel |
|---|---|
| Leistung gesamt netto | 1.000,00 € |
| zzgl. USt 19 % | 190,00 € |
| Gesamtbetrag der Leistung | 1.190,00 € |
| abzgl. Abschlagsrechnung AR-260001 vom 01.10.2026 | −595,00 € |
| *darin netto 500,00 € · USt 19 % 95,00 €* | |
| Restbetrag netto | 500,00 € |
| Umsatzsteuer | 95,00 € |
| **Zu zahlen** | **595,00 €** |

Jede verrechnete Abschlagsrechnung bekommt eine eigene Zeile. Bei mehreren Steuersätzen steht die Steuer je Satz da. Kleinunternehmer sehen nur Gesamtbetrag, Abzüge und den zu zahlenden Betrag. Noch nicht bezahlte Abschlagsrechnungen (Abzug 0 €) erscheinen nicht. Das gilt für beide Rechnungsvorlagen, für Netto- und Bruttorechnungen.

Bis v0.7.14 gingen die Abzüge verloren, wenn der Entwurf der Schlussrechnung im Formular bearbeitet oder von dort finalisiert wurde. Sie standen dann wieder als Minuspositionen in der Tabelle, und die Abschlagsrechnungen galten als nicht verrechnet. Seit v0.7.15 bleibt die Verknüpfung erhalten. Betroffene Schlussrechnungen repariert das Update automatisch, die Beträge bleiben gleich. Ein bereits gedrucktes oder versendetes Original-PDF bleibt so, wie es ausgegeben wurde (Issue #606).

### Negative Schlussrechnung (Überdeckung)

Übersteigt die Summe der verrechneten Abschlagsrechnungen die tatsächliche Gesamtleistung, wird die Schlussrechnung **negativ** – der Kunde hat dann de facto ein Guthaben. Das ist ein gültiger, speicherbarer Zustand (kein Fehler). Eine Zahlung auf eine solche Rechnung ist eine **Rückerstattung** an den Kunden statt einer Einnahme (das PDF zeigt entsprechend „Erstattungsbetrag“/„Wir erstatten Ihnen …“ statt „noch zu zahlen“, bei Barzahlung wird der Kassenstand geprüft).

Überweist du den Betrag, findet der [Bank-Import](Bank-Import) die abgehende Überweisung im Abgleich und bucht sie als Rückerstattung (seit v0.7.17).

---

## Was passiert mit der verrechneten Abschlagsrechnung?

Sobald eine Abschlagsrechnung in einer Schlussrechnung verrechnet ist:

- Sie zeigt in der Abschlagsrechnungen-Übersicht das Badge **„Verrechnet“** statt des normalen Zahlungsstatus
- **Keine weitere Zahlung** mehr möglich – ihr Anspruch ist jetzt vollständig in der Schlussrechnung abgebildet
- Sie fällt aus **Mahnwesen und Fälligkeitslisten** heraus (eine überfällige, aber bereits verrechnete Abschlagsrechnung wird nicht mehr gemahnt)
- **Storno und Gutschrift** sind gesperrt, solange sie verrechnet ist – Hinweis: „storniere/bearbeite stattdessen die Schlussrechnung“
- Sie steht für **keine weitere Schlussrechnung** mehr zur Auswahl
- Ist sie nur teilweise bezahlt, steckt der offene Rest jetzt im Betrag der Schlussrechnung. Sobald die Schlussrechnung finalisiert ist, zählt der Rest deshalb nicht mehr als offen: Das Kontokorrent gleicht ihn mit einer Zeile **„Verrechnung“** am Datum der Schlussrechnung aus, und er fehlt in der Summe „Offen“ der Abschlagsrechnungen-Übersicht und in der Aufteilung nach Fälligkeit. Beispiel: Abschläge 4.000 € (2.500 € gezahlt) und 2.000 € (500 € gezahlt), Schlussrechnung 8.000 € − 3.000 € = 5.000 € → offen sind genau 5.000 € (bis v0.7.16 zeigte das Kontokorrent 8.000 €, Issue #657)

Wird die **Schlussrechnung storniert** oder der **Entwurf gelöscht**, wird die Abschlagsrechnung automatisch wieder freigegeben – inklusive einer eventuell geschlossenen Kundenguthaben-Forderung, die dabei wieder öffnet.

Eine **nicht verrechnete** Abschlagsrechnung (z. B. bei einem abgebrochenen Projekt) kann ganz normal storniert oder gutgeschrieben werden.

---

## Hinweise

- **Rechnungsrabatt in der Schlussrechnung** gilt nur für die Leistung. Die abgezogenen Abschlagsrechnungen werden immer mit dem vollen gezahlten Betrag abgezogen (seit v0.7.14, vorher wurde der Rabatt fälschlich auch auf den Abzug angewendet).
- **Nummernkreis** `AR-YY####` – konfigurierbar unter **Einstellungen → Nummernkreise**
- **Eigene Texte:** Einleitungs- und Schlusstext unter **Einstellungen → Unternehmen → Funktionen** (unter dem Schalter Abschlagsrechnungen), Mailvorlage im Reiter „Abschlagsrechnung“ der [Mail-Vorlagen](E-Mail-Versand#vorlagen-anpassen). Leer = Text bzw. Vorlage der Rechnung
- **Kontokorrent** zeigt bei einer Abschlagsrechnung immer den tatsächlich gezahlten Betrag (inkl. Überzahlung) als Zahlungszeile – ein daraus entstehendes Guthaben ergibt sich automatisch aus der Saldo-Summe, nicht als eigener Posten
- **E-Rechnung (ZUGFeRD/XRechnung)** – eine Abschlagsrechnung wird wie eine normale Rechnung exportiert, ist dort aber als Teilrechnung gekennzeichnet (Rechnungsart 326 statt 380, ab v0.7.17). In der Schlussrechnung stehen die Positionen der gesamten Leistung, die verrechneten Abschlagsrechnungen gehen als bereits gezahlter Betrag in das Feld für Vorauszahlungen. Weil dieses Feld die Steuer nicht aufteilen kann, steht die Aufstellung je Abschlagsrechnung (netto, USt, brutto) zusätzlich als Bemerkung in der E-Rechnung. Bei genau einer Abschlagsrechnung verweist die E-Rechnung außerdem auf deren Nummer und Datum.
