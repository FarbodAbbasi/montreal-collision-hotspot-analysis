# Data Setup

The analysis uses the Ville de Montréal open dataset [Collisions routières](https://donnees.montreal.ca/dataset/collisions-routieres) and a supplied official intersection-analysis polygon layer.

Place these files under `data/raw/`:

```text
data/raw/
    collisions_routieres.csv
    dictionnaire_travail_donnee_ouverte.pdf
    rapports-accident-documentation.pdf
    polygone_analyse/
        Polygone_analyse.cpg
        Polygone_analyse.dbf
        Polygone_analyse.prj
        Polygone_analyse.shp
        Polygone_analyse.shx
```

The supplied `collisions_routieres.geojson` contains the same collision records and is not required by the notebooks. It is intentionally ignored to avoid keeping duplicate large raw datasets in Git.

Run `notebooks/02_data_cleaning.ipynb` to create `data/processed/collisions_clean.csv`. Run the remaining notebooks in order to create the maps, and tables.

Raw and large generated collision tables are excluded from Git. Their folder structure is retained so another user can download the source data and reproduce the analysis.

The Ville de Montréal remains the source and owner of the open data. Review the dataset page for current licensing and update information.
