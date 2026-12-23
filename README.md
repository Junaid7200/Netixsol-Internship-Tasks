# Netixsol AI & Data Science Internship Tasks

Daily tasks from my AI & Data Science internship at Netixsol (June to July 2026), organized by week and day under `Junaid/`. The work moves from Python and NumPy basics, through Pandas cleaning and exploratory analysis of a multi-table AFL (Australian Football League) dataset, to PostgreSQL analytics: joins, aggregations, CTEs, window functions, customer segmentation and a reusable analytics layer on an AdventureWorks database feeding Python dashboards.

## Highlights

- **AFL player analytics (Week 2):** cleaned and merged player info, seasonal stats, round-by-round stats and match data (about 274k round-level rows). Fixed inconsistent team names, duplicates, impossible values and missing data with documented reasoning, then built a composite merge key (team, year, round, match date) to attach venue, home/away and crowd data.
- **Player performance metrics:** a 5-stat performance index for most valuable players, a consistency measure, improvement and decline trends across seasons, team rankings, 5 engineered features, and a weighted recruitment recommendation for 5 players backed by charts.
- **PostgreSQL analytics layer (Week 3 hackathon):** an `analytics` schema with 14 views on AdventureWorks (10 reusable business views plus 4 dashboard and executive KPI views) using joins, CTEs, `LAG()` growth, `RANK()` rankings and conditional aggregation, read into Pandas through SQLAlchemy and plotted with Seaborn.
- **Customer segmentation and market ranking:** Platinum, Gold, Silver and Bronze tiers on a music store database from spend, invoice count and genre diversity, plus a weighted country expansion score.

## What is inside

| Folder | Topic |
| --- | --- |
| `Junaid/Week-1/Day-1` | `day1_stats_cli.py`: mean, median and mode from scratch in a small CLI. |
| `Junaid/Week-1/Day-2` | `day2_numpy_outliers.py`: rolling means, z-scores and outlier counts with NumPy. |
| `Junaid/Week-1/Day-3` | `pak_analysis.ipynb`: Pandas analysis of Pakistan's economic indicators (GDP, trade, inflation, debt, literacy, IMF programs). |
| `Junaid/Week-1/Day-4` | `day4_pandas_cleaning.ipynb`: missing values, type casting, duplicates, feature engineering, reshaping and merging. |
| `Junaid/Week-2/data` | Raw AFL CSVs: player info, seasonal stats, round-by-round stats, home and away match data. |
| `Junaid/Week-2/Day-1`, `Day-2` | Visualization basics (histogram, bar, box plot, correlation heatmap) and AFL data preprocessing. |
| `Junaid/Week-2/Day-3` | `EDA_AFL.ipynb`: exploratory analysis answering 7 questions about teams, ages, weights, fantasy points and top goal scorers. |
| `Junaid/Week-2/Day-4` | `Day4_AFL_Analysis.ipynb`: performance index, consistency, trends, team ranking, feature engineering and recruitment picks. |
| `Junaid/Week-2/Day-5` | `match_context_integration.ipynb`: merging match context (venue, home/away, crowd) into round-by-round data. |
| `Junaid/Week-3/Day-1` | PostgreSQL and pgAdmin setup on Fedora, creating and altering a Superstore table. |
| `Junaid/Week-3/Day-2` | Joins on the DVD Rental database, plus a normalization practice notebook. |
| `Junaid/Week-3/Day-3` | Aggregation, subqueries, CTEs and window functions on DVD Rental. |
| `Junaid/Week-3/Day-4` | Business intelligence pipeline on a music store database: segmentation and country ranking. |
| `Junaid/Week-3/Day-5` | AdventureWorks analytics pipeline (`analytics_pipeline.sql`) and `executive_analysis.ipynb` dashboards. |
| `practice/` | Theory and practice notebooks. |

Most Week 3 folders have their own `readme.md` explaining the queries and the reasoning behind them.

## Tech

Python, NumPy, Pandas, Matplotlib, Seaborn, scikit-learn, PostgreSQL, pgAdmin, SQL (joins, CTEs, window functions, views), SQLAlchemy, psycopg, Jupyter, uv.

## How to run

```bash
uv sync                      # Python 3.13
uv run python Junaid/Week-1/Day-1/day1_stats_cli.py
```

Open the notebooks in Jupyter or VS Code with the project's `.venv` kernel. The raw AFL CSVs are in `Junaid/Week-2/data/`, and cleaned outputs are saved next to the notebooks that produce them. The SQL tasks need a local PostgreSQL server with the DVD Rental, music store (`Week-3/Day-4/data/music_store_postgres.sql`) or AdventureWorks database loaded; run the `.sql` files in pgAdmin or `psql`.
