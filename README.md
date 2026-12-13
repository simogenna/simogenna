## Simone Genna
**Investment Analyst · Private Markets · Quantitative Portfolio Strategy**

I work where private capital meets quantitative finance. In the CIO Office of a €1.6bn
Italian endowment I cover private equity, private debt, venture capital and
infrastructure alongside the liquid portfolio: manager selection and due diligence,
commitment planning, liquidity and risk reporting to the board. I build the models
those decisions rest on.

**Focus:** private markets cash-flow modelling · portfolio construction ·
quantitative analysis & machine learning · alternative data for alternative assets

### What I build, and why

Private assets are where data are scarcest: cash flows arrive irregularly, NAVs are
smoothed and reported months late. My projects follow one line of work, from the tools an
allocator needs every day to the research questions behind them.

| 🏦 Private Markets | 📈 Quant & Portfolio Strategy | 🔬 Research & Machine Learning |
|---|---|---|
| Forecast capital calls and distributions, measure liquidity at risk | Build multi-asset portfolios and size their risk | Use market data and text to estimate private valuations before they are reported |
| Takahashi–Alexander model, Monte Carlo fan charts, commitment pacing | Black-Litterman, risk parity, minimum variance, efficient frontier | Nowcasting with ridge, gradient boosting and TF-IDF |
| NAV de-smoothing, PME and Direct Alpha, secondaries pricing | VaR, Expected Shortfall, GARCH, walk-forward backtests with purged CV | Working paper on alternative data for private capital |
| [**private-markets-analytics →**](https://github.com/simogenna/private-markets-analytics) | [**quant-portfolio-research →**](https://github.com/simogenna/quant-portfolio-research) | [**alt-data-private-capital →**](https://github.com/simogenna/alt-data-private-capital) |

**Private equity and venture capital deals.**
[**pe-vc-investment-lab →**](https://github.com/simogenna/pe-vc-investment-lab)
Clearlake's $7.7bn take-private of Dun & Bradstreet rebuilt from SEC filings: LBO with
private credit financing, DCF and multiples reconciled to the seller adviser's fairness
opinion, Monte Carlo on returns, and a live-formula Excel model generated from Python and
checked against it on every commit. Interactive Streamlit dashboard and a short VC toolkit
(pipeline, VC method, term sheet waterfall, power-law portfolios).

**Alpha research, macro and cross-asset.**
[**systematic-macro-research →**](https://github.com/simogenna/systematic-macro-research)
Research notes written for an investment committee, on public data refreshed every month:
equity factors across growth and inflation regimes, duration timing on US Treasuries,
alpha-versus-beta tests and risk attribution. Every note fixes its main test in advance,
corrects for the variants tried (Deflated Sharpe Ratio) and ends with a verdict, including
when the answer is no.

**Quant trading and risk research.**
[**quant-trading-research →**](https://github.com/simogenna/quant-trading-research)
The quant toolkit tested on decades of real US market data:
- GJR-GARCH volatility forecasting and VaR backtests (historical, filtered, Monte Carlo)
  through 2008, 2020 and 2022
- hidden Markov regime detection read in real time
- cointegration pairs trading
- machine learning for industry rotation, with walk-forward training and embargo
- Bayesian portfolio optimisation against the 1/N benchmark

How they connect: the **de-smoothing** in the first repository gives private assets their
true volatility, which the **portfolio models** in the second need to allocate correctly;
the **reporting lag** that de-smoothing corrects after the fact is what the **nowcasting**
in the third tries to anticipate; the **factor models** in the fourth are how any of
these strategies is tested for genuine alpha.

Every repository is tested on each commit, runs on simulated or public data only, and
states its limits in the README.

### Toolkit

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4B8BBE?logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?logoColor=white)
![Bloomberg](https://img.shields.io/badge/Bloomberg-000000?logoColor=white)
![eFront](https://img.shields.io/badge/eFront%20%2F%20Aladdin-1F2933?logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

### Background

- **Education:** MSc Finance & Banking, Tor Vergata (thesis on climate finance under NGFS
  scenarios) · Master in Finance, Insurance & Risk Management, Collegio Carlo Alberto
  (quantitative finance) · BSc, University of Bologna
- **Previously:** Venture Capital at PwC Italy · Teaching Assistant at Tor Vergata
- **Certifications:** Bloomberg Market Concepts · J.P. Morgan Fixed Income Academy ·
  MATLAB Associate

[LinkedIn](https://www.linkedin.com/in/simone-genna) · simonege.17@gmail.com · Rome, Italy
