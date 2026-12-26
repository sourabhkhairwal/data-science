# Week 2 — Data Visualization

**Topics:** Matplotlib, Seaborn, Plotly

## Contents

### 1. [Practice Questions](01_practice_questions.ipynb)
1. Create a bar chart and pie chart for sample data.
2. Draw a histogram of age distribution.
3. Create a heatmap of correlation.
4. Plot multiple line graphs in one figure.

### 2. [Week 2 Project — EDA on COVID-19 Dataset](02_week_2_covid19_eda_project.ipynb)
- **Objective:** Practice Matplotlib and Seaborn visualizations.
- **Dataset:** [COVID-19 Data — Our World in Data](https://catalog.ourworldindata.org/garden/covid/latest/compact/compact.csv)
  (compact dataset). Extracts included here so the notebook runs directly:
  - `covid19_trends.csv` — weekly time series (location, date, total_cases,
    total_deaths, total_vaccinations) for the top 5 countries plus World,
    2020-01-04 to 2026-12-06.
  - `covid19_latest_by_country.csv` — latest totals for 232 countries
    (vaccinations = last reported total, as reporting stopped earlier in
    many countries).
- **Tasks:** Plot trend lines (cases vs date) · Compare top 5 countries ·
  Create heatmap and scatter plot.

## Key results

| Country | Total cases | Total deaths | Deaths per 100 cases |
|---------|-------------|--------------|----------------------|
| United States | 103.44M | 1,241,940 | 1.20 |
| China | 99.38M | 122,398 | 0.12 |
| India | 45.06M | 533,849 | 1.18 |
| France | 39.07M | 168,207 | 0.43 |
| Germany | 38.44M | 174,979 | 0.46 |

- Cases rose fastest in 2020–2022 and flattened after 2023; China's
  reported total jumped sharply in late 2022.
- Across 232 countries, total cases and total deaths correlate at 0.77;
  total vaccinations and population at 0.97.
- World total in this dataset: about 779.7M cases and 7.12M deaths as of
  6 December 2026. Confirmed counts depend on testing and reporting.

Both notebooks are already executed, so the charts and answers are visible
directly on GitHub without running anything.
