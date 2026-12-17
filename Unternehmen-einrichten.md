# Unternehmen einrichten

Erreichbar über **Einstellungen → Unternehmen** in der Seitenleiste.

> **Speichern pro Tab:** Jeder Tab prüft beim Speichern nur seine eigenen Pflichtfelder – „Firma" z. B. Anschrift und IBAN, „Steuer & Recht" Steuernummer bzw. USt-IdNr. Eine Einstellung unter „Funktionen" lässt sich also auch speichern, wenn im Tab „Firma" noch etwas unvollständig ist. Ausnahme: Hast du in einem anderen Tab etwas geändert, aber noch nicht gespeichert, wird dieser mitgeprüft; die Meldung nennt dann Tab und Feld (z. B. „Tab „Firma" – IBAN: Zu wenig Zeichen").

---

## Stammdaten

| Feld | Hinweis |
|------|---------|
| Firmenname / Vor- und Nachname | Erscheint auf Rechnungen und im Briefkopf |
| Adresse | Straße, PLZ, Ort |
| Steuernummer | Format je Finanzamt (z. B. `12/345/67890`) |
| USt-ID | Nur wenn vorhanden (z. B. `DE123456789`) |
| E-Mail, Telefon | Optional, erscheint im Rechnungs-Footer |
| Berufsbezeichnung | Optional (z. B. „Grafikdesignerin") – erscheint auf Rechnungen; für Anlage S Z. 4 relevant |
| Bezeichnung des Gewerbes | Nur bei Tätigkeitsart **Gewerblich** oder **Gemischt** – z. B. „Tischlerei", „Buchhandlung"; wird in **Anlage G Z. 4** übernommen |

---

## §19 UStG – Kleinunternehmer

Checkbox **„Kleinunternehmer §19 UStG"** aktivieren wenn der Jahresumsatz unter dem Freibetrag liegt.

Effekt:
- Das Steuersatz-Feld auf dem eigenen Verkauf wird komplett ausgeblendet, intern wird mit 0% gerechnet
- Auf Rechnungen erscheint der gesetzliche Hinweis „Gemäß §19 UStG wird keine Umsatzsteuer berechnet"
- Keine USt-Zeilen in der Summenberechnung
- Ausnahme: der Einkaufspreis bei Artikel/Fremdleistung in den [Artikel-Stammdaten](Stammdaten#kleinunternehmer-19-ustg) – dort bleibt ein echtes Steuersatz-Feld für den Lieferanten-Satz sichtbar, da der Lieferant unabhängig vom eigenen §19-Status normal USt berechnet

### Umsatzgrenzen und Dashboard-Warnung

Seit 2025 gilt (§ 19 UStG): Umsatz im **Vorjahr höchstens 25.000 €** und im **laufenden Jahr höchstens 100.000 €**. Im **Gründungsjahr** gilt **25.000 €** – ohne Hochrechnung auf ein volles Jahr. Wer die Grenze im laufenden Jahr überschreitet, ist ab dem Umsatz, mit dem sie überschritten wird, regelbesteuert.

RechnungsFee warnt im Dashboard ab 80 % der Grenze und deutlich, wenn das Vorjahr über 25.000 € lag. Gezählt wird der Umsatz nach Zahlungseingang aus allen Buchungen – auch Einnahmen direkt im Journal –, ohne Mahngebühren, Zuschüsse, steuerfreie Leistungen nach § 4 und Verkäufe von Anlagevermögen.

Dafür gibt es unter **Steuer & Recht**:
- **Beginn der Tätigkeit** – daran erkennt RechnungsFee das Gründungsjahr
- **Umsatz vor RechnungsFee** (nur bei Kleinunternehmern) – wer mitten im Jahr umsteigt, trägt das Startjahr mit RechnungsFee, den Umsatz des Vorjahres und den Umsatz im Startjahr vor dem Umstieg ein. Diese Beträge zählen nur für die Warnung, nicht für die EÜR.

## Steuerfreie Umsätze nach § 4 UStG

Für Heilberufe (§ 4 Nr. 14) oder Unterricht (§ 4 Nr. 21) unter **Steuer & Recht** den Grund wählen – neue Rechnungen werden dann als steuerfrei vorbelegt. Details: [Rechnungen → Steuerfreie Leistungen](Rechnungen#steuerfreie-leistungen-nach--4-ustg-heilberufe-unterricht).

---

## GuV-Auswertung (§ 141 AO Buchführungspflicht)

Tab **Steuer & Recht** → Checkbox **„GuV-Auswertung aktivieren"**.

Einzelgewerbetreibende sind nach § 141 AO zur doppelten Buchführung (GuV) verpflichtet, sobald sie folgende Grenzen überschreiten:

| Grenze | Schwellenwert |
|--------|---------------|
| Netto-Jahresumsatz | > 800.000 € |
| Jahresgewinn (EÜR) | > 80.000 € |

RechnungsFee prüft diese Werte automatisch und aktiviert die GuV-Auswertung selbsttätig, wenn die Grenzen überschritten sind (nur bei Tätigkeitsart **Gewerblich** oder **Gemischt**). Im Dashboard erscheint ab 80 % der Grenzwerte eine Fortschrittsbalken-Warnung.

> **Freiberufler** sind von § 141 AO ausgenommen – die Checkbox ist dennoch manuell setzbar, falls du die GuV-Ansicht nutzen möchtest.

→ Mehr zur Berechnung und den angezeigten Positionen: [Auswertungen → GuV](Auswertungen-und-Export#guv--gewinn--und-verlustrechnung)

---

## Abweichendes Wirtschaftsjahr

Tab **Steuer & Recht** → Checkbox **„Abweichendes Wirtschaftsjahr"**.

Für die meisten Betriebe unnötig – standardmäßig aus, ohne Aktivierung rechnet RechnungsFee wie gewohnt mit dem Kalenderjahr (01.01.–31.12.). Relevant nur, wenn dein Wirtschaftsjahr nicht dem Kalenderjahr entspricht, z. B. bei landwirtschaftlichen Betrieben (§4a Abs. 1 Nr. 1 EStG: 01.07.–30.06.).

Aktiviert erscheint ein Auswahlfeld **„Beginn Wirtschaftsjahr"** (Monat). Danach rechnen EÜR, Anlage S, Anlage G und die GuV über den verschobenen Zeitraum statt über das Kalenderjahr, und die Jahresauswahl zeigt dort „2025/2026" statt nur „2025".

> **Jahres-USt bleibt Kalenderjahr:** §18 UStG kennt kein abweichendes Wirtschaftsjahr – die Umsatzsteuererklärung läuft immer nach Kalenderjahr, unabhängig von dieser Einstellung.

> **Bekannte Einschränkung:** Die AfA-Zuordnung im Anlagenverzeichnis (Anlage AVEÜR) ist weiterhin kalenderjahrbasiert. Die Gesamtabschreibung über die Nutzungsdauer eines Wirtschaftsguts ist davon nicht betroffen, nur die Zuordnung zu „Jahr X" kann bei abweichendem Wirtschaftsjahr um einige Monate danebenliegen.

> **Wieder deaktivieren:** Die Einstellung lässt sich jederzeit zurücknehmen (z. B. bei einem tatsächlichen Wechsel des Wirtschaftsjahres nach §4a EStG) – RechnungsFee fragt vorher aber ausdrücklich nach, weil die Auswertungen den Zeitraum live berechnen statt ihn dauerhaft zu speichern. Nach dem Deaktivieren rechnen EÜR, Anlage S, Anlage G und GuV für **jede** Jahreszahl wieder mit dem Kalenderjahr – auch rückwirkend für Jahre, die du unter dem abweichenden Wirtschaftsjahr bereits angesehen oder als PDF exportiert hattest. Bereits erzeugte PDF-Dateien selbst bleiben davon unberührt, nur ein erneuter Aufruf derselben Jahreszahl in der App zeigt danach andere Werte.

→ Mehr zur Jahresauswahl in den Auswertungen: [Auswertungen → EÜR](Auswertungen-und-Export#eür-einnahmen-überschuss-rechnung)

---

## Bankverbindung & Giro-Code

| Feld | Hinweis |
|------|---------|
| IBAN | Pflicht für Zahlungshinweis auf der Rechnung. Wird beim Speichern geprüft: deutsche IBAN genau 22 Zeichen, bei allen Ländern zusätzlich die Prüfziffer |
| BIC | Optional, empfohlen für internationale Überweisungen |
| Bank | Name der Bank (erscheint auf Rechnung) |
| **Giro-Code aktiv** | QR-Code auf Ausgangsrechnungen einblenden |

Mit aktivem Giro-Code erscheint auf offenen Ausgangsrechnungen ein EPC-QR-Code (GiroCode). Wenn Skonto gesetzt ist, werden automatisch **zwei QR-Codes** nebeneinander gedruckt – links der Skonto-Betrag mit Frist, rechts der Vollbetrag.

### Empfängername im QR-Code (Kontoinhaber)

Als Empfänger steht im QR-Code dein **Firmenname**, ohne Firmenname dein Vor- und Nachname. Seit Oktober 2025 prüfen Banken vor jeder Überweisung, ob der Empfängername zum Konto passt (Empfängerüberprüfung). Läuft dein Konto auf einen anderen Namen, zum Beispiel als Einzelunternehmer auf deinen eigenen Namen statt auf den Firmennamen, bekommt dein Kunde sonst eine Warnung.

Dann trage den Namen so ein, wie er bei der Bank hinterlegt ist:

> Einstellungen → Konten → Konto mit deiner Rechnungs-IBAN bearbeiten → Feld **Kontoinhaber (optional)**

RechnungsFee nimmt den Kontoinhaber des Kontos, dessen IBAN hier in den Stammdaten steht. Er erscheint:
- als Empfänger im QR-Code von Rechnungen und Mahnungen,
- in der Vorlage „Sandra grün“ in der Zeile „Empfänger“ im Zahlungsblock,
- in der E-Rechnung (ZUGFeRD/XRechnung) als Kontoinhaber,
- in der Fußzeile als „Kontoinhaber: …“, wenn er vom Firmennamen abweicht.

Leer lassen bedeutet: alles wie bisher. Bereits finalisierte Rechnungen behalten ihren QR-Code (GoBD), der neue Name gilt ab der nächsten finalisierten Rechnung.

**Bankname und BIC automatisch ermitteln:** Button neben dem IBAN-Feld fragt openiban.com (Fremdanbieter) ab und füllt Bank und BIC aus der eingegebenen IBAN. Schlägt die Abfrage fehl (z. B. keine Internetverbindung), bleiben beide Felder zur manuellen Eingabe offen.

---

## Standard-Zahlungsziel & Skonto

| Feld | Bedeutung |
|------|-----------|
| Standard-Zahlungsziel | Tage bis Fälligkeit (Vorgabe für neue Rechnungen, z. B. `14`) |
| Standard-Skonto % | Rabatt bei frühzeitiger Zahlung, z. B. `2` für 2% |
| Standard-Skonto-Frist | Tage ab Rechnungsdatum, innerhalb derer Skonto gilt, z. B. `7` |

Diese Werte werden als Vorschlag in neue Rechnungen übernommen. Pro Kunde und pro Rechnung überschreibbar (→ [Stammdaten: Kunden](Stammdaten) / [Rechnungen](Rechnungen)).

---

## Zahlungshinweis

**Einstellungen → Unternehmen → Tab „Funktionen" → Rechnungs-PDF**

Mit **„Zahlungshinweis anzeigen"** erscheint auf offenen Ausgangsrechnungen unter dem Rechnungsbetrag ein Satz mit Betrag, Fälligkeit und Bankverbindung. Voraussetzung ist eine hinterlegte IBAN. Ist die Option aus, erscheint gar kein Zahlungshinweis.

### Eigener Zahlungshinweis

Im Feld **„Eigener Zahlungshinweis (optional)"** (unter Zahlungsziel und Skonto) kannst du den Satz selbst formulieren. Diese Platzhalter werden beim Erstellen der Rechnung durch die echten Werte ersetzt:

| Platzhalter | Wird ersetzt durch |
|-------------|--------------------|
| `{rechnungsnummer}` | Rechnungsnummer |
| `{betrag}` | Rechnungsbetrag (brutto), z. B. `1.280,00 €` |
| `{faellig_am}` | Fälligkeitsdatum (ohne Fälligkeit: „sofort") |
| `{iban}` | deine IBAN |
| `{bic}` | deine BIC |
| `{kunde}` | Name des Kunden (Firma, sonst Vor- und Nachname) |
| `{firmenname}` | dein Firmenname (sonst Vor- und Nachname) |

Beispiel:

```
Bitte begleiche den Betrag von {betrag} bis spätestens {faellig_am} unter Angabe von {rechnungsnummer}.
```

- **Feld leer = Standardsatz.** Der Standardsatz steht grau im leeren Feld und wird gedruckt, solange du nichts einträgst:
  `Bitte überweisen Sie {betrag} bis {faellig_am} unter Angabe der Rechnungsnummer {rechnungsnummer} auf IBAN {iban} · BIC {bic}.`
- **„Standardsatz als Vorlage übernehmen"** kopiert diesen Satz ins Feld, damit du ihn abändern kannst statt von vorn zu tippen.
- **Unbekannte Platzhalter** (z. B. Tippfehler wie `{betrg}`) bleiben unverändert im Text stehen – prüfe deinen Satz am besten einmal in der Vorschau.
- **Keine BIC hinterlegt?** Beim Standardsatz lässt RechnungsFee den BIC-Teil automatisch weg. In deinem eigenen Text musst du `{bic}` dann selbst entfernen.
- **Finalisierte Rechnungen bleiben unverändert.** Der Satz wird beim Finalisieren zusammen mit deinen Absenderdaten eingefroren (GoBD); eine spätere Änderung wirkt nur auf neue Rechnungen.

> **Nur Vorlage 0 (Fließtext).** Die tabellarische Vorlage 1 zeigt Bankdaten und Zahlungsziel als feste Zeilen im Bezahldaten-Block statt als Satz – dort wird der eigene Text nicht verwendet.

---

## Anrede

**Einstellungen → Unternehmen → Tab „Funktionen" → Rechnungs-PDF**, direkt über dem Einleitungstext.

Im Feld **„Anrede (optional)"** legst du fest, mit welchem Satz Rechnungen, Gutschriften, Angebote, Aufträge und Proforma-Rechnungen den Kunden ansprechen. Die Anrede steht zwischen Dokumenttitel und Einleitungstext. Diese Platzhalter werden durch die Daten des Kunden ersetzt:

| Platzhalter | Wird ersetzt durch |
|-------------|--------------------|
| `{vorname}` | Vorname des Kunden |
| `{nachname}` | Nachname des Kunden |
| `{firma}` | Firmenname des Kunden (bei Einmalkunden der eingetragene Name) |
| `{anrede}` | „Herr" oder „Frau" – je nach Anrede im [Kundenstamm](Stammdaten#kunden) |
| `{sehr_geehrte}` | „Sehr geehrter Herr" / „Sehr geehrte Frau"; bei „divers" oder ohne Angabe geschlechtsneutral „Guten Tag" + Vorname |

Beispiele:

| Eingabe | Ergebnis |
|---------|----------|
| *(leer – Standard)* | Hallo Sandra Grün, |
| `{sehr_geehrte} {nachname},` | Sehr geehrte Frau Grün, · bei divers: Guten Tag Sandra Grün, |
| `Hallo {anrede} {nachname},` | Hallo Frau Grün, |
| `Hallo Team {firma},` | Hallo Team Grün GmbH, |

- **Feld leer = Standard** `Hallo {vorname} {nachname},` (grau im Feld). Fehlt beim Kunden der Nachname, wird daraus einfach „Hallo Sandra,".
- **Ersatzanrede:** Fehlt beim Kunden ein Wert, den dein Satz braucht – kein Vor- und Nachname, bei `{anrede}` keine Angabe Herr/Frau, bei `{firma}` kein Firmenname –, wird stattdessen die **Ersatzanrede** gedruckt. Leer = „Hallo,". Sinnvoll für förmliche Sätze z. B. „Sehr geehrte Damen und Herren,". Die Ersatzanrede darf selbst Platzhalter enthalten, z. B.  für Firmenkunden ohne Ansprechpartner; fehlt auch dafür ein Wert, erscheint „Hallo,".
- **Für `{anrede}` und `{sehr_geehrte}`** muss beim Kunden die Anrede (Frau/Herr/divers) hinterlegt sein. Wer `{sehr_geehrte}` nutzt, ist auch ohne diese Angabe abgesichert (neutrale Form).
- **Pro Kunde überschreibbar:** Im Kundenstamm gibt es zusätzlich das Feld **„Eigene Anrede auf Dokumenten"** (z. B. „Liebe Sandra,"). Ist es gefüllt, ersetzt es für diesen Kunden den Satz von hier – mit denselben Platzhaltern.
- **Unbekannte Platzhalter** (Tippfehler wie `{vornahme}`) bleiben unverändert im Text stehen.

> **Vorlage 0 und Vorlage 1:** Die grüne Vorlage 1 zeigt die Anrede immer (ohne eigenen Satz mit dem Standard). Die Standardvorlage 0 zeigt sie **nur**, wenn du hier einen Satz einträgst oder beim Kunden eine eigene Anrede hinterlegt ist – ohne Eintrag bleibt Vorlage 0 wie bisher ohne Anrede.

> **Bereits finalisierte Dokumente:** Der Anrede-Satz wird beim Finalisieren zusammen mit deinen Absenderdaten eingefroren. Dokumente, die vor Einführung dieser Einstellung (v0.7.3) finalisiert wurden, behalten ihre bisherige Anrede „Hallo Vorname,".

---

## PDF-Vorlage

| Vorlage | Design |
|---------|--------|
| Vorlage 0 (Standard) | DIN 5008, grau, klassisches Layout |
| Vorlage 1 | Grün, mit Datum-Spalte, Bezahldaten-Block |

---

## Logo

Bild hochladen (PNG, JPEG, WEBP oder **SVG**, max. 2 MB). Erscheint oben links auf der Rechnung.

> **SVG-Logos** werden beim Hochladen automatisch in ein hochauflösendes PNG (300 DPI) umgewandelt – Gradienten, Transparenz und komplexe Vektorgrafiken werden dabei korrekt dargestellt.

---

## Digitale Unterschrift

Einmal hinterlegen – erscheint dann automatisch auf Ausgangsrechnungen.

**„Unterschrift auf Rechnungen anzeigen"** aktivieren, damit sie auf PDF-Rechnungen unterhalb der Notizen erscheint.

### Unterschrift hinterlegen

Zwei Möglichkeiten:

**✏️ Zeichnen** – direkt im Browser mit Maus, Trackpad oder Touchscreen. Die Zeichenfläche ist groß genug für eine echte Unterschrift.

**📁 Datei hochladen** – JPG, PNG oder WebP hochladen, z.B. eine eingescannte Unterschrift. Klick auf die gestrichelte Zone öffnet den Datei-Dialog, eine Vorschau erscheint sofort.

### Unterschrift sichern

Der **⬇ Speichern**-Button lädt die hinterlegte Unterschrift als `unterschrift.png` herunter. Sinnvoll als Backup – bei einer Neuinstallation auf einem anderen Rechner einfach über den Upload-Tab wieder einspielen.

### Entfernen

**„Entfernen"** löscht die Unterschrift aus der Datenbank. Sie erscheint dann nicht mehr auf neuen Rechnungen.

---

## Lieferscheine aktivieren

Checkbox **„Lieferscheine aktivieren"** einschalten, um den Lieferschein-Workflow freizuschalten.

Effekt nach dem Speichern:
- Tab **„Lieferscheine"** erscheint im Rechnungsbereich
- Nummernkreis `LS-YY####` wird automatisch angelegt
- Beim Erstellen eines Lieferscheins können Lieferadressen aus dem Kundenstamm gewählt werden

> Lieferscheine können jederzeit wieder deaktiviert werden – bestehende Lieferscheine bleiben erhalten.

→ Mehr zur Arbeit mit Lieferscheinen: [Rechnungen → Lieferscheine](Rechnungen#lieferscheine)

---

## Wiederkehrende Rechnungen

Checkbox **„Wiederkehrende Rechnungen aktivieren"** einschalten, um Vorlagen für regelmäßige Leistungen zu verwenden.

Effekt nach dem Speichern:
- Menüpunkt **„Wiederkehrend"** erscheint in der Seitenleiste
- Beim App-Start werden fällige Vorlagen automatisch als Entwurf angelegt

> Vorlagen können jederzeit deaktiviert werden – bestehende Rechnungsentwürfe bleiben erhalten.

→ Mehr zur Einrichtung und Nutzung: [Wiederkehrende Rechnungen](Wiederkehrende-Rechnungen)

---

## Bank CSV-Import

Checkbox **„Bank CSV-Import aktivieren"** einschalten (Tab **Funktionen**), um Kontoauszüge als CSV-Datei zu importieren.

Effekt nach dem Speichern:
- Menüpunkt **„Bank-Import"** erscheint in der Seitenleiste unter Buchhaltung
- Unterstützte Banken: Sparkasse (MT940/CAMT), DKB, ING, Volksbank, Commerzbank, PayPal

→ Mehr zum Import-Workflow: [Bank CSV-Import](Bank-Import)

---

## Kassensystem helloCash (ab v0.7.17, im Aufbau)

Nutzt du die Kasse **helloCash**, kannst du sie unter **Funktionen → Kassensystem** anbinden. Bons, Tagesabschlüsse (Z-Bon) und das Kassenbuch der Ladenkasse bleiben in helloCash, denn dort ist die Kasse mit TSE beim Finanzamt gemeldet. RechnungsFee übernimmt daraus die Tagesumsätze und die Transfers in deine Handkasse.

1. Haken **„helloCash-Kasse anbinden“** setzen.
2. In helloCash unter Kassensystem → Einstellungen → Allgemein → **helloCash API** ein Token erzeugen und in RechnungsFee eintragen. Die Schnittstelle gibt es nur in den Tarifen Premium und Gastro. Ab v0.7.18 nutzt RechnungsFee die neue helloCash-Schnittstelle (API v2). Setz beim Token nur bei diesen Bereichen den Haken **Lesen**: Zahlungsarten, Kassenbuch, Artikel, Dienstleistungen, Kunden, Rechnungen und Berichte (Rechnungen und Berichte braucht das spätere Abholen der Tagesumsätze). Schreibrechte braucht RechnungsFee nicht. Ein Token für die alte Schnittstelle („Alle Scopes“) funktioniert weiterhin, ein Token mit nur diesen Leserechten ist aber sicherer. Das Token liegt wie die Mail-Passwörter im Schlüsselbund deines Betriebssystems.
3. **„Kasse speichern“**, dann **„Verbindung testen“**. RechnungsFee zeigt die Zahlungsarten der Kasse und den Kassenstand in helloCash.
4. Unter **Einstellungen → Konten** die Ladenkasse mit der Kontoart **„Kasse“** anlegen (nur wählbar, solange die Anbindung eingeschaltet ist). Sie braucht keine IBAN, wird nie Standardkonto und erscheint nicht im Bank-Import. Als DATEV-Nummer schlägt RechnungsFee die Nebenkasse vor (SKR03 1010, SKR04 1610). Führt dein Steuerbüro die Ladenkasse als Hauptkasse 1000 bzw. 1600, trägst du diese Nummer ein und gibst der Handkasse unter Export → DATEV-Konfiguration → **Bar (Kasse)** eine andere, z. B. 1010.
5. Jede Zahlungsart der Kasse einem Konto zuordnen: Bar → Ladenkasse, Kartenzahlungen → Konto des Zahlungsdienstleisters (z. B. SumUp, Mollie).
6. **„Stammdaten übernehmen“** (ab v0.7.18): Artikel, Dienstleistungen und Kunden aus helloCash nach RechnungsFee holen, auf Wunsch mit den Lagerbeständen.

### Stammdaten aus helloCash übernehmen (ab v0.7.18)

Wähle aus, was übernommen werden soll, und klick auf **„Vorschau anzeigen“**. Die Vorschau zeigt je Bereich, was neu angelegt, was mit einem vorhandenen Eintrag verknüpft und was übersprungen würde. Gespeichert wird erst mit **„Übernehmen“**.

- **Vorhandene Einträge** erkennt RechnungsFee am Artikelcode bzw. an der EAN, sonst an der gleichen Bezeichnung. Kunden erkennt es an der E-Mail-Adresse, sonst am Firmennamen bzw. an Vor- und Nachname. Erkannte Einträge werden nur verknüpft und bleiben unverändert.
- **Übersprungen** wird, was sich nicht eindeutig zuordnen lässt (z. B. zwei Artikel mit derselben Bezeichnung), Einträge ohne Namen und Artikel mit einem Steuersatz, den es unter MwSt.-Sätze nicht gibt. Die Gründe stehen unter „Einzeln anzeigen“.
- **Lagerbestände** gelten als Anfangsbestand: Neue Artikel bekommen den Bestand aus helloCash, bei verknüpften Artikeln wird er als Bestandskorrektur „Anfangsbestand aus helloCash“ im Artikel-Verlauf gebucht. Dafür muss die Lagerführung unter Funktionen eingeschaltet sein. Artikel, deren Bestand helloCash nicht führt, bleiben ohne Lagerführung.
- Die Warengruppe aus helloCash wird als Warengruppe übernommen. Die Artikelnummer aus helloCash wird zum **Artikelcode**, die Artikelnummer selbst vergibt dein Nummernkreis.
- **Kundennummern vergibt RechnungsFee** aus deinem Nummernkreis, auch für Kunden aus helloCash. helloCash kann keine fremden Nummern übernehmen, deshalb steht die Nummer der Kasse zusätzlich als **„helloCash-Nr.“** in der Kundenansicht. Über die Suche findest du den Kunden auch mit dieser Nummer. Bereits vorhandene Kunden behalten ihre bisherige Nummer.

Danach führt RechnungsFee Artikel, Kunden und Lager. Die Übernahme kannst du jederzeit wiederholen: Bereits verknüpfte Einträge bleiben unberührt, übernommen wird nur, was in helloCash neu dazugekommen ist.

Das Abholen der Tagesumsätze folgt in einem der nächsten Updates (Issue #647).

---

## Reverse Charge im Inland (ab v0.7.17)

Rechnest du Bauleistungen oder Gebäudereinigung an Unternehmen ab, die die Umsatzsteuer selbst schulden (§ 13b UStG), schaltest du unter **Funktionen** „Reverse Charge im Inland (Bauleistungen, Gebäudereinigung)“ ein. Danach erscheint im Kundenformular der Haken „Schuldet die Steuer nach § 13b UStG“ mit dem Ablaufdatum der Bescheinigung USt 1 TG. Wie die Rechnung aussieht und gebucht wird: [Rechnungen → Reverse Charge im Inland](Rechnungen#reverse-charge-im-inland--bauleistungen-gebäudereinigung-13b-ustg-ab-v0717). Für Kleinunternehmer gibt es den Schalter nicht.

---

## Branche & Felder (ab v0.7.17)

**Einstellungen → Unternehmen → Branche & Felder**

Die Tätigkeit, die du im Einrichtungsassistenten wählst, wird als **Branche** gespeichert. Eine Branche kann passende Felder für Kunden, Waren und Dienstleistungen mitbringen. Den Anfang macht die **Fahrradwerkstatt**: Waren bekommen die Felder Modell, Ausstattung, Rahmenform, Rahmengröße, Rahmennummer, Farbe und Gewicht. Die übrigen Branchen bringen bisher nur Berufsbezeichnung und Kammer mit.

**Branche wählen oder wechseln:** Branche auswählen und „Übernehmen …“ klicken. RechnungsFee zeigt vorher, welche Felder dazukommen. Es kommen nur Felder dazu, die es noch nicht gibt. Vorhandene Felder und deine Änderungen bleiben unverändert, beim Wechsel wird nichts gelöscht.

**Felder anpassen:** Für Kunden, Waren und Dienstleistungen gibt es je eine Liste.
- **sichtbar** – ausgeblendete Felder verschwinden aus dem Formular, gespeicherte Werte bleiben erhalten
- **Pflicht** – das Formular lässt sich ohne Wert nicht speichern
- **auf Rechnung** (nur Waren und Dienstleistungen) – der Wert steht auf der Rechnung unter der Position, z. B. „Modell: Kathmandu Hybrid · Rahmennummer: WCU12345“, und in der E-Rechnung als Artikelbeschreibung
- **↑ / ↓** – Reihenfolge im Formular
- **Bearbeiten** – Bezeichnung, Typ und Auswahlwerte ändern. Den Typ kannst du nur ändern, solange das Feld nirgends ausgefüllt ist
- **Löschen** – nur, solange das Feld nirgends ausgefüllt ist. Sonst nur ausblenden, damit keine Daten verloren gehen

**Eigene Felder:** „+ Feld hinzufügen“, Bezeichnung und Typ wählen: Text, Zahl, Datum oder Auswahl (feste Werte, mit Komma getrennt, z. B. „Bosch, Shimano, Yamaha“).

**Auf der Rechnung festgeschrieben:** Solange die Rechnung ein Entwurf ist, zeigt sie den aktuellen Stand des Artikels. Beim Finalisieren werden die Angaben mit der Rechnung festgeschrieben, eine spätere Änderung am Artikel ändert die Rechnung nicht mehr. Rechnungen, die vor v0.7.17 finalisiert wurden, bleiben unverändert.

> Kundenfelder erscheinen im Kundenformular, in der Detailansicht, in der DSGVO-Auskunft und im GoBD-Export. Beim Anonymisieren eines Kunden werden sie gelöscht. Auf der Rechnung stehen sie noch nicht.

---

## Buchungsanzeige

Unter **Funktionen → Buchungsanzeige** kannst du festlegen ob beim Buchen die SKR-Kontonummer hinter der Kategorie-Bezeichnung angezeigt wird.

| Option | Beispiel |
|--------|---------|
| Nur Bezeichnung (Standard) | Büromaterial |
| Bezeichnung + SKR03 | Büromaterial [4930] |
| Bezeichnung + SKR04 | Büromaterial [6815] |

Die Einstellung gilt sofort – ohne Speichern-Button – und wirkt in:
- Journal → Buchung erstellen
- Zahlungsdialog (Rechnungen)
- Rechnungsformular (Eingangsrechnungs-Positionen)

> Die Einstellung ist lokal gespeichert (pro Browser/Gerät) und beeinflusst keine Buchungsdaten.

→ Mehr zu SKR-Kontonummern: [Kategorien → Kontonummer in Buchungsformularen](Kategorien#kontonummer-in-buchungsformularen-anzeigen)

---

## E-Mail-Versand

Unter dem Tab **E-Mail** in den Unternehmenseinstellungen konfigurierst du den Direktversand aus RechnungsFee.

### SMTP einrichten

Aktiviere den Toggle **„SMTP-Versand aktivieren"** und fülle die Felder aus:

| Feld | Hinweis |
|------|---------|
| SMTP-Server (Host) | Hostname des Mailservers, z. B. `smtp.gmail.com` |
| Port | `587` für STARTTLS (Standard), `465` für SSL |
| SSL | Nur aktivieren wenn dein Anbieter Port 465 erfordert |
| Benutzername / E-Mail | Deine Mailadresse beim Anbieter |
| Passwort / App-Passwort | Bei Gmail: App-Passwort erstellen (Google-Konto → Sicherheit → 2-FA → App-Passwörter) |
| Absender-Adresse | Optional – falls Absender von Benutzername abweicht |

**Testmail:** E-Mail-Adresse eingeben → **„✉️ Testmail"** – eine Testmail mit dem konfigurierten Konto wird sofort gesendet.

> **Gmail:** Host `smtp.gmail.com`, Port `587`, SSL deaktiviert, App-Passwort statt Kontopasswort.  
> **Outlook / Microsoft 365:** Host `smtp.office365.com`, Port `587`, SSL deaktiviert.  
> **Strato / IONOS:** Host aus den Maileinstellungen deines Anbieters, Port `587` oder `465`.

---

### Thunderbird statt SMTP

Toggle **„Thunderbird für den Versand von Rechnungen, Angeboten, Aufträgen und Proforma-Rechnungen nutzen"** – Alternative ohne SMTP-Zugangsdaten, hat Vorrang vor SMTP sobald aktiviert; Dokumentenpakete gehen mit. Details: [Dokumente per E-Mail senden → Thunderbird als Alternative](E-Mail-Versand#thunderbird-als-alternative)

---

### Mail-Vorlagen

Für jeden Dokumenttyp kannst du eine eigene Betreff- und Textvorlage hinterlegen. Wähle oben den Typ:

| Tab | Gilt für |
|-----|---------|
| **Rechnung** | Ausgangsrechnungen und Gutschriften |
| **Angebot** | Angebote |
| **Angebotserinnerung** | Erinnerung an ein offenes Angebot (Knopf „🔔 Erinnern“ → [Angebote](Angebote#an-ein-angebot-erinnern)). Hier legst du auch fest, wie viele Tage vor Ablauf das Dashboard ein Angebot anzeigt (Standard 7) |
| **Proforma** | Proforma-Rechnungen |
| **Auftrag** | Auftragsbestätigungen |
| **Mahnung** | Mahnungs-Mails aller Stufen (SMTP und Mailprogramm) – eine Betreff-Vorlage der Mahnstufe hat Vorrang. Eigene Platzhalter: `{bezeichnung}`, `{stufe}`, `{mahnnummer}`, `{rechnungsnummer}`, `{kunde}`, `{firmenname}` |

Lieferscheine haben keine eigene Vorlage – sie werden mit festem Betreff und Text ohne Betrag versendet.

**Verfügbare Platzhalter** (Rechnung, Angebot, Proforma, Auftrag):

| Platzhalter | Bedeutung |
|-------------|-----------|
| `{rechnungsnummer}` | Dokumentnummer (z. B. `RE-260042`) |
| `{datum}` | Datum des Dokuments (TT.MM.JJJJ) |
| `{betrag}` | Bruttobetrag (z. B. `119,00 €`) |
| `{faellig_am}` | Fälligkeitsdatum (Rechnungen) |
| `{gueltig_bis}` | Gültig bis (Angebote) |
| `{kunde}` | Name des Empfängers |
| `{firmenname}` | Dein Firmenname |

Vorlage mit **„Zurücksetzen"** auf den eingebauten Standard zurücksetzen.

---

### Mail-Signatur

Die Signatur wird automatisch unter jeden versendeten Text gesetzt.

**Markdown wird unterstützt** – die Formatierleiste über dem Feld setzt fett (Strg+B), kursiv (Strg+I) und Links (Strg+K). Für eine Übersicht der Syntax klick auf **„Markdown-Hilfe"**:

| Syntax | Ergebnis |
|--------|---------|
| `**fett**` | **fett** |
| `*kursiv*` | *kursiv* |
| `` `code` `` | `code` |
| `[Text](URL)` | Link |
| `![alt](bild-url)` | Bild aus dem Netz |
| `![Firmenlogo](logo)` | Firmenlogo, eingebettet |
| `![name](bild:datei.png)` | eigenes Bild, eingebettet |

HTML-Tags wie `<pre>` werden ebenfalls unterstützt.

Die **Vorschau** rechts neben dem Eingabefeld zeigt die Signatur sofort gerendert – genau so wie sie der Empfänger in der HTML-Mail sieht. Der Empfänger erhält zusätzlich einen plain-text-Fallback.

#### Logo und Bilder in der Signatur (ab v0.7.17)

- Das **Gebäude-Symbol** fügt an der Schreibmarke dein Firmenlogo ein (der Knopf erscheint, sobald unter Firma ein Logo hinterlegt ist).
- Das **Bild-Symbol** öffnet die Dateiauswahl für ein Bild von deinem Rechner (PNG, JPEG, GIF, WEBP oder SVG, höchstens 2 MB). Es wird verkleinert in deinem Profil abgelegt.

Beide werden beim Versand über SMTP **in die Mail eingebettet**: Der Empfänger sieht sie sofort, ohne dass sein Mailprogramm etwas aus dem Netz nachladen muss. Das Logo erscheint 60 Pixel hoch, SVG und WEBP werden für die Mail in PNG umgewandelt. Ein Pfad zu einer Datei auf deinem Rechner, z. B. `![](C:\Bilder\siegel.png)`, funktioniert dagegen nicht, denn diesen Pfad gibt es beim Empfänger nicht.

Beim Versand über Thunderbird oder dein Mailprogramm gelten dessen Signatur und Einstellungen, die Bilder entfallen dort. Hochgeladene Bilder, die nicht mehr in der Signatur vorkommen, räumt RechnungsFee beim Speichern auf.

---

### Versand aus einem Dokument

Ist SMTP aktiv, öffnet der **„✉️ Mail senden"**-Button in der Dokumentenansicht einen Compose-Dialog:

- **An:** vorausgefüllt mit der E-Mail-Adresse des Kunden
- **Betreff / Text:** aus der passenden Vorlage, Platzhalter bereits ersetzt
- **Anhang:** PDF des Dokuments wird automatisch angehängt; bei Angeboten mit Dokumentenpaket werden alle Paket-Dateien mit angehängt

Ist SMTP **nicht** aktiv, öffnet der Button stattdessen das OS-Mailprogramm (mailto:) – dabei erscheint ein Hinweis-Toast mit direktem Link zur Einrichtung.

→ Mehr zum Versand-Workflow: [Dokumente per E-Mail senden](E-Mail-Versand)

---

## Transferleistungen & Zufluss-Monitor

Sichtbar wenn du Grundsicherung (früher Bürgergeld) oder ALG II beziehst.

**„Transferleistungen (ALG II / Grundsicherung)"** aktivieren → der **Zufluss-Monitor** erscheint im Dashboard und zeigt die §11b-Berechnung in Echtzeit.

### Abrechnungszeitraum Beginn

| Feld | Hinweis |
|------|---------|
| Abrechnungszeitraum Beginn | Startmonat des 6-Monats-Zeitraums aus deinem Leistungsbescheid (z. B. „Januar" für Jan–Jun, „Juli" für Jul–Dez) |

RechnungsFee berechnet daraus automatisch den **aktuell laufenden Zeitraum** – du musst das Feld nur einmal setzen. Der Zeitraum rollt jedes Halbjahr selbsttätig weiter.

Ist ein Zeitraum hinterlegt, erscheint im Zufluss-Monitor ein Toggle **„Monat / Leistungszeitraum"**:
- **Monat** – §11b-Berechnung für den laufenden Kalendermonat
- **Leistungszeitraum** – §11b-Berechnung für den gesamten 6-Monats-Abrechnungszeitraum

→ Mehr zur Berechnung: [Auswertungen → Zufluss-Monitor](Auswertungen-und-Export#zufluss-monitor-§-11b-sgb-ii)
