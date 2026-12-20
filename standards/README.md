# Standards

Diese Dokumente übersetzen die Engineering-Prinzipien in konkrete gemeinsame Regeln für Burki24-Symcon-Projekte. Die vorhandene Architektur und begründete projektspezifische Abweichungen bleiben zu berücksichtigen.

## Entwicklung

- [`MODULE_STRUCTURE.md`](MODULE_STRUCTURE.md): Repository- und Modulaufbau
- [`PHP_STYLE.md`](PHP_STYLE.md): PHP-Plattform, Code- und Formatierungsregeln
- [`HELPER_USAGE.md`](HELPER_USAGE.md): Zuständigkeit und Nutzung gemeinsamer Helper
- [`CONFIGURATION_FORM.md`](CONFIGURATION_FORM.md): statische und dynamische Konfigurationsformulare
- [`VARIABLE_PRESENTATION.md`](VARIABLE_PRESENTATION.md): native Variablendarstellungen und Actions
- [`SOURCE_VARIABLE_IDENTITY.md`](SOURCE_VARIABLE_IDENTITY.md): Variablen-ID als technische Identität konfigurierter Quellen
- [`MIGRATIONS.md`](MIGRATIONS.md): kompatible, wiederholbare Modulmigrationen
- [`README_CONTENT.md`](README_CONTENT.md): Benutzer-READMEs ohne Fehlerdiagnose und Entwicklungshinweise
- [`CHANGELOG.md`](CHANGELOG.md): sichtbare Änderungen, Format und Versionszuordnung

## Oberflächen und visuelle Dokumentation

Für Symcon gelten diese Regeln zusammen mit den Modulstandards. Home Assistant
und Standalone übernehmen die gemeinsamen Teile über ihre lokalen Arbeitsregeln.
Siehe [ADR 0009](../adr/0009-ui-review-and-assets.md).

- [Gestaltung](UI_DESIGN.md) für Bedienabläufe, Farben und Plattformgrenzen
- [Qualitätsprüfung](UI_QUALITY.md) mit Impeccable und praktischen Nachweisen
- [Symbole](ICONS.md) mit Supericons, Lizenznachweis und SVG-Prüfung
- [Visuelle Dokumentation](VISUAL_DOCUMENTATION.md) mit Mermaid und Diagram Builder

## Qualität und Zusammenarbeit

- [`TESTING.md`](TESTING.md): Testziele, Ablage und Nachweise
- [Plugins für Regressionen, Diagramme und Workflows](PLUGINS.md) mit Einsatzgrenzen und lokalen Prüfbeispielen
- [`DEBUG_OUTPUT.md`](DEBUG_OUTPUT.md): verständliche deutsche Debug-Ausgaben mit Vorgangsbezug und Schnittstellenergebnissen
- [`CI.md`](CI.md): gemeinsame CI-Basis
- [Sicherheitsprüfung der Abhängigkeiten](DEPENDENCY_SECURITY.md) für npm, pnpm und Yarn
- [`GIT_WORKFLOW.md`](GIT_WORKFLOW.md): Branches, Pull Requests und Releases
- [`PRIVATE_DATA.md`](PRIVATE_DATA.md): Geheimnisse und installationsbezogene Daten
- [`SYMCON_ACCESS.md`](SYMCON_ACCESS.md): Rollen und erlaubter Umfang bei Entwicklungs- und Produktivzugriffen

Ein Standard beschreibt gemeinsame Mindestanforderungen. Langfristige Entscheidungen hinter einer Regel werden zusätzlich als ADR dokumentiert; praktische Diagnose- und Lösungsmuster gehören in die Knowledge Base.
