# Data dictionary: UK Flood Areas (England)

File: `flood-areas.csv` (UTF-8, comma-separated, header row, RFC 4180 quoting). One row per flood area, sorted by `fwd_code`.
Source: Environment Agency flood-monitoring API, floodAreas. Licence: Open Government Licence v3.0 (see LICENCE-OGL.md).

| Column | Type | Example | Description |
|---|---|---|---|
| fwd_code | text | 053FWFPUWI06 | Environment Agency flood area code (the API's fwdCode). Unique, never empty. |
| area_type | text | flood warning area | Derived by UK Datasets: `flood warning area` when the source links a parent flood watch area, otherwise `flood watch area`. |
| label | text | Watercourses in the Lincoln area | Area name as published. Never empty. |
| description | text | Areas near the River Witham... | Published description of the area. May be empty. |
| county | text | Lincolnshire | County as published; may list several. May be empty. |
| ea_area | text | Lincs and Northants | Environment Agency area name. May be empty. |
| river_or_sea | text | River Witham, Sincil Dyke | Rivers or sea the area relates to; the source truncates long values. May be empty. |
| lat | number | 53.22002 | Latitude of the area centre (WGS84). May be empty. |
| long | number | -0.55462 | Longitude of the area centre (WGS84). May be empty. |
| quick_dial | text | 307044 | Floodline quick dial number. May be empty. |
| flood_watch_area_code | text | 053WAF113LWA | fwd_code of the parent flood watch area. Empty for watch areas. |

Area boundaries (polygons) are not included; they are available from the source API. The source is a beta service, so codes and names can change.
`source.json` records the snapshot date and row count. The free sample has the same columns and the first 20 rows.
