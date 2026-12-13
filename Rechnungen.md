# Rechnungen

RechnungsFee unterscheidet zwischen **Ausgangsrechnungen** (an Kunden) und **Eingangsrechnungen** (von Lieferanten).

---

## Ausgangsrechnung erstellen

<!-- screenshot: Ausgangsrechnung Formular mit ausgefüllten Positionen -->

1. **Rechnungen → Ausgang → „+ Neu"**
2. Felder ausfüllen:

| Feld | Hinweis |
|------|---------|
| Rechnungsnummer | Wird beim **Finalisieren** automatisch vergeben (Nummernkreis `RE-YY####`) – Entwürfe haben noch keine Nummer und erscheinen in der Liste als „Entwurf“. So entstehen durch gelöschte Entwürfe keine Lücken, und die Nummern folgen der Reihenfolge, in der du finalisierst. Feld frei überschreibbar, z. B. um eine bereits vor RechnungsFee vergebene Nummer zu übernehmen. Eine Nummer, die es schon gibt, wird mit einem Hinweis abgelehnt (Ausgangs- und Eingangsrechnungen getrennt) |
| Datum | Rechnungsdatum – im Entwurf frei wählbar (auch Zukunftsdatum, z. B. Rechnung heute vorbereiten, Versand erst in einigen Tagen). Beim **Finalisieren** wird ein Datum in der Zukunft abgelehnt (§ 14 Abs. 4 UStG: das Ausstellungsdatum muss dem tatsächlichen Tag der Rechnungsstellung entsprechen). Liegt das Datum einer Ausgangsrechnung in der Vergangenheit (z. B. Entwurf über Wochen fortgeschrieben), fragt RechnungsFee beim Finalisieren, ob es auf **heute** gesetzt werden soll – die Fälligkeit verschiebt sich dann um dieselbe Anzahl Tage. „Abbrechen“ behält das Datum (z. B. beim bewussten Nacherfassen). Endet der Leistungszeitraum nach dem Rechnungsdatum, weist die Nachfrage darauf hin. Nach dem Finalisieren lässt sich das Datum nicht mehr ändern – dann **Stornieren → Ersatzrechnung erstellen** (übernimmt Positionen und Texte, Datum heute). |
| Leistungszeitraum | Optional: Von–Bis statt Einzeldatum (z. B. „Mai 2026") |
| Fällig bis | Wird aus Datum + Zahlungsziel berechnet |
| Skonto % / Frist | Optional – wird aus dem Kundenprofil vorgeschlagen, sonst aus den Einstellungen (Standard-Skonto). Gilt auch für Rechnungen, die aus einem Angebot, Auftrag oder Lieferschein entstehen; dort kommt zusätzlich die Fälligkeit aus dem Standard-Zahlungsziel |
| Kunde | Aus Kundenliste wählen **oder** Name frei eintippen (→ [Einmalkunden](#einmalkunden-ohne-stammdaten)) |
| Bestellnummer des Kunden | Optional – erscheint im PDF (sofern ausgefüllt) und im ZUGFeRD-/XRechnung-XML als BT-13; wandert bei Umwandlung (Angebot → Auftrag/Proforma/Lieferschein → Rechnung) automatisch mit |
| Notizen | Optional – erscheint als Fußtext auf dem PDF und im ZUGFeRD-/XRechnung-XML als Bemerkung BT-22 (außer die eigene Bemerkung für die E-Rechnung ist ausgefüllt, dann nur im PDF) |
| Bemerkung für die E-Rechnung (BT-22) | Nur sichtbar, wenn unter **Einstellungen → Unternehmen → Funktionen** „Eigene Bemerkung für die E-Rechnung (BT-22)“ eingeschaltet ist. Für Kunden, die für BT-22 eine feste Schreibweise verlangen: Der Text steht dann allein in BT-22 und zusätzlich im PDF unter dem Einleitungstext. Leer = die Notizen gehen wie bisher in BT-22. Wandert bei Umwandlungen mit |
| Positionen | Beschreibung, Menge, Einheit, Einzelpreis, Rabatt %, USt-Satz, Kategorie (→ [Kategorie je Position](#kategorie-je-position)) |
| Rechnungsrabatt | Optional – pauschaler Abschlag auf die Gesamtsumme, als % oder € (Festbetrag) |

3. **„Entwurf speichern"** oder **„Rechnung erstellen"**

### Brutto- oder Nettoeingabe
Der Umschalter oberhalb der Positionstabelle wechselt zwischen:
- **Brutto**: Preis inkl. USt eingeben → Netto wird automatisch berechnet
- **Netto**: Preis exkl. USt eingeben → Brutto wird automatisch berechnet

### Artikel-Schnellauswahl
In der Beschreibungsspalte kann über die Suche ein Artikel ausgewählt werden – Preis und USt-Satz werden automatisch übernommen.

Wenn der ausgewählte Artikel einen **Artikelcode** (eigene Artikelnummer, SKU / EAN) hinterlegt hat, erscheint dieser im Detail-Panel unter der Positionsbeschreibung.

### Artikelnummern auf Dokumenten (Spalte „Art.-Nr.“)

Unter **Einstellungen → Rechnungsvorlagen → „Artikelnummern anzeigen“** schaltest du eine Spalte **„Art.-Nr.“** ganz links in der Positionstabelle ein (beide Vorlagen, alle Dokumenttypen). Darin steht je Position mit Artikel:

- deine **eigene Nummer**, wenn beim Artikel im Feld **„Artikelcode“** etwas eingetragen ist (z. B. `PR-4711`),
- sonst die **automatisch vergebene Nummer** des Artikels (z. B. `ART-0005`).

Frei getippte Positionen ohne Artikel bleiben in der Spalte leer. Längere Nummern (z. B. `ART-2026-0023`) werden ab v0.7.16 in etwas kleinerer Schrift gedruckt, damit sie in eine Zeile passen; erst sehr lange Nummern brechen um. Die Einstellung wird beim Finalisieren eingefroren – bereits finalisierte Dokumente sehen unverändert aus. Wer vor v0.7.13 schon Artikelcodes eingetragen hatte (die Spalte erschien damals automatisch), findet den Schalter nach dem Update eingeschaltet.

> **Tipp:** Deine eigene Artikelnummer trägst du unter **Stammdaten → Artikel → Artikelcode** ein (bei allen Artikeltypen). Sie erscheint dann auch in der Artikelliste und bei der Artikelauswahl. Die automatisch vergebene Nummer bleibt daneben bestehen und wird intern für Suche und Verknüpfungen genutzt.

### Fensterumschlag (DIN 5008)

Beide Vorlagen und die Mahnung sind nach DIN 5008 Form B aufgebaut: Die Anschrift steht im Feld von 45 bis 90 mm unter dem oberen Blattrand und passt in Fensterumschläge DIN lang und C5/6. Der Dokumenttext (Titel wie „Rechnung RE-…“) beginnt ab v0.7.17 frühestens bei 98,5 mm, also unter dem Fenster. Vorher begann er direkt unter der Anschrift und war bei kurzen Anschriften im Fenster zu sehen. Bereits archivierte Original-PDFs bleiben unverändert.

**Falz- und Lochmarken:** Unter **Einstellungen → Rechnungsvorlagen** kannst du **„Falz- und Lochmarken“** einschalten. Am linken Rand der ersten Seite erscheinen dann kurze graue Striche: die Falzmarken bei 105 und 210 mm für den Umschlag DIN lang und eine etwas längere Lochmarke in der Blattmitte (148,5 mm) für den Locher. Das gilt für beide Vorlagen, alle Dokumente und Mahnungen. Standardmäßig ist es aus. Die Einstellung wird beim Finalisieren eingefroren, bereits finalisierte Dokumente bleiben unverändert.

**Lange Firmennamen:** Passt eine Angabe nicht in ihren Platz, setzt RechnungsFee die Schrift ab v0.7.17 kleiner, statt in die Nachbarspalte zu schreiben. Die Absenderzeile über der Anschrift geht bis 5 pt herunter, notfalls mit engeren Trennpunkten. Reicht das nicht, wird der Name gekürzt, Straße und Ort bleiben vollständig. Im Absenderblock oben rechts geht der Name bis 8 pt herunter und wird danach umgebrochen. In der Fußzeile gilt 6 pt für den Namen und 5,5 pt für die übrigen Zeilen, danach wird ebenfalls umgebrochen. Vorher überlappten lange Namen ab etwa 35 Zeichen.

### Positionsnummern (Spalte „Pos.")
Unter **Einstellungen → Rechnungsvorlagen** kannst du **„Positionsnummern anzeigen"** einschalten. Das PDF bekommt dann ganz links eine Spalte „Pos." mit 1, 2, 3 … – praktisch, wenn du mit deinem Kunden über einzelne Positionen sprichst. Die Nummern gelten für Rechnungen, Angebote, Aufträge, Proforma-Rechnungen, Lieferscheine und Gutschriften.

- Gilt für beide Vorlagen. Standardmäßig aus; wer beim Update auf v0.7.14 „Sandra grün" gewählt hatte, bekommt den Schalter eingeschaltet, weil diese Vorlage die Spalte bis dahin immer zeigte.
- Die Einstellung wird beim Finalisieren mit eingefroren – bereits finalisierte Dokumente sehen danach genauso aus wie vorher.

### Leistungsdatum je Position (Spalte „Datum")
Für Sammelrechnungen, z. B. eine Monatsrechnung über mehrere Einsätze, schaltest du unter **Einstellungen → Rechnungsvorlagen → „Leistungsdatum je Position"** ein eigenes Datum für jede Position ein.

- Im Formular (Rechnung, Angebot, Auftrag, Proforma) erscheint vor der Beschreibung eine Spalte „Datum". Das Feld ist freiwillig.
- Im PDF steht die Spalte „Datum" nach „Pos.". Hat eine Position kein eigenes Datum, steht dort der Leistungsbeginn der Rechnung, sonst das Rechnungsdatum.
- Ist auf der Rechnung kein Leistungszeitraum eingetragen, bildet RechnungsFee ihn beim Speichern aus dem frühesten und dem spätesten Positionsdatum. Ein eingetragener Zeitraum bleibt unverändert.
- In der E-Rechnung (ZUGFeRD/XRechnung) steht das Datum als Leistungszeitraum der jeweiligen Position.
- Das Datum wandert bei allen Umwandlungen mit (Angebot → Auftrag → Rechnung, Lieferschein, Gutschrift, Ersatzrechnung). Wiederkehrende Rechnungen haben kein Positionsdatum, weil sich das Datum jeden Monat ändert.
- Eine Uhrzeit gibt es nicht. Wenn du sie brauchst, schreib sie in die Beschreibung.
- Gilt für beide Vorlagen. Wer beim Update auf v0.7.14 „Sandra grün" gewählt hatte, bekommt den Schalter eingeschaltet, weil diese Vorlage die Spalte bis dahin immer zeigte. Bereits finalisierte Dokumente bleiben unverändert.

### Menge anpassen

Neben dem Mengenfeld stehen zwei Schaltflächen **−** und **+** bereit:

- **Ganze Einheiten** (Stück, Pack, Stunden, Pauschal …): Schritt 1
- **Gewicht, Volumen, Länge** (kg, g, l, ml, m, cm …): Schritt 0,001

Die Direkteingabe bleibt selbstverständlich möglich. Diese Buttons stehen in allen Dokumenttypen zur Verfügung: Rechnungen, Lieferscheine, Angebote, Aufträge, Proforma-Rechnungen und Wiederkehrende Vorlagen.

### Mehrzeilige Positionsbeschreibung

Das Beschreibungsfeld wächst automatisch mit – du kannst mit **Enter** Zeilenumbrüche einfügen. Die Zeilenumbrüche erscheinen auch im PDF (beide Vorlagen, Lieferschein, Proforma, Angebot, Auftrag).

**Typische Anwendungsfälle:**

```
Webdesign-Paket
– Konzept und Wireframes
– Umsetzung (5 Seiten)
– 1 Revisionsrunde
```

```
Beratungsstunde, 17.06.2026
Thema: Steuerliche Einordnung Homeoffice-Pauschale
```

> **Tipp:** Die erste Zeile eignet sich als kurzer Titel (z. B. Artikelname), die folgenden Zeilen für Details. Auf dem PDF erscheinen alle Zeilen in der Beschreibungsspalte untereinander.

Artikel mit Differenzbesteuerung (§25a UStG) sind im Dropdown mit einem **orangenen `§25a`-Badge** gekennzeichnet. Nach der Auswahl wird automatisch `§25a` in der USt-Spalte angezeigt statt eines Prozentsatzes.

→ Mehr zur §25a-Einrichtung: [Stammdaten → Differenzbesteuerung §25a UStG](Stammdaten#differenzbesteuerung-25a-ustg)

### Kategorie je Position

Bei Ausgangsrechnungen hat jede Position eine Spalte **„Kategorie“** mit den Erlös-Kategorien. Ohne Auswahl („automatisch“) bucht RechnungsFee wie gewohnt auf die passende Betriebseinnahme (bei Kleinunternehmern „Betriebseinnahmen (Kleinunternehmer)“).

Brauchst du verschiedene Erlös-Kategorien auf einer Rechnung – z. B. Einnahmen aus einer Übungsleitertätigkeit neben anderen Leistungen –, wählst du sie je Position. Beim Bezahlen (Zahlung erfassen oder Bank-Import) teilt RechnungsFee die Zahlung auf die Kategorien auf:

- **Teilzahlungen** werden nach dem **noch offenen Betrag je Kategorie** verteilt. Ist eine Kategorie schon voll bezahlt, geht die nächste Zahlung komplett auf die übrigen.
- Beim **Korrigieren einer Zahlung** kann eine Kategorie nicht mehr bekommen, als ihre Positionen ausmachen – RechnungsFee nennt dann den noch möglichen Betrag.

**Kategorie am Artikel (ab v0.7.18):** Hat ein Artikel im [Artikelstamm](Stammdaten#artikel) eine Erlös-Kategorie, steht sie nach der Auswahl des Artikels gleich bei der Position. Du kannst sie dort trotzdem ändern oder auf „automatisch“ zurücksetzen. Rechnungen aus Angebot, Auftrag, Proforma, Lieferschein oder einer wiederkehrenden Vorlage übernehmen die Kategorie des Artikels für alle Positionen, die noch keine eigene haben.

Bei Sonderfällen (ig. Lieferung, Drittland, Ausfuhr, Reverse Charge, § 4 UStG, Differenzbesteuerung) legt RechnungsFee die Kategorie selbst fest; die Auswahl entfällt dort. Steuerfreie Übungsleiter- und Ehrenamtseinnahmen markierst du an der Kategorie selbst (→ [Kategorien](Kategorien#steuerfreie-einnahmen-nach--3-nr-26--26a-estg)).

---

## Rechnungen als Kleinunternehmer (§ 19 UStG)

Als Kleinunternehmer weist du keine Umsatzsteuer aus. Auf dem PDF steht deshalb unter der Summe der Hinweis „Gemäß § 19 UStG wird keine Umsatzsteuer berechnet.“, und die Positionstabelle hat **keine Spalte „USt %“** – ein „0 %“ würde nach einem steuerfreien Umsatz aussehen. Die Betragsspalte heißt „Betrag“ statt Netto oder Brutto. Das gilt für beide Rechnungsvorlagen sowie für Angebote, Aufträge, Proforma-Rechnungen und Gutschriften.

### Dienstleistungen an Unternehmer im Ausland (ab v0.7.17)

Erbringst du als Kleinunternehmer eine Dienstleistung an einen Unternehmer in einem anderen EU-Land oder im Drittland (z. B. Schweiz, Großbritannien, USA), liegt der Leistungsort beim Kunden. Der Umsatz ist in Deutschland nicht steuerbar, § 19 betrifft ihn nicht.

- **EU-Kunde:** Haken [Reverse Charge](#reverse-charge--innergemeinschaftliche-dienstleistungen-13b-ustg). Er erscheint, wenn du und der Kunde eine USt-IdNr. hinterlegt habt. Die eigene USt-IdNr. beantragst du beim Bundeszentralamt für Steuern, sie gehört bei diesen Rechnungen zu den Pflichtangaben (§ 14a Abs. 1 UStG).
- **Kunde im Drittland:** Haken [Drittland-Dienstleistung](#drittland-dienstleistung-3a-abs-2-ustg). Er erscheint, wenn beim Kunden eine ausländische Steuernummer hinterlegt ist.
- Auf dem PDF steht dann der Hinweis des Sonderfalls **statt** des § 19-Satzes, in der E-Rechnung die passende Steuerkategorie (AE bzw. O).
- In der EÜR stehen die Einnahmen in Zeile 12 und nachrichtlich in Zeile 13 (nicht steuerbar). Zur 25.000-€-Grenze zählen sie nicht.
- Eine Zusammenfassende Meldung gibst du als Kleinunternehmer nicht ab (§ 18a Abs. 4 UStG).

Warenlieferungen ins Ausland (ig. Lieferung, Ausfuhr) bleiben für Kleinunternehmer ausgeblendet, die Steuerbefreiungen dafür gelten bei § 19 nicht.

---

## Reverse Charge – innergemeinschaftliche Dienstleistungen (§13b UStG)

Erbringst du eine Dienstleistung an einen Unternehmer in einem anderen EU-Land (z. B. Beratung, Webdesign, Software für einen Kunden in Polen), verlagert sich der Ort der Leistung nach §3a Abs. 2 UStG zum Kunden. Die Rechnung wird dann **ohne deutsche USt** gestellt – der Kunde schuldet die Steuer in seinem Land selbst (Reverse Charge).

**Automatische Erkennung:** Beim Anlegen einer Ausgangsrechnung schlägt RechnungsFee „Reverse Charge" vor, wenn alle drei Bedingungen erfüllt sind:
- Du hast eine USt-IdNr. hinterlegt (**Stammdaten → Unternehmen → Steuer & Recht**) und bist kein Kleinunternehmer
- Der gewählte Kunde hat eine USt-IdNr. hinterlegt
- Das Land des Kunden ist ein EU-Land außer Deutschland

Die Checkbox lässt sich jederzeit manuell an- oder abwählen – der automatische Vorschlag überschreibt eine bereits getroffene manuelle Wahl nicht mehr.

**Was passiert bei aktiviertem Reverse Charge:**
- Alle Positionen werden mit **0 % USt** berechnet (Rechnungsbetrag = Nettobetrag)
- Auf dem PDF erscheint der Pflichthinweis „Steuerschuldnerschaft des Leistungsempfängers (§13b UStG)" – an derselben Stelle wie der Kleinunternehmer- bzw. §25a-Hinweis, direkt unter der Summe
- Direkt darunter erscheint zusätzlich die **USt-IdNr. des Kunden** – bei dieser grenzüberschreitenden Konstellation ist das nach §14a Abs. 1 UStG Pflicht (anders als beim rein inländischen §13b-Fall, wo das nur „sofern vorhanden" gilt)
- Beim Verbuchen der Zahlung (manuell oder per Bank-Import) wird der Umsatz automatisch korrekt in der **Zusammenfassenden Meldung** (Kennzeichen „D") erfasst und bleibt in der EÜR ergebnisneutral

> **Nur Dienstleistungen:** Dieser Mechanismus gilt ausschließlich für Dienstleistungen. Für Warenlieferungen an EU-Unternehmer gilt die **innergemeinschaftliche Lieferung** (§4 Nr. 1b UStG, siehe nächster Abschnitt) mit anderen Voraussetzungen.
>
> **Nicht für Drittländer:** Schweiz und Vereinigtes Königreich sind keine EU-Mitglieder. Für Dienstleistungen an Unternehmer dort gilt die **Drittland-Dienstleistung** (§3a Abs. 2 UStG, siehe unten) mit eigener Erkennung.

## Innergemeinschaftliche Lieferung (§4 Nr. 1b UStG)

Lieferst du Ware an einen Unternehmer in einem anderen EU-Land (z. B. Handelsware für einen Kunden in Frankreich), ist diese Lieferung nach §4 Nr. 1b i. V. m. §6a UStG **steuerfrei** – die Rechnung wird ohne USt gestellt.

**Automatische Erkennung:** Beim Anlegen einer Ausgangsrechnung schlägt RechnungsFee die Checkbox vor, wenn die gleichen drei Bedingungen wie bei Reverse Charge erfüllt sind (eigene USt-IdNr. + kein Kleinunternehmer, Kunde hat USt-IdNr., Kunde-Land ist EU außer Deutschland) **und** die Positionen anhand ihres Artikel-Typs als Ware erkannt werden. Genau wie bei Reverse Charge lässt sich die Checkbox jederzeit manuell an-/abwählen, ohne dass der automatische Vorschlag eine bereits getroffene Wahl überschreibt.

Die beiden Checkboxen (Reverse Charge / ig. Lieferung) schließen sich **gegenseitig aus** – aktivierst du die eine, wird die andere automatisch deaktiviert.

**Was passiert bei aktivierter ig. Lieferung:**
- Alle Positionen werden mit **0 % USt** berechnet (Rechnungsbetrag = Nettobetrag)
- Auf dem PDF erscheint der Pflichthinweis „Steuerfreie innergemeinschaftliche Lieferung (§4 Nr. 1b i. V. m. §6a UStG)" – direkt darunter zusätzlich die **USt-IdNr. des Kunden** (Pflichtangabe nach §14a Abs. 1 UStG, siehe oben)
- Beim Verbuchen der Zahlung wird die Kategorie „Innergemeinschaftliche Lieferungen" gebucht (statt der generischen Betriebseinnahmen-Kategorie), damit der Umsatz korrekt in **EÜR Zeile 16** (steuerfreie Betriebseinnahmen) und in der **Zusammenfassenden Meldung** (Kennzeichen „L") landet

> **Mischrechnungen (Ware + Dienstleistung):** RechnungsFee bildet die Steuerbehandlung pro Rechnung ab, nicht pro Position. Enthält eine Rechnung an denselben EU-Kunden sowohl Ware als auch Dienstleistungen, zeigt das Formular eine Warnung – bitte in diesem Fall **zwei getrennte Rechnungen** erstellen (eine mit ig. Lieferung, eine mit Reverse Charge).

### 15-Tage-Rechnungsfrist

Für beide Fälle (Reverse Charge und ig. Lieferung) schreibt §14a Abs. 1 UStG zusätzlich vor, dass die Rechnung bis zum 15. Tag des Monats ausgestellt sein muss, der auf den Monat der Leistungserbringung folgt (z. B. Leistung im August → Rechnung spätestens 15. September).

RechnungsFee prüft das automatisch anhand von Leistungsdatum/-zeitraum und Rechnungsdatum: Wird die Frist überschritten, erscheint im Formular ein **Hinweis** (kein Blocker) – die Einschätzung, ob das im konkreten Fall relevant ist, bleibt bewusst bei dir.

> **Gelangensbestätigung:** Voraussetzung für die Steuerbefreiung ist ein Nachweis, dass die Ware tatsächlich ins EU-Ausland transportiert wurde (z. B. Bestätigung des Abnehmers, Spediteurbescheinigung, Tracking-Nachweis, §17a UStDV). RechnungsFee fragt diesen Nachweis **bewusst nicht** als Checkbox im Formular ab: Bei Rechnungsstellung liegt er in der Praxis meist noch gar nicht vor, weil die Lieferung oft erst danach erfolgt – und die Rechnung ist zu dem Zeitpunkt häufig schon GoBD-unveränderlich, sodass eine nachträgliche Korrektur ohnehin nicht möglich wäre. Organisiere und archiviere die Gelangensbestätigung stattdessen außerhalb von RechnungsFee (z. B. als Anhang beim Kundenbeleg) und bewahre sie mit den übrigen Geschäftsunterlagen auf.

## Drittland-Dienstleistung (§3a Abs. 2 UStG)

Erbringst du eine Dienstleistung an einen Unternehmer außerhalb der EU (z. B. Schweiz, Großbritannien, USA), verlagert sich der Ort der Leistung nach §3a Abs. 2 UStG ebenfalls zum Kunden – **unabhängig davon, ob der Kunde in der EU oder im Drittland sitzt**. Der Umsatz ist in Deutschland **nicht steuerbar**, die Rechnung wird ohne USt gestellt.

**Unterschied zum EU-Reverse-Charge-Fall:**
- **Keine Zusammenfassende Meldung** – die ZM ist ausschließlich für EU-Umsätze vorgeschrieben (§18a UStG)
- **Keine USt-IdNr./VIES-Prüfung möglich** – Drittländer sind nicht im VIES-System. Stattdessen genügt eine im Kundenstamm hinterlegte **Steuer-/Unternehmens-ID** (z. B. Schweizer UID `CHE-xxx.xxx.xxx MWST`, UK-VAT-Nr.) als Nachweis, dass der Kunde Unternehmer ist

**Automatische Erkennung:** Beim Anlegen einer Ausgangsrechnung schlägt RechnungsFee die Checkbox vor, wenn:
- Du kein Kleinunternehmer bist
- Der Kunde eine Steuer-/Unternehmens-ID (Ausland) hinterlegt hat
- Das Land des Kunden weder Deutschland noch ein EU-Land ist
- Die Positionen anhand ihres Artikel-Typs als Dienstleistung erkannt werden

Die Checkbox lässt sich jederzeit manuell an- oder abwählen. Sie schließt sich mit Reverse Charge, ig. Lieferung und Ausfuhrlieferung gegenseitig aus – aktivierst du eine der vier Checkboxen, werden die anderen drei automatisch deaktiviert.

**Was passiert bei aktivierter Drittland-Dienstleistung:**
- Alle Positionen werden mit **0 % USt** berechnet (Rechnungsbetrag = Nettobetrag)
- Auf dem PDF erscheint der Hinweis „Nicht steuerbar in Deutschland – Leistungsort im Drittland (§3a Abs. 2 UStG)"
- Beim Verbuchen der Zahlung wird die Kategorie „Nicht steuerbare Auslandsumsätze (Drittland)" gebucht (Konto SKR03 8338 / SKR04 4338), damit der Umsatz korrekt in **EÜR Zeile 16** landet und aus der UStVA/ZM heraussgehalten wird

> **Nur Dienstleistungen:** Genau wie beim EU-Fall gilt dieser Mechanismus ausschließlich für Dienstleistungen. Für **Warenlieferungen** ins Drittland gilt stattdessen die **Ausfuhrlieferung** (§4 Nr. 1a i. V. m. §6 UStG, siehe nächster Abschnitt) mit eigener Erkennung.

## Ausfuhrlieferung (§4 Nr. 1a i. V. m. §6 UStG)

Lieferst du Ware an einen Kunden außerhalb der EU (z. B. Handelsware für einen Kunden in der Schweiz), ist diese Lieferung nach §4 Nr. 1a i. V. m. §6 UStG **steuerfrei** – die Rechnung wird ohne USt gestellt.

**Wichtiger Unterschied zur ig. Lieferung (EU) und zur Drittland-Dienstleistung:** Der Kunde muss **kein Unternehmer** sein. Auch Privatkunden im Drittland können steuerfrei beliefert werden – Voraussetzung ist ein **Ausfuhrnachweis** (Zollanmeldung/Ausgangsvermerk), keine Steuer-/Unternehmens-ID.

**Automatische Erkennung:** Beim Anlegen einer Ausgangsrechnung schlägt RechnungsFee die Checkbox vor, wenn:
- Du kein Kleinunternehmer bist
- Das Land des Kunden weder Deutschland noch ein EU-Land ist
- Die Positionen anhand ihres Artikel-Typs als Ware erkannt werden

Die Checkbox lässt sich jederzeit manuell an- oder abwählen. Sie schließt sich mit Reverse Charge, ig. Lieferung und Drittland-Dienstleistung gegenseitig aus.

**Was passiert bei aktivierter Ausfuhrlieferung:**
- Alle Positionen werden mit **0 % USt** berechnet (Rechnungsbetrag = Nettobetrag)
- Auf dem PDF erscheint der Hinweis „Steuerfreie Ausfuhrlieferung (§4 Nr. 1a i. V. m. §6 UStG)"
- Beim Verbuchen der Zahlung wird die Kategorie „Steuerfreie Ausfuhrlieferungen (Drittland)" gebucht (Konto SKR03 8120 / SKR04 4120), damit der Umsatz korrekt in **EÜR Zeile 16** landet

> **Nur Waren:** Dieser Mechanismus gilt ausschließlich für Warenlieferungen. Für Dienstleistungen ins Drittland gilt die **Drittland-Dienstleistung** (§3a Abs. 2 UStG, siehe vorheriger Abschnitt).
>
> **Ausfuhrnachweis:** RechnungsFee fragt den Ausfuhrnachweis bewusst nicht als Checkbox im Formular ab – aus demselben Grund wie bei der Gelangensbestätigung (liegt bei Rechnungsstellung typischerweise noch nicht vor, Rechnung ist danach oft schon GoBD-unveränderlich). Organisiere und archiviere den Nachweis außerhalb von RechnungsFee.

Bei einem Drittland-Kunden mit hinterlegter Steuer-/Unternehmens-ID können **beide** Checkboxen (Drittland-Dienstleistung und Ausfuhrlieferung) gleichzeitig zur Auswahl stehen – welche zutrifft, hängt davon ab, ob die Rechnung Ware oder eine Dienstleistung enthält.

## Steuerfreie Leistungen nach § 4 UStG (Heilberufe, Unterricht)

Ärztinnen, Heilpraktiker, Physiotherapeutinnen, Hebammen und andere Heilberufe (§ 4 Nr. 14 UStG) sowie Schulen, Bildungseinrichtungen und freie Lehrkräfte (§ 4 Nr. 21 UStG) erbringen umsatzsteuerfreie Leistungen.

**Einrichten:** Unter **Einstellungen → Unternehmen → Steuer & Recht → „Steuerfreie Umsätze nach § 4 UStG“** den passenden Grund wählen (im Setup-Assistenten belegt die Karte „Arzt / Ärztin“ ihn vor).

**An der Rechnung:** Neue Rechnungen haben dann den Haken **„Steuerfreie Leistung nach § 4 Nr. 14 UStG“** (bzw. Nr. 21) bereits gesetzt.
- Alle Positionen werden mit **0 % USt** berechnet
- Auf dem PDF steht der Pflichthinweis „Steuerfreie Leistung nach § 4 Nr. 14 UStG.“ (§ 14 Abs. 4 Nr. 8 UStG) – bei Kleinunternehmern **statt** des § 19-Hinweises
- In der E-Rechnung: Steuerkategorie **E** mit dem Befreiungsgrund
- Beim Verbuchen der Zahlung: Kategorie „Betriebseinnahmen (0%)“ – **EÜR Zeile 16** (bei Kleinunternehmern Zeile 12 und nachrichtlich Zeile 13), in der **UStVA Kennzahl 48** (steuerfreie Umsätze ohne Vorsteuerabzug)

**Gemischte Fälle:** Steuerpflichtige Leistungen – z. B. ein Gutachten einer Ärztin – auf einer **eigenen Rechnung ohne den Haken** abrechnen. Der Haken schließt sich mit Reverse Charge, ig. Lieferung, Drittland-Dienstleistung und Ausfuhrlieferung gegenseitig aus.

**Aus anderen Dokumenten:** Rechnungen aus Angebot, Auftrag, Proforma, Lieferschein oder einer wiederkehrenden Vorlage werden automatisch als steuerfrei gekennzeichnet, wenn ein Befreiungsgrund eingestellt ist und alle Positionen 0 % haben. Gutschrift und Ersatzrechnung übernehmen das Kennzeichen der Originalrechnung.

---

## Reverse Charge im Inland – Bauleistungen, Gebäudereinigung (§13b UStG, ab v0.7.17)

Erbringst du Bauleistungen (z. B. als Maler, Elektriker, Dachdecker) oder Gebäudereinigung an ein Unternehmen, das selbst nachhaltig solche Leistungen erbringt, schuldet dein Kunde die Umsatzsteuer (§ 13b Abs. 2 Nr. 4 und 8, Abs. 5 UStG). Er weist das mit der Bescheinigung **USt 1 TG** seines Finanzamts nach, die höchstens drei Jahre gilt. Dasselbe gilt u. a. für Lieferungen von Schrott, Edelmetallen und Handys ab 5.000 € je Rechnung.

**Einrichten:**
1. Unter **Einstellungen → Unternehmen → Funktionen** „Reverse Charge im Inland“ einschalten. Für Kleinunternehmer gibt es den Schalter nicht, § 13b gilt dort nie.
2. Beim Kunden den Haken **„Schuldet die Steuer nach § 13b UStG“** setzen und das Ablaufdatum der Bescheinigung eintragen. Für die E-Rechnung zusätzlich seine USt-IdNr. hinterlegen.

**An der Rechnung:** Bei diesen Kunden ist der Haken **„Kunde schuldet die Steuer (§ 13b UStG im Inland)“** auf neuen Rechnungen gesetzt. Ist die Bescheinigung am Rechnungsdatum abgelaufen, erscheint ein Hinweis und der Haken bleibt leer.
- Alle Positionen werden mit **0 % USt** berechnet
- Auf dem PDF steht „Steuerschuldnerschaft des Leistungsempfängers“ (§ 14a Abs. 5 UStG)
- In der E-Rechnung: Steuerkategorie **AE**. Die Prüfung der E-Rechnung verlangt dabei die USt-IdNr. des Kunden. Fehlt sie, fragt RechnungsFee beim Finalisieren nach. Die Rechnung selbst ist auch ohne sie gültig.
- Beim Verbuchen der Zahlung: Kategorie „Erlöse § 13b UStG (Kunde schuldet die Steuer)“, Konto **8337** (SKR03) bzw. **4337** (SKR04), **EÜR Zeile 16**, in der **UStVA Kennzahl 60**

Der Haken schließt sich mit den anderen Sonderfällen gegenseitig aus. Gutschrift und Ersatzrechnung übernehmen ihn.

### Land-Auswahl bei Kunden, Lieferanten und Unternehmen

Das Land-Feld ist bei Kunden, Lieferanten und im eigenen Unternehmensprofil ein Dropdown mit allen EU-Ländern, der Schweiz und dem Vereinigten Königreich (vorher Freitext). Auf Rechnungen und Lieferscheinen erscheint das Land in der Adresse weiterhin nur, wenn es **nicht Deutschland** ist – die Vorauswahl „Deutschland" ändert am gewohnten Rechnungsbild für inländische Kunden nichts.

### Wann die Checkboxen überhaupt sichtbar sind

Die Checkboxen für Reverse Charge, ig. Lieferung, Drittland-Dienstleistung und Ausfuhrlieferung werden nur eingeblendet, wenn Kunde und eigenes Unternehmen die jeweiligen Voraussetzungen erfüllen. Bei allen anderen Rechnungen bleiben sie ausgeblendet, damit das Formular für rein inländisches Geschäft aufgeräumt bleibt.

---

## Einmalkunden (ohne Stammdaten)

Nicht jeder Kunde braucht einen eigenen Stammdatensatz. Für Gelegenheitsaufträge reicht ein Name – optional mit vollständiger Adresse für den PDF-Adressblock.

### Wie der Einmalkunde-Modus funktioniert

Das Kundenfeld ist eine **Autocomplete-Combobox**: Beim Eintippen werden passende Kundenstammdaten vorgeschlagen. Wird kein Vorschlag ausgewählt, wechselt das Feld automatisch in den **Freitext-Modus**.

| Zustand | Erkennungsmerkmal | Verhalten |
|---------|-------------------|-----------|
| Stammdatensatz gewählt | Badge **„✓ Stammdaten"** neben dem Namen | Adresse und Skonto aus Kundenprofil |
| Einmalkunde (Freitext) | Kein Badge, Adressfelder erscheinen | Kein Kundenstamm – Adresse direkt eingeben |

> **Wechsel:** Einen ausgewählten Stammdatensatz kannst du durch erneutes Tippen im Feld wieder in den Freitext-Modus zurücksetzen – die Adressfelder erscheinen sofort darunter.

### Adresse eingeben

Sobald du im Freitext-Modus einen Namen eingegeben hast, erscheinen darunter die Adressfelder:

| Feld | Hinweis |
|------|---------|
| Straße | Straßenname ohne Hausnummer |
| Hausnummer | Hausnummer (Pflichtfeld wenn Straße befüllt) |
| PLZ | Postleitzahl |
| Ort | Ortsname |
| Land | Dropdown mit Ländernamen (EU-Staaten, Schweiz, Vereinigtes Königreich, China) – Standard: Deutschland |

Alle Adressfelder sind optional. Ohne Adresse erscheint auf dem PDF nur der Name – wie bisher.

**Im PDF-Adressblock** erscheinen dann:
```
Max Mustermann
Musterstraße 42
12345 Berlin
```
(Auslandszeile nur wenn Land ≠ DE)

### Neuen Kunden anlegen

Wenn du den Gelegenheitskunden in Zukunft häufiger benötigst, klicke neben dem Kundenfeld auf **„+"** → Name und Adresse des Einmalkunden stehen schon im Neuanlage-Formular (der Name im Feld „Firmenname“, bei Privatkunden dort in Vor- und Nachname verschieben). Nach dem Speichern ist der neue Stammdatensatz direkt im Kundenfeld ausgewählt, das Dokument gehört dann zu diesem Kunden. Frühere Dokumente mit dem Einmalkunden (z. B. das Angebot) bleiben unverändert.

### Für alle Dokumenttypen

Einmalkunden funktionieren in **Rechnungen, Angeboten, Aufträgen, Proforma-Rechnungen und Lieferscheinen** gleich. Wird aus einem Dokument ein Folgedokument erstellt (z. B. Angebot → Rechnung), werden Name und Adresse automatisch übernommen.

---

## Eingangsrechnung erfassen

1. **Rechnungen → Eingang → „+ Neu"** (manuell) oder **„Importieren"** (aus PDF/XML)
2. Lieferant wählen, Betrag und Positionen eingeben
3. Optional: jeder Position direkt eine **Kategorie** zuweisen (Spalte „Konto") – der USt-Satz wird dabei automatisch aus der Kategorie übernommen. Haben mehrere Positionen unterschiedliche Kategorien, schlägt RechnungsFee beim Bezahlen automatisch eine Splitbuchung vor, damit keine Kategorie verloren geht.
4. Ist der Lieferant nicht im Stamm (Freitext-Modus), erscheint ein optionales Adressfeld inkl. **Land-Auswahl** – wichtig für die richtige Kategorie bei Auslandslieferanten
### Original und Erfassungsblatt

Eine Eingangsrechnung ist das Dokument deines Lieferanten. RechnungsFee erzeugt dafür deshalb **kein eigenes Rechnungs-PDF** und verschickt sie nicht:

- **Original:** Ist die Rechnung des Lieferanten angehängt (Import oder unter **Beleg** hochgeladen), öffnest du sie in der Beleg-Zeile mit **„Ansehen / Drucken“** – eine XRechnung in der lesbaren Ansicht. **„Speichern“** legt die Datei selbst ab.
- **Erfassungsblatt:** Der Knopf **„📄 Erfassungsblatt“** in der Aktionsleiste zeigt ein internes Blatt mit den erfassten Daten – Lieferant als Rechnungssteller, deine Firma als Empfänger, Rechnungsnummer des Lieferanten, interne Nummer, Positionen, Summen und Zahlungsstand. Es steht immer zur Verfügung, mit oder ohne angehängtes Original, z. B. für die Ablage. Es trägt den Vermerk „kein Originalbeleg“, enthält keine Bankdaten und wird nicht archiviert. Das gilt auch für Lieferantengutschriften.

5. Ohne Kategorie an den Positionen: Rechnungsdatum vor dem 01.10.2026 – wird spätestens beim **Bezahlen** zugewiesen. Ab dem 01.10.2026 bereits bei der **Finalisierung** Pflicht (Vorsteuerabzug nach Soll-Prinzip, siehe [Auswertungen & Export](Auswertungen-und-Export#vorsteuerabzug-nach-soll-prinzip-ab-01102026))

### Wareneinkäufe aus der EU

Für Warenlieferungen von Lieferanten aus anderen EU-Ländern kommt es auf die USt-IdNr des Verkäufers an:

| Kategorie | Wann? | Vorsteuer |
|---|---|---|
| **Wareneinkauf EU** | Verkäufer hat eine gültige USt-IdNr (innergemeinschaftlicher Erwerb, §1a UStG) | 100 % abziehbar (Reverse Charge) |
| **Wareneinkauf EU (ohne USt-IdNr)** | Verkäufer hat keine USt-IdNr (z. B. EU-Kleinunternehmer-Äquivalent, Privatperson) – Rechnung enthält ausländische USt | nicht abziehbar |

Sitzt der Lieferant in der EU und ist noch eine unspezifische Kategorie gewählt, zeigt RechnungsFee einen Hinweis. Ist im Lieferantenstamm keine USt-IdNr hinterlegt, weist der Hinweis direkt auf „Wareneinkauf EU (ohne USt-IdNr)" hin statt auf die reguläre EU-Kategorie.

### Drittland-Einkäufe (Alibaba, Amazon/Ebay, DHL-Zoll)

Für Wareneinkäufe aus Nicht-EU-Ländern (z. B. China) gibt es eigene Kategorien, je nachdem ob die Rechnung bereits USt ausweist:

| Kategorie | Wann? | Vorsteuer |
|---|---|---|
| **Wareneinkauf Drittland (USt bereits in Rechnung)** | Marktplatz-Bestellung (Amazon/Ebay), Rechnung zeigt schon 19 % USt (IOSS-Verfahren) | 100 % abziehbar |
| **Wareneinkauf Drittland (ohne USt)** | Direktimport (z. B. Alibaba), keine USt auf der Rechnung | nicht abziehbar |
| **Zoll / Einfuhrabgaben** | Zollanteil einer DHL-Nachforderung | nicht abziehbar |
| **Einfuhrumsatzsteuer (Zoll/DHL)** | EUSt-Anteil einer DHL-Nachforderung | 100 % abziehbar, meldet automatisch KZ 62 in der UStVA |

> **Zoll/DHL gehört auf eine eigene Rechnung.** Der Zoll-Dienstleister (meist DHL) stellt die Einfuhrabgaben immer separat in Rechnung, nie zusammen mit der Warenrechnung des Verkäufers – daher als eigene Eingangsrechnung mit eigenem Lieferanten erfassen, nicht als zusätzliche Position auf der Warenrechnung.

Sitzt der Lieferant außerhalb der EU und ist noch eine der unspezifischen Wareneinkauf-Kategorien gewählt, zeigt RechnungsFee einen Hinweis auf die passendere Drittland-Kategorie. Werden „Zoll / Einfuhrabgaben" bzw. „Einfuhrumsatzsteuer" zusammen mit einer anderen Kategorie beim gleichen USt-Satz auf derselben Rechnung verwendet, warnt RechnungsFee zusätzlich – diese Kombination würde beim Bezahlen sonst in einer Buchung zusammengefasst.

### Dienstleistungen aus dem Ausland einkaufen (Reverse Charge)

Kaufst du eine Dienstleistung von einem ausländischen Anbieter (z. B. Google Ads, AWS, Beratung, aber auch Software-Abos wie Anthropic/Claude oder OpenAI), verlagert sich die Steuerschuld nach §13b UStG zu dir: Die Rechnung kommt **ohne USt**, du schuldest sie selbst und ziehst sie gleichzeitig als Vorsteuer ab (Rechnungsbetrag = Nettobetrag, USt wird von RechnungsFee automatisch draufgerechnet).

| Kategorie | Wann? | UStVA |
|---|---|---|
| **EU-Dienstleistungen (§13b Abs. 1)** | Anbieter in einem anderen EU-Land ansässig | KZ 46/47, Vorsteuer 67 |
| **Drittland-Dienstleistungen (§13b Abs. 2)** | Anbieter außerhalb der EU ansässig (z. B. USA) | KZ 84/85, Vorsteuer 67 |
| **Bauleistungen / §13b Abs. 2** | Bauleistungen, Gebäudereinigung, Sicherheitsdienste, Metalllieferungen – auch von inländischen Anbietern | KZ 84/85, Vorsteuer 67 |

§13b Abs. 1 gilt gesetzlich nur für Anbieter aus dem übrigen Gemeinschaftsgebiet (EU) – ein Drittland-Anbieter (USA etc.) fällt stattdessen unter Abs. 2, genau wie Bauleistungen. Der Rechenweg (Rechnungsbetrag = Netto, USt wird aufgeschlagen und gleichzeitig als Vorsteuer abgezogen) ist bei allen drei Kategorien identisch, nur die gemeldete Kennziffer unterscheidet sich zwischen EU (46/47) und den beiden Abs.-2-Fällen (84/85). Bei „EU-Dienstleistungen" und „Drittland-Dienstleistungen" entscheidet der Sitz des Anbieters, welche der beiden Kategorien richtig ist.

### Privater Anteil bei §13b (ab v0.7.16)

Nutzt du eine solche Leistung teilweise privat (z. B. ein Software-Abo zur Hälfte), trägst du in der Eingangsrechnung unter **Aufteilen** den privaten Anteil in Prozent ein und lässt die Kategorie auf „Privatentnahme“. Das Feld erscheint, wenn eine §13b-Kategorie gewählt ist. Dasselbe Feld gibt es im Journal im Fenster „Neue Buchung“, wenn du dort einen §13b-Sonderfall wählst. Wie das Feld allgemein funktioniert, steht unter [Ausgaben aufteilen](#ausgaben-aufteilen-ab-v0716).

Nach § 13b Abs. 5 UStG schuldest du die Umsatzsteuer auch für den privaten Teil **voll**, die Vorsteuer bekommst du nur für den betrieblichen Teil. Beispiel: 18 € netto, 19 %, 50 % privat:

| | Wert |
|---|---|
| KZ 46 / 47 (Bemessungsgrundlage / Steuer) | 18,00 € / 3,42 € |
| KZ 67 (Vorsteuer) | 1,71 € |
| EÜR: Betriebsausgabe | 9,00 € |
| EÜR: Zeile 17 (Umsatzsteuer auf den privaten Teil) | 1,71 € |

Beim Bezahlen wird die Zahlung in zwei Buchungen aufgeteilt: der betriebliche Teil auf die §13b-Kategorie, der private Teil als **Privatentnahme** mit seiner Steuer, aber ohne Vorsteuer. Beide Teile werden nur gemeinsam storniert oder korrigiert. In der EÜR steht die Steuer auf den privaten Teil in Zeile 17, weil die Differenz zur Vorsteuer tatsächlich ans Finanzamt geht (Zeile 58). Das Ergebnis ist dasselbe wie beim früheren Weg über eine unentgeltliche Wertabgabe.

> **DATEV-Export:** Der betriebliche Teil geht mit BU-Schlüssel **94** (§ 13b mit Vorsteuerabzug) in den Buchungsstapel, der private Teil als Privatentnahme gegen das Bankkonto mit BU-Schlüssel **95** (§ 13b ohne Vorsteuerabzug). DATEV bucht die Steuer auf den privaten Teil damit selbst. Nur bei 7 % gibt es keinen passenden Schlüssel: Dort fehlt die Steuer auf den privaten Teil im Buchungsstapel, und der Export nennt Betrag und Belegnummer für dein Steuerbüro.

### Ausgaben aufteilen (ab v0.7.16)

Manche Belege gehören nur teilweise auf eine Kategorie. Typische Fälle:

- **Bewirtung:** 70 % sind abziehbar, 30 % gehören auf „Bewirtungskosten (nicht abzugsfähig)“. Die Vorsteuer ist trotzdem voll abziehbar.
- **Telefon / Internet:** z. B. 20 % private Nutzung. Dieser Teil ist eine Privatentnahme, die Vorsteuer darauf entfällt.

Statt jede Position von Hand zu teilen, trägst du unter **Aufteilen** einen Prozentsatz und eine Kategorie ein. Beim Bezahlen bucht RechnungsFee jede Zahlungsbuchung zweimal: den Hauptteil auf die Kategorie der Rechnung und den Anteil auf die gewählte Kategorie. Das gilt für alle Positionen, Kategorien und Steuersätze des Belegs (7 %, 19 %, steuerfreies Trinkgeld …). Rundungsreste bleiben im Hauptteil, die Summe passt immer zum Beleg.

| Kategorie des Anteils | Vorsteuer auf den Anteil |
|---|---|
| **Privatentnahme** (Standard, wenn du keine Kategorie wählst) | keine, die gezahlte Steuer ist Teil der Entnahme |
| eine Ausgaben- oder Anlagekategorie | wie bei dieser Kategorie eingestellt (Bewirtung: voll) |

Die Vorsteuer nach dem Soll-Prinzip (UStVA ab Rechnungsdatum) wird gleich gemindert. In der EÜR erscheinen beide Teile unter ihren Kategorien. Im DATEV-Export geht der Privatanteil brutto ohne Steuerschlüssel auf das Privatkonto, ein Anteil auf eine Aufwandskategorie mit ihrem üblichen Vorsteuerschlüssel. Beide Teile werden nur gemeinsam storniert oder korrigiert.

**Ab Werk:** „Bewirtungskosten“ ist auf 30 % „Bewirtungskosten (nicht abzugsfähig)“ voreingestellt, weil geschäftliche Bewirtung nur zu 70 % abziehbar ist (§ 4 Abs. 5 Nr. 2 EStG). Bewirtest du deine eigenen Mitarbeiter (z. B. Betriebsfeier), ist das voll abziehbar: dann im Beleg auf 0 setzen. In der EÜR steht der nicht abziehbare Teil in Zeile 63 gesondert und zählt nicht in die Summe.

**Voreinstellung je Kategorie:** Unter Stammdaten → Kategorien öffnest du bei der Kategorie das 💬 und trägst die Aufteilung dort ein, z. B. bei „Bewirtungskosten“ 30 % auf „Bewirtungskosten (nicht abzugsfähig)“. Das geht auch bei den mitgelieferten Kategorien. Wählst du die Kategorie in einer Eingangsrechnung oder im Journal, ist die Aufteilung schon ausgefüllt und lässt sich für den einzelnen Beleg ändern oder auf 0 setzen. Das Feld **Aufteilen** erscheint nur bei einer Kategorie mit Voreinstellung oder bei §13b, sonst bleibt das Formular wie gewohnt.

Schnellbuchungen und Buchungsvorlagen übernehmen die Voreinstellung der Kategorie (siehe [Kategorien → Aufteilung voreinstellen](Kategorien#aufteilung-voreinstellen-ab-v0716)), direkt gebuchte Vorlagen seit v0.7.17. Ein eigenes Feld dafür haben die Vorlagen nicht. Ein Skontoabzug beim Bezahlen wird nicht mit aufgeteilt, er bleibt beim Hauptteil.

(Issue #617, Wunsch von wonsen)

---

## Rechnung importieren (PDF / ZUGFeRD / XRechnung / Scan)

<!-- screenshot: Import-Workflow mit amber-markierten Feldern -->

1. **„Importieren"** klicken → Datei wählen (PDF, XML oder Foto)
2. RechnungsFee erkennt automatisch: Lieferant, Datum, Betrag, Positionen, USt
3. Erkannte Felder werden vorausgefüllt (amber markiert = niedrige Konfidenz → prüfen)
4. Originaldatei wird automatisch als Beleganhang gespeichert
5. **„Rechnung erstellen"** öffnet das Formular und daneben das Original zur Kontrolle – bei einer XRechnung in der lesbaren Ansicht, bei einem PDF das PDF selbst. Dieses Kontrollfenster bleibt vor RechnungsFee, während du im Formular tippst, und lässt sich frei verschieben (seit v0.7.16; vor anderen Programmen liegt es nicht, und es verschwindet mit dem Hauptfenster, wenn du RechnungsFee minimierst)

### Unterstützte Formate

| Format | Erkennung | Hinweis |
|--------|-----------|---------|
| **ZUGFeRD / Factur-X** | ✅ Vollautomatisch | Strukturierte E-Rechnung im PDF eingebettet |
| **XRechnung (UBL/CII)** | ✅ Vollautomatisch | XML-Datei direkt importieren |
| **PDF (maschinenlesbar)** | ✅ Automatisch | Texterkennung aus PDF-Textlayer |
| **PDF (gescannt) / Foto** | ✅ Mit Tesseract OCR | Kassenbons, Handy-Fotos, eingescannte Rechnungen |
| **POS-Kassenbon** | ✅ Automatisch | Erkennt Kassenbon-Layout (Beleg-Nr., USt-Tabelle) |

**Gutschriften eines Lieferanten:** Ist die E-Rechnung eine Gutschrift (ZUGFeRD/XRechnung mit Rechnungsart 381 oder UBL-Gutschrift), übernimmt der Import sie nicht als Rechnung (ab v0.7.17). Stattdessen erscheint ein Hinweis mit der Nummer der Rechnung, auf die sie sich bezieht. Öffne diese Eingangsrechnung, lege über **„↩ Gutschrift“** die [Gutschrift](#gutschriften) an und hänge die Datei dort als Beleg an. Vorher wurde eine solche Gutschrift als zu zahlende Rechnung übernommen.

**Prüfung der Pflichtangaben (ab v0.7.17):** Weist eine E-Rechnung Umsatzsteuer aus, prüft der Import, ob die Angaben für den Vorsteuerabzug nach § 14 Abs. 4 UStG in der XML stehen: Name und Anschrift von Lieferant und Empfänger, Steuernummer oder USt-IdNr. des Lieferanten, Rechnungsnummer, Rechnungsdatum, Leistungsdatum oder -zeitraum, Bezeichnung und Menge der Leistung, Steuersatz sowie Entgelt und Steuer je Satz. Außerdem rechnet er Steuer und Summen nach und vergleicht den Empfänger mit deinen Stammdaten. Fehlt etwas oder passt etwas nicht, erscheint ein Hinweis. Übernehmen kannst du die Rechnung trotzdem. Bitte den Lieferanten in dem Fall um eine berichtigte Rechnung. Maßgeblich für den Vorsteuerabzug ist der XML-Teil, nicht das sichtbare PDF.

- Ohne ausgewiesene Steuer (z. B. Rechnung eines Kleinunternehmers) wird nicht geprüft, dort gibt es keine Vorsteuer.
- Bis 250 € brutto gelten die Erleichterungen der Kleinbetragsrechnung (§ 33 UStDV): Empfänger, Steuernummer, Rechnungsnummer und Leistungsdatum sind dann nicht nötig.
- Geprüft werden nur diese Pflichtangaben, keine vollständige technische Prüfung nach XRechnung/EN 16931 (Issue #663).

### E-Rechnungen lesbar anzeigen

Eine XRechnung ist eine reine XML-Datei, und auch in einer ZUGFeRD-PDF stecken die maßgeblichen Daten in der eingebetteten XML. Mit **„Lesbar anzeigen“** zeigt RechnungsFee diese Daten als übersichtliche Seite (seit v0.7.14):

- Rechnungsdaten (Nummer, Datum, Fälligkeit, Leistungszeitraum, Leitweg-ID, Bestellnummer)
- Verkäufer und Käufer mit Anschrift, USt-IdNr./Steuernummer und Kontakt
- Positionen, Nachlässe und Zuschläge, Steuer je Satz, Summen bis zum Zahlbetrag
- Zahlungsangaben (IBAN, Verwendungszweck, Zahlungsbedingungen), Bemerkungen, eingebettete Anhänge

Oben steht das Ergebnis einer **Rechenprüfung**: Ergeben die Positionen, Nachlässe, Steuer und Summen nicht dieselben Beträge wie angegeben, wird die Abweichung genannt. Eine Prüfung nach den offiziellen XRechnung-Regeln (KoSIT-Validator) ersetzt das nicht.

Zu finden ist die Ansicht:

| Wo | Knopf |
|----|-------|
| Eingangsrechnung mit XML-Beleg | „🧾 Lesbar anzeigen“ unter dem Beleg |
| Importdialog (ZUGFeRD/XRechnung erkannt) | „🧾 Lesbar anzeigen“ neben dem Format; bei einer XRechnung auch automatisch nach „Rechnung erstellen“ |
| Rechnungspostfach, XML-Anhang | „Lesbar“ (der Knopf „XML“ zeigt die Rohdaten) |
| Eigene Rechnung an einen ZUGFeRD-Kunden | „Daten ansehen“ neben ZUGFeRD ✓ |
| Eigene Rechnung an einen öffentlichen Auftraggeber | „Ansehen“ neben „XRechnung (XML)“ |

Bei eigenen Rechnungen zeigt die Ansicht, was tatsächlich verschickt wurde (archivierte XRechnung bzw. die XML im versendeten PDF). Wurde noch nichts verschickt, zeigt sie den aktuellen Stand, ohne etwas zu archivieren.

Inhalte fremder Dateien werden dabei nur als Text dargestellt, nie als Webseite ausgeführt.

### OCR für gescannte Belege und Kassenbons

Kassenbons, Handy-Fotos und eingescannte Rechnungen enthalten keinen digitalen Text – RechnungsFee nutzt dafür **Tesseract OCR**, um den Text zu erkennen.

**Tesseract muss einmalig installiert sein** (wird beim Erststart geprüft):

| Betriebssystem | Installation |
|----------------|-------------|
| 🪟 **Windows** | Automatisch durch den Installer |
| 🐧 **Linux (install.sh)** | Wird beim Installationsskript angeboten |
| 🐧 **Linux (manuell)** | `sudo apt install tesseract-ocr tesseract-ocr-deu` |
| 🍎 **macOS** | `brew install tesseract tesseract-lang` |

Fehlt Tesseract, erscheint im Import-Dialog ein Hinweis mit dem passenden Installationsbefehl. Alle anderen Formate (ZUGFeRD, maschinenlesbare PDFs) funktionieren ohne Tesseract.

→ Tipps für bessere Scan-Ergebnisse: [Belege scannen & OCR](Belege-scannen-und-OCR)

---

## Rechnungen aus dem Mailpostfach übernehmen

Kommen deine Eingangsrechnungen per Mail, kann RechnungsFee die Anhänge direkt aus dem Postfach holen – kein Speichern und erneutes Hochladen mehr. Ab v0.7.4.

### Einrichten

**Einstellungen → Unternehmen → Tab „E-Mail" → Rechnungspostfach (IMAP)**

| Feld | Hinweis |
|------|---------|
| Rechnungspostfach aktivieren | Blendet unter Eingangsrechnungen den Button „📬 Postfach" ein |
| IMAP-Server, Port | z. B. `imap.example.de`, Port **993** (SSL/TLS) oder **143** (STARTTLS) |
| Benutzername, Passwort | Zugangsdaten des Postfachs; bei Gmail ein **App-Passwort** |
| Ordner | Aus welchem Ordner abgerufen wird – Standard `INBOX` (Posteingang) |
| Beim Start automatisch abrufen | Ruft das Postfach einmal bei jedem Start von RechnungsFee ab (Standard aus) |
| Während RechnungsFee läuft abrufen | Ruft das Postfach zusätzlich alle 15, 30 oder 60 Minuten im Hintergrund ab (Standard: nicht automatisch). Neue Rechnungen zeigt das [Dashboard](Dashboard). Fehler beim Hintergrundabruf (z. B. kein Netz) erscheinen nicht als Meldung, sondern erst beim Abruf von Hand |
| Selbstsigniertes Zertifikat akzeptieren | Nur für einen vertrauenswürdigen eigenen Mailserver; Zertifikat wird beim ersten Abruf gemerkt, wie beim [SMTP-Versand](E-Mail-Versand) |

Nach dem Speichern prüft **„Verbindung testen"** Anmeldung und Ordner – ohne etwas im Postfach zu verändern.

> **Tipp:** Am besten ein eigenes Postfach oder einen eigenen Ordner nur für Eingangsrechnungen verwenden (z. B. per Weiterleitung oder Filterregel im Mailprogramm). Dann landen dort keine privaten Mails.

> **Microsoft-Konten** (Outlook.com, Microsoft 365) werden noch nicht unterstützt – dort ist eine OAuth-Anmeldung vorgeschrieben. Eine Lösung über ein Thunderbird-Add-on ist geplant.

### Abrufen und übernehmen

1. **Rechnungen → Eingang → „📬 Postfach"** öffnen (die Zahl zeigt offene Einträge)
2. **„Postfach abrufen"**:
   - PDF- und XML-Anhänge (auch ZUGFeRD/XRechnung) **neuer** Mails landen in der **Importliste** – geprüft werden nur Mails, die seit dem letzten Abruf eingegangen sind
   - im Postfach ändert sich beim Abruf **nichts** (auch nicht der Gelesen-Status)
   - bereits bekannte Anhänge (schon in der Liste oder schon als Beleg vorhanden) werden nicht doppelt angeboten
3. Pro Eintrag:
   - **„Ansehen"** – Datei öffnen
   - **„Übernehmen"** – startet den gewohnten [Import](#rechnung-importieren-pdf--zugferd--xrechnung--scan): Daten prüfen, speichern, die Datei wird als Beleg angehängt. Danach öffnet sich das Postfach automatisch wieder für die nächste Rechnung.
   - **„Verwerfen"** – für Anhänge, die keine Rechnung sind (AGB, Werbung). Sie werden beim nächsten Abruf nicht erneut angeboten.

### Was passiert mit den Mails?

| Aktion | Mail im Postfach |
|--------|------------------|
| Abrufen | bleibt unverändert im Posteingang bzw. im eingestellten Ordner |
| Übernehmen | wandert in den Unterordner **„RechnungsFee → verarbeitet"** (wird beim ersten Mal angelegt, z. B. als `INBOX.RechnungsFee.verarbeitet`). Hat eine Mail mehrere Anhänge, wird sie verschoben, sobald keiner mehr offen ist. |
| Verwerfen | bleibt im Posteingang |
| kein PDF/XML-Anhang | bleibt unberührt im Posteingang |

Der Ordner liegt **auf dem Mailserver** – du siehst ihn in jedem Mailprogramm und Webmail und kannst Mails jederzeit zurückverschieben.

> **Ordner nicht zu sehen?** Manche Mailprogramme lesen die Ordnerliste nur beim Start ein. Dann erscheint „RechnungsFee → verarbeitet" erst nach einem **Neustart des Mailprogramms** (oder nach „Ordnerliste aktualisieren"/„Abonnieren", je nach Programm).

**Automatisch gebucht oder angelegt wird nichts** – jede Rechnung prüfst du selbst, genau wie beim Einzelimport.

---

## Offene Verbindlichkeiten

**Seitenleiste → Verbindlichkeiten**

Zeigt alle unbezahlten Eingangsrechnungen auf einen Blick, sortiert nach Fälligkeitsdatum (früheste zuerst) – mit Lieferant, Rechnungsdatum, Fälligkeit, Skonto-Frist und Restbetrag.

Zwei Kopfkacheln fassen zusammen: **Offene Verbindlichkeiten gesamt** und **Diese Woche fällig** (Anzahl + Summe der Rechnungen, deren Fälligkeitsdatum in den nächsten 7 Tagen liegt – der Zahlungsvorschlag für die nahe Zukunft).

Über die Filterbuttons lässt sich die Liste eingrenzen:

| Filter | Zeigt |
|--------|-------|
| **Alle** | Alle offenen Eingangsrechnungen |
| **Überfällig** | Fälligkeitsdatum liegt in der Vergangenheit (rot markiert) |
| **Diese Woche fällig** | Fälligkeitsdatum in den nächsten 7 Tagen |
| **Skonto noch möglich** | Skonto-Frist ist noch nicht abgelaufen (grün markiert) |

Ein Klick auf eine Zeile öffnet die jeweilige Eingangsrechnung direkt zum Buchen der Zahlung.

---

## Zahlung buchen

1. Rechnung öffnen → **„Zahlung buchen"**
2. Betrag, Datum, Zahlungsart (Bar / Karte / PayPal / Überweisung) wählen – über dem Datumsfeld stehen drei Schnellauswahl-Knöpfe (**Heute** / **Rechnungsdatum** / **Leistungsdatum**, letzterer nur wenn ein Leistungszeitraum hinterlegt ist); die zuletzt genutzte Auswahl wird für den nächsten Zahlungsdialog vorausgewählt. Auch die Zahlungsart steht beim nächsten Mal auf der zuletzt gebuchten (außer „Privat bezahlt“)
3. Bei Eingangsrechnungen: Kategorie auswählen (oder Splitbuchung auf mehrere Kategorien)
4. **„Bestätigen"**

Die Rechnung wechselt den Status: `offen → teilweise → bezahlt`

### Teilzahlungen
Mehrere Zahlungen auf eine Rechnung möglich. Der Restbetrag wird automatisch berechnet. Hat die Rechnung mehrere Steuersätze oder [Kategorie je Position](#kategorie-je-position), wird jede Teilzahlung nach dem noch offenen Betrag je Satz bzw. Kategorie verteilt.

**Aufteilung selbst festlegen (ab v0.7.16):** Bei einer Ausgangsrechnung mit mehreren Steuersätzen oder Kategorien gibt es im Fenster „Zahlung kassieren“ den Link **„Aufteilung anpassen“**. Er zeigt je Satz bzw. Kategorie den noch offenen Betrag und den Vorschlag von RechnungsFee. Die Beträge kannst du ändern, zum Beispiel wenn der Kunde ausdrücklich nur bestimmte Positionen bezahlt hat. Die Summe muss dem Zahlungsbetrag entsprechen, und keine Gruppe kann mehr bekommen, als in ihr noch offen ist. Gebucht wird direkt mit deiner Aufteilung, ein Storno entsteht nicht. Eine spätere Zahlung verteilt RechnungsFee wieder automatisch auf das, was noch offen ist. Bei Rechnungen mit Differenzbesteuerung (§ 25a) bleibt es bei der automatischen Verteilung.

### Zahlung korrigieren (Datum / Betrag)

Passiert bei der Zahlungsbuchung ein Tippfehler oder Zahlendreher (falsches Datum, falscher Betrag oder falsche Zahlungsart), lässt sich das direkt korrigieren:

1. Rechnung öffnen → im Abschnitt **„Verknüpfte Journalbuchungen"** bei der betreffenden Zahlung auf das **Stift-Symbol** klicken
2. Datum, Betrag und/oder Zahlungsart anpassen → **„Speichern"**

**Zahlung zurücknehmen:** Trägst du als Betrag **0** ein, nimmt RechnungsFee die Zahlung nach einer Rückfrage komplett zurück: Es bucht nur ein Storno, keine neue Zahlung. Die Rechnung ist danach um diesen Betrag wieder offen, die Kasse wird berichtigt, und eine Bank-Transaktion aus dem Bank-Import kann wieder neu zugeordnet werden.

**Zahlungsart ändern (z. B. Karte statt Bar):** Das Storno läuft mit der alten Zahlungsart, die Neubuchung mit der neuen. Die Kasse wird dadurch automatisch berichtigt: Eine versehentlich als Bar gebuchte Karteneinnahme wird wieder aus der Kasse genommen, eine versehentlich als Bar gebuchte Kartenzahlung an einen Lieferanten geht an die Kasse zurück. Beim Wechsel auf eine Bar-Ausgabe prüft RechnungsFee, ob genug in der Kasse ist. Zahlungen aus dem Bank-Import behalten ihre Zahlungsart – war die Zuordnung falsch, hebst du sie im Bank-Import auf.

Anders als bei normalen Journalbuchungen ([5-Minuten-Fenster](Journal-und-Buchungen#buchung-bearbeiten-5-minuten-fenster)) gibt es hier **kein** Korrekturfenster – Rechnungs-Zahlungen sind von der ersten Sekunde an unveränderlich (GoBD). Jede Korrektur läuft daher immer über eine automatische Storno- und Neubuchung im Journal, unabhängig davon wie kurz die Buchung zurückliegt. Beide Buchungen bleiben sichtbar – das ist gewollt und GoBD-konform (Nachvollziehbarkeit).

Die Stornobuchung erhält das **Datum der Originalzahlung**, nicht das heutige Datum – korrigiert wird eine fehlerhafte Erfassung, heute ist kein Geld geflossen. Die Neubuchung erhält das Datum aus dem Dialog. Liegt die Originalzahlung in einem bereits gemeldeten UStVA-Zeitraum, ändert sich dadurch dieser Zeitraum; die UStVA dafür muss dann berichtigt werden. Echte Rückzahlungen bitte nicht hierüber, sondern als eigene Buchung mit dem tatsächlichen Datum erfassen.

**Einschränkungen:**
- Bereits stornierte oder korrigierte Zahlungen lassen sich kein zweites Mal korrigieren (dafür jeweils eine neue Zahlung buchen)
- Der neue Betrag darf den Restbetrag der Rechnung nicht übersteigen – und bei [Kategorie je Position](#kategorie-je-position) nicht den Anteil der jeweiligen Kategorie
- Zahlungen auf stornierten Rechnungen können nicht mehr korrigiert werden
- Bei Split-Zahlungen muss jede Position einzeln korrigiert werden
- §25a-Differenzbesteuerungs-Zahlungen können hier nicht korrigiert werden – bitte stornieren und neu buchen

Das Rechnungsdokument selbst (Positionen, Beträge, Rechnungsnummer) bleibt davon unberührt und unveränderlich – korrigiert wird ausschließlich die Zahlungsbuchung im Journal.

### Anzeige von Korrektur-Ketten

Original-Buchung, Storno und ggf. neue korrigierte Buchung gehören zu einer **Buchungsgruppe** (→ [Journal & Buchungen](Journal-und-Buchungen#buchungsgruppen)). Im Abschnitt „Verknüpfte Journalbuchungen" wird eine solche Kette standardmäßig **eingeklappt** als eine Zeile mit dem aktuellen Stand angezeigt – mit einem Badge wie **„korrigiert (3)"** oder **„storniert (2)"**. Per Klick auf den Pfeil lässt sich die Kette aufklappen und alle Einzelbuchungen ansehen. Einzelbuchungen ohne Korrektur werden unverändert wie bisher angezeigt.

---

## Skonto

<!-- screenshot: ZahlungsDialog mit grüner Skonto-Hinweis-Box -->
<!-- screenshot: PDF-Ausschnitt mit Skonto-Zeile und zwei QR-Codes -->

Wenn auf der Rechnung Skonto hinterlegt ist und das Zahlungsdatum **innerhalb der Skonto-Frist** liegt, erscheint im Zahlungs-Dialog eine **grüne Hinweis-Box**:

> „2% Skonto verfügbar (bis 03.06.2026) – Netto: 98,00 € statt 100,00 €"

Buttons:
- **„Skonto anwenden"** → Betrag wird auf den reduzierten Wert gesetzt, Skonto als eigener Journaleintrag gebucht
- **„Ohne Skonto"** → Vollbetrag bleibt

**Auf der Rechnung** erscheint eine Skonto-Zeile: `2% Skonto bei Zahlung bis 03.06.2026: 98,00 €`

**Giro-Code mit Skonto:** zwei QR-Codes nebeneinander – links Skonto-Betrag, rechts Vollbetrag.

**Automatische Erkennung beim Bank-Import:** Überweist der Kunde selbstständig genau den Skonto-Betrag (Rechnungsbetrag abzüglich des hinterlegten Skontos) innerhalb der Skonto-Frist, erkennt RechnungsFee das beim Bank-CSV-Import automatisch und bucht die Rechnung direkt als vollständig bezahlt – inklusive korrektem Skonto-Journaleintrag. Ein manueller Eingriff ist dafür nicht nötig. Zahlt der Kunde einen davon abweichenden (z. B. gerundeten) Betrag, bleibt es bei einer Teilzahlung – die Differenz lässt sich über **Forderungsausfall** ausbuchen. Siehe [Bank-Import → Zahlungsabgleich](Bank-Import#zahlungsabgleich-mit-rechnungen).

---

## Rabatt

RechnungsFee unterstützt Rabatte auf zwei Ebenen: pro Position und auf die gesamte Rechnung. Identisch verfügbar auch bei [Angeboten](Angebote), [Aufträgen](Auftraege) und [Proforma-Rechnungen](Proforma-Rechnungen).

### Positionsrabatt

In der Positionstabelle gibt es für jede Zeile ein **Rabatt %-Feld** (rechts neben dem Einzelpreis):

| Spalte | Bedeutung |
|--------|-----------|
| Einzelpreis | Normalpreis pro Stück (wie eingegeben) |
| Rabatt % | Prozentualer Abschlag auf den Einzelpreis dieser Position |
| USt % | Steuersatz – wird auf den rabattierten Preis angewendet |

Der Rabatt wird erst auf die berechnete Summe sichtbar – so bleibt der ursprüngliche Preis nachvollziehbar:

```
Webdesign-Paket   1 Stück   800,00 €   →  800,00 €  (Gesamtpreis)
  10 % Rabatt                           −  80,00 €
                                        ─────────
                                           720,00 €  (in Summe)
```

**Tipp:** Das Feld leer lassen entspricht 0 % (kein Rabatt). Es reicht, nur die Positionen mit einem Rabatt auszufüllen.

### Rechnungsrabatt

Mit dem Feld **„Rechnungsrabatt"** (über dem Skonto-Feld) lässt sich ein pauschaler Abschlag auf die gesamte Rechnungssumme vergeben, z. B. für Mengen- oder Treuerabatte.

Über den Toggle rechts neben dem Label wählst du den Eingabemodus:

| Modus | Eingabe | Beispiel |
|-------|---------|---------|
| **%** | Prozentualer Abschlag | `5` → 5 % vom Gesamtbetrag |
| **€** | Fixer Bruttobetrag | `50` → 50,00 € Abzug vom Gesamtbetrag |

> **Hinweis:** Der Festbetrag (€) ist immer ein **Bruttobetrag** – unabhängig davon, ob die Rechnung als Netto- (B2B/ZUGFeRD) oder Bruttorechnung (Privatkunden) ausgestellt wird. Der Gesamtbetrag sinkt um exakt den eingegebenen Wert.

**Beispiel mit Prozent:**
```
Position 1   500,00 €
Position 2   300,00 €
─────────────────────
Zwischensumme   800,00 €
5 % Rabatt     − 40,00 €
─────────────────────
Gesamtbetrag    760,00 €
```

**Beispiel mit Festbetrag:**
```
Position 1   500,00 €
Position 2   300,00 €
─────────────────────
Zwischensumme   800,00 €
Abzug          − 50,00 €
─────────────────────
Gesamtbetrag    750,00 €
```

Der Rechnungsrabatt wird **nach** dem Positionsrabatt angewendet – beide können kombiniert werden.

### Darstellung auf dem PDF

**Art.-Nr.-Spalte:** Wenn mindestens eine Position einen Artikelcode hat, erscheint ganz links in der Positionstabelle eine eigene Spalte „Art.-Nr.". Positionen ohne Artikelcode zeigen dort eine leere Zelle. Die Beschreibungsspalte verkleinert sich entsprechend.

```
Art.-Nr.   Beschreibung          Menge  Einzelpreis  USt   Netto
ART-0042   Webdesign-Paket         1     800,00 €   19 %  800,00 €
           Logo-Design             1     200,00 €   19 %  200,00 €
```

**Positionsrabatt:** Für jede rabattierte Position erscheint eine kleine Unterzeile:

```
Art.-Nr.   Beschreibung          Menge  Einzelpreis  USt   Netto
ART-0042   Webdesign-Paket         1    800,00 €    19 %  800,00 €
           10 % Rabatt                                    −80,00 €
```

Im Summenblock wird bei einem Rechnungsrabatt zusätzlich eine Zwischensumme ausgewiesen. Bei Prozentrabatt erscheint „Rabatt X %", bei Festbetrag „Abzug":

```
Zwischensumme    800,00 €
Abzug           − 50,00 €
Gesamtbetrag    750,00 €
```

### Buchhaltung

- Rabatte reduzieren den **Nettobetrag** und damit die USt-Bemessungsgrundlage – die USt wird immer auf den Preis **nach** Rabatt berechnet.
- In der EÜR fließt der tatsächlich vereinnahmte Betrag ein (nach Skonto und Rabatt).

### E-Rechnung (ZUGFeRD/XRechnung)

- **Positionsrabatt:** steckt bereits im Positionsbetrag der E-Rechnung.
- **Rechnungsrabatt:** steht seit v0.7.14 als Nachlass auf Belegebene in der E-Rechnung, je Steuersatz ein Eintrag mit dem Grund „Rabatt X %“ bzw. „Rabatt“. Positionssumme, Nachlass, Steuer und Zahlbetrag stimmen auf den Cent mit dem PDF überein. Vorher fehlte der Rechnungsrabatt in der E-Rechnung, dort stand der Betrag ohne Rabatt.
- In einer **Schlussrechnung** gilt der Rechnungsrabatt nur für die Leistung, nicht für die abgezogenen Abschlagsrechnungen (→ [Abschlagsrechnungen](Abschlagsrechnungen)).
- **Ohne USt-IdNr.** (z. B. als Kleinunternehmer) steht deine Steuernummer zusätzlich als Verkäuferkennung in der E-Rechnung (ab v0.7.17). Die Steuernummer allein zählt für Prüfprogramme nicht als Kennung (Regel BR-CO-26).
- **Gutschrift:** ist in der E-Rechnung als Gutschrift gekennzeichnet (Rechnungsart 381) mit positiven Beträgen und verweist auf die korrigierte Rechnung (ab v0.7.17). Vorher stand sie als Rechnung mit negativen Beträgen darin.
- **„ZUGFeRD ✓“ in der Detailansicht** erscheint ab v0.7.17 nur, wenn die PDF die E-Rechnung (XML) wirklich enthält. Sonst steht dort „ohne XML“ mit dem Grund. Häufig fehlen Steuernummer bzw. USt-IdNr., Straße, PLZ oder Ort in den Unternehmensdaten. Diese Angaben werden beim Finalisieren mit der Rechnung festgeschrieben, Nachtragen wirkt deshalb erst bei neuen Rechnungen. Wurde das Original schon ohne XML gespeichert (erster Druck oder Versand), bleibt es so, auch alle Kopien. Eine neue Rechnung mit XML bekommst du dann über Storno und Ersatzrechnung. Vorher zeigte das Häkchen nur, dass ZUGFeRD beim Kunden eingeschaltet ist.
- **Prüfen mit dem KoSIT-Validator:** RechnungsFee erzeugt die E-Rechnung im XRechnung-Format. Der Validator verlangt dafür Telefon und E-Mail in deinen Unternehmensdaten sowie eine E-Mail-Adresse beim Kunden. Fehlen sie, meldet er Fehler (BR-DE-6, BR-DE-7, PEPPOL-EN16931-R010/R020).

---

## Einleitungs- und Schlusstext

Rechnungen, Angebote, Aufträge, Proforma-Rechnungen und Lieferscheine können einen **Einleitungstext** (vor der Positionstabelle) und einen **Schlusstext** (nach Summenblock/Zahlungshinweis, vor den Notizen) enthalten. Typische Verwendung Einleitung: Anrede, Bezug auf ein Angebot. Typische Verwendung Schluss: Verabschiedung, Hinweis auf Anhänge, Dank.

**Eingangsrechnungen** bekommen weder die Standardtexte noch die Anrede – sie bilden das Dokument deines Lieferanten ab, ein „Vielen Dank für deinen Auftrag“ gehört dort nicht hinein.

### Eigener Standardtext je Dokumenttyp

**Einstellungen → Unternehmen → Tab „Funktionen"**

Unter dem Skonto-Block und dem [eigenen Zahlungshinweis](Unternehmen-einrichten#zahlungshinweis) liegen „Einleitungstext für Rechnung" und „Schlusstext für Rechnung" – das ist der Basistyp, immer sichtbar. Sobald eine der Optionen Lieferscheine, Angebote, Aufträge oder Proforma aktiviert ist, erscheint darunter ein eigenes Textfeld-Paar für genau diesen Dokumenttyp.

> **Kein Durchreichen zwischen Typen.** Ein leeres Angebots-Feld übernimmt *nicht* den Rechnungstext – jeder Dokumenttyp hat seinen eigenen, unabhängigen Standard. Bleibt er leer, erscheint auf diesem Dokumenttyp einfach kein Standardtext (außer dem eingebauten Vorlage-1-Satz, siehe unten).
>
> **Ausnahme Abschlagsrechnung:** Sind Abschlagsrechnungen eingeschaltet, gibt es auch für sie ein eigenes Textfeld-Paar. Bleibt ein Feld leer, gilt der Text der Rechnung, so wie vor diesem Feld.

### Pro Dokument überschreiben

Im jeweiligen Formular (Rechnung, Angebot, Auftrag, Proforma) gibt es die Felder **„Einleitungstext"** und **„Schlusstext"**. Ein dort eingetragener Text ersetzt den Standard für genau dieses eine Dokument.

> **Leer lassen = Standard des Dokumenttyps gilt.** Ein leeres Feld überschreibt den Standard *nicht* – der hinterlegte Standardtext bleibt aktiv.

### Markdown-Formatierung

Beide Textfelder unterstützen einfache Textformatierung. Über jedem Feld gibt es eine kleine Formatierleiste: Text markieren und **F** (fett) oder *K* (kursiv) anklicken – oder Strg+B bzw. Strg+I drücken. Ein zweiter Klick nimmt die Formatierung wieder weg. Unter dem Feld zeigt eine Vorschau, wie der Text im PDF erscheint. Die Zeichen kannst du auch weiterhin selbst tippen:

| Syntax | Ergebnis |
|--------|----------|
| `**Lieber Kunde**` | **Fettschrift** |
| `*vielen Dank*` | *Kursivschrift* |
| Zeilenumbruch mit Enter | Neuer Absatz im PDF |

**Beispiel Einleitungstext:**

```
**Liebe Frau Muster,**

vielen Dank für Ihr Vertrauen. Bezug nehmend auf unser Angebot vom 01.06.2026
stellen wir Ihnen folgende Leistungen in Rechnung:
```

### Vorlage 1 (Grün)

In der grünen Vorlage (Vorlage 1) ersetzt der Einleitungstext den eingebauten Standardsatz „Vielen Dank für Dein Vertrauen…" – dieser eingebaute Satz erscheint **nur noch auf Rechnungen**, nicht mehr auf Angeboten, Aufträgen oder Proforma-Rechnungen ohne eigenen Text. Die persönliche Anrede (Standard „Hallo Vorname Nachname,") steht bei allen Dokumenttypen immer davor – Wortlaut einstellbar, siehe [Anrede](Unternehmen-einrichten#anrede). In Vorlage 0 erscheint eine Anrede nur, wenn du dort einen Satz einträgst. Der Schlusstext hat in Vorlage 1 keinen eigenen eingebauten Satz; er steht mit einer Leerzeile Abstand bündig unter dem Bank-Block (gleiche Breite und Position wie die Box).

---

## PDF erstellen & versenden

In der Rechnungsdetailansicht unterscheidet RechnungsFee zwischen Entwurf und finalisierten Rechnungen:

### Entwurf

| Aktion | Beschreibung |
|--------|-------------|
| **Vorschau** | Generiert ein PDF zur Ansicht – kein Original wird gespeichert, kein `ausgegeben`-Flag gesetzt |

Beträgt der Gesamtbetrag einer Rechnung, Gutschrift oder Abschlagsrechnung genau **0,00 €**, fragt RechnungsFee vor dem Finalisieren nach (ab v0.7.16). So fällt ein versehentlich leerer Betrag auf, bevor die Rechnung ihre Nummer bekommt. Ist die Nullrechnung gewollt (z. B. unentgeltliche Leistung), klickst du „Trotzdem finalisieren“.

### Finalisierte Rechnung

| Aktion | Beschreibung |
|--------|-------------|
| **👁 Ansehen** | Öffnet das aktuelle PDF in einem separaten Fenster – ohne Druckdialog, ohne Statusänderung. Setzt weder `ausgegeben` noch speichert es ein Original. Nützlich um schnell nachzuschauen wie das Dokument aussieht. |
| **Drucken** | Öffnet das PDF zum Drucken. Beim **ersten Klick** wird das Original-PDF gespeichert und der Button wechselt auf „Kopie drucken" |
| **Kopie drucken** | Lädt das gespeicherte Original und legt ein rotes KOPIE-Wasserzeichen diagonal darüber – Inhalt identisch zum Original |
| **✉️ Mail senden** (SMTP aktiv) | Öffnet den Compose-Dialog mit vorausgefülltem Empfänger, Betreff, Text und PDF-Anhang. Beim **ersten Versand** wird das Original gespeichert; danach wird die Kopie gesendet (Buttontext: „Kopie senden"). Möchte ein Kunde die Rechnung nach dem Postversand noch einmal per Mail, entfernst du im Dialog den Haken **„Als Kopie kennzeichnen“** – dann geht das gespeicherte Original unverändert erneut raus, ohne Wasserzeichen. Der Verlauf vermerkt „Original erneut“ bzw. „Kopie“. Bei Thunderbird und dem Mailprogramm erscheint derselbe Haken nach Klick auf „Kopie senden“. |
| **✉️ Mail senden** (ohne SMTP) | Lädt das PDF automatisch herunter (zählt wie „Drucken" als erste Ausgabe → Original wird gespeichert) und öffnet danach das OS-Mailprogramm (mailto:) mit vorausgefülltem Empfänger/Betreff/Text – die heruntergeladene PDF-Datei musst du selbst manuell anhängen. Details: [Dokumente per E-Mail senden](E-Mail-Versand#voraussetzung-smtp-einrichten) |
| **ZUGFeRD** | Strukturierte E-Rechnung (nur bei aktiviertem ZUGFeRD-Kunden) – das sichtbare PDF nutzt die unter Einstellungen gewählte Vorlage (z. B. „Sandra grün“) |

> **Warum Original speichern?** Der Inhalt einer Rechnung kann sich nach der Finalisierung nicht mehr ändern – aber Stammdaten wie Firmenname oder Bankverbindung können es. Das gespeicherte Original friert den Zustand beim ersten Ausdruck ein, sodass alle Kopien immer identisch zum tatsächlich versendeten Dokument sind.

**KOPIE-Wasserzeichen abschalten (ab v0.7.18):** Unter **Einstellungen → Rechnungsvorlagen → „Erneute Ausgabe als KOPIE kennzeichnen“** legst du fest, ob erneute Ausgaben das Wasserzeichen bekommen. Ab Werk ist der Haken gesetzt (Verhalten wie oben). Nimmst du ihn heraus, geht beim erneuten Drucken, beim PDF und bei allen Mailwegen immer das gespeicherte Original unverändert raus. Die Knöpfe heißen dann weiter „Drucken“ und „Mail senden“, und beim Versand über Thunderbird oder das Mailprogramm entfällt die Rückfrage. Im SMTP-Dialog ist der Haken „Als Kopie kennzeichnen“ nach der Einstellung vorbelegt und lässt sich im Einzelfall ändern. Rechtlich ist das in Ordnung: Ein inhaltlich identisches Mehrstück derselben Rechnung löst keine doppelte Steuer aus (Abschnitt 14c.1 Abs. 4 UStAE). Der [Verlauf](#verlauf-was-wann-mit-dem-dokument-passiert-ist) hält jede Ausgabe fest.

### Versand-Nachweis

Nach dem ersten Drucken oder Mailen zeigt das Detail-Panel unter **„Original versandt"** Datum und Uhrzeit des Versands – z. B. `16.06.2026 10:30`. Das ist praktisch als schneller Nachweis wenn ein Kunde behauptet, das Dokument nicht erhalten zu haben, ohne dafür im Mailprogramm suchen zu müssen.

> **Hinweis:** Ob die Mail tatsächlich im „Gesendet"-Ordner des Mailprogramms landet, hängt vom Anbieter ab. Gmail und Outlook speichern gesendete Mails automatisch; bei anderen Anbietern oder eigenen Servern ist das nicht garantiert. Der Zeitstempel in RechnungsFee ist der zuverlässige Nachweis.

### Verlauf: was wann mit dem Dokument passiert ist

Jedes Drucken, PDF-Öffnen und jeder Mailversand wird festgehalten, nicht nur der erste. Du siehst das an drei Stellen:

- **Rechnungsliste:** Die Spalte **„Versand“** zeigt, wie das Dokument zuletzt rausging: 🖨️ gedruckt bzw. PDF geöffnet, ✉️ per Mail (SMTP) gesendet, 📤 an Thunderbird oder das Mailprogramm übergeben, – noch nicht. Fährst du mit der Maus darüber, siehst du Datum, Uhrzeit und Empfänger. Mit **„Noch nicht versendet“** neben dem Statusfilter blendest du alles aus, was schon rausging. Praktisch, wenn du mehrere Rechnungen nacheinander verschickst.
- **Detailansicht:** Unter **„Verlauf“** stehen alle Ereignisse des Dokuments, neueste zuerst, mit Empfänger, Betreff und ob es das Original oder eine Kopie war. Mahnungen zu dieser Rechnung erscheinen hier ebenfalls.
- **Kunden- und Lieferantenstamm:** Der Reiter **„Verlauf“** zeigt alles, was du diesem Kunden bzw. Lieferanten geschickt hast, über alle Dokumente hinweg (Rechnungen, Angebote, Aufträge, Proforma, Lieferscheine, Gutschriften, Mahnungen).

**Was „übergeben“ bedeutet:** Beim Versand über SMTP weiß RechnungsFee, dass die Mail rausging („Per Mail gesendet“). Bei Thunderbird oder dem Standard-Mailprogramm öffnet RechnungsFee nur das Mailfenster. Ob du dort auf „Senden“ klickst, sieht RechnungsFee nicht, deshalb heißt der Eintrag „An Thunderbird übergeben“ bzw. „An das Mailprogramm übergeben“.

**Dokumente von vor dem Verlauf:** Für sie gibt es keinen nachträglich erfundenen Verlauf. Bereits ausgegebene Dokumente bekommen einen Eintrag „Ausgegeben (Weg nicht erfasst)“ mit dem bekannten Zeitpunkt der ersten Ausgabe, bereits versendete Mahnungen einen Eintrag „Mahnung versendet“.

**Datenschutz:** Anonymisierst du einen Kunden oder Lieferanten, entfernt RechnungsFee dessen Mailadressen und Betreffzeilen aus dem Verlauf. Dass ein Dokument gedruckt oder versendet wurde, bleibt am Dokument sichtbar.

### ZUGFeRD-Anhänge (rechnungsbegleitende Dokumente)

Optionales Feature, aktivierbar unter **Einstellungen → Unternehmen → Funktionen** („ZUGFeRD-Anhänge aktivieren"). Damit lassen sich rechnungsbegleitende Dokumente – z. B. ein Stundennachweis oder ein Vertrag – direkt an eine Ausgangsrechnung anhängen. Beim ZUGFeRD-Export werden sie automatisch mit in die PDF/A-3 eingebettet, statt separat verschickt werden zu müssen – und zwar doppelt (ab v0.7.11):

| Wo | Für wen |
|----|---------|
| Als eigene Datei im PDF-Container | Menschen: im PDF-Viewer unter der **Büroklammer** (Anhänge) direkt zu öffnen |
| In der XML (`AdditionalReferencedDocument`, Base64) | Software: Buchhaltungs-/ERP-Systeme, die nur die XML auslesen |

Die XML verweist per `URIID #ef=<Dateiname>` auf die eingebettete Datei (Factur-X-Konvention). Tragen zwei Anhänge denselben Dateinamen, wird der zweite automatisch eindeutig benannt (z. B. `nachweis-2.pdf`). Bereits gedruckte oder versendete Rechnungen behalten ihr archiviertes Original.

- Anhänge lassen sich nur bei **Entwürfen** hinzufügen oder entfernen – nach dem Finalisieren bleibt die Rechnung wie jedes andere versendete Dokument unveränderlich.
- Erlaubte Dateitypen: PDF, JPEG, PNG, TIFF (dieselben wie beim Eingangsrechnungs-Beleg).
- Ohne ZUGFeRD-Kunden (siehe [Stammdaten](Stammdaten)) hat das Feature keine sichtbare Wirkung, da nur ZUGFeRD-Rechnungen ein eingebettetes XML besitzen, in das sich Anhänge einbetten lassen.

→ SMTP einrichten und Vorlagen konfigurieren: [Dokumente per E-Mail senden](E-Mail-Versand)

---

## XRechnung für öffentliche Auftraggeber (ab v0.7.11)

Behörden, Kommunen und andere öffentliche Stellen nehmen Rechnungen meist nur als **XRechnung** an – eine reine XML-Datei, die du in ihr Rechnungsportal hochlädst (z. B. ZRE/OZG-RE des Bundes oder das Portal des Landes). Zugestellt wird sie dort über die **Leitweg-ID** des Auftraggebers.

### Einrichten

1. **Einstellungen → Unternehmen → Funktionen** → „Öffentliche Auftraggeber (XRechnung mit Leitweg-ID)" einschalten. Solange der Schalter aus ist, ändert sich nirgends etwas.
2. In den Unternehmensdaten müssen **Telefon, E-Mail und IBAN** eingetragen sein – die XRechnung verlangt sie.
3. Beim Kunden **„Öffentlicher Auftraggeber"** anhaken und die **Leitweg-ID** eintragen (siehe [Stammdaten](Stammdaten#kunden)). Eine E-Mail-Adresse beim Kunden ist ebenfalls Pflicht. ZUGFeRD/E-Rechnung wird dabei automatisch eingeschaltet – eine USt-IdNr. braucht die Behörde nicht.

Die Leitweg-ID teilt dir der Auftraggeber mit, meist in der Bestellung. Sie hat die Form `991-33333TEST-33` (Grobadressierung – optional Feinadressierung – zweistellige Prüfziffer). RechnungsFee prüft Format und Prüfziffer, Tippfehler fallen also sofort auf.

### Rechnung erstellen und ausgeben

Die Rechnung erfasst du wie jede andere. Beim **Finalisieren** prüft RechnungsFee, ob alle Pflichtangaben da sind (Telefon, E-Mail, IBAN, Leitweg-ID, E-Mail des Kunden) und nennt fehlende konkret – sonst würde das Portal die Rechnung später ablehnen.

| Datei | Bedeutung |
|-------|-----------|
| **XRechnung (XML)** | Das ist die Rechnung. Button **„⬇ XRechnung (XML)"** in der Detailansicht → im Rechnungsportal hochladen |
| PDF | Sichtkopie zum Ansehen, Drucken und Mitschicken – ohne eingebettete XML |

- Per **Mail** (SMTP, Thunderbird oder Mailprogramm) gehen beide Dateien mit, die XML zuerst.
- Die Leitweg-ID steht in der XML als Käuferreferenz (BT-10), statt der sonst verwendeten Kundennummer.
- Beim ersten Speichern oder Versenden wird die XML als **Original archiviert** (GoBD). Spätere Abrufe liefern genau diese Datei, auch wenn sich Stammdaten danach ändern. Sie ist im GoBD-Export enthalten.
- [ZUGFeRD-Anhänge](#zugferd-anhänge-rechnungsbegleitende-dokumente) stecken in der XML mit drin.
- Für alle anderen Firmenkunden bleibt es bei der gewohnten ZUGFeRD-PDF mit eingebetteter XML (eine Datei).

> Der Versand über das Peppol-Netz ist nicht enthalten – das Hochladen ins Portal machst du selbst.

---

## Storno

1. Rechnung öffnen → **„Stornieren"**
2. Begründung auswählen:

| Schnellauswahl | Beschreibung |
|----------------|-------------|
| Doppelt ausgestellt | Rechnung wurde versehentlich zweimal erstellt |
| Falsche Adresse | Empfänger oder Rechnungsadresse war falsch |
| Kundenwiderspruch | Kunde hat die Rechnung reklamiert oder storniert |
| Sonstiges… | Freitexteingabe |

3. **„Stornieren"** – der Button ist erst aktiv wenn eine Begründung gewählt wurde.

**Was passiert im Hintergrund:**
- Die Rechnung wird als `Storniert` markiert und ist nicht mehr bearbeitbar
- Hat die Rechnung bereits gebuchte Zahlungen, werden automatisch **GoBD-konforme Gegenbuchungen** im Journal erstellt
- Eine eigene **Stornorechnung-Nummer** wird aus dem Nummernkreis `STORNO-YY####` vergeben (z. B. `STORNO-260001`)
- Im Detail-Panel erscheinen **Storniert am**, **Stornorechnung-Nr.** und die **Stornobegründung**; „Fällig bis" wird ausgeblendet

> **Hinweis:** Ein Storno ist **irreversibel**. Die ursprüngliche Rechnung bleibt im System erhalten (GoBD-Anforderung).

### Stornorechnung-PDF

Nach dem Storno stehen im Detail-Panel diese Aktionen zur Verfügung:

| Aktion | Beschreibung |
|--------|-------------|
| **👁 Original ansehen** | Zeigt die **Original-Rechnung** (vor dem Storno) – zur Dokumentation und als Vergleich |
| **👁 Stornorechnung ansehen** | Zeigt die Stornorechnung nur zur Ansicht, ohne Druck |
| **🖨️ Stornorechnung drucken** | Generiert die Stornorechnung als druckfertiges PDF |
| **✉️ Stornorechnung senden** | Sendet die Stornorechnung per E-Mail an den Kunden |

Das **Stornorechnung-PDF** enthält:
- Titel **„Stornorechnung STORNO-260001"** – eigene Stornorechnung-Nummer
- Kopfzeile mit Stornodatum und (gedimmt) Originaldatum
- Bezugszeile: *„Stornierung zu Rechnung RE-260042 vom …"* mit Originalrechnung-Nr.
- Stornobegründung
- Alle Positionen mit **negativen Mengen** und **negativen Beträgen**
- Kein Zahlungsblock, keine Unterschrift (da die Stornorechnung keine Zahlungsaufforderung ist)

### Nummernkreis anpassen

Das Format der Stornorechnung-Nummern lässt sich unter **Einstellungen → Nummernkreise → Stornorechnungen** anpassen. Standardformat: `STORNO-YY####` → `STORNO-260001`.

→ Formatoptionen für alle Nummernkreise: [Stammdaten → Nummernkreise](Stammdaten#nummernkreise)

### Ersatzrechnung erstellen

Bei einer stornierten Ausgangsrechnung erscheint im Detail-Panel der Button **„→ Ersatzrechnung erstellen"**.

- Legt eine neue Rechnung als **Entwurf** an – Kunde, Positionen (inkl. Rabatt, Skonto, §25a-Angaben, Einleitungstext) werden 1:1 übernommen
- Eigene, frische **Rechnungsnummer** aus dem normalen Nummernkreis – Zahlungsstatus und Journal-Bezug werden **nicht** übernommen, die Ersatzrechnung ist eigenständig unbezahlt
- Original und Ersatzrechnung werden beidseitig verknüpft: die stornierte Rechnung zeigt einen Link zur Ersatzrechnung, die Ersatzrechnung zeigt „Ersatz für RE-xxx" zurück zur stornierten Rechnung
- Der Entwurf lässt sich vor dem Finalisieren noch anpassen (z. B. falls sich Positionen geändert haben)

### Korrigierte Eingangsrechnung erfassen

Bei einer stornierten Eingangsrechnung heißt der Button **„→ Korrigierte Rechnung erfassen"**. Er legt einen Entwurf mit Lieferant, Positionen und Kategorie der stornierten Rechnung an. Rechnungsnummer des Lieferanten, Rechnungsdatum und Beleg der neuen Rechnung trägst du selbst ein. Beide Rechnungen sind wie bei der Ersatzrechnung verknüpft und erscheinen gemeinsam unter „🔗 Kette anzeigen". Eine eigene Stornorechnung als PDF gibt es bei Eingangsrechnungen nicht – den Storno-Beleg stellt der Lieferant aus. Das Erfassungsblatt zeigt Stornodatum und Grund.

**Kette im Blick behalten:** In der Rechnungsliste erscheint bei allen Rechnungen einer Ersatzrechnungs-Kette das Badge **„🔗 Kette anzeigen"** – ein Klick filtert die Liste auf genau die zusammengehörigen Dokumente (Original, ggf. mehrere aufeinanderfolgende Ersatzrechnungen), unabhängig vom Zahlungsstatus. Das funktioniert auch, wenn die Original-Rechnung nie bezahlt wurde.

Wurde bereits eine Zahlung gebucht (auf Original und/oder Ersatzrechnung), erscheinen die zugehörigen Journalbuchungen zusätzlich dokumentübergreifend in der [Buchungsgruppen-Anzeige](Journal-und-Buchungen#buchungsgruppen) – Original-Zahlung, Storno-Gegenbuchung und Ersatzrechnungs-Zahlung werden dort gemeinsam als eine Kette dargestellt.

---

## Rechnung duplizieren

Für Kunden, die unregelmäßig dieselben Leistungen beauftragen (für feste Intervalle gibt es die [Wiederkehrenden Rechnungen](Wiederkehrende-Rechnungen)):

1. Ausgangsrechnung öffnen (auch finalisiert oder storniert) → **„⧉ Duplizieren"**
2. Frage **„Positionen übernehmen?"** mit **Ja** oder **Nein** beantworten
3. RechnungsFee legt einen neuen **Entwurf** an und öffnet ihn direkt zum Bearbeiten

| Übernommen | Neu gesetzt | Nicht übernommen |
|---|---|---|
| Kunde bzw. Einmalkunden-Adresse, Rechnungs- und Lieferadresse, Einleitungs- und Schlusstext, Netto/Brutto, Steuerfall (ig. Lieferung, Reverse Charge, § 4 …), Skonto, Rechnungsrabatt – auf Wunsch die Positionen mit Artikel, Kategorie und Rabatt | Datum und Leistungsdatum (heute), Fälligkeit aus dem Zahlungsziel, neue Rechnungsnummer | Bestellnummer des Kunden, Bemerkung für die E-Rechnung, Notizen, Zahlungen, Anhänge |

Ohne Positionen enthält der Entwurf eine leere Zeile zum Ausfüllen. Anders als bei der Ersatzrechnung gibt es keine Verknüpfung zur Vorlage-Rechnung – das Duplikat ist eine ganz normale neue Rechnung.

---

## Gutschriften

Eine Gutschrift korrigiert oder erstattet eine bereits ausgestellte Rechnung – vollständig oder teilweise. Das funktioniert in beide Richtungen:

- **Kundengutschrift** – zu einer **Ausgangsrechnung**, z. B. bei einer Reklamation oder Rechnungskorrektur
- **Lieferantengutschrift** – zu einer **Eingangsrechnung**, z. B. bei einer Erstattung durch einen Lieferanten (etwa eine Amazon-Rückerstattung)

Beide funktionieren technisch identisch und teilen sich denselben Nummernkreis (`GS-YY####`) – im Folgenden ist der Einfachheit halber von „Rechnung" die Rede, gemeint ist aber immer die jeweilige Ausgangs- oder Eingangsrechnung.

### Gutschrift erstellen

1. Finalisierte Rechnung öffnen
2. **„↩ Gutschrift"** klicken
3. RechnungsFee legt automatisch an:
   - Eigene Gutschrift-Nummer (`GS-YY####`) – sie wird beim Finalisieren vergeben
   - Alle Positionen der Originalrechnung mit **negativen Mengen** (spiegelt die Rechnung)
   - Rechnungs- und Positionsrabatt sowie die Eingabeart (Netto/Brutto) der Rechnung – der Betrag entspricht also genau der Rechnung (ab v0.7.17; vorher fehlten Rabatte, und die Gutschrift ließ sich dann nicht finalisieren)
   - Status: **Entwurf** – noch bearbeitbar
4. Im Entwurf kannst du Positionen anpassen (z. B. nur einzelne Positionen gutschreiben)
5. **„Finalisieren"** → Gutschrift ist unveränderlich und kann erstattet werden

> **Betragslimit:** Die Summe aller Gutschriften zu einer Rechnung darf den Original-Bruttobetrag nicht überschreiten. RechnungsFee prüft das beim Speichern und Finalisieren.

### Rückerstattung buchen

Nach dem Finalisieren:

1. Gutschrift öffnen → **„Rückerstattung buchen"**
2. Betrag, Datum, Zahlungsart wählen
3. Bei einer Lieferantengutschrift zusätzlich die **Kategorie** bestätigen (wird aus den Original-Positionen vorausgefüllt, sofern dort bereits gesetzt)
4. **„Bestätigen"**

Die Gutschrift wechselt auf `bezahlt`. Erst jetzt gilt sie als vollständig abgeschlossen.

**Buchung im Journal:**
- Kundengutschrift: erscheint als **Einnahme mit negativem Betrag** (= Erlösminderung in der EÜR)
- Lieferantengutschrift: erscheint als **Ausgabe mit negativem Betrag** (= Aufwands-/Vorsteuerminderung in der EÜR bzw. UStVA)

Eine Bar-Rückerstattung wirkt sich entsprechend auf den Kassenstand aus: Bei einer Kundengutschrift **mindert** sie ihn (Geld fließt an den Kunden zurück), bei einer Lieferantengutschrift **erhöht** sie ihn (Geld fließt vom Lieferanten zurück).

**Bank-Import:** Eine per Überweisung eingehende oder ausgehende Erstattung wird beim [automatischen Zahlungsabgleich](Bank-Import#automatischer-abgleich-halbautomatik) ebenfalls erkannt – siehe dort.

### Mit Rechnung verrechnen

Statt eine tatsächliche Rückerstattung zu buchen, lässt sich eine finalisierte Gutschrift auch direkt mit einer anderen offenen Rechnung desselben Kunden bzw. Lieferanten gegenrechnen – ohne dass Geld fließt. Beispiel: Rechnung über 500 €, Gutschrift über 200 € → nach der Verrechnung bleiben 300 € offen.

1. Gutschrift öffnen – im Detailbereich erscheint automatisch eine Liste offener Rechnungen desselben Partners (sofern vorhanden)
2. Gewünschte Rechnung auswählen → **„Mit dieser Rechnung verrechnen"**

RechnungsFee verrechnet dabei automatisch den kleineren der beiden offenen Beträge. Reicht die Gutschrift nicht für die volle Rechnung, bleibt die Rechnung **teilweise bezahlt**; ist die Gutschrift größer als der Restbetrag der Rechnung, bleibt der Rest der Gutschrift weiterhin offen und lässt sich gegen eine weitere Rechnung verrechnen.

Es werden zwei Journal-Einträge gebucht (Zahlungsart „Verrechnung"): einer mindert den Erlös bzw. Aufwand der Gutschrift, der andere verbucht die Rechnung als bezahlt – beide ohne Auswirkung auf den Kassenstand.

> Diese Option steht nur für die reguläre Verrechnung mit einer normalen Rechnung zur Verfügung (nicht mit einer weiteren Gutschrift, einem Angebot, Auftrag oder Lieferschein) und nur zwischen Dokumenten derselben Richtung (Kundengutschrift ↔ Ausgangsrechnung, Lieferantengutschrift ↔ Eingangsrechnung).

### PDF der Gutschrift

Das PDF-Deckblatt zeigt **„Gutschrift"** statt „Rechnung" und enthält einen Hinweis auf die Originalrechnung:

> *„Gutschrift zu Rechnung RE-260042"*

Vor der Rückerstattung lässt sich die Gutschrift bereits drucken oder per Mail versenden – das Original wird dabei noch **nicht** archiviert und kein `ausgegeben`-Flag gesetzt. Erst beim ersten Druck oder Mailversand **nach** der Buchung der Rückerstattung wird das Original gespeichert (danach erscheinen Kopien mit KOPIE-Wasserzeichen).

### Teilgutschrift

Statt alle Positionen zu übernehmen, kannst du im Entwurf einzelne Positionen löschen oder Mengen anpassen. Beispiel: Rechnung über 3 Positionen → Gutschrift nur für Position 2.

Das Betragslimit gilt auch für Teilgutschriften: mehrere Teilgutschriften zur selben Rechnung dürfen in Summe den Originalbrutto nicht überschreiten.

### Gutschrift stornieren

Wenn eine Gutschrift fehlerhaft ist, kann sie (solange finalisiert und noch nicht erstattet) storniert werden:

1. Gutschrift öffnen → **„Stornieren"**
2. Begründung angeben
3. War die Gutschrift bereits erstattet, werden GoBD-konforme Gegenbuchungen im Journal angelegt (die Erlös- bzw. Aufwandsminderung wird rückgängig gemacht)

Nach dem Storno kann eine neue Gutschrift zur gleichen Rechnung erstellt werden.


---

## Lieferscheine

Lieferscheine dokumentieren die Übergabe von Waren oder die Erbringung einer Leistung – **ohne Preisausweis**. Sie werden anschließend mit einer Rechnung verknüpft.

> **Voraussetzung:** Lieferscheine müssen unter **Einstellungen → Unternehmen → „Lieferscheine aktivieren"** eingeschaltet werden. Danach erscheint **„Lieferscheine"** als eigener Menüpunkt in der Sidebar.

### Lieferschein erstellen

1. **Lieferscheine → „+ Neuer Lieferschein"**
2. Felder ausfüllen:

| Feld | Hinweis |
|------|---------|
| Lieferscheinnummer | Wird automatisch vergeben (`LS-YY####`) |
| Datum | Lieferdatum |
| Kunde | Aus Kundenliste wählen |
| Lieferadresse | Aus den beim Kunden hinterlegten Lieferadressen wählen |
| Positionen | Beschreibung, Menge, Einheit – **kein Preis** |
| Notizen | Optional |

3. **„Entwurf speichern"** oder **„Lieferschein erstellen"**

Das **PDF** enthält Positionen mit Menge und Einheit, die gewählte Lieferadresse sowie Felder für Empfangsbestätigung (Datum/Ort + Unterschrift Warenempfänger). Preise und Summen werden nicht ausgedruckt.

### Status

| Status | Bedeutung |
|--------|-----------|
| **Nicht abgerechnet** | Noch keine Rechnung erstellt |
| **Rechnungsentwurf** | Rechnung angelegt, noch Entwurf |
| **Abgerechnet** | Verknüpfte Rechnung ist finalisiert |

### Rechnung aus einem Lieferschein erstellen

1. Lieferschein im Detail-Panel öffnen
2. **„→ Rechnung erstellen"** klicken
3. RechnungsFee legt eine Ausgangsrechnung (Entwurf) mit allen Positionen des Lieferscheins an – Preise müssen im Entwurf noch ergänzt werden
4. Der Lieferschein wechselt auf Status **„Rechnungsentwurf"**

Im Detail des Lieferscheins erscheint danach ein Button mit der Rechnungsnummer (z. B. `→ RE-260042`). Klick öffnet die verknüpfte Rechnung direkt.

### Lieferschein aus einer Rechnung erstellen (Vorkasse-Workflow)

Beim **Vorkasse-Workflow** wird die Rechnung zuerst ausgestellt – der Lieferschein folgt erst nach Zahlungseingang:

1. Ausgangsrechnung erstellen und an den Kunden senden
2. Zahlung buchen
3. Ware liefern → Rechnung im Detail-Panel öffnen
4. **„→ Lieferschein erstellen"** klicken

RechnungsFee legt automatisch einen Lieferschein an:
- Alle Positionen werden übernommen (Menge, Einheit, Beschreibung)
- Preise erscheinen **nicht** auf dem Lieferschein-PDF
- Der Lieferschein ist direkt finalisiert (kein Entwurf)

Im Rechnungs-Detail erscheint danach ein Button mit der Lieferscheinnummer (z. B. `→ LS-260012`). Klick öffnet die Lieferscheinübersicht mit dem zugehörigen Lieferschein.

> **Hinweis:** Zu einer Rechnung kann nur **ein** Lieferschein auf diesem Weg erstellt werden. Der Button ist ausgegraut, sobald bereits ein Lieferschein existiert.

### Sammelrechnung aus mehreren Lieferscheinen

Mehrere Lieferscheine desselben Kunden lassen sich zu einer einzigen Rechnung zusammenfassen:

1. **Lieferscheine** in der Sidebar öffnen
2. Gewünschte Lieferscheine per Checkbox markieren (nur nicht-abgerechnete sind wählbar)
3. **„Sammelrechnung erstellen →"** klicken
4. Leistungszeitraum prüfen – wird aus frühestem und spätestem Lieferschein-Datum vorbelegt
5. Rechnungsdatum bestätigen → **„Sammelrechnung erstellen"**

> Alle markierten Lieferscheine müssen zum gleichen Kunden gehören. Bereits abgerechnete Lieferscheine sind nicht wählbar.

---

## Beleganhang

An Eingangsrechnungen kann ein Beleg (PDF, JPG, PNG, TIFF oder eine E-Rechnung als XML) angehängt werden:
- Drag & Drop auf die Rechnung oder **„Beleg hochladen"**
- Beim **Import** hängt RechnungsFee die importierte Datei automatisch als Beleg an, auch eine XRechnung als reine XML-Datei (seit v0.7.16). Sie bleibt unverändert das Original, eine PDF/A-Fassung gibt es dafür nicht. Andere XML-Dateien werden abgewiesen
- **„Ansehen / Drucken“** öffnet den Beleg im Anzeigefenster, dort kannst du ihn drucken (bei einer XRechnung in der lesbaren Ansicht)
- **„Speichern“** speichert die Originaldatei an einem Ort deiner Wahl
- Beides geht auch nach dem Finalisieren, das 🔒 sperrt nur Löschen und Ersetzen
- SHA256-Hash wird gespeichert (GoBD-Anforderung)

### Festgeschriebene Belege

Solange die Rechnung ein **Entwurf** ist, kannst du den Beleg entfernen oder durch eine andere Datei ersetzen – etwa wenn du versehentlich die falsche Datei gewählt hast.

Sobald die Rechnung **finalisiert** ist, ist der Beleg der archivierte Originalbeleg (GoBD). Er lässt sich dann weder löschen noch ersetzen, ein 🔒 ersetzt den Papierkorb. Darunter stehen Upload-Zeitpunkt und Prüfsumme (SHA-256) – damit lässt sich nachweisen, dass die Datei seitdem unverändert ist. Eine falsche Rechnung korrigierst du über ein Storno.

- Fehlt der Beleg noch, kannst du ihn auch nach dem Finalisieren anhängen.
- Angebote, Aufträge und Proforma-Rechnungen sind keine Buchungsbelege, ihr Beleg bleibt änderbar.
- Im Journal gilt dasselbe: nach dem Festschreiben der Buchung ist der Beleg gesperrt.

Nach der Rechnungsnummer des Lieferanten (externe Belegnummer) kannst du in der Rechnungsliste und im Journal suchen. In der Liste der Eingangsrechnungen steht sie als zweite Zeile („Lief.-Nr.“) unter der eigenen Nummer.

### PDF/A-Archivierung

Sobald du einen Beleg anhängst, erstellt RechnungsFee automatisch eine **PDF/A-3-Version** – ein genormtes Langzeitarchiv-Format, das garantiert, dass die Datei auch in 10 Jahren noch geöffnet werden kann.

Wenn die Archivdatei bereit ist, erscheint unter dem Dateinamen der Link **„✓ PDF/A-3 (GoBD-Archiv)"**. Ein Klick öffnet diese Version.

| Dateityp | PDF/A wann verfügbar |
|----------|----------------------|
| ZUGFeRD / XRechnung | sofort (sind bereits PDF/A-3) |
| Normales PDF, Scan, Foto | kurz nach dem Upload, im Hintergrund |

Die Originalversion bleibt immer erhalten und ist weiterhin über den Dateinamen erreichbar.


---

## Tastaturkürzel

| Kürzel | Aktion |
|--------|--------|
| **Strg + F** | Suchfeld auf der aktuellen Seite fokussieren (Rechnungen, Angebote, Kunden usw.) |
| **Strg + Shift + E** | Direkt zu Eingangsrechnungen springen |

> Die Kürzel funktionieren innerhalb der App – auch wenn gerade eine andere Seite geöffnet ist.
