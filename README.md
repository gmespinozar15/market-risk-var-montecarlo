# 📉 Market Risk Model — VaR, Monte Carlo & Stress Testing

## 📌 Description
Implementation of the three standard Value at Risk (VaR) methodologies used
by financial institutions under Basel III: Historical Simulation, Parametric
(Normal), and Monte Carlo. Applied to a $1M diversified equity portfolio with
historical stress testing across major market crises.

## 🎯 Objectives
- Calculate 1-day VaR at 90%, 95%, and 99% confidence levels
- Compare Historical, Parametric, and Monte Carlo VaR methods
- Estimate CVaR (Expected Shortfall) for tail risk measurement
- Stress test the portfolio against historical crisis scenarios
- Simulate 10,000 correlated return scenarios via Cholesky decomposition

## 🛠️ Tech Stack
- Python 3.11
- yfinance — real-time market data
- NumPy — Monte Carlo simulation, Cholesky decomposition
- SciPy — parametric VaR (Normal distribution)
- Matplotlib, Plotly — risk visualizations

## 📊 Portfolio
$1,000,000 diversified across 5 sectors (2018–2024):

| Ticker | Weight | Sector |
|--------|--------|--------|
| AAPL | 25% | Technology |
| JPM | 20% | Finance |
| JNJ | 20% | Healthcare |
| BRK-B | 20% | Conglomerate |
| XOM | 15% | Energy |

> ✅ No dataset download required — yfinance fetches data automatically.

## 📈 Results

### VaR & CVaR — 95% Confidence | $1M Portfolio

| Method | VaR 95% | CVaR 95% |
|--------|---------|---------|
| Historical Simulation | $17,941 | $30,685 |
| Parametric (Normal) | $20,627 | $26,044 |
| Monte Carlo (10K sims) | $21,277 | $27,160 |

**Interpretation:** At 95% confidence, the portfolio should not lose more than
~$17,941–$21,277 in a single trading day (depending on method).
CVaR measures the **expected loss beyond VaR** — a more conservative metric
required under Basel III.

### Stress Test — Historical Crisis Scenarios

| Scenario | Max 1-Day Loss | P&L Impact |
|----------|---------------|------------|
| 🚨 COVID-19 Crash (Feb–Mar 2020) | **-10.81%** | **-$108,106** |
| Rate Hike Selloff (2022) | See notebook | See notebook |
| SVB Crisis (Mar 2023) | See notebook | See notebook |
| GFC Analog (2018 Q4) | See notebook | See notebook |

**Key insight:** The COVID-19 crash would have generated a loss **5× larger**
than the 99% VaR estimate — illustrating the limitation of VaR during
black swan events and the need for stress testing.

### Monte Carlo Simulation
- 10,000 correlated scenarios via **Cholesky decomposition**
- Captures real cross-asset correlations (not just individual volatility)
- Produces a full P&L distribution for tail risk analysis

## 📁 Repository Structure
market-risk-var-montecarlo/
├── data/
│   └── processed/
├── notebooks/
│   └── 01_Market_Risk_VaR.ipynb
├── reports/
│   └── figures/
│       ├── var_distributions.png
│       └── stress_test.html
├── src/
│   ├── data_loader.py
│   ├── var_models.py
│   └── stress_test.py
├── requirements.txt
├── .gitignore
└── main.py


## 🚀 How to Run
git clone https://github.com/gmespinozar15/market-risk-var-montecarlo
cd market-risk-var-montecarlo
pip install -r requirements.txt
jupyter lab


## 📚 References
- Basel Committee on Banking Supervision (2019). *Minimum Capital Requirements
  for Market Risk (FRTB).*
- J.P. Morgan (1996). *RiskMetrics Technical Document.*

## 👩‍💻 Author
Gabriela Espinoza — [LinkedIn](www.linkedin.com/in/gabriela-espinoza-a75447388) · [GitHub](https://github.com/gmespinozar15)