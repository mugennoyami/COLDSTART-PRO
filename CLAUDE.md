# CLAUDE.md – COLDSTART-PRO · Garage Atlas

Private Einzeldatei-Web-App für BMW E36/E46: Originalkatalog mit Zeichnungen, Fahrzeugvarianten, Werkstatt-Assistent, Dokumente & Gutachten, Handbücher. Reines HTML/CSS/JavaScript ohne npm-Abhängigkeiten. Ausführlich: [README.md](README.md), [CONTRIBUTING.md](CONTRIBUTING.md), [RIGHTS.md](RIGHTS.md).

## Befehle

```bash
node build.mjs                          # bündelt src/ in dist/index.html
node --test tests/*.test.mjs            # alle Tests (prüfen auch die gebündelte Datei)
node --test tests/assistant.test.mjs    # eine Testdatei
node scripts/check-links.mjs            # externe Links, braucht Netz, nicht Teil der Tests
```

Vor jedem Commit: bauen, testen, `git diff --check`, Diff lesen. `dist/index.html` gehört mit in den Commit; die CI („Build und Tests“) bricht ab, wenn die Datei nicht zum Quellcode passt. Node 24 laut `.nvmrc`; Build und Tests laufen auch unter Node 22.

## Aufbau

- `src/*.mjs`: je Bereich ein Dreiersatz `*-data` (Daten), `*-core` (Logik, getestet), `*-ui` (Oberfläche). Bereiche: vehicle, catalog, workshop, learning, documents, manual, assistant. Dazu `core.mjs` (Suche, Validierung, CSV, URL-Prüfung), `data.mjs` (Startbestand, `META`), `draw.mjs` (SVG), `app.mjs` (Bedienlogik, Speicherung, Sicherung).
- `build.mjs`: Die Liste `MODULES` legt Inhalt und Reihenfolge des Bündels fest. Ein neues Modul muss dort eingetragen werden. Import-Zeilen und `export` vor Deklarationen werden entfernt, alles läuft in einer IIFE; andere Modulanweisungen lassen den Build abbrechen (`assertBundled`).
- Die Content-Security-Policy entsteht im Build mit dem SHA-256 des Skripts (`cspFor`). Neue externe Ziele nur bewusst und begründet in `connect-src` aufnehmen.
- `src/index.html` ist die Vorlage mit Platzhaltern. `dist/index.html` nie von Hand bearbeiten.
- `data/*.json`: redaktionelle Register, immer zusammen mit den passenden Datenmodulen pflegen.
- `dist/catalog/`, `dist/assets/`: Laufzeitdateien der Cloudfassung (Katalog, Bilder), versioniert.
- Persönliche Projektlisten, Notizen und zugeordnete Originale bleiben im Browser des Nutzers, nicht im Repository.

## Fachliche Regeln

- Keine Drehmomente, Füllmengen oder Sollwerte; herstellerspezifische Fehlercodes nicht deuten.
- Keine Teilematches, Passungen oder Freigaben aus Modellnamen ableiten. Widersprüche nicht als bestätigte Referenz ausgeben.
- Neue Teile- und Serviceangaben brauchen Quelle, Variantenabgrenzung und den zutreffenden Prüfstatus.
- Schlüsselwörter im Assistenten normalisiert schreiben (klein, ä→ae, ß→ss); `tests/assistant.test.mjs` prüft die Verweise.
- WebLLM-Update: Version, URL und SHA-256 in `src/assistant-data.mjs` gemeinsam ändern (Details in CONTRIBUTING.md).
- Neue Bilder und Texte nur mit dokumentierten Nutzungsrechten. Katalogdaten haben keine Weitergabelizenz: Repository und Cloudfassung bleiben privat.
- Nie committen: PDFs, Browser-Backups, VINs, Kennzeichen, Zugangsdaten, API-Schlüssel.
- Neue Version: `META` in `src/data.mjs`, `ASSIST_META` in `src/assistant-data.mjs`, README-Titel, `package.json`, `CHANGELOG.md` und `docs/REVIEW.md` gemeinsam anpassen.
- Second Brain (Lesekopie) und Second Brain Inbox: Diese Datei autorisiert dort keine Änderungen.

## Stil

- Oberfläche, Doku und Commit-Nachrichten auf Deutsch; Commit-Betreff kurz und beschreibend wie im bestehenden Verlauf.
- Den vorhandenen kompakten Code-Stil übernehmen. `.editorconfig`: UTF-8, LF, abschließende Leerzeile.
- Oberflächen-Änderungen im Browser prüfen, auf Desktop und in schmaler Breite (z. B. mit Playwright gegen `dist/index.html`).
- Für jede Änderung ein eigener Branch und ein Pull Request nach `main`.

## Arbeitsweise (Karpathy-Regeln)

Die Regeln machen vorsichtiger statt schneller. Bei trivialen Aufgaben mit Augenmaß anwenden.

### 1. Erst denken, dann programmieren
- Annahmen ausdrücklich nennen. Bei Unsicherheit fragen.
- Gibt es mehrere Deutungen, sie zeigen statt still eine zu wählen.
- Gibt es einen einfacheren Weg, ihn vorschlagen und begründet widersprechen.
- Ist etwas unklar: anhalten, benennen, fragen.

### 2. Einfachheit zuerst
- Nur der Code, der die Aufgabe löst. Nichts auf Vorrat.
- Keine Funktionen, die nicht verlangt sind; keine Abstraktion für Code, der nur einmal gebraucht wird; keine ungefragte Konfigurierbarkeit.
- Keine Fehlerbehandlung für Fälle, die nicht eintreten können.
- Werden es 200 Zeilen, wo 50 reichen, neu schreiben. Prüffrage: Würde eine erfahrene Entwicklerin das überladen finden?

### 3. Chirurgische Änderungen
- Nur anfassen, was die Aufgabe verlangt. Benachbarten Code, Kommentare und Formatierung nicht „verbessern“, nichts umbauen, was funktioniert.
- Bestehenden Stil übernehmen, auch wenn man es anders machen würde.
- Toten Code, der schon vorher da war, melden statt löschen. Was durch die eigene Änderung überflüssig wird (Importe, Variablen, Funktionen), entfernen.
- Test: Jede geänderte Zeile lässt sich direkt auf die Aufgabe zurückführen.

### 4. Zielgerichtet arbeiten
- Aufgaben in prüfbare Ziele übersetzen: „Fehler beheben“ → erst ein Test, der den Fehler zeigt, dann grün machen. „Umbauen“ → Tests vorher und nachher grün.
- Bei mehreren Schritten einen kurzen Plan mit Prüfung je Schritt: `1. [Schritt] → Prüfung: [Check]`.
- Klare Ziele erlauben selbstständiges Weiterarbeiten bis zur Erfüllung; für längere Aufgaben in Claude Code `/goal` mit einem prüfbaren Ziel nutzen. Vage Ziele („soll funktionieren“) erzwingen ständige Rückfragen.

Quelle: frei übersetzt und gekürzt nach github.com/forrestchang/andrej-karpathy-skills (MIT-Lizenz), das Andrej Karpathys Beobachtungen zu typischen Fehlern von KI-Programmierhilfen zusammenfasst.
