# Dashboard

Das Dashboard ist die Startseite von RechnungsFee und zeigt auf einen Blick Einnahmen, Ausgaben, offene Rechnungen und Warnungen.

## Dashboard konfigurieren

Über das **Zahnrad-Symbol ⚙ oben rechts** im Dashboard-Header lässt sich das Dashboard individuell anpassen.

### Widget-Reihenfolge

Im Abschnitt „Widget-Reihenfolge" sind alle Bereiche des Dashboards aufgelistet. Mit den **↑ ↓-Pfeilen** kann jedes Widget nach oben oder unten verschoben werden.

### Widgets ausblenden

Neben den Pfeilen befindet sich ein **Augen-Symbol 👁**: damit wird ein Widget aus- oder wieder eingeblendet. Ausgeblendete Einträge erscheinen in der Liste gedimmt.

Folgende Widgets sind **immer sichtbar** (Schloss-Symbol 🔒) und können nicht deaktiviert werden, da sie sicherheitsrelevante Hinweise enthalten:

| Widget | Grund |
|--------|-------|
| Buchführungspflicht-Warnung | §141 AO-Schwellenwert überschritten |
| Kleinunternehmer-Warnung | Umsatzgrenze §19 UStG in Sicht |
| Steuer-Fristen | Fällige Meldungen und Vorauszahlungen |

> **Zufluss-Monitor:** Dieses Widget erscheint nur, wenn unter Stammdaten → Unternehmen die Option „Transferleistungen" aktiviert ist.

> **Rechnungspostfach:** Erscheint nur bei aktiviertem [Rechnungspostfach](Rechnungen#rechnungen-aus-dem-mailpostfach-übernehmen), solange abgerufene Rechnungen noch nicht übernommen sind. Es listet Absender, Betreff und Datum; ein Klick öffnet direkt das Postfach-Fenster unter Eingangsrechnungen. Zusammen mit dem Abrufintervall siehst du so neue Rechnungsmails, ohne die Seite Eingangsrechnungen zu öffnen.

> **Cockpit-Widget:** Zeigt Einnahmen, Ausgaben und Gewinn des aktuellen Monats mit Trendpfeil gegenüber dem Vorjahresmonat. → [Cockpit](Cockpit#dashboard-widget-cockpit)

## Warum zeigen Kacheln, Cockpit und EÜR unterschiedliche Beträge?

Auf dem Dashboard stehen zwei Zahlenreihen, die bewusst unterschiedlich rechnen. Das ⓘ neben der Überschrift zeigt jeweils den Rechenweg.

| | Kacheln „Zahlungseingänge / Zahlungsausgänge / Saldo“ | Cockpit-Widget „Einnahmen / Ausgaben / Gewinn“ | EÜR |
|---|---|---|---|
| Zeitraum | Dashboard-Filter (Monat, Tag, Zeitraum oder Jahr) | immer der laufende Monat | Wirtschaftsjahr |
| Beträge | brutto, so wie das Geld geflossen ist | netto | netto, Umsatzsteuer in eigener Zeile |
| Was zählt | alle Buchungen außer Privatbuchungen und durchlaufenden Posten, also auch Anlagekäufe, Umsatzsteuer-Zahlungen/-Erstattungen und Kategorien ohne EÜR-Zeile | nur Kategorien mit EÜR-Zeile, ohne Anlagekäufe, Umsatzsteuer-Zeilen und Vorsteuer | EÜR-Zeilen, Abschreibung statt Kaufpreis |

Die Kacheln beantworten also „wie viel Geld ist geflossen?“, Cockpit und EÜR „was zählt für den Gewinn?“. Vergleichst du Beträge, achte zuerst auf den Zeitraum: Das Cockpit-Widget zeigt immer nur den laufenden Monat.

**Kachel anklicken:** Ein Klick auf eine Kachel öffnet das [Journal](Journal-und-Buchungen) mit demselben Zeitraum. „Zahlungseingänge“ filtert dort auf Einnahmen, „Zahlungsausgänge“ auf Ausgaben, „Saldo“ zeigt beides. Andere Journal-Filter (Kategorie, Zahlungsart, Suche) werden dabei zurückgesetzt. Im Journal stehen zusätzlich Privatbuchungen und durchlaufende Posten, die in den Kacheln nicht mitzählen. Die Summe im Journal kann deshalb etwas höher sein.

### „Woher kommt der Unterschied zum Cockpit?“

Der Link neben dem Zeitraum über den Kacheln öffnet eine Aufschlüsselung für **genau den Zeitraum der Kacheln**:

- Oben stehen Kachel (brutto) und Cockpit (netto) für Eingänge/Einnahmen und Ausgänge/Ausgaben mit dem Unterschied.
- Darunter steht je Kategorie, was in der Kachel zählt, was davon im Cockpit ankommt und **warum** es abweicht, zum Beispiel:
  - *Im Cockpit netto:* Umsatzsteuer bzw. abziehbare Vorsteuer herausgerechnet
  - *Anlagekauf:* zählt in der EÜR über die Abschreibung, nicht mit dem Kaufpreis
  - *Umsatzsteuer/Vorsteuer (EÜR-Zeile 17/18/57):* steht in der EÜR, im Cockpit nicht
  - *Kategorie ohne EÜR-Zeile:* fällt aus Cockpit und EÜR. **Hier lohnt ein Blick**, oft ist die Kategorie falsch gewählt oder ihr fehlt die EÜR-Zeile (Stammdaten → Kategorien).
- Ein Storno steht bei der Gegenrichtung: Das Storno einer Ausgabe ist ein Zahlungseingang, mindert im Cockpit aber die Ausgaben. Die Spalte „Cockpit“ zeigt das als „… bei Ausgaben“.
- Ein Klick auf eine Kategorie öffnet ihre Buchungen im Journal (Zeitraum, Richtung und Kategorie gefiltert).

Die Werte im Fenster entsprechen dem Cockpit für denselben Zeitraum. Das Cockpit-Widget auf dem Dashboard zeigt dagegen immer den laufenden Monat; für einen anderen Monat stelle die Kacheln auf diesen Monat.

Bis v0.7.13 hießen die Kacheln „Betriebseinnahmen / Betriebsausgaben“ (Issue #603).

## Schnellzugriff-Links

Im Konfigurationsdialog können eigene Buttons angelegt werden – für Online-Banking, ELSTER, Behördenportale oder lokale Programme.

**Link hinzufügen:**

1. Im Konfigurationsdialog auf **„Link hinzufügen"** klicken
2. **Name** und **URL** oder lokalen **Pfad** eintragen
3. Optional ein Icon aus der Auswahl wählen
4. Beschriftungsmodus festlegen:
   - **Nur Icon** – kompakter Button, Name als Tooltip
   - **Nur Text** – Beschriftung ohne Icon
   - **Icon + Text** – beides nebeneinander
5. Auf **„Hinzufügen"** klicken

**Links bearbeiten oder löschen:**
Auf das Stift-Symbol ✏ neben einem Eintrag klicken, um ihn zu bearbeiten. Mit dem Papierkorb-Symbol 🗑 wird der Link gelöscht.

Die Reihenfolge der Links lässt sich ebenfalls per **↑ ↓** ändern.

> **URLs und lokale Pfade:** Externe URLs (`https://...`) öffnen im Standard-Browser. Lokale Pfade (z. B. `C:\Programme\App\app.exe`) öffnen die Datei oder Anwendung direkt über die System-Standardzuordnung.

## Änderungen speichern

Nach allen Anpassungen auf **„Speichern"** klicken – das Dashboard passt sich sofort an.
