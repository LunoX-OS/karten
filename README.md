# Street maps for Lunox Deck
Deck loads these files when you ask it to. There is nothing to install here.

| Map | Parts | Size | What is in it |
|---|---|---|---|
| World | `welt.pmtiles.1` to `.3` | 5.5 GB | Streets without names, places, water. Zoom levels 0 to 12. |
| Germany | `deutschland.pmtiles.1` and `.2` | 2.6 GB | Everything in the Protomaps basemap, zoom levels 0 to 14. |

SHA-256 of the joined files:

```
5097adf62c9f6922eab7cc47b66abcfa97f8b6364e622e44d048d03fb6f31efa  welt.pmtiles
941b0fcb30ff5ddc710a7990a0239aa949e80080f0deef3df23c8e24cae88996  deutschland.pmtiles
```

GitHub limits the size of a file, so the maps come in parts. To join them yourself on Windows: `copy /b deutschland.pmtiles.1+deutschland.pmtiles.2 deutschland.pmtiles`

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), as of March 31, 2026. The files are available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/), not under the GPL of the program. They are made from the [Protomaps](https://protomaps.com/) basemap 4.14.3, which also uses [Natural Earth](https://www.naturalearthdata.com/) (public domain). Germany is cut out of it. For the world, everything Deck does not draw was removed, the tool for that is in the [Deck source](https://github.com/LunoX-OS/deck/tree/main/tools/weltkarte).

**Deutsch:** Straßenkarten für Lunox Deck. Deck lädt sie, wenn du es möchtest, hier musst du nichts installieren. Weil GitHub die Größe einer Datei begrenzt, liegen sie in Teilen. Kartendaten © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), Stand 31.03.2026, Lizenz [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), das gilt auch für diese Dateien. Sie sind aus der Karte von [Protomaps](https://protomaps.com/) gemacht: Deutschland ist ausgeschnitten, bei der Welt fehlt alles, was Deck nicht zeichnet.
