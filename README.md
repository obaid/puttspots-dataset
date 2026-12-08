# Mini Golf Courses in the US and Canada — open dataset

**1,242 mini golf courses** across 62 US states, Canadian provinces and territories (DC included), exported from the live directory **[Putt Spots](https://puttspots.com)**. Free to download as CSV and GeoJSON under the [ODbL 1.0](LICENSE). Data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

- 🌐 Browse it on the site: **[puttspots.com](https://puttspots.com)**, with a page for every listing and a city page for every city with 3+ listings
- 📄 [`puttspots.csv`](puttspots.csv): one row per place (1,242 rows)
- 🗺️ [`puttspots.geojson`](puttspots.geojson): the same rows as GeoJSON points (WGS84)
- 🔄 Snapshot date: 2026-12-08

## What's in it

This dataset lists miniature golf (mini golf, putt-putt, adventure golf) courses in the United States (1,100 rows) and Canada (142 rows). Every row links to its page on [Putt Spots](https://puttspots.com) (`listing_url`), its city page where one exists (`city_url`), and its source element on OpenStreetMap (`osm_url`).

### Categories

| category | meaning | rows |
|---|---|---|
| `miniature_golf` | miniature golf course | 1,242 |

### Columns

| column | description | non-empty rows |
|---|---|---|
| `id` | Stable identifier: the OpenStreetMap element (`node/123`, `way/123`, `relation/123`) | 1,242 |
| `name` | Place name as tagged in OpenStreetMap | 1,242 |
| `category` | Type of place (see categories below) | 1,242 |
| `address` | Formatted street address, when tagged | 396 |
| `postcode` | ZIP or postal code, when tagged | 340 |
| `city` | City or town the listing is filed under on the site | 1,242 |
| `state` | US state or Canadian province/territory | 1,242 |
| `state_code` | Two-letter state/province code | 1,242 |
| `country` | `US` or `CA` | 1,242 |
| `lat` | Latitude (WGS84) | 1,242 |
| `lon` | Longitude (WGS84) | 1,242 |
| `website` | Website, when tagged | 287 |
| `phone` | Phone number, when tagged | 176 |
| `opening_hours` | Opening hours in OSM `opening_hours` syntax, when tagged | 154 |
| `fee` | OSM `fee` tag | 175 |
| `charge` | OSM `charge` tag (price text) | 37 |
| `amenities` | Amenities derived from OSM tags (semicolon-separated) | 48 |
| `osm_type` | OSM element type | 1,242 |
| `osm_id` | OSM element id | 1,242 |
| `osm_url` | Link to the element on openstreetmap.org | 1,242 |
| `listing_url` | The listing's page on the directory site | 1,242 |
| `city_url` | The city page on the directory site (cities with 3+ listings have their own page) | 221 |

Empty cells mean the tag isn't present in OpenStreetMap yet. Multi-value fields are semicolon-separated in the CSV and plain values in the GeoJSON.

## Top cities

- [Myrtle Beach, South Carolina](https://puttspots.com/south-carolina/myrtle-beach/) (14 listings)
- [Ocean City, Maryland](https://puttspots.com/maryland/ocean-city/) (13 listings)
- [Orlando, Florida](https://puttspots.com/florida/orlando/) (10 listings)
- [Branson, Missouri](https://puttspots.com/missouri/branson/) (10 listings)
- [New York, New York](https://puttspots.com/new-york/new-york/) (10 listings)
- [Chicago, Illinois](https://puttspots.com/illinois/chicago/) (7 listings)
- [Ocean City, New Jersey](https://puttspots.com/new-jersey/ocean-city/) (7 listings)
- [North Myrtle Beach, South Carolina](https://puttspots.com/south-carolina/north-myrtle-beach/) (7 listings)
- [Ottawa, Ontario](https://puttspots.com/ontario/ottawa/) (6 listings)
- [Panama City Beach, Florida](https://puttspots.com/florida/panama-city-beach/) (6 listings)

See every state and province at [puttspots.com/states/](https://puttspots.com/states/).

## Source and method

1. **Source:** [OpenStreetMap](https://www.openstreetmap.org/), queried through the Overpass API or, when it is unavailable, the QLever or Sophox OSM SPARQL endpoints.
2. **Selection:** features tagged `leisure=miniature_golf`, `sport=miniature_golf` or `golf=miniature`.
3. **Cleaning:** names, addresses and contact fields are normalized from OSM tags. Each place is assigned to a US state or Canadian province using accurate boundary polygons (with an `addr:state` tie-break near borders) and to a city from its address or official place boundaries. Places outside the US and Canada are dropped.
4. **Privacy:** only places are included. Email addresses and raw OSM tags are left out of this export.
5. **Export:** the same snapshot that powers [Putt Spots](https://puttspots.com) is written to CSV and GeoJSON.

## Update cadence

Putt Spots refreshes its OpenStreetMap snapshot weekly. This repository is re-exported from the site's snapshot periodically, and each commit records the snapshot date. For the most current view of any place, use its `listing_url` or the [live directory](https://puttspots.com).

## Corrections

The data comes from OpenStreetMap, so the best fix is to edit the place directly on [openstreetmap.org](https://www.openstreetmap.org/) (follow the row's `osm_url`). You can also report a problem or add a place through [puttspots.com/add-a-listing/](https://puttspots.com/add-a-listing/) or [puttspots.com/contact/](https://puttspots.com/contact/).

## License and attribution

This dataset is made available under the **[Open Database License (ODbL) v1.0](https://opendatacommons.org/licenses/odbl/1-0/)**; see [LICENSE](LICENSE). It is derived from OpenStreetMap data, **© OpenStreetMap contributors**, <https://www.openstreetmap.org/copyright>.

If you use or redistribute it, you must:
- credit "© OpenStreetMap contributors" with a link to <https://www.openstreetmap.org/copyright>,
- keep any adapted database you share under the ODbL (share-alike),
- keep it open (you may not apply technical restrictions that limit the rights above).

We'd also appreciate a link to [Putt Spots](https://puttspots.com).

## Citation

> Putt Spots (2026). *Mini Golf Courses in the US and Canada* [Data set]. Snapshot 2026-12-08. https://puttspots.com — https://github.com/obaid/puttspots-dataset. Data © OpenStreetMap contributors, ODbL 1.0.

```bibtex
@misc{puttspots_dataset_2026,
  title        = {Mini Golf Courses in the US and Canada},
  author       = {Putt Spots},
  year         = {2026},
  howpublished = {\url{https://github.com/obaid/puttspots-dataset}},
  note         = {Snapshot 2026-12-08. Derived from OpenStreetMap, © OpenStreetMap contributors, ODbL 1.0. https://puttspots.com}
}
```
