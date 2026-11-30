# Hong Kong International Schools

![access non-commercial](https://img.shields.io/badge/access-non--commercial-orange) ![format JSON](https://img.shields.io/badge/format-JSON-blue) ![method GET](https://img.shields.io/badge/method-GET-informational) ![records 77](https://img.shields.io/badge/records-77-lightgrey) ![updated 2026-11-30](https://img.shields.io/badge/updated-2026--11--30-orange)

International schools in Hong Kong listed by the Education Bureau: 77 campus and stream pages from 53 schools, with English and Traditional Chinese names and addresses, district, curriculum, language, school level, 2026/27 yearly fee range in HK$, phone, website and map coordinates. `district` must be in every call. Use `district=*` to list all 77 rows.

## Terms of use

This API republishes information from the [Education Bureau, HKSAR Government](https://internationalschools.edb.gov.hk/en/), with the Bureau's written permission dated 30 November 2026. Use is non-commercial only. The Bureau may withdraw permission at any time. The facts are unchanged from the Bureau's lists. Check details with the school or the Bureau before you rely on a record. See the Education Bureau [Important Notices](https://internationalschools.edb.gov.hk/en/important-notices.html). The Education Bureau does not endorse this API. Do not use the Bureau's logo or trademarks beyond naming the source.

## Endpoint

| | |
|---|---|
| Base URL | `https://api.jael.ee/JLEE/` |
| API URL | `https://api.jael.ee/JLEE/hk_international_schools` |
| Method | `GET` |
| Authentication | None. No API key is required. Use is non-commercial only; see [Terms of use](#terms-of-use). |
| Response | JSON array, one object per campus or stream. All matches are returned. |

## Query parameters

Required: 1 field (`district`). Optional: 14 fields. Disallowed: 5 fields.

`district` must be in every call. Use `district=*` to list all 77 rows. Disallowed means the field is returned in the output but cannot be used as a filter. A filter on a disallowed field returns HTTP 400.

| Parameter | Filter | Wildcard | Range | Description |
|---|---|---|---|---|
| `district` | Required | Yes | No | Hong Kong district where the campus sits: `Southern` (15), `Kowloon City` (12), `Eastern` (11), `Central and Western` (7), `Tai Po` (6), `Wan Chai` (5), `Sai Kung` (5), `Kwun Tong` (5), `Islands` (4), `Sham Shui Po` (2), `Sha Tin` (2), `Tuen Mun` (1), `North` (1) or `Tsuen Wan` (1). Wildcards work, so `district=*` lists all 77 rows and `district=Sha*` returns 4 (Sha Tin and Sham Shui Po). |
| `school_id` | Optional | No | No | Education Bureau school page id, as text, such as `7` or `105`. Matches one campus or stream page at `https://internationalschools.edb.gov.hk/en/schools/{id}.html`. 77 distinct values. Exact match. |
| `name` | Optional | Yes | No | School name in English, including the campus or stream in brackets where the school has more than one, such as `American International School` or `*(ESF)*` (15). Wildcards work, for example `*American*` (2). Never blank. |
| `name_zh` | Optional | Yes | No | School name in Traditional Chinese as the Education Bureau lists it, such as `*國際*` (45). Null on 7 rows, where the Bureau shows no Chinese name. Wildcards work. |
| `region` | Optional | No | No | Exact region: `Hong Kong Island` (38), `Kowloon` (19) or `New Territories` (20). |
| `address[street]` | Optional | Yes | No | Campus street address in English, such as `*Kowloon Tong*` (7). Wildcards work. Never blank. Bracket parameters need `curl -g` or `--data-urlencode`. |
| `address[street_zh]` | Optional | Yes | No | Campus street address in Traditional Chinese, such as `*九龍塘*`. Wildcards work. Never blank. |
| `curriculum` | Optional | Yes | No | Curricula as short comma-separated tokens, for example `IB, British` or `American, IB`. Use a wildcard to match one token, such as `*IB*` (39) or `*British*` (33). Exact `curriculum=IB` returns the 17 rows whose only token is IB. Tokens used: IB (39), British (33), American (8), IPC (5), Canadian (4), French (4), Montessori (4), School own curriculum (2), German (2), Singapore (2), Australian (1), Japanese (1), Korean (1). |
| `language` | Optional | Yes | No | Main language of instruction as the Education Bureau states it. Exact `language=English` returns 57. `language=*Putonghua*` returns 11. Other values: French (4), German (2), `English, Chinese (Mandarin)` (1), Japanese (1), Korean (1). |
| `levels` | Optional | No | No | Exact education stage: `Primary and Secondary` (44), `Primary` (22) or `Secondary` (11). |
| `gender` | Optional | No | No | Exact student gender policy. Every row is `Co-ed`. |
| `fee_min` | Optional | No | Yes | Lowest approved yearly school fee for 2026/27 in HK$, a whole number from 68520 to 300300. Use a range, for example `fee_min=100000..150000` (21). |
| `fee_max` | Optional | No | Yes | Highest approved yearly school fee for 2026/27 in HK$, a whole number from 81240 to 359200. Use a range, for example `fee_max=300000..400000` (1). |
| `location[latitude]` | Optional | No | Yes | Campus latitude in decimal degrees (WGS 84), from 22.2194 to 22.53617, taken from the Education Bureau school page map. No blanks. Use a range, for example `location[latitude]=22.2..22.3` (43). |
| `location[longitude]` | Optional | No | Yes | Campus longitude in decimal degrees (WGS 84), from 113.93247 to 114.27472. No blanks. Use a range, for example `location[longitude]=114.2..114.3` (23). |
| `fee_note` | Disallowed | No | No | Which Education Bureau source the fee range comes from (the Private School List as at 15 October 2026, or the school page). Not filterable. |
| `phone` | Disallowed | No | No | School telephone number in Hong Kong, 8 digits as text with a space, such as `2336 3812`. Two numbers are separated by a semicolon. Not filterable. |
| `website` | Disallowed | No | No | School website as listed by the Education Bureau. Not filterable. |
| `source` | Disallowed | No | No | Credit line, the same on every row. Not filterable. |
| `updated` | Disallowed | No | No | Date the row was last checked, YYYY-MM-DD text. Every row is `2026-11-30`. Not filterable. |

* Parameters are combined with AND. Text matches ignore case. See [How filters work](../../README.md#how-filters-work) for the wildcard and range syntax. Chinese text in a URL must be percent encoded. With curl, use `-G --data-urlencode`.

## Response fields

Street addresses are nested under `address`. Latitude and longitude are nested under `location`. `fee_min` and `fee_max` are whole numbers. `school_id` and `updated` stay text. Blank `name_zh` values are returned as `null`.

| Field | Type | Description |
|---|---|---|
| `school_id` | string | Education Bureau school page id, such as `14`. |
| `name` | string | School name in English, including the campus or stream where the school has more than one. |
| `name_zh` | string | School name in Traditional Chinese as listed by the Education Bureau, or `null` where none is listed. |
| `district` | string | Hong Kong district where the campus sits. |
| `region` | string | `Hong Kong Island`, `Kowloon` or `New Territories`. |
| `address` | object | `street` and `street_zh`, the campus street address in English and Traditional Chinese. |
| `curriculum` | string | Curricula the school teaches, as short comma-separated tokens, for example `IB, British`. |
| `language` | string | Main language of instruction as stated by the Education Bureau. |
| `levels` | string | Education stage: `Primary`, `Secondary`, or `Primary and Secondary`. |
| `gender` | string | Student gender policy (`Co-ed` for every school in this list). |
| `fee_min` | integer | Lowest approved yearly school fee for 2026/27 in HK$. |
| `fee_max` | integer | Highest approved yearly school fee for 2026/27 in HK$. |
| `fee_note` | string | Which Education Bureau source the fee range comes from. |
| `phone` | string | School telephone number in Hong Kong (8 digits, as text). |
| `website` | string | School website address. |
| `location` | object | `latitude` and `longitude` in decimal degrees (WGS 84), from the Education Bureau school page map. |
| `source` | string | Credit line for the Education Bureau, with the non-commercial use note. |
| `updated` | string | Date the row was last checked, `2026-11-30`. |

Notes: the Education Bureau lists 53 schools as 77 pages, one per campus, and one per stream where a campus runs two streams (for example the English and French streams of Lycée Français International). Curriculum tokens are a short form of the Bureau's curriculum text. Fees are a yearly range and can differ by grade. Where a school is on the Education Bureau Private School List (as at 15 October 2026), that approved range is used, except that a later figure on the school page is kept when the list itself says to refer to the webpage for the latest approved fee. "Lyc'ee Francais" on the site is stored as "Lycée Français", and the typo "Japnese" is stored as "Japanese". Map points come from the Bureau page, not from a separate geocoder. `name_zh` is null for seven schools that have no Chinese name on the Traditional Chinese page.

## Examples

The one international school campus in Tuen Mun. This call returns 1 row:

```bash
curl -sS -A 'Mozilla/5.0' -G 'https://api.jael.ee/JLEE/hk_international_schools' --data-urlencode 'district=Tuen Mun'
```

```json
[
  {
    "school_id": "14",
    "name": "Harrow International School Hong Kong",
    "name_zh": "哈羅香港國際學校",
    "district": "Tuen Mun",
    "region": "New Territories",
    "address": {
      "street": "38 Tsing Ying Road, Tuen Mun, New Territories",
      "street_zh": "新界屯門青盈路38號"
    },
    "curriculum": "British",
    "language": "English",
    "levels": "Primary and Secondary",
    "gender": "Co-ed",
    "fee_min": 208964,
    "fee_max": 248155,
    "fee_note": "2026/27 approved annual school fee range (EDB Private School List, as at 15 October 2026)",
    "phone": "2824 9099",
    "website": "https://www.harrowhongkong.hk",
    "location": {
      "latitude": 22.37627,
      "longitude": 113.99138
    },
    "source": "Education Bureau, HKSAR Government, https://internationalschools.edb.gov.hk/en/. Used with permission for non-commercial use; check details with the school or the Bureau.",
    "updated": "2026-11-30"
  }
]
```

English Schools Foundation campuses, using a wildcard on the name. This call returns 15 rows:

```bash
curl -sS -A 'Mozilla/5.0' -G 'https://api.jael.ee/JLEE/hk_international_schools' --data-urlencode 'district=*' --data-urlencode 'name=*(ESF)*' | jq -r '.[].name'
```

```text
(ESF) Beacon Hill School
(ESF) Bradbury School
(ESF) Clearwater Bay School
(ESF) Glenealy School
(ESF) Island School
(ESF) Jockey Club Sarah Roe School
(ESF) Kennedy School
(ESF) King George V School
(ESF) Kowloon Junior School
(ESF) Peak School
(ESF) Quarry Bay School
(ESF) Shatin College
(ESF) Shatin Junior School
(ESF) The South Island School
(ESF) West Island School
```

Schools whose highest 2026/27 yearly fee is at least HK$300,000. This call returns 1 row, Chinese International School, with `fee_max` 359200:

```bash
curl -sS -A 'Mozilla/5.0' -G 'https://api.jael.ee/JLEE/hk_international_schools' --data-urlencode 'district=*' --data-urlencode 'fee_max=300000..400000'
```

A wildcard on the Chinese name. This call returns 45 rows, and the first three names are:

```bash
curl -sS -A 'Mozilla/5.0' -G 'https://api.jael.ee/JLEE/hk_international_schools' --data-urlencode 'district=*' --data-urlencode 'name_zh=*國際*' | jq -r '.[0:3][].name_zh'
```

```text
美國國際學校
香港澳洲國際學校
香港加拿大國際學校
```

Campuses in a box on Hong Kong Island, using ranges on latitude and longitude. This call returns 13 rows, and the first three are Carmel School (Shau Kei Wan Campus), DSC International School and Hong Kong International School (Repulse Bay Campus):

```bash
curl -sS -A 'Mozilla/5.0' -g -G 'https://api.jael.ee/JLEE/hk_international_schools' --data-urlencode 'district=*' --data-urlencode 'location[latitude]=22.2..22.3' --data-urlencode 'location[longitude]=114.2..114.3'
```

## Data source

The rows come from the Education Bureau [International Schools in Hong Kong](https://internationalschools.edb.gov.hk/en/) website and from the Bureau's Private School List (International Schools), as at 15 October 2026, checked again on 30 November 2026. English and Traditional Chinese names and addresses, district, curriculum, language, levels, gender, phone, website, fees and map coordinates are taken from those Bureau sources. The list is republished with permission, for non-commercial use only, as set out in [Terms of use](#terms-of-use).

Credit line: Education Bureau, HKSAR Government, https://internationalschools.edb.gov.hk/en/. Used with permission for non-commercial use; check details with the school or the Bureau.

[Back to the API list](../../README.md)
