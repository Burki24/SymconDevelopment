# Plugins für Tests und Workflow-Prüfungen

Wähle die Prüfung nach der Änderung. Die Plugins helfen bei der Vorbereitung
und Auswertung. Ohne Plugin gelten dieselben fachlichen Kriterien. Nutze dann
die vorhandenen Projekttests und vergleiche die Ergebnisse von Hand. Kein
Plugin wird Build-, CI- oder Laufzeitabhängigkeit.

| Wenn sich das ändert | Werkzeug | Ergebnis für die Übergabe |
| --- | --- | --- |
| Gemeinsamer Code, Adapter oder Releaseumfang | [Web QA & Release](#regressionen) | Betroffene Hosts, Testfälle und offene Nachweise |
| Datenaufbereitung, Renderer oder Bedienung eines Diagramms | [Build Web Data Visualization](#diagramme) | Sollwerte, geladene Darstellung und überprüfte Interaktion |
| GitHub Actions, Berechtigungen oder Versionsverweise | [Awesome Maintainer Defense](#workflows) | Geprüfte Änderungen und begründete Bewertung der Hinweise |

Lokale Projektregeln bestimmen den Geltungsbereich. Home Assistant und
Standalone übernehmen nur die dort vereinbarten Teile. Für externe Forks
und JSLive gelten die eigenen Regeln.

## Regressionen

1. Mit `plan-regression` den Weg von der geänderten Quelle über Paket und
   Adapter bis zum Verbraucher verfolgen. Pro betroffenem Host den getesteten
   Stand, Pflichtfälle, gezielte Zusatztests, kurze Funktionsprüfungen und
   begründete Auslassungen festhalten.
2. Fehler vor der Korrektur reproduzieren. Danach denselben Fall und die
   [Projektsuite](TESTING.md) ausführen. Beim Z2M-Designer zum Beispiel mit
   simulierter Uhr kurz vor, genau auf und nach der Frist prüfen. Ab der
   Frist darf kein neuer Übertragungsbefehl starten. Eine verspätete
   Bestätigung eines bereits gesendeten Speicherbefehls bleibt gültig.
3. Für einen Laufvergleich die Ergebnisse lokal gemäß
   `examples/test-run-previous.json` und `examples/test-run-current.json`
   aufbereiten. `scope_id` und `environment` müssen übereinstimmen, die
   `run_id` muss sich unterscheiden. Testfälle über `id`, `project` und
   `variant` zuordnen. Aus dem Plugin-Verzeichnis mit den eigenen Pfaden
   ausführen.

```sh
python scripts/compare_test_runs.py previous.json current.json
```

Prüfe `mandatory_review_count` und die einzelnen Ergebnisse. Fehlende,
übersprungene und erst nach Wiederholung bestandene Pflichtfälle gesondert
klären. Vergleiche beide Läufe mit der geplanten Fallliste. In beiden Läufen
fehlende Tests erkennt das Skript nicht. Exitcode 0 bestätigt den Vergleich
und erteilt keine Freigabe.

## Diagramme

Nutze `testing-data-visualizations` und für die zugängliche Bedienung
`accessibility-and-inclusive-visualization` ergänzend zur
[Oberflächenprüfung](UI_QUALITY.md).

1. Leite aus einem kleinen synthetischen Datensatz die erwarteten Punkte,
   Reihen, Einheiten und Achsen ab. Prüfe je nach Vertrag falsche Reihenfolge,
   Lücken, Nullwerte und negative Werte. Unterscheide fehlende Werte von 0.
2. Kontrolliere die tatsächlich ausgelieferte Seite einschließlich lokaler
   Skripte und Ladereihenfolge. In SymconECharts prüft
   `node tests/browser_fixture_assets.mjs` das erzeugte HTML. Starte die
   betroffenen Seiten anschließend im Browser und prüfe Runtime, Instanz,
   Canvas oder SVG mit positiver Größe, Daten und Initialisierungsfehler.
3. Teste relevante Aktionen wie Auswahl, Tooltip und Zoom mit Eingaben und
   überprüfe den Folgezustand. Prüfe Tastatur, Fokus, verständliche Namen
   und eine zugängliche Alternative zu rein grafischen Werten. Belege die
   [Scrollgrenzen](TESTING.md#mausrad-und-scrollbedienung-von-visualisierungen)
   je Host. Kennzeichne simulierte Einbettungen und offene native Prüfungen.

## Workflows

Verwende `audit-repository-workflows` lokal im Modus `audit`. Prüfe vor
der Änderung den vollständigen Bericht. Ersetze `ZIEL` durch den Pfad zum
Repository und `BERICHT.json` durch einen Pfad außerhalb des Arbeitsbaums.
Führe den ersten Befehl vor und den zweiten nach der Änderung im
Plugin-Unterordner `skills/audit-repository-workflows` aus.

```sh
python -B scripts/run_auditor.py audit ZIEL --format json --output BERICHT.json
python -B scripts/run_auditor.py audit ZIEL --baseline BERICHT.json --new-only --format json
```

- Vergleiche denselben Prüfumfang mit derselben Werkzeugversion. Prüfe auch
  den vollständigen Folgebericht und den Git-Diff. Gleichbleibende Hinweise
  können geänderte Referenzen verdecken.
- Bei `MD-WF-003` Branch, veröffentlichten Tag und vollständigen Commit-Hash
  unterscheiden. Prüfe Tag-Ziel, Action-Vertrag und [CI-Standard](CI.md).
  Der Wechsel von `main` auf einen freigegebenen Tag kann den Hinweis
  bestehen lassen, weil auch ein Tag verschoben werden kann.
- Bei `MD-WF-006` Auslöser, Tokenrechte, Checkout und tatsächlichen Bedarf
  für einen Bot-Push im jeweiligen Job prüfen. Lokale Dateien belegen keine
  serverseitigen Einstellungen. Keine automatische Korrektur anwenden.

## Grenzen und Nachweis

Verwende lokale, synthetische Testdaten. Halte Berichte und Rohdaten aus
dem Repository und gib keine privaten Daten an externe Dienste weiter.
Deaktiviere automatische Screenshots, Videos und Traces auch bei Fehlern.
Bildschirmaufnahmen und bildbasierte Steuerung erfordern vorherige ausdrückliche
Zustimmung für die aktuelle Aufgabe mit Ziel, Zweck und Umfang.

Halte bei Plugin-Nutzung Version, geprüften Stand, Erwartung, Beobachtung und
offene Punkte fest. Die Prüfung umfasst keine automatische Veröffentlichung
und erteilt keine Berechtigung für Systemzugriffe. Es gelten
[Datenschutz](PRIVATE_DATA.md), [Systemzugriff](SYMCON_ACCESS.md) und
[Git-Workflow](GIT_WORKFLOW.md).
