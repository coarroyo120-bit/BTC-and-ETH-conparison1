# 📈 Bitcoin vs Ethereum — Data-Driven Performance & Risk Analysis (2018–2025)

**Author:** Insights Vault  
**Tools:** Python, Pandas, NumPy, yfinance, Matplotlib, Seaborn  
**Category:** Financial Data Analysis / Cryptocurrency Research

---

## 🔍 Project Overview

Most discussions around Bitcoin (BTC) and Ethereum (ETH) are driven by opinion, hype, and emotion.  
This project replaces opinion with **data-driven analysis**.

Using daily historical prices from 2018 to 2025, this analysis compares BTC and ETH across three core dimensions:

- **Growth of $1 invested**
- **Risk & volatility**
- **Maximum drawdowns (investor pain)**

The goal is to answer a simple but critical question:

> **Which asset is easier for real investors to hold long-term: Bitcoin or Ethereum?**

---

## 🎯 Objectives

- Download and clean historical BTC and ETH price data  
- Calculate daily returns and cumulative performance  
- Quantify risk using volatility and drawdowns  
- Visualize performance and crash behavior  
- Export structured datasets and charts for dashboards & reporting  
- Translate raw metrics into **real investor psychology**

---

## 📊 Data Source

All market data is sourced from **Yahoo Finance** via the `yfinance` Python library:

- `BTC-USD`
- `ETH-USD`
- Daily frequency
- Date Range: **January 2018 – Present**

Adjusted closing prices are used to ensure accuracy.

---

## 🧠 Methodology

1. **Data Collection**
   - Download daily price data using `yfinance`
   - Clean and align BTC and ETH time series

2. **Returns Calculation**
   - Compute daily percentage returns
   - Calculate cumulative growth of $1 invested

3. **Performance Metrics**
   - Cumulative Return
   - Annualized Return (CAGR)
   - Annualized Volatility
   - Sharpe Ratio (risk-adjusted return)
   - Maximum Drawdown

4. **Drawdown Analysis**
   - Measure peak-to-trough declines
   - Identify worst ETH crash periods

5. **Visualization**
   - Growth comparison chart
   - Drawdown over time
   - Monthly return heatmap (optional expansion)

6. **Export**
   - Save clean datasets as CSV
   - Save charts as high-resolution PNG files
## 📈 Key Findings

### ✅ Growth Performance
- Ethereum outperforms Bitcoin during bull markets.
- ETH reaches higher peaks faster.
- Bitcoin compounds more steadily over time.

### ❗ Risk & Drawdowns
- **Ethereum Max Drawdown:** ≈ **–94%**
- **Bitcoin Max Drawdown:** ≈ **–81%**

Ethereum experienced multiple extreme crashes in late 2018 that remained near peak loss for several days.

---

## 🧠 Investor Psychology Insight

Returns are easy to advertise.  
**Drawdowns are what end investing careers.**

- A –94% drawdown means a $10,000 investment becomes ~$600.
- Very few investors can emotionally survive that level of loss.
- Panic selling and capitulation dominate extreme downturns.

---

## 🧩 Interpretation

**Bitcoin = Foundational Asset**
- More stable long-term compounding
- Lower relative crash severity
- Easier to hold psychologically

**Ethereum = Aggressive Upside**
- Higher returns in bull markets
- Extreme downside risk
- High emotional and behavioral cost

> **Higher returns usually come with deeper suffering.**

---

## 📄 Outputs

This project generates:

- ✅ Clean CSV datasets for dashboards and modeling  
- ✅ High-resolution performance and drawdown charts  
- ✅ Reproducible Jupyter Notebook  
- ✅ Modular Python source code  
- ✅ Portfolio-grade research documentation


---

## 🧪 How to Run Locally

1. Clone the repository:
```bash
git clone https://github.com/yourusername/btc-eth-performance-analysis.git
cd btc-eth-performance-analysis
```
pip install -r requirements.txt

jupyter notebook notebook/btc_eth_analysis.ipynb

🚀 Future Work

Planned expansions include:

Add ETH staking yield to total return

Compare additional Layer-1 assets (SOL, AVAX, ADA)

Risk-adjusted portfolio allocation modeling

Mixed BTC/ETH portfolio backtesting

Interactive Streamlit dashboard

Automated reporting pipeline

📬 Contact

Built by Insights Vault
Data-driven crypto analysis — not hype.

TikTok: @insights.vault

Instagram: @insights.vault

YouTube: @InsightsVault

⚠️ Disclaimer

This project is for educational and analytical purposes only.
It does not constitute financial advice.

📜 License

MIT License — Free to use, modify, and distribute.
