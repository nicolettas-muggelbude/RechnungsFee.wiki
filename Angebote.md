# Angebote

Angebote sind unverbindliche Preisangebote an Kunden. Aus einem bestätigten Angebot lässt sich direkt eine Rechnung oder ein Lieferschein erstellen.

> **Voraussetzung:** Angebote müssen unter **Einstellungen → Unternehmen → „Angebote aktivieren"** eingeschaltet werden. Danach erscheint **„Angebote"** als eigener Menüpunkt in der Sidebar.

---

## Angebot erstellen

1. **Angebote → „+ Neues Angebot"**
2. Felder ausfüllen:

| Feld | Hinweis |
|------|---------|
| Angebotsnummer | Wird automatisch vergeben (`ANG-YY####`) |
| Datum | Angebotsdatum |
| Gültig bis | Ablaufdatum – abgelaufene Angebote werden in der Liste rot markiert |
| Kunde | Aus Kundenliste wählen **oder** Name frei eintippen (Einmalkunde ohne Stammdaten, optional mit Adresse → [Details](Rechnungen#einmalkunden-ohne-stammdaten)) |
| Positionen | Beschreibung, Menge, Einheit, Einzelpreis, Rabatt %, USt-Satz |
| Rabatt | Optional – pauschaler Abschlag auf die Gesamtsumme, als % oder € (Festbetrag); Funktionsweise identisch zum Rechnungsrabatt → [Details](Rechnungen#rabatt) |
| Dokumentenpaket | Optional – Anhänge wie AGB, DSE, LV beifügen (→ [Dokumentenpakete](#dokumentenpakete)) |
| Einleitungstext / Schlusstext | Optional – überschreiben den für Angebote hinterlegten Standardtext für genau dieses Angebot → [Details](Rechnungen#einleitungs--und-schlusstext) |
| Notizen | Erscheinen auf dem PDF |

3. **„Entwurf speichern"** oder **„Angebot erstellen"**

---

## Entwurf

Ein Entwurf ist ein noch nicht finalisiertes Angebot – ohne Angebotsnummer, ohne Außenwirkung.

### Wann Entwurf verwenden?

- Angebot vorbereiten, aber noch nicht versenden
- Intern abstimmen bevor die Nummer vergeben wird
- Schnell etwas festhalten, später fertigstellen

### Entwurf in der Liste

Entwürfe erscheinen in der Angebots-Liste mit einem **gelben „Entwurf"-Badge** anstelle des Status-Badges. Alle normalen Filter und die Suche funktionieren auch für Entwürfe.

### Entwurf bearbeiten und finalisieren

1. Entwurf in der Liste anklicken
2. Im **amber-Banner** oben im Detail-Panel: **„Finalisieren"** klicken
3. RechnungsFee vergibt jetzt die nächste Angebotsnummer (`ANG-YY####`)
4. Alle Aktionen (Drucken, PDF, E-Mail, Rechnung erstellen, Lieferschein erstellen) werden freigeschaltet

> Solange ein Angebot im Entwurf-Zustand ist, können keine Aktionen ausgeführt werden – Buttons sind ausgegraut.

---

## Status

Jedes Angebot hat einen Status der den Verlauf abbildet:

| Status | Bedeutung |
|--------|-----------|
| **Offen** | Angebot wurde versendet, Entscheidung ausstehend |
| **Akzeptiert** | Kunde hat das Angebot angenommen |
| **Abgelehnt** | Kunde hat abgelehnt |
| **Abgelaufen** | Gültigkeitsdatum überschritten, keine Entscheidung |

Status setzen: Angebot im Detail-Panel öffnen → Status-Buttons in der Aktionsleiste klicken.

> **Wichtig:** Rechnung und Lieferschein können nur bei Status **„Akzeptiert"** erstellt werden.

---

## PDF erstellen & versenden

In der Angebots-Detailansicht:

| Aktion | Beschreibung |
|--------|-------------|
| **PDF** | PDF öffnen / herunterladen |
| **Kopie** | PDF mit „KOPIE"-Stempel |
| **E-Mail** | E-Mail-Client öffnen mit Angebot und ggf. Dokumentenpaket-Anhängen |

Das Angebots-PDF hat das gleiche Layout wie eine Ausgangsrechnung, zeigt jedoch **„Angebot"** als Dokumententyp und das Gültigkeitsdatum.

Unter **„Verlauf“** in der Detailansicht siehst du, wann das Angebot gedruckt, versendet oder erinnert wurde.

---

## An ein Angebot erinnern

Hat sich der Kunde noch nicht gemeldet, erinnerst du ihn mit **„🔔 Erinnern“** an das Angebot. Den Knopf gibt es bei finalisierten Angeboten mit Status **Offen** oder **Abgelaufen**, solange noch keine Rechnung daraus erstellt wurde.

Im Fenster stehen Empfänger, Betreff und Text aus der Vorlage **Angebotserinnerung** (→ [Mailvorlagen](Unternehmen-einrichten)). Du kannst alles vor dem Versand anpassen.

- **Frist verlängern:** Trag bei Bedarf ein neues „Gültig bis“ ein. RechnungsFee übernimmt es ins Angebot und in den Text der Erinnerung, ein abgelaufenes Angebot ist danach wieder **Offen**. Ist die Frist schon vorbei, musst du eine neue eintragen.
- **Versand:** wie beim Angebot über SMTP oder Thunderbird mit dem Angebots-PDF als Anhang, über das Standard-Mailprogramm ohne Anhang.
- Die Erinnerung steht danach im **Verlauf** des Angebots und im Verlauf beim Kunden.

**Dashboard:** Das Widget **„Angebote laufen ab“** zeigt offene Angebote, deren Frist in den nächsten Tagen endet (Standard 7 Tage) oder schon vorbei ist. Ein Klick öffnet das Angebot.

> Abgelaufene Angebote werden nicht gelöscht. Ein verschicktes Angebot ist ein Geschäftsbrief und muss aufbewahrt werden.

---

## Rechnung aus Angebot erstellen

Sobald der Kunde das Angebot bestätigt hat:

1. Angebot öffnen → Status auf **„Akzeptiert"** setzen
2. **„→ Rechnung"** klicken
3. RechnungsFee legt eine Ausgangsrechnung (Entwurf) mit allen Positionen des Angebots an
4. Die Rechnung öffnet sich direkt zur Bearbeitung

Nach der Erstellung zeigt der Button die **Rechnungsnummer** als Link (z. B. `→ RE-260042`). Ein Klick öffnet die verknüpfte Rechnung.

---

## Lieferschein aus Angebot erstellen

Wenn die Ware erst geliefert werden soll bevor eine Rechnung gestellt wird:

1. Angebot öffnen → Status auf **„Akzeptiert"** setzen
2. **„→ Lieferschein"** klicken
3. RechnungsFee legt einen Lieferschein mit allen Positionen an (ohne Preise)

Nach der Erstellung zeigt der Button die **Lieferscheinnummer** als Link (z. B. `→ LS-260007`). Ein Klick öffnet den Lieferschein.

> Der **„→ Rechnung"**-Button ist ausgegraut solange ein Lieferschein zu diesem Angebot existiert. Die Rechnung wird dann aus dem Lieferschein heraus erstellt (→ [Lieferscheine](Rechnungen#lieferscheine)).

> **Voraussetzung:** Lieferscheine müssen unter **Einstellungen → Unternehmen** aktiviert sein.

---

## Auftrag aus Angebot erstellen

Wenn eine formale Auftragsbestätigung gewünscht ist bevor Dokumente erstellt werden:

1. Angebot öffnen → Status auf **„Akzeptiert"** setzen
2. **„→ Auftrag"** klicken
3. RechnungsFee legt einen Auftrag mit allen Positionen des Angebots an
4. Die Aufträge-Übersicht öffnet sich gefiltert auf das neue Dokument

Nach der Erstellung zeigt das Angebot die **Auftragsnummer** als Link (z. B. `→ AU-260001`).

Aus dem Auftrag heraus können dann Rechnung, Lieferschein oder Proforma erstellt werden.

→ Vollständige Beschreibung: [Aufträge](Auftraege)

> **Voraussetzung:** Aufträge müssen unter **Einstellungen → Unternehmen** aktiviert sein.

---

## Proforma aus Angebot erstellen

Wenn der Kunde **vor Lieferung bezahlen soll** (Vorkasse):

1. Angebot öffnen → Status auf **„Akzeptiert"** setzen
2. **„→ Proforma"** klicken
3. RechnungsFee legt eine Proforma-Rechnung mit allen Positionen an und setzt das Zahlungsziel automatisch aus den Unternehmenseinstellungen
4. Die Proforma-Übersicht öffnet sich gefiltert auf dieses Dokument

> Nach der Erstellung sind **„→ Rechnung"** und **„→ Lieferschein"** am Angebot gesperrt – die Abrechnung läuft ausschließlich über die Proforma.

Nach Zahlungseingang: in der Proforma **„✓ Zahlung eingegangen"** klicken → Rechnung wird automatisch als bezahlt erstellt.

→ Vollständige Beschreibung: [Proforma-Rechnungen](Proforma-Rechnungen)

> **Voraussetzung:** Proforma-Rechnungen müssen unter **Einstellungen → Unternehmen** aktiviert sein.

---

## Einschränkungen bei vorhandenem Folgedokument

Sobald aus einem Angebot ein Folgedokument erstellt wurde (Auftrag, Rechnung, Lieferschein oder Proforma), greift eine Sperre:

- **Bearbeiten** ist deaktiviert – das Angebot kann nicht mehr verändert werden
- Alle **„→ …"-Erstellen-Buttons** sind deaktiviert – nur der Link zum vorhandenen Dokument ist aktiv

| Situation | Gesperrt |
|-----------|---------|
| Auftrag existiert | Bearbeiten, → Rechnung, → Lieferschein, → Proforma |
| Rechnung existiert | Bearbeiten, → Auftrag, → Lieferschein, → Proforma |
| Lieferschein existiert | Bearbeiten, → Auftrag, → Rechnung, → Proforma |
| Proforma existiert | Bearbeiten, → Auftrag, → Rechnung, → Lieferschein |

Tooltip bei gesperrten Buttons: **„Bereits ein Folgedokument vorhanden"**

> Um das Angebot noch zu ändern, muss das verknüpfte Folgedokument zuerst gelöscht werden – sofern noch kein weiteres Dokument daran hängt.

---

## Herkunftsbezug in der Liste

Hat ein Folgedokument dieses Angebot als Quelle, wird das in der jeweiligen Listen-Zeile sichtbar – nicht im Angebot selbst. Beispiel in der Rechnungsliste: `RE-260042  aus ANG-260001`.

---

## Dokumentenpakete

Dokumentenpakete bündeln wiederkehrende Anhänge (z. B. AGB, Datenschutzerklärung, Leistungsverzeichnis) die Angeboten beigelegt werden. Genauso lassen sie sich bei Aufträgen, Rechnungen und Proforma-Rechnungen auswählen. Im Formular von Rechnung und Proforma erscheint das Feld nur, wenn mindestens ein aktives Paket angelegt ist.

Beim Umwandeln (z. B. Angebot → Auftrag oder → Rechnung) geht das Paket **nicht** auf das Folgedokument über, denn AGB & Co. bekommt der Kunde in der Regel nur einmal. Bei Bedarf wählst du im Folgedokument einfach selbst ein Paket.

### Dokumentenpaket anlegen

1. **Stammdaten → Dokumentenpakete → „+ Neues Paket"**
2. Name vergeben (z. B. „Standard-AGB 2026")
3. Dateien hochladen (PDF oder Bild):
   - Drag & Drop oder **„Datei hinzufügen"**
   - Jede Datei bekommt eine Bezeichnung (z. B. „Allgemeine Geschäftsbedingungen")
   - Reihenfolge per Drag & Drop ändern
4. **„Speichern"**

### Dokumentenpaket einem Angebot zuweisen

Im Angebots-Formular: Feld **„Dokumentenpaket"** → Paket aus der Dropdown-Liste wählen.

Beim **E-Mail-Versand** über SMTP oder Thunderbird werden alle Dateien des Pakets automatisch als zusätzliche Anhänge angehängt (neben dem Angebots-PDF). Über das Standard-Mailprogramm (`mailto:`) geht das technisch nicht → [E-Mail-Versand](E-Mail-Versand#drei-versandwege).

### Paket ansehen

Mit **„📎 Paket ansehen“** fügt RechnungsFee alle Dokumente des Pakets (PDFs und Bilder) in der festgelegten Reihenfolge zu **einem PDF** zusammen. So siehst du vor dem Versand, was genau mitgeht, und kannst das Paket auch ausdrucken, z. B. für die Übergabe auf Papier.

Den Button gibt es an zwei Stellen:
- **Stammdaten → Dokumentenpakete**: bei jedem Paket mit mindestens einem Dokument
- **Angebot, Auftrag, Rechnung bzw. Proforma**: in der Detailansicht, sobald dort ein Paket gewählt ist

Das Dokument selbst ist nicht enthalten, dafür gibt es weiterhin den PDF-Button.

### Pakete verwalten

Dokumentenpakete sind unter **Stammdaten → Dokumentenpakete** einsehbar. Bestehende Pakete können bearbeitet (Dateien hinzufügen/entfernen/umbenennen), deaktiviert oder gelöscht werden.

> Pakete die einem Angebot zugewiesen sind, können nicht gelöscht werden.
