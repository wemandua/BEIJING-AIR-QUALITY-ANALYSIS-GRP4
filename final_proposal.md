# Group 4 Project: Final Proposal
## Particulate Pollution Across Beijing Monitoring Sites, 2013-2017

**Group:** Group 4 
| **Project number:* [5] 
| **Members:**[
HADASSAH NDUA WEMA-202616142,
SHANICE MUTHONI-202605493,
SUMEYA ABDULLAHI-202608840,
ABIGAIL MUTINDA-202604799,
ANNETTE OKWIRI-202610055,
NEEMA MUTHONI MAINA-202609162,
JAMIE ODUNDO ODUOR-202606090
]

## 1. Topic and problem

Fine particulate matter (PM2.5) is one of the main urban health risks in fast-growing cities. Cities need to decide where to place monitors, when to issue warnings and which areas to prioritise. This project analyses hourly pollution and weather records from 12 monitoring sites in Beijing to find where and when air quality is worst.

## 2. Target users

City environmental agencies deciding where to focus monitoring, public health officials issuing air quality warnings, and residents who want to know when and where outdoor activity is riskiest.

## 3. Objectives

**Overall objective:** Use four years of hourly sensor data to show how particulate pollution varies across sites and over time, and to support a realistic recommendation for monitoring and public warnings.

**Specific objectives:**
1. Compare PM2.5 and PM10 levels across the 12 monitoring sites.
2. Identify the periods (hour, month, season) with the worst readings and check whether sites follow the same pattern.
3. Examine how weather (temperature, humidity, wind, rain) relates to PM2.5.

## 4. Research questions

1. Which sites have the highest average PM2.5 and PM10?
2. Which hours, months and seasons have the worst readings?
3. Are patterns consistent across sites, or do some behave differently?
4. How do temperature, humidity and wind speed relate to PM2.5?
5. How often does each site exceed the chosen PM2.5 threshold?

## 5. Dataset and source

| Item | Detail |
|---|---|
| Title | Beijing Multi-Site Air Quality |
| Creator | Chen, S. (2017), UCI Machine Learning Repository |
| URL | https://archive.ics.uci.edu/dataset/501 |
| DOI | https://doi.org/10.24432/C5RK5G |
| License | Creative Commons Attribution 4.0 (CC BY 4.0) |
| Original providers | Beijing Municipal Environmental Monitoring Center (air quality); China Meteorological Administration (weather) |
| Collection period | 1 March 2013 to 28 February 2017, hourly |
| Download date | 29 October 2026 |
| Shape (validated in Python) | 420,768 rows x 18 columns, 12 stations |

**Citation requested by the creators:** Zhang, S., Guo, B., Dong, A., He, J., Xu, Z. and Chen, S.X. (2017). Cautionary Tales on Air-Quality Improvement in Beijing. Proceedings of the Royal Society A, 473(2205), 20170457.

**Why this dataset:** It is real, openly licensed sensor data with multiple stations over four years and genuine quality problems to clean. A Greek air quality dataset on Kaggle was rejected because its perfect completeness and derived health columns suggest simulated data.

The dataset is far above the 15,000-row and 10-column minimum, confirmed with `df.shape` in `GROUP 4 ASSIGNMENT DSA.ipynb`. It contains no duplicate rows. Full column documentation is in the Group 4 data dictionary.

## 6. Limitations

- **Uneven year coverage:** Data starts in March 2013 and ends in February 2017, so calendar-year comparisons mix seasons. We will compare March-to-February years instead.
- **Missing values:** Every pollutant column has gaps (from about 1.5% to 4.9%), and the treatment will affect averages. All choices will be logged in the cleaning log.
- **Inconsistent readings:** PM10 is lower than PM2.5 in about 5% of rows, which is physically inconsistent. These rows will be flagged.
- **No site metadata:** The data does not say whether a site is urban or suburban, so explanations for site differences are hypotheses.
- **Derived columns:** Humidity and air quality category are calculated, not measured.
- **Scope:** This is a descriptive analysis of one city. It shows association, not causation, and does not predict future air quality.
