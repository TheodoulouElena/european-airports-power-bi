# European Airport Traffic — Power BI Dashboard

## Project Overview

An interactive Business Intelligence dashboard analysing COVID-19 disruption, traffic recovery and seasonal patterns at Larnaca and Paphos airports, benchmarked against Mediterranean airports.

**University:** University of Cyprus  
**Programme:** MSc Data Science  
**Course:** Data Visualization (DSC551)  
**Date:** December 2026  
**Project Type:** Academic Team Project

---

## Dashboard Preview

![Cyprus Airport Traffic Overview](airport-dashboard.png)

[Download Power BI Dashboard (.pbix)](EuropeanAirTraffic.pbix)

---

## Business Objectives

- Assess airport traffic recovery against pre-pandemic levels.
- Compare Larnaca and Paphos with Mediterranean airports.
- Identify seasonal traffic patterns and recovery gaps.
- Support route planning and tourism policy decisions.

## Dataset

**Source:** EUROCONTROL Aviation Intelligence Unit, via TidyTuesday.

| Dataset Characteristics | Value |
|---|---:|
| Daily records | 688,099 |
| Monthly records | 23,931 |
| Airports | 332 |
| Countries | 42 |
| Months covered | 77 |
| Period | January 2016 – May 2022 |

Airport traffic is measured in aircraft movements (arrivals and departures), rather than passenger numbers.

## Technologies

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-217346?style=for-the-badge)

---

## Methodology

### 1. Data Preparation

- Data cleaning and validation using Power Query.
- Missing value and duplicate record checks.
- Monthly aggregation of daily aircraft traffic records.
- Date formatting and airport name standardisation.

### 2. Comparative Analysis

- Selected 2019 as the pre-pandemic baseline.
- Analysed the recovery period from June 2021 to May 2022.
- Compared Cyprus airports with seven size-matched Mediterranean airports.
- Established a regional benchmark using 37 Mediterranean comparator airports.

### 3. Dashboard Development

- Developed DAX measures and calculated KPIs.
- Created interactive filters and airport slicers.
- Designed line charts, small multiples, diverging bar charts, clustered column charts and waterfall charts.

---

## Key Performance Indicators

| KPI | Larnaca | Paphos |
|---|---:|---:|
| Recovery Rate | 75.2% | 101.2% |
| Difference vs Mediterranean Median | -9.4 pp | +16.6 pp |
| Months of Traffic Lost | 12.7 | 12.1 |
| Winter Share Shift | +1.8 pp | +5.1 pp |

**Mediterranean peer median recovery: 84.6%**

Recovery rates compare June 2021–May 2022 against 2019.
Traffic lost is measured in equivalent months of 2019 traffic.
Winter share shifts are expressed in percentage points (pp).

---

## Key Findings

- Paphos exceeded its pre-pandemic traffic level, reaching 101.2%.
- Larnaca recovered only 75.2% of its 2019 traffic.
- Summer was the weakest recovery season at both airports.
- Winter and mid-season gains helped Paphos offset summer traffic losses.
- Larnaca recorded a shortfall of 15,037 aircraft movements, including 8,370 during summer.

## Business Insights

The analysis suggests prioritising Larnaca Airport for further route-support assessment, subject to confirming seasonal recovery patterns with more recent data.

## Limitations

- The dataset ends in May 2022.
- Aircraft movements do not represent passenger numbers.
- Travel restrictions during 2021 may influence seasonal comparisons.
- Some months have incomplete reporting coverage.

---

## Project Contributors

- Elena Theodoulou
- Maria Makri

## Individual Contribution

- Prepared and validated airport traffic data using Power Query.
- Collaborated on the development of the interactive Power BI dashboard.
- Designed KPI visualisations for traffic recovery and seasonal analysis.
- Contributed to the preparation of the final project presentation.

---

## Conclusion

This project demonstrates the application of Business Intelligence,
data transformation, KPI development and interactive visualisation
to real-world aviation and tourism decision-making.

## Acknowledgements

Data source: EUROCONTROL Aviation Intelligence Unit (2022),
via TidyTuesday.

AI tools supported data preparation, DAX development and drafting.
The project team reviewed analytical decisions and validated
reported KPI values against the source data.
