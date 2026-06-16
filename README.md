# Uber NYC Trips — Big Data Analytics 🚕

Big Data analytics on Uber NYC trips using PySpark and Plotly.
Covers data loading, feature extraction, aggregations, and interactive visualisations.

---

## What it does

Loads millions of Uber ride records directly from GitHub, processes them with Apache Spark, and produces six interactive Plotly charts revealing real demand patterns across hours, days, months, and dispatch bases.

## Pipeline

```
Load CSV (pandas + URL)
    → Convert to Spark DataFrame
    → Clean & cast timestamp
    → Extract Hour / Day / Month / DayOfWeek
    → Aggregate (groupBy + count)
    → Collect to Pandas
    → Visualise with Plotly
```

## Charts produced

| Chart | Insight |
|---|---|
| Hourly demand (line) | Peak hour — typically 5–6 PM |
| Daily demand (bar) | Mid-month and mid-week spikes |
| Monthly demand (bar) | Summer surge (June–September) |
| Day-of-week (bar) | Tue–Thu dominate weekdays |
| Dispatch base (bar) | Busiest Uber base code |
| Hour × Day heatmap | Full weekly demand landscape |

## Dataset

[Uber TLC FOIL Response](https://github.com/fivethirtyeight/uber-tlc-foil-response) — April 2014 NYC ride records, provided by FiveThirtyEight.

## Requirements

```bash
pip install pyspark pandas plotly
```

## Usage

```bash
python uber_analytics.py
```

Or paste the code into a Jupyter notebook and run cell by cell.

## Key findings

- **Evening rush is king** — 5–6 PM consistently dominates hourly counts
- **Mid-week peaks** — Tuesday through Thursday see higher volume than weekends
- **Summer surge** — June–September generates the most trips
- **Dead hours = opportunity** — 2–4 AM shows lowest volume but highest per-ride revenue potential
