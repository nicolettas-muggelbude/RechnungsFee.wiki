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
