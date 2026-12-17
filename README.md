# Neon Block Jump by LJV

Ein responsives Plattformspiel mit 100 Levels, Neon-Design und lokaler Fortschrittsspeicherung.

[Spiel öffnen](https://larajacqueline-volkmer.github.io/neon-block-jump-by-ljv/)

## Bedienung
- Desktop: Pfeiltasten zum Bewegen, Leertaste zum Springen, Enter zum Bestätigen.
- Mobil: Touch-Tasten unter dem Spielfeld.
- Speichern, Fortfahren und Neustart über das Menü.

## Technik und lokaler Start
HTML, CSS, JavaScript, p5.js 1.9.4 (CDN), Web App Manifest und Service Worker. Starte im Projektordner `python -m http.server 8000` und öffne http://localhost:8000. Kein Build erforderlich.

## Bekannte Grenzen
Der Service Worker cached die lokalen App-Dateien, nicht die externe p5.js-Bibliothek. Ein vollständiger Offline-Start ist daher nicht garantiert. Fortschritte werden lokal gespeichert. Das Projekt ist von Block Adventure getrennt; die Spielmechanik überschneidet sich. Ein aktueller vollständiger Browser-Test steht aus.

## Qualitätssicherung
Manuell prüfen: Tastatur und Touch, erreichbare Plattformen, Levelwechsel, Speichern und Wiederladen, Netzverlust nach Erststart.

