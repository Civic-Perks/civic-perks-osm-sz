# Swaziland — OpenStreetMap places and cities

The named places and the cities of **Swaziland** (SZ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 3,463 places in 1 part(s) of this repository
- 497 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **2 cities**, **19 towns** and 476 smaller settlements, 497 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Manzini | city | -26.4976 | 31.3751 |
| Mbabane | city | -26.3257 | 31.1447 |
| Bhunya | town | -26.5404 | 31.0113 |
| Big Bend | town | -26.7911 | 31.9384 |
| Buhleni | town | -25.9230 | 31.5103 |
| Ezulwini | town | -26.4018 | 31.1783 |
| Gege | town | -26.9672 | 31.0149 |
| Hlatikulu | town | -26.9739 | 31.3255 |
| Hluti | town | -27.2044 | 31.5576 |
| Lobamba | town | -26.4463 | 31.2084 |
| Lomahasha | town | -25.9901 | 31.9965 |
| Luve | town | -26.3213 | 31.4756 |
| Malkerns | town | -26.5319 | 31.1890 |
| Mankayane | town | -26.6804 | 31.0576 |
| Matsapha | town | -26.4945 | 31.3084 |
| Mpaka | town | -26.4128 | 31.7762 |
| Ngomane | town | -26.1959 | 31.8139 |
| Nhlangano | town | -27.1127 | 31.2007 |
| Piggs Peak | town | -25.9617 | 31.2476 |
| Simunye | town | -26.2084 | 31.9195 |
| Siteki | town | -26.4536 | 31.9463 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
