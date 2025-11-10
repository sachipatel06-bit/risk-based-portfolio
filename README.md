# Risk-Based Portfolio (Inverse-Volatility) — Mini Quant Project

A compact, interview-ready project that demonstrates **portfolio construction, risk-based allocation, and backtesting** — perfect for an **Asset & Wealth Management Quant Strats** internship application.

---

## What it does
- Downloads daily prices for a small set of ETFs (by default: SPY, EFA, EEM, AGG, IEF, LQD, VNQ, GLD).
- Computes monthly **inverse-volatility weights** (using the past 60 trading days of returns).
- Rebalances **monthly** and tracks portfolio performance vs a simple **60/40 (SPY/AGG)** benchmark.
- Outputs **cumulative returns**, **drawdowns**, and **key performance stats** (CAGR, vol, Sharpe, max drawdown, worst month, hit-rate).

> The result: a clean, defensible project that shows quantitative reasoning + Python implementation with tidy visuals.

---

## Why this is compelling for AWM Quant Strats
- **Risk-based allocation** is widely used in asset allocation (simple, intuitive, production-friendly).
- Code is **short and readable** with clear functions and comments.
- You can **extend it** (add constraints, add FX hedging, add ESG overlays, do risk-parity, etc.).

---

## Quickstart

1. Open the notebook: `risk_based_portfolio_inverse_vol.ipynb`
2. Install dependencies (first cell does this for you):
   ```bash
   pip install yfinance pandas numpy matplotlib
   ```
3. Run all cells. Tweak the **tickers** and **lookback/rebalance** settings to your taste.

---

## Suggested talking points for interviews
- *Design choice*: Why inverse-volatility? (stability, robustness; reduces concentration in high-vol assets)
- *Alternatives*: Equal risk contribution (risk parity), minimum variance, Black-Litterman overlay, constraints (long-only, caps).
- *Risk framing*: Explain how the method stabilizes portfolio risk and why monthly rebalance is a practical cadence.
- *Limitations*: Backtest bias, ignoring transaction costs/taxes, using ETFs as proxies, choice of lookback window.
- *Extensions*: Include **UCITS** ETFs, currency-hedged share classes, or factor sleeves (quality/value/low-vol).

---

## Repo structure
```
risk_based_portfolio_inverse_vol/
├── README.md
└── risk_based_portfolio_inverse_vol.ipynb
```

---

## License
MIT
