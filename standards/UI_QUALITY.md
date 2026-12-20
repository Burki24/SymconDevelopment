# Oberflächen prüfen

## Arbeitsablauf

1. Grenze die geänderte Komponente und ihre Hosts ein. Prüfe lokal mit
   [Impeccable](https://github.com/pbakaus/impeccable) zunächst den Quelltext.
   Nutze `audit` für Bedienbarkeit, Fokus, Kontrast, Layout und Leistung,
   `harden` für Fehler, Sprachwechsel und überlange Inhalte. Ohne Plugin
   dieselben Punkte von Hand prüfen.
2. Bei Bedarf mit `critique` die Bedienfolge, mit `adapt` die Bildschirmgrößen
   und mit `clarify` die Meldungen prüfen. Änderungen auf den Auftrag begrenzen.
   `polish` folgt erst nach der Funktionsprüfung. Befunde am Produkt nachstellen.
3. Prüfe für die betroffene Funktion Normalfall, leere Daten, Laden, Fehler
   und Wiederanlauf. Verwende synthetische Geräte, lange Namen, DE/EN, schmale
   und breite Ansichten, vergrößerte Schrift, Tastatur, sichtbaren Fokus und
   unterstützte Farbmodi. Kontrolliere, dass Eingaben erhalten bleiben.

Bei Diagrammen mit [Build Web Data Visualization](PLUGINS.md#diagramme)
Datenwerte, tatsächlich geladene Darstellung und Bedienung getrennt prüfen.
Ein bestandener HTML-Test allein belegt keine funktionierende Grafik.

## Prüfmatrix

| Ziel | Praktischer Nachweis |
| --- | --- |
| Symcon | Formular, native Kachel und IPSView je nach Änderung getrennt prüfen. Echte Mausradaktionen und Scrollgrenzen nach [TESTING.md](TESTING.md) belegen. |
| Home Assistant | Verschachtelten Ingress-Pfad, Ressourcen, Panelbreite und Rückkehr in den Editor testen. Simulation und HA-OS-Abnahme getrennt ausweisen. |
| Standalone | Windows und Ubuntu getrennt nachweisen. Kleine Fenster, Dialogfokus, Tastatur, Scrollgrenzen und Offline-Hilfe prüfen, soweit betroffen. |
| Gemeinsamer Designer | Quellstand und tatsächlich getestete Paketstände nennen. Änderungen an Entwurf, Übertragung und Fehlermeldung im jeweiligen Verbraucher nachprüfen. |

Als Pilot dient die Übertragung im gemeinsamen Z2M-Designer. Simuliere eine
ausbleibende Bestätigung. Der Entwurf bleibt erhalten und die Übertragung
startet nicht selbsttätig erneut. Erfolg erst nach verifiziertem Zielzustand
melden. Solange der Zustand unklar ist, die Unsicherheit sichtbar machen.

## Grenzen und Übergabe

Quelltext, DOM, Accessibility-Baum und Testwerte bevorzugen. Bildschirm-,
Fenster- und Desktopaufnahmen sowie bildbasierte Steuerung nur nach ausdrücklicher
Zustimmung für die aktuelle Aufgabe mit Ziel, Zweck und Umfang. Keine automatischen
Aufnahmen bei Testfehlern. Kein Live-Overlay auf Produktivsystemen.
[Private Daten](PRIVATE_DATA.md) und [Systemzugriff](SYMCON_ACCESS.md) beachten.

Je Befund Host, Sprache, Ausgangszustand, Handlung, Erwartung, Beobachtung und
Wiederholungsprüfung nennen. Offene Nachweise kennzeichnen. Plugin-Berichte
ergänzen die Projektprüfungen. Kein zusätzlicher verpflichtender CI-Schritt.
