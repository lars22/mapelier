<p align="center">
  <a href="https://mapelier.de/"><img src="og.png" alt="Mapelier – Kartenposter in verschiedenen Stilen" width="720"></a>
</p>

<h1 align="center">Mapelier</h1>

<p align="center">
  <b>Die Karte deines Lieblingsorts als Poster.</b><br>
  Kostenlos, ohne Anmeldung, ohne Werbung – in 5 Minuten erstellt.
</p>

<p align="center">
  <a href="https://mapelier.de/"><b>mapelier.de</b></a> ·
  <a href="https://mapelier.de/studio/">Poster gestalten</a> ·
  <a href="https://mapelier.de/datenschutz/">Datenschutz</a>
</p>

---

## Die Idee

Mapelier ist ein bewusst einfacher Generator für Kartenposter. Ort suchen, Ausschnitt wählen, Titel eintragen, Stil aussuchen, herunterladen. Die Auswahl ist so kuratiert, dass jede Kombination gut aussieht. Alles Weitere gehört in Profi-Werkzeuge.

## Was es kann

| | |
|---|---|
| **Ort** | Suche nach Städten und Adressen, Ausschnitt frei verschieben und zoomen |
| **Text** | Titel, Untertitel und Koordinaten, jeweils abschaltbar · 3 Schriften · 3 Größen · Großbuchstaben |
| **Symbol** | Haus, Herz, Stern oder Pin am gewählten Punkt |
| **Layout** | Klassisch, Vollbild, Randlos, Kreis · 16 Formate von 10 × 15 cm bis 70 × 100 cm, hoch oder quer |
| **Design** | 6 Farbwelten (Weiß, Farbig, Sand, Kontrast, Schwarz, Nachtblau) oder eigene Farben · Linienstärke · Gebäude und Grünflächen |
| **Export** | PNG, JPG und PDF in 300 dpi, SVG als echte Vektorgrafik |
| **Komfort** | Rückgängig und Wiederherstellen · Einstellungen bleiben im Browser erhalten · am Handy in kurzen Schritten |

## Datensparsam

- Keine Cookies, keine Anmeldung, kein Tracking über Seiten hinweg
- Alles läuft im Browser. Es gibt keinen eigenen Server, und Poster werden nirgends hochgeladen.
- Besucher werden mit [GoatCounter](https://www.goatcounter.com/) anonym gezählt, ohne Cookies und ohne IP-Speicherung. „Do Not Track“ und GPC werden respektiert.
- Schriften sind eingebettet, nicht von Google Fonts geladen

## Aufbau

```
index.html        Startseite
studio/           Poster-Editor (eine einzige HTML-Datei)
datenschutz/      Datenschutzhinweise
fonts/            Montserrat und Crimson Text als WOFF-Subsets
og.png            Vorschaubild für geteilte Links
404.html          Fehlerseite
CNAME             Domain für GitHub Pages
```

Kein Build-Schritt, keine Abhängigkeiten zum Installieren. Zum lokalen Testen reicht ein einfacher Webserver im Projektordner:

```bash
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

## Technik und Dienste

- **Karte:** [MapLibre GL JS](https://maplibre.org/) mit Vektorkacheln von [OpenFreeMap](https://openfreemap.org/) und eigenem Kartenstil
- **Kartendaten:** © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), ODbL
- **Ortssuche:** [Open-Meteo Geocoding](https://open-meteo.com/) für Orte, [Nominatim](https://nominatim.org/) für Adressen
- **Schriften:** Montserrat und Crimson Text, SIL Open Font License
- **Hosting:** GitHub Pages

## Danke

An alle, die OpenStreetMap mit Daten füllen, und an die Projekte OpenFreeMap, MapLibre, Open-Meteo und Nominatim, die das kostenlos möglich machen.
