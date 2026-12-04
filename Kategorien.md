# Kategorien

Kategorien bestimmen die **steuerliche Zuordnung** jeder Buchung im Journal. Sie steuern, in welche EÜR-Zeile ein Betrag fließt, welches SKR-Konto verwendet wird und – bei aktiviertem EKS-Modus – in welches Feld der Anlage EKS.

Erreichbar über **Stammdaten → Kategorien**.

---

## Übersicht

Kategorien sind in fünf Gruppen unterteilt:

| Gruppe | Farbe | Verwendung |
|--------|-------|------------|
| **Erlöse** | grün | Betriebseinnahmen |
| **Aufwand** | rot | Betriebsausgaben |
| **Anlage** | blau | Anlagevermögen (Kauf von Wirtschaftsgütern) |
| **Privat** | grau | Privatentnahmen und Privateinlagen |
| **Neutral** | gelb | Durchlaufende Posten – bei Einnahme und Ausgabe wählbar, zählt weder in der EÜR noch in der Umsatzsteuer-Voranmeldung |

### Durchlaufende Posten

Für Geld, das nur durch deine Kasse läuft und weder Einnahme noch Ausgabe ist, gibt es die Kategorie **Durchlaufende Posten** (SKR03 1590, SKR04 1370).

Beispiel: Ein Kunde hat dieselbe Rechnung zweimal bezahlt und du überweist den doppelten Betrag zurück.

1. Ist der doppelte Eingang schon auf einer Erlös-Kategorie gebucht, stornierst du diese Buchung im Journal.
2. Den doppelten Eingang buchst du als **Einnahme** auf „Durchlaufende Posten“.
3. Die Rückzahlung buchst du als **Ausgabe** auf „Durchlaufende Posten“.

Beide Buchungen gleichen sich aus. Umsatzsteuer wird dabei nicht berechnet, und auf dem Dashboard zählen sie nicht als Einnahme oder Ausgabe.

### Geldtransit (Umbuchung zwischen eigenen Konten)

Seit v0.7.15 gibt es die Kategorie **Geldtransit** (SKR03 1360, SKR04 1460), ebenfalls Kontenart Neutral. Sie ist für Geld, das zwischen deinen eigenen Konten wandert:

- vom Geschäftskonto aufs Rücklagenkonto
- vom Bankkonto zu PayPal oder zurück
- Abhebung vom Bankkonto in die Kasse, Einzahlung aus der Kasse aufs Konto

Beide Seiten werden auf „Geldtransit“ gebucht: die Abbuchung als **Ausgabe** auf dem einen Konto, der Eingang als **Einnahme** auf dem anderen. Im DATEV-Export gleicht sich das Konto Geldtransit dann aus, und beide Konten passen zum Kontoauszug. Im Bank-Import geht das mit einem Klick über **„Umbuchung“**, siehe [Bank-Import](Bank-Import#umbuchung-zwischen-eigenen-konten). Eine Abhebung in die Kasse kannst du auch im Journal buchen: Bar, Einnahme, Kategorie Geldtransit.

---

## Kategorie aktivieren / deaktivieren

Nicht benötigte Kategorien lassen sich ausblenden, damit das Buchungsformular übersichtlich bleibt.

- **Auge-Symbol** in der Zeile klicken → Kategorie wird ausgeblendet
- Ausgeblendete Kategorien erscheinen grau und tauchen im Journal-Buchungsformular nicht mehr auf
- **Wieder einblenden:** Schalter erneut klicken

> Ausgeblendete Kategorien bleiben erhalten – bestehende Buchungen und EÜR-Auswertungen sind nicht betroffen.

---

## Bearbeitungsmodus

Über **„Bearbeiten"** (oben rechts) wird der Bearbeitungsmodus aktiviert. Im Bearbeitungsmodus lassen sich direkt in der Tabelle bearbeiten – auch bei Systemkategorien:

| Feld | Wie |
|------|-----|
| **SKR03/04-Konto** | Kleines Eingabefeld direkt in der Spalte; geänderte Werte erscheinen orange; ↩ setzt auf Standardwert zurück |
| **EÜR-Zeile** | Auswahlliste in der Spalte; „—“ = kein EÜR-Eintrag |
| **Verwendungsbeispiele** | 💬-Button am Anfang der Zeile öffnet einen Texteditor darunter |
| **Aufteilen** (ab v0.7.16) | im selben Bereich unter dem 💬, nur bei Ausgaben- und Anlagekategorien, siehe unten |

Was gesperrt bleibt: Name, Kontenart, USt-Satz, Vorsteuer % – diese Felder sind strukturell und nur bei eigenen Kategorien über den „Bearbeiten"-Button änderbar.

> SKR-Kontonummern werden bei jeder neuen Buchung als Snapshot im Journal gespeichert – bestehende Buchungen bleiben unverändert.

---

## Neue Kategorie anlegen

Für Ausgaben oder Einnahmen ohne passende Standardkategorie kann eine eigene angelegt werden.

**„+ Neue Kategorie"** klicken und ausfüllen:

| Feld | Pflicht | Hinweis |
|------|---------|---------|
| Bezeichnung | ✓ | Erscheint im Buchungsformular |
| Kontenart | ✓ | Erlös / Aufwand / Anlage / Privat / Neutral |
| USt-Satz Standard | – | Wird im Journal-Formular vorgeschlagen |
| SKR03-Konto | – | DATEV-Kontonummer SKR03 |
| SKR04-Konto | – | DATEV-Kontonummer SKR04 |
| EÜR-Zeile | – | Auswahl aus den Zeilen, die RechnungsFee auswertet, nummeriert nach Anlage EÜR 2025 („keine“ = nicht ausgewertet) |
| EKS-Feld | – | Nur sichtbar wenn EKS-Modus aktiv (z. B. `B13`) |
| Vorsteuer % | – | Abzugsfähiger Anteil der Vorsteuer (Standard: 100 %) |
| Steuerfrei nach § 3 EStG | – | Nur bei Erlös-Kategorien: „§ 3 Nr. 26“ (Übungsleiter) oder „§ 3 Nr. 26a“ (Ehrenamt) – siehe unten |
| Verwendungsbeispiele | – | Freitext-Hinweis im Buchungsformular |

---

## Steuerfreie Einnahmen nach § 3 Nr. 26 / 26a EStG

Einnahmen aus einer nebenberuflichen Tätigkeit als Übungsleiter, Ausbilder, Betreuer o. ä. (§ 3 Nr. 26 EStG) bzw. aus einer anderen ehrenamtlichen Tätigkeit (§ 3 Nr. 26a EStG) sind bis zu einem Freibetrag steuerfrei:

| | bis 2025 | ab 2026 |
|---|---|---|
| Übungsleiterfreibetrag (§ 3 Nr. 26) | 3.000 € | 3.300 € |
| Ehrenamtspauschale (§ 3 Nr. 26a) | 840 € | 960 € |

So bildest du das ab:

1. Eigene **Erlös-Kategorie** anlegen (z. B. „Übungsleiter Sportverein“) und unter **„Steuerfrei nach § 3 EStG“** die passende Nummer wählen
2. Die Einnahmen auf diese Kategorie buchen – im Journal oder als [Kategorie je Position](Rechnungen#kategorie-je-position) auf einer Rechnung

Was dann passiert:

- In der **EÜR** bleiben die Einnahmen ganz normal Betriebseinnahmen. Bis zum Freibetrag zieht RechnungsFee sie in der **Gewinnermittlung** wieder ab (Anlage EÜR 2025 Zeile 78, 2026 Zeile 79) – der Gewinn ist entsprechend niedriger.
- Die **Anlage S** zeigt die Einnahmen getrennt in **Zeile 57** (Tätigkeit, Gesamtbetrag Kz 191, davon steuerfrei Kz 192); weitere Tätigkeiten zusammengefasst in Zeile 58.

> **Hinweis:** Der Freibetrag gilt je Person und Jahr für alle begünstigten Tätigkeiten zusammen. Nutzt du ihn schon anderweitig (z. B. als Arbeitnehmer im Verein), passe den Betrag in ELSTER an. Betriebsausgaben, die mit den steuerfreien Einnahmen zusammenhängen, sind nur abziehbar, soweit sie den Freibetrag übersteigen – das berücksichtigt RechnungsFee nicht automatisch.

---

## Aufteilung voreinstellen (ab v0.7.16)

Für Kategorien, die regelmäßig nur teilweise abziehbar sind, kannst du eine Aufteilung hinterlegen. Beispiele:

- **Bewirtungskosten:** 30 % auf „Bewirtungskosten (nicht abzugsfähig)“
- **Telefon & Internet:** 20 % auf „Privatentnahme“ (Kategorie leer lassen)

„Bewirtungskosten“ ist ab Werk auf 30 % „Bewirtungskosten (nicht abzugsfähig)“ eingestellt. Bestehende Installationen bekommen das mit v0.7.16, sofern dort noch keine eigene Voreinstellung steht.

Im Bearbeitungsmodus öffnest du bei der Kategorie das 💬 und trägst unter **Aufteilen** Prozentsatz und Kategorie ein, dann „Speichern“. Das geht auch bei den mitgelieferten Kategorien. In der Spalte Vorsteuer steht danach „30 % aufgeteilt“.

Wählst du die Kategorie in einer Eingangsrechnung oder im Journal, ist die Aufteilung schon ausgefüllt und lässt sich dort für den einzelnen Beleg ändern. Eine direkt gebuchte Buchungsvorlage mit dieser Kategorie teilt ebenfalls so auf (seit v0.7.17). Wie gebucht wird, steht unter [Rechnungen → Ausgaben aufteilen](Rechnungen#ausgaben-aufteilen-ab-v0716). Prozent auf 0 setzen entfernt die Voreinstellung.

Wird eine eigene Kategorie gelöscht, die als Ziel einer Voreinstellung eingetragen ist, entfällt diese Voreinstellung mit. Ist sie Ziel einer Aufteilung auf einer Rechnung, lässt sie sich nicht löschen.

---

## Kategorie löschen

Eigene Kategorien können gelöscht werden, solange **keine Buchungen** mit dieser Kategorie vorhanden sind.

Standard-Kategorien (von RechnungsFee mitgeliefert) können nicht gelöscht, nur deaktiviert werden.

---

## Kategorien als PDF exportieren

**„Als PDF herunterladen"** erstellt eine druckbare Übersicht aller aktiven Kategorien mit Kontonummern und EÜR-Zeilen – nützlich als Referenz für Steuerberatung oder DATEV-Abstimmung.

---

## Kontonummer in Buchungsformularen anzeigen

Wer die SKR03- oder SKR04-Kontonummer direkt beim Buchen sehen möchte, kann das unter **Einstellungen → Unternehmen → Rechnungen → Buchungsanzeige** aktivieren.

Die Kategorie erscheint dann mit Kontonummer in Klammern:  
`Büromaterial [4930]` (SKR03) oder `Büromaterial [6815]` (SKR04)

Diese Einstellung gilt im Journal-Buchungsformular, in Zahlungsdialogen und im Rechnungsformular (Eingangsrechnungs-Positionen). Die Einstellung ist nur lokal gespeichert und beeinflusst keine Buchungsdaten.

→ Einrichten unter [Unternehmen einrichten → Buchungsanzeige](Unternehmen-einrichten#buchungsanzeige)

---

## Zusammenspiel mit EÜR und EKS

- **EÜR-Zeile:** Buchungen fließen automatisch in die angegebene Zeile der Anlage EÜR 2025. Für spätere Jahre rechnet die Auswertung selbst auf den jeweiligen Vordruck um (2026: Ausgaben ab Zeile 29 eine Zeile weiter). Zur Auswahl stehen nur Zeilen, die RechnungsFee auswertet, damit kein Betrag aus der Summe fällt.
- **EKS-Feld:** Bei aktiviertem EKS-Modus (Einkommenserklärung für Selbstständige) wird die Buchung dem entsprechenden Abschnitt der Anlage EKS zugeordnet
- Kategorien ohne EÜR-Zeile erscheinen in keiner Auswertungszeile – prüfe beim Anlegen ob eine Zeile vergeben werden sollte
