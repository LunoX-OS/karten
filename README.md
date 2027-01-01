# Street maps for Lunox Deck
Deck loads these files when you ask it to. There is nothing to install here.

Pick one per area. The large map contains everything from the small one and more.

| Map | Parts | Size | What is in it |
|---|---|---|---|
| World, small | `welt.pmtiles.1` to `.3` | 5.5 GB | Streets without names, places, water. Zoom levels 0 to 12 |
| World, large | `welt-gross.pmtiles.1` to `.7` | 12.7 GB | Plus forests, parks, stations and sights. No street names, no single houses. Zoom levels 0 to 12 |
| Germany, small | `deutschland.pmtiles.1` and `.2` | 2.6 GB | All streets and paths, blocks of houses, some shops. Zoom levels 0 to 14 |
| Germany, large | `deutschland-gross.pmtiles.1` to `.3` | 4.1 GB | Plus every house with its number and many more shops. Zoom levels 0 to 15 |

SHA-256 of the joined files:

```
5097adf62c9f6922eab7cc47b66abcfa97f8b6364e622e44d048d03fb6f31efa  welt.pmtiles
f9669d3b6d79ad5f35b548d46fe96b486691f2addbfaed1a689d589c895dcbbe  welt-gross.pmtiles
941b0fcb30ff5ddc710a7990a0239aa949e80080f0deef3df23c8e24cae88996  deutschland.pmtiles
2b719fd99f6026beb114a9a71fa27b8c2faabd895407950b7a3f2ba94efd3ec0  deutschland-gross.pmtiles
```

GitHub limits the size of a file, so the maps come in parts. To join them yourself on Windows: `copy /b deutschland.pmtiles.1+deutschland.pmtiles.2 deutschland.pmtiles`

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), small maps as of March 31, 2026, large maps as of December 30, 2026. The files are available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/), not under the GPL of the program. They are made from the [Protomaps](https://protomaps.com/) basemap (small maps 4.14.3, large maps 4.15.2), which also uses [Natural Earth](https://www.naturalearthdata.com/) (public domain). The small map of Germany is cut out of it. For the other three, everything Deck does not draw was removed, the tool for that is in the [Deck source](https://github.com/LunoX-OS/deck/tree/main/tools/weltkarte).

**Deutsch:** Straßenkarten für Lunox Deck. Deck lädt sie, wenn du es möchtest, hier musst du nichts installieren. Weil GitHub die Größe einer Datei begrenzt, liegen sie in Teilen. Kartendaten © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), kleine Karten Stand 31.03.2026, große Karten Stand 30.12.2026, Lizenz [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), das gilt auch für diese Dateien. Sie sind aus der Karte von [Protomaps](https://protomaps.com/) gemacht: Die kleine Deutschlandkarte ist ausgeschnitten, bei den drei anderen fehlt alles, was Deck nicht zeichnet. Je Gebiet reicht eine Karte, in der großen steckt alles aus der kleinen und mehr.
