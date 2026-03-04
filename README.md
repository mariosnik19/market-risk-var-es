# Market Risk – VaR & Expected Shortfall (Stock Portfolio)

This project estimates **market risk** for a simple stock portfolio using **Value at Risk (VaR)** and **Expected Shortfall (ES)**.

## What you’ll see
- Daily returns and portfolio return construction  
- Volatility and correlation overview  
- **Historical VaR / ES** (non‑parametric)  
- **Parametric (Normal) VaR / ES**  
- **Monte Carlo VaR / ES** using the return covariance matrix  
- Plots for the return distribution and risk thresholds

## Data
- `data/prices_sample.csv` is a **sample dataset** (simulated price paths) so the notebook runs offline.
- If you have internet access, the notebook shows how to **download real prices** (Yahoo Finance via `yfinance`) and replace the sample file.

## How to run
```bash
pip install -r requirements.txt
```
Open and run:
- `notebooks/01_market_risk_var.ipynb`

## Notes
VaR is reported at **95% and 99%** confidence levels. ES captures the **average loss beyond VaR** (“tail risk”).
