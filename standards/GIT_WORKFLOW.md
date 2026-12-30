# Git-Workflow

## Zweige

- `dev` ist der dauerhafte Arbeits- und Integrationszweig. Beginne freigegebene Aufgaben auf einem kurzlebigen Branch vom aktuellen Zielstand.
- `dev` bleibt nach Merges bestehen und ist vom automatischen Löschen ausgenommen.
- `main` repräsentiert in den üblichen Burki24-Modul-Repositories den stabilen beziehungsweise veröffentlichten Stand.
- Zusätzliche dauerhafte Versionszweige werden ausschließlich nach der dokumentierten Praxis des jeweiligen Repositories verwendet.

## Verbindlicher PR-Ablauf

Die Freigabe des Eigentümers vom 30.12.2026 gilt für die in `C:\git\AGENTS.md` ausdrücklich aufgeführten aktiven Symcon-Repositories unter `Burki24`. Sie umfasst eigene beauftragte Änderungen bis zum geprüften Merge auf die Entwicklungslinie. Die Freigabe gilt auch bei fehlendem serverseitigem Branchschutz. Ausgenommene Projekte und fremde Pull Requests behalten ihre eigenen Zuständigkeiten.

1. Prüfe Konto, Repository, Remote, Index, Arbeitsbaum und bestehende Worktrees. Ermittle den aktiven Zielbranch. Verwende für OpenCalendar 2.1 / Symcon 9.0 `dev` und für 3.0 / Symcon 9.1 `dev_9.1`. Halte beide Linien getrennt.
2. Hole den Remote-Stand und erstelle je Aufgabe und Ziel einen eigenen Branch `codex/<aufgabe>` von `origin/<ziel>`. Nutze bei Bedarf einen separaten Worktree. Bewahre fremde Änderungen, vorgemerkte Dateien und GitHub-Desktop-Entwürfe.
3. Prüfe die Änderung nach den Projektregeln. Kontrolliere vor dem Commit Remote, Branch, Index, Diff, Secrets und Zeilenenden. Committe nur beauftragte Dateien mit englischem Betreff und Text. Pushe ausschließlich den Aufgabenbranch und erstelle den PR auf die geprüfte Entwicklungslinie.
4. Warte die erforderlichen Style-, Test- und Projektprüfungen ab. Behebe eigene Fehler auf dem Aufgabenbranch. Fehlende, abgebrochene oder unerwartet übersprungene Pflichtprüfungen sind offen. Prüfe nach Änderungen erneut. Kontrolliere Ziel, aktuellen Head-SHA, Diff, CI und offene Einwände unmittelbar vor dem Merge. Übernimm nur den eigenen erfolgreich geprüften PR, ohne Schutzregeln zu umgehen.
5. Bestätige den Merge auf GitHub. Entferne nur den eigenen unveränderten temporären Branch und den sauberen zugehörigen Worktree. Prüfe automatisch erzeugte Metadaten, Bot-Diff und Abschluss-CI am endgültigen Remote-Stand. Aktualisiere saubere lokale Zielbranches ausschließlich per Fast-Forward. Melde offene Punkte.

Direkte Pushes auf dauerhafte Branches, Force-Pushes und das Löschen dauerhafter Branches sind ausgeschlossen. Bestehende Bot-Rechte sind nur für die vorgesehenen Automatisierungen bestimmt. Für Änderungen an stabilen Branches, Releases, Tags, Helper-Verteilungen und Eingriffe in laufende Systeme ist ein gesonderter Auftrag nötig.

## Release und Rücksynchronisierung

1. Bereite den Release-Stand auf `dev` vor und führe die vorgesehenen Prüfungen aus.
   Ordne die unveröffentlichten Changelog-Einträge der ausdrücklich bestätigten Version und dem Veröffentlichungsdatum zu; gleiche die Version mit `library.json` ab, gemäß [`CHANGELOG.md`](CHANGELOG.md).
2. Führe `dev` über einen geprüften Pull Request nach `main`.
3. Erstelle Tags und Releases nur vom geprüften stabilen Stand.
4. Synchronisiere das Merge-Ergebnis aus `main` anschließend zurück nach `dev`, damit beide Zweige denselben veröffentlichten Ausgangspunkt besitzen.

Die Rücksynchronisierung wird nicht durch Neuanlage oder Löschen von `dev` ersetzt. Projekte mit weiteren dauerhaften Zweigen beschreiben ihre Zielrichtung und Rücksynchronisierung ausdrücklich in der lokalen `AGENTS.md`.

## Änderungen vorbereiten

1. Prüfe den Git-Status und vorhandene lokale Änderungen. Prüfe den vorgesehenen Ausgangs- und Zielbranch.
2. Aktualisiere die Arbeitsgrundlage nach dem im Projekt erlaubten Verfahren.
3. Halte die Änderung eng am Auftrag und vermische keine unabhängigen Aufräumarbeiten.
4. Führe die betroffenen Tests sowie Style- und Strukturprüfungen aus.
5. Prüfe den vollständigen Diff auf versehentliche Änderungen, Secrets und generierte Dateien.

### Automatisch verteilte Helper vor dem Modul-Commit

Lokale Helper-Testkopien dürfen nicht als konkurrierender Stand zum automatischen Helper-Sync im Arbeitsbaum verbleiben. Vor einem erforderlichen Pull gilt der verbindliche Ablauf unter [`HELPER_USAGE.md`](HELPER_USAGE.md#lokale-testbundles-und-automatische-verteilung): sichern, mit dem eingehenden Paket vergleichen, nur belegte redundante Teständerungen entfernen und alle übrigen Änderungen erhalten. Übernimm den regulären Helper-Stand vor den darauf aufbauenden Moduländerungen gemäß der jeweils geltenden Freigabe. Ein pauschales Stash oder Verwerfen der Moduländerungen ersetzt diesen Abgleich nicht.

### Zeilenenden

- Neue und bearbeitete Textdateien werden standardmäßig mit LF geschrieben.
  Maßgeblich sind die für den konkreten Pfad wirksamen Repository-Attribute.
  Eine ausdrücklich vereinbarte CRLF-Ausnahme bleibt erhalten.
- Repositories legen den Standard in `.gitattributes` fest:

  ```gitattributes
  * text=auto eol=lf
  ```

  Vorhandene pfadspezifische Ausnahmen müssen weiterhin greifen. Insbesondere
  bleiben bytegenau ausgelieferte Fremdartefakte mit `-text` ausgenommen;
  Binärdateien werden nicht als Text normalisiert.
- Auch Skripte, Generatoren und Coding-Agenten schreiben Textdateien direkt
  mit den vereinbarten Zeilenenden. Für Editor-Konfigurationen gilt dieselbe
  Vorgabe. Sich auf eine spätere Git-Konvertierung zu verlassen, genügt nicht.
- Vor der Übergabe werden neue und geänderte Dateien auf ihre tatsächlichen
  Zeilenenden geprüft. Für getrackte Dateien zeigt `git ls-files --eol` Index,
  Arbeitsbaum und Attribute; neue Dateien sind zusätzlich direkt zu prüfen.
  Bei LF-Pfaden dürfen keine CRLF- oder gemischten Zeilenenden zurückbleiben.
  `git diff --check` ergänzt diese Prüfung, ersetzt sie aber nicht.
- Die Warnung über eine bevorstehende CRLF-/LF-Konvertierung wird durch korrekt
  geschriebene Dateien behoben. Globale Git-Einstellungen oder Warnungen werden
  dafür nicht geändert beziehungsweise unterdrückt. Es erfolgt keine pauschale
  Renormalisierung, kein Staging und kein Überschreiben fremder Änderungen.

## Commits und Pull Requests

- Commits sind thematisch geschlossen und verständlich beschrieben.
- Für freigegebene Arbeiten gilt der [PR-Ablauf](#verbindlicher-pr-ablauf). Sonst gelten die [Regeln für den Commit-Entwurf](#commit-entwurf-in-github-desktop).
- Ein Pull Request erklärt Problem, Lösung, Auswirkungen und Prüfungen.
- Architekturentscheidungen und notwendige Dokumentationsänderungen gehören in denselben fachlichen Zusammenhang.
- Fehlgeschlagene oder nicht ausgeführte Prüfungen werden nicht verschwiegen.
- Merge, Tagging, Release und Veröffentlichung erfolgen nur mit entsprechender Berechtigung und ausdrücklichem Auftrag.

### Commit-Entwurf in GitHub Desktop

Diese Übergabe gilt außerhalb der oben beschriebenen Freigabe für jeden vorbereiteten Commit, auch bei reinen Dokumentationsänderungen, CI-Anpassungen und gemeinsamen Prüfberichten. Sie gilt ebenso, wenn der Benutzer später committet oder auf einzelne Test-PRs verzichtet.

1. Ordne die geprüften Änderungen dem richtigen lokalen Repository und Branch zu. Prüfe beides in GitHub Desktop. Bei mehreren Repositories bearbeitest du jedes einzeln.
2. Trage unter `Changes` den einzeiligen englischen Commit-Betreff in `Summary` und die kurze englische Erläuterung in `Description` ein. Beschreibe jeweils nur die Änderungen des vorgesehenen Commits.
3. Bewahre bereits vorhandene Entwürfe. Ersetze abweichende Texte nur auf ausdrücklichen Wunsch. Bei mehreren geplanten Commits im selben Repository belege die Felder für den nächsten Commit und halte weitere Texte getrennt bereit.
4. Lies beide Felder nach dem Eintragen erneut aus und prüfe die Zuordnung zum Repository. Lass Dateiauswahl, Git-Index und Branch unverändert. Löse weder Commit noch Push aus.

Unter Windows kannst du das lokale Repository mit `github open "<Repository-Pfad>"` in GitHub Desktop öffnen. Nutze Windows UI Automation ohne Bildschirmaufnahme. Die Felder können als `ComboBox` mit den Namen `Commit summary` und `Commit description` erscheinen. Über `ValuePattern` lassen sich beide gezielt lesen und beschreiben. Verwende keine blinden Tastatureingaben.

Ist der Eintrag oder die Prüfung der Felder nicht möglich, nenne den konkreten Grund und liefere die Texte für das betroffene Repository in zwei getrennten kopierbaren Reintextblöcken im Chat. Nach erfolgreicher Übergabe genügt eine kurze Bestätigung, sofern das Zielprojekt keine zusätzliche Textausgabe verlangt.

## Konflikte und Abweichungen

Konflikte werden anhand der aktuellen Architektur gelöst, nicht durch pauschales Überschreiben. Dauerhafte Abweichungen von diesem Workflow werden in der lokalen `AGENTS.md` dokumentiert; Architekturfolgen erhalten bei Bedarf ein ADR.

Die Entscheidung für das dauerhafte Branch-Modell steht in [`ADR 0005`](../adr/0005-use-persistent-dev-main-workflow.md).
