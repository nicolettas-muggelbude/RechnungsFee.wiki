# Backup & Wiederherstellung

RechnungsFee sichert deine Daten auf zwei Wegen: automatisch vor App-Updates und manuell auf Knopfdruck. Die Seite **Backup** ist über die Sidebar erreichbar.

---

## Manuelles Backup

1. **Sidebar → Backup**
2. **„Backup erstellen"** klicken
3. RechnungsFee erstellt eine konsistente Kopie deiner Datenbank und startet den Download

Die Datei heißt `RechnungsFee-Backup-JJJJ-MM-TT.db` und kann an einem beliebigen Ort gespeichert werden (externes Laufwerk, Cloud-Speicher, NAS).

**Was wird gesichert?**

- Alle Journaleinträge und Tagesabschlüsse
- Rechnungen (Eingang & Ausgang) mit Zahlungen
- Kunden und Lieferanten
- Unternehmensdaten, Konten, Kategorien
- Nummernkreise und alle Einstellungen

> Das Backup ist eine vollständige SQLite-Datenbank und kann direkt mit [DB Browser for SQLite](https://sqlitebrowser.org/) geöffnet und eingesehen werden.

> **Nicht im Backup enthalten:** hochgeladene Belegdateien (PDFs, Bilder). Diese liegen im `uploads/`-Unterordner des Datenordners und müssen separat gesichert werden (→ [Datenpfade](#datenpfade)).

---

## Automatische Backups vor Updates

RechnungsFee erstellt automatisch ein Backup, bevor bei einem App-Update Datenbankmigrationen ausgeführt werden. Es werden maximal **5 Backups** aufbewahrt – ältere werden automatisch gelöscht.

Die Backups liegen im `backups/`-Unterordner des Datenordners:

| Betriebssystem | Pfad |
|---------------|------|
| **Windows** | `%APPDATA%\RechnungsFee\backups\` |
| **Linux** | `~/.local/share/RechnungsFee/backups/` |
| **macOS** | `~/Library/Application Support/RechnungsFee/backups/` |

> **Tipp:** Die automatischen Backups schützen vor Datenverlust durch fehlgeschlagene Migrationen – sie ersetzen jedoch keine regelmäßige manuelle Sicherung auf einem externen Speichermedium.

---

## Backup wiederherstellen (manuell)

Eine automatische Wiederherstellungsfunktion ist geplant. Bis dahin stellst du ein Backup so wieder her:

1. **RechnungsFee beenden**

2. **Aktuellen Datenordner öffnen:**

   | Betriebssystem | Pfad |
   |---------------|------|
   | **Windows** | `%APPDATA%\RechnungsFee\` |
   | **Linux** | `~/.local/share/RechnungsFee/` |
   | **macOS** | `~/Library/Application Support/RechnungsFee/` |

3. **(Optional) Aktuelle Datenbank umbenennen** – z. B. in `rechnungsfee.db.bak` – damit du notfalls zurück kannst

4. **Backup-Datei in den Datenordner kopieren** und in `rechnungsfee.db` umbenennen

5. **RechnungsFee neu starten** – die App erkennt die Datenbank automatisch

> Falls die Backup-Datei aus einer älteren App-Version stammt, führt RechnungsFee beim Start automatisch alle fehlenden Migrationen durch.

---

## Datenpfade

Alle Daten liegen im Datenordner der jeweiligen Plattform:

| Betriebssystem | Datenordner |
|---------------|-------------|
| **Windows** | `%APPDATA%\RechnungsFee\` |
| **Linux** | `~/.local/share/RechnungsFee/` |
| **macOS** | `~/Library/Application Support/RechnungsFee/` |

| Datei / Ordner | Inhalt |
|----------------|--------|
| `rechnungsfee.db` | Hauptdatenbank (SQLite) |
| `uploads/` | Hochgeladene Belegdateien (PDF, JPG, PNG) |
| `backups/` | Automatische Backups vor Migrationen (max. 5) |

Für eine vollständige Sicherung müssen **sowohl `rechnungsfee.db` als auch der `uploads/`-Ordner** gesichert werden.
