**DSA1080-Group 4 Project**

**05. Future City Air Quality Sensors:**

**Case Study-Beijing Air Quality Analysis, 2013-2017**

## ABOUT THE PROJECT

This project analyses hourly pollution and weather records from 12 Beijing monitoring sites. It looks at where and when particulate pollution (PM2.5 and PM10) is worst, whether sites show consistent patterns, and how weather relates to PM2.5.

The dataset has 420,768 rows and 18 columns, well above the required minimum of 15,000 rows and 10 columns. The analysis uses Python, Pandas and Matplotlib.

## OBJECTIVES

**Overall objective:** 
To analyze air pollution levels across different monitoring sites in Beijing from 2013 to 2017 and identify patterns in particulate matter pollution over time.

Specific Objectives:

1. To identify monitoring sites with the highest average PM2.5 and PM10 concentrations.
2. To examine changes in air pollution levels across different seasons and years.
3. To investigate the relationship between weather conditions and particulate matter pollution.
4. To compare pollution levels across the 12 monitoring stations in Beijing.
5. To identify patterns in air quality data that can support better environmental monitoring and public health awareness.

**Research questions:**
1. Which sites have the highest average PM2.5 and PM10?
2. Which hours, months and seasons have the worst readings?
3. Are patterns consistent across sites?
4. How do temperature, humidity and wind speed relate to PM2.5?
5. How often does each site exceed the chosen PM2.5 threshold?

## COLLABORATORS

| Member | Role | 
|---|---|
| Hadassah Ndua | Project Lead and Repo Manager |
| Shanice Maina | Data Acquisition and Documentation Lead |
| Sumeya Abdullahi | Foundations and Profiling Analyst |
| Abigail Mutinda | Data Cleaning Lead |
| Annette Okwiri & Neema Muthoni | Analysis Lead |
| Jamie Oduor | Visualization and Presentation Lead |


## DATASET AND USAGE RIGHTS

| | |
|---|---|
| **Name** | Beijing Multi-Site Air Quality |
| **Creator** | Chen, S. (2017), UCI Machine Learning Repository |
| **URL** | https://archive.ics.uci.edu/dataset/501 |
| **DOI** | https://doi.org/10.24432/C5RK5G |
| **License** | CC BY 4.0 (free to use and share with attribution) |
| **Original providers** | Beijing Municipal Environmental Monitoring Center (air quality); China Meteorological Administration (weather) |
| **Period** | March 2013 to February 2017, hourly |
| **Downloaded** | 29 October 2026 |
| **Size** | 420,768 rows x 18 columns, 12 stations |

The 12 station files from the original dataset were combined into one file, `beijing_air_quality_combined.csv`. The data contains no personal information.

## CONTENTS

| File | What it contains |
|---|---|
| `final_proposal.md` | Project proposal, objectives and research questions |
| `final_data_dictionary.md` | Description of every column |
| `beijing_air_quality_combined.csv` | Combined dataset (all 12 stations) |
| `data_set_foundations.ipynb` | Python fundamentals and proof of rows and columns |
| `data_analysis.ipynb` | Data exploration and profiling |
| `data_cleaning.ipynb` | Quality audit and cleaning |
| `data_analysis2.ipynb` | Answers to the analytical questions |
| `matplotlib_charts.ipynb` | Matplotlib charts |
| `findings_summary.md` | One-page summary of findings |
| `final_report.pdf` | Final report |
| `Beijing PM2.5 PowerPoint Analysis` | Presentation slides |

## HOW TO RUN

1. Clone or download this repository. The data file is included, so no separate download is needed.
2. Install the requirements:
   ```
   pip install pandas matplotlib jupyter
   ```
3. Open the notebooks in Jupyter and run them in this order: `data_set_foundations`, `data_analysis`, `data_cleaning`, `data_analysis2`, `matplotlib_charts`. Each notebook loads the CSV from the repository folder.

## KNOWN DATA ISSUES

- Missing values in every pollutant column (about 1.5% to 4.9%).
- PM10 is lower than PM2.5 in about 5% of rows, which is physically inconsistent.
- Data starts in March 2013 and ends in February 2017, so calendar-year comparisons mix seasons.
- Humidity and air quality category are derived columns, not measured.

  ## Cleaning summary

| | Before cleaning | After cleaning |
|---|---|---|
| Rows | 420,768 | [FILL IN] |
| Columns | 18 | [FILL IN] |
| Missing values | [FILL IN] | [FILL IN] |
| Duplicate rows | 0 | [FILL IN] |

Cleaned data meets the 15,000-row and 10-column minimum. Every cleaning decision and its reason is in data_cleaning.ipynb.

## Key findings

1. [FILL IN: which sites have the highest PM2.5]
2. [FILL IN: which months and hours are worst]
3. [FILL IN: whether sites behave consistently]
4. [FILL IN: how weather relates to PM2.5]
5. [FILL IN: how often each site exceeds the threshold]

See findings_summary.md and final_report.pdf for detail.

## Visualizations

Five charts are in matplotlib_charts.ipynb:
1. [FILL IN: comparison bar chart]
2. [FILL IN: time-series line chart]
3. [FILL IN: distribution histogram]
4. [FILL IN: category-share chart]
5. [FILL IN: additional chart]

## Contributions

| Member | Student ID | Contribution |
|---|---|---|
| Hadassah Ndua | [ID] | [FILL IN] |
| Shanice Maina | [ID] | Dataset selection and provenance, proposal, data dictionary |
| Sumeya Abdullahi | [ID] | [FILL IN] |
| Abigail Mutinda | [ID] | [FILL IN] |
| Annette Okwiri | [ID] | [FILL IN] |
| Neema Muthoni | [ID] | [FILL IN] |
| Jamie Oduor | [ID] | [FILL IN] |

## CITATIONS

Zhang, S., Guo, B., Dong, A., He, J., Xu, Z. and Chen, S.X. (2017). Cautionary Tales on Air-Quality Improvement in Beijing. *Proceedings of the Royal Society A*, 473(2205), 20170457.


