# CIS480-trace-analysts-food-access

**Food Access Prioritization Pipeline | USDA 2019 (LRAM) | Cook County, Illinois**

Team Trace Analysts: Alex Vogt, Hunter Francis, Amanda Plasencia, Karely Godoy

This project is a reproducible Python pipeline designed to identify census tracts that are most in need by assessing barriers regarding food accessibility. Using the USDA 2019 Large Retailer Access Map (LRAM), we analyze socioeconomic and geographic indicators across Cook County, Illinois.

## Key Features

- **Design Architecture:** Built with a modular design, allowing the analysis to be re-run for any state or county by simply changing configurations.
- **Data Cleaning & Imputation:** Handles USDA's specific null values, imputes missing median incomes, and preserves census tract IDs as 11-digit strings.
- **Prioritization Scoring:** Calculates an equal-weighted PriorityScore based on six key indicators: poverty rate, distance to supermarkets (>1 mile), low-income & low-access populations, housing units without vehicles, SNAP household rates, and median family income.
- **Review Flags and Tests:** Flags tracts with small populations or imputed values, tests sensitivity to weighting, and includes boundary tests for edge cases.
- **Exportable Outputs:** Generates analysis-ready CSVs (`cook_county_scored.csv`, `cook_county_top20.csv`, and `cook_county_scenarios.csv`) for mapping and visualization.

## Requirements

- Python 3 with Jupyter Notebook
- pandas, NumPy, matplotlib, and openpyxl
- Optional, for the maps only: geopandas

Install with:

    pip install pandas numpy matplotlib openpyxl

Optional (maps):

    pip install geopandas

## Repository Structure

    CIS480-trace-analysts-food-access/
    ├── data/
    │   ├── raw/          FoodAccessResearchAtlasData2019.xlsx (input)
    │   └── processed/    pipeline outputs (scored, top20, scenarios CSVs)
    ├── notebooks/
    │   ├── pipeline/         Food Access Pipeline - V6.ipynb
    │   ├── visualizations/   Food Access Visualizations - V7.ipynb
    │   └── Boundary Test - V2.ipynb
    ├── figures/          PNG figures saved by the visualizations notebook
    └── docs/             How to Run Notebooks - V4, final report, project records

Keep this folder structure. The notebooks find the data and save their outputs using it, so no files need to be moved.

## Quick Start

1. Download or clone this repository (or the V8.0 release) and install the requirements above.
2. Open `notebooks/pipeline/Food Access Pipeline - V6.ipynb` and choose **Kernel > Restart & Run All**.
3. Confirm the last cell prints seven PASS lines and **"All review-flag checks passed."**
4. Open `notebooks/visualizations/Food Access Visualizations - V7.ipynb` and choose **Kernel > Restart & Run All**. Figures are saved to `figures/`.

Full step-by-step instructions, expected outputs, and troubleshooting are in How to Run Notebooks - V4

## Running Another County

The data file in `data/raw/` is a **Cook County extract**. To run another county, or the Boundary Test:

1. Download the full national file from the USDA ERS Food Access Research Atlas download page.
2. Save it in `data/raw/` as `FoodAccessResearchAtlasData2019.xlsx`.
3. Change `STATE_NAME` and `COUNTY_NAME` in the pipeline setup cell, using the exact USDA spelling (for example, `"DuPage County"`).

## Current Versions (Release V8.0)

| File | Version |
|---|---|
| Food Access Pipeline | V6 |
| Food Access Visualizations | V7 |
| Boundary Test | V2 |
| How to Run Notebooks | V4 |

Older versions are kept for traceability. Use the versions above.

## Limitations (updated Week 14, 2026-11-29)

- **Historical data.** Inputs are 2010 census tracts and population, 2014–2018 ACS socioeconomics, and 2019 store locations. Results do not describe 2026 conditions.
- **Neighborhoods, not people.** Scores describe census tracts. Do not use them to judge or target individuals or households.
- **Scores are relative to one county.** Min-max scaling uses the selected county's own lowest and highest values, so a score cannot be compared across counties.
- **Small counties.** Counties with fewer than 3 tracts are stopped, and counties with 3–9 tracts run with a warning (see Issues: small-county guard). In Illinois, this stops 9 of 102 counties and warns for 52. The 3 and 10 limits are team judgments, not tested optimums.
- **Top 20 depends on weighting.** Under the Economic_Hardship weighting, only 11 of the equal-weight Top 20 remain. Treat the Top 20 as a shortlist; the 11 tracts that stay in all three weightings are the strongest candidates.
- **Review flag.** 16 of 1,314 Cook County tracts (Pop2010 < 1,000 or imputed income) should be checked by a person before use.
- **Repository data file.** The included data file covers Cook County only; other counties and the Boundary Test require the full USDA file.
- **Maps.** Maps use 2010 tract boundaries to match the tract IDs in the data and require geopandas.

## Data Source

U.S. Department of Agriculture, Economic Research Service. (2021). *Food Access Research Atlas* [Data set, 2019 data]. [Download page](https://www.ers.usda.gov/data-products/food-access-research-atlas/download-the-data) · [Documentation](https://www.ers.usda.gov/data-products/food-access-research-atlas/documentation)
