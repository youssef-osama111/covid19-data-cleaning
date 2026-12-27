# COVID-19 Data Analysis — Data Collection and Cleaning

Team project for a data analysis course. This repository is my stage of it: acquiring the source dataset, describing it, cleaning it, and documenting every decision so the next stages had a file they could trust.

## Dataset

[Our World in Data — COVID-19 dataset](https://covid.ourworldindata.org/data/owid-covid-data.csv)

The raw snapshot used here had 429,435 rows and 67 columns.

## What the notebook does

1. Loads the raw CSV and describes it: shape, column list, dtypes, missing-value map.
2. Selects the 13 fields the project needed (identifiers, cases, deaths, vaccinations, population).
3. Finds duplicate location-date records: 7,770 groups covering 15,540 rows. None of them had conflicting values, so they were merged with `groupby(['location','date']).first()`, which keeps the first non-missing value per column.
4. Drops aggregate entities (rows with no continent) and the four UK subnational regions, which would otherwise double-count against the United Kingdom.
5. Converts dates and checks for negative daily values.
6. Checks the data quality issues that matter for later analysis: missing values by column and by country, decreases in cumulative totals, and vaccination figures that exceed the population.
7. Exports `covid_cleaned.csv`.

## Result

396,268 rows × 13 columns, 239 locations, covering 2020-01-01 to 2024-08-14.

Columns:

`iso_code, continent, location, date, total_cases, new_cases, total_deaths, new_deaths, people_vaccinated, people_fully_vaccinated, people_vaccinated_per_hundred, people_fully_vaccinated_per_hundred, population`

The cleaned file is not stored in this repository. It is about 28 MB, and the notebook rebuilds it from the source in a few seconds, so the source and the steps are kept here instead of the output.

## Data quality findings (kept and documented, not silently fixed)

- The vaccination fields are missing for about 85% of rows.
- 19 decreases in cumulative cases and 12 in cumulative deaths. They were kept: they may be source revisions, and the notebook does not establish a cause.
- 286 records where `people_vaccinated` exceeds the population, and 231 for `people_fully_vaccinated`; the matching percentage columns go above 100 in the same rows.
- Five locations have no daily case or death values at all: Hong Kong, Macao, Northern Cyprus, Taiwan and Western Sahara.

Missing values stay missing. An unreported value is not a zero.

## Repository layout

```
01_Data_Acquisition.ipynb                          the collection and cleaning notebook
Data_Collection_and_Cleaning_Documentation.docx    written documentation for this stage
README.md                                          this file
```

## How to run

1. Download the OWID CSV from the link above.
2. Open `01_Data_Acquisition.ipynb` in Google Colab or Jupyter and run the cells in order. The upload cell asks for the raw CSV.
3. The last cells export `covid_cleaned.csv` and download it.

To use the result afterwards:

```python
import pandas as pd

df = pd.read_csv("covid_cleaned.csv")
df["date"] = pd.to_datetime(df["date"], errors="coerce")
```

## Scope

This repository covers data collection, description, processing and cleaning only. Exploratory analysis, visualisation, feature engineering, hypothesis testing, PCA and machine learning were other team members' stages and are not included here.
