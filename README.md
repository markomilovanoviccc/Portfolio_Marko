# Portfolio Marko Milovanovic

Persönliche Portfolio-Website mit Projekten aus Marketing, Kommunikation, Content und Projektmanagement.

**Live:** [markomilovanovic.ch](https://markomilovanovic.ch)

![Startseite](docs/screenshots/startseite.jpg)

## Projektidee

Die Website stellt mich, meinen Werdegang und ausgewählte Projekte aus dem Studium Media Engineering an der FH Graubünden und aus meiner Arbeit vor. Sie ist nach Kompetenzbereichen aufgebaut: Marketing & Advertising, Communications Management, Content & Visual Storytelling und Project Management. Zu jedem Bereich gibt es eigene Projektseiten.

Gestaltung: viel Weissraum, grosse Typografie und ruhige Animationen. Jede Projektseite darf eine eigene Akzentfarbe haben, zum Beispiel Rot für Repower oder Lime-Grün für reicht.

## Funktionen

- Intro mit MM-Logo beim ersten Besuch und wechselnder Titel auf der Startseite
- Inhalte blenden beim Scrollen ein, Zahlen zählen hoch
- Zeitleiste auf der About-Seite, die sich beim Scrollen füllt
- Blätterbare Broschüre mit 3D-Effekt, Pfeiltasten und Wischen auf dem Smartphone
- Responsive für Smartphone, Tablet und Desktop
- Barrierefreiheit: «Zum Inhalt springen»-Link, sichtbarer Fokus, Rücksicht auf «Weniger Bewegung» in den Systemeinstellungen
- SEO: Seitentitel, Beschreibungen, `sitemap.xml` und `robots.txt`

## Technik

- HTML, CSS und JavaScript, ohne Framework und ohne Build-Schritt
- Ein gemeinsames Stylesheet `styles.css` mit Einstellungen für Farben, Abstände und Schriftgrössen ganz oben
- Ein gemeinsames Skript `script.js` für alle Animationen
- Hosting über GitHub Pages, Domain bei Infomaniak

## Setup

Die Website braucht keine Installation.

1. Repository klonen oder als ZIP herunterladen:
   ```
   git clone https://github.com/markomilovanoviccc/Portfolio_Marko.git
   ```
2. Ordner in VS Code öffnen.
3. `index.html` mit der Erweiterung **Live Server** starten, oder die Datei direkt im Browser öffnen.

Änderungen werden nach einem Push auf den Hauptbranch automatisch über GitHub Pages veröffentlicht.

## Aufbau

```
index.html             Startseite
about.html             Über mich mit Zeitleiste
contact.html           Kontakt
legal.html             Impressum und Datenschutz

marketing.html         Kompetenzbereiche
communications.html
content.html
projectmanagement.html

reicht.html            Projektseiten
repower.html
trikot.html
realtalk.html
movie-night.html
digezz.html
broschuere.html

styles.css             Gestaltung aller Seiten
script.js              Animationen und Broschüre
images/                Fotos
broschuere-seiten/     Seiten der Broschüre
docs/screenshots/      Screenshots für dieses README
```

## Screenshots

| Projekte | Projektseite reicht |
| --- | --- |
| ![Projekte](docs/screenshots/projekte.jpg) | ![reicht](docs/screenshots/reicht.jpg) |

<img src="docs/screenshots/mobile.jpg" alt="Startseite auf dem Smartphone" width="280" />

## Entwicklung

Die Website habe ich in VS Code entwickelt und dabei auch KI-gestützt gearbeitet. Wichtige Schritte:

- Aufbau der Seiten und des Designs
- Vereinheitlichung von Abständen, Karten, Buttons und Überschriften in einem gemeinsamen Design-System
- Animationen beim Laden und Scrollen
- Optimierung der Bilder für schnellere Ladezeiten
- Anmeldung bei der Google Search Console und Sitemap für Google

## Kontakt

[LinkedIn](https://www.linkedin.com/in/marko-milovanovic-8522802a2) · [markomilovanovic.ch](https://markomilovanovic.ch/contact.html)
