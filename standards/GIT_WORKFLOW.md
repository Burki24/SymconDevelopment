# Git-Workflow

## Zweige

- `dev` ist der dauerhafte Arbeits- und Integrationszweig. Bearbeite jede Aufgabe direkt auf `dev`.
- `dev` bleibt nach Merges bestehen und ist vom automatischen Löschen ausgenommen.
- `main` repräsentiert in den üblichen Burki24-Modul-Repositories den stabilen beziehungsweise veröffentlichten Stand.
- Zusätzliche dauerhafte Versionszweige werden ausschließlich nach der dokumentierten Praxis des jeweiligen Repositories verwendet.

## Release und Rücksynchronisierung

1. Bereite den Release-Stand auf `dev` vor und führe die vorgesehenen Prüfungen aus.
   Ordne die unveröffentlichten Changelog-Einträge der ausdrücklich bestätigten Version und dem Veröffentlichungsdatum zu; gleiche die Version mit `library.json` ab, gemäß [`CHANGELOG.md`](CHANGELOG.md).
2. Führe `dev` über einen geprüften Pull Request nach `main`.
3. Erstelle Tags und Releases nur vom geprüften stabilen Stand.
4. Synchronisiere das Merge-Ergebnis aus `main` anschließend zurück nach `dev`, damit beide Zweige denselben veröffentlichten Ausgangspunkt besitzen.

Die Rücksynchronisierung wird nicht durch Neuanlage oder Löschen von `dev` ersetzt. Projekte mit weiteren dauerhaften Zweigen beschreiben ihre Zielrichtung und Rücksynchronisierung ausdrücklich in der lokalen `AGENTS.md`.

## Änderungen vorbereiten

1. Prüfe den Git-Status und vorhandene lokale Änderungen. Wechsle vor der Bearbeitung auf `dev`.
2. Aktualisiere die Arbeitsgrundlage nach dem im Projekt erlaubten Verfahren.
3. Halte die Änderung eng am Auftrag und vermische keine unabhängigen Aufräumarbeiten.
4. Führe die betroffenen Tests sowie Style- und Strukturprüfungen aus.
5. Prüfe den vollständigen Diff auf versehentliche Änderungen, Secrets und generierte Dateien.

## Commits und Pull Requests

- Commits sind thematisch geschlossen und verständlich beschrieben.
- Der Benutzer erstellt seine Commits selbst. Der Agent übergibt für jeden vorbereiteten Commit einen einzeiligen Betreff und eine kurze Erläuterung der Änderung.
- Stelle Betreff und Erläuterung im Chat in zwei getrennten Reintextblöcken bereit. Überschriften und Hinweise stehen außerhalb der kopierbaren Blöcke. Der Git-Index bleibt bei der Übergabe unberührt.
- Ein Pull Request erklärt Problem, Lösung, Auswirkungen und Prüfungen.
- Architekturentscheidungen und notwendige Dokumentationsänderungen gehören in denselben fachlichen Zusammenhang.
- Fehlgeschlagene oder nicht ausgeführte Prüfungen werden nicht verschwiegen.
- Merge, Push, Tagging, Release und Veröffentlichung erfolgen nur mit entsprechender Berechtigung und ausdrücklichem Auftrag.

## Konflikte und Abweichungen

Konflikte werden anhand der aktuellen Architektur gelöst, nicht durch pauschales Überschreiben. Dauerhafte Abweichungen von diesem Workflow werden in der lokalen `AGENTS.md` dokumentiert; Architekturfolgen erhalten bei Bedarf ein ADR.

Die Entscheidung für das dauerhafte Branch-Modell steht in [`ADR 0005`](../adr/0005-use-persistent-dev-main-workflow.md).
