# Kindcast venues

Outdoor and roofed sports stadiums with the direction their fields face: 310 home venues of MLB, the NFL, FBS college
football, MLS, the Premier League, La Liga, the Bundesliga, Serie A and Ligue 1. The
[Kindcast](https://kindcastapp.com) weather app uses this table to describe the wind relative to the field.

**This version:** `v2026-7a566a9b`, built 2026-12-25. Rebuilt about twice a year.

| File | What |
| --- | --- |
| `venues.geojson` | A point per venue, at its field's centre |
| `venues.csv` | The same rows; lists are separated by `;` |

## Fields

| Field | What |
| --- | --- |
| `id` | A stable id, kept when a venue is renamed |
| `name`, `alsoKnownAs` | Its current name, and a plain or former one people also use |
| `place`, `country`, `tz`, `elevationM` | Town and region, ISO 3166-1 alpha-2, IANA time zone, metres |
| `sports`, `leagues`, `tenants` | What is played there, in which of the leagues above, by whom |
| `roof` | `open`, `retractable` or `fixed` (roofs over the stands don't count) |
| `bearing` | Degrees clockwise from north. Baseball: from home plate to center field, 0 to 359. Football and soccer: the field's long axis, 0 to 179. Empty when unknown |
| `bearings` | Each sport's bearing, at a venue with two kinds of field |
| `home` | Home plate, longitude then latitude, for drawing |
| `bearingSource` | `osm`: computed from the field's outline in OpenStreetMap. `hand`: set by hand, from our own measurements or published descriptions |
| `wikidata`, `osm` | The venue's Wikidata item, and its field in OpenStreetMap where mapped |
| `checked` | When a person last looked at it |

Every venue was looked at by a person, but mistakes are possible: please open an issue. Names are used only to say which
place is meant; this table isn't affiliated with any league, team or venue.

## Licence and credits

The table is available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) (`LICENSE`):
use it for anything, credit it, and share an adapted database under the same licence.

- © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL 1.0): fields and most bearings.
- [Wikidata](https://www.wikidata.org/wiki/Wikidata:Licensing) (CC0 1.0): teams, venues, coordinates, elevation.
- [GeoNames](https://www.geonames.org/) (CC BY 4.0): place names, time zones and some elevations.
