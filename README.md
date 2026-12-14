# 🎨 Zeichenraster-Viewer & Koordinaten-Overlay

Eine leichtgewichtige, rein browserbasierte Web-Anwendung, mit der Künstler, Zeichner und Illustratoren eigene Bilder mit einem anpassbaren Zeichenraster und Excel-ähnlichen Koordinaten versehen können – ideal als Vorlage am Bildschirm oder zum Ausdrucken.

## ✨ Funktionen

- **Lokaler Bild-Upload:** Unterstützt `.png`, `.jpg`, `.jpeg` und `.webp` direkt vom eigenen Computer.
- **Flexible Ausrichtung:** Ein-Klick-Wechsel zwischen **Horizontaler** (Breite) und **Vertikaler** (Höhe) Vollbild-Anpassung.
- **Anpassbares Zeichenraster:** Standardmäßig `2,0 cm × 2,0 cm`. Breite und Höhe der Kästchen lassen sich unabhängig voneinander in `0,5 cm`-Schritten ändern sowie komplett ein- und ausblenden.
- **Excel-Koordinaten an allen 4 Seiten:** Spaltenbuchstaben (`A, B, C …`) oben und unten sowie Zeilennummern (`1, 2, 3 …`) links und rechts sorgen für maximale Orientierung beim Abzeichnen.
- **Zellen-IDs direkt im Bild (`A1`, `B4` …):** Über den Button `Zellen-IDs: AN/AUS` lässt sich die exakte Koordinate zusätzlich direkt oben links in jedes einzelne Kästchen einblenden – ganz ohne störenden Hintergrundkasten.
- **Getrennte Farb- & Linienstärkenwahl:** Die Farbe des Gitters und die Farbe der Zellen-IDs lassen sich unabhängig voneinander über zwei eigene Farbwähler einstellen. Zudem kann die Linienstärke des Gitters fein zwischen `0,5 px` und `8,0 px` angepasst werden.
- **Detail-Zoom bis 600 %:** Stufenloses Hineinzoomen in einzelne Kästchen bei gestochen scharfen Gitterlinien.
- **Kombinierter PNG-Export (`💾 Speichern`):** Lädt das unverfälschte Originalbild zusammen mit dem eingestellten Gitter, den vier Koordinatenleisten und (falls aktiviert) den Zellen-IDs als `zeichenraster-vorlage.png` herunter.
- **Direkter 1-Seiten-Ausdruck (`🖨️ Drucken`):** Erzeugt ein kombiniertes Gesamtbild ohne Werkzeugleiste, sodass Bild, Gitter und Koordinaten beim Drucken exakt übereinanderliegen.

## 📂 Projektstruktur

- `index.html` – Start- und Hilfeseite mit Schritt-für-Schritt-Anleitung für Nutzer.
- `grid.html` – Die eigentliche Zeichenraster-Arbeitsfläche.
- `README.md` – Projektdokumentation für GitHub.

## Nutzung & Hosting

Die Anwendung besteht aus reinem **HTML, CSS und Vanilla JavaScript** ohne externe Abhängigkeiten, Frameworks oder Server-Anbindungen.

- **Lokal starten:** Einfach die `index.html` im Browser öffnen.
- **GitHub Pages:** Das Repository kann ohne Build-Prozess direkt über _Settings → Pages_ veröffentlicht werden.

## 🔒 Datenschutz & Sicherheit

Alle ausgewählten Bilder werden ausschließlich lokal im Arbeitsspeicher des Browsers verarbeitet (`FileReader` & HTML5 `<canvas>`). Es findet keinerlei Upload auf externe Server statt.
