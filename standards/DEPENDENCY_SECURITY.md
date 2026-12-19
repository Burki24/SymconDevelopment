# Sicherheitsprüfung von JavaScript-Abhängigkeiten

Für Symcon, Home Assistant, Standalone und eigenständige JavaScript-Projekte
gilt dieselbe Mindestanforderung. Bekannte Schwachstellen ab `moderate` und
fehlgeschlagene Prüfungen blockieren die CI, die automatische Versionierung
und die Veröffentlichung.

## Prüfumfang

- Prüfe alle direkt und indirekt verwendeten Pakete einschließlich der
  Entwicklungs-, Build-, Test- und Dokumentationsabhängigkeiten. Das gilt auch
  für Projekte, die ausschließlich `devDependencies` haben.
- Ermittle die Paketverzeichnisse aus den Manifesten, Lockfiles und den
  Installationsschritten der Workflows. Prüfe jedes eigenständige npm-Projekt
  im Verzeichnis seiner versionierten `package-lock.json` oder
  `npm-shrinkwrap.json`, auch in Unterverzeichnissen wie `.tools/echarts-runtime`.
  Bei npm-Workspaces mit gemeinsamem Lockfile genügt die vollständige Prüfung
  an der Workspace-Wurzel. Ein fehlendes erforderliches Lockfile ist ein Fehler.
- Bei pnpm oder Yarn verwende eine gleichwertige Prüfung mit derselben
  Abdeckung und Abbruchschwelle. Dokumentiere den Befehl für die eingesetzte
  Version des Paketmanagers. Projekte ohne entsprechende Abhängigkeiten
  benötigen weder npm noch einen zusätzlichen Audit-Job.

## npm-Befehl

Ergänze in der jeweiligen `package.json` das folgende Skript unter `scripts`.
Erhalte die vorhandenen Skripte und strengere Prüfungen.

```json
{
  "scripts": {
    "audit:dependencies": "npm audit --include=dev --audit-level=moderate"
  }
}
```

Für die Bestandsaufnahme in einem Projekt ohne dieses Skript kannst du
`npm audit --include=dev --audit-level=moderate` direkt ausführen.

`--include=dev` bezieht die Entwicklungsabhängigkeiten auch bei
`NODE_ENV=production` ein. Die Schwelle steuert den Exitcode. Niedrigere
Befunde bleiben im Bericht sichtbar. Beachte lokal und in der CI die
Vorgaben des Projekts für Node.js und npm.

## Einbindung in die CI

Führe das Audit bei Pushes und Pull Requests im bestehenden Testworkflow
direkt nach der Installation aus. Der folgende Ausschnitt für GitHub Actions
setzt voraus, dass die Installation ohne Lifecycle-Skripte auskommt.

```yaml
- name: Install locked dependencies
  run: npm ci --ignore-scripts --no-audit --no-fund
- name: Audit npm dependencies
  run: npm run audit:dependencies
```

Setze bei Unterverzeichnissen für beide Schritte dasselbe `working-directory`.
Behalte erforderliche, geprüfte Installationsoptionen des Projekts bei.
`--no-audit` beim Installieren vermeidet eine doppelte Abfrage. Der
nachfolgende explizite Audit-Schritt ist verbindlich.

- Für **Tests und Builds** genügt ein gemeinsamer erfolgreicher Audit-Job
  für denselben Commit und dieselben Lockfiles. Verknüpfe abhängige Jobs
  in GitHub Actions über `needs`, damit ein Fehler die Freigabe verhindert.
  Parallele Browser- oder Plattformtests brauchen keinen eigenen Audit-Aufruf.
- Prüfe bei **automatischer Versionierung** den tatsächlich ausgecheckten Stand
  vor dem Versionscommit. Ein unabhängig gestarteter Workflow muss das Audit
  selbst ausführen, wenn er den Erfolg der Prüfung für diesen Stand nicht
  verbindlich voraussetzt.
- Prüfe bei der **Veröffentlichung** den freizugebenden Stand erneut vor dem Bau
  oder der Freigabe der Release-Artefakte. Seit dem Entwicklungslauf können
  neue Sicherheitsmeldungen vorliegen.

## Auswertung und Behebung

| Ergebnis | Verbindliches Verhalten |
| --- | --- |
| Keine Befunde | Prüfung bestanden |
| Nur `info` oder `low` | Befunde sichtbar melden und bewerten, der Lauf darf fortfahren |
| `moderate`, `high` oder `critical` | Lauf abbrechen und betroffene Abhängigkeiten beheben |
| Technischer Fehler, etwa keine verwertbare Antwort der Registry | Lauf abbrechen, Ursache klären und Prüfung wiederholen |

Gib den Fehlerstatus unverändert weiter. Verwende weder `continue-on-error`
noch `|| true` und schließe keine betroffenen Pakete aus. Aktualisiere die
Abhängigkeiten gezielt, prüfe die Änderungen am Lockfile und wiederhole
anschließend Audit und Tests. Führe in der CI kein automatisches
`npm audit fix` aus. Die Schwelle darf auch bei der Einführung in
Bestandsprojekten nicht angehoben werden.

## Datenschutz und Grenzen

npm übermittelt Paketinformationen an die konfigurierte Registry. Verwende
die für das Projekt freigegebene Registry und beachte den
[Schutz privater Daten](PRIVATE_DATA.md). Halte Zugangsdaten aus Protokollen
und Berichten heraus.

Ein erfolgreicher Lauf belegt die Prüfung des erfassten Abhängigkeitsbaums
gegen bekannte Meldungen zum Prüfzeitpunkt. Separat geladene Werkzeuge,
Containerimages und Pakete eines externen Hosts wie Zigbee2MQTT liegen
außerhalb dieses Nachweises. Dokumentiere solche Grenzen im
[Prüfbericht](TESTING.md#nachweis).

Grundlage sind [ADR 0010](../adr/0010-dependency-security.md) und die
npm-Dokumentation zu [npm audit](https://docs.npmjs.com/cli/v11/commands/npm-audit/)
und [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/).
