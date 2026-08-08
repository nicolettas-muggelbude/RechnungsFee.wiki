# Dokumente per E-Mail senden

RechnungsFee kann Rechnungen, Angebote, Proforma-Rechnungen und Auftragsbestätigungen direkt per E-Mail versenden – **PDF und Dokumentenpakete inklusive**.

---

## Voraussetzung: SMTP einrichten

Damit der direkte Versand funktioniert, muss SMTP konfiguriert sein:

**Einstellungen → Unternehmen → E-Mail → SMTP-Versand aktivieren**

→ Schritt-für-Schritt-Anleitung: [Unternehmen einrichten → E-Mail-Versand](Unternehmen-einrichten#e-mail-versand)

Ohne SMTP öffnet der **„✉️ Mail senden"**-Button dein OS-Mailprogramm (mailto:) mit vorausgefülltem Empfänger, Betreff und Text. Dabei erscheint ein Hinweis-Toast der dich direkt zur Einrichtung führt.

**Wichtig:** Der `mailto:`-Standard kennt keine Dateianhänge – das gilt für jedes Mailprogramm, nicht nur für RechnungsFee. Deshalb läuft der Klick auf „Mail senden" ohne SMTP in zwei Schritten ab:

1. RechnungsFee lädt das PDF automatisch als Datei herunter (genau wie beim Klick auf „Drucken")
2. Direkt danach öffnet sich das Mailprogramm mit leerem Anhang – die heruntergeladene PDF-Datei musst du selbst manuell an die Mail hängen

Dieser automatische Download zählt als **erste echte Ausgabe** des Dokuments: Das Original wird dabei genauso archiviert und `ausgegeben` genauso gesetzt wie beim Drucken oder beim tatsächlichen SMTP-Versand (→ [Finalisierte Rechnung](Rechnungen#finalisierte-rechnung)). Ein zweiter Klick auf „Mail senden" (jetzt „Kopie senden") lädt entsprechend eine Kopie mit KOPIE-Wasserzeichen herunter.

Dokumentenpakete (AGB, DSE, Leistungsverzeichnis) lassen sich über diesen Weg gar nicht mitschicken – die müssten bei Bedarf zusätzlich manuell angehängt werden.

---

## Mail senden

1. Dokument öffnen (Rechnung, Angebot, Proforma oder Auftrag)
2. **„✉️ Mail senden"** klicken

Es öffnet sich ein Compose-Dialog:

| Feld | Vorausgefüllt mit |
|------|------------------|
| **An** | E-Mail-Adresse des Kunden (aus Stammdaten) |
| **CC** | Leer – optional ergänzen |
| **Betreff** | Aus der Vorlage für diesen Dokumenttyp, Platzhalter ersetzt |
| **Text** | Aus der Vorlage für diesen Dokumenttyp, Platzhalter ersetzt |
| **Anhang** | PDF des Dokuments + alle Dateien des Dokumentenpakets (falls vorhanden) |

3. Felder prüfen und ggf. anpassen
4. **„Senden"** – die Mail wird sofort über deinen SMTP-Server verschickt

---

## Anhänge

| Dokumenttyp | Anhang |
|-------------|--------|
| Rechnung (ZUGFeRD-Kunde) | PDF/A-3 mit eingebetteter ZUGFeRD-XML |
| Rechnung (Standard) | PDF |
| Angebot mit Dokumentenpaket | PDF des Angebots + alle Dateien im Paket (AGB, DSE, LV …) |
| Proforma-Rechnung | PDF |
| Auftragsbestätigung | PDF |

> Dokumentenpakete (AGB, DSE, Leistungsverzeichnis) können nur per SMTP automatisch angehängt werden – der mailto-Fallback unterstützt keine Dateianhänge.

---

## Vorlagen anpassen

Betreff und Text werden aus den hinterlegten Vorlagen befüllt. Je Dokumenttyp gibt es eine eigene Vorlage.

→ [Unternehmen einrichten → Mail-Vorlagen](Unternehmen-einrichten#mail-vorlagen)

**Platzhalter:**

| Platzhalter | Wert im gesendeten Text |
|-------------|------------------------|
| `{rechnungsnummer}` | Dokumentnummer (z. B. `RE-260042`, `ANG-260001`) |
| `{datum}` | Dokumentdatum als `TT.MM.JJJJ` |
| `{betrag}` | Bruttobetrag als `1.190,00 €` |
| `{faellig_am}` | Fälligkeitsdatum (bei Rechnungen und Proformas) |
| `{gueltig_bis}` | Ablaufdatum (bei Angeboten) |
| `{kunde}` | Name des Kunden |
| `{firmenname}` | Dein Firmenname |

---

## Signatur

Die unter **Unternehmen → E-Mail → Mail-Signatur** hinterlegte Signatur wird automatisch angehängt.

**Markdown-Formatierung** wird unterstützt – der Empfänger bekommt eine HTML-Mail mit gerenderter Signatur. Für Mailprogramme ohne HTML-Unterstützung wird automatisch ein plain-text-Fallback generiert.

---

## Fehlerbehandlung

| Fehlermeldung | Mögliche Ursache |
|---------------|-----------------|
| `Authentication failed` | Falsches Passwort / kein App-Passwort bei Gmail |
| `Connection refused` | Host oder Port falsch; Firewall blockiert Verbindung |
| `SSL/TLS error` | SSL-Toggle passt nicht zum Port (465 = SSL an, 587 = SSL aus) |
| `Recipient address rejected` | Empfängeradresse ungültig |

Tipp: Mit der **Testmail-Funktion** (Einstellungen → Unternehmen → E-Mail) lässt sich die SMTP-Verbindung testen, bevor du echte Dokumente versendest.
