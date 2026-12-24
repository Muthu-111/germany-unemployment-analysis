# Germany Unemployment Analysis (Jan 2025 – Oct 2026)

My first data analytics project. I took official German unemployment figures, cleaned them in Excel, and built a small dashboard to see how the rate has moved over time.

![Dashboard](images/dashboard.png)

## What I did
- Downloaded the monthly unemployment table from Destatis (original values only)
- Cleaned it: one row per month, proper dates, correct number formats
- Checked my copy by recalculating the unemployment rate myself
- Built a summary sheet, a pivot table (month × year), charts, and a one-page dashboard
- Wrote down a few insights in plain language

## What I found
- The rate peaked at **4.2% in July and August 2026**, up from 3.9% in the same months of 2025.
- In October 2026 it was **4.0%**, compared with 3.6% a year earlier (+0.4 points). The number of unemployed went from 1.62 to 1.74 million.
- From January to October, 2026 averaged **4.0%** versus 3.8% in 2025. It was higher in 8 of the 10 months.

I only have 22 months of data, so some of this may be seasonal ups and downs rather than a real trend.

## Data source
- **Publisher:** Statistisches Bundesamt (Destatis), GENESIS-Online
- **Table:** Unemployment statistics according to the ILO concept, Germany (original values)
- **Table code:** `13231-0001`
- **Retrieved:** 2026-12-19
- **Licence:** [Data licence Germany – attribution – version 2.0](https://www.govdata.de/dl-de/by-2-0)

> Data source: Statistisches Bundesamt (Destatis), Genesis-Online, retrieved 2026-12-19; Data licence by-2-0; own calculation/own representation.

**Changes I made:** I kept only the original values (not the seasonally adjusted trend), removed title and footnote rows, added a date column, and left out November and December 2026 because there is no data yet. All charts, figures and insights here are my own work, not official Destatis publications.

## Good to know
- This is an independent learning project. It is not affiliated with or endorsed by Destatis.
- Destatis revises its numbers, so the current database may differ from mine. For official figures, use [GENESIS-Online](https://www-genesis.destatis.de/).
- These figures follow the ILO definition. They are not the same as the "registered" unemployment rate from the Bundesagentur für Arbeit.

## Files
| File | What it is |
|---|---|
| `germany_unemployment_analysis.xlsx` | The workbook: data, summary, pivot table, charts, dashboard |
| `clean/ilo_unemployment_clean.csv` | The cleaned data (processed by me) |
| `raw/destatis_ilo_unemployment_raw_2026-12-19.xlsx` | The original download, unchanged |
| `images/dashboard.png` | Screenshot of the dashboard |
| `source_notes.txt` | Table code and retrieval date |

## Next steps
Repeat the analysis in SQL and Python, use a longer history to test seasonality, and compare with registered unemployment data.

## Licence
My own work (workbook, formulas, charts, text) is under the MIT Licence. The underlying data stays under the Data licence Germany – attribution – version 2.0, so keep the source note above if you reuse it.