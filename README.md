# SymconDevelopment

[![PayPal.Me](https://img.shields.io/badge/PayPal-Me-lightblue.svg)](#spenden)

`SymconDevelopment` ist die schlanke, zentrale Entwicklungsbasis für Burki24-Symcon-Projekte. Das Repository bündelt gemeinsame Arbeitsregeln, Prinzipien, Qualitätsstandards, Entscheidungsvorlagen und wiederverwendbares Wissen, ohne die einzelnen Modul-Repositories mit kopierten Regelwerken zu belasten.

Die Basis ist von guten Ideen aus SAEF inspiriert, bleibt aber auf die bestehende Burki24-Infrastruktur zugeschnitten. Sie übernimmt keine SAEF-spezifischen Deployment-, Runtime-Mirror-, SSH-/PowerShell- oder MQTT-Frameworkteile.

## Verbindliche Grundlage

- Zielplattform: IP-Symcon 9 und PHP 8.5.
- Gemeinsame Helper liegen unter `libs/helper`; `.shared` wird nicht verwendet.
- Tests liegen unter `tests`; `.tests` wird nicht verwendet.
- Jedes Modul besitzt eine eigene `README.md`.
- Bibliotheks- und Modul-READMEs enthalten Benutzerinformationen; Fehlerdiagnose und Entwicklungshinweise stehen in interner Projektdokumentation nach [`standards/README_CONTENT.md`](standards/README_CONTENT.md).
- Jede Modulbibliothek führt sichtbare Änderungen in einer `CHANGELOG.md` nach [`standards/CHANGELOG.md`](standards/CHANGELOG.md); Versionsmetadaten werden nur auf Auftrag erhöht.
- Vorhandene Funktionen aus `Symcon_ModuleHelper` werden bevorzugt.
- Lokale Duplikate zentraler Helper sind nicht erlaubt.
- CI basiert auf [`Symcon_ModuleCI` mit festgelegten Versionen](standards/CI.md) und umfasst StylePHP, php-cs-fixer und `validate_structure`.
- Für Projekte mit npm-, pnpm- oder Yarn-Abhängigkeiten ist die [Sicherheitsprüfung](standards/DEPENDENCY_SECURITY.md) auch für Build- und Testpakete verbindlich.
- Vor Änderungen werden die vorhandene Architektur, die Projektregeln und vergleichbare Implementierungen gelesen.
- Alle Aufgaben werden direkt auf dem dauerhaften Entwicklungszweig `dev` bearbeitet.

Die Leserichtung beginnt in [AGENTS.md](AGENTS.md). Aufbau und Zuständigkeiten beschreibt [ARCHITECTURE.md](ARCHITECTURE.md); die ausführlichen Leitlinien und Regeln stehen unter [`principles/`](principles/) und [`standards/`](standards/).

## Struktur

| Pfad | Zweck |
| --- | --- |
| `AGENTS.md` | Zentrale Arbeitsanweisung für Menschen und Coding-Agenten |
| `ARCHITECTURE.md` | Informationsschichten, Leserichtung und Wissensfluss |
| `principles/` | Stabile Engineering- und Zusammenarbeitsprinzipien |
| `standards/` | Verbindliche technische und organisatorische Standards |
| `adr/` | Architekturentscheidungen mit Begründung und Folgen |
| `knowledge/` | Wiederverwendbare Erkenntnisse, Fehlerbilder und Lösungswege |
| `templates/` | Kurze Vorlagen für Projektanbindung und Moduldokumentation |
| `references/` | Kuratierte Referenzprojekte, Referenzimplementierungen und externe technische Dokumentation |

## Offizielle Symcon-Dokumentation für KI-Agenten

Symcon stellt unter [`https://www.symcon.de/de/llms.txt`](https://www.symcon.de/de/llms.txt) einen direkt gepflegten Einstieg in die aktuelle Dokumentation bereit. Für PHP-, Kern- und Modulfunktionen wird zuerst der [`Funktionsindex`](https://www.symcon.de/de/llms/function-index.md) geladen und anschließend nur die dort verlinkte relevante Detaildatei.

Die vollständige Dokumentation wird nicht in diesem oder in einzelnen Modul-Repositories gespiegelt. Die verbindliche Leserichtung und ihre Grenzen sind in [`AGENTS.md`](AGENTS.md) und [`references/symcon/README.md`](references/symcon/README.md) beschrieben.

## Ein bestehendes Repository anbinden

Das Zielprojekt erhält nur eine kurze projektspezifische `AGENTS.md`. Ausgangspunkt ist [`templates/AGENTS.project.md`](templates/AGENTS.project.md). Sie verweist auf diese zentrale Basis und ergänzt ausschließlich projektspezifische Besonderheiten.

Empfohlene lokale Anordnung:

```text
workspace/
├── SymconDevelopment/
└── MeinSymconModul/
    └── AGENTS.md
```

Damit ist der relative Verweis `../SymconDevelopment/AGENTS.md` stabil. Falls Repositories anders angeordnet sind, muss der Pfad in der Projektdatei angepasst werden. Die zentrale Datei wird nicht in Zielprojekte kopiert; so entstehen keine auseinanderlaufenden Regelduplikate.

Bestehende Repositories werden erst nach einer separaten, projektspezifischen Prüfung angebunden. Dieses Repository verändert sie nicht automatisch.

Bei Home Assistant, Standalone und eigenständigen JavaScript-Projekten
verweist die lokale `AGENTS.md` direkt auf die
[Sicherheitsprüfung der Abhängigkeiten](standards/DEPENDENCY_SECURITY.md).
Die projektspezifischen Plattform- und Testvorgaben bleiben erhalten.

## Geltungsreihenfolge

1. Sicherheits-, Plattform- und Repository-Vorgaben des jeweiligen Projekts
2. ausdrücklich dokumentierte projektspezifische Abweichungen in dessen `AGENTS.md`
3. die zentrale `AGENTS.md`, Prinzipien und Standards dieses Repositories
4. angenommene ADRs innerhalb ihres dokumentierten Geltungsbereichs
5. Knowledge-Artikel und Referenzen als unterstützende, nicht verbindliche Hinweise

Abweichungen von zentralen Regeln müssen begründet werden. Dauerhafte Architekturabweichungen gehören zusätzlich in ein ADR des betroffenen Projekts.

## Pflege

Änderungen an verbindlichen Standards erfolgen per Pull Request. Änderungen mit langfristigen Architekturfolgen erhalten ein ADR. Praxiswissen ohne normativen Charakter gehört nach `knowledge/`; Beispiele und externe Referenzen gehören nach `references/`.

## Spenden

Mit einer freiwilligen Spende kannst du die Weiterentwicklung dieses Projekts unterstützen.

[![PayPal.Me](https://img.shields.io/badge/PayPal-Me-lightblue.svg)](https://www.paypal.me/BurkhardKneiseler)
