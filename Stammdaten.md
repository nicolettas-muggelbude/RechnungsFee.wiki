# Stammdaten

---

## Kunden

Erreichbar über **Stammdaten → Kunden**.

| Feld | Hinweis |
|------|---------|
| Kundennummer | Wird automatisch vergeben (überschreibbar) |
| Firmenname / Name | Erscheint auf Rechnungen |
| Anrede | Frau / Herr / divers / keine Angabe – für die Platzhalter `{anrede}` und `{sehr_geehrte}` im [Anrede-Satz](Unternehmen-einrichten#anrede) (z. B. „Sehr geehrte Frau Grün,") |
| Eigene Anrede auf Dokumenten | Optional, z. B. „Liebe {vorname}," – ersetzt für diesen Kunden den Anrede-Satz aus den Unternehmenseinstellungen; dieselben Platzhalter möglich |
| Adresse | Für Rechnungsanschrift. Mit eingeschalteten **Adressvorschlägen** (Einstellungen → Unternehmen → Funktionen, ab v0.7.17) schlägt RechnungsFee beim Tippen Straße, PLZ und Ort vor (Deutschland, Österreich, Schweiz, Liechtenstein) und weist darauf hin, wenn der Ort nicht zur PLZ passt – speichern kannst du trotzdem. Die Daten kommen von openplzapi.org (Fremdanbieter, STÜBER SYSTEMS GmbH, Berlin; Lizenz ODbL), übertragen werden nur PLZ, Ort und Straße sowie wie bei jeder Internetabfrage die IP-Adresse. Beim Einschalten erklärt ein Hinweis, was an wen geht – aktiv wird die Funktion erst nach deiner Bestätigung |
| E-Mail | Für E-Mail-Versand |
| Telefon / Mobil | Zwei Felder, z. B. Festnetz und Handy (Mobil ab v0.7.16). Gilt auch bei Lieferanten. In der Detailansicht ist die Nummer anklickbar; das QR-Symbol daneben zeigt einen QR-Code, den du mit dem Handy scannst, um direkt anzurufen (ab v0.7.17) |
| Webseite | Optional (ab v0.7.16), z. B. „www.beispiel.de“ – in der Detailansicht öffnet ein Klick die Seite im Browser |
| USt-IdNr. / Steuernummer | Aktiviert automatisch ZUGFeRD (B2B), sobald Firmenname + Kennung ausgefüllt sind. Bei Kunden in Deutschland und im Drittland akzeptiert das Feld sowohl USt-IdNr. als auch Steuernummer. Bei EU-Kunden (außer Deutschland) ist zwingend eine gültige USt-IdNr. nötig – der Wert fließt unverändert in die Zusammenfassende Meldung für innergemeinschaftliche Lieferungen ein, eine Steuernummer wäre dort ungültig. RechnungsFee warnt bei EU-Kunden/Lieferanten, wenn das eingetragene Format nicht zum gewählten Land passt (z. B. Niederlande: NL + 9 Ziffern + B + 2 Ziffern); Link „Bei BZSt online prüfen (eVatR)" führt direkt zur amtlichen Online-Abfrage. Checkbox „Über BZSt bestätigt" hält mit Datum fest, dass die Nummer verifiziert wurde |
| Steuer-/Unternehmens-ID (Ausland) | Nur bei Drittland-Kunden sichtbar (z. B. Schweiz, GB) – Label passt sich dem Land an (z. B. „Schweizer UID-Nr."). Voraussetzung für die automatische Erkennung der Drittland-Dienstleistung (§3a Abs. 2 UStG) |
| z. Hd. | Ansprechpartner (erscheint auf Rechnung) |
| Skonto % / Frist | Kundenspezifischer Skonto – überschreibt den Unternehmens-Standard. Solange nichts eingetragen ist, steht der Standard grau im Feld |
| Zahlungsziel | Eigenes Zahlungsziel in Tagen, z. B. 90 Tage für Firmenkunden – überschreibt das Standard-Zahlungsziel aus den Unternehmensdaten (grau im Feld angezeigt). 0 = sofort fällig, leer = Standard. Gilt für neue Rechnungen und für Rechnungen aus Angebot, Auftrag, Abschlag und wiederkehrenden Vorlagen (hat die Vorlage ein eigenes Zahlungsziel, gilt dieses) |
| ZUGFeRD aktiv | Rechnung als strukturierte E-Rechnung (ZUGFeRD) ausgeben. Schaltet sich bei Firmenname + USt-IdNr./Steuernummer automatisch ein. Von Hand einschalten geht auch ohne Steuernummer und ohne Firmennamen – dann reichen Vor- und Nachname (z. B. Freiberufler als Kunde) plus Straße, PLZ und Ort |
| Öffentlicher Auftraggeber | Nur sichtbar, wenn unter Einstellungen → Unternehmen → Funktionen „Öffentliche Auftraggeber" aktiv ist (ab v0.7.11). Angehakt: Feld **Leitweg-ID** (Pflicht, Prüfziffer wird geprüft), E-Mail wird Pflicht, ZUGFeRD schaltet sich ein. Rechnungen gehen dann als XRechnung (XML) raus – siehe [XRechnung für öffentliche Auftraggeber](Rechnungen#xrechnung-für-öffentliche-auftraggeber-ab-v0711) |
| Verein / gemeinnützig | Für Vereins-Rechnungen |

### Weitere Adressen (Filialen, Lieferadressen)

Jedem Kunden können beliebig viele weitere Adressen hinterlegt werden – Filialen, Standorte, Lager oder Lieferadressen, getrennt von der Stammanschrift.

**Lieferadresse anlegen:** Kunden öffnen → Tab **„Lieferadressen"** → **„+ Lieferadresse"**

| Feld | Hinweis |
|------|---------|
| Bezeichnung | Interne Beschriftung (z. B. „Lager Berlin", „Filiale Nord") |
| Firma / Name | Optional – erscheint oben im Adressfeld statt Firma/Name aus den Stammdaten (z. B. eigene Gesellschaft einer Filiale); leer = aus den Stammdaten |
| z. Hd. | Ansprechpartner an dieser Adresse |
| E-Mail | Wird beim Versand vorgeschlagen, wenn die Adresse im Adressfeld des Dokuments steht (ab v0.7.11) |
| Straße / Nr., PLZ, Ort, Land | Lieferanschrift |
| Als Standard | Diese Adresse wird beim Lieferschein automatisch vorgeschlagen |

Lieferadressen stehen beim Erstellen eines Lieferscheins als Dropdown zur Auswahl und erscheinen im PDF-Kopf des Lieferscheins.

**Adressen im Dokument (ab v0.7.11):**

| Dokument | Adressfeld | Lieferadresse |
|----------|------------|---------------|
| Angebot | **Empfänger** – Stammanschrift oder eine Filiale | – |
| Auftrag, Proforma | **Rechnungsadresse** | **Lieferadresse** |
| Lieferschein | die **Lieferadresse** | – |
| Rechnung | **Rechnungsadresse** | **Lieferadresse** als eigene Angabe rechts |

Oben im Adressfeld steht der Name/die Firma der Adresse, falls eingetragen – sonst der Firmenname des Kunden (bei Privatkunden der Name) –, darunter Bezeichnung, z. Hd. und Anschrift. Beim Umwandeln wandern die Adressen mit: Die Rechnungsadresse kommt aus dem Auftrag, ohne Auftrag aus dem Angebot – in der Rechnung lässt sie sich noch ändern (z. B. Angebot an ein Einkaufszentrum, Rechnung an die Betreibergesellschaft).

Eine Lieferadresse, die noch in einem Dokument verwendet wird, lässt sich nicht löschen – RechnungsFee nennt dann die betroffenen Belegnummern.

---

### Dokumente aus dem Kundensatz erstellen

Im Detail-Panel eines Kunden stehen Schnell-Buttons bereit, um direkt ein neues Dokument für diesen Kunden zu erstellen – ohne die Seite wechseln und den Kunden manuell suchen zu müssen:

| Button | Erscheint wenn … |
|--------|-----------------|
| **+ Neue Rechnung** | immer sichtbar |
| **+ Neues Angebot** | Angebote in den Einstellungen aktiviert |
| **+ Neuer Auftrag** | Aufträge in den Einstellungen aktiviert |
| **+ Neue Proforma** | Proforma-Rechnungen in den Einstellungen aktiviert |
| **+ Neuer Lieferschein** | Lieferscheine in den Einstellungen aktiviert |

Ein Klick öffnet die jeweilige Seite mit dem Kunden bereits vorbelegt im Formular.

---

### Dokumente

Jedem Kunden können beliebig viele Dateien hinterlegt werden – z. B.:

- Handelsregisterauszug
- Gewerbeschein / Gewerbeanmeldung
- Vereinsbescheinigung nach § 4 Nr. 21 UStG (Steuerbefreiung)
- Freistellungsbescheid (gemeinnützige Vereine)
- Verträge, Rahmenvereinbarungen, AGBs
- Vollmachten, Auftragsbestätigungen

**Dokument hochladen:** Kunden in der Liste anklicken → Tab **„Dokumente"** → Bezeichnung eingeben (optional) → Löschdatum setzen (optional) → **„+ Dokument hochladen"**

Unterstützte Formate: PDF, JPEG, PNG, TIFF, WebP, Word (.doc/.docx)

Ein Klick auf den Dateinamen öffnet das Dokument direkt im Viewer. Bezeichnung und Löschdatum lassen sich nachträglich über **„Bearb."** anpassen.

#### Löschdatum (DSGVO Art. 5 Abs. 1 lit. e)

Jedem Dokument kann ein individuelles Löschdatum zugewiesen werden – als Erinnerung, dass die Datei nach Ablauf der Aufbewahrungsfrist zu löschen ist.

| Anzeige | Bedeutung |
|---------|-----------|
| Grauer Badge | Löschdatum in der Zukunft (> 30 Tage) |
| Gelber Badge | Löschdatum in ≤ 30 Tagen – bald fällig |
| Roter Badge + roter Rahmen | Löschdatum überschritten – Dokument sollte gelöscht werden |

> **Hinweis:** Das Löschdatum ist eine Erinnerungshilfe – RechnungsFee löscht Dokumente **nicht automatisch**. Die tatsächliche Löschung muss manuell erfolgen, damit versehentliches Löschen ausgeschlossen ist.

**Typische Aufbewahrungsfristen:**
- Verträge / Rahmenvereinbarungen: Laufzeit + 3 Jahre (Verjährungsfrist § 195 BGB)
- Steuerrelevante Unterlagen: 10 Jahre (§ 147 AO)
- Sonstige Geschäftsunterlagen: 6 Jahre (§ 257 HGB)
- Zugangsdaten / temporäre Dokumente: nach Übergabe sofort löschen

---

### Datenschutz (DSGVO)

Kunden in der Liste anklicken → **„Bearbeiten"** → ganz unten Abschnitt **„Datenschutz (DSGVO)"**. Dieselben Funktionen gibt es bei Lieferanten.

| Button | Wofür | Inhalt |
|--------|-------|--------|
| **📄 Datenauskunft (PDF)** | Auskunftsrecht (Art. 15 DSGVO) | Lesbares A4-Dokument: Stammdaten, alle Rechnungen mit Positionen, alle Journalbuchungen (bei Lieferanten ohne Journal) |
| **📥 Datenauskunft (JSON)** | Datenübertragbarkeit (Art. 20 DSGVO) | Dieselben Daten maschinenlesbar, zur Übernahme in ein anderes Programm |
| **✉️ Auskunft per Mail** (ab v0.7.11) | Auskunft direkt verschicken | Die PDF als Anhang mit vorformuliertem Text |
| **🗑 Anonymisieren (Art. 17)** | Recht auf Löschung | Löscht den Stammsatz und entfernt die Verknüpfung in Buchungen und Rechnungen |

#### Auskunft per Mail

Der Versand läuft über denselben Weg wie bei Rechnungen:

| Einstellung | Ablauf |
|-------------|--------|
| [SMTP](E-Mail-Versand) eingerichtet | Mail-Dialog mit Empfänger, Betreff und Text – alles änderbar, Versand direkt aus RechnungsFee |
| Thunderbird aktiviert | Thunderbird öffnet ein neues Mailfenster mit der PDF im Anhang |
| keins von beiden | Die PDF wird gespeichert und dein Standard-Mailprogramm geöffnet – die PDF dort als Anhang einfügen |

Vorgeschlagen wird die E-Mail-Adresse aus den Stammdaten. Abgeschickt wird bewusst immer von Hand und nie automatisch:

> **Identität prüfen:** Bevor du eine Auskunft verschickst, prüfe, ob die Anfrage wirklich von dieser Person stammt (Art. 12 Abs. 6 DSGVO). Kommt sie z. B. von einer unbekannten Mailadresse, frag lieber nach – sonst gehen die Daten im Zweifel an die Falschen.

Die Auskunft ist innerhalb eines Monats zu erteilen (Art. 12 Abs. 3 DSGVO). Der Standardtext nennt als Zwecke die Abwicklung der Geschäftsbeziehung und die gesetzlichen Aufbewahrungspflichten – ergänze ihn im Dialog, falls du die Daten für weitere Zwecke nutzt oder an Dritte (z. B. Steuerberatung) weitergibst.

#### Anonymisieren

Für Kunden oder Lieferanten, die Rechnungen oder Buchungen haben und deshalb nicht gelöscht werden können. Buchungen nach einem Tagesabschluss bleiben unverändert erhalten – die Aufbewahrungspflicht nach § 147 AO geht der Löschung vor. RechnungsFee zeigt nach dem Anonymisieren an, wie viele Einträge das betrifft.

- **Rechnungen** verlieren die Verknüpfung zum Stammsatz, der Name bleibt als Freitext darauf erhalten.
- **Kunden mit festgeschriebenen Buchungen** bleiben als leerer Datensatz „Anonymisierter Kunde #…“ stehen, weil die unveränderlichen Buchungen auf ihn verweisen. Name, Adresse, E-Mail, Telefon, Mobil, Webseite, Notizen, USt-IdNr. und Bescheinigungen werden gelöscht, Lieferadressen geleert, der Kunde deaktiviert. Ohne festgeschriebene Buchungen wird er vollständig gelöscht.
- **Lieferanten** werden gelöscht; festgeschriebene Buchungen behalten nur die interne Nummer ohne Stammdaten dahinter.
- **Hinterlegte Dokumente** (Verträge, Bescheinigungen) werden samt Datei entfernt.

---

### Netto- vs. Bruttorechnung
- Kunden **mit** USt-ID oder aktivem ZUGFeRD → **Nettorechnung** (Einzelpreise netto, USt separat)
- Kunden **ohne** USt-ID → **Bruttorechnung** (Einzelpreise brutto, enthaltene USt als Info)

---

## Lieferanten

Erreichbar über **Stammdaten → Lieferanten**.

Gleiche Felder wie Kunden, zusätzlich:
- **Standard-Kategorie** – wird beim Import von Eingangsrechnungen dieses Lieferanten vorgeschlagen

In der Detailansicht gibt es drei Reiter:

| Reiter | Inhalt |
|--------|--------|
| **Details** | Stammdaten |
| **Kontokorrent** | Eingangsrechnungen, Zahlungen darauf und offene Beträge (siehe [Kontokorrent](Kontokorrent)) |
| **Ausgaben** | Direkt gebuchte Ausgaben mit diesem Lieferanten (Journal, Split-Buchung, Buchungsvorlage) samt Summe; stornierte sind durchgestrichen. Sie stehen bewusst nicht im Kontokorrent, weil sie sofort bezahlt sind und nie eine offene Verbindlichkeit waren. |

Datenauskunft, Auskunft per Mail und Anonymisieren funktionieren wie bei Kunden – siehe [Datenschutz (DSGVO)](#datenschutz-dsgvo).

---

## Artikel

Erreichbar über **Stammdaten → Artikel**.

Artikel für Schnellauswahl in Rechnungspositionen. Artikel, Dienstleistungen und Fremdleistungen werden gemeinsam verwaltet und über den **Typ** unterschieden.

### Typen

| Typ | Bedeutung | Besondere Felder |
|-----|-----------|-----------------|
| **Artikel** | Handelsware, physische Produkte | EK-Preis, Hersteller, **Warengruppe** |
| **Dienstleistung** | Eigene Leistungen | **Servicegruppe** |
| **Fremdleistung** | Zugekaufte Leistungen (Subunternehmer) | EK-Preis, Lieferant (Pflicht), **Fremdleistungsgruppe** |

### Felder

| Feld | Hinweis |
|------|---------|
| Artikelnummer (automatisch) | Wird immer automatisch vergeben (`ART-####`) und intern für Suche und Verknüpfungen genutzt. Nicht im Formular sichtbar |
| Artikelcode | Deine **eigene Artikelnummer** als freier Text (z. B. `PR-4711`), optional, bei allen Typen. Ist etwas eingetragen, erscheint diese Nummer statt `ART-####` in der Artikelliste, im Artikeldetail, bei der Artikelauswahl im Rechnungsformular, in der Inventurliste und – bei eingeschalteter Spalte – auf den Dokumenten (→ [Artikelnummern auf Dokumenten](Rechnungen#artikelnummern-auf-dokumenten-spalte-art-nr)) |
| Bezeichnung | Erscheint als Positions-Beschreibung auf der Rechnung |
| Einheit | z. B. Stück, Stunde, Pauschal – oder Freitext |
| USt-Satz | Steuersatz für diesen Artikel |
| VK-Netto / VK-Brutto | Verkaufspreis – Netto und Brutto werden gegenseitig berechnet |
| EK-Netto / EK-Brutto | Einkaufspreis (nur Artikel + Fremdleistung) |
| Lieferant | Verknüpfung mit Lieferantenstamm (bei Fremdleistung Pflicht) |
| Hersteller | Herstellername (nur Artikel-Typ) |
| Beschreibung | Langer Freitext – erscheint nicht automatisch auf der Rechnung |
| Warengruppe / Servicegruppe / Fremdleistungsgruppe | Zuordnung zu einer Gruppe – siehe unten |
| Erlös-Kategorie | Optional (ab v0.7.18). Wählst du den Artikel in einer Ausgangsrechnung aus, steht diese Kategorie gleich bei der Position (→ [Kategorie je Position](Rechnungen#kategorie-je-position)). Leer = „automatisch“. Zur Auswahl stehen die Erlös-Kategorien, die auch in der Rechnung wählbar sind, also z. B. eigene wie „Übernachtung EG (7 %)“. Bei Differenzbesteuerung entfällt das Feld |

> **Warum zeigt VK-Netto/VK-Brutto manchmal 4 statt 2 Nachkommastellen?** Nur der Preis, den man tatsächlich eingegeben hat, ist auf den Cent gerundet – der jeweils andere, daraus abgeleitete Preis wird intern mit 4 Nachkommastellen geführt, nicht gerundet. Würde man beide Preise auf 2 Nachkommastellen runden, könnten Netto- und Brutto-Rechnung mit demselben Artikel bei größeren Mengen um 1–2 Cent voneinander abweichen, weil sich der Rundungsfehler mit der Menge vervielfacht. Die 4-Nachkommastellen-Anzeige ist also bewusst – kein Rundungsfehler, sondern die Rohdaten für eine exakte Berechnung.

### Kleinunternehmer §19 UStG

Ist in den Unternehmensdaten **„Kleinunternehmer §19 UStG"** aktiviert (siehe [Unternehmen einrichten](Unternehmen-einrichten#19-ustg--kleinunternehmer)), ändern sich die Steuer-/Preisfelder je Artikel-Typ:

| Typ | USt-Satz-Feld | Verkaufspreis |
|-----|---------------|----------------|
| Dienstleistung | Entfällt komplett – Hinweis „§19 – keine USt" statt Auswahl | Nur noch Brutto (Netto = Brutto) |
| Artikel / Fremdleistung | Bleibt sichtbar als **„Einkaufs-USt"** – wirkt nur noch auf den Einkaufspreis | Nur noch Brutto (Netto = Brutto) |

Hintergrund: Als Kleinunternehmer wird auf dem eigenen Verkauf nie USt ausgewiesen, unabhängig vom hinterlegten Steuersatz. Der Lieferant, bei dem eingekauft wird, berechnet aber unabhängig vom eigenen §19-Status ganz normal USt – deshalb bleibt bei Artikel/Fremdleistung ein echtes Steuersatz-Feld für den Einkaufspreis nötig und sichtbar.

### Gruppen (Warengruppe, Servicegruppe, Fremdleistungsgruppe)

Artikel können Gruppen zugeordnet werden. Gruppen sind je Typ getrennt:

- **Artikel** → Warengruppen (z. B. „IT-Hardware", „Büromaterial")
- **Dienstleistung** → Servicegruppen (z. B. „IT-Beratung", „Schulung")
- **Fremdleistung** → Fremdleistungsgruppen (z. B. „Subunternehmer", „Fremdmontage")

**Gruppen verwalten:** Button **„Gruppen"** oben rechts auf der Artikelseite öffnet das Verwaltungs-Modal.

| Aktion | Beschreibung |
|--------|-------------|
| Anlegen | Name eingeben → **„Anlegen"** |
| Umbenennen | ✎-Symbol – Umbenennung gilt sofort für alle zugeordneten Artikel |
| Deaktivieren | ⊘-Symbol – Gruppe verschwindet aus dem Dropdown, Zuordnungen bleiben erhalten |
| Löschen | 🗑-Symbol – nur möglich wenn kein Artikel die Gruppe verwendet |

> **Hinweis:** Gruppen haben keine direkte buchhalterische Funktion. Sie dienen der Übersicht und ermöglichen spätere Auswertungen nach Artikel-Kategorien.

**Nach Gruppe filtern:** Sobald mindestens eine Gruppe vorhanden ist, erscheint in der Artikelliste ein Dropdown **„Alle Gruppen"** unterhalb der Typ-Chips. Damit lässt sich die Liste auf eine bestimmte Warengruppe, Servicegruppe oder Fremdleistungsgruppe einschränken. Ist ein Typ-Filter aktiv, zeigt das Dropdown nur die Gruppen dieses Typs.

### Differenzbesteuerung §25a UStG

Die Differenzbesteuerung gilt für den gewerblichen Handel mit **Gebrauchtgegenständen**, die ohne Umsatzsteuer eingekauft wurden (z. B. von Privatpersonen, anderen §25a-Händlern oder aus dem Ausland ohne USt-Ausweis). Typische Branchen: Gebrauchtwarenhandel, Antiquitäten, Gebrauchtelektronik, KfZ-Handel.

**Checkbox „Differenzbesteuerung §25a UStG"** beim Anlegen oder Bearbeiten eines Artikels aktivieren.

Wenn aktiviert, verhält sich der Artikel so:

| Eigenschaft | Regelbesteuerung | §25a Differenzbesteuerung |
|-------------|-----------------|--------------------------|
| USt auf Rechnung | Separat ausgewiesen (z. B. 19%) | **Nicht** ausgewiesen (gesetzlich verboten) |
| Verkaufspreis | Netto + USt = Brutto | Rechnungspreis = Brutto = Netto |
| USt-Spalte auf Rechnung | `19 %` | `§25a` |
| Buchung im Journal | Erlös + USt-Gegenkonto | Erlös, kein USt-Gegenkonto (0%) |
| Einkaufspreis (EK) | Mit USt (Brutto/Netto) | Ankaufspreis ohne USt |

#### Felder bei §25a

| Feld | Hinweis |
|------|---------|
| Verkaufspreis | Der Rechnungspreis – enthält die Margensteuer eingebettet (nicht aufgedruckt) |
| Ankaufspreis | Was du für den Gegenstand bezahlt hast – typischerweise von einer Privatperson ohne USt |
| Steuersatz | Wird ausgeblendet – kein gesonderter Ausweis |

#### Margenberechnung

Im Formular und im Detailpanel wird die Marge live berechnet, sobald VK und EK eingetragen sind:

> **Beispiel:** EK 100 €, VK 200 €  
> Marge: 100,00 €  
> USt auf Marge (19/119): 15,97 €  
> Netto-Marge: 84,03 €

Ab v0.3 wird die Buchung im Journal korrekt aufgeteilt: Die USt wird nur auf die **Brutto-Marge** (VK_brutto − EK_netto × Menge) berechnet, nicht auf den vollen Verkaufspreis. Die Marge fließt automatisch in die UStVA unter KZ 81 (19 %) bzw. KZ 86 (7 %) ein – kein manueller Eintrag nötig.

#### Gemischte Rechnungen

Eine Rechnung kann reguläre und §25a-Positionen enthalten. Jede Position trägt das Flag individuell. Auf der Rechnung erscheint dann:
- Reguläre Positionen: `19 %` / `7 %` in der USt-Spalte
- §25a-Positionen: `§25a`
- Pflichthinweis unter dem Summenblock: *„Sonderregelung nach § 25a UStG: Für gekennzeichnete Positionen gilt die Differenzbesteuerung …"*

#### Artikel-Schnellauswahl in Rechnungen

Beim Eintippen in der Positionsbeschreibung erscheinen §25a-Artikel mit einem **orangenen `§25a`-Badge**. Nach der Auswahl wird automatisch USt-Satz 0 gesetzt und der Brutto-VK eingetragen.

> **Steuerlicher Hinweis:** §25a UStG ist eine Option, keine Pflicht. Voraussetzung: Du bist **kein Kleinunternehmer** und hast die Gegenstände ohne Vorsteuerabzug erworben. Im Zweifel Steuerberater fragen.

---

### Artikel deaktivieren

Über **„Als inaktiv markieren"** im Detail-Panel. Inaktive Artikel erscheinen nicht mehr im Rechnungsformular, bleiben aber in bestehenden Rechnungen erhalten.

---

### Lagerführung-Light (Bestandsführung)

RechnungsFee kann den Lagerbestand für physische Artikel automatisch nachführen. Die Funktion ist für einfache Bestandsführung ausgelegt – kein Lagerverwaltungssystem, aber ausreichend für Kleinmengen und Warenwirtschaft im kleinen Rahmen.

#### Aktivieren

**Schritt 1 – Global einschalten:**  
Einstellungen → Unternehmen → Tab **„Artikel"** → Schalter **„Lagerführung"** aktivieren.

**Schritt 2 – Pro Artikel einschalten:**  
Artikel öffnen → **„Bearbeiten"** → Abschnitt **„Lagerführung"** → Checkbox **„Lagerführung aktivieren"** setzen.

Solange die globale Einstellung deaktiviert ist, erscheinen die Lagerfelder bei keinem Artikel.

#### Felder pro Artikel

| Feld | Hinweis |
|------|---------|
| **Anfangsbestand** (neu) / **Lagerbestand** (bestehend) | Aktueller Lagerbestand in der Einheit des Artikels |
| **Mindestbestand** | Schwellwert – bei Unterschreitung erscheint eine Warnung |
| **Minusbestand erlaubt** | Wenn deaktiviert, kann die Rechnung nicht finalisiert werden wenn der Bestand nicht ausreicht |

#### Detail-Panel: Lagerübersicht

Wenn Lagerführung für einen Artikel aktiv ist, zeigt das Detail-Panel drei Informationskarten nebeneinander:

| Karte | Inhalt |
|-------|--------|
| **Bestand** | Aktueller Lagerstand inkl. Einheit; roter Text wenn Schwellwert erreicht/unterschritten |
| **Schwellwert** | Mindestbestand; Warnung wird darunter eingeblendet |
| **Minusbestand** | „Erlaubt" oder „Nicht erlaubt" |

Über das **✎-Symbol** in jeder Karte lassen sich Bestand und Schwellwert direkt inline korrigieren (z. B. nach Inventur) – ohne das Bearbeitungsformular zu öffnen. Bestätigen mit **✓** oder Enter, abbrechen mit **×** oder Escape.

#### Automatische Buchung je Dokument (ab v0.7.12)

| Dokument | Effekt auf den Bestand |
|----------|------------------------|
| **Angebot, Proforma, Auftrag, Abschlagsrechnung** | keiner – dabei verlässt keine Ware das Lager |
| **Lieferschein** finalisieren | Abgang – die Ware verlässt mit der Lieferung das Lager |
| **Rechnung** finalisieren | Abgang, aber nur was nicht schon über einen Lieferschein abgebucht ist |
| **Gutschrift** (negative Menge) | Zugang (Rücksendung) |
| **Stornieren** | genau das, was dieses Dokument bewegt hat, wird zurückgebucht |

Lieferschein und Rechnung zählen also zusammen genau einmal, egal in welcher Reihenfolge sie entstehen:

- **Lieferschein → Rechnung** (auch über Angebot oder Auftrag, Sammelrechnung): Abgang beim Lieferschein, die Rechnung bucht nur Mengen, die zusätzlich auf ihr stehen.
- **Rechnung → Lieferschein** (Vorkasse): Abgang bei der Rechnung, der Lieferschein bucht nichts mehr.
- **Rechnung storniert, Lieferschein bleibt:** Die Ware ist ausgeliefert, der Bestand bleibt unverändert. Eine neue Rechnung zum selben Lieferschein bucht ebenfalls nicht erneut ab.

> Die Buchung erfolgt erst beim Finalisieren, nicht beim Speichern als Entwurf. Entwürfe haben keinen Einfluss auf den Bestand.

> **Dokumente aus der Zeit vor v0.7.12:** Bis dahin haben auch Angebote und Proforma-Rechnungen abgebucht, Lieferschein + Rechnung teils doppelt. Diese Fehlbestände korrigiert das Update nicht automatisch. Prüfe bei Bedarf den Bestand und setze ihn über das ✎-Symbol im Artikel richtig (Inventur).

#### Bestandsverlauf (ab v0.7.17)

Unter den Karten zeigt das Detail-Panel den **Bestandsverlauf**: jede Bewegung mit Datum, Art, Menge, Bestand danach und Herkunft (z. B. „Lieferschein LS-260003“).

| Art | Entsteht durch |
|-----|----------------|
| **Verkauf** | Finalisieren von Rechnung, Lieferschein oder Gutschrift |
| **Verkauf storniert** | Storno eines dieser Dokumente; der ursprüngliche Verkauf wird als storniert markiert und zählt nicht mehr zum Abgang |
| **Bestandskorrektur** | Bestand über das ✎-Symbol oder im Bearbeitungsformular geändert, z. B. nach einer Inventur. Beim ✎-Symbol kannst du einen Grund eintragen (Inventur, Schwund, Bruch …), er steht dann im Verlauf. |

Oben lassen sich Zeitraum und Art filtern. Die Kacheln darüber zeigen Anfangsbestand, Abgang, Stornos, Korrekturen und Endbestand des Zeitraums. Über **CSV** speicherst du die Liste.

> Bewegungen gibt es erst ab v0.7.12. Älterer Bestand steckt im Anfangsbestand, deshalb läuft der Verlauf immer genau auf den aktuellen Bestand hinaus.

Ist die Lagerführung unter Einstellungen → Unternehmen ausgeschaltet, ist der Verlauf ausgeblendet. Artikel mit Lagerführung bleiben trotzdem bearbeitbar, die Lagerführung lässt sich am Artikel dann aber nicht neu einschalten.

#### Fehlermeldung bei zu geringem Bestand

Wenn eine Rechnung finalisiert wird und der Bestand eines Artikels nicht ausreicht **und** Minusbestand nicht erlaubt ist, erscheint ein Fehler-Popup mit Artikelname, verfügbarem Bestand und benötigter Menge.

Die Rechnung bleibt als Entwurf erhalten. Optionen:
- Menge in der Rechnung reduzieren
- Bestand im Detailpanel manuell korrigieren
- Minusbestand für diesen Artikel erlauben (Bearbeiten-Formular)

#### Warnung im Rechnungs- und Auftragsformular

Beim Erfassen von Ausgangsrechnungen und Aufträgen wird geprüft, ob die eingetragene Menge den Bestand übersteigt (nur wenn Minusbestand nicht erlaubt ist):

| Formular | Farbe | Bedeutung |
|----------|-------|-----------|
| **Ausgangsrechnung** | Rot | Finalisierung wird blockiert – Bestand muss vorher korrigiert werden |
| **Auftrag** | Gelb | Hinweis – kein Block; Bestand wird erst beim Finalisieren der Rechnung gebucht |

> **Angebote** haben keine Bestandswarnung – zwischen Angebot und Lieferung liegt oft zu viel Zeit für eine sinnvolle Bestandsaussage.

#### Dashboard-Widget: Lagerwarnung

Wenn Lagerführung global aktiv ist, erscheint auf dem Dashboard ein **Lagerwarnung-Widget**. Es listet alle Artikel auf, deren Bestand den Mindestbestand erreicht oder unterschritten hat. Ein Klick auf einen Artikel führt direkt zur Artikelseite.

---

## Kategorien

Erreichbar über **Einstellungen → Kategorien**.

Kategorien steuern die steuerliche Zuordnung jeder Buchung.

| Kontenart | Verwendung |
|-----------|-----------|
| Einnahmen | Ausgangsrechnungen und Einnahme-Buchungen |
| Aufwand | Eingangsrechnungen und Ausgabe-Buchungen |
| Anlage | Investitionen (Abschreibung) |

### SKR03 / SKR04
Jede Kategorie hat ein DATEV-Konto (SKR03 und SKR04). Die Standardwerte entsprechen dem DATEV-Kontenrahmen 2026. Anpassen: Kategorie öffnen → Kontonummer eingeben → **„Speichern"**. Reset auf Standard: **„Zurücksetzen"**.

### Beschreibung / Verwendungshinweis

Jede Kategorie kann eine **Beschreibung** haben. Der Text erscheint als Hinweis im Buchungsformular – direkt neben der Kategorieauswahl – und hilft dabei, die richtige Kategorie zu wählen ohne den DATEV-Kontenrahmen auswendig kennen zu müssen.

Die mitgelieferten Kategorien haben bereits Beschreibungen. Beispiel:

> **Fahrtkosten Privat-PKW (km-Pauschale)** – *„Betriebliche Fahrten mit dem privaten PKW. Steuerlich 0,30 €/km (EÜR), für die EKS beim Jobcenter 0,10 €/km. Die Kilometer trägst du in der Buchung ein, der Betrag wird berechnet. Fahrtenbuch bzw. Aufstellung der Fahrten aufbewahren."*
>
> Bis v0.7.15 hieß diese Kategorie „Fahrtkosten Privat-PKW (0,10 €/km)“. Gerechnet wurde in der EÜR trotzdem immer mit 0,30 €/km, die 0,10 €/km gelten nur für die EKS (Issue #627).

Beschreibung anpassen: Kategorie öffnen → Textfeld **„Beschreibung"** bearbeiten → **„Speichern"**.

### Eigene Kategorien
**„+ Kategorie"** → Name, Kontenart, USt-Satz, SKR03/04-Konto eingeben.

Kategorien die in Buchungen verwendet werden, können nicht gelöscht werden.

---

## Nummernkreise

Erreichbar über **Einstellungen → Nummernkreise**.

**Wann wird die Nummer vergeben?** Rechnungen, Abschlagsrechnungen und Gutschriften (Ausgang und Eingang) bekommen ihre Nummer erst beim **Finalisieren**, passend zum Rechnungsdatum. Entwürfe bleiben ohne Nummer – gelöschte Entwürfe hinterlassen dadurch keine Lücken. Das gilt auch für Rechnungen, die aus Angebot, Auftrag oder Lieferschein entstehen, sowie für Ersatzrechnungen und wiederkehrende Rechnungen. Angebote, Aufträge und Lieferscheine bekommen ihre Nummer weiterhin beim Anlegen. Entwürfe, die schon vor dieser Umstellung eine Nummer hatten, behalten sie.

Steuert Format und Zähler für automatisch vergebene Nummern. Das Format bestimmt die Nummer
vollständig, inklusive eines eventuellen Präfixes – im Code gibt es keinen zusätzlichen,
versteckten Präfix mehr davor (z. B. war „Ausgangsrechnung" früher intern immer mit „RE-"
vorangestellt, unabhängig vom eingestellten Format; das ist jetzt Teil des Formats selbst).

Platzhalter im Format: `YYYY`/`JJJJ` = Jahr 4-stellig, `YY`/`JJ` = Jahr 2-stellig, `MM` = Monat,
`TT` = Tag, `#` (Anzahl bestimmt die Stellenzahl) bzw. `NN` = laufende Nummer. Groß-/Kleinschreibung
spielt dabei keine Rolle.

| Typ | Standard-Format | Beispiel |
|-----|----------------|---------|
| Ausgangsrechnung | `RE-YY####` | RE-260001 |
| Eingangsrechnung | `ER-YY####` | ER-260001 |
| Wiederkehrende Rechnungen (optional) | `DA-YY####` | DA-260001 |
| Gutschrift | `GS-YY####` | GS-260001 |
| Angebot | `ANG-YY####` | ANG-260001 |
| Lieferschein | `LS-YY####` | LS-260001 |
| Proforma | `PRF-YY####` | PRF-260001 |
| Auftrag | `AU-YY####` | AU-260001 |
| Stornorechnung | `STORNO-YY####` | STORNO-260001 |
| Journal | `YY####` | 260001 |
| Kundennummern | `KD-####` | KD-0001 |
| Lieferantennummern | `LI-####` | LI-0001 |
| Artikelnummern | `ART-####` | ART-0001 |

> **Hinweis Artikelnummern:** Bis v0.7.15 wurden bei Artikelnummern nur die `#` ersetzt – ein Format wie `ART-YYYY-####` ergab `ART-YYYY-0004` statt `ART-2026-0004` (Issue #626). Ab v0.7.16 gelten alle Platzhalter; bereits so angelegte Artikel bekommen beim Update das Jahr ihrer Anlage.

Der Nummernkreis für wiederkehrende Rechnungen ist erst sichtbar, wenn wiederkehrende Rechnungen
aktiviert sind, und standardmäßig deaktiviert – wiederkehrende Rechnungen zählen dann ganz normal
im Nummernkreis der Ausgangsrechnungen mit. Einmal aktiviert und für mindestens eine Rechnung
genutzt, lässt er sich nicht mehr zurückschalten (verhindert doppelt vergebene Rechnungsnummern).
