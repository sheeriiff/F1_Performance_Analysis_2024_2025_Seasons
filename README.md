# Formula 1 2024 Season Analytics (Excel + Python)

An end-to-end 2024 Formula 1 analytics project combining **spreadsheet-level structuring and pivot analysis** (`F1 2024 standings(AutoRecovered).xlsx`) with **reproducible Python data cleaning, regression modeling, and data visualization** (`Formula1_2024 (3).ipynb`).

## Project Overview

This repository documents the full 2024 F1 campaign across both main Grand Prix rounds and sprint sessions, examining:
* Constructor point totals and intra-team qualifying head-to-heads.
* How strongly starting grid position predicts classified race finish position.
* Podium counts, race win distribution, and reliability incidents (`DNF`, `DNS`, `DISQUALIFIED`, `PIT`).
* Qualifying lap-time gaps per Grand Prix and individual driver starting-vs.-finishing trajectories.

## Repository Structure

* `F1 2024 standings(AutoRecovered).xlsx` — Source workbook containing presentation grids, Python-ready matrices, and pivot summaries.
* `Formula1_2024 (3).ipynb` — Jupyter notebook (134 total cells, 82 code cells) covering ingestion, cleaning, modeling, and charts.
* `qualifying_vs_finish_r2.png` — Qualifying-vs.-finish scatter plot with linear regression fit, $R^2$, and `y = x` reference line (if saved alongside the notebook).

## Project Stages & Work Completed

### Stage 1: Data Collection & Workbook Architecture (Excel)
Organized the raw workbook across **7 sheets** to separate human-facing layouts from script-friendly tables:
* **Presentation sheets:** `GRAND PRIX RESULTS`, `STARTING GRID`, and `SG` (grouped by constructor).
* **Python-ready sheets:** `GRAND PRIX RESULTS FOR PYTHON` (30 × 26) and `STARTING GRID FOR PYTHON` (30 × 51, including lap times).
* **Summary sheets:** `Grand Prix Pivot Tables` and `Starting Grid Pivot Tables`.
* Handled real-world F1 schema edge cases, including sprint/main session rows and mid-season/substitute driver columns (`BEA`, `BEA2`, `COL`, `LAW`, `DOO`).

### Stage 2: Exploratory Benchmarking & Pivot Insights (Excel)
Extracted baseline constructor and teammate comparisons:
* **Constructor totals & intra-team qualifying deltas:** McLaren (666 pts), Ferrari (652 pts), Red Bull Racing (589 pts), Mercedes (468 pts), plus midfield and backmarker pairings.
* **Championship rollups:** High-level summaries of wins, podiums, and largest qualifying gaps per event.

### Stage 3: Data Cleaning & Reshaping (Python)
Built an ingestion and normalization pipeline in `Formula1_2024 (3).ipynb`:
* Loaded sheets via `pandas.ExcelFile` and `read_excel`, then inspected schemas with `.head()` and `.info()`.
* Replaced non-numeric classifications (`DNF`, `DNS`, `DISQUALIFIED`, `PIT`) with missing values before numeric coercion.
* Melted wide driver matrices into long `(GRAND PRIX, Driver, Position)` records and merged starting grid slots with race finishes.

### Stage 4: Statistical Modeling (Qualifying vs. Race Finish)
Fitted an ordinary least-squares `LinearRegression` model (`scikit-learn`) on $n = 530$ valid `(Grid_Pos, Finish_Pos)` pairs:
* **Slope:** `0.7572`
* **Intercept:** `1.9132`
* **$R^2$:** `0.6469` (~64.7% of variance in classified finishes explained by grid slot)
* **Takeaway:** Grid position strongly anchors Sunday outcomes, while the sub-1.0 slope reflects regression toward the mean (front starters have more room to drop; midfield/back starters gain ground more often on average).

### Stage 5: Visualizations & Driver/GP Breakdowns
* **Season-level charts:** Podium finishes per driver, race win share pie chart (verified wins in the cleaned dataset: `VER` 13, `NOR` 5, `PIA` 3, `LEC` 3, `SAI` 2, `RUS` 2, `HAM` 2), Qualifying vs. Finish scatter with regression fit and `y = x` line, and incident breakdowns (`DNF`, `DNS`, `DISQUALIFIED`).
* **Grand Prix qualifying comparisons:** 19 dedicated qualifying lap-time comparison sections with gap-to-pole annotations and `NO TIME` handling.
* **Driver-level profiles:** 23 driver sections pairing season-long starting-vs.-finish line charts with position-frequency bar charts.

## Tech Stack

* **Python:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `scikit-learn`, `squarify`
* **Spreadsheets:** Microsoft Excel (Pivot Tables, structured data tabs)
* **Environment:** Jupyter Notebook

## How to Run

1. Clone the repository and place `F1 2024 standings(AutoRecovered).xlsx` in the project root (same directory as the notebook).
2. Install the core dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly scikit-learn squarify openpyxl
