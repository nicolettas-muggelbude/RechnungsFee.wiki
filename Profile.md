# Profile

Mit Profilen führst du **mehrere Firmen oder Tätigkeiten getrennt in derselben Installation** – zum Beispiel als natürliche Person mit einer freiberuflichen und einer gewerblichen Tätigkeit. Jedes Profil hat eine komplett eigene Datenbank, eigene hochgeladene Belege und eigene lokale Backups.

---

## Aktivieren

Der Menüpunkt „Profile" ist standardmäßig ausgeblendet – die meisten Installationen brauchen nur ein einziges Profil. Aktivieren unter **Einstellungen → Unternehmen → Funktionen → „Profile aktivieren"**.

> Sobald mehr als ein Profil existiert, bleibt der Menüpunkt unabhängig von diesem Schalter sichtbar, damit du jederzeit zurückwechseln kannst.

Genau dann – sobald mehr als ein Profil existiert – erscheint zusätzlich der Name des **aktiven Profils** klein und anklickbar direkt unter der Versionsnummer im Sidebar-Header (führt ebenfalls zu „Profile"). Bei nur einem Profil bleibt diese Anzeige ausgeblendet.

---

## Zu einem Profil wechseln

1. Seitenleiste → **Profile** (neben Backup)
2. Bei einem inaktiven Profil auf **„Aktivieren"** klicken
3. **„Jetzt neu starten"** bestätigen – RechnungsFee beendet sich und startet komplett neu

Der Wechsel wirkt erst **nach dem Neustart** – das ist kein Zwischenschritt, den man überspringen könnte. RechnungsFee lädt seinen Datenpfad einmalig beim Start; ohne Neustart würde die Oberfläche mit dem neuen Profil weiterlaufen, während einzelne Programmteile noch Daten des alten Profils verwenden.

---

## Neues Profil anlegen

1. Seitenleiste → **Profile**
2. Namen eingeben (z. B. „Freiberuflich" oder „Gewerbe") → **„Anlegen"**
3. **„Jetzt neu starten"** bestätigen

Das neue Profil startet mit einer **komplett leeren Datenbank**. Nach dem Neustart führt dich der gewohnte **Einrichtungs-Assistent** durch die Ersteinrichtung – genau wie bei der allerersten Installation von RechnungsFee.

> **Profilname:** nur Buchstaben, Zahlen, Leerzeichen, Binde- und Unterstrich, maximal 50 Zeichen.

---

## Was ist pro Profil getrennt?

Vollständig, ohne Ausnahme:

- Datenbank (Rechnungen, Journal, Kunden/Lieferanten, Kategorien, alle Auswertungen)
- Hochgeladene Belege
- Lokale automatische Backups (Ebene 1, siehe [Backup & Wiederherstellung](Backup))

Es gibt **keine gemeinsam genutzten Daten** zwischen Profilen – ein Kunde, eine Kategorie oder ein Beleg, den du in einem Profil anlegst, existiert nur dort.

> ⚠️ **Bewusst keine automatische Zusammenrechnung über Profile hinweg:** Führst du als eine Person mehrere Profile, werden Umsätze **nicht** automatisch für die §19-Kleinunternehmergrenze, die UStVA oder die Buchführungspflicht nach §141 AO zusammengezählt – diese Pflichten gelten für dich als Steuersubjekt insgesamt, nicht pro Profil. Das bleibt in deiner eigenen Verantwortung bzw. der deines Steuerberaters.

---

## Bestandsinstallationen

Hattest du RechnungsFee schon vor Einführung der Profile im Einsatz, wird deine bestehende Datenbank beim ersten Start nach dem Update **automatisch und ohne Datenverlust** in ein Profil namens **„Standard"** überführt. Das passiert einmalig und ohne dein Zutun – du findest deine gewohnten Daten danach unverändert dort wieder.

---

## Speicherort

Jedes Profil liegt in einem eigenen Unterordner `profile/<Name>/` im gewohnten Datenverzeichnis:

| Betriebssystem | Pfad |
|----------------|------|
| Windows | `%APPDATA%\RechnungsFee\profile\<Name>\` |
| Linux | `~/.local/share/RechnungsFee/profile/<Name>/` |
| macOS | `~/Library/Application Support/RechnungsFee/profile/<Name>/` |

---

## Profil löschen oder umbenennen

Aktuell noch nicht möglich – ein nicht mehr benötigtes Profil bleibt bestehen, lässt sich aber jederzeit ignorieren (einfach nicht aktivieren). Löschen/Umbenennen ist für eine spätere Version geplant.
