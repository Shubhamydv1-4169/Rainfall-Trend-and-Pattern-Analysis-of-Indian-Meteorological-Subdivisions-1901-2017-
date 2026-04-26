# 📊 India Subdivision Rainfall Dashboard (1901–2017)

## 📌 Overview
An interactive Excel Dashboard built to visualize **117 years of IMD rainfall data** across **36 Indian meteorological subdivisions**. The dashboard presents key insights through dynamic charts, KPI cards, and interactive slicers.

---

## 🛠️ Tool Used
- **Microsoft Excel** (Pivot Tables, Charts, Slicers, KPI Cards)

---

## 📂 Dataset
- **Source:** Open Government Data Platform, Government of India
- **Link:** [https://www.data.gov.in/resource/sub-divisional-monthly-rainfall-1901-2017](https://www.data.gov.in/resource/sub-divisional-monthly-rainfall-1901-2017)
- **File:** `Sub_Division_IMD_2017.csv`
- **Records:** 4,212 rows | 36 Subdivisions | 1901–2017

---

## 📋 Preprocessing Done in Excel
1. Missing CATEGORY values identified and flagged
2. All monthly columns validated as numeric
3. **Decade** column added — floor of YEAR to nearest 10
4. **Monsoon** column = JUN + JUL + AUG + SEP
5. **Non\_Monsoon** column = ANNUAL − Monsoon
6. **Avg\_Annual** reference column added for KPI display

---

## 📈 Dashboard Features

### 🔢 KPI Cards (Top Section)
| Card | Value |
|---|---|
| Total Subdivisions | 36 |
| Years Covered | 117 |
| Avg Annual Rainfall | 1,415.85 mm |
| Highest Rainfall Subdivision | Arunachal Pradesh |

### 📊 Charts

| Chart | Type | Description |
|---|---|---|
| Top 10 Highest Rainfall | Horizontal Bar | Arunachal Pradesh leads at 3,423.97 mm |
| Bottom 10 Lowest Rainfall | Horizontal Bar | West Rajasthan lowest at 294.12 mm |
| Decadal Trend (1900–2010) | Line + Trendline | R² = 0.051, mild declining trend |
| Monsoon vs Non-Monsoon | Stacked Bar | Top 10 subdivisions seasonal split |
| Drought vs Flood vs Normal | Bar Chart | 2,586 drought, 1,232 flood, 370 normal |
| Monthly Rainfall Pattern | Bar Chart | July peak at 347 mm, monsoon = 76% |

### 🎛️ Interactive Slicers
- **SUBDIVISION** — Filter all charts by any subdivision
- **CATEGORY** — Filter by Drought Year / Flood Year / Normal

---

## 💡 Key Insights
- 🌧️ Arunachal Pradesh is the **wettest** (3,423.97 mm)
- 🏜️ West Rajasthan is the **driest** (294.12 mm)
- 📅 **July** is the peak rainfall month (347.04 mm)
- ☔ Monsoon (JUN–SEP) contributes **76%** of annual rainfall
- ⚠️ **Drought years** dominate — 61.6% of all records
- 📉 Weak declining rainfall trend over 110 years (R² = 0.051)

---

## 📁 File Structure
```
├── Sub_Division_IMD_2017.csv   ← Raw Dataset
├── Dashboard_rain.xlsx          ← Excel Dashboard File
│   ├── Dataset Sheet
│   ├── top and bottom Sheet
│   ├── decade pivot Sheet
│   ├── Sheet5 (Monsoon Pivot)
│   ├── Sheet6 (Monthly Pivot)
│   ├── Sheet12 (Drought Pivot)
│   └── Dashboard Sheet ← Main Dashboard
└── README.md
