# japan-kazakhstan-powerbi
416 group Kalilaeva, Tuilbayeva, Tyan, Ermekbayeva, Rustambekova, Skakova
# Japan–Kazakhstan Economic & Trade Ties (2015–2024)

Power BI group project analyzing macroeconomic indicators (World Bank WDI) for Japan (`JPN`) and Kazakhstan (`KAZ`) alongside news sentiment analysis (VADER in Google Colab).

## Repository Structure
- `powerbi/` — Power BI project files (`.pbip` without `cache.abf` / `localSettings.json`), DAX measures, notes.
- `data/` — processed datasets (`headlines_scored.csv`, macro tables).
- `raw_data/` — original source exports (`japan_news_raw.xlsx`, World Bank files).
- `python/` — Colab/Python scripts for sentiment analysis and data retrieval.
- `screenshots/` — Power Query steps, data model, and dashboard views.
- `AI_USE_LOG.md` — AI usage log with verification notes.

## Key Deliverables
- Power BI report (`.pbix` and exported `.pdf` for Moodle)
- Star schema model (`Dim_Year` linked to fact tables)
- 5+ DAX measures (totals, Japan share, YoY %, rank)
- 3–5 minute video walkthrough
