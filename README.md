# Grammy & Billboard Analysis

An exploratory data analysis project examining the relationship between Grammy Award wins and Billboard Hot 100 chart performance from 1959 to 2021.

## Research Questions

1. Is there a relationship between Grammy wins and Billboard chart rankings?
2. How often do Grammy winners reach the top of the Billboard charts?
3. Do Grammy nominations influence Billboard chart rankings?
4. What is the average number of weeks a Grammy-winning artist or song spends on the Billboard Top 100 — and how does that compare to nominees who didn't win?

## Data Sources

- **Grammy Awards Data (1959–2024)** — Kaggle
- **Billboard Hot 100** — Kaggle

## Methodology

- **Data Merging:** Matched records on artist/nominee name and song title
- **Data Cleaning:** Filtering, normalization, manual corrections, category consolidation, year adjustment, and field removal
- **Data Validation:** Duplicate checks, missing join key handling

## Project Structure

| File | Description |
|------|-------------|
| `Exploratory_Analysis.ipynb` | Initial EDA and data profiling |
| `Project_2.ipynb` | Main analysis notebook |
| `project2-prototype.ipynb` | Prototype/draft notebook |
| `record_cleanup.py` | Data cleaning script |
| `datasci200_finalproject.pdf` | Final project report |

## Key Findings

- Analyzed Grammy winner vs. nominee performance across Billboard chart rankings by genre
- Measured Billboard rank improvements following Grammy nominations
- Compared chart longevity (weeks on Billboard Top 100) between winners and non-winning nominees
