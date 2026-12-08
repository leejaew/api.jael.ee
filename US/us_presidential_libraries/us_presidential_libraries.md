# US Presidential Libraries

![status live](https://img.shields.io/badge/status-live-brightgreen) ![access public](https://img.shields.io/badge/access-public-brightgreen) ![format JSON](https://img.shields.io/badge/format-JSON-blue) ![method GET](https://img.shields.io/badge/method-GET-informational) ![records 14](https://img.shields.io/badge/records-14-lightgrey) ![updated 2026-12-08](https://img.shields.io/badge/updated-2026--12--08-orange) ![license public domain](https://img.shields.io/badge/license-public%20domain-green)

The 14 public sites of the 13 Presidential Libraries run by the US National Archives (NARA), from Herbert Hoover to George W. Bush, with president, site type, street address, city, state, ZIP, website and coordinates. No field is required, so you can filter by state, president or site type, or use partial matching with `*` on names.

The 14 sites are in 10 states. Texas has 3, and California and Michigan have 2 each. By site type, 11 are a Library and museum, 2 are a Library (Gerald R. Ford and George W. Bush) and 1 is a Museum (Gerald R. Ford). The Ford Library in Ann Arbor and the Ford Museum in Grand Rapids are separate sites, so Ford has two rows.

## Endpoint

| | |
|---|---|
| Base URL | `https://api.jael.ee/JLEE/` |
| API URL | `https://api.jael.ee/JLEE/us_presidential_libraries` |
| Method | `GET` |
| Authentication | None. The API is public. |
| Response | JSON array, one object per site. All matches are returned. |

## Query parameters

Required: none. Optional: 14 fields. Disallowed: 0 fields.

A call with no filters returns all 14 records. Partial filters accept `*`, such as `president=*ford*` or `address[zip]=0*`. `president_number`, `location[latitude]` and `location[longitude]` accept a range with two dots, such as `president_number=35..40`. Text filters ignore case. Bracket parameters such as `address[state]` need `curl -g` (or `%5B` and `%5D`) so that curl does not read the brackets as a glob.

Filters are combined with AND. See [How filters work](../../README.md#how-filters-work).

| Parameter | Filter | Partial | Range | Description |
|---|---|---|---|---|
| `library_name` | Optional | Yes | No | Official NARA name of the site, such as `Herbert Hoover Presidential Library and Museum`. Unique on all 14 rows. Partial filters such as `*Library*` match 13 rows; the Gerald R. Ford Presidential Museum is the one row without Library in its name. |
| `president` | Optional | Yes | No | President the library covers, such as `Ronald Reagan` or `Gerald R. Ford`. 13 distinct values across 14 rows, because Ford has two sites. |
| `president_number` | Optional | No | Yes | Order of the president, 31 (Hoover) to 43 (George W. Bush). Use a range, such as `president_number=35..40`. |
| `site_type` | Optional | No | No | `Library and museum` (11), `Library` (2) or `Museum` (1), taken from the NARA site name. Exact match. |
| `address[street]` | Optional | Yes | No | Street address, such as `1000 Beal Avenue`. JFK has only `Columbia Point`, as NARA lists it. |
| `address[city]` | Optional | Yes | No | City, such as `Simi Valley`. |
| `address[state]` | Optional | No | No | 2 letter state code. 10 states: TX (3), CA (2), MI (2), IA, NY, MO, KS, MA, GA and AR (1 each). Exact match. |
| `address[zip]` | Optional | Yes | No | 5 digit ZIP code, returned as text so leading zeros stay, such as `02125`. |
| `location[latitude]` | Optional | No | Yes | Latitude in decimal degrees (WGS 84). Use a range, such as `location[latitude]=30..35` (7 rows). |
| `location[longitude]` | Optional | No | Yes | Longitude in decimal degrees (WGS 84). Use a range, such as `location[longitude]=-100..-80` (10 rows). |
| `services` | Optional | Yes | No | Service text NARA lists for the site, such as `Presidential Library and Museum` (13 rows) or `Presidential Library` (1 row, George W. Bush). Use `site_type` to filter by type. |
| `website` | Optional | Yes | No | Official website of the library, https. Partial filters such as `*archives.gov*` match 1 row (Hoover). |
| `source` | Optional | No | No | Page the row came from, `https://www.archives.gov/presidential-libraries`. Same on every row. |
| `last_updated` | Optional | No | No | Date the row was checked, returned as an ISO date-time, `2026-12-08T00:00:00+00:00`. |

## Response fields

Nested objects are shown with dots, for example `address.street` is the `street` key inside the `address` object. `president_number` is an integer, latitude and longitude are numbers, and all other values are strings. There is no `__id` field; `library_name` is unique on every row.

| Field | Type | Description |
|---|---|---|
| `library_name` | string | Official NARA name of the site. Unique. |
| `president` | string | President the library covers. |
| `president_number` | integer | Order of the president, 31 to 43. |
| `site_type` | string | `Library and museum`, `Library` or `Museum`. |
| `address.street` | string | Street address. |
| `address.city` | string | City. |
| `address.state` | string | 2 letter state code. |
| `address.zip` | string | 5 digit ZIP code, as text. |
| `location.latitude` | number | Latitude in decimal degrees (WGS 84). |
| `location.longitude` | number | Longitude in decimal degrees (WGS 84). |
| `services` | string | Service text NARA lists for the site. |
| `website` | string | Official website of the library. |
| `source` | string | Page the row came from. |
| `last_updated` | string | Date the row was checked, as an ISO date-time. |

## Examples

The two sites of the Gerald R. Ford Presidential Library and Museum, found with a partial match. This call returns 2 rows, the Ford Library in Ann Arbor and the Ford Museum in Grand Rapids:

```bash
curl -sg "https://api.jael.ee/JLEE/us_presidential_libraries?president=*ford*"
```

```json
[
  {
    "library_name": "Gerald R. Ford Presidential Library",
    "president": "Gerald R. Ford",
    "president_number": 38,
    "site_type": "Library",
    "address": {
      "street": "1000 Beal Avenue",
      "city": "Ann Arbor",
      "state": "MI",
      "zip": "48109"
    },
    "location": {
      "latitude": 42.288586,
      "longitude": -83.712259
    },
    "services": "Presidential Library and Museum",
    "website": "https://www.fordlibrarymuseum.gov/",
    "source": "https://www.archives.gov/presidential-libraries",
    "last_updated": "2026-12-08T00:00:00+00:00"
  },
  {
    "library_name": "Gerald R. Ford Presidential Museum",
    "president": "Gerald R. Ford",
    "president_number": 38,
    "site_type": "Museum",
    "address": {
      "street": "303 Pearl Street",
      "city": "Grand Rapids",
      "state": "MI",
      "zip": "49504"
    },
    "location": {
      "latitude": 42.968438,
      "longitude": -85.677448
    },
    "services": "Presidential Library and Museum",
    "website": "https://www.fordlibrarymuseum.gov/",
    "source": "https://www.archives.gov/presidential-libraries",
    "last_updated": "2026-12-08T00:00:00+00:00"
  }
]
```

Sites of presidents 36 to 40 that are a Library and museum. This call returns 4 rows: Johnson, Nixon, Carter and Reagan. The Ford Library and the Ford Museum (38) are left out by the site type filter:

```bash
curl -sg "https://api.jael.ee/JLEE/us_presidential_libraries?president_number=36..40&site_type=Library%20and%20museum"
```

Presidential libraries in Texas. This call returns 3 rows: Johnson, George Bush and George W. Bush:

```bash
curl -sg "https://api.jael.ee/JLEE/us_presidential_libraries?address%5Bstate%5D=TX"
```

## Data source

Source: [US National Archives, Presidential Libraries](https://www.archives.gov/presidential-libraries), checked 8 December 2026. This is a United States government work and is in the public domain under [17 U.S.C. 105](https://www.govinfo.gov/content/pkg/USCODE-2023-title17/html/USCODE-2023-title17-chap1-sec105.htm).

Coordinates come from the NARA locator map, except the George W. Bush Presidential Library. Its NARA map point is about 25 km north of the real site, so this API uses the point from [Wikidata](https://www.wikidata.org), which is released under the Creative Commons CC0 1.0 Universal Public Domain Dedication.

The NARA page also lists the Barack Obama, Donald J. Trump and Joseph R. Biden Jr. libraries, but it gives no address or public building for them, so they are not included.

This API is not affiliated with or endorsed by the National Archives.

[Back to all APIs](../../README.md)
