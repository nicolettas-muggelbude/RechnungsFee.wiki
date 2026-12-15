# Erste Schritte

## Installation

### Windows
1. Installer `RechnungsFee_x.x.x_x64-setup.exe` herunterladen und ausführen
2. App über das Startmenü starten

> **OCR für gescannte Belege (Kassenbons, Fotos):** Der Installer richtet Tesseract OCR automatisch ein – kein weiterer Schritt nötig.

#### Smart App Control blockiert RechnungsFee

Windows 11 hat eine Schutzfunktion namens **Smart App Control**. Sie startet nur Programme, die mit einem anerkannten Code-Signing-Zertifikat signiert sind oder die Microsoft bereits als vertrauenswürdig kennt. RechnungsFee ist ein freies Projekt und **noch nicht** so signiert. Ist Smart App Control eingeschaltet, erscheint beim Installieren oder Starten die Meldung „App blockiert“, und RechnungsFee lässt sich nicht starten.

Das betrifft vor allem **neu eingerichtete Windows-11-Geräte**: Dort läuft Smart App Control zunächst im Auswertungsmodus und schaltet sich nach einigen Tagen von selbst ein. Deshalb kann RechnungsFee anfangs funktionieren und später plötzlich blockiert werden.

**Derzeit einziger Weg:** Smart App Control ausschalten. Einzelne Apps lassen sich dort nicht freigeben.

1. **Start → Einstellungen → Datenschutz und Sicherheit → Windows-Sicherheit → App- und Browsersteuerung** öffnen
2. **Einstellungen für Smart App Control** wählen
3. Auf **Aus** stellen

> ⚠️ **Wieder einschalten:** Mit aktuellen Windows-Updates lässt sich Smart App Control später in der Windows-Sicherheit wieder einschalten, ohne Windows neu zu installieren ([Microsoft-FAQ](https://support.microsoft.com/de-de/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions)). **Ausnahme:** Hast du die optionalen Diagnosedaten abgeschaltet, verlangt Windows dafür weiterhin ein Zurücksetzen des PCs. Solange RechnungsFee nicht signiert ist, blockiert ein wieder eingeschaltetes Smart App Control es allerdings erneut. Der übrige Schutz von Windows (Microsoft Defender, SmartScreen) bleibt die ganze Zeit aktiv.

Ob Smart App Control bei dir an ist, siehst du an derselben Stelle (Ein / Auswertung / Aus). Steht es auf „Auswertung“ oder „Aus“, bist du nicht betroffen.

Daran wird gearbeitet: Damit Smart App Control RechnungsFee zulässt, müssen alle Programmdateien signiert werden. Der Stand dazu steht in [Issue #615](https://github.com/nicolettas-muggelbude/RechnungsFee/issues/615).

> Davon zu unterscheiden ist die blaue **SmartScreen**-Meldung „Der Computer wurde durch Windows geschützt“. Dort kannst du über **Weitere Informationen → Trotzdem ausführen** fortfahren.

#### Virenscanner meldet RechnungsFee

Einzelne Virenscanner (zum Beispiel bei einer Prüfung auf VirusTotal) melden die Windows-Version gelegentlich als verdächtig. Das ist ein Fehlalarm. Der Rechenkern von RechnungsFee ist in Python geschrieben und entpackt sich beim Start in einen temporären Ordner. Dazu kommen die fehlende Signatur und der Zugriff auf Mail-Zugangsdaten und den Windows-Schlüsselbund (für Mailversand und Rechnungspostfach). Diese Mischung lässt manche Erkennungsregeln anschlagen.

So kannst du selbst prüfen, ob deine Datei echt ist:

- Lade RechnungsFee nur von der [Release-Seite auf GitHub](https://github.com/nicolettas-muggelbude/RechnungsFee/releases) oder der offiziellen Website.
- Vergleiche die Prüfsumme (SHA256) mit der Datei **SHA256SUMS.txt** beim Release. In PowerShell: `Get-FileHash .\RechnungsFee_X.X.X_x64-setup.exe`
- Jede Version wird öffentlich in GitHub Actions aus dem Quellcode gebaut, der Ablauf ist beim Release verlinkt nachlesbar.

Schlägt nur ein einzelner Scanner an und stimmt die Prüfsumme, kannst du von einem Fehlalarm ausgehen. Fehlalarme melden wir an den jeweiligen Hersteller ([Issue #692](https://github.com/nicolettas-muggelbude/RechnungsFee/issues/692)).

### Linux
Schnellinstallation per Skript (empfohlen):
```bash
curl -fsSL https://github.com/nicolettas-muggelbude/RechnungsFee/releases/latest/download/install-linux.sh | bash
```
Das Skript prüft alle Abhängigkeiten und bietet an, **Tesseract OCR** (für gescannte Kassenbons und Rechnungsfotos) gleich mitzuinstallieren.

Oder AppImage manuell herunterladen, ausführbar machen und starten:
```bash
chmod +x RechnungsFee_*.AppImage
./RechnungsFee_*.AppImage
```

> **OCR nachinstallieren** (falls AppImage ohne `install-linux.sh` gestartet):
> ```bash
> # Ubuntu / Debian / Mint
> sudo apt install tesseract-ocr tesseract-ocr-deu
>
> # Fedora / RHEL
> sudo dnf install tesseract tesseract-langpack-deu
>
> # Arch / Manjaro
> sudo pacman -S tesseract tesseract-data-deu
> ```
> Nach der Installation muss RechnungsFee neu gestartet werden.

### macOS (Apple Silicon)
1. DMG herunterladen und öffnen
2. App in den Programme-Ordner ziehen
3. Beim ersten Start: **Rechtsklick → Öffnen** (Gatekeeper-Bypass, da nicht signiert)
   Oder im Terminal: `xattr -cr /Applications/RechnungsFee.app`

> **OCR für gescannte Belege (Kassenbons, Fotos):** Tesseract OCR muss einmalig nachinstalliert werden.
> ```bash
> # Homebrew installieren falls noch nicht vorhanden: https://brew.sh
> brew install tesseract tesseract-lang
> ```
> Nach der Installation muss RechnungsFee neu gestartet werden.

---

## Setup-Wizard

Beim ersten Start öffnet sich der Setup-Wizard mit zwei Optionen:

- **Neu einrichten** – in 4 Schritten zur Ersteinrichtung (siehe unten)
- **Aus Backup wiederherstellen** – hast du bereits eine ZIP-Sicherung (z. B. nach einem Festplattendefekt oder Rechnerwechsel), lässt sie sich hier direkt einspielen. Damit entfällt die komplette Ersteinrichtung, da alle Daten (inkl. Belege) aus dem Backup kommen. Siehe [Backup#aus-manuellem-zip-backup](Backup#aus-manuellem-zip-backup) für Details zum Ablauf.

Für die Neueinrichtung durchläufst du 4 Schritte:

<!-- screenshot: Setup-Wizard Schritt 1 (Unternehmensdaten) -->

### Schritt 1 – Unternehmensdaten
Name, Adresse, Steuernummer/USt-ID.

**Steuernummer noch nicht zugeteilt?** Das Feld ist bewusst kein Pflichtfeld – bei einer Neugründung kann die Vergabe durch das Finanzamt einige Wochen dauern. Du kannst es leer lassen und später unter **Einstellungen → Unternehmen** nachtragen. Versuchst du danach eine Ausgangsrechnung zu finalisieren, ohne dass Steuernummer *oder* USt-IdNr. hinterlegt ist, weist dich RechnungsFee einmalig darauf hin (§14 Abs. 4 UStG verlangt eine von beiden als Pflichtangabe) – du kannst trotzdem bewusst fortfahren und die Rechnung später berichtigen.

**Berufsauswahl:** Wähle deine Tätigkeitsart aus den Kacheln – die Berufsbezeichnung wird automatisch vorausgefüllt. Bei **Handwerk / Gewerbe** erscheint zusätzlich das Feld **„Bezeichnung des Gewerbes"** (z. B. „Tischlerei") – wird in der Anlage G Z. 4 übernommen. Die gewählte Kachel wird als **Branche** gespeichert. Bringt die Branche eigene Formularfelder mit (z. B. **Fahrradwerkstatt**: Modell, Rahmennummer usw. bei Waren), werden sie gleich angelegt. Ändern kannst du das später unter [Unternehmen einrichten → Branche & Felder](Unternehmen-einrichten#branche--felder-ab-v0717).

**Kleinunternehmer §19 UStG:** Checkbox aktivieren → USt wird auf Rechnungen nicht ausgewiesen, Steuersatz gesperrt auf 0%.

### Schritt 2 – Konten
Bankkonto mit IBAN und BIC hinterlegen. Wird auf Ausgangsrechnungen für die Überweisung gedruckt.

Über den Button **„Bankname und BIC aus IBAN per Web"** lassen sich beide Felder automatisch befüllen – die IBAN wird dafür an den Fremdanbieter openiban.com gesendet (Hinweis wird im Formular angezeigt).

**Giro-Code (QR-Zahlung):** Optional aktivieren → QR-Code erscheint auf der Rechnung, Kunde kann per Banking-App zahlen.

### Schritt 3 – Kassenbestand
Startbestand der Kasse eingeben (kann 0,00 € sein).

### Schritt 4 – Abschließen
Alle Einstellungen werden gespeichert. Die App öffnet sich mit dem Dashboard.

> **Start mitten im Jahr?** Siehe [Unterjähriger Start](Unterjaehriger-Start) – dort steht, was du bei einem Umstieg aus einem anderen Programm zusätzlich erledigen solltest.

---

## Wo werden die Daten gespeichert?

Innerhalb des Ordners deines aktiven [Profils](Profile#speicherort):

| Betriebssystem | Pfad |
|----------------|------|
| Windows | `%APPDATA%\RechnungsFee\profile\<Name>\` |
| Linux | `~/.local/share/RechnungsFee/profile/<Name>/` |
| macOS | `~/Library/Application Support/RechnungsFee/profile/<Name>/` |

Die Datenbank (`rechnungsfee.db`) und Uploads liegen dort. **Regelmäßig sichern!**

Automatische Backups werden vor jeder Datenbank-Migration angelegt (`backups/`-Unterordner, max. 5 Versionen).
