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
| Hadassah Ndua | Project Lead and Repository Manager |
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

1. [which sites have the highest PM2.5]


2. <img width="338" height="73" alt="image" src="https://github.com/user-attachments/assets/17955143-07b5-4c6b-9031-140cc131e96e" />

3. [which months and hours are worst]
4. 

5. <img width="350" height="92" alt="image" src="https://github.com/user-attachments/assets/dd96fc2c-36ac-45f8-bf07-5f1cbc31a07e" />


<img width="347" height="73" alt="image" src="https://github.com/user-attachments/assets/d62b518e-c87a-4906-a8ec-82a7ae1f09d1" />


See findings_summary.md and final_report.pdf for detail.

## Visualizations

Five charts are in matplotlib_charts.ipynb:

<img width="420" height="260" alt="Screenshot 2026-12-04 145316" src="https://github.com/user-attachments/assets/50df3d1e-75ab-4e58-811b-193626c2bbf2" />

<img width="447" height="214" alt="image" src="https://github.com/user-attachments/assets/e204022e-c184-4c70-9135-4adc732cc0f2" />

5. <img width="326" height="143" alt="image" src="https://github.com/user-attachments/assets/58c6ba75-c012-467f-8310-878166c6229d" />


6. <img width="453" height="234" alt="image" src="https://github.com/user-attachments/assets/7a8799b3-6922-42ce-95fb-4ce0378da51f" />




## CITATIONS

Zhang, S., Guo, B., Dong, A., He, J., Xu, Z. and Chen, S.X. (2017). Cautionary Tales on Air-Quality Improvement in Beijing. *Proceedings of the Royal Society A*, 473(2205), 20170457.


