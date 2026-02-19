# Quantitative Analysis Learning Path

A structured, credibility-first roadmap for learning quantitative/systematic trading.
Built around practitioner consensus, not course marketers.

---

## What This Repo Is

A self-study environment for building real quant skills from the ground up:
statistical modeling, time series analysis, strategy development, and backtesting —
all in Python, all using free or low-cost credible resources.

**Target**: Systematic/algorithmic trading as a side income path.

---

## Learning Sequence

### Phase 1 — Foundations (weeks 1–4)

**Goal**: Get comfortable with financial data in Python.

| Topic | Resource | Format | Cost |
|---|---|---|---|
| Python for finance | [Yves Hilpisch — Python for Finance](https://www.oreilly.com/library/view/python-for-finance/9781492024323/) | Book | Paid (O'Reilly) |
| Time series basics | [OTexts — Forecasting: Principles and Practice](https://otexts.com/fpp3/) | Online book | Free |
| Financial data APIs | `yfinance`, FRED, Quandl | Code | Free |
| Statistics refresher | MIT OCW 18.650 Statistics for Applications | Lecture notes/video | Free |

**Deliverable**: Pull OHLCV data for a ticker, compute returns, plot them, run basic
descriptive stats. See `notebooks/01_data_basics.ipynb`.

---

### Phase 2 — Time Series & Signal Research (weeks 5–10)

**Goal**: Understand the statistical backbone of most trading strategies.

| Topic | Resource | Format | Cost |
|---|---|---|---|
| Time series econometrics | Ruey S. Tsay — *Analysis of Financial Time Series* | Book | Paid |
| Stationarity, ARIMA, GARCH | OTexts FPP3 chapters 8–9; Tsay chapters 1–3 | Book | Free/Paid |
| Factor models | [AQR Library](https://www.aqr.com/Insights/Research/White-Papers) (free whitepapers) | Papers | Free |
| Working papers | [SSRN Finance](https://ssrn.com/en/index.cfm/finance/) | Papers | Free |
| Actual research | [arXiv q-fin](https://arxiv.org/list/q-fin/recent) | Papers | Free |

**Deliverable**: Fit an ARIMA model to returns, test for ARCH effects, understand
what autocorrelation means for strategy design.

---

### Phase 3 — Strategy Development & Backtesting (weeks 11–18)

**Goal**: Build, backtest, and critically evaluate simple systematic strategies.

| Topic | Resource | Format | Cost |
|---|---|---|---|
| Intro to systematic trading | Ernest Chan — *Quantitative Trading* | Book | Paid (cheap used) |
| More practical strategies | Ernest Chan — *Algorithmic Trading* | Book | Paid |
| Backtesting framework | [VectorBT](https://github.com/polakowo/vectorbt) or [Backtrader](https://www.backtrader.com/) | Code | Free |
| Risk & portfolio sizing | [QuantStart self-study guide](https://www.quantstart.com/articles/Self-Study-Plan-for-Becoming-a-Quantitative-Analyst/) | Articles | Free |

**Deliverable**: A complete mean-reversion or trend-following strategy with proper
out-of-sample testing, realistic transaction cost assumptions, and a Sharpe/drawdown
analysis. See `strategies/`.

---

### Phase 4 — Depth (ongoing)

- Options pricing: John C. Hull — *Options, Futures, and Other Derivatives*
- Machine learning in finance: [Advances in Financial Machine Learning](https://www.wiley.com/en-us/Advances+in+Financial+Machine+Learning-p-9781119482086) (Marcos Lopez de Prado) — read critically; many ideas are hard to replicate
- Portfolio construction: [Quantitative Portfolio Management](https://www.wiley.com/en-us/Quantitative+Portfolio+Management%3A+The+Art+and+Science+of+Statistical+Arbitrage-p-9781119821328)

---

## Communities Worth Your Time

| Community | Why |
|---|---|
| [r/quantfinance](https://reddit.com/r/quantfinance) | Practitioners; skeptical of scams |
| [r/algotrading](https://reddit.com/r/algotrading) | More implementation-focused |
| [QuantNet Forums](https://quantnet.com/forum/) | More academic, rigorous |
| [Quantitative Research and Trading blog](http://jonathankinlay.com) | Practitioner blog, ex-NYU/CMU |

---

## Critical Warnings (Read Before You Start)

1. **Overfitting is your biggest enemy.** Financial data is noisy. With enough
   parameters you can fit anything — but it won't generalize. Favor simple,
   interpretable models. Prefer ridge regression over elaborate ML pipelines.

2. **Transaction costs destroy most strategies.** A strategy that looks good
   before costs often loses money after bid-ask spread, slippage, and fees. Model
   costs explicitly.

3. **Look-ahead bias invalidates backtests.** Any use of future data in your
   training pipeline — including normalization on the full dataset — makes your
   backtest meaningless.

4. **Past Sharpe ratios don't persist.** What worked on historical data often
   stops working once it's known. Be deeply skeptical of results you can't explain
   with economic reasoning.

5. **Anyone guaranteeing consistent profits is lying or selling something.** Real
   quants are humble about expected returns. Sharpe ratios above 1.5 sustained over
   years are extremely rare even at top firms.

---

## Repository Structure

```
quant_learning/
├── README.md                  # This file
├── requirements.txt           # Python dependencies
├── notebooks/
│   ├── 01_data_basics.ipynb           # Fetching and exploring financial data
│   ├── 02_returns_and_stats.ipynb     # Return distributions, stylized facts
│   ├── 03_time_series_basics.ipynb    # Stationarity, ACF, ARIMA
│   └── 04_first_backtest.ipynb        # Simple strategy end-to-end
├── data/
│   └── .gitkeep
└── strategies/
    └── .gitkeep
```

---

## Free Data Sources

| Source | What You Get | Access |
|---|---|---|
| `yfinance` (Python lib) | OHLCV for stocks/ETFs/crypto | Free, unofficial Yahoo Finance |
| [FRED](https://fred.stlouisfed.org/) | Macro data (rates, GDP, CPI, etc.) | Free API |
| [Quandl/Nasdaq Data Link](https://data.nasdaq.com/) | Mixed; some free datasets | Free tier available |
| [Alpha Vantage](https://www.alphavantage.co/) | Real-time + historical OHLCV | Free API key |
| [Kaggle Datasets](https://www.kaggle.com/datasets?search=finance) | Various financial datasets | Free |

---

## Getting Started

```bash
pip install -r requirements.txt
jupyter lab
```

Open `notebooks/01_data_basics.ipynb` and start from there.
