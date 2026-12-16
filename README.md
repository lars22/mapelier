# Mapelier

Ein Generator für Kartenposter im Browser: Ort wählen, Text und Stil einstellen, als PNG, JPG, PDF oder SVG herunterladen.

https://mapelier.de

## Wie es funktioniert

Die Seite besteht nur aus statischen Dateien und läuft vollständig im Browser. Es gibt keinen eigenen Server.

- Die Karte wird mit [MapLibre GL JS](https://maplibre.org/) aus Vektorkacheln von [OpenFreeMap](https://openfreemap.org/) gezeichnet. Der Kartenstil (Farben, Linienbreiten, Ebenen) ist im Studio definiert.
- Das Poster ist eine Fläche mit fester Größe. Die Karte liegt darin, Titel, Untertitel und Koordinaten werden auf einem Canvas darübergelegt. Die Vorschau wird nur verkleinert angezeigt.
- Beim Export wird die Karte unsichtbar in voller Auflösung (300 dpi) neu gezeichnet und mit dem Text zusammengesetzt. PDF und JPG entstehen aus diesem Bild. Das SVG wird aus den angezeigten Kartendaten als Vektorgrafik aufgebaut.
- Die Ortssuche nutzt [Photon](https://photon.komoot.io/) für Orte und Adressen.
- Für das Layout „Stadtform“ kommen die Umrisse von Gebieten aus OpenStreetMap, abgefragt über [Nominatim](https://nominatim.org/) und die [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API). Alles außerhalb des Gebiets wird mit einer Fläche in Papierfarbe abgedeckt.
- Einstellungen werden im `localStorage` des Browsers gespeichert. Besuche werden mit [GoatCounter](https://www.goatcounter.com/) ohne Cookies gezählt.

## Dateien

```
index.html      Startseite (Deutsch)
en/             Startseite und Datenschutz auf Englisch
studio/         Editor (eine HTML-Datei mit CSS und JavaScript)
datenschutz/    Datenschutzhinweise
fonts/          Montserrat und Crimson Text (WOFF)
404.html        Fehlerseite
CNAME           Domain für GitHub Pages
```

## Lokal starten

Kein Build nötig. Im Projektordner einen einfachen Webserver starten:

```bash
python3 -m http.server 8000
```

Dann http://localhost:8000 öffnen.

## Quellen

- Kartendaten © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), ODbL
- Schriften: Montserrat und Crimson Text, SIL Open Font License
