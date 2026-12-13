# indonesia-food-price-analytics


# Indonesia Food Price Analytics

**When do chili, shallot, garlic, and rice prices spike, and when should bulk buyers lock in stock?**

A data analytics project investigating food price volatility, holiday-related price movements, and regional price differences across Indonesia to support better purchasing decisions for bulk buyers.

**Project Links:** 
- Live Dashboard: [Tableau Public](https://public.tableau.com/views/DashboardHargaPanganIndonesia2024-2026/DashboardHargaPangan?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
- Notebook: [Google Colab / Jupyter](https://colab.research.google.com/drive/1dXvqCQvsDrTIy_wpmmngrdTdFD5Kvqm_?usp=sharing)

**Tools:** Python (pandas, matplotlib, seaborn), Google Colab, Tableau Public  
**Data Source:** PIHPS Nasional, Bank Indonesia (traditional markets, daily prices)  
**Scope:** 5 commodities, 7 provinces + national average, 1 Jan 2024 – 9 Dec 2026 (30,720 records)

---

## 1. Business Problem

For bulk buyers such as caterers, restaurants, and mass-meal kitchens, volatile staple food prices directly affect operational costs.

Chili and shallot prices are widely believed to increase around religious holidays. However, how much do prices actually increase, when do they peak, and which commodities carry the highest price risk?

### Questions Answered

1. Which commodities are the most volatile?
2. Do prices rise more around major holidays than in normal periods, and when do they peak?
3. How large are price gaps between regions?

**Initial Hypotheses:**
- Chili and shallot prices rise ahead of major holidays.
- Rice prices remain relatively stable.
- Food prices outside Java are generally higher.

---

## 2. Data

### Dataset Overview

| Item | Detail |
|---|---|
| Source | PIHPS Nasional, Bank Indonesia ([bi.go.id/hargapangan](https://www.bi.go.id/hargapangan)) |
| Market Type | Traditional markets |
| Frequency | Daily, working days only |
| Period | 1 Jan 2024 – 9 Dec 2026 |
| Commodities | 5 commodities |
| Regions | 7 provinces + national average |
| Total Records | 30,720 rows |

### Commodities

The analysis covers five major food commodities:

1. Red bird's eye chili (*cabai rawit merah*)
2. Red chili (*cabai merah*)
3. Shallot (*bawang merah*)
4. Garlic (*bawang putih*)
5. Rice (*beras*, the aggregated "Beras" series reported by PIHPS)

### Regions

Seven provinces were selected, alongside the PIHPS national average ("Semua Provinsi").

- DKI Jakarta
- West Java
- Central Java
- East Java
- North Sumatra
- East Kalimantan
- South Sulawesi

### Dataset Size

The dataset consists of:

**5 commodities × 8 series × 768 working days = 30,720 rows**

### Data Cleaning (Python / pandas)

The following preprocessing steps were performed:

- Combined 15 Excel downloads (one per commodity and year, wide format with one column per date) into a single long-format table: `date | province | commodity | price`.
- Parsed Indonesian number and date formats (e.g., `14,550`, `01/01/2024`).
- Removed duplicated dates across files (e.g., 1 Jan 2025 appearing in two downloads).
- Filled missing values caused by market holidays using forward fill for a maximum of 3 working days.
- Added a `diisi` column to flag filled observations (48 rows).
- Retained 5 missing values (DKI Jakarta on 1 Jan 2024, one per commodity) because no earlier price was available for forward filling.

---

## 3. Methods

### 3.1 Volatility Analysis

Two statistical measures were used to compare price volatility across commodities and provinces.

**Coefficient of Variation (CV)**

\[
CV = \frac{\text{Standard Deviation}}{\text{Mean}}
\]

The coefficient of variation measures price dispersion relative to the average price, allowing commodities with different price levels to be compared.

**Standard Deviation of Weekly Price Changes (%)**

Measures the variability of week-to-week percentage price changes to evaluate short-term price volatility without mixing it with long-term price trends.

### 3.2 Holiday Effect Analysis

The analysis evaluates price movements around major religious and national holidays.

**Baseline Period:**
- Average price from day -60 to day -31 before the event.

**Event Window:**
- Day -30 to day +7 around the event.

**Price Rise Calculation:**

\[
\text{Rise (\%)} =
\left(\frac{\text{Highest Price in Event Window}}{\text{Baseline}}-1\right)\times100
\]

**Benchmark:**

The same metric was computed for every week from March 2024 to October 2026.

A positive price increase is expected in any window. Therefore, only the difference between the event-period increase and the benchmark indicates a potential holiday effect.

### Event Dates Used

The following event dates were used based on official government announcements.

| Event | 2024 | 2025 | 2026 |
|---|---|---|---|
| Start of Ramadan | 12 Mar | 1 Mar | 19 Feb |
| Eid al-Fitr | 10 Apr | 31 Mar | 21 Mar |
| Eid al-Adha | 17 Jun | 6 Jun* | 27 May |
| Christmas | 25 Dec | 25 Dec | Not analysed (data ends 9 Dec) |

*The 2025 Eid al-Adha date should be confirmed against the 2025 joint ministerial decree.*

### 3.3 Regional Price Gap Analysis

Regional price differences were evaluated using:

- Each province's price relative to the PIHPS national average.
- The difference between the most and least expensive of the seven sampled provinces on the same day.

This analysis helps identify regional price disparities and potential sourcing opportunities.

---

## 4. Key Findings

### 4.1 Chili Is the Riskiest Commodity, While Rice Is the Calmest

Both volatility measures produce the same ranking.

| Commodity | CV, National (%) | Std. of Weekly Price Change (%) |
|---|---:|---:|
| Red bird's eye chili | 24.5 | 8.7 |
| Red chili | 20.1 | 7.0 |
| Shallot | 15.3 | 4.2 |
| Garlic | 6.1 | 1.2 |
| Rice | 2.7 | 0.3 |

**Key Insights:**

- Red bird's eye chili has the highest volatility, with a national CV of 24.5%.
- Red chili ranks second, followed by shallot.
- Rice is the most stable commodity, with a CV of only 2.7%.
- Despite its short-term stability, rice prices increased gradually by approximately 14% over the study period (Rp14,550 → Rp16,600 per kg, national average).
- Provincial prices are more volatile than the national average. For red bird's eye chili, provincial CV ranges from 30.7% to 40.7%, compared with 24.5% nationally.

### 4.2 Chili Prices Rise More Than Usual Around Holidays

The comparison between price increases around major events and increases in any normal time window reveals a stronger holiday-related pattern for chili.

| Commodity | Rise Around Events (%) | Rise in Any Window (%) | Difference (pp) |
|---|---:|---:|---:|
| Red chili | 26.4 | 15.0 | +11.4 |
| Red bird's eye chili | 30.2 | 20.2 | +10.0 |
| Garlic | 3.2 | 2.0 | +1.2 |
| Shallot | 9.6 | 8.8 | +0.8 |
| Rice | 1.2 | 0.8 | +0.4 |

**Average Price Rise by Event (Baseline to Peak, %)**

| Commodity | Start of Ramadan | Eid al-Fitr | Eid al-Adha | Christmas |
|---|---:|---:|---:|---:|
| Red bird's eye chili | 35.1 | 31.0 | -1.5 | 68.9 |
| Red chili | 18.3 | 20.2 | 26.9 | 47.2 |
| Shallot | -3.8 | 25.9 | -0.9 | 21.2 |
| Garlic | 3.6 | 7.0 | -1.9 | 4.5 |
| Rice | 2.7 | 1.2 | 0.4 | 0.2 |

Eid al-Adha shows inconsistent price movements across years and is therefore excluded from the recommendations.

### 4.3 Chili Peaks Earlier Than Eid al-Fitr

The median price peak for chili occurs approximately 27–28 days before Eid al-Fitr, which is roughly around the start of Ramadan.

Ahead of Christmas, chili prices peak approximately 4–9 days before 25 December.

**Important Observations:**

- The Ramadan-start effect for red bird's eye chili is consistent across three years: +38%, +34%, and +33%.
- The shallot price increase around Eid al-Fitr weakens each year: +46%, +26%, and +5.5%.
- Chili purchasing decisions should be made earlier than the Eid al-Fitr period.

### 4.4 Regional Price Gaps Are Wide for Chili

The hypothesis that prices outside Java are generally higher is not supported by the findings.

| Commodity | Avg. Gap: Priciest vs Cheapest Province (%) | Most Often Priciest | Most Often Cheapest |
|---|---:|---|---|
| Red bird's eye chili | 113.3 | DKI Jakarta | North Sumatra |
| Red chili | 108.1 | DKI Jakarta | South Sulawesi |
| Garlic | 41.6 | DKI Jakarta | East Java |
| Shallot | 34.7 | DKI Jakarta | East Java |
| Rice | 17.3 | East Kalimantan | South Sulawesi |

**Key Insights:**

- DKI Jakarta is the most expensive province for 4 out of 5 commodities.
- North Sumatra and South Sulawesi, both outside Java, are among the cheapest regions for chili.
- Regional price gaps are particularly wide for chili.
- These gaps are measured within the seven sampled provinces.

---

## 5. Recommendations

Based on the analysis, the following purchasing strategies are recommended for bulk buyers.

### 1. Lock in Chili Purchases Before Ramadan

Red bird's eye chili prices increased approximately 35% at the start of Ramadan across all three years.

**Recommendation:** Secure contracts or stock at least 4–5 weeks before 1 Ramadan rather than waiting until closer to Eid al-Fitr.

### 2. Prepare for Higher Chili Prices Ahead of Christmas and New Year

Chili prices peak approximately 4–9 days before Christmas.

**Recommendation:** Secure stock by the end of November to reduce exposure to seasonal price increases.

### 3. Monitor Shallot Prices, but Avoid Overreacting

The shallot price increase around Eid al-Fitr has weakened each year.

Garlic and rice do not require a holiday-specific purchasing strategy, although the gradual increase in rice prices should still be monitored.

### 4. Review Chili Sourcing from Cheaper Regions

Same-day prices in the cheapest province are approximately half those in the most expensive province.

**Recommendation:** Evaluate sourcing opportunities from lower-priced provinces.

However, potential savings should only be estimated after considering transportation costs, spoilage, and product quality.

---

## 6. Limitations

Several limitations should be considered when interpreting the results:

- Each event occurs only 2–3 times (Christmas twice; Christmas 2026 is not analysed because the data ends on 9 December). Therefore, the findings represent indicative patterns rather than certainties.
- The analysis covers only seven provinces, traditional markets, and working days.
- The analysis identifies timing patterns, not causal relationships. Weather conditions, harvest cycles, and supply factors were not measured.
- Several price peaks occur outside the defined holiday windows.
- Regional price gaps exclude transportation costs, spoilage, and product quality. Therefore, they should not be interpreted directly as potential savings.
- The all-dates benchmark includes event windows, which may slightly underestimate the actual holiday effect.
- Ramadan and Eid al-Fitr windows overlap and are not fully independent.
- The rice series represents the aggregated "Beras" series reported by PIHPS rather than a specific rice quality grade.

---

## 7. Repository Structure

```text
indonesia-food-price-analytics/
│
├── data/
│   ├── raw/                  # Original PIHPS Excel downloads
│   └── clean/                # Cleaned datasets and analysis outputs
│
├── notebooks/
│   └── portofolio_pangan.ipynb
│
├── dashboard/
│   └── dashboard_harga_pangan.png
│
└── README.md
```

### Data Directory

- `data/raw/`: Original PIHPS Excel downloads, preserved unchanged.
- `data/clean/`: Processed datasets, including `pangan_clean.csv`, `pangan_bulanan.csv`, `event.csv`, `hasil_event.csv`, and other analysis outputs.

### Notebooks Directory

Contains the Python notebook used for data cleaning, preprocessing, and statistical analysis.

### Dashboard Directory

Contains the dashboard visualization created using Tableau Public.

---

## 8. How to Reproduce

Follow these steps to reproduce the analysis:

1. Download daily traditional-market prices from PIHPS Nasional. Each commodity and year is available as a separate Excel file.
2. Place the downloaded files in `data/raw/`, using filenames such as `beras_2024.xlsx`.
3. Open `notebooks/portofolio_pangan.ipynb` in Google Colab or Jupyter Notebook.
4. Set the base path to your project directory.
5. Run all notebook cells to perform data cleaning and analysis.
6. Load the exported CSV files from `data/clean/` into Tableau to rebuild the dashboard.

### Required Python Packages

```bash
pip install pandas openpyxl matplotlib seaborn
```

---

## 9. Sources and Credits

**Price Data:** PIHPS Nasional, Bank Indonesia  
Website: https://www.bi.go.id/hargapangan

The dataset is included for analysis and portfolio purposes. Please refer to the original source for its terms of use.

Holiday dates are based on official government announcements.

---

## Author

**Muhammad Dhifan Rizky Wardana**  
Information Systems  
Universitas Brawijaya

- LinkedIn: [Dhifan Rizky Wardana](http://www.linkedin.com/in/mdhifanrizky)
- Email: dhifanrizkywardana@gmail.com
