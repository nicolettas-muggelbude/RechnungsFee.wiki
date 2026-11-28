# Anlage AVEÜR – Anlagenverzeichnis

Erreichbar über **Auswertung → AVEÜR**.

Das Anlagenverzeichnis erfasst alle Wirtschaftsgüter (KFZ, EDV, Maschinen, Einrichtung) und berechnet deren **jährliche Abschreibung (AfA)** automatisch. Die Gesamt-AfA fließt direkt in die **EÜR Zeile 33** ein – kein manueller Eintrag nötig.

---

## Was ist die Anlage AVEÜR?

Beim Finanzamt ist die **Anlage AVEÜR** (Anlagevermögen und Absetzungen) der Anhang zur EÜR – ein Verzeichnis aller Wirtschaftsgüter mit Kaufpreis, Nutzungsdauer und jährlicher Abschreibung. RechnungsFee berechnet die AfA automatisch und überträgt den Betrag selbstständig in EÜR Zeile 33.

> **Wann ist sie nötig?** Sobald du ein Wirtschaftsgut anschaffst, das länger als ein Jahr genutzt wird und über der Geringwertige-Wirtschaftsgüter-Grenze (800 € netto) liegt. Typische Beispiele: Laptop, KFZ, Büromöbel, Maschinen.

---

## Anlagegüter erfassen

**„+ Neu"** → Formular ausfüllen:

| Feld | Beschreibung |
|------|-------------|
| **Bezeichnung** | Freitext, z. B. „Laptop ThinkPad X1" oder „VW Golf Benzin" |
| **Typ** | KFZ · EDV · Sonstiges (bestimmt den Abschnitt im PDF) |
| **Kaufdatum** | Datum der Anschaffung – entscheidet über die anteiligen Monate im Kaufjahr |
| **Kaufpreis netto** | Nettobetrag lt. Eingangsrechnung (ohne Vorsteuer) |
| **Nutzungsdauer** | In Jahren – RechnungsFee schlägt Standardwerte vor (EDV: 3 J., KFZ: 6 J., Sonstiges: 5 J.) |
| **Voller Abzug im Anschaffungsjahr** | Nur bei EDV/Software mit Nutzungsdauer 1 Jahr (linear) – siehe [EDV-Sofortabschreibung](#edv-sofortabschreibung-computerhardware-und-software) |
| **Kennzeichen** | Nur bei KFZ – für die Identifikation im PDF |
| **Privatanteil %** | Nur bei KFZ, nur bei **Fahrtenbuch** (Nettomethode) – kürzt die abziehbare AfA. Bei 1%-Regelung oder Bruttomethode: 0 % lassen, private Nutzung separat im Journal buchen |
| **Verkauft am** | Datum des Verkaufs – die AfA endet damit: im Verkaufsjahr anteilig bis einschließlich Verkaufsmonat, danach keine mehr (siehe [Verkauf](#verkauf-eines-wirtschaftsguts)) |
| **Notizen** | Freitext (Seriennummer, Leasing-Nr., …) |

### Verkauf eines Wirtschaftsguts

Trag beim Verkauf das Datum unter **„Verkauft am“** ein und lass das Gut **aktiv**. RechnungsFee berechnet die AfA im Verkaufsjahr nur noch zeitanteilig bis einschließlich des Verkaufsmonats (R 7.4 Abs. 8 EStR) und ab dem Folgejahr gar nicht mehr.

**Beispiel:** Auto, 36.000 € netto, ND 6 Jahre (6.000 €/Jahr), verkauft am 15.06.2026 → AfA 2026 = 6.000 € × 6/12 = **3.000 €**, ab 2027 **0 €**.

> **Nicht automatisch:** Den Verkaufserlös buchst du als Einnahme im Journal; der Restbuchwert zum Verkaufszeitpunkt (im Abschreibungsplan ablesbar) ist eine Betriebsausgabe und muss derzeit ebenfalls selbst gebucht werden. Beim vollen Abzug im Anschaffungsjahr (EDV, ND 1) bleibt die AfA auch bei einem Verkauf im selben Jahr voll erhalten.

### Wirtschaftsgut deaktivieren

Statt Löschen: Gut auf **„inaktiv"** setzen – der Abschreibungsplan bleibt erhalten, das Gut erscheint nicht mehr im PDF-Export und wird nicht mehr in EÜR Zeile 33 berücksichtigt.

---

## AfA-Berechnung (linear, Monatsprinzip)

> **Bei abweichendem Wirtschaftsjahr:** Die AfA-Jahresaufteilung auf dieser Seite ist immer kalenderjahrbasiert, auch wenn unter [Einstellungen → Unternehmen ein abweichendes Wirtschaftsjahr](Unternehmen-einrichten#abweichendes-wirtschaftsjahr) aktiviert ist (z. B. Landwirtschaft: 01.07.–30.06.). Die Gesamt-AfA über die Nutzungsdauer stimmt weiterhin exakt, nur die Zuordnung zu „Jahr X" kann dann um einige Monate danebenliegen.

Standardmäßig verwendet RechnungsFee die **lineare Abschreibung** nach § 7 Abs. 1 EStG:

```
Jährliche AfA = Kaufpreis netto ÷ Nutzungsdauer
```

### Monatsprinzip im Kaufjahr

Im Anschaffungsjahr gilt das **Monatsprinzip**: Die AfA wird nur für die verbleibenden Monate ab dem Kaufmonat (einschließlich) berechnet.

**Beispiel:** Laptop, Kauf am 15. März 2026, Kaufpreis 1.200 € netto, ND 3 Jahre

| Jahr | Monate | AfA |
|------|--------|-----|
| 2026 | 10 (März – Dez.) | 1.200 € ÷ 3 ÷ 12 × 10 = **333,33 €** |
| 2027 | 12 | **400,00 €** |
| 2028 | 12 | **400,00 €** |
| 2029 | 2 (Restjahr Jan.–Feb.) | **66,67 €** |

> Die Summe aller Jahre ergibt exakt den Kaufpreis (1.200 €).

Ausnahme: EDV/Software mit Nutzungsdauer 1 Jahr und gesetztem Häkchen „Voller Abzug im Anschaffungsjahr“ – dort entfällt die Verteilung nach Monaten (siehe unten).

### KFZ-Privatanteil (Nettomethode)

Das Feld „Privatanteil %" verwendet die **Nettomethode**: Die absetzbare AfA wird um den privaten Anteil gekürzt, der Rest fließt in EÜR Zeile 33.

```
AfA steuerlich = Jährliche AfA × (1 − Privatanteil / 100)
```

**Beispiel:** KFZ 30.000 € netto, ND 6 Jahre, 30 % Privatanteil  
→ Volle AfA/Jahr: 5.000 € → Steuerlich abziehbar: 5.000 € × 70 % = **3.500 €**

Der Abschreibungsplan zeigt beide Werte (volle AfA und steuerlicher Anteil) für jedes Jahr.

#### Welche Methode – Fahrtenbuch oder 1%-Regelung?

| Methode | Privatanteil-Feld | Buchung im Journal |
|---------|-------------------|--------------------|
| **Fahrtenbuch** | Am Jahresende: private km ÷ Gesamt-km = % eintragen | Entfällt (AfA-Kürzung reicht) |
| **1%-Regelung** | **0 % lassen** – die Nettomethode passt hier nicht | Monatlich 1 % des Bruttolistenpreises als Einnahme buchen (Konto 8921 SKR03 / 4645 SKR04) |
| **Bruttomethode** | **0 % lassen** | Volle AfA als Ausgabe + privaten Anteil separat als Einnahme im Journal |

> **Wichtig – 1%-Regelung:** Grundlage ist immer der **Bruttolistenpreis zum Zeitpunkt der Erstzulassung** (§ 6 Abs. 1 Nr. 4 EStG) – nicht der tatsächliche Kaufpreis. Ein Gebrauchtwagen für 8.000 € mit originalem Listenpreis von 25.000 € ergibt 1 % = 250 €/Monat. Bei günstigen Gebrauchtwagen ist das Fahrtenbuch deshalb oft deutlich vorteilhafter.

> **Fahrtenbuch:** Das Feld bleibt während des Jahres bei 0 % – erst nach Abschluss des Fahrtenbuchs am Jahresende trägst du den tatsächlich ermittelten Prozentsatz ein. Die EÜR übernimmt den korrekten Betrag automatisch.

---

## Degressive AfA (Investitionsbooster)

Für **bewegliche Wirtschaftsgüter**, die zwischen **01.07.2025 und 31.12.2027** angeschafft werden, erlaubt § 7 Abs. 2 EStG („Investitionsbooster") alternativ die **degressive Abschreibung**:

```
Jährliche AfA = Restbuchwert × Satz   (Satz = min(3 × linearer Satz; 30 %))
```

Im Anschaffungsjahr und im letzten (Rest-)Jahr gilt wie bei linear das Monatsprinzip.

### Auswahl im Formular

Beim Anlegen oder Bearbeiten eines Wirtschaftsguts erscheint das Feld **„AfA-Methode"** (Linear / Degressiv). Die Option **„Degressiv"** ist nur wählbar, wenn das Kaufdatum im zulässigen Zeitraum liegt – sonst ist sie ausgegraut mit Hinweistext. Änderst du das Kaufdatum nachträglich außerhalb des Zeitraums, springt die Methode automatisch auf „Linear" zurück.

### Automatischer Wechsel zu linear

Degressive AfA allein würde das Wirtschaftsgut **nie** vollständig abschreiben (der Restbuchwert nähert sich nur asymptotisch der Null). RechnungsFee prüft deshalb **jedes Jahr automatisch**: Sobald die lineare Abschreibung auf den verbleibenden Restbuchwert und die verbleibende Restnutzungsdauer **günstiger** ist als die degressive, wechselt der Abschreibungsplan ab diesem Jahr endgültig zu linear – am Ende der Nutzungsdauer ist der Restbuchwert dann exakt 0 €.

> Ein Wechsel **von linear zu degressiv** ist steuerlich nicht zulässig und deshalb in RechnungsFee auch nicht möglich – nur der umgekehrte Weg (degressiv → linear).

**Beispiel:** Maschine, Kauf 15.08.2025, 5.000 € netto, ND 5 Jahre (Satz = min(3×20 %; 30 %) = 30 %)

| Jahr | Methode | AfA | Restbuchwert Ende |
|------|---------|-----|--------------------|
| 2025 | Degressiv (Monatsanteil Aug.–Dez.) | 625,00 € | 4.375,00 € |
| 2026 | Degressiv | 1.312,50 € | 3.062,50 € |
| 2027 | Degressiv → linear (Wechsel, da linear günstiger) | 1.020,83 € | 2.041,67 € |
| 2028 | Linear (Restbuchwert ÷ 2 Restjahre) | 1.020,83 € | 1.020,83 € |
| 2029 | Linear | 1.020,83 € | 0,00 € |

### PDF-Export

Für degressive Wirtschaftsgüter zeigt die Spalte „AfA/Jahr" im PDF **„degressiv X %"** statt eines festen Eurobetrags, da sich der Betrag jedes Jahr ändert – die tatsächliche AfA des gewählten Jahres steht wie gewohnt in der Spalte „AfA {Jahr}".

---

## Abschreibungsplan

Klick auf ein Anlagegut → **„Abschreibungsplan"** öffnet eine Tabelle mit allen Jahren von der Anschaffung bis zur vollständigen Abschreibung:

| Spalte | Bedeutung |
|--------|-----------|
| **Jahr** | Wirtschaftsjahr (aktuelles Jahr ist blau hervorgehoben) |
| **AfA** | Volle AfA für dieses Jahr |
| **Steuerlich** | Abzugsfähige AfA nach KFZ-Privatanteil |
| **Restbuchwert** | Kaufpreis minus kumulierte AfA (Buchwert am Jahresende) |

---

## Gesamt-AfA und EÜR

Über die **Jahresauswahl** oben rechts wechselst du das Auswertungsjahr. Die App zeigt die **Gesamt-AfA** – Summe aller aktiven Güter für dieses Jahr.

Dieser Betrag fließt **automatisch** in die EÜR Zeile 33 ein – du musst nichts manuell eintragen. In der EÜR erscheint eine blaue Info-Box mit dem übernommenen Betrag. Seit v0.7.15 zeigt auch das [Cockpit](Cockpit#anschaffungen-und-abschreibung-afa) die AfA als Ausgabe.

### Aus einer Buchung eintragen

Hast du eine Anschaffung auf einer Anlage-Kategorie gebucht (z. B. „EDV / Software (Sofortabschreibung)“), aber noch nicht hier erfasst, weisen Cockpit und EÜR darauf hin. **„Jetzt eintragen“** öffnet dieses Formular vorausgefüllt:

| Feld | Woher |
|------|-------|
| Bezeichnung | Positionstext der Eingangsrechnung, sonst Buchungstext |
| Kaufdatum | Rechnungsdatum, sonst Zahlungsdatum |
| Kaufpreis | netto plus nicht abziehbare Vorsteuer (Kleinunternehmer: brutto) |
| Typ / Nutzungsdauer | aus der Kategorie, EDV/Software mit 1 Jahr und vollem Abzug |

Das Wirtschaftsgut merkt sich die Buchung. Danach verschwindet der Hinweis, auch wenn du Betrag oder Datum noch anpasst. Ältere Einträge ohne diese Verknüpfung erkennt RechnungsFee an gleichem Betrag und einem Kaufdatum höchstens 120 Tage von der Buchung entfernt.

> **Hinweis:** Deaktivierte Güter (verkauft oder manuell deaktiviert) und Güter ohne Abschreibung im gewählten Jahr (noch nicht angeschafft oder vollständig abgeschrieben) werden nicht berücksichtigt.

> **Kein Journal-Eintrag nötig:** Wenn du Wirtschaftsgüter im Anlagenverzeichnis erfasst, buche die AfA **nicht** zusätzlich manuell im Journal – das würde zu einer Doppelzählung in Zeile 33 führen.

---

## PDF-Export

**„📄 Anlage AVEÜR [Jahr]"** erzeugt ein druckfertiges A4-Querformat-Dokument:

| Abschnitt | Inhalt |
|-----------|--------|
| **Header** | Firmenname, Wirtschaftsjahr |
| **KFZ** | Tabelle aller KFZ-Güter mit Kennzeichen, Kaufdatum, Kaufpreis, ND, AfA-voll, Privatanteil, AfA-steuerl., Restbuchwert |
| **EDV** | Tabelle aller EDV-Güter |
| **Sonstiges** | Tabelle aller sonstigen Güter |
| **Gesamt-AfA** | Summenzeile (= EÜR Zeile 33) mit Hinweis |

Das Dokument eignet sich zum Ausdrucken, als Beilage für den Steuerberater und zur Archivierung.

---

## Typische Nutzungsdauern

Die AfA-Tabellen des BMF geben für häufige Wirtschaftsgüter folgende Nutzungsdauern vor:

| Wirtschaftsgut | ND | Hinweis |
|----------------|----|---------|
| PC, Laptop, Tablet | 3 Jahre | BMF-Schreiben zu Computerhardware und Software: 1 Jahr möglich (Sofortabschreibung) |
| Drucker, Scanner | 3 Jahre | |
| Smartphone (betrieblich) | 3 Jahre | |
| PKW / Kombi | 6 Jahre | |
| Lieferwagen | 9 Jahre | |
| Büromöbel (Schreibtisch, Stuhl) | 13 Jahre | |
| Regale (Holz) | 13 Jahre | |
| Maschinen (allgemein) | 10–15 Jahre | je nach AfA-Tabelle |

### EDV-Sofortabschreibung (Computerhardware und Software)

Nach dem BMF-Schreiben zu Computerhardware und Software können PCs, Laptops, Peripheriegeräte und Software mit einer Nutzungsdauer von **1 Jahr** angesetzt werden; es wird nicht beanstandet, wenn die AfA im Jahr der Anschaffung in voller Höhe abgezogen wird – ohne Verteilung nach Monaten. Das ist **kein GWG** (§ 6 Abs. 2 EStG) – das Wirtschaftsgut gehört trotzdem ins Anlagenverzeichnis.

So buchst du es:

1. Kauf im Journal mit der Kategorie „EDV / Software (Sofortabschreibung)“ (Kontenart Anlage)
2. Wirtschaftsgut hier anlegen: Typ **EDV / Software**, Nutzungsdauer **1**, AfA-Methode linear
3. Häkchen **„Voller Abzug im Anschaffungsjahr“** setzen – bei neuen Einträgen ist es vorausgewählt

Mit Häkchen fließt der ganze Betrag (abzüglich eines Privatanteils) im Anschaffungsjahr in EÜR Zeile 33. Ohne Häkchen verteilt RechnungsFee wie bei allen anderen Gütern ab dem Kaufmonat auf zwölf Monate – bei einem Kauf im Mai also 8/12 im Kaufjahr und 4/12 im Folgejahr.

> **Bestehende Einträge** (vor v0.7.13 angelegt) behalten die Verteilung nach Monaten, bis du das Häkchen selbst setzt. So verschieben sich bei bereits abgegebenen Erklärungen keine Beträge zwischen den Jahren.

---

## Workflow

1. **Auswertung → AVEÜR** öffnen
2. Wirtschaftsgüter anlegen (Kaufdatum, Preis, Nutzungsdauer)
3. **Fertig** – die AfA fließt automatisch in EÜR Zeile 33 ein
4. **PDF erstellen** → ausdrucken / als Beilage für den Steuerberater archivieren

> **Hinweis:** Dieses Dokument ist eine Anzeigehilfe. RechnungsFee übernimmt keine Haftung für die steuerliche Richtigkeit – im Zweifel Steuerberater konsultieren.
