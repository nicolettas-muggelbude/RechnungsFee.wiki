# Dokumente per E-Mail senden

RechnungsFee kann Rechnungen, Angebote, Proforma-Rechnungen und Auftragsbestätigungen direkt per E-Mail versenden – **PDF und Dokumentenpakete inklusive**.

> **Eingehende Rechnungen per Mail?** Die holt das **Rechnungspostfach** (IMAP) im selben Tab – siehe [Rechnungen aus dem Mailpostfach übernehmen](Rechnungen#rechnungen-aus-dem-mailpostfach-übernehmen).

---

## Drei Versandwege

RechnungsFee wählt automatisch einen von drei Wegen, in dieser Reihenfolge:

1. **Thunderbird** (Rechnungen, Angebote, Aufträge, Proforma-Rechnungen, Mahnungen, Kontokorrent-Auszüge und Buchungsbelege, wenn aktiviert) – mit PDF und allen Anhängen, siehe unten
2. **SMTP** (wenn eingerichtet) – direkter Versand mit PDF und Dokumentenpaketen als Anhang
3. **Standard-Mailprogramm** (`mailto:`) – Fallback ohne weitere Einrichtung, aber ohne automatischen Anhang

## Voraussetzung: SMTP einrichten

Damit der direkte Versand funktioniert, muss SMTP konfiguriert sein:

**Einstellungen → Unternehmen → E-Mail → SMTP-Versand aktivieren**

→ Schritt-für-Schritt-Anleitung: [Unternehmen einrichten → E-Mail-Versand](Unternehmen-einrichten#e-mail-versand)

Ohne SMTP (und ohne aktivierten Thunderbird-Versand) öffnet der **„✉️ Mail senden"**-Button dein OS-Mailprogramm (mailto:) mit vorausgefülltem Empfänger, Betreff und Text. Dabei erscheint ein Hinweis-Toast der dich direkt zur SMTP-Einrichtung führt.

**Wichtig:** Der `mailto:`-Standard kennt keine Dateianhänge – das gilt für jedes Mailprogramm, nicht nur für RechnungsFee. Deshalb läuft der Klick auf „Mail senden" ohne SMTP in zwei Schritten ab:

1. RechnungsFee lädt das PDF automatisch als Datei herunter (genau wie beim Klick auf „Drucken")
2. Direkt danach öffnet sich das Mailprogramm mit leerem Anhang – die heruntergeladene PDF-Datei musst du selbst manuell an die Mail hängen

Dieser automatische Download zählt als **erste echte Ausgabe** des Dokuments: Das Original wird dabei genauso archiviert und `ausgegeben` genauso gesetzt wie beim Drucken oder beim tatsächlichen SMTP-Versand (→ [Finalisierte Rechnung](Rechnungen#finalisierte-rechnung)). Ein zweiter Klick auf „Mail senden" (jetzt „Kopie senden") lädt entsprechend eine Kopie mit KOPIE-Wasserzeichen herunter.

**Original erneut senden:** Bei einer schon ausgegebenen Rechnung gibt es den Haken **„Als Kopie kennzeichnen“** (vorausgewählt). Beim SMTP-Versand steht er im Mail-Dialog, bei Thunderbird und dem Mailprogramm erscheint er nach Klick auf „Kopie senden“ in einer kleinen Zeile mit „Weiter“. Nimmst du ihn heraus, geht das gespeicherte Original unverändert erneut raus, ohne Wasserzeichen und inklusive eingebetteter E-Rechnung. Das passt zum Beispiel, wenn ein Kunde die Rechnung per Post bekommen hat und sie später noch per Mail für seine Buchhaltung möchte. Im Verlauf steht dann „Original erneut“ statt „Kopie“. Ein zweiter Ausdruck bleibt immer eine Kopie.

Dokumentenpakete (AGB, DSE, Leistungsverzeichnis) lassen sich über diesen Weg gar nicht mitschicken. Wer Pakete nutzen möchte, braucht SMTP oder Thunderbird. Ist bei einem Dokument ein Paket gewählt und keins von beiden eingerichtet, zeigt RechnungsFee schon vor dem Versand einen gelben Hinweis, und der Hinweis nach dem Öffnen des Mailprogramms bleibt stehen, bis du ihn wegklickst.

---

## Kopie im Ordner „Gesendet“ (IMAP)

SMTP kann Mails nur verschicken. Eine Kopie im Ordner „Gesendet“ deines Mailkontos legt ein Mailprogramm normalerweise selbst danach per IMAP ab. Bei Mails, die RechnungsFee direkt verschickt, fehlt diese Kopie deshalb zunächst.

Das kannst du einschalten:

**Einstellungen → Unternehmen → E-Mail → „Kopie im Ordner „Gesendet“ ablegen (IMAP)“**

- **IMAP-Server:** meist wie der SMTP-Server, nur mit `imap.` statt `smtp.` vorne. Beim Einschalten trägt RechnungsFee das schon so vor.
- **IMAP-Port:** 993 (SSL/TLS) oder 143 (STARTTLS).
- **Benutzername und Passwort** übernimmt RechnungsFee vom Mailversand. Bei fast allen Anbietern sind sie für IMAP dieselben.

RechnungsFee sucht den Ordner, den der Server als „Gesendet“ kennzeichnet, sonst einen Ordner mit einem üblichen Namen (Gesendet, Sent, Gesendete Elemente …). Die Kopie wird als gelesen abgelegt. Am einfachsten prüfst du die Einstellung nach dem Speichern mit der **Testmail**.

> **Gmail und Outlook:** Nicht einschalten. Diese Anbieter legen per SMTP gesendete Mails selbst in „Gesendet“ ab, sonst steht jede Mail doppelt da.

Klappt die Ablage einmal nicht (Server nicht erreichbar, Ordner nicht gefunden), ist die Mail trotzdem verschickt. Der Versanddialog zeigt dann einen gelben Hinweis mit dem Grund.

---

## Thunderbird als Alternative

**Einstellungen → Unternehmen → E-Mail → Thunderbird für den Mailversand nutzen**

Wer keine SMTP-Zugangsdaten in RechnungsFee hinterlegen möchte, kann stattdessen Thunderbird direkt ansteuern – die Gründe dafür sind vielfältig: eigene, bereits in Thunderbird konfigurierte Signatur/Regeln/Identitäten, ein vertrauter Sent-Ordner, allgemeines Unbehagen gegenüber in einer Drittanwendung hinterlegten SMTP-Zugangsdaten, oder – als ein Beispiel unter mehreren – bereits eingerichtete GPG/PGP-Verschlüsselung.

RechnungsFee öffnet dabei ein vorausgefülltes Thunderbird-Compose-Fenster (Empfänger, Betreff, Text und PDF als Anhang, ist ein Dokumentenpaket gewählt, zusätzlich alle seine Dateien) – **anders als beim mailto-Fallback sind die Anhänge schon dabei**, kein manuelles Anhängen nötig. Den eigentlichen Versand übernimmt Thunderbird danach ganz normal: Signatur, Filter/Regeln und eine falls eingerichtete Verschlüsselung laufen unverändert wie bei jeder anderen Mail, die du selbst in Thunderbird schreibst – RechnungsFee bekommt davon nichts mit und muss auch nichts davon wissen.

**Ist aktiviert, hat aber Vorrang vor SMTP** – ist der Schalter an, wird immer Thunderbird angesteuert, unabhängig davon ob SMTP zusätzlich eingerichtet ist. Das gilt für:

| Dokument | Anhänge in Thunderbird |
|----------|------------------------|
| Rechnung, Angebot, Auftrag, Proforma | PDF (bei öffentlichen Auftraggebern zusätzlich die XRechnung) und Dokumentenpaket |
| Mahnung | Mahnungs-PDF und die Zusatzanhänge der Mahnstufe (Rechnungen, bisherige Mahnungen, Kontokorrent) |
| Kontokorrent-Auszug (Kunde, Lieferant) | Auszug als PDF für den gewählten Zeitraum |
| Buchungsbeleg aus dem Journal | Buchungsbeleg und alle angehängten Belege |

Ohne Thunderbird und ohne SMTP öffnet RechnungsFee bei Mahnungen und Kontokorrent-Auszügen dein Standard-Mailprogramm und lädt die Dateien zum Anhängen herunter.

**Unterstützte Installationsarten:** natives Paket, Snap (Linux), Flatpak (Best-Effort), sowie die üblichen Installationspfade unter macOS und Windows. Wird Thunderbird auf keinem bekannten Weg gefunden, erscheint ein Hinweis mit Installationsvorschlägen statt eines stillen Fehlschlags.

---

## Mail senden

1. Dokument öffnen (Rechnung, Angebot, Proforma, Auftrag oder Lieferschein)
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
| Angebot | PDF |
| Proforma-Rechnung | PDF |
| Auftragsbestätigung | PDF |
| Lieferschein | PDF (eigener Betreff und Text ohne Betrag, nicht anpassbar) |
| Mahnung | PDF, je nach Mahnstufe zusätzlich Rechnung, bisherige Mahnungen, Kontoauszug (→ [Mahnwesen](Mahnwesen)) |
| … mit Dokumentenpaket | zusätzlich alle Dateien im Paket (AGB, DSE, LV …) |

> Dokumentenpakete (AGB, DSE, Leistungsverzeichnis) werden per SMTP oder Thunderbird automatisch angehängt – der mailto-Fallback unterstützt keine Dateianhänge.

---

## Vorlagen anpassen

Betreff und Text werden aus den hinterlegten Vorlagen befüllt. Je Dokumenttyp gibt es eine eigene Vorlage (Reiter Rechnung, Abschlagsrechnung, Angebot, Proforma, Auftrag, Mahnung). Reiter erscheinen nur für eingeschaltete Funktionen, „Rechnung“ immer.

**Abschlagsrechnung:** Solange du dort nichts speicherst, gilt die Vorlage „Rechnung“. „Zurücksetzen“ setzt einen Vorschlag ein, der von Abschlag spricht und auf die Verrechnung in der Schlussrechnung hinweist.

→ [Unternehmen einrichten → Mail-Vorlagen](Unternehmen-einrichten#mail-vorlagen)

**Mahnung:** Der Reiter „Mahnung“ gilt für den Mailversand aller Mahnstufen – per SMTP und über das Mailprogramm. Hat eine Mahnstufe unter **Einstellungen → Mahnwesen** eine eigene Betreff-Vorlage, wird diese verwendet. Eigene Platzhalter: `{bezeichnung}` (Mahnstufe), `{stufe}`, `{mahnnummer}`, `{rechnungsnummer}` (gemahnte Rechnungen), `{kunde}`, `{firmenname}`. Den Brieftext im Mahnungs-PDF legst du dagegen je Stufe im Mahnwesen fest.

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
| „Die Mail enthält Zeichen, die der SMTP-Server nicht annimmt“ | Umlaut in Empfänger- oder Absenderadresse. Die genaue Stelle steht in der Protokolldatei `backend.log` (`%APPDATA%\RechnungsFee\profile\<Profil>\logs\`). Ein Umlaut im Namen deines Computers (z. B. „Noël-PC“) ist seit v0.7.14 kein Problem mehr. |

Tipp: Mit der **Testmail-Funktion** (Einstellungen → Unternehmen → E-Mail) lässt sich die SMTP-Verbindung testen, bevor du echte Dokumente versendest.
