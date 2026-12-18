# Abläufe und Architektur darstellen

Bestehende Mermaid-Quellen für technische Abläufe weiterpflegen. Für eine
skalierbare Grafik in README, Hilfe oder Website bietet sich
[Diagram Builder](https://chatgpt.com/plugins/plugins_6aa929ef85008191bdfe75df8b6cfe99)
an. Ohne Plugin ein lokales SVG oder eine kurze Schrittfolge verwenden.
Canva eignet sich ergänzend für Titelbilder.

## Vom Ablauf zur Grafik

1. Rollen, Verantwortungsgrenzen und Pfeilrichtungen am Code und den Verträgen
   prüfen. Nur synthetische Beispiele verwenden. [Private Daten](PRIVATE_DATA.md)
   aus Eingaben, Metadaten und exportierten Dateien heraushalten.
2. Bei Z2M den Weg vom Entwurf über Prüfung und MQTT-Übertragung bis zur
   Bestätigung durch die Erweiterung zeigen. Den Pfad bei ausbleibender Bestätigung
   getrennt zeichnen. Die Ausführung erfolgt in der Erweiterung.
3. Eine bearbeitbare Quelle im Projekt pflegen. Bei abgeleiteten Dateien
   Quelle und Exportweg vermerken. SVG lokal nach den [Prüfregeln für
   Grafiken](ICONS.md) kontrollieren. Vermeide externe Schriftarten und
   Bildverweise. Prüfe die Zielgröße in beiden Farbmodi.
4. Aussagekräftigen Alternativtext und bei komplexen Abläufen eine
   Textbeschreibung ergänzen. Fachbegriffe und DE/EN-Fassungen mit der
   Oberfläche abgleichen. Bei Ablaufänderungen Quelle und Export aktualisieren.

Die [Benutzerdokumentation](README_CONTENT.md) erklärt die Bedienung.
Interne Architektur und Diagnose gehören in die Entwicklungsdokumentation.
Für Farbkarten gilt zusätzlich [CONFIGURATION_FORM.md](CONFIGURATION_FORM.md).
