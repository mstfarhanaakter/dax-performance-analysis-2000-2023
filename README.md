# German Blue-Chip Stocks & DAX Performance Analysis (2000–2023)

![Project Dashboard Overview](images/readme_dashboard_overview.png)

## KPI Summary Dashboard

| Metric | Value | Context / Notes |
|---|---|---|
| **DAX Total Return (2000–2023)** | **+140.7%** | From Dec 1999 base to Dec 2023 |
| **DAX Annualized Return (CAGR)** | **3.7% p.a.** | **8.7% p.a.** from end-2002; **6.3% p.a.** median across entry years 1999–2018 |
| **DAX Volatility & Max Drawdown** | **20.3% p.a.** / **−68.3%** | Worst peak-to-trough drop in sample |
| **Full-History Stocks (27 of 40)** | **2.9% p.a.** median | **41%** beat DAX; **26%** had negative CAGR; **−0.26** vol–CAGR correlation |
| **Rolling 10-Year DAX CAGR** | **7.1% p.a.** median | Range: **−3.1%** to **12.4%** p.a. |
| **Equal-Weighted Basket CAGR** | **7.0% p.a.** | Illustrative price-series basket; subject to survivorship & weighting effects |

## Visual Breakdown (Embedded Charts)

* **Overview Dashboard:** `images/readme_dashboard_overview.png`
* **DAX Growth & Drawdown:** `images/cell_18_code10_plot1.png`
* **Calendar-Year DAX Returns:** `images/cell_19_code11_plot1.png`
* **Entry-Year CAGR Comparison:** `images/cell_20_code12_plot1.png` and `images/cell_34_code20_plot1.png`
* **Top & Bottom Stocks & Risk-Return Scatter:** `images/cell_24_code14_plot1.png` and `images/cell_25_code15_plot1.png`
* **Crisis Sector Returns:** `images/cell_30_code18_plot1.png`
* **Basket vs. DAX & Rolling 10-Year / Efficiency View:** `images/cell_33_code19_plot1.png` and `images/cell_38_code21_plot1.png`

## Repository Layout

```text
dax-performance-analysis/
├── README.md                        # Dashboard summary & project guide
├── dax_performance_analysis.ipynb   # Full Python notebook
├── data/
│   └── DAX.xlsx                     # Raw Bloomberg Excel export
├── clean_data/
│   ├── dax_prices_clean.csv         # Cleaned monthly price series
│   └── dax_tidy_clean.csv           # Tidy series-month dataset
└── images/
    └── readme_dashboard_overview.png
```

## Key Methodology & Caveats

* **Pipeline:** Raw `DAX.xlsx` is parsed and cleaned without forward-filling missing values, saved into `clean_data/`, and reloaded for downstream analysis.
* **Limitations:** Stock returns reflect price series (`PX_LAST`) without verified dividend-adjustment documentation; the equal-weighted basket is not a historical DAX constituent reconstruction; no single sector was safest across every crisis window; results are nominal and descriptive.
