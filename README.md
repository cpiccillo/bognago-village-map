# Bognago Village Map

Interactive web map of the buildings, projects and needs of Alpe Bognago, an off-grid village at 850 m in the Valle Cannobina (Piedmont, Italy). It is a volunteer project for the village association, carried out remotely.

**Status:** third draft for review, 1 December 2026. Work in progress.

**Live map:** https://cpiccillo.github.io/bognago-village-map/

## What the map shows

- 28 elements of the village (buildings, infrastructure and areas), each with its function, description, current projects and what is needed.
- Colours by condition (good, needs repair, urgent) or by use status.
- Buildings and areas as outlines; the other elements as markers. Elements reserved for residents and volunteers have a dashed border.
- The cable car from the village to its valley station near Orasso.

## Data and method

- **Attributes:** a shared Google Sheet filled in by the village coordinator, joined to the geometries by a stable numeric ID.
- **Geometries:** digitised in QGIS in ETRS89 / UTM zone 32N (EPSG:25832) and exported as GeoJSON in WGS 84 (`data/`).
- **Building outlines:** 16 of 18 start from BDTRE, the regional topographic database of Regione Piemonte (CC BY 4.0), moved by hand onto the roofs; two were drawn on the AGEA 2024 orthophoto.
- **Areas:** drawn mainly on the AGEA 2021 orthophoto, flown in summer. The AGEA images were used for tracing only and are not part of this repository.
- **Known limits:** the satellite basemap is offset by about 5 to 10 m at the village; positions of elements hidden by trees are approximate; area outlines are interpretations, not surveyed boundaries.

## Files

- `index.html`: the map (Leaflet 1.9.4), with the data embedded.
- `data/`: building, area, infrastructure and line layers as GeoJSON.

## Credits

- Data and descriptions: Alpe Bognago, https://www.bognago.org/
- Building outlines partly from Regione Piemonte, BDTRE (CC BY 4.0), adjusted.
- Basemaps: Esri World Imagery (Esri, Maxar, Earthstar Geographics) and OpenStreetMap contributors.
- Map and GIS work: Carlo Piccillo.

The project was developed with the support of Claude (Anthropic) as an AI assistant.
