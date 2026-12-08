# Dominican Republic — OpenStreetMap places and cities

The named places and the cities of **Dominican Republic** (DO), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 51,137 places in 5 part(s) of this repository
- 5,152 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **42 cities**, **328 towns** and 4,782 smaller settlements, 5,152 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Azua | city | 18.4533 | -70.7324 |
| Baní | city | 18.2777 | -70.3321 |
| Bisonó | city | 19.5616 | -70.8745 |
| Bonao | city | 18.9418 | -70.4113 |
| Comendador | city | 18.8767 | -71.7051 |
| Constanza | city | 18.9065 | -70.7451 |
| Cotuí | city | 19.0583 | -70.1530 |
| Dajabón | city | 19.5501 | -71.7039 |
| El Seibo | city | 18.7626 | -69.0357 |
| Hato Mayor del Rey | city | 18.7625 | -69.2563 |
| Higüey | city | 18.6131 | -68.7114 |
| Jarabacoa | city | 19.1209 | -70.6419 |
| Jimaní | city | 18.4937 | -71.8505 |
| La Romana | city | 18.4227 | -68.9664 |
| La Vega | city | 19.2243 | -70.5305 |
| Los Alcarrizos | city | 18.5233 | -70.0338 |
| Moca | city | 19.3944 | -70.5258 |
| Monte Plata | city | 18.8102 | -69.7845 |
| Nagua | city | 19.3769 | -69.8463 |
| Neiba | city | 18.4796 | -71.4214 |
| Ouanaminthe | city | 19.5485 | -71.7258 |
| Pedernales | city | 18.0372 | -71.7442 |
| Pimentel | city | 19.1826 | -70.1099 |
| Puerto Plata | city | 19.7977 | -70.6933 |
| Sabana de la Mar | city | 19.0565 | -69.3870 |
| Salcedo | city | 19.3794 | -70.4182 |
| Samaná | city | 19.2037 | -69.3390 |
| San Cristóbal | city | 18.4159 | -70.1101 |
| San Fernando de Monte Cristi | city | 19.8484 | -71.6457 |
| San Francisco de Macorís | city | 19.2974 | -70.2573 |
| San Ignacio de Sabaneta | city | 19.4772 | -71.3408 |
| San José de Ocoa | city | 18.5464 | -70.5057 |
| San Juan de la Maguana | city | 18.8068 | -71.2277 |
| San Pedro de Macorís | city | 18.4617 | -69.3032 |
| Santa Cruz de Barahona | city | 18.2102 | -71.1012 |
| Santa Cruz de Mao | city | 19.5557 | -71.0759 |
| Santiago de los Caballeros | city | 19.4508 | -70.6947 |
| Santo Domingo | city | 18.4714 | -69.8918 |
| Santo Domingo Este | city | 18.4936 | -69.8384 |
| Santo Domingo Oeste | city | 18.4845 | -69.9985 |
| Villa Altagracia | city | 18.6715 | -70.1742 |
| Villa Jaragua | city | 18.4897 | -71.4869 |
| Adamanay | town | 18.1294 | -68.7320 |
| Agua Santa del Yuna | town | 19.1508 | -69.8012 |
| Aguas Negras | town | 18.1663 | -71.6995 |
| Altamira | town | 19.6720 | -70.8309 |
| Amiama Gómez | town | 18.5895 | -70.8958 |
| Amina | town | 19.5449 | -70.9987 |
| Andrés | town | 18.4454 | -69.6388 |
| Angelina | town | 19.1376 | -70.2075 |
| Anse-à-Pitres | town | 18.0420 | -71.7623 |
| Arenoso | town | 19.1882 | -69.8587 |
| Arroyo Dulce | town | 17.9158 | -71.2904 |
| Arroyo Hondo | town | 18.3405 | -70.2338 |
| Arroyo Salado | town | 19.5078 | -69.9434 |
| Baitoa | town | 19.3280 | -70.7044 |
| Bajos de Haina | town | 18.4133 | -70.0336 |
| Banane | town | 18.1442 | -71.7609 |
| Baoruco | town | 18.0766 | -71.0952 |
| Barrera | town | 18.3225 | -70.9013 |

The other 310 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
