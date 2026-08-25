# Analysis Data Dictionary

The source documentation PDFs in `data/raw/` remain the authority for the original French variables. This document describes the principal fields created or retained in `data/processed/collisions_clean.csv`.

| Field | Type | Description |
|---|---|---|
| `collision_id` | text | Unique source collision identifier (`NO_SEQ_COLL`). |
| `collision_date` | date | Collision date parsed from `DT_ACCDN`. |
| `year` | integer | Calendar year. |
| `month` | integer | Calendar month number, 1–12. |
| `month_name` | text | English month name. |
| `day_number` | integer | Monday = 1 through Sunday = 7. |
| `day_of_week` | text | English weekday name. |
| `hour` | nullable integer | Starting hour of the source one-hour interval; missing when unspecified. |
| `time_period` | text | Overnight, morning peak, midday, evening peak, evening, or unknown. |
| `weekday_weekend` | text | Weekday or Weekend. |
| `season` | text | Meteorological season derived from month. |
| `severity_original` | text | Exact French severity category from the source. |
| `severity` | text | English severity label. |
| `severe_collision` | Boolean | True for `Mortel` or `Grave`. |
| `fatal_collision` | Boolean | True for `Mortel`. |
| `pedestrian_collision` | Boolean | Genre 32 or at least one pedestrian victim. |
| `cyclist_collision` | Boolean | Genre 33, at least one bicycle involved, or at least one cyclist victim. |
| `vehicles_involved` | integer | Number of vehicles involved. |
| `deaths` | integer | Deaths within 30 days. |
| `serious_injuries` | integer | Seriously injured victims. |
| `minor_injuries` | integer | Slightly injured victims. |
| `total_victims` | integer | Total recorded victims. |
| `pedestrian_victims` | integer | Recorded pedestrian victims. |
| `cyclist_victims` | integer | Recorded cyclist victims. |
| `collision_genre_code` | nullable number | Documented first physical event / collision genre code. |
| `lighting` | text | Readable lighting category; missing codes are `Unknown`. |
| `weather` | text | Readable weather category; missing codes are `Unknown`. |
| `road_surface` | text | Readable road-surface category; missing codes are `Unknown`. |
| `speed_limit_kmh` | nullable number | Documented speed limit; source value 0 is treated as unspecified. |
| `x_epsg32188`, `y_epsg32188` | nullable number | Projected coordinates used for the spatial join. |
| `longitude`, `latitude` | nullable number | WGS84 coordinates supplied in the source. |
| `geolocation_quality` | text | Official quality rating A, B, or C. |
| `geolocation_precision` | integer | Official precision rating 1–4. |
| `detached_from_road` | text | Whether the point is detached from the road network (`O`/`N`). |
| `intersection_imprecision` | text | Official complex-intersection imprecision flag (`O`/`N`). |
| `spatial_eligible` | Boolean | True when the record meets the documented spatial-quality criteria. |

## Intersection summary

`outputs/tables/intersection_analysis_summary.csv` and `data/powerbi/dim_analysis_area.csv` contain:

| Field | Description |
|---|---|
| `analysis_area_id` | Stable label formed as `IA-` plus official `OBJECTID`. |
| `OBJECTID` | Official polygon identifier. |
| `total_collisions` | Assigned collision count. |
| `severe_collisions` | Assigned fatal or serious-injury collision count. |
| `severe_share` | Severe collisions divided by total collisions in the area. |
| `pedestrian_collisions` | Assigned pedestrian collision count. |
| `pedestrian_share` | Pedestrian collisions divided by total collisions. |
| `cyclist_collisions` | Assigned cyclist collision count. |
| `cyclist_share` | Cyclist collisions divided by total collisions. |
| `centroid_longitude`, `centroid_latitude` | WGS84 polygon-centroid coordinates for mapping. |

Shares are blank for polygons with no assigned collisions.
