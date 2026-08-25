# Methodology

## Scope

The analysis uses the supplied Montréal collision records from 1 January 2012 through 31 December 2021. One row represents one collision and `NO_SEQ_COLL` is unique across all 218,272 records.

The project describes recorded collision frequency, outcome severity, timing, available environmental context, and historical spatial concentration. It does not estimate causal effects or exposure-adjusted collision risk.

## Cleaning

The raw CSV remains unchanged. The cleaning notebook:

- parses `DT_ACCDN` as a date;
- extracts the starting hour from the one-hour `HEURE_ACCDN` interval and leaves `Non précisé` as missing;
- derives year, month, weekday, weekday/weekend, time period, and meteorological season;
- preserves the original French severity category and adds an English label;
- maps documented lighting, weather, and road-surface codes to readable categories;
- treats speed value 0 as unspecified and retains documented values from 10 to 100 km/h;
- creates explicit severe, pedestrian, cyclist, and spatial-eligibility flags; and
- writes one analysis-ready record per collision to `data/processed/collisions_clean.csv`.

Missing environmental values are retained as `Unknown`. No values are imputed.

## Severity definition

The source data has five observed categories:

- `Mortel`
- `Grave`
- `Léger`
- `Dommages matériels seulement`
- `Dommages matériels inférieurs au seuil de rapportage`

The official documentation defines `Mortel` as a collision with at least one death within 30 days and `Grave` as a collision with no death and at least one hospitalized person or person kept under observation. The project classifies those two categories as severe.

This definition produces 2,049 severe collisions: 263 fatal and 1,786 serious-injury collisions. It is also consistent with the supplied death and serious-injury counts for every record.

## Pedestrian and cyclist definitions

A pedestrian collision is flagged when either:

- `CD_GENRE_ACCDN = 32` (collision with pedestrian), or
- `NB_VICTIMES_PIETON > 0`.

A cyclist collision is flagged when any of the following is true:

- `CD_GENRE_ACCDN = 33` (collision with cyclist);
- `nb_bicyclette > 0`; or
- `NB_VICTIMES_VELO > 0`.

The union is used because the fields do not overlap perfectly. This approach identifies collisions involving each road user rather than only collisions where a victim count was recorded.

## Temporal analysis

Annual, monthly, day-of-week, weekday/weekend, and hourly counts are calculated from all records. Hourly analysis excludes the 17,245 records whose hour is `Non précisé`.

Severe analysis reports both:

- severe collision count; and
- severe collision share, calculated as severe collisions divided by all collisions in the same group.

Counts and shares answer different questions. Neither is an exposure-adjusted rate.

## Environmental context

Lighting, weather, and road-surface fields have approximately 6% missing values and are analyzed with an explicit `Unknown` category. Speed limit is secondary because 37% of records are missing or unspecified.

For each condition, the notebooks compare total collision count with severe share. Categories with fewer than 200 records are retained in exported tables but omitted from the condition figure to avoid emphasizing unstable percentages.

## Spatial eligibility

The intersection analysis uses projected collision coordinates and official polygons in EPSG:32188. A collision is eligible when:

- `LOC_X` and `LOC_Y` are present;
- `LOC_COTE_QD` is A or B;
- `LOC_COTE_PD` is 1 or 2; and
- `LOC_DETACHEE = N`.

This produces 175,230 eligible point records. The criteria remove missing coordinates, the lowest quality/precision locations, centroid-coded locations, and records detached from the road network. The intersection-imprecision flag is retained rather than excluded because it identifies complex intersection geometry that remains relevant to interpretation.

## Point-in-polygon aggregation

One polygon with missing geometry is excluded and one invalid geometry is repaired before analysis. Points are joined to polygons using the `within` predicate.

Some official polygons overlap. The initial join gave multiple polygon matches to 1,122 collision points. Each of these points is assigned once using the following order:

1. shortest distance from the collision point to the containing polygon centroid;
2. smaller polygon area; and
3. lower `OBJECTID` as the final deterministic tie-break.

After assignment, 130,025 collisions fall within one official analysis area. The remaining eligible points lie outside the polygons. Unmatched records remain in citywide analyses but not intersection rankings.

## Hotspot methodology

For every analysis polygon, the project calculates:

- total collisions;
- severe collisions;
- pedestrian collisions;
- cyclist collisions; and
- the severe, pedestrian, and cyclist shares of total collisions.

Hotspots are ranked separately by each count. No combined safety score is created. The maps emphasize the highest-ranked areas and use official IDs because the polygon layer contains no names.

The comparison between overall and severe hotspots uses top-20 overlap and Spearman rank correlation. Pedestrian and cyclist rankings are compared with top-20 overlap.

