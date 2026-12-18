# ADR 0009 – Gemeinsame UI-Prüfung und lokale Grafikressourcen

- Status: Angenommen
- Datum: 2026-12-18
- Entscheider: Projektverantwortlicher
- Ersetzt: –
- Ersetzt durch: –

## Kontext

Symcon, Home Assistant und Standalone nutzen denselben Z2M-Regeleditor in
verschiedenen Hosts. Ein gemeinsamer Fehler kann drei Produkte betreffen.
Ein bestandener Test im Desktopfenster belegt dabei keine Bedienbarkeit in
einer Kachel oder hinter Ingress.

## Entscheidung

Die [vier Standards](../standards/README.md) beschreiben gemeinsame Kriterien.
Die lokalen Arbeitsregeln legen die Prüfungen im jeweiligen Host fest.
Impeccable unterstützt die UI-Prüfung, Supericons die Symbolauswahl und
Diagram Builder die Ablaufdokumentation. Die Projektdateien und Tests bleiben
maßgeblich. Alle drei Werkzeuge sind Entwicklungshilfen.

## Alternativen

Drei vollständig getrennte Regelwerke könnten beim selben Editor voneinander
abweichen. Ein verpflichtender Plugin-Aufruf im Build würde die Prüfung an
Konten und Verfügbarkeit externer Werkzeuge koppeln.

## Folgen

Einzelne Klone bleiben eigenständig prüfbar. Bei geänderten gemeinsamen Regeln
die lokalen Kurzfassungen abgleichen. Keine neuen Build-, CI- oder
Laufzeitabhängigkeiten. Bestehende Grafiken bei fachlichen Änderungen prüfen.

## Nachweise

Die Desktop-ADRs 0005 und 0007 beschreiben gemeinsame Quellen und Ingress.
Symcon_Z2MAutomations ADR 0035 beschreibt den versionierten Import.
Die [Prüfmatrix](../standards/UI_QUALITY.md) trennt gemeinsame und lokale Nachweise.
