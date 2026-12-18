# Symbole und SVG

1. Prüfe zuerst vorhandene Symbole und native Hostfunktionen. Für fehlende
   Motive in [Supericons](https://chatgpt.com/plugins/plugin_asdk_app_6a1ac4817a6081919b271261c0c96277)
   mit generischen Begriffen wie „alarm“, „offline“ und „retry“ suchen.
   Ohne Dienst die vorhandene lokale Bibliothek verwenden oder selbst zeichnen.
2. Wähle eine passende Familie mit einheitlichem Raster, Strichstärke und
   optischer Größe. Behalte das `viewBox`-Verhältnis. Bei einfarbigen Inline-SVGs
   `currentColor` für Kontur oder Füllung bevorzugen. Bei externen Bilddateien
   die Farbe in beiden Themes separat prüfen.
3. Vor Übernahme Herkunft, Familie, Symbolname, Version oder Quelllink,
   Lizenz und Änderungen bei den lokalen Lizenzhinweisen dokumentieren.
   Weitergabe und erforderliche Hinweise prüfen. Bei unklaren Rechten ein
   eigenes oder bereits freigegebenes Symbol wählen.
4. SVG-Quelltext kontrollieren. Skripte, Ereignisattribute, eingebettetes HTML
   und externe Ressourcen ausschließen. Nur geprüfte lokale Dateien ausliefern.
   Keine Netzwerkabfrage zur Laufzeit.
5. Dekorative Symbole für Hilfstechniken ausblenden. Symbolschaltflächen am
   Bedienelement lokalisiert benennen. Fokus, deaktivierten Zustand, Kontrast
   und Erkennbarkeit bei Zielgröße nach [UI_QUALITY.md](UI_QUALITY.md) prüfen.

Externe Anfragen enthalten keine privaten Gerätebezeichnungen, Screenshots,
Topics oder Projektexporte. Beachte [PRIVATE_DATA.md](PRIVATE_DATA.md).
