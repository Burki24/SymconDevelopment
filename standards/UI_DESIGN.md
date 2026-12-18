# Oberflächen gestalten

## Vom Bedienziel zur Oberfläche

1. Benenne die Aufgabe, den Host und die wichtigste Handlung. Bei neuen
   Abläufen mit UI UX Designer den kürzesten verständlichen Weg skizzieren.
2. Trenne Entwurf, gespeicherten Stand und laufenden Betrieb. Zeige vor dem
   Übertragen Ziel und Auswirkung. Bei unklarer Bestätigung den Zustand
   verständlich erklären und die Eingaben erhalten.
3. Nutze bestehende Komponenten und semantische Farbrollen. Color Designer
   kann Varianten liefern. Prüfe Kontrast, Fokus sowie Hell- und Dunkelmodus.
   Kombiniere Zustandsfarben mit Text oder [Symbolen](ICONS.md).
4. Verwende die Sprachkataloge des Produkts. Plane Platz für lange deutsche
   und englische Texte, große Schrift und fehlende Werte ein.

## Zuständigkeiten

| Oberfläche | Maßgebliche Quelle und Grenze |
| --- | --- |
| Symcon | [Formularregeln](CONFIGURATION_FORM.md) und bestehende Helper prüfen. Für HTML-Ausgaben die verfügbaren Containermaße und Hostfarben über ResponsiveVisualizationHelper und VisualizationThemeHelper berücksichtigen. |
| Kachel und IPSView | Lokalisierte Farbkarte und Legende mit der tatsächlichen Ausgabe abgleichen. Native Kopfzeile, Scrollverhalten und bestehende Einbettung erhalten. |
| Gemeinsamer Z2M-Designer | Änderungen und Übersetzungen in `Z2M-Automations/packages/designer/src` pflegen. Die Verbraucher übernehmen geprüfte Pakete. |
| Home Assistant | Ingress-Prefix, verfügbare Panelbreite und eingebettete Navigation respektieren. |
| Standalone | Desktop-Farbrollen aus `apps/desktop/renderer/desktop-palette.css` verwenden. Symcon-Palette und Betriebssystem-Kontrastmodus erhalten. |

Prüfe die betroffene Oberfläche nach [UI_QUALITY.md](UI_QUALITY.md). Halte
wiederkehrende Entscheidungen in der bestehenden Projektdokumentation fest.
Plugins bleiben außerhalb der ausgelieferten Anwendung.
