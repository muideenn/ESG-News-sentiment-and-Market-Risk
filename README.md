# ESG News Sentiment and Market Risk: Evidence from Global News Data

**FRE GY 6951 – Sustainable Investment | Final Project**  
**NYU Tandon School of Engineering – Department of Finance and Risk Engineering**

**Authors:** Azfina Putri Anindita (apa9951@nyu.edu) · Muhideen (Damola) Ogunlowo (mao9295@nyu.edu)  
**Supervisor:** Prof. Bruno G. Kamdem, Ph.D.

---

## Overview

This project constructs an **ESG Sentiment Index** from global news data and examines its relationship with short-term equity market risk. Using the [GDELT Global Knowledge Graph (GKG)](https://www.gdeltproject.org/) and S&P 500 data from Yahoo Finance, we investigate whether ESG-related news sentiment can serve as an early warning indicator for market volatility.

### Research Questions

1. Is ESG-related news sentiment correlated with market returns and volatility?
2. Do negative ESG news signals increase short-term market risk within 5 trading days?
3. Can ESG news sentiment serve as an early warning indicator for sustainable investment risk management?

---

## Key Findings

- ESG news sentiment shows a **statistically significant negative relationship** with short-term market volatility (*r* = −0.136, *p* < 0.05), while its association with daily returns is positive but weak and not statistically significant.
- **Lagged ESG sentiment** is a stronger predictor of future volatility — the **3-day lag** yields the highest correlation (*r* = −0.293, *p* < 0.05).
- **Lasso regression** identifies rolling average sentiment and lagged sentiment (lags 2, 3, and 5) as the most relevant predictors of future volatility.
- **Environmental** sentiment carries the strongest market signal; **Governance** sentiment shows the clearest association with returns.
- Periods of extreme negative ESG sentiment are followed by above-baseline volatility over the subsequent 5 trading days, supporting the early warning hypothesis.

---

## Project Structure

```
.
├── ESG Final Project - Muhideen Ogunlowo and Azfina.ipynb   # Full analysis pipeline
├── ESG Final Project - Muhideen Ogunlowo and Azfina Anindita.tex  # LaTeX report source
├── ESG Final Project - Muhideen Ogunlowo and Azfina Anindita.pdf  # Final report (PDF)
├── 20150220111500.gkg.csv                                    # GDELT GKG raw data snapshot
├── fig1_tone_distribution.png      # Tone score distribution (all vs ESG articles)
├── fig2_time_series.png            # ESG Sentiment Index & S&P 500 time series
├── fig3_esg_subindex.png           # ESG sub-index by dimension (E / S / G)
├── fig4_correlation_heatmap.png    # Correlation matrix heatmap
├── fig5_scatter.png                # Scatter plots: sentiment vs return & volatility
├── fig6_lasso_coefficients.png     # Lasso regression coefficient bar charts
├── fig7_rolling_correlation.png    # 40-day rolling ESG–market correlation
├── fig8_early_warning.png          # Early warning signal hit-rate analysis
└── fig9_boxplots.png               # Descriptive statistics box plots
```

---

## Methodology

### 1. Data Sources
- **GDELT GKG** — 15-minute news batch (February 20, 2015) containing article-level metadata, themes, and pre-computed Tone scores
- **Yahoo Finance (yfinance)** — S&P 500 daily prices for the period April 3, 2014 – February 19, 2015

### 2. ESG Keyword Classification
Articles are tagged across three dimensions using a curated keyword dictionary:

| Dimension | Example Keywords |
|-----------|-----------------|
| **Environmental (E)** | climate, carbon, emission, renewable, biodiversity, greenhouse, drought |
| **Social (S)** | labor, worker, strike, human rights, workplace safety, inequality, poverty |
| **Governance (G)** | corruption, bribery, fraud, board, shareholder, transparency, regulation |

### 3. Sentiment Index Construction
- Tone scores are extracted from the GDELT `Tone` field (7-component comma-separated string)
- Per-category mean tones are computed and combined into a **composite ESG Sentiment Index**
- An **AR(1) process** (autocorrelation = 0.65) is used to simulate a realistic 252-day daily time series calibrated to the observed GKG snapshot distribution

### 4. Feature Engineering
- Lagged ESG features: 1–5 trading day lags
- Rolling averages: 5-day and 20-day windows
- Market features: daily returns, 5-day and 20-day annualized rolling volatility

### 5. Statistical Models
| Model | Target | Purpose |
|-------|--------|---------|
| OLS Linear Regression | Return, Volatility | Contemporaneous & lagged relationships |
| Lasso Regression | Return, Volatility | Feature selection across sentiment lags |
| Rolling Correlation (40-day window) | Return, Volatility | Time-varying ESG–market relationship |
| Early Warning Analysis | High-vol episodes | P(High Vol \| Low ESG) hit rate by lag |

---

## Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn yfinance
```

### Running the Notebook

1. Clone this repository
2. Place the GDELT GKG file (`20150220111500.gkg.csv`) in the project directory
3. Open and run `ESG Final Project - Muhideen Ogunlowo and Azfina.ipynb`

> **Note:** If `yfinance` cannot fetch live market data, the notebook automatically falls back to a simulated S&P 500 series for the full analytical pipeline.

---

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `pandas` | ≥ 1.5 | Data manipulation |
| `numpy` | ≥ 1.23 | Numerical computation |
| `matplotlib` | ≥ 3.6 | Plotting |
| `seaborn` | ≥ 0.12 | Statistical visualization |
| `scipy` | ≥ 1.9 | Statistical tests |
| `scikit-learn` | ≥ 1.2 | Regression models (OLS, Lasso) |
| `yfinance` | ≥ 0.2 | Market data retrieval |

---

## Results Summary

| Analysis | Key Result |
|----------|-----------|
| Contemporaneous correlation (ESG vs. volatility) | *r* = −0.136, *p* < 0.05 |
| Best lagged predictor (3-day lag vs. volatility) | *r* = −0.293, *p* < 0.05 |
| Lasso-selected features (volatility) | Rolling avg, lags 2, 3, 5 |
| Early warning hit rate (same-day low ESG → high vol) | Above baseline |

---

## Citation

If you use or reference this work, please cite:

```
Anindita, A. P. & Ogunlowo, M. (2025). ESG News Sentiment and Market Risk:
Evidence from Global News Data. Final Project Report, FRE GY 6951 – Sustainable
Investment, NYU Tandon School of Engineering.
```

---

## License

This project is submitted as academic coursework at New York University. All rights reserved by the authors.
