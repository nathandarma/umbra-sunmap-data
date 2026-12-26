# Umbra Sun Map buildings, 2026-12-26

The building data inside Umbra's Sun Map Studio area packs, for anyone to use. Each line of each
`buildings-*.geojsonseq.gz` file (gzip-compressed GeoJSON text sequences) is one building: its outline, its top and bottom in metres above the
ground, and where its height came from.

The data files are attached to the [releases](https://github.com/nathandarma/umbra-sunmap-data/releases).

## Licence

This data is made available under the **Open Database License (ODbL) 1.0**:
https://opendatacommons.org/licenses/odbl/1-0/

It's derived from the Overture Maps Foundation's building data (https://overturemaps.org), which
combines the sources credited below. Any rights in individual
contents are licensed under the Database Contents License: https://opendatacommons.org/licenses/dbcl/1-0/

Credit: © OpenStreetMap contributors, Overture Maps Foundation, and:

- © OpenStreetMap contributors, Open Database License 1.0 (https://www.openstreetmap.org/copyright)
- Microsoft Global ML Building Footprints, Open Database License 1.0 (https://github.com/microsoft/GlobalMLBuildingFootprints)
- Esri Community Maps contributors, CC BY 4.0 (https://communitymaps.arcgis.com/home/)
- Google Open Buildings, CC BY 4.0 (https://arxiv.org/abs/2107.12283)
- USGS 3D Elevation Program (https://www.usgs.gov/3d-elevation-program)
- Qian Shi, et al. A First High-quality Vector Data of Buildings in East Asian Countries Based on a Comprehensive Large-scale Mapping Framework. Zenodo, 22 July 2023, CC BY 4.0 (https://doi.org/10.5281/zenodo.8174931)
- Work derived from BTN 2024 ign.es, CC BY 4.0 (https://www.ign.es/)
- Contains information licensed under the Open Government Licence – Vancouver, from the City of Vancouver, BC, Canada (https://opendata.vancouver.ca/pages/licence/)

Umbra has changed the data: heights were filled in as described below, holes in outlines were
dropped, and buildings in several parts were split into one line each.

## Areas

- **Greater Sydney** (`buildings-greater-sydney.geojsonseq.gz`): 814,487 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Canberra** (`buildings-canberra.geojsonseq.gz`): 181,218 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Melbourne** (`buildings-melbourne.geojsonseq.gz`): 330,948 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Brisbane** (`buildings-brisbane.geojsonseq.gz`): 248,205 buildings, from OpenStreetMap, Microsoft ML Buildings, Esri Community Maps
- **Perth** (`buildings-perth.geojsonseq.gz`): 246,454 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Adelaide** (`buildings-adelaide.geojsonseq.gz`): 261,387 buildings, from OpenStreetMap, Microsoft ML Buildings, Esri Community Maps
- **Gold Coast** (`buildings-gold-coast.geojsonseq.gz`): 101,118 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Auckland** (`buildings-auckland.geojsonseq.gz`): 272,616 buildings, from OpenStreetMap, Esri Community Maps
- **New York** (`buildings-new-york.geojsonseq.gz`): 372,624 buildings, from OpenStreetMap, Microsoft ML Buildings, USGS Lidar
- **Los Angeles** (`buildings-los-angeles.geojsonseq.gz`): 1,023,196 buildings, from OpenStreetMap, Microsoft ML Buildings, USGS Lidar
- **San Francisco** (`buildings-san-francisco.geojsonseq.gz`): 185,631 buildings, from OpenStreetMap, Microsoft ML Buildings, Esri Community Maps, USGS Lidar
- **Chicago** (`buildings-chicago.geojsonseq.gz`): 311,330 buildings, from OpenStreetMap, Microsoft ML Buildings, USGS Lidar
- **Miami** (`buildings-miami.geojsonseq.gz`): 126,532 buildings, from OpenStreetMap, Microsoft ML Buildings, USGS Lidar
- **Seattle** (`buildings-seattle.geojsonseq.gz`): 268,469 buildings, from OpenStreetMap, Microsoft ML Buildings, Esri Community Maps, USGS Lidar
- **Austin** (`buildings-austin.geojsonseq.gz`): 185,201 buildings, from OpenStreetMap, Microsoft ML Buildings, USGS Lidar
- **Nashville** (`buildings-nashville.geojsonseq.gz`): 157,020 buildings, from OpenStreetMap, Microsoft ML Buildings, Esri Community Maps
- **Denver** (`buildings-denver.geojsonseq.gz`): 332,123 buildings, from OpenStreetMap, Microsoft ML Buildings, Esri Community Maps, USGS Lidar
- **Boston** (`buildings-boston.geojsonseq.gz`): 243,511 buildings, from OpenStreetMap, Microsoft ML Buildings, Esri Community Maps, USGS Lidar
- **San Diego** (`buildings-san-diego.geojsonseq.gz`): 193,170 buildings, from OpenStreetMap, Microsoft ML Buildings, Esri Community Maps, Google Open Buildings, USGS Lidar
- **Atlanta** (`buildings-atlanta.geojsonseq.gz`): 183,700 buildings, from OpenStreetMap, Microsoft ML Buildings, USGS Lidar
- **Washington DC** (`buildings-washington-dc.geojsonseq.gz`): 336,002 buildings, from OpenStreetMap, Microsoft ML Buildings, Esri Community Maps, USGS Lidar
- **Honolulu** (`buildings-honolulu.geojsonseq.gz`): 59,630 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Portland** (`buildings-portland.geojsonseq.gz`): 275,924 buildings, from OpenStreetMap, Microsoft ML Buildings, USGS Lidar
- **Charleston** (`buildings-charleston.geojsonseq.gz`): 72,933 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Phoenix** (`buildings-phoenix.geojsonseq.gz`): 208,041 buildings, from OpenStreetMap, Microsoft ML Buildings, Esri Community Maps, USGS Lidar
- **Toronto** (`buildings-toronto.geojsonseq.gz`): 215,114 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Vancouver** (`buildings-vancouver.geojsonseq.gz`): 224,199 buildings, from OpenStreetMap, Microsoft ML Buildings, City of Vancouver
- **London** (`buildings-london.geojsonseq.gz`): 1,089,911 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Edinburgh** (`buildings-edinburgh.geojsonseq.gz`): 189,539 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Manchester** (`buildings-manchester.geojsonseq.gz`): 347,080 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Dublin** (`buildings-dublin.geojsonseq.gz`): 421,015 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Paris** (`buildings-paris.geojsonseq.gz`): 578,198 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Barcelona** (`buildings-barcelona.geojsonseq.gz`): 144,833 buildings, from OpenStreetMap, Microsoft ML Buildings, Instituto Geográfico Nacional (España)
- **Madrid** (`buildings-madrid.geojsonseq.gz`): 173,420 buildings, from OpenStreetMap, Microsoft ML Buildings, Instituto Geográfico Nacional (España)
- **Lisbon** (`buildings-lisbon.geojsonseq.gz`): 162,770 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Rome** (`buildings-rome.geojsonseq.gz`): 122,394 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Florence** (`buildings-florence.geojsonseq.gz`): 79,316 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Venice** (`buildings-venice.geojsonseq.gz`): 55,930 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Amsterdam** (`buildings-amsterdam.geojsonseq.gz`): 352,357 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Berlin** (`buildings-berlin.geojsonseq.gz`): 289,622 buildings, from OpenStreetMap, Microsoft ML Buildings, Esri Community Maps, USGS Lidar
- **Munich** (`buildings-munich.geojsonseq.gz`): 229,871 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Prague** (`buildings-prague.geojsonseq.gz`): 185,730 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Vienna** (`buildings-vienna.geojsonseq.gz`): 257,559 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Copenhagen** (`buildings-copenhagen.geojsonseq.gz`): 225,207 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Santorini** (`buildings-santorini.geojsonseq.gz`): 19,093 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Tokyo** (`buildings-tokyo.geojsonseq.gz`): 2,048,201 buildings, from OpenStreetMap, Microsoft ML Buildings, doi:10.5281/zenodo.8174931
- **Kyoto** (`buildings-kyoto.geojsonseq.gz`): 618,124 buildings, from OpenStreetMap, Microsoft ML Buildings, doi:10.5281/zenodo.8174931
- **Osaka** (`buildings-osaka.geojsonseq.gz`): 1,009,697 buildings, from OpenStreetMap, Microsoft ML Buildings, doi:10.5281/zenodo.8174931
- **Singapore** (`buildings-singapore.geojsonseq.gz`): 115,824 buildings, from OpenStreetMap, Microsoft ML Buildings, Google Open Buildings
- **Hong Kong** (`buildings-hong-kong.geojsonseq.gz`): 63,983 buildings, from OpenStreetMap, doi:10.5281/zenodo.8174931
- **Dubai** (`buildings-dubai.geojsonseq.gz`): 156,973 buildings, from OpenStreetMap, Microsoft ML Buildings
- **Bali** (`buildings-bali.geojsonseq.gz`): 425,867 buildings, from OpenStreetMap, Microsoft ML Buildings, Google Open Buildings

## How heights were filled

Best source first, as recorded in `height_source`:

- **measured**: a height given by OpenStreetMap, Esri Community Maps or USGS lidar
- **storeys**: the building's storey count × 3.2 m + 1 m
- **estimated from imagery**: Microsoft's estimate (through Overture)
- **area average**: the GHS-BUILT-H R2023A average building height for the building's 3-arc-second (about 90 m) square
  (European Commission, Joint Research Centre, CC BY 4.0)
- **default**: 6 m, when nothing else is known

## Sources and dates

- Overture Maps: data taken 2026-10-21
- GHS-BUILT-H R2023A: data taken 2026-12-02

Built 2026-12-26 by Umbra's Sun Map tile kit.
