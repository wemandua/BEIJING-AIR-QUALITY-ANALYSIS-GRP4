# Group 4 Project: Data Dictionary
## Beijing Multi-Site Air Quality (2013-2017)

**Source:** Chen, S. (2017). UCI Machine Learning Repository. https://doi.org/10.24432/C5RK5G (CC BY 4.0)
**Shape:** 420,768 rows x 18 columns. One row = one station, one hour (2013-03-01 to 2017-02-28, 12 stations).

| Column | Type | Meaning | Units / categories | Expected missing |
|---|---|---|---|---|
| No | int | Row counter within each station | n/a | None |
| year | int | Year of reading | 2013 to 2017 | None |
| month | int | Month of reading | 1 to 12 | None |
| day | int | Day of month | 1 to 31 | None |
| hour | int | Hour of day | 0 to 23 | None |
| PM2.5 | float | Fine particulate matter | ug/m3 | ~2.1% |
| PM10 | float | Coarse particulate matter | ug/m3 | ~1.5% |
| SO2 | float | Sulphur dioxide | ug/m3 | ~2.1% |
| NO2 | float | Nitrogen dioxide | ug/m3 | ~2.9% |
| CO | float | Carbon monoxide | ug/m3 | ~4.9% |
| O3 | float | Ozone | ug/m3 | ~3.2% |
| TEMP | float | Air temperature | deg C | ~0.1% |
| PRES | float | Atmospheric pressure | hPa | ~0.1% |
| DEWP | float | Dew point temperature | deg C | ~0.1% |
| RAIN | float | Rainfall | mm | ~0.1% |
| wd | text | Wind direction | 16 compass points (e.g. NE) | ~0.4% |
| WSPM | float | Wind speed | m/s | ~0.1% |
| station | text | Monitoring site name | 12 sites | None |

## Columns we create

| Column | Meaning | Units / categories | Expected missing |
|---|---|---|---|
| timestamp | Date and time built from year, month, day, hour | datetime | None |
| observation_id | Unique row ID | n/a | None |
| season | Season based on month | Winter, Spring, Summer, Autumn | None |
| humidity_pct | Relative humidity derived from TEMP and DEWP (Magnus formula) | % | Where TEMP or DEWP is missing (~0.2%) |
| air_quality_category | Category based on PM2.5 | Set by team | Where PM2.5 is missing (~2.1%) |
