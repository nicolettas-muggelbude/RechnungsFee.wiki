# Buchungsvorlagen (Wiederkehrende Buchungen)

Buchungsvorlagen automatisieren die Erfassung von regelmäßigen Buchungen – sowohl Fixkosten (Ausgaben) als auch wiederkehrende Einnahmen (z. B. Eigenverbrauch). Du legst einmalig eine Vorlage an – RechnungsFee erinnert dich an die Fälligkeit und erstellt den Journal-Eintrag auf Knopfdruck.

> **Aktivierung:** Einstellungen → Unternehmen → *Wiederkehrende Buchungen aktivieren*

---

## Art: Ausgabe oder Einnahme

Jede Vorlage hat eine **Art**, die den Buchungstyp festlegt:

| Art | Einsatz | Beispiele |
|-----|---------|-----------|
| **📤 Ausgabe** | Fixkosten, Eingangsrechnungen | Büromiete, Telefonrechnung, Hosting, Leasing |
| **📥 Einnahme** | Regelmäßige Erlöse, Eigenverbrauch | Eigenverbrauch Telefon (§ 6 Abs. 1 Nr. 4 EStG), Sachentnahmen Waren |

Die Art bestimmt:
- Welche **Kategorienliste** angezeigt wird (Aufwand-Kategorien vs. Erlös-Kategorien)
- Welche **USt-Konten** beim Buchen verwendet werden (Vorsteuer vs. Umsatzsteuer)
- Ob ein **Beleg-Modus** möglich ist (nur bei Ausgaben)

---

## Zwei Modi (nur Ausgaben)

| Modus | Einsatz | Ablauf |
|-------|---------|--------|
| **⚡ Dauerauftrag/SEPA** | Fester Betrag, kein Beleg nötig (Miete, Leasing, Versicherung) | Ein Klick → Journal-Eintrag wird sofort erstellt |
| **📄 Warte auf Beleg** | Betrag variiert oder Beleg-Pflicht (Telefonrechnung, Hosting) | PDF hochladen → OCR füllt Formular aus → Eingangsrechnung speichern |

> **Einnahmen** werden immer direkt gebucht – der Beleg-Modus steht dort nicht zur Verfügung.

---

## Vorlage anlegen

1. **Buchhaltung → Buchungsvorlagen → + Neue Vorlage**
2. Felder ausfüllen:

| Feld | Hinweis |
|------|---------|
| Bezeichnung | Freitext, z. B. „Büromiete", „Eigenverbrauch Telefon" |
| **Art** | 📤 Ausgabe oder 📥 Einnahme – bestimmt Kategorienliste und USt-Buchung |
| Modus | Direkt oder Warte auf Beleg (nur bei Ausgaben) |
| Intervall | Monatlich / Quartalsweise / Jährlich |
| Nächste Fälligkeit | Datum der nächsten Ausführung |
| Lieferant | Optional – nur bei Ausgaben; landet in der Buchung (Dauerauftrag) bzw. im Eingangsrechnungsformular (Beleg-Modus) |
| Kunde | Optional – nur bei Einnahmen (z. B. Auftraggeber eines Honorarvertrags); landet in der Buchung |
| Brutto-Betrag | Fixer Betrag, oder **0** für variablen Betrag |
| USt-Satz | 0 % / 7 % / 19 % |
| Kategorie | Aufwand-Kategorie (Ausgabe) oder Erlös-Kategorie (Einnahme) |
| Zahlungsart | Bank, Bar, Karte oder PayPal (nur Dauerauftrag-Modus) – bestehende Vorlagen stehen auf Bank |
| Konto | Welches Konto belastet bzw. gutgeschrieben wird (optional) – passend zur Zahlungsart: bei PayPal die Zahlungsdienstleister-Konten, bei Bar entfällt das Feld. Das Konto wird in die Buchung übernommen und bestimmt im DATEV-Export das Gegenkonto |
| Notizen | Vertragsnummer, Kostenstelle o. ä. |

3. **Vorlage erstellen**

> **Tipp – variabler Betrag:** Betrag auf **0** lassen wenn die Rechnungssumme jeden Monat anders ist (z. B. Telefonrechnung). RechnungsFee zeigt dann „variabel" an und der OCR-Import füllt den Betrag aus dem PDF aus.

---

## Fälligkeits-Badge

Ist das **Nächste Fälligkeitsdatum** heute oder überschritten, zeigt RechnungsFee:

- Einen **orangefarbenen Punkt** neben „Buchungsvorlagen" in der Seitenleiste
- Einen **orangen Punkt** auf dem Menüpunkt „Buchhaltung"
- Ein **„Fällig"-Badge** auf der Karte in der Übersicht

Die Zähler werden alle 5 Minuten aktualisiert.

---

## Modus: Dauerauftrag / SEPA

Für Ausgaben mit festem Betrag, bei denen die Bank autonom bucht (Dauerauftrag, SEPA-Lastschrift) – und für alle Einnahmen-Vorlagen.

1. Vorlage öffnen → Detailpanel rechts
2. **📒 Jetzt buchen** klicken (oder direkt auf den Button in der Karte)
3. Bestätigen → Journal-Eintrag wird erstellt, Datum rückt automatisch um ein Intervall vor

Der Eintrag erscheint sofort im Journal mit der Bezeichnung der Vorlage, dem Fälligkeitsdatum als Buchungsdatum sowie Zahlungsart, Konto und – je nach Art – Kunde oder Lieferant aus der Vorlage.

**Beleg beim Buchen:** Im Bestätigungsdialog kannst du einen Beleg (z. B. die Monatsabrechnung) anhängen. Ist an der Vorlage ein [Vertragsdokument](#vertragsdokument-hinterlegen) hinterlegt und du lädst keinen eigenen Beleg hoch, wird der Vertrag automatisch an die Buchung gehängt – als eigene Kopie, sodass jede Buchung ihren Beleg behält, auch wenn du den Vertrag der Vorlage später austauschst. Eine Buchung trägt derzeit einen Beleg: Lädst du einen eigenen hoch, wird dieser statt des Vertrags angehängt (der Dialog zeigt an, welcher).

**Bar:** Bei einer Bar-Ausgabe prüft RechnungsFee wie im Journal, ob der Kassenbestand reicht – sonst wird die Buchung abgelehnt.

> **Hinweis:** Die Buchung gilt als geflossen – im Journal-Eintrag gibt es kein „offen/bezahlt", weil nach dem EÜR-Prinzip (Zufluss-/Abflussprinzip) jeder Eintrag den tatsächlichen Geldfluss darstellt.

---

## Modus: Warte auf Beleg

Für Eingangsrechnungen, die erst eingehen müssen (Telefonrechnung, Hosting, Strom). Nur für **Ausgaben** verfügbar.

### Workflow

1. Vorlage öffnen → Detailpanel rechts
2. **PDF der erhaltenen Rechnung hochladen** (Upload-Fläche im Detailpanel)
3. OCR analysiert die Rechnung – extrahiert Belegnummer, Betrag und Fälligkeit automatisch
4. Das Eingangsrechnungsformular öffnet sich mit allen Feldern vorausgefüllt:
   - Lieferant aus der Vorlage
   - Betrag, Belegnummer, Datum aus der OCR-Analyse
5. Prüfen und **Speichern** → die Eingangsrechnung wird angelegt
6. Das nächste Fälligkeitsdatum der Vorlage rückt automatisch vor

> **Ohne Beleg:** Klicke auf „Ohne Beleg manuell eingeben →" um das Formular ohne OCR-Analyse zu öffnen. Lieferant und – falls eingetragen – Betrag werden trotzdem vorausgefüllt.

---

## Einnahmen-Vorlagen

### Typische Anwendungsfälle

**Eigenverbrauch betriebliche Telefon-/Internetkosten**  
Wenn du ein betrieblich genutztes Telefon oder Internet auch privat nutzt, muss der private Anteil als Einnahme verbucht werden (Sachentnahme). Kategorie: *Eigenverbrauch von Waren (19 %)* oder *(7 %)*.

**Sachentnahmen Waren**  
Du entnimmst regelmäßig Waren aus deinem Lagerbestand für private Zwecke → Einnahme-Vorlage mit USt-Satz des ursprünglichen Kaufs.

**Sonstige regelmäßige Erlöse**  
Monatliche Mieteinnahmen, Lizenzgebühren o. ä. die du nicht über Rechnungen erfasst.

**Honorare ohne eigene Rechnung**  
Rechnet dein Auftraggeber selbst ab oder regelt der Vertrag Höhe und Termin der Zahlung, legst du eine Einnahme-Vorlage mit **Kunde**, **Zahlungsart** und dem Vertrag als Vertragsdokument an. Wichtig: dieselbe Zahlung dann nicht zusätzlich über den Bank-Import buchen. Erwartet der Auftraggeber eine Rechnung, sind die [Wiederkehrenden Rechnungen](Wiederkehrende-Rechnungen) der richtige Weg.

### USt-Buchung bei Einnahmen

RechnungsFee verwendet beim Direkt-Buchen automatisch die richtigen Umsatzsteuerkonten:

| USt-Satz | SKR03 | SKR04 |
|----------|-------|-------|
| 19 % | 1776 (Umsatzsteuer 19 %) | 3806 |
| 7 % | 1771 (Umsatzsteuer 7 %) | 3801 |
| 0 % | – | – |

Kein Vorsteuerabzug – Einnahmen-Buchungen haben keinen Vorsteueranteil.

---

## Vertragsdokument hinterlegen

Du kannst einen Vertrag (PDF oder Bild) direkt an der Vorlage speichern:

1. Detailpanel → Abschnitt **Vertragsdokument**
2. **📎 Vertrag hochladen** → PDF/JPG/PNG auswählen
3. Das Dokument erscheint als Badge auf der Karte in der Übersicht

Das Vertragsdokument ist vom monatlichen Beleg (Rechnung) getrennt. Es bleibt dauerhaft gespeichert und lässt sich jederzeit ersetzen oder entfernen. Beim Direkt-Buchen wird es automatisch als Kopie an die Buchung gehängt, sofern du keinen eigenen Beleg hochlädst (siehe [Dauerauftrag / SEPA](#modus-dauerauftrag--sepa)).

---

## Vorlage bearbeiten, pausieren oder löschen

| Aktion | Wo | Wirkung |
|--------|-----|---------|
| **Bearbeiten** | Detailpanel → ✏️ Bearbeiten | Alle Felder änderbar |
| **Pausieren** | Bearbeiten → „Vorlage aktiv" deaktivieren | Badge und Fälligkeitshinweis verschwinden |
| **Löschen** | Detailpanel → Löschen (nur sichtbar wenn noch keine Buchungen) | Vorlage wird vollständig entfernt |

> Vorlagen mit bereits erstellten Buchungen können nicht gelöscht werden – sie lassen sich nur pausieren.

---

## Filter & Suche

Die Übersicht bietet:

- **Suchfeld** – filtert nach Bezeichnung oder Lieferantenname
- **Aktiv/Inaktiv-Filter** – standardmäßig nur aktive Vorlagen
- **Modus-Filter** – nur Dauerauftrag oder nur Beleg

---

## Häufige Fragen

**Rückt das Datum automatisch vor?**  
Ja – beim Direkt-Buchen sofort. Beim Beleg-Modus nach dem Speichern der Eingangsrechnung.

**Was passiert wenn ich zu spät buche?**  
Das Datum rückt trotzdem korrekt vor. Wenn du z. B. am 15. eine Vorlage buchst die zum 1. fällig war, ist das nächste Datum der 1. des Folgemonats – nicht der 15.

**Kann ich denselben Lieferanten für mehrere Vorlagen verwenden?**  
Ja, beliebig viele Vorlagen pro Lieferant.

**Wirkt sich das auf die EÜR aus?**  
Direkt gebuchte Einträge (Ausgabe wie Einnahme) erscheinen sofort im Journal und fließen in die EÜR ein. Beleg-Modus-Einträge sind Eingangsrechnungen – sie erscheinen in der EÜR wenn die Zahlung erfasst wird.

**Warum steht bei Einnahme kein Beleg-Modus zur Auswahl?**  
Der Beleg-Modus erstellt eine Eingangsrechnung (Lieferantenrechnung). Das ergibt nur bei Ausgaben Sinn. Wiederkehrende Einnahmen werden immer direkt als Journal-Eintrag gebucht.

**Eigenverbrauch – welche Kategorie wählen?**  
- *Eigenverbrauch von Waren (19 %)* – für Entnahmen aus dem Warenlager mit 19 % USt
- *Eigenverbrauch von Waren (7 %)* – für Entnahmen mit 7 % USt (Lebensmittel etc.)
- *Sonstige Einnahmen* – für sonstige private Entnahmen ohne Warenbezug

Der USt-Satz richtet sich nach dem Satz, mit dem die Ware ursprünglich eingekauft wurde.
