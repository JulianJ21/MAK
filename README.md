# Makro-Lernkompass

Interaktiver Lernkompass für die Makroökonomie-Klausur (FAU, Schnabel/Merkl) — als installierbare iPad-Web-App.

## Was ist das

Eine einzige selbstständige HTML-Seite (`public/index.html`, keine externen Abhängigkeiten) mit Themenübersicht, interaktiven Diagrammen, Quizfragen und Prüfungssimulation. Fortschritt wird lokal im Browser gespeichert (`localStorage`).

Für iPad wurde sie um PWA-Grundlagen ergänzt, ohne den Lerninhalt zu verändern:
- `public/manifest.webmanifest` + Icons unter `public/icons/` — "Zum Home-Bildschirm hinzufügen" installiert die App mit eigenem Icon im Standalone-Modus (ohne Safari-Leiste).
- `public/sw.js` — Service Worker, cached die App fürs Offline-Nutzen nach dem ersten Laden.
- Safe-Area-Anpassungen (Notch/Home-Indicator) in den bestehenden CSS-Regeln.

## Nutzung auf dem iPad

1. Seite in Safari öffnen (URL siehe unten).
2. Teilen-Button → **Zum Home-Bildschirm**.
3. App-Icon vom Homescreen öffnen — läuft danach auch offline.

## Deployment

Wird per GitHub Actions (`.github/workflows/pages.yml`) automatisch auf GitHub Pages deployt, sobald auf `main` gepusht wird (Ordner `public/` ist die Site-Root). Beim ersten Mal ggf. einmalig in **Settings → Pages → Source** auf **GitHub Actions** stellen, falls nicht bereits automatisch gesetzt.
