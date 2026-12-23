# FBI Long Gun Background Checks Analysis (1998–2017)

**by:** Abdulkarim Al-Maliki

## Project Overview

This project explores FBI long gun background checks across the 50 U.S. states from November 1998 to September 2017.

The analysis focuses on geographical differences, seasonal patterns, significant changes in background check activity, and the relationship between state population and background check volumes.

Using Python, the project applies data cleaning, exploratory data analysis (EDA), descriptive statistics, and data visualization to uncover meaningful insights.

## Dataset Description & Sources

This project uses two datasets:

### 1. FBI NICS Firearm Background Checks

The dataset contains monthly firearm background check records from the National Instant Criminal Background Check System (NICS).

- **Original records:** 12,485
- **Records after cleaning:** 11,350
- **Geographical coverage:** 50 U.S. states after excluding non-state jurisdictions.
- **Time period:** November 1998 – September 2017.
- **Selected variables:** State, Month, and Long Gun Background Checks.

Background checks do not necessarily represent firearm purchases, firearm ownership, or unique individuals.

**Source:** [BuzzFeed News – FBI NICS Firearm Background Checks](https://github.com/BuzzFeedNews/nics-firearm-background-checks)

**Data Dictionary:** For official definitions of firearm
categories, transaction types, and dataset columns, refer
to the [FBI NICS Documentation](https://www.fbi.gov/file-repository/cjis/nics_firearm_checks_-_year_by_state_type.pdf/#page=1).

### 2. U.S. Census Data

The dataset contains demographic, economic, and social indicators across U.S. states.

For this analysis, population estimates from July 1, 2016, were selected to examine the relationship between state population and long gun background checks.

- **Geographical coverage:** 50 U.S. states.
- **Selected variables:** State and Population.
- **Reference year:** 2016.

**Source:** U.S. Census Bureau.

## Research Questions

1. Does the number of background checks associated with long guns vary across states and months?
2. Is there a specific period during which the number of long gun background checks reached its peak?
3. Is there a relationship between the total population of a state and the number of long gun background checks?

### Variables

| Variable | Type |
|---|---|
| Long Gun Background Checks | Dependent |
| State | Independent |
| Month | Independent |
| Population | Independent |

### Analysis Period

- **Questions 1 and 2:** November 1998 – September 2017.
- **Question 3:** 2016, using population estimates from July 1, 2016, as a reference for the annual analysis.

## Methodology

### 1. Data Assessment
- Examined dataset structure, dimensions, and data types.
- Identified missing values, duplicates, and inconsistent records.
- Assessed numerical distributions and potential outliers.

### 2. Data Cleaning & Preparation
- Selected relevant columns for the analysis.
- Excluded non-state jurisdictions to ensure geographical consistency between both datasets.
- Converted columns to appropriate data types.
- Restructured the census dataset for analysis.
- Validated data quality after cleaning.

### 3. Exploratory Data Analysis (EDA)
- Applied descriptive statistics to understand data distributions.
- Analyzed geographical differences and seasonal patterns.
- Calculated percentage changes to identify significant fluctuations.
- Examined state-level contributions to the peak period.

### 4. Population-Based Analysis
- Aggregated annual background checks for 2016.
- Merged background check and population datasets.
- Applied Pearson correlation to measure the linear relationship.
- Calculated background checks per 1,000 residents to enable population-adjusted comparisons.

### 5. Data Visualization
- Used bar charts, line charts, and scatter plots to communicate analytical findings.

## Key Findings

### Geographical Differences
Pennsylvania recorded the highest average monthly long gun background checks, followed by Texas and California.

### Seasonal Patterns
December recorded the highest average monthly total, with approximately 743,826 background checks, compared to 289,933 in June.

### Historical Peak
December 2012 recorded the highest monthly total throughout the study period, reaching 1,224,141 background checks, representing a 41.84% increase compared to the previous month.

### Population Relationship
A Pearson correlation coefficient of approximately 0.91 indicated a strong positive linear relationship between state population and long gun background checks in 2016.

### Population-Adjusted Analysis
After calculating background checks per 1,000 residents, South Dakota ranked first, while California moved from first in absolute numbers to 36th after population adjustment. This highlights the importance of normalization when comparing states with different population sizes.

## Limitations

- Background checks do not directly represent firearm sales, firearm ownership, or unique individuals.
- The analysis is limited to long gun background checks across the 50 U.S. states.
- Population-based comparisons are limited to 2016 due to the selected population estimates.
- Differences in state-level reporting practices and firearm regulations may affect comparisons.
- State-level findings cannot be generalized to individual behavior.
- The analysis is exploratory and descriptive; correlation does not imply causation.

## Tools & Libraries

| Tool / Library | Purpose |
|---|---|
| Python | Data analysis and programming |
| Pandas | Data cleaning, transformation, aggregation, and analysis and visualization |
| NumPy | Numerical computing |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive analysis and documentation |
| Visual Studio Code | Development environment |

### Acknowledgment

This project reflects my own learning, effort, and analytical work. ChatGPT was used as a learning and guidance tool, providing occasional coding assistance and helping refine, organize, and improve the clarity of the written report.


## How to Run

1. Clone or download this repository.
2. Ensure Python is installed.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib jupyter
```

4. Ensure the datasets are located in the `Database_Ncis_and_Census_data` folder.
5. Open `FBI_Background_Checks_Analysis.ipynb` using Jupyter Notebook or Visual Studio Code.
6. Run all cells sequentially to reproduce the analysis and visualizations.
