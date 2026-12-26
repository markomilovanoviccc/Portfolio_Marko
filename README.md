# Portfolio Marko Milovanovic

**Live:** [markomilovanovic.ch](https://markomilovanovic.ch)

![Startseite](docs/screenshots/index.jpg)

## Kurzbeschreibung

Meine persönliche Portfolio-Website. Sie stellt mich, meinen Werdegang und ausgewählte Projekte aus dem Studium Media Engineering an der FH Graubünden und aus meiner Arbeit vor. Die Inhalte sind nach vier Kompetenzbereichen aufgebaut: Marketing & Advertising, Communications Management, Content & Visual Storytelling und Project Management. Zu den wichtigsten Projekten gibt es eigene Projektseiten, zum Beispiel reicht, Repower oder die MMP Movie Night.

Gestaltung: viel Weissraum, grosse Typografie und ruhige Animationen. Jede Projektseite darf eine eigene Akzentfarbe haben, zum Beispiel Rot für Repower oder Lime-Grün für reicht. Wichtig ist mir auch das die Animationen eher ruhig sind und nicht überfüllt oder überdreht.

## Entstehung und Vorgehen

Mit meinem Portfolio habe ich schon vor dem Projekt angefangen. Im Coaching habe ich es mit Wolfgang angeschaut und es danach laufend weiterentwickelt.

Mit meinen Grundkenntnissen in HTML, CSS und JavaScript habe ich eine eigene Grundstruktur entwickelt. Ausgearbeitet habe ich die Website danach mit KI: Angefangen habe ich mit ChatGPT, weiterentwickelt und abgeschlossen mit Claude. In der Umsetzung war die KI eine grosse Hilfe. Oft brauchte es aber lange Erklärungen, bis das Ergebnis so war, wie ich es mir vorgestellt hatte.

## Schwierigkeiten

- Alles bis ins Detail anzuschauen und per Vibe Coding gezielt anzupassen, war aufwendig. Kleine Unterschiede, zum Beispiel bei Abständen, Schriftgrössen oder Umbrüchen in Überschriften, fallen oft erst beim genauen Hinschauen auf.
- Sehr gut ging der Anfang: Grundstruktur und Design waren schnell aufgebaut. Schwieriger wurde es, sobald diese Basis stand und nur noch Änderungen nötig waren. Diese waren meistens klein, brauchten aber trotzdem viel Erklärung und Kontrolle.

## Learnings

- Wenn man die Hauptstruktur und die Grundlagen von HTML, CSS und JavaScript selbst kennt, ist es einfach, sie mit der KI anzuwenden und weiterzuentwickeln.
- Je genauer ich beschreibe, was ich will, desto besser wird das Ergebnis der KI.
- Jede Änderung muss ich selbst im Browser prüfen, auf dem Computer und auf dem Smartphone.

## Ressourcen

- Grundlagen in HTML, CSS und JavaScript aus dem Studium
- Coaching mit Wolfgang
- [Visual Studio Code](https://code.visualstudio.com) mit der Erweiterung Live Server
- [ChatGPT](https://chatgpt.com) und [Claude](https://claude.ai) für die KI-gestützte Entwicklung
- [GitHub](https://github.com) und GitHub Pages für Code und Hosting
- [Infomaniak](https://www.infomaniak.com) für die Domain
- [Google Search Console](https://search.google.com/search-console), damit die Website bei Google gefunden wird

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

## Fortschritt

Vergleich der ersten Version auf GitHub (September 2026) mit dem aktuellen Stand (Dezember 2026).

### Startseite

Neu: Vorstellung «Ich bin Marko.», Bereich «Aktuell» mit dem Gewinnerprojekt reicht, MM-Intro beim ersten Besuch.

| September 2026 | Dezember 2026 |
| --- | --- |
| ![Startseite September](docs/fortschritt/startseite-september.jpg) | ![Startseite Dezember](docs/fortschritt/startseite-dezember.jpg) |

### Einheitliche Karten

Karten, Abstände und Überschriften folgen jetzt auf allen Seiten denselben Regeln, die Projektliste ist aktualisiert.

| September 2026 | Dezember 2026 |
| --- | --- |
| ![Project Management September](docs/fortschritt/projectmanagement-september.jpg) | ![Project Management Dezember](docs/fortschritt/projectmanagement-dezember.jpg) |

### Smartphone

Auf mehreren Seiten lief Text über den Bildschirmrand hinaus, zum Beispiel «Communications» im Titel. Das ist behoben.

| September 2026 | Dezember 2026 |
| --- | --- |
| <img src="docs/fortschritt/mobile-communications-september.jpg" alt="Communications auf dem Smartphone, September" width="260" /> | <img src="docs/fortschritt/mobile-communications-dezember.jpg" alt="Communications auf dem Smartphone, Dezember" width="260" /> |

## Screenshots

### Desktop

| | |
| --- | --- |
| **Startseite**<br>![Startseite](docs/screenshots/index.jpg) | **About**<br>![About](docs/screenshots/about.jpg) |
| **Marketing & Advertising**<br>![Marketing & Advertising](docs/screenshots/marketing.jpg) | **Communications Management**<br>![Communications Management](docs/screenshots/communications.jpg) |
| **Content & Visual Storytelling**<br>![Content & Visual Storytelling](docs/screenshots/content.jpg) | **Project Management**<br>![Project Management](docs/screenshots/projectmanagement.jpg) |
| **reicht**<br>![reicht](docs/screenshots/reicht.jpg) | **Repower**<br>![Repower](docs/screenshots/repower.jpg) |
| **Trikot.ch**<br>![Trikot.ch](docs/screenshots/trikot.jpg) | **RealTalk**<br>![RealTalk](docs/screenshots/realtalk.jpg) |
| **MMP Movie Night 4.0**<br>![MMP Movie Night 4.0](docs/screenshots/movie-night.jpg) | **Digezz**<br>![Digezz](docs/screenshots/digezz.jpg) |
| **Broschüre**<br>![Broschüre](docs/screenshots/broschuere.jpg) | **Kontakt**<br>![Kontakt](docs/screenshots/contact.jpg) |

### Smartphone

<p>
  <img src="docs/screenshots/mobile-index.jpg" alt="index auf dem Smartphone" width="250" />
  <img src="docs/screenshots/mobile-reicht.jpg" alt="reicht auf dem Smartphone" width="250" />
  <img src="docs/screenshots/mobile-about.jpg" alt="about auf dem Smartphone" width="250" />
</p>

## Kontakt

[LinkedIn](https://www.linkedin.com/in/marko-milovanovic-8522802a2) · [markomilovanovic.ch](https://markomilovanovic.ch/contact.html)
