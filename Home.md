# Projekt-Anforderungen
 (-> klare Ziele)
- Messbarkeit
- Usability
- Technologien
 - HTML (5)
 - JavaScript
 - CSS
 - Datenbank
 - JSON/__XML (Pflicht!)__
 - XSL-FO
 - PHP

# Spezifikation
Es wird eine Webanwendung erstellt.
Diese nutzt als Ausgabe Dokumente im HTML-Format.
Es wird ein **Serious Game** erstellt.

# Beschreibung des Spieles
## Allgemein
Das Grundprinzip des Spieles ist das Spiel "Memory".
Hierbei müssen jeweils pro Zug 2 verdeckte Karten umgedreht werden.
Passen die beiden Karten zueinander, so können diese vom Spielfeld entfernt werden.
Das Spiel endet sobald alle Karten vom Spielfeld entfernt wurden.

## Der Lernaspekt
Das Lernziel ist das erlernen einer neuen Sprache.
Die Kartenpaare bestehen aus einem geschriebenen Wort und einer Grafik, die den Gegenstand, den das Wort beschreibt, darstellt.  
Durch die Paarung der verschiedenen Inhalte wird das Wort mit dem Bild assoziiert. Zusätzlich sollte das Wort einmal ausgesprochen werden. Zur Unterstützung kann eine Sprachausgabe des Wortes abgespielt werden.

## Anwendung
- HTML als Ausgabe der View
- PHP zur dynamischen Erstellung von HTML
- JavaScript zur (Client-seitigen) dynamischen Veränderung des HTML-Dokumentes
- Erste Sprachimplementierung: Deutsch