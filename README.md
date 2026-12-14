# 🎨 Zeichenraster-Viewer & Koordinaten-Overlay

Eine leichtgewichtige, rein browserbasierte Web-Anwendung, mit der Künstler, Zeichner und Illustratoren eigene Bilder mit einem anpassbaren Zeichenraster und Excel-ähnlichen Koordinatenleisten versehen können.

## ✨ Funktionen

- **Lokaler Bild-Upload:** Unterstützt `.png`, `.jpg`, `.jpeg` und `.webp` direkt vom eigenen Gerät.
- **Flexible Ausrichtung:** Ein-Klick-Wechsel zwischen **Horizontaler** (Breite) und **Vertikaler** (Höhe) Vollbild-Anpassung.
- **Anpassbares Zeichenraster:** Standardmäßig `2,0 cm × 2,0 cm`. Breite und Höhe der Kästchen lassen sich unabhängig voneinander in `0,5 cm`-Schritten ändern sowie komplett ein- und ausblenden.
- **Excel-Koordinaten an allen 4 Seiten:** Spaltenbuchstaben (`A, B, C …`) oben und unten sowie Zeilennummern (`1, 2, 3 …`) links und rechts sorgen für maximale Orientierung beim Abzeichnen.
- **Farbe & Linienstärke:** Freie Farbwahl über einen Color-Picker und stufenweise Anpassung der Linienstärke (`0,5 px` bis `8,0 px`).
- **Detail-Zoom bis 600 %:** Stufenloses Hineinzoomen in einzelne Kästchen bei gestochen scharfen Gitterlinien.
- **Komplett-Export (PNG):** Speichert das Bild zusammen mit dem eingestellten Gitter und allen vier Koordinatenleisten als `zeichenraster-vorlage.png`.

## 📂 Projektstruktur

- `index.html` – Start- und Hilfeseite mit Schritt-für-Schritt-Anleitung für Nutzer.
- `grid.html` – Die eigentliche Zeichenraster-Arbeitsfläche.
- `README.md` – Projektdokumentation für GitHub.

## Nutzung & Hosting

Die Anwendung besteht aus reinem **HTML, CSS und Vanilla JavaScript** ohne externe Abhängigkeiten oder Frameworks.

- **Lokal starten:** Einfach die `index.html` im Browser öffnen.
- **GitHub Pages:** Das Repository kann ohne Build-Prozess direkt über _Settings → Pages_ veröffentlicht werden.

## 🔒 Datenschutz & Sicherheit

Alle ausgewählten Bilder werden ausschließlich lokal im Arbeitsspeicher des Browsers verarbeitet (`FileReader` & HTML5 `<canvas>`). Es findet keinerlei Upload auf externe Server statt.
