# Continuous Integration

## Gemeinsame Basis

Die gemeinsame Basis bleibt `Symcon_ModuleCI` v1.0.0 gemäß ADR 0004.
Binde jede ModuleCI-Action mit einem freigegebenen Versions-Tag ein.
Der veröffentlichte Tag `v1.2.0` steht für `style`, `style-fix`, `php-tests`,
`application-metadata` und `library-metadata` zur Verfügung. Beim Ablösen
von Branch-Verweisen den Tag und den Vertrag der jeweiligen Action prüfen.
Bestehende Versions-Tags bleiben bis zur gezielten Aktualisierung erhalten.

Die CI muss mindestens die im Projekt konfigurierten Varianten dieser Prüfungen abdecken:

- StylePHP
- php-cs-fixer im Prüfmodus
- `validate_structure`
- vorhandene Tests unter `tests`
- [verbindliches Abhängigkeitsaudit](DEPENDENCY_SECURITY.md) bei npm, pnpm oder Yarn

Versions-, PHP- oder Symcon-Matrizen werden aus dem jeweiligen Repository und der freigegebenen ModuleCI-Konfiguration übernommen; sie werden nicht in diesem allgemeinen Standard erfunden.

## PHP-Mindestversion für Style-Prüfungen

Ab `Symcon_ModuleCI` v1.2.0 verwenden `style` und `style-fix` bei fehlender
`composer.json` im Projektstamm vorübergehend eine Datei mit der einzigen
Anforderung `require.php`. Die Option `minimum-php-version` gibt die kleinste
unterstützte PHP-Version im Format `Major.Minor` an. Für Symcon 9 ist
`8.5` voreingestellt. Leite den Wert nicht aus der installierten
Runner-Version ab. Die Testmatrix bleibt unabhängig davon.

- Vorhandene Projektdateien bleiben maßgeblich. Füge allein für diese Prüfung
  weder eine dauerhafte `composer.json` noch Composer-Pakete hinzu.
- Entferne nur die selbst erzeugte, unveränderte Datei, auch nach Fehlern
  und vor der Git-Änderungserkennung in `style-fix`. Schlägt die Bereinigung
  fehl, muss die Action vor einem automatischen Commit abbrechen.
- Behalte `symcon/action-style@v3`, die offiziellen StylePHP-Regeln und die
  JSON-Prüfung bei. Echte Versionswarnungen und Fehler bleiben sichtbar.

## Sicherheitsprüfung der Abhängigkeiten

Führe bei npm nach `npm ci` den Schritt `npm run audit:dependencies` aus.
Prüfe für jedes eigenständige Lockfile, dass ein fehlgeschlagenes Audit
die CI und die automatische Versionierung blockiert. Vor einer Veröffentlichung
ist der freizugebende Stand erneut zu prüfen. Für unabhängige Workflows und
gemeinsame Jobs gilt die [Einbindung in die CI](DEPENDENCY_SECURITY.md#einbindung-in-die-ci).

## Änderungsregeln

- Lies bestehende Workflows, Paketmanifeste und Lockfiles, bevor du CI änderst.
- Aktualisiere keine Actions, Abhängigkeiten oder Matrizen beiläufig zusammen mit einer fachlichen Änderung.
- Halte lokale Prüfkommandos und CI-Verhalten möglichst deckungsgleich.
- Entferne keine Prüfung, um einen Pull Request grün zu machen. Kläre Ursache und Zuständigkeit.
- Behandle Warnungen, fehlende Artefakte und übersprungene Tests sichtbar.
- Secrets werden weder in Workflow-Dateien noch in Logs oder Beispielen hinterlegt.

Prüfe geänderte Workflows mit [Awesome Maintainer Defense](PLUGINS.md#workflows)
oder anhand derselben Kriterien von Hand. Bewerte Trigger, Berechtigungen
und Action-Verweise im jeweiligen Job. Dokumentiere verbleibende Hinweise
und prüfe das Verhalten mit den lokalen Vertragstests.

## Abgrenzung

Die CI prüft Quellcode, Struktur und Tests. Deployment, Runtime-Mirror, Fileset-Verteilung, SSH-/PowerShell-Orchestrierung und MQTT-Infrastruktur sind nicht Bestandteil dieser Entwicklungsbasis.

## Nachweis im Pull Request

Der Pull Request beschreibt:

- welche lokalen Prüfungen gelaufen sind;
- welche CI-Prüfungen erwartet werden;
- warum eine Prüfung gegebenenfalls nicht ausführbar oder nicht relevant war;
- ob die Änderung die unterstützte Plattform IP-Symcon 9 / PHP 8.5 berührt.

Die Entscheidung für die gemeinsame CI-Basis steht in [`ADR 0004`](../adr/0004-use-symcon-moduleci.md).

## Visu Toolkit

Libraries mit [Designerprüfungen](TESTING.md#visu-toolkit) verwenden
`Burki24/Symcon_ModuleCI/php-tests` ab `v1.3.0` nach Freigabe des Tags.
Verwende denselben festen Tag im PR-Test und in der Prüfung vor dem
Metadaten-Update. Bei einer Aktualisierung auch vorhandene Strukturprüfungen
und Entwicklerhinweise abgleichen.

Die Action übergibt `SYMCON_MODULE_CI_ROOT`. Für lokale Tests die passende
Version von `Symcon_ModuleCI` neben der Library auschecken oder die Variable
auf deren Stammverzeichnis setzen. Lade aus diesem Verzeichnis
`php-tests/scripts/VisuToolkitCheck.php` ausschließlich in den Tests.
Fehlende Prüfungen müssen den Lauf abbrechen. Die installierte Library
und ihre Helper bleiben unabhängig von der CI.
