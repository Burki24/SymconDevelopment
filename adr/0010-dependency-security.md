# ADR 0010 – Verbindliche Sicherheitsprüfung von JavaScript-Abhängigkeiten

- Status: Angenommen
- Datum: 2026-12-18
- Entscheider: Projektverantwortlicher
- Ersetzt: –
- Ersetzt durch: –

## Kontext

Symcon-Module können npm ausschließlich für Tests verwenden. Andere Projekte
bauen damit ausgelieferte Dateien oder installieren Laufzeitpakete. In allen
drei Fällen führt die Entwicklung Werkzeuge aus dem Abhängigkeitsbaum aus.
Eine Prüfung allein der Produktionspakete lässt ganze Testprojekte ungeprüft.

## Entscheidung

Der [gemeinsame Standard](../standards/DEPENDENCY_SECURITY.md) gilt für
Symcon, Home Assistant, Standalone und eigenständige JavaScript-Projekte.
Er ergänzt die [gemeinsame CI-Basis](0004-use-symcon-moduleci.md).
Für jedes eigenständige npm-Projekt ist ein explizites Audit einschließlich
der Entwicklungsabhängigkeiten verbindlich. Für pnpm und Yarn gilt dieselbe
Mindestanforderung. Befunde ab `moderate` und technische Fehler blockieren
die CI, die automatische Versionierung und die Veröffentlichung.

## Alternativen

Ein rein informativer Bericht erlaubt eine Freigabe trotz bekannter
Schwachstellen. Ein pauschaler npm-Schritt in allen Repositories würde
auch Projekte ohne npm-Abhängigkeiten an die Registry binden. Ein Audit
allein im Testworkflow lässt unabhängig gestartete Versionsläufe ungeschützt.

## Folgen

Jedes Projekt ordnet seine Lockfiles den zuständigen Workflows zu. Gemeinsam
genutzte Prüfungen müssen denselben Stand abdecken. Ein Ausfall der Registry
kann die Freigabe verzögern. Nach Behebung der Ursache ist die Prüfung zu
wiederholen. Vor einer Veröffentlichung ist ein aktuelles Ergebnis erforderlich.
Die Einführung in bestehenden Repositories erfolgt projektspezifisch.

## Nachweise

Die Workflows von `Symcon_Z2MAutomations` prüfen die Testabhängigkeiten vor
Modultests und Versionierung. `HA_Z2M-Automations` prüft Entwicklung und
Veröffentlichung getrennt. `Z2M-Automations` verwendet ein gemeinsames
Workspace-Lockfile. Die [Testvorgaben](../standards/TESTING.md#lokale-sicherheitsprüfung)
beschreiben den Nachweis der Abbruchbedingungen.
