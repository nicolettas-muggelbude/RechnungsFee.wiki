# Häufige Fragen

---

## Allgemein

**Wo werden meine Daten gespeichert?**
Lokal auf deinem Rechner – keine Cloud, keine Server. Pfad:
- Windows: `%APPDATA%\RechnungsFee\`
- Linux: `~/.local/share/RechnungsFee/`
- macOS: `~/Library/Application Support/RechnungsFee/`

**Gibt es automatische Backups?**
Ja – vor jeder Datenbank-Migration wird automatisch ein Backup angelegt (max. 5 Versionen im `backups/`-Unterordner). Für regelmäßige manuelle Backups die Datei `rechnungsfee.db` kopieren.

---

## Rechnungen

**Kann ich eine bereits gesendete Rechnung ändern?**
Nein – ausgegeben Rechnungen sind GoBD-konform gesperrt. Fehler korrigieren über **Stornieren** → neue Rechnung erstellen.

**Warum erscheint keine USt auf meiner Rechnung?**
Entweder ist **§19 UStG (Kleinunternehmer)** aktiviert, oder der USt-Satz der Position ist 0%.

**Wie stelle ich eine Rechnung auf Netto (B2B)?**
Beim Kunden die **USt-ID** eintragen oder **ZUGFeRD aktivieren** → Rechnung erscheint automatisch als Nettorechnung.

**Der Giro-Code zeigt zwei QR-Codes – warum?**
Wenn auf der Rechnung Skonto hinterlegt ist, erscheinen zwei QR-Codes: links der Skonto-Betrag mit Frist, rechts der Vollbetrag. Kunde scannt den passenden Code je nachdem wann gezahlt wird.

---

## Import

**Welche Formate werden beim Import erkannt?**
ZUGFeRD (PDF+XML), XRechnung (UBL/CII XML), Plain-PDF (Texterkennung), POS-Kassenbons (Thermaldrucker).

**Felder werden beim Import falsch erkannt (amber markiert)?**
Amber-markierte Felder haben niedrige Erkennungssicherheit. Bitte vor dem Speichern prüfen und ggf. korrigieren.

---

## Linux

**Die App startet nicht / stürzt sofort ab (Arch/CachyOS)?**
Bekanntes Problem mit gebündelten System-Bibliotheken. Bitte ein [Issue](https://github.com/nicolettas-muggelbude/RechnungsFee/issues) mit der Ausgabe von `coredumpctl info` eröffnen.

**Mausrad-Scrollen funktioniert nicht (Linux Mint Cinnamon)?**
Seit v0.2.6 behoben. Falls das Problem weiterhin besteht: [Issue melden](https://github.com/nicolettas-muggelbude/RechnungsFee/issues).

---

## macOS

**„App ist beschädigt und kann nicht geöffnet werden"**
```bash
xattr -cr /Applications/RechnungsFee.app
```
Oder: Rechtsklick auf die App → Öffnen → Öffnen bestätigen.

---

## Fehler melden

Bitte ein Issue auf GitHub anlegen: [github.com/nicolettas-muggelbude/RechnungsFee/issues](https://github.com/nicolettas-muggelbude/RechnungsFee/issues)

Hilfreich sind:
- Betriebssystem und Version
- RechnungsFee-Version (zu finden unter Info)
- Schritte zum Reproduzieren
- Screenshot oder Fehlermeldung
