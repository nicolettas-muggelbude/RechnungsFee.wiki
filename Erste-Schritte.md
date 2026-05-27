# Erste Schritte

## Installation

### Windows
1. Installer `RechnungsFee_x.x.x_x64-setup.exe` herunterladen und ausführen
2. App über das Startmenü starten

### Linux
Schnellinstallation per Skript:
```bash
curl -fsSL https://github.com/nicolettas-muggelbude/RechnungsFee/releases/latest/download/install-linux.sh | bash
```
Oder AppImage manuell herunterladen, ausführbar machen und starten:
```bash
chmod +x RechnungsFee_*.AppImage
./RechnungsFee_*.AppImage
```

### macOS (Apple Silicon)
1. DMG herunterladen und öffnen
2. App in den Programme-Ordner ziehen
3. Beim ersten Start: **Rechtsklick → Öffnen** (Gatekeeper-Bypass, da nicht signiert)
   Oder im Terminal: `xattr -cr /Applications/RechnungsFee.app`

---

## Setup-Wizard

Beim ersten Start öffnet sich der Setup-Wizard (4 Schritte):

<!-- screenshot: Setup-Wizard Schritt 1 (Unternehmensdaten) -->

### Schritt 1 – Unternehmensdaten
Name, Adresse, Steuernummer/USt-ID. Pflichtfelder für die Rechnung.

**Kleinunternehmer §19 UStG:** Checkbox aktivieren → USt wird auf Rechnungen nicht ausgewiesen, Steuersatz gesperrt auf 0%.

### Schritt 2 – Konten
Bankkonto mit IBAN und BIC hinterlegen. Wird auf Ausgangsrechnungen für die Überweisung gedruckt.

**Giro-Code (QR-Zahlung):** Optional aktivieren → QR-Code erscheint auf der Rechnung, Kunde kann per Banking-App zahlen.

### Schritt 3 – Kassenbestand
Startbestand der Kasse eingeben (kann 0,00 € sein).

### Schritt 4 – Abschließen
Alle Einstellungen werden gespeichert. Die App öffnet sich mit dem Dashboard.

---

## Wo werden die Daten gespeichert?

| Betriebssystem | Pfad |
|----------------|------|
| Windows | `%APPDATA%\RechnungsFee\` |
| Linux | `~/.local/share/RechnungsFee/` |
| macOS | `~/Library/Application Support/RechnungsFee/` |

Die Datenbank (`rechnungsfee.db`) und Uploads liegen dort. **Regelmäßig sichern!**

Automatische Backups werden vor jeder Datenbank-Migration angelegt (`backups/`-Unterordner, max. 5 Versionen).
