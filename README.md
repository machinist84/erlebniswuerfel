# Erlebniswürfel

Icebreaker für Workshops und Teamrunden: drei Würfel, drei Symbole, eine Geschichte. Ein Widget für die eigene Website, ohne Server und ohne Tracking.

![Vorschau: Erlebniswürfel](vorschau.png)

**Ansehen:** [creative-resources.de/erlebniswuerfel](https://www.creative-resources.de/erlebniswuerfel) (dort mit Logo und Kursangeboten, hier ohne)

## Wofür

Ein Icebreaker für Check-ins, Workshops und Teamrunden. Drei Würfel zeigen drei zufällige Symbole, und du erzählst, welche Erinnerung sie wecken.

## Was drin ist

- 102 Symbole in drei Gruppen: Lebewesen, Dinge und Orte, Zeichen und Momente
- Kein Symbol wiederholt sich, bevor alle dran waren
- Vollbild für den Beamer (Taste V)
- Rücksicht auf „Bewegung reduzieren“, Ergebnis auch für Screenreader

## Benutzen

Lade das Projekt herunter (grüner Knopf „Code“, dann „Download ZIP“), entpacke es und öffne `index.html` im Browser. Eine Installation ist nicht nötig, auch keine Internetverbindung.

## In die eigene Seite einbauen

1. Lade `widget.css`, `widget.js` und den Ordner `fonts` auf deinen Webspace.
2. Kopiere in `index.html` den Block zwischen `Widget Anfang` und `Widget Ende` an die gewünschte Stelle deiner Seite.
3. Binde die beiden Dateien ein: `widget.css` **nach** deinem eigenen CSS, die Skriptzeile **unter** dem Block:

```html
<link rel="stylesheet" href="widget.css">
<!-- hier der kopierte Block -->
<script src="widget.js"></script>
```

Das Widget übernimmt die Schrift deiner Seite. Für Work Sans wie in der Vorschau setzt du beim umgebenden Element `font-family: "Work Sans", sans-serif`.

`seite.css` gehört nur zur Beispielseite. Farben, Abstände und Rundungen stehen als Variablen (`--crn-…`) am Anfang von `widget.css` und lassen sich dort ändern.

**Eigenes Logo (freiwillig):** Lege eine Datei `logo.js` an und binde sie **vor** `widget.js` ein. Sie enthält Breite, Höhe und SVG-Pfad. Ohne Logo läuft alles genauso.

```js
window.WIDGET_LOGO = { w: 200, h: 60, d: "M0 0h200v60H0z" };
```

## Datenschutz

Eingaben bleiben im Arbeitsspeicher der Seite und sind nach dem Neuladen weg. Das Projekt ruft keine fremden Server auf, setzt keine Cookies und enthält kein Tracking. Schrift und Symbole liegen bei. Eine Inhaltsrichtlinie (Content Security Policy) in `index.html` sperrt Verbindungen nach außen.

## Grenzen

- Ein spielerischer Impuls ohne therapeutischen Anspruch.
- Manche Erinnerungen berühren. In Gruppen sollte das Erzählen freiwillig sein.

## Herkunft

Idee nach dem Zufallsimpuls von Edward de Bono (Lateral Thinking, 1970). Die Symbole Frau, Mann und älterer Mensch sind für dieses Projekt mit KI (Claude) gezeichnet, alle übrigen stammen von Phosphor Icons.

## Kontakt, Fehler, eigene Fassungen

- **Frage oder Rückmeldung:** kontakt@creative-resources.de
- **Fehler:** gern oben unter „Issues“ oder per Mail. Sicherheitslücken bitte nur per Mail, siehe [SECURITY.md](SECURITY.md).
- **Eigene Fassung:** Du darfst das Projekt jederzeit umbauen und weitergeben, die Bedingungen stehen im nächsten Abschnitt. Fertige Änderungsvorschläge (Pull Requests) nehme ich zurzeit nicht an.

## Lizenz

- **Code:** [MIT](LICENSE)
- **Texte und Inhalte:** [CC BY 4.0](LICENSE-TEXTE.md), Namensnennung „Alexander Neubert“
- **Nicht freigegeben:** der Name „Creative Resources Neubert“, das Logo und Fotos
- **Fremdes Material:** Phosphor Icons (MIT) und Work Sans (OFL 1.1), siehe [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

Konzept und Umsetzung: Alexander Neubert, [creative-resources.de](https://www.creative-resources.de/). Der Code ist mit Unterstützung von KI entstanden.

## English summary

An icebreaker widget (in German) for workshops and team check-ins: roll three dice with random symbols and tell the story they bring to mind. Plain HTML, CSS and JavaScript, no server, no tracking. Code: MIT. Texts: CC BY 4.0.
