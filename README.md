# Netflix Data Analysis Backend

Production-style Python backend for cleaning and analyzing the Netflix titles dataset and exporting dashboard-ready CSV outputs for Power BI or Tableau.

## What It Does

- Loads the Netflix titles CSV dataset.
- Validates the expected schema and adds safe defaults for optional missing columns.
- Cleans missing values, duplicate rows, duplicate `show_id` records, dates, years, ratings, and durations.
- Repairs known Netflix dataset issues where duration values appear in the `rating` column.
- Creates reusable summary tables for content type, genres, countries, ratings, release years, duration, and monthly/yearly trends.
- Exports normalized bridge tables for BI models.
- Writes data quality reports and key metrics.

## Project Structure

```text
.
|-- data/
|   |-- raw/
|   |   `-- netflix_titles_sample.csv
|   `-- processed/
|-- docs/
|   `-- dashboard_data_dictionary.md
|-- outputs/
|   |-- dashboard/
|   |-- reports/
|   `-- summaries/
|-- src/
|   `-- netflix_analysis/
|-- tests/
|-- pyproject.toml
|-- requirements.txt
`-- run_pipeline.py
```

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Pandas and NumPy are the only runtime dependencies.

## Add The Real Dataset

Place the Kaggle-style Netflix dataset at:

```text
data/raw/netflix_titles.csv
```

Expected columns:

```text
show_id, type, title, director, cast, country, date_added, release_year, rating, duration, listed_in, description
```

The repository includes `data/raw/netflix_titles_sample.csv` only to verify the pipeline and output contracts.

## Run

Run against the real dataset:

```powershell
python run_pipeline.py
```

Run against the included sample:

```powershell
python run_pipeline.py --input data/raw/netflix_titles_sample.csv
```

## Main Outputs

Processed dataset:

```text
data/processed/cleaned_netflix_titles.csv
```

Dashboard tables:

```text
outputs/dashboard/dashboard_titles.csv
outputs/dashboard/title_genres.csv
outputs/dashboard/title_countries.csv
outputs/dashboard/title_cast.csv
outputs/dashboard/title_directors.csv
outputs/dashboard/date_added_dimension.csv
```

Summary tables:

```text
outputs/summaries/content_type_summary.csv
outputs/summaries/genre_summary.csv
outputs/summaries/country_summary.csv
outputs/summaries/rating_summary.csv
outputs/summaries/release_year_summary.csv
outputs/summaries/release_decade_summary.csv
outputs/summaries/yearly_added_trend.csv
outputs/summaries/monthly_added_trend.csv
outputs/summaries/movie_duration_distribution.csv
outputs/summaries/tv_season_distribution.csv
outputs/summaries/duration_statistics.csv
outputs/summaries/genre_by_type_summary.csv
outputs/summaries/country_by_type_summary.csv
outputs/summaries/rating_by_type_summary.csv
outputs/summaries/key_metrics.json
```

Quality reports:

```text
outputs/reports/cleaning_summary.csv
outputs/reports/missing_values_report.csv
outputs/reports/data_dictionary.csv
outputs/reports/run_manifest.json
```

## BI Connection Notes

Power BI or Tableau can connect directly to the CSV files in `outputs/dashboard` and `outputs/summaries`.

Recommended relationships:

- `dashboard_titles.show_id` to `title_genres.show_id`
- `dashboard_titles.show_id` to `title_countries.show_id`
- `dashboard_titles.show_id` to `title_cast.show_id`
- `dashboard_titles.show_id` to `title_directors.show_id`
- `dashboard_titles.date_added` to `date_added_dimension.date`

Use `outputs/summaries` for pre-aggregated visuals and `outputs/dashboard` for interactive slicing.

## Frontend Dashboard

The project includes a static dashboard frontend in `frontend/`.

Run the backend first:

```powershell
python run_pipeline.py
```

Start a local static server from the project root:

```powershell
python -m http.server 8000
```

Open:

```text
http://localhost:8000/frontend/
```

The frontend reads the generated CSV and JSON files directly from `outputs/`.

