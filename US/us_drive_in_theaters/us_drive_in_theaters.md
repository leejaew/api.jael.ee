# US Drive-In Theaters

![status live](https://img.shields.io/badge/status-live-brightgreen) ![access public](https://img.shields.io/badge/access-public-brightgreen) ![format JSON](https://img.shields.io/badge/format-JSON-blue) ![method GET](https://img.shields.io/badge/method-GET-informational) ![records 187](https://img.shields.io/badge/records-187-lightgrey) ![updated 2026-12-08](https://img.shields.io/badge/updated-2026--12--08-orange) ![license CDLA-Permissive-2.0](https://img.shields.io/badge/license-CDLA--Permissive--2.0-green)

187 drive-in movie theaters in 41 US states that look open, with street address, city, state, ZIP, phone, website and coordinates, from Overture Maps open data and checked against each theater's own website on 8 December 2026. No field is required, so you can filter by state, city or how the open check went, or use partial matching with `*` on names.

The largest states are NY (22), OH (17), PA (16), IN (15), TX (9), CA (8), TN (8) and KY (7).

> **Verification.** Drive-in theaters open and close, and many are seasonal, so some are closed for the winter and reopen in spring. The `verification` field shows how strong the open check was. `website_2026` (117 rows) means the theater's own website showed 2026 activity with movie content, which is the strongest sign it runs now. `website_no_date` (70 rows) means the site is live with movie content but no 2026 date was found. Check the theater's website before you rely on a row. The list is not complete: other drive-in candidates could not be checked from their websites and are left out, so the real number of open drive-ins is likely higher.

## Endpoint

| | |
|---|---|
| Base URL | `https://api.jael.ee/JLEE/` |
| API URL | `https://api.jael.ee/JLEE/us_drive_in_theaters` |
| Method | `GET` |
| Authentication | None. The API is public. |
| Response | JSON array, one object per theater. All matches are returned. |

## Query parameters

Required: none. Optional: 12 fields. Disallowed: 0 fields.

A call with no filters returns all 187 records. Partial filters accept `*`, such as `name=*Starlite*` or `address[zip]=0*`. `location[latitude]` and `location[longitude]` accept a range with two dots, such as `location[latitude]=40..42`. Text filters ignore case. Bracket parameters such as `address[state]` need `curl -g` (or `%5B` and `%5D`) so that curl does not read the brackets as a glob.

Filters are combined with AND. See [How filters work](../../README.md#how-filters-work).

| Parameter | Filter | Partial | Range | Description |
|---|---|---|---|---|
| `name` | Optional | Yes | No | Theater name as listed, such as `Bengies Drive-In Theatre`. Not unique; some names repeat, such as Starlite and Midway, so add a state or city. Partial filters such as `*Starlite*` (7 rows) or `*Twin*` (7 rows) work. |
| `address[street]` | Optional | Yes | No | Street address, such as `3417 Eastern Blvd`. Blank (`null`) for 1 row. Some are a road name only, such as `US-65`. |
| `address[city]` | Optional | Yes | No | City or town, such as `Saco`. |
| `address[state]` | Optional | No | No | 2 letter state code. 41 states. Largest: NY (22), OH (17), PA (16), IN (15), TX (9), CA (8), TN (8) and KY (7). Exact match. |
| `address[zip]` | Optional | Yes | No | 5 digit ZIP code, returned as text so leading zeros stay, such as `01756`. |
| `location[latitude]` | Optional | No | Yes | Latitude in decimal degrees (WGS 84), from 26.1 to 48.3. Use a range, such as `location[latitude]=40..42` (55 rows). |
| `location[longitude]` | Optional | No | Yes | Longitude in decimal degrees (WGS 84), from -123.4 to -69.7. Use a range, such as `location[longitude]=-80..-75` (31 rows). |
| `phone` | Optional | Yes | No | Phone in international form, such as `+14106875627`, returned as text. Blank (`null`) for 15 rows. |
| `website` | Optional | Yes | No | The theater's own website, https. Some chains share one site, such as `*westwinddi.com*` (5 rows). Some theaters use a ticketing page. |
| `verification` | Optional | No | No | How the open check went: `website_2026` (117 rows) or `website_no_date` (70 rows). Use `website_2026` for the safest list. Exact match. |
| `source` | Optional | No | No | `Overture Maps Foundation places 2026-11-18.0`. Same on every row. |
| `last_updated` | Optional | No | No | Date the website check was done, returned as an ISO date-time, `2026-12-08T00:00:00+00:00`. |

## Response fields

Nested objects are shown with dots, for example `address.street` is the `street` key inside the `address` object. Latitude and longitude are numbers, and all other values are strings, or `null` when there is no value. There is no `__id` field.

| Field | Type | Description |
|---|---|---|
| `name` | string | Theater name as listed. Not unique. |
| `address.street` | string | Street address, or `null` on 1 row. |
| `address.city` | string | City or town. |
| `address.state` | string | 2 letter state code. |
| `address.zip` | string | 5 digit ZIP code, as text. |
| `location.latitude` | number | Latitude in decimal degrees (WGS 84). |
| `location.longitude` | number | Longitude in decimal degrees (WGS 84). |
| `phone` | string | Phone in international form, or `null` on 15 rows. |
| `website` | string | The theater's own website. |
| `verification` | string | `website_2026` or `website_no_date`. See the verification note above. |
| `source` | string | `Overture Maps Foundation places 2026-11-18.0`. |
| `last_updated` | string | Date the website check was done, as an ISO date-time. |

## Examples

Theaters with Starlite in the name, found with a partial match. This call returns 7 rows in 7 states, Colorado, Indiana, Kansas, Minnesota, Missouri, Ohio and Wisconsin:

```bash
curl -sg "https://api.jael.ee/JLEE/us_drive_in_theaters?name=*Starlite*"
```

Response (7 rows, first 2 shown):

```json
[
  {
    "name": "Blue Starlite Outdoor Cinema Colorado",
    "address": {
      "street": "Little Beach Park, 801 Cemetery Rd",
      "city": "Minturn",
      "state": "CO",
      "zip": "81645"
    },
    "location": {
      "latitude": 39.585907,
      "longitude": -106.430443
    },
    "phone": "+16465155232",
    "website": "https://www.bluestarliteaustin.com/minturn26",
    "verification": "website_2026",
    "source": "Overture Maps Foundation places 2026-11-18.0",
    "last_updated": "2026-12-08T00:00:00+00:00"
  },
  {
    "name": "Starlite Drive-In Theatre",
    "address": {
      "street": "7640 S Old State Rd 37",
      "city": "Bloomington",
      "state": "IN",
      "zip": "47403"
    },
    "location": {
      "latitude": 39.058491,
      "longitude": -86.542976
    },
    "phone": "+18128242277",
    "website": "https://starlitebloomington.com/",
    "verification": "website_no_date",
    "source": "Overture Maps Foundation places 2026-11-18.0",
    "last_updated": "2026-12-08T00:00:00+00:00"
  }
]
```

New York drive-ins whose own website showed 2026 activity. This call returns 18 rows, out of 22 New York rows in total:

```bash
curl -sg "https://api.jael.ee/JLEE/us_drive_in_theaters?address%5Bstate%5D=NY&verification=website_2026"
```

Theaters between 40 and 42 degrees north, a latitude range. This call returns 55 rows:

```bash
curl -sg "https://api.jael.ee/JLEE/us_drive_in_theaters?location%5Blatitude%5D=40..42"
```

## Data source

Data from [Overture Maps Foundation](https://docs.overturemaps.org), Places theme, release 2026-11-18.0 (category drive_in_theater, United States), under the [Community Data License Agreement, Permissive, Version 2.0 (CDLA-Permissive-2.0)](https://cdla.dev/permissive-2-0/). Some of the Overture records also list Foursquare as a source, which is under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Both licenses allow reuse and redistribution. Keep the license link with the data you share. The data comes with no warranty.

Each row was checked against the theater's own website on 8 December 2026. Coordinates come from the Overture records.

[Back to all APIs](../../README.md)
