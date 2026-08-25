# Montréal Road Collision Safety Analysis

*Spatial, Temporal, and Severity Patterns in Montréal Road Collisions*

## Overview

This portfolio project analyzes 218,272 road collisions recorded on the Island of Montréal from 2012 through 2021. The analysis focuses on when collisions occurred, where historical concentrations were recorded, how severe outcomes differed from overall frequency, and where pedestrian and cyclist collisions were concentrated.

The spatial results identify high-collision locations, not the locations with the highest individual collision risk. Traffic volumes and other exposure measures are not included in the supplied data.

## Questions

- How did recorded collision frequency and severity vary by year, month, weekday, and hour?
- Where were overall and severe collisions concentrated?
- Did the areas with the most collisions also have the most severe collisions?
- How did pedestrian and cyclist collision patterns differ?
- What do the available lighting, weather, road-surface, and speed-limit fields support?

## Data

The project uses the Ville de Montréal open dataset [Collisions routières](https://donnees.montreal.ca/dataset/collisions-routieres), its official variable documentation, and the supplied official intersection-analysis polygon layer.

The collision table contains one record per collision and covers 2012–2021. Raw files are not committed because the CSV and GeoJSON are large and duplicate the same collision records. See [data/README.md](data/README.md) for the expected filenames and setup.

## Tools

- Python and Jupyter Notebooks
- pandas and NumPy
- GeoPandas, Shapely, Pyogrio, and PyProj
- Matplotlib and Seaborn

## Methodology

The notebooks follow a single reproducible workflow:

**Data understanding → cleaning → temporal analysis → severity analysis → spatial aggregation → hotspot comparison → pedestrian/cyclist analysis → Power BI exports**

Severe collisions are the source dataset's `Mortel` and `Grave` categories. Pedestrian and cyclist flags use the union of the relevant collision-genre, vehicle-involvement, and victim fields. Spatial analysis keeps road-attached records with complete coordinates, geolocation quality A/B, and precision 1/2. When a point falls in overlapping official polygons, it is assigned to the containing polygon with the nearest centroid to avoid double counting.

Full details are in [docs/methodology.md](docs/methodology.md).

## Key Findings

- The dataset contains **218,272** recorded collisions. **2,049 (0.94%)** were fatal or serious-injury collisions, including **263 fatal collisions**.
- Annual recorded collisions fell from **31,652 in 2012** to **14,210 in 2021**. The sharp 2014 change and the 2020–2021 period should not be interpreted as exposure-adjusted safety improvement without additional reporting and travel-volume context.
- The highest recorded count among known hours occurred from **16:00–16:59** with **15,605 collisions**. The highest severe share occurred from **01:00–01:59** at **1.98%**, showing that peak frequency and peak severity proportion occurred at different times.
- Only **3 of the top 20** overall collision areas also appeared in the top 20 severe-collision areas. The area-level Spearman correlation between total and severe counts was **0.365**, so the two rankings describe related but distinct priorities.
- The analysis identified **12,533 pedestrian collisions** and **8,827 cyclist collisions**. Severe outcomes represented **7.80%** of pedestrian collisions and **3.51%** of cyclist collisions.
- The pedestrian and cyclist hotspot rankings were spatially distinct: each shared only **1 of 20** areas with the overall top-20 list, and their own top-20 lists had **no areas in common**.

## Selected Visualizations

### Recorded collision trend

![Annual recorded collision trend](outputs/figures/annual_collision_trend.png)

### Overall collision concentrations

![Overall collision hotspot map](outputs/maps/overall_collision_hotspots_improved.png)

### Severe collision concentrations

![Severe collision hotspot map](outputs/maps/severe_collision_hotspots_improved.png)

### Pedestrian and cyclist patterns

![Pedestrian and cyclist temporal patterns](outputs/figures/pedestrian_cyclist_temporal_patterns.png)

## Dashboard

A polished three-page dashboard built with Streamlit and Plotly provides an interactive exploration of Montreal collision patterns from 2012–2021. It includes collision trends and KPIs, spatial hotspot and intersection analysis, and comparisons of severity across lighting, weather, road-surface, and speed-limit conditions. Users can apply filters, explore maps and rankings, and compare overall, severe, pedestrian, and cyclist collisions. 

## Limitations

- Historical collision counts do not measure risk without traffic, pedestrian, or cyclist exposure data.
- The official geolocation process is automated and may contain positional errors; quality filters reduce but do not eliminate this issue.
- Only 130,025 collisions were assigned to an official intersection analysis area after quality screening and point-in-polygon matching. Citywide totals retain all records.
- The polygon layer contains `OBJECTID` values but no reliable street or intersection names.
- Several contextual fields are incomplete. Speed limit is missing or unspecified for about 37% of records.
- The source geolocation documentation notes that collisions on the freeway network are excluded.
- Changes in reporting, travel activity, or data coverage may affect comparisons over time, particularly the 2014 change and the pandemic period.

## Repository Structure

```text
data/          readme
notebooks/     seven ordered Jupyter notebooks
outputs/       figures, maps, and analysis tables
docs/          methodology, data dictionary
```

## How to Run

1. Clone the repository and place the source files listed in [data/README.md](data/README.md) under `data/raw/`.
2. Create a virtual environment and install the requirements:

   ```bash
   python -m venv .venv
   .venv/Scripts/activate
   pip install -r requirements.txt
   ```

   On macOS or Linux, activate with `source .venv/bin/activate`.

3. Run the notebooks in numeric order from the repository root. Each notebook uses relative paths and writes its outputs to the documented folders.

## License

Code and documentation are available under the [MIT License](LICENSE). Source data remains subject to the Ville de Montréal open-data terms.
