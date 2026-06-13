# Anlage AVEUR – Anlagenverzeichnis

Erreichbar über **Auswertung → Anlage AVEUR**.

Das Anlagenverzeichnis erfasst alle Wirtschaftsgüter (KFZ, EDV, Maschinen, Einrichtung) und berechnet deren **jährliche Abschreibung (AfA)** automatisch. Die Gesamt-AfA eines Jahres fließt in **EÜR Zeile 36** ein.

---

## Was ist die Anlage AVEUR?

Beim Finanzamt ist die **Anlage AVEUR** (Anlagevermögen und Absetzungen) der Anhang zur EÜR – ein Verzeichnis aller Wirtschaftsgüter mit Kaufpreis, Nutzungsdauer und jährlicher Abschreibung. Du erstellst die Anlage AVEUR in RechnungsFee und überträgst nur den Gesamt-AfA-Betrag in Zeile 36 der EÜR.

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
| **Nutzungsdauer** | In Jahren – RechnungsFee schlägt Standardwerte vor (EDV: 3 J., KFZ: 6 J., Sonstiges: 10 J.) |
| **Kennzeichen** | Nur bei KFZ – für die Identifikation im PDF |
| **Privatanteil %** | Nur bei KFZ – Prozentsatz der privaten Nutzung; mindert die steuerlich abziehbare AfA |
| **Verkauft am** | Wenn das Gut unterjährig verkauft wurde – AfA wird bis Verkaufsmonat berechnet |
| **Notizen** | Freitext (Seriennummer, Leasing-Nr., …) |

### Wirtschaftsgut deaktivieren

Statt Löschen: Gut auf **„inaktiv"** setzen – der Abschreibungsplan bleibt erhalten, das Gut erscheint nicht mehr im PDF-Export und in der Gesamt-AfA.

---

## AfA-Berechnung (linear, Monatsprinzip)

RechnungsFee verwendet ausschließlich die **lineare Abschreibung** nach § 7 Abs. 1 EStG:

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

### KFZ-Privatanteil

Bei KFZ mit gemischter Nutzung mindert der **Privatanteil** die steuerlich abziehbare AfA:

```
AfA steuerlich = Jährliche AfA × (1 − Privatanteil / 100)
```

**Beispiel:** KFZ 30.000 € netto, ND 6 Jahre, 30 % Privatanteil  
→ Volle AfA/Jahr: 5.000 € → Steuerlich abziehbar: 5.000 € × 70 % = **3.500 €**

Der Abschreibungsplan zeigt beide Werte (volle AfA und steuerlicher Anteil) für jedes Jahr.

#### Fahrtenbuch oder 1%-Regelung?

Das Feld „Privatanteil %" gilt für beide Methoden – der Unterschied liegt darin, wann und wie du den Prozentsatz ermittelst:

| Methode | Privatanteil ermitteln |
|---------|------------------------|
| **1%-Regelung** | Entfällt – der private Nutzungswert wird pauschal mit 1 % des Bruttolistenpreises/Monat angesetzt (eigene Berechnung, nicht über dieses Feld) |
| **Fahrtenbuch** | Am Jahresende: private km ÷ Gesamt-km = Privatanteil %; diesen Wert hier eintragen |

> **Fahrtenbuch:** Das Feld bleibt während des Jahres leer (0 %) – erst nach Abschluss des Fahrtenbuchs am Jahresende trägst du den tatsächlich ermittelten Prozentsatz ein und aktualisierst den Eintrag. Der Abschreibungsplan berechnet sich dann mit dem korrekten Betrag für die Steuererklärung.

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

## Jahresauswahl und Gesamt-AfA

Über die **Jahresauswahl** oben rechts wechselst du das Auswertungsjahr. Die App zeigt:

- **Gesamt-AfA [Jahr]** – Summe aller aktiven Güter → direkt in **EÜR Zeile 36** eintragen
- Liste aller Güter mit ihrer AfA für dieses Jahr

> **Hinweis:** Nicht mehr aktive Güter (verkauft, deaktiviert) werden bei der Gesamt-AfA nicht berücksichtigt. Güter ohne Abschreibung im gewählten Jahr (vor Anschaffung oder vollständig abgeschrieben) erscheinen mit 0 €.

---

## PDF-Export

**„📄 Anlage AVEUR [Jahr]"** erzeugt ein druckfertiges A4-Querformat-Dokument:

| Abschnitt | Inhalt |
|-----------|--------|
| **Header** | Firmenname, Wirtschaftsjahr |
| **KFZ** | Tabelle aller KFZ-Güter mit Kennzeichen, Kaufdatum, Kaufpreis, ND, AfA-voll, Privatanteil, AfA-steuerl., Restbuchwert |
| **EDV** | Tabelle aller EDV-Güter |
| **Sonstiges** | Tabelle aller sonstigen Güter |
| **Gesamt-AfA** | Summenzeile (= EÜR Zeile 36) mit Hinweis |

Das Dokument eignet sich zum Ausdrucken, als Beilage für den Steuerberater und zur Archivierung.

---

## Typische Nutzungsdauern

Die AfA-Tabellen des BMF geben für häufige Wirtschaftsgüter folgende Nutzungsdauern vor:

| Wirtschaftsgut | ND | Hinweis |
|----------------|----|---------|
| PC, Laptop, Tablet | 3 Jahre | BMF-Schreiben 26.02.2021: Wahlrecht auf 1 Jahr möglich (Sofortabschreibung) |
| Drucker, Scanner | 3 Jahre | |
| Smartphone (betrieblich) | 3 Jahre | |
| PKW / Kombi | 6 Jahre | |
| Lieferwagen | 9 Jahre | |
| Büromöbel (Schreibtisch, Stuhl) | 13 Jahre | |
| Regale (Holz) | 13 Jahre | |
| Maschinen (allgemein) | 10–15 Jahre | je nach AfA-Tabelle |

> **EDV-Sofortabschreibung (BMF 2021):** PCs, Laptops und Peripheriegeräte können im Jahr der Anschaffung vollständig als Betriebsausgabe abgezogen werden (Nutzungsdauer 1 Jahr, § 7 Abs. 1 EStG). In diesem Fall nutze die Kategorie **„EDV / Software (Sofortabschreibung)"** direkt im Journal – kein Eintrag im Anlagenverzeichnis nötig.

---

## Workflow

1. **Auswertung → Anlage AVEUR** öffnen
2. Wirtschaftsgüter anlegen (Kaufdatum, Preis, Nutzungsdauer)
3. Jahresauswahl auf das Steuerjahr einstellen → **Gesamt-AfA** ablesen
4. **PDF erstellen** → ausdrucken / archivieren
5. Gesamt-AfA in **ELSTER → Anlage EÜR → Zeile 36** eintragen

> **Hinweis:** Dieses Dokument ist eine Anzeigehilfe. RechnungsFee übernimmt keine Haftung für die steuerliche Richtigkeit – im Zweifel Steuerberater konsultieren.
