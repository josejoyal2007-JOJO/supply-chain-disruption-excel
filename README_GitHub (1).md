# Global Supply Chain Disruption Analysis (Excel)

An end-to-end Excel analysis of 5,000 shipments (Jan 2024 to Dec 2025): data validation, feature engineering, KPIs and statistics, pivot analysis, an interactive two-page dashboard, and a port coverage map.

**Business question:** What drives shipment disruption and long lead times, and what should operations do about it?

**Author:** Joyal Jose · **Tools:** Microsoft Excel (formulas, PivotTables and PivotCharts, slicers, timeline, conditional formatting, map chart)

![Dashboard](images/dashboard.png)
![Deep Dive](images/deep_dive.png)

*Data quality checks: all 12 pass, so no cleaning was needed.*

![Data quality checks](images/data_quality_checks.png)

---

## Headline findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **Weather is the dominant driver of disruption** | Disruption rises with each worse condition: Clear 37.0%, Rain 42.0%, Fog 48.1%, Storm 79.5%, Hurricane 100%. Severe weather (storm and hurricane) is 39.8% of shipments and is disrupted 89.7% of the time, against 42.4% otherwise |
| 2 | **Weather also lengthens delivery** | Average lead time: Clear 6.7 days, Rain 7.7, Fog 9.9, Storm 19.3, Hurricane 53.5 |
| 3 | **Transport mode sets speed, not risk** | Average lead time: Air 1.6 days, Road 16.5, Rail 20.0, Sea 39.8. Disruption is 61.0% to 61.7% in every mode, and no mode is protected against bad weather |
| 4 | **Geopolitical risk shows a steady gradient** | Low risk 47.4% (1,647 shipments), Medium 62.6% (1,579), High 73.0% (1,774) |
| 5 | **Lead time is heavily skewed** | Mean 19.4 days vs median 8.25. Skewness 3.35. 518 shipments (10.4%) exceed the 49.9-day outlier fence |
| 6 | **The business is stable year to year** | Disruption was 62.0% in 2024 and 60.6% in 2025. Quarterly rates stay between 58.7% and 64.2% with no trend |
| 7 | **Product category makes no reliable difference** | Textiles is highest (64.9%) and Electronics lowest (59.5%), but the gap is within sampling noise (chi-square p of about 0.12) |

### Recommendations

1. **Plan around weather.** Add weather-triggered lead-time buffers, early-warning rerouting and safety stock on exposed lanes. Weather is the strongest driver and the most predictable one.
2. **Monitor high geopolitical-risk shipments more closely.** 1,774 shipments sit in the high band and are disrupted 73.0% of the time. Pre-qualify alternate ports and carriers.
3. **Choose transport mode by urgency and cost, not to avoid disruption.** Mode does not change the chance of disruption. Reserve air for time-critical cargo, and collect cost data to size the trade-off.

---

## Business cases

| Case | Problem | Evidence | Recommended action | KPI to track |
|---|---|---|---|---|
| Weather risk | How do we plan around storms and hurricanes? | 89.7% disrupted in severe weather vs 42.4% otherwise; hurricane lead time 53.5 days vs 6.7 in clear weather | Weather-triggered buffers, rerouting rules, safety stock | Severe-weather disruption rate; share of shipments over 50 days |
| Mode choice | Is a faster mode also safer? | 61.0% to 61.7% disrupted in every mode; sea 39.8 days vs air 1.6 | Choose mode by urgency and cost | Lead time by mode; cost per shipment (to be collected) |
| Geopolitical risk | Which lanes need extra protection? | High-risk shipments 73.0% disrupted vs 47.4% for low risk | Tier monitoring by risk band; alternate ports and carriers | Disruption rate by risk band |

---

## Data

| Item | Detail |
|---|---|
| Dataset | `supply_and_demand` shipment records: 5,000 rows, 14 columns |
| Source | [Global Supply Chain Risk & Logistics (Kaggle)](https://www.kaggle.com/datasets/nudratabbas/global-supply-chain-risk-and-logistics-2024-2026) |
| Period | 1 Jan 2024 to 31 Dec 2025 |
| Coverage | 8 origin ports, 9 destination ports (Marseille is destination-only), 4 transport modes, 5 product categories |
| Disruption | `Disruption_Occurred` = 1 if the shipment was disrupted, 0 if not (3,063 of 5,000, or 61.3%) |
| Nature of the data | **The data appears synthetic** (very uniform distributions, no missing values, near-identical disruption rates across modes). Treat the findings as a demonstration of method, not as real-world evidence |

### Original columns (14)

`Shipment_ID`, `Date`, `Origin_Port`, `Destination_Port`, `Transport_Mode`, `Product_Category`, `Distance_km`, `Weight_MT`, `Fuel_Price_Index`, `Geopolitical_Risk_Score` (0 to 10), `Weather_Condition`, `Carrier_Reliability_Score` (0.5 to 1.0), `Lead_Time_Days`, `Disruption_Occurred`

### Columns added in `Cleaned Data` (10)

| Column | Rule |
|---|---|
| Route | Origin_Port + " to " + Destination_Port |
| Risk Band | Low below 3.5, Medium 3.5 to 6.5, High above 6.5 (geopolitical score) |
| Reliability Band | Poor below 0.65, Average 0.65 to 0.85, Excellent above 0.85 |
| Lead Time Bucket | 0-7, 8-14, 15-30, 31-60, Above 60 days |
| Severe Weather | "Severe" for Storm or Hurricane, otherwise "Normal" |
| Distance Band | Short below 4,000 km, Medium 4,000 to 10,000 km, Long above 10,000 km |
| Year, Month, Quarter | Extracted from `Date` |
| Severe_flag | 1 if Severe Weather, otherwise 0 (used for correlation) |

---

## Workbook guide

| Sheet | Contents |
|---|---|
| `Supply and Demand` | Raw data, unchanged |
| `Cleaned Data` | Raw data plus the 10 feature columns above |
| `KPI's and Statistics` | Headline KPIs, 12 data quality checks (all Pass), statistics (skewness, outlier fence, correlations) with plain-language interpretations |
| `Pivots` | Six analysis pivots: weather, risk level, product category, transport mode, quarterly trend, weather by mode |
| `Chart Data` | Helper pivots and cells that feed the dashboard charts, the routes chart and the map |
| `Dashboard` | Page 1: KPI cards, five charts, weather-by-mode heatmap, slicers (Category, Year, Mode) and a quarterly timeline |
| `Deep Dive` | Page 2: port coverage map, top five riskiest routes (60+ shipments) and key observations |

---

## Method

1. **Validate.** 12 checks on the raw data: row and column counts, blank cells, duplicate IDs, origin equal to destination, dates stored as real dates, date range, value ranges for risk score, reliability and disruption flag, and non-positive distance, weight or lead time. All 12 pass, so no cleaning was needed.
2. **Engineer features.** Ten columns (above) for bands, buckets, route, year, quarter and a severe-weather flag.
3. **Summarise.** KPIs, skewness, IQR outlier fence and correlations (risk score vs disruption 0.225, severe weather vs disruption 0.475, distance vs lead time 0.336).
4. **Analyse.** Six pivots, a weather-by-mode heatmap and a ranking of routes with at least 60 shipments.
5. **Present.** A two-page interactive dashboard with slicers and a timeline, and a map of port coverage.

### What each dashboard visual shows

| Visual | Reading |
|---|---|
| KPI cards | 5,000 shipments; 61.3% disrupted; average lead time 19.4 days against a median of 8.25, so a small tail of long shipments pulls the mean up |
| Disruption by weather | 37.0%, 42.0%, 48.1%, 79.5%, 100% from Clear to Hurricane, a graded effect |
| Lead time by mode | Air 1.6, Road 16.5, Rail 20.0, Sea 39.8 days |
| Quarterly disruption | 2024: 58.7%, 64.2%, 61.7%, 62.9%. 2025: 60.8%, 59.6%, 60.8%, 61.1%. No trend |
| Disruption by risk level | 47.4%, 62.6%, 73.0% from Low to High |
| Disruption by category | 59.5% to 64.9%, all within sampling noise |
| Weather by mode heatmap | Mode averages 61.0% to 61.7%. Within each weather row the modes differ by at most 5.7 points, while weather moves disruption by tens of points |

### Top five riskiest routes (60+ shipments)

| Route | Shipments | Disruption |
|---|---|---|
| Rotterdam to Marseille | 68 | 75.0% |
| Los Angeles to Singapore | 68 | 72.1% |
| Hamburg to Rotterdam | 72 | 70.8% |
| Rotterdam to Busan | 86 | 68.6% |
| Busan to Shanghai | 91 | 68.1% |

Routes carry about 80 shipments each (roughly ±11 points of sampling uncertainty), so small gaps between routes are noise.

### Port coverage

Nine ports in nine countries, each handling 1,127 to 1,237 shipments as origin or destination, except Marseille (583, destination only).

---

## Limitations

- **Synthetic-looking data.** Findings illustrate method, not real-world behaviour.
- **No cost or demand fields.** The cost trade-off between modes can't be sized.
- **Small route samples.** About 80 shipments per route, so route rankings are indicative only.
- **Association, not causation.** Lead time and disruption are both driven by weather.
- **Static elements.** The KPI cards and the weather-by-mode heatmap show the full dataset and do not respond to slicers.
- The map chart needs Excel 2019 or Microsoft 365 and an internet connection.

---

## Skills demonstrated

Data validation and quality checks, feature engineering with formulas, descriptive statistics (skewness, quartiles, correlation), PivotTables and PivotCharts, slicers and timeline, conditional formatting (heatmap), map chart, dashboard design, and turning findings into business recommendations.

## Repository structure

```
supply-chain-disruption-excel/
├── supply_and_demand.xlsx      # the workbook
├── images/
│   ├── dashboard.png
│   ├── deep_dive.png
│   └── data_quality_checks.png
└── README.md
```
