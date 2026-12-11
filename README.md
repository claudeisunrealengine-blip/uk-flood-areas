# UK Flood Areas (England, Environment Agency)

A tidy CSV of every flood warning and flood watch area published by the Environment Agency: code, name, county, EA area, rivers or sea, centre point and quick dial number.

- Rows: 4225. Snapshot date: 2026-12-11. Source: https://environment.data.gov.uk/flood-monitoring/id/floodAreas
- Columns: fwd_code, area_type, label, description, county, ea_area, river_or_sea, lat, long, quick_dial, flood_watch_area_code. See DATA-DICTIONARY.md.
- Files: flood-areas.csv (full pack), LICENCE-OGL.md, DATA-DICTIONARY.md, source.json.
- The free sample (flood-areas-sample.csv) holds the first 20 rows.
- Limits: England only; centre points, not boundaries; the source is a beta service and changes over time. This is reference data, not a live flood warning. For current warnings use https://check-for-flooding.service.gov.uk/

Contains public sector information licensed under the Open Government Licence v3.0. Contains Environment Agency information © Environment Agency and/or database right.
