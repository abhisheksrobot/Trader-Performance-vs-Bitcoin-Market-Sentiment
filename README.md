# 📊 Trader Performance vs Bitcoin Market Sentiment
### Primetrade.ai — Data Science Assignment Submission

---

## 📁 File Structure

```
├── README.md                      ← You are here
├── primetrade_analysis.ipynb      ← Main notebook (code + analysis + charts)
├── analysis_report.md             ← Written report with findings & strategies
├── dashboard.png                  ← Performance dashboard (6 charts)
├── deep_dive.png                  ← Deep dive charts (correlation, heatmap, coins, monthly)
├── historical_data.csv            ← Hyperliquid trader data (not included, add yourself)
└── fear_greed_index.csv           ← Bitcoin Fear & Greed Index (not included, add yourself)
```

---

## 🗂️ Datasets

| Dataset | Source | Shape | Date Range |
|---|---|---|---|
| Hyperliquid Historical Trades | Provided via Google Drive | 211,224 rows × 17 cols | May 2023 – May 2025 |
| Bitcoin Fear & Greed Index | Provided via Google Drive | 2,648 rows × 3 cols | Feb 2018 – May 2025 |

---

## ⚙️ How to Run

### Requirements
```bash
pip install pandas numpy matplotlib seaborn scipy nbformat
```

### Steps
1. Place `historical_data.csv` and `fear_greed_index.csv` in the same directory as the notebook
2. Open `primetrade_analysis.ipynb` in Jupyter
3. Run all cells: **Kernel → Restart & Run All**
4. Charts will be saved automatically as PNG files

### Python Version
Tested on Python 3.10+

---

## 🔍 Analysis Overview

The notebook covers 7 areas of analysis:

1. **Data Preprocessing & Merge** — date parsing, sentiment join, closed trade filtering
2. **Core Performance by Sentiment** — win rate, profit factor, avg PnL, total PnL per regime
3. **BUY vs SELL Dynamics** — side performance broken down by sentiment classification
4. **Position Sizing Patterns** — avg and median trade size across sentiment regimes
5. **Direction × Sentiment Heatmap** — Close Long / Close Short / Sell performance matrix
6. **FGI Score Correlation** — Pearson r between continuous FGI value and daily PnL
7. **Top Coins & Monthly Trends** — asset-level and time-series PnL breakdown

---

## 🏆 Key Findings (Summary)

| Finding | Detail |
|---|---|
| Best regime | **Extreme Greed** — 89.2% win rate, 11x profit factor, $130 avg PnL |
| Second best | **Fear** — 87.3% win rate, $112 avg PnL |
| Riskiest regime | **Extreme Fear** — avg loss -$257, profit factor only 2.16x |
| Best BUY entry | **Fear** — BUY earns $210 avg vs $69 for SELL (3x better) |
| Best SELL entry | **Extreme Greed** — SELL earns $176 avg vs $29 for BUY (6x better) |
| FGI correlation | Weak (r = -0.098); regime category >> raw score for strategy use |
| Hidden inefficiency | Traders undersize in Extreme Greed despite it being the highest-edge regime |
| Total PnL analysed | **$10.25M** across 104,402 closed trades |

---

## 💡 Strategies Derived

1. **Sentiment-Adaptive Side Filter** — BUY in Fear, SELL in Greed (2–6x PnL improvement)
2. **Extreme Greed Position Scaling** — increase size 1.5–2x when FGI > 75
3. **Extreme Fear Capital Preservation** — reduce size 30–50%, widen stops when FGI < 25
4. **Fear Dip-Buying Protocol** — aggressive BUY entries on pullbacks during Fear
5. **Regime Transition Alerts** — increase frequency in first 3 days after a sentiment shift

---

## 📬 Contact
Feel free to reach out with any questions about the methodology or findings.
