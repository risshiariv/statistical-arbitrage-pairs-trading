Statistical Arbitrage: Cointegration-Based Pairs Trading

Project Overview

An empirical quantitative research project investigating the viability of a statistical arbitrage strategy involving Coca-Cola (KO) and PepsiCo (PEP), with particular emphasis on cointegration stability, mean reversion and risk management.

Research Objectives

- Investigate long-term equilibrium relationships between equities.
- Construct a cointegration-based pairs trading strategy.
- Evaluate the stability of historical statistical relationships.
- Assess the impact of stop-loss mechanisms and trading costs.

Methodology

- Historical equity data: 2015–2024
- Formation period: 2015–2021
- Testing period: 2022–2024
- Augmented Dickey–Fuller stationarity testing
- Engle–Granger cointegration testing
- OLS regression and hedge ratio estimation
- Z-score-based trading signals
- Mean-reversion half-life estimation
- Transaction and short-selling cost modelling

Performance Results

| Metric | Baseline (Net) | Stop-Loss (Net) |
|---|---:|---:|
| Cumulative Return | 5.43% | 7.42% |
| Annualised Return | 1.79% | 2.42% |
| Sharpe Ratio | 0.4118 | 0.6917 |
| Maximum Drawdown | -8.18% | -3.35% |
| Annualised Volatility | 4.55% | 3.55% |

Key Findings

- Statistically significant cointegration during the formation period (p = 0.0244).
- Subsequent cointegration tests failed to establish a persistent equilibrium relationship.
- Estimated mean-reversion half-life increased from 43.30 to 187.92 trading days.
- Retrospective stop-loss implementation reduced maximum gross drawdown by approximately 60.4%.
- Both strategies remained historically profitable under the assumed trading costs.

Limitations

The study is restricted to a single equity pair and a limited number of trading episodes. Stop-loss thresholds were selected retrospectively. Execution, transaction costs and borrowing fees are simplified, and the refined strategy has not undergone independent validation.

The results do not establish a statistically robust or generalisable trading edge.

Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Statsmodels
- yfinance
- Google Colab

Reproducing the Analysis

Install the required dependencies:

```bash
pip install numpy pandas matplotlib statsmodels yfinance
```

Open the Jupyter notebook and execute all cells sequentially.

Future Research

- Dynamic hedge ratio estimation
- Kalman filters
- Rolling cointegration testing
- Structural break detection
- Walk-forward validation
- Multi-pair portfolio construction

Author

Risshi Arivananthan

Applied Physics with a Second Major in Data Analytics

Nanyang Technological University
