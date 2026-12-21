# Road Accidents in the Canton of Geneva: Patterns, Severity and Weather (2023-2025)

**Group K**: Lucie Willommet, Laura Wipfli, Ronilda Ndoja and Klervi Trochel
HEC Lausanne, University of Lausanne (Data Science Methods for Mathematics and Finance, DSMfM)

## Project

We study the injury-related road accidents of the Canton of Geneva between 2023 and 2025 (3,635 accidents after cleaning). We combine three open datasets: the accidents of the Federal Roads Office (FEDRO), the hourly weather of the MeteoSwiss station Geneva-Cointrin, and the speed limits of the SITG. We analyze when accidents happen, where and who is involved, and under which weather and light conditions, and we test whether the severity of an accident can be anticipated (chi-square and Mann-Whitney tests, logistic regression and random forest).

## Where to find what

- `report/report.html`: the final report (HTML output of the Quarto file)
- `report/report.qmd` and `report/sections/`: the Quarto source (introduction, data, EDA, analysis and conclusion)
- `report/references.bib`: the references
- `data/raw/`: the raw datasets (FEDRO accidents as `.csv.gz`, MeteoSwiss hourly weather, SITG speed-limit shapefile)
- `data/processed/`: the cleaned datasets created by the code of the Data section
- `src/`: additional code
- `requirements.txt`: the Python packages used

## How to reproduce the report

We used Python 3.15.2 (any recent Python 3.x should work).

1. Create and activate a Python virtual environment (`.venv` is ignored in `.gitignore`).

   macOS / Linux:
   ```
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   Windows (PowerShell):
   ```
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

2. Install the packages: `pip install -r requirements.txt`
3. Install [Quarto](https://quarto.org).
4. From the root of the project, with the virtual environment still activated (so that Quarto uses its Python and Jupyter kernel), run:
   ```
   quarto render report/report.qmd
   ```
   The report is created as `report/report.html`.

## Data sources

- Road traffic accidents with personal injury: FEDRO, via the Federal Spatial Data Infrastructure (geo.admin.ch)
- Hourly weather, Geneva-Cointrin (GVE): MeteoSwiss
- Speed limits: Office cantonal des transports, SITG (État de Genève)