# German Blue-Chip Stocks & DAX Performance Analysis (2000–2023)

A descriptive Python analysis examining whether German blue-chip stocks rewarded long-term investors from December 1999 to December 2023, and how outcomes depended on entry timing, individual stock selection, and sector behavior across market crises.

## Project Structure

```text
dax-performance-analysis/
├── dax_performance_analysis.ipynb   # Main Jupyter Notebook (analysis + charts)
├── README.md                        # Project overview and usage instructions
├── data/
│   └── DAX.xlsx                     # Raw Bloomberg Excel export
└── clean_data/
    ├── dax_prices_clean.csv         # Cleaned monthly price series (wide format)
    └── dax_tidy_clean.csv           # Cleaned series-month dataset (tidy format)
```

## Key Findings

* **DAX Index (2000–2023):** +140.7% total return (**3.7% CAGR** p.a.), **20.3%** annualized volatility, and **−68.3%** maximum drawdown.
* **Entry Timing Matters:** Entering at end-1999 yielded **3.7%** p.a., whereas entering at end-2002 yielded **8.7%** p.a. Across all entry years 1999–2018 (≥5-year horizon), median CAGR was **6.3%**.
* **Stock Selection:** Among the 27 full-history stocks, median CAGR was **2.9%** vs. **3.7%** for the DAX; only **41%** outperformed the index and **26%** had negative returns.
* **Risk vs. Return:** Pearson correlation between annualized volatility and CAGR was **−0.26** (no positive link across robustness checks: **−0.42** without Rheinmetall, **−0.11** Spearman rank correlation).
* **Sectors in Crises:** No single sector consistently outperformed the DAX across all four analyzed crisis windows (Dot-com, Financial Crisis, Covid-19, 2022 shock).
* **Rolling 10-Year DAX Returns:** Ranged from **−3.1%** to **12.4%** p.a. (median **7.1%** p.a.).

## Tech Stack

* Python 3
* `pandas`, `numpy`, `matplotlib`, `openpyxl`
* Jupyter Notebook / JupyterLab

## How to Run

1. Extract this repository folder.
2. Open the folder in Jupyter Notebook, JupyterLab, or VS Code.
3. Open `dax_performance_analysis.ipynb`.
4. Ensure `data/` and `clean_data/` remain next to the notebook.
5. Run all cells from top to bottom.

## Methodology & Limitations

* **Raw-to-Clean Pipeline:** Raw Bloomberg `PX_LAST` series are extracted from `data/DAX.xlsx`, non-numeric entries are coerced to `NaN` without forward-filling, and cleaned outputs are saved to `clean_data/` before running downstream analysis.
* **Price-Series Returns:** Dividend/adjustment settings are not independently documented in the Excel workbook, so stock results are interpreted as price-series returns rather than verified total returns.
* **Survivorship & Weighting Effects:** The equal-weighted stock basket (7.0% CAGR) is not a point-in-time reconstruction of historical DAX constituents and excludes failed/removed firms (e.g., Wirecard).
* **Descriptive Ratios:** `CAGR / annualized volatility` is a descriptive ratio, not the Sharpe ratio (no risk-free rate is subtracted).
* **Sector & Crisis Windows:** Sector groupings and crisis start/end windows are project-defined; returns are nominal and before taxes, costs, and inflation.
