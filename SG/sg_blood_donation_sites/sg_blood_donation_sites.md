# Singapore Blood Donation Sites

![status live](https://img.shields.io/badge/status-live-brightgreen) ![access public](https://img.shields.io/badge/access-public-brightgreen) ![format JSON](https://img.shields.io/badge/format-JSON-blue) ![method GET](https://img.shields.io/badge/method-GET-informational) ![records 5](https://img.shields.io/badge/records-5-lightgrey) ![updated 2026-12-08](https://img.shields.io/badge/updated-2026--12--08-orange)

The five permanent Health Sciences Authority (HSA) bloodbanks in Singapore with address, postal code, coordinates, closed days and opening hours as published in the October 2025 HSA dataset. Hours may have changed since, so check HSA before you go.

## Endpoint

| | |
|---|---|
| Base URL | `https://api.jael.ee/JLEE/` |
| API URL | `https://api.jael.ee/JLEE/sg_blood_donation_sites` |
| Method | `GET` |
| Authentication | None. The API is public. |
| Response | JSON array, one object per row |

## Query parameters

Required: none. Optional: 12 fields. Disallowed: 3 fields.

Disallowed means the field is returned in the output but cannot be used as a filter.

| Parameter | Filter | Wildcard | Range | Description |
|---|---|---|---|---|
| `name` | Optional | Yes | No | Bloodbank name, for example Bloodbank@Woodlands. |
| `operator` | Optional | No | No | Operator of the bloodbank. Always Health Sciences Authority. |
| `address[building]` | Optional | Yes | No | Building or centre that houses the bloodbank. |
| `address[street]` | Optional | Yes | No | House number and road name. |
| `address[level]` | Optional | No | No | Floor level as published, for example B1 or 05. |
| `address[unit]` | Optional | No | No | Unit number or unit range as published. Blank for the HSA building. |
| `address[postal_code]` | Optional | No | No | Six digit Singapore postal code. |
| `location[latitude]` | Optional | No | Yes | Latitude in decimal degrees (WGS84). |
| `location[longitude]` | Optional | No | Yes | Longitude in decimal degrees (WGS84). |
| `closed_days` | Optional | Yes | No | Weekday the bloodbank is closed, plus public holidays. |
| `hours_as_of` | Optional | No | Yes | Date the opening hours were last edited at the source. |
| `source_updated` | Optional | No | Yes | Date the source dataset was last updated. |
| `address[city]` | Disallowed | No | No | Always Singapore. |
| `opening_hours` | Disallowed | No | No | Opening hours text as published in October 2025. May be out of date. |
| `source` | Disallowed | No | No | Source dataset and licence. |

* Parameters are combined with AND. Text matches ignore case. See [How filters work](../../README.md#how-filters-work) for the wildcard and range syntax.

Bracket parameters such as `location[latitude]` need `curl -g` (or `%5B` and `%5D`) so that curl does not read the brackets as a glob.

## Response fields

Nested objects are shown with dots, for example `address.street` is the `street` key inside the `address` object. `address.postal_code` is a number. `hours_as_of` and `source_updated` are ISO date-times.

| Field | Type | Description |
|---|---|---|
| `__id` | integer | Record number. |
| `name` | string | Bloodbank name, for example Bloodbank@Woodlands. |
| `operator` | string | Operator of the bloodbank. Always Health Sciences Authority. |
| `address.building` | string | Building or centre that houses the bloodbank. |
| `address.street` | string | House number and road name. |
| `address.level` | string | Floor level as published, for example B1 or 05. |
| `address.unit` | string | Unit number or unit range as published. Blank (`null`) for the HSA building. |
| `address.postal_code` | number | Six digit Singapore postal code, returned as a number. |
| `address.city` | string | Always Singapore. |
| `location.latitude` | number | Latitude in decimal degrees (WGS84). |
| `location.longitude` | number | Longitude in decimal degrees (WGS84). |
| `closed_days` | string | Weekday the bloodbank is closed, plus public holidays. |
| `opening_hours` | string | Opening hours text as published in October 2025. May be out of date. |
| `hours_as_of` | string | Date the opening hours were last edited at the source, returned as an ISO date-time. |
| `source` | string | Source dataset and licence. |
| `source_updated` | string | Date the source dataset was last updated, returned as an ISO date-time. |

## Example

Bloodbanks closed on Tuesday. This returns 2 rows, Bloodbank@Woodlands and Bloodbank@One Punggol.

```bash
curl -s "https://api.jael.ee/JLEE/sg_blood_donation_sites?closed_days=*Tue*"
```

Response (2 rows, first shown):

```json
[
  {
    "__id": 3,
    "name": "Bloodbank@Woodlands",
    "operator": "Health Sciences Authority",
    "address": {
      "building": "Woodlands Civic Centre",
      "street": "900 South Woodlands Drive",
      "level": "05",
      "unit": "07",
      "postal_code": 730900,
      "city": "Singapore"
    },
    "location": {
      "latitude": 1.435078,
      "longitude": 103.78662
    },
    "closed_days": "Tue and public holidays",
    "opening_hours": "Mon and Wed to Fri 12pm to 8pm; Sat and Sun 10am to 5pm; New Year Eve, Chinese New Year Eve and Christmas Eve 9am to 2pm",
    "hours_as_of": "2025-10-30T00:00:00+00:00",
    "source": "data.gov.sg Bloodbank locations (HSA), Singapore Open Data Licence v1.0",
    "source_updated": "2025-11-12T00:00:00+00:00"
  }
]
```

## Data source

Contains information from Bloodbank locations accessed 8 December 2026 from the Health Sciences Authority (HSA) via data.gov.sg, which is made available under the terms of the Singapore Open Data Licence version 1.0 (https://data.gov.sg/open-data-licence).

Community blood drives are not included.

[Back to all APIs](../../README.md)
