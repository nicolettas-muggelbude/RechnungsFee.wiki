# Ansicht

Unter **Einstellungen → Ansicht** passt du das Erscheinungsbild der App an deinen Bildschirm und deinen Geschmack an. Die Einstellungen gelten nur für das aktuelle Gerät und werden lokal gespeichert.

---

## Inhaltsausrichtung

Steuert wie der Inhalt auf breiten Bildschirmen positioniert wird.

| Option | Verhalten |
|--------|-----------|
| **Linksbündig** (Standard) | Inhalt beginnt am linken Rand und nutzt die gesamte verfügbare Breite. |
| **Zentriert** | Inhalt ist auf maximal 1400 px begrenzt und auf breiten Bildschirmen mittig ausgerichtet. Auf kleineren Bildschirmen kein Unterschied. |

---

## Spaltenbreite

Betrifft alle Seiten mit einem Zwei-Spalten-Layout – also Listenbereich links und Detail- oder Formular-Panel rechts:

- Rechnungen, Angebote, Aufträge, Proforma, Lieferscheine, Wiederkehrend
- Kunden, Lieferanten, Artikel
- Buchungsvorlagen, Anlageverzeichnis, Mahnwesen

| Option | Verhalten |
|--------|-----------|
| **Automatisch** (Standard) | Beim Bearbeiten nimmt die Liste ein Drittel der Breite ein, das Formular den Rest. Die Detailansicht (Eintrag in der Liste angeklickt) hat eine feste Breite. |
| **Manuell verschiebbar** | Zwischen Liste und Formular bzw. Detailansicht erscheint eine schmale Trennlinie. Diese lässt sich per Maus nach links oder rechts ziehen, ein Doppelklick auf die Trennlinie der Detailansicht stellt die Standardbreite wieder her. Die eingestellte Breite wird pro Seite gespeichert und beim nächsten Öffnen wiederhergestellt – getrennt für Formular und Detailansicht. |

> Die Trennlinie erscheint nur wenn rechts ein Formular oder die Detailansicht geöffnet ist – nicht in der reinen Listenansicht. Die Detailansicht lässt sich erst seit v0.7.14 verschieben (Issue #599), vorher nur das Formular.

---

## Farbschema

Legt fest ob die App hell oder dunkel dargestellt wird, unabhängig von der Systemeinstellung.

| Option | Verhalten |
|--------|-----------|
| **Systemeinstellung** (Standard) | Folgt automatisch der Hell/Dunkel-Einstellung des Betriebssystems. Wechselt die Systemeinstellung, wechselt auch die App. |
| **Hell** | Immer helles Design, unabhängig davon ob das Betriebssystem gerade dunkel ist. |
| **Dunkel** | Immer dunkles Design, unabhängig davon ob das Betriebssystem gerade hell ist. |

> Die Einstellung wird sofort übernommen – kein Neustart nötig.

---

## Menü-Akzentfarben

Färbt den linken Rand der Menübereiche in der Seitenleiste ein, zur schnelleren Orientierung.

| Option | Verhalten |
|--------|-----------|
| **Aus** (Standard) | Alle Menübereiche sind einheitlich grau. |
| **An** | Jeder Bereich bekommt einen eigenen farbigen Rand: Fakturierung (Blau), Buchhaltung (Violett), Auswertung (Türkis), Stammdaten (Fuchsia), Einstellungen (Grau). |

---

## PDFs öffnen (nur Linux)

Unter Linux zeigt RechnungsFee PDFs mit dem in die App eingebauten Betrachter an. Auf manchen, meist älteren Rechnern bleibt dieses Fenster weiß oder hängt nach der halben Seite.

| Option | Verhalten |
|--------|-----------|
| **Im RechnungsFee-Fenster** (Standard) | Rechnungen, Berichte und Belege öffnen sich in einem eigenen Fenster von RechnungsFee. |
| **Im eigenen PDF-Programm** | PDFs öffnen sich in deinem Standard-PDF-Programm, z. B. Atril, Evince, Okular oder qpdfview. RechnungsFee legt die Datei dafür im Temp-Ordner ab. Drucken und Speichern laufen dann über dieses Programm. |

Welches Programm sich öffnet, legst du in deinem System fest (Standardanwendung für PDF-Dateien).
