# Exploratory Data Analysis: California Housing Prices

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

An end-to-end exploratory data analysis (EDA) of the 1990 California housing census data. The notebook cleans the data, measures its spread, flags outliers, and turns the results into five evidence-backed findings.

![House value distribution](images/price_distribution.png)

## Table of Contents
- [Objective](#objective)
- [Dataset](#dataset)
- [Approach](#approach)
- [Key Findings](#key-findings)
- [Visualizations](#visualizations)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Limitations](#limitations)
- [Next Steps](#next-steps)

## Objective
Understand what drives housing prices across California neighbourhoods and assess the quality of the data before any modelling.

## Dataset
- **Source:** [Hands-On Machine Learning repository](https://github.com/ageron/handson-ml/tree/master/datasets/housing) (derived from the StatLib California Housing data)
- **Size:** 20,640 rows, 10 columns
- **Granularity:** one row per census block group (a neighbourhood), not per house
- **Target:** `median_house_value` (USD)

## Approach
| Step | What was done |
|---|---|
| 1. Load | Read the CSV with Pandas and inspected shape, types and preview |
| 2. Data quality | Counted missing values and duplicates; filled missing `total_bedrooms` with the median |
| 3. Statistics | Computed mean, median and standard deviation for every numeric column |
| 4. Outliers | Flagged outliers with the IQR method (1.5 x IQR fences) and checked whether they were real or caps |
| 5. Visualization | Histogram, box plots, scatter plot, correlation heatmap |
| 6. Findings | Summarised five findings, each backed by a computed number |

## Key Findings
1. **Income is the strongest driver of price.** Median income has a correlation of about **0.69** with house value; no other numeric column comes close.
2. **Location roughly doubles the price.** Coastal block groups have a median value of about **$219,400** versus **$108,500** inland, around **2x**.
3. **Prices are right-skewed.** The mean (**$206,856**) is about 15% above the median (**$179,700**), so a few expensive areas pull the average up.
4. **Many "outliers" are survey caps, not real extremes.** **965 block groups (4.7%)** sit at exactly $500,001, and **6.2%** are stuck at a housing age of 52. A model trained on this data would learn a false ceiling.
5. **Data quality is good, with one warning.** Only `total_bedrooms` had missing values (**207 rows, 1.0%**) and there were **0 duplicates**, but a derived ratio shows one block group with about 1,243 people per household against a typical 2.8.

## Visualizations
| Income vs price | Price by location |
|---|---|
| ![Income vs price](images/income_vs_price.png) | ![Price by location](images/price_by_location.png) |

## Project Structure
```
eda-housing-analysis/
├── eda_housing.ipynb    # Main analysis notebook
├── images/              # Charts used in this README
├── requirements.txt     # Python dependencies
├── .gitignore
└── README.md
```

## How to Run
```bash
# 1. Clone the repository
git clone https://github.com/YOUR-USERNAME/eda-housing-analysis.git
cd eda-housing-analysis

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch the notebook
jupyter notebook eda_housing.ipynb
```
The notebook loads the dataset directly from a URL, so no manual download is needed.

## Limitations
- This is **1990** data, so dollar values are far below today's prices; the patterns matter, not the figures.
- Each row is an area summary, so conclusions apply to neighbourhoods, not individual homes.
- Correlation does not prove causation.

## Next Steps
- Train a simple regression model using `median_income` and `ocean_proximity`
- Handle the capped values before training
- Evaluate with MAE and R²

## Tools
Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter
