# NSW Yellow Fever Vaccination Clinics

![status live](https://img.shields.io/badge/status-live-brightgreen) ![access public](https://img.shields.io/badge/access-public-brightgreen) ![format JSON](https://img.shields.io/badge/format-JSON-blue) ![method GET](https://img.shields.io/badge/method-GET-informational) ![records 696](https://img.shields.io/badge/records-696-lightgrey) ![updated 2026-11-18](https://img.shields.io/badge/updated-2026--11--18-orange) ![license CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-green)

© State of New South Wales NSW Ministry of Health. For current information go to https://www.health.nsw.gov.au.

The 696 authorised yellow fever vaccination clinics on the [NSW Health list](https://www.health.nsw.gov.au/immunisation/Pages/yellow-fever-clinics.aspx) current as at 18 November 2026, with practice name, phone and street address in New South Wales. No field is required. Filter by suburb or postcode to find a clinic nearby, or search a practice name. A call with no filters returns all 696 records.

The clinic list is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) licence, except for logos, the Coat of Arms and third party material. Map points are from the Australian Bureau of Statistics Australian Statistical Geography Standard (ASGS) Edition 3 (2021) official point layers for Suburbs and Localities and Postal Areas, also [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Those points are suburb or postal-area centres, not the clinic door. This API is not endorsed by NSW Health. No NSW Health or NSW Government logos are used.

## Endpoint

| | |
|---|---|
| Base URL | `https://api.jael.ee/JLEE/` |
| API URL | `https://api.jael.ee/JLEE/au_nsw_yellow_fever_clinics` |
| Method | `GET` |
| Authentication | None. The API is public. |
| Response | JSON array, one object per clinic. All matches are returned. |

## Query parameters

Required: none. Optional: 11 fields. Disallowed: 1 field.

A call with no filters returns all 696 records. Partial filters accept `*`, such as `practice=*Medical Centre`, `address[suburb]=*Hill*` or `address[postcode]=200*`. `address[state]`, `geoq`, `source_as_of` and `__id` are exact matches, and a star in those text fields is read as a plain character, so `source_as_of=2026*` returns `[]`. All filters ignore case. `location[latitude]` and `location[longitude]` accept a range with two dots, lower number first, such as `location[latitude]=-34..-33`. A hyphen range such as `location[latitude]=-34--33` returns HTTP 400.

Disallowed fields are returned but cannot be used as filters. A filter on a disallowed field returns HTTP 400. Filters are combined with AND. See [How filters work](../../README.md#how-filters-work).

| Field | Filter | Partial | Range | Description |
|---|---|---|---|---|
| `practice` | Optional | Yes | No | Practice or clinic name as NSW Health lists it, such as East Corrimal Medical Centre (1). Never blank. 689 distinct names; 7 names appear on two rows each (different sites, or the same site with two phones or two suburb labels). Partial wildcards allowed, such as `*Medical Centre` (215) or `Dr *` (7 names that start with Dr). Eight practice names include a doctor's name in total, including Family Medical Practice of Dr. Jane Givney, which `Dr *` does not match because of the full stop. Case ignored. |
| `phone` | Optional | Yes | No | Clinic telephone number as the list prints it, text such as `(02) 4284 4677`. 7 rows are `null`: 6 were already blank in the list, and one personal mobile on a doctor-named practice is not published. Most numbers use the `(02)` form (675); a few use `(07)`, `(08)`, `(03)`, `1300` or a spaced `02` prefix. Partial wildcards allowed, such as `(02)*` (675) or `1300*` (3). |
| `address[street]` | Optional | Yes | No | Street address as the list prints it, such as Shop 1 17-19 Murray Road. Never blank. Unit, shop and building text is kept. Partial wildcards allowed, such as `*Railway*` (6). |
| `address[suburb]` | Optional | Yes | No | Suburb as the list prints it, after trailing commas were removed on 3 rows, such as Sydney (20), Surry Hills (5) or East Corrimal (1). Never blank. 366 distinct suburbs. Matching is case insensitive, so `address[suburb]=sydney` also returns 20. Partial wildcards allowed, such as `*Hill*` (42). |
| `address[state]` | Optional | No | No | State, `NSW` on all 696 rows, including the Norfolk Island clinic, because that is how this extract is scoped. Exact match. `address[state]=NSW` or `address[state]=nsw` returns all 696; `address[state]=VIC` returns 0. |
| `address[postcode]` | Optional | Yes | No | 4 digit postcode as text, such as `2000` (22), `2518` (2, Corrimal and East Corrimal) or `2158` (1, Dural only). Never blank. 274 distinct postcodes. The East Corrimal typo 2158 was corrected to 2518 after an Australia Post check. Partial wildcards allowed, such as `200*` (28). |
| `location[latitude]` | Optional | No | Yes | Latitude in decimal degrees (WGS 84, 6 decimals) of the ABS suburb point, or of the postal-area point when the suburb is not in the SAL layer. Present on 694 rows and `null` on 2 (Macquarie University 2109 and University of Sydney 2006). These are suburb or postal-area centres, not the clinic street address. Range filter with two dots, lower number first, such as `-34..-33` (436). |
| `location[longitude]` | Optional | No | Yes | Longitude of the same point, present on the same 694 rows. Values are east of Greenwich. Norfolk Island is near 167.96. Range filter with two dots, such as `151..152` (404) or `167..168` (1). |
| `geoq` | Optional | No | No | How the point was matched, exact value: `suburb` (693) or `postcode` (1, Goodhealth Greenhills, postcode 2323). `null` on the 2 rows with no point. Exact match. |
| `source_as_of` | Optional | No | No | Date the NSW Health page itself gives as current, `2026-11-18`, the same on every row. Text, YYYY-MM-DD. Exact match. |
| `__id` | Optional | No | No | Generated row id, a whole number from 1 to 696 in this snapshot, unique on every row. It is the record key, and it will change if the data is reloaded. Exact match, such as `__id=1`. |
| `source` | Disallowed | No | No | Not filterable. Attribution line, the same on every row, with the NSW Ministry of Health credit, the ABS point credit, and a note that the API is not endorsed by NSW Health and uses no NSW Government logos. Returned in output only. A filter on `source` returns HTTP 400. |

## Response fields

`location.latitude` and `location.longitude` are numbers when present, and `null` on 2 rows. `__id` is a whole number. All other values are strings. Blank cells are returned as `null` (`phone` on 7 rows, `geoq` on 2 rows). Street, suburb, state and postcode are nested under `address`. Latitude and longitude are nested under `location`. Postcodes stay text.

| Field | Type | Description |
|---|---|---|
| `__id` | integer | Generated row id, 1 to 696 in this snapshot. Unique. This is the record key, and it will change if the data is reloaded. |
| `practice` | string | Practice or clinic name as NSW Health lists it. |
| `phone` | string | Clinic telephone number as the list prints it, or `null` when the list had no number or a personal mobile. |
| `address` | object | `street`, `suburb`, `state` (`NSW` on every row) and `postcode` (text). |
| `location` | object | `latitude` and `longitude` of the ABS suburb or postal-area centre, or both `null` when no point was matched. |
| `geoq` | string | `suburb`, `postcode`, or `null` when there is no point. |
| `source` | string | Credit line for the NSW Health list and the ABS map points, including the not-endorsed note. |
| `source_as_of` | string | Date the NSW Health page gives as current, `2026-11-18`. |

## Data notes

* The records are the authorised yellow fever vaccination clinics on the NSW Health page current as at 18 November 2026. The live table had 698 rows. Two exact extra copies were dropped (Batemans Bay Medical Centre at 26-28 Pacific Street, Batemans Bay 2536, and Medicure Centre at 315 Chapel Road South, Bankstown 2200), leaving 696.
* East Corrimal Medical Centre was published with postcode 2158. Australia Post lists EAST CORRIMAL and CORRIMAL EAST as delivery area 2518, and Corrimal Family Medical in the same list already uses 2518, so only that East Corrimal row was changed to 2518. Postcode 2158 remains on Dural Medical Centre, where it is correct.
* Six clinics had no phone in the list; those phones are `null`. The mobile on Dr Kate Clowes was treated as personal and is also `null`. Eight practice names that include a doctor's name are kept as business names.
* Trailing commas were removed from three suburb values (Belrose, Eveleigh, Marsden Park). Published spelling is otherwise kept.
* Pennant Hills Medical Centre at 8/2 Hillcrest Road, 2120 appears twice, with phones (02) 6922 6144 and (02) 9484 1359. Both rows are kept. Taylor Square Private Clinic at 393 Bourke Street, 2010 appears twice with the same phone, once as Surry Hills and once as Darlinghurst; both rows are kept.
* Norfolk Island Health and Residential Aged Care Service is in the NSW Health list and is kept. `address.state` is still `NSW`, as specified for this extract. Its map point comes from the ABS Other Territories suburb layer.
* Map points come from the ABS ASGS Edition 3 (2021) official point layers for Suburbs and Localities and Postal Areas (CC BY 4.0). A suburb name is matched first. Where two NSW suburbs share a name, the point closest to the row's postal-area centre is used. If there is no suburb match, the postal-area point is used. 693 rows are `geoq=suburb`, 1 is `geoq=postcode` (Goodhealth Greenhills, 2323), and 2 have no point (Macquarie University 2109 and University of Sydney 2006). The points are centres, not clinic door locations.
* This is a snapshot of the page current as at 18 November 2026, the `source_as_of` value. Check [the NSW Health list](https://www.health.nsw.gov.au/immunisation/Pages/yellow-fever-clinics.aspx) before relying on a record.

## Examples

The two clinics in postcode 2518, including East Corrimal Medical Centre after the published 2158 typo was corrected. This call returns 2 records:

```bash
curl -sS -A 'Mozilla/5.0' -G 'https://api.jael.ee/JLEE/au_nsw_yellow_fever_clinics' --data-urlencode 'address[postcode]=2518'
```

```json
[
  {
    "__id": 176,
    "practice": "Corrimal Family Medical",
    "phone": "(02) 4285 1110",
    "address": {
      "street": "69 Railway Street",
      "suburb": "Corrimal",
      "state": "NSW",
      "postcode": "2518"
    },
    "location": {
      "latitude": -34.369903,
      "longitude": 150.888571
    },
    "geoq": "suburb",
    "source": "NSW Health yellow fever vaccination clinics, Creative Commons Attribution 4.0 International (CC BY 4.0). © State of New South Wales NSW Ministry of Health. For current information go to https://www.health.nsw.gov.au. Map points: ABS ASGS Edition 3 (2021) Suburbs and Localities or Postal Areas official point layers, CC BY 4.0. This API is not endorsed by NSW Health. No NSW Government logos are used.",
    "source_as_of": "2026-11-18"
  },
  {
    "__id": 206,
    "practice": "East Corrimal Medical Centre",
    "phone": "(02) 4284 4677",
    "address": {
      "street": "Shop 1 17-19 Murray Road",
      "suburb": "East Corrimal",
      "state": "NSW",
      "postcode": "2518"
    },
    "location": {
      "latitude": -34.377476,
      "longitude": 150.911654
    },
    "geoq": "suburb",
    "source": "NSW Health yellow fever vaccination clinics, Creative Commons Attribution 4.0 International (CC BY 4.0). © State of New South Wales NSW Ministry of Health. For current information go to https://www.health.nsw.gov.au. Map points: ABS ASGS Edition 3 (2021) Suburbs and Localities or Postal Areas official point layers, CC BY 4.0. This API is not endorsed by NSW Health. No NSW Government logos are used.",
    "source_as_of": "2026-11-18"
  }
]
```

The clinic on Norfolk Island, found with a longitude range. `phone` is `null` because the list had no number. This call returns 1 record:

```bash
curl -sS -A 'Mozilla/5.0' -G 'https://api.jael.ee/JLEE/au_nsw_yellow_fever_clinics' --data-urlencode 'location[longitude]=167..168'
```

```json
[
  {
    "__id": 445,
    "practice": "Norfolk Island Health and Residential Aged Care Service (NIHRACS)",
    "phone": null,
    "address": {
      "street": "Grassy Road",
      "suburb": "Norfolk Island",
      "state": "NSW",
      "postcode": "2899"
    },
    "location": {
      "latitude": -29.029185,
      "longitude": 167.958294
    },
    "geoq": "suburb",
    "source": "NSW Health yellow fever vaccination clinics, Creative Commons Attribution 4.0 International (CC BY 4.0). © State of New South Wales NSW Ministry of Health. For current information go to https://www.health.nsw.gov.au. Map points: ABS ASGS Edition 3 (2021) Suburbs and Localities or Postal Areas official point layers, CC BY 4.0. This API is not endorsed by NSW Health. No NSW Government logos are used.",
    "source_as_of": "2026-11-18"
  }
]
```

## Data source

NSW Health, Yellow fever vaccination clinics, [current as at 18 November 2026](https://www.health.nsw.gov.au/immunisation/Pages/yellow-fever-clinics.aspx). Licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) licence. Credit: © State of New South Wales NSW Ministry of Health. For current information go to https://www.health.nsw.gov.au. Map points: © Commonwealth of Australia (Australian Bureau of Statistics) 2021, Australian Statistical Geography Standard (ASGS) Edition 3, Suburbs and Localities and Postal Areas official point layers, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This data was changed from the source as described in the notes above. This API is not endorsed by NSW Health or the NSW Ministry of Health. No NSW Health or NSW Government logos or the Coat of Arms are used.
