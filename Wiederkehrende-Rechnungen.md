# Wiederkehrende Rechnungen

Für regelmäßige Leistungen (Hosting, Wartung, Miete, Abonnements) kannst du **Vorlagen** hinterlegen. RechnungsFee legt automatisch einen Entwurf an, sobald das eingestellte Datum erreicht ist.

> **Voraussetzung:** Das Feature muss unter [Unternehmen einrichten → Wiederkehrende Rechnungen](Unternehmen-einrichten#wiederkehrende-rechnungen) aktiviert werden.

---

## Vorlage anlegen

1. **Wiederkehrend → „+ Neue Vorlage"**
2. Felder ausfüllen:

| Feld | Hinweis |
|------|---------|
| Bezeichnung | Interne Bezeichnung der Vorlage (erscheint nicht auf der Rechnung) |
| Intervall | Monatlich · Quartalsweise · Jährlich |
| Erster / nächster Entwurf | Datum, an dem der nächste Entwurf erstellt werden soll |
| Kunde | Optional – wird auf die erstellten Rechnungen übernommen |
| Zahlungsziel (Tage) | Überschreibt den Unternehmens-Standard |
| Notizen | Erscheint als Fußtext auf der Rechnung |
| Positionen | Wie bei einer normalen Rechnung (Artikel-Suche, Netto/Brutto-Toggle, USt-Satz) |
| Vorlage aktiv | Deaktivierte Vorlagen werden übersprungen |

3. **„Vorlage erstellen"** klicken

### Brutto- oder Nettoeingabe

Der Umschalter oberhalb der Positionstabelle wechselt zwischen:
- **Netto**: Preis exkl. USt eingeben (Standard bei Gewerbekunden)
- **Brutto**: Preis inkl. USt eingeben (Standard bei Privatkunden)

Wählt du einen Kunden aus, wechselt der Modus automatisch: Firmenname vorhanden → Netto, Privatperson → Brutto.

### Artikel-Schnellauswahl

In der Beschreibungsspalte kannst du nach Artikeln suchen – Preis, Einheit und USt-Satz werden automatisch übernommen. Die Vorlage speichert dabei die `Artikel-ID`, um beim nächsten Durchlauf Preisänderungen erkennen zu können (→ [Preisabgleich](#preisabgleich-mit-dem-artikelstamm)).

---

## Automatische Entwurfserstellung

Beim App-Start prüft RechnungsFee alle aktiven Vorlagen. Ist das **„Nächster Entwurf"**-Datum erreicht oder überschritten, wird automatisch:

1. Ein Entwurf (ohne Rechnungsnummer) im Bereich **Rechnungen → Ausgang** erstellt
2. Das nächste Datum um das eingestellte Intervall vorgerückt
3. Ein blaues Banner in der App angezeigt mit den erstellten Entwürfen

> Die Entwürfe müssen manuell **finalisiert** werden (Rechnungen → Entwurf öffnen → „Finalisieren"). Dabei wird die Rechnungsnummer vergeben.

---

## Entwurf manuell auslösen

Um einen Entwurf außerhalb des Zeitplans zu erstellen:

1. Vorlage in der Übersicht anklicken → **„Entwurf jetzt erstellen"**
2. Das nächste Datum wird dabei **nicht** verändert

---

## Preisabgleich mit dem Artikelstamm

Hat sich der Preis eines verknüpften Artikels geändert, übernimmt RechnungsFee den neuen Preis in den Entwurf und zeigt eine Warnung:

> ⚠ Preisänderungen im Entwurf übernommen:
> · Webhosting Basic: 8,40 € → 9,90 €

Der Entwurf enthält bereits den aktuellen Preis. Die **Vorlage selbst** bleibt unverändert – bis du auf **„Preise sync"** klickst. Damit werden die gespeicherten Vorlagepreise auf den aktuellen Artikelpreis aktualisiert.

---

## Übersicht filtern

Oberhalb der Karten-Übersicht stehen drei Filter:

| Filter | Funktion |
|--------|---------|
| Suchfeld | Filtert nach Bezeichnung oder Kundenname |
| Intervall | Zeigt nur Vorlagen mit dem gewählten Intervall (Monatlich · Quartalsweise · Jährlich) |
| Aktiv/Inaktiv | Zeigt nur aktive, nur inaktive oder alle Vorlagen |

---

## Vorlage bearbeiten oder deaktivieren

- **Bearbeiten**: Vorlage in der Übersicht → „Bearbeiten"
- **Deaktivieren**: „Bearbeiten" → Haken bei „Vorlage aktiv" entfernen → Die Vorlage bleibt erhalten, wird aber übersprungen
- **Löschen**: „Löschen" – bestehende Rechnungsentwürfe bleiben erhalten

---

## Hinweise

- Wiederkehrende Rechnungen erzeugen nur **Ausgangsrechnungen**
- Der Entwurf wird **einmal pro Fälligkeitstag** erstellt – auch wenn die App mehrfach gestartet wird
- Ist die App am Fälligkeitstag nicht gestartet, wird der Entwurf beim nächsten Start nachgeholt
- Für wiederkehrende **Ausgaben** (Fixkosten, Miete): → [Journal & Buchungen](Journal-und-Buchungen)
