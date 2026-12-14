# Week 2: The Variant Builds a Bot

Ned, the Watcher and one uninvited guest build a trading bot, test it on Flash's tape, then take it to the tape that broke.

> A word from The Watcher. Hello everyone. Week 1 was easy. Week 2 is not, and I know it. In the comics, the Watcher is sworn never to interfere. I'm going to interfere. Whenever a line starts with The Watcher:, that's me breaking my oath to give you a hint.

## Overview

This week you build the **data foundation** for the entire course.  
By the end you will have a pipeline that downloads raw OHLCV market data,
computes 10 technical indicators from scratch, and turns them into a
rule-based trading bot.

## Learning Objectives

- Download and store multi-market OHLCV data in a reproducible directory structure
- Understand how technical indicators encode market information mathematically
- Implement 10 indicators from scratch using only `pandas` and `numpy`
- Analyse and compare indicators across symbols and asset classes
- Reason about *why* an indicator reads high or low in a given market context (idk what this line means, i just copy pasted it)

---

## File Structure

```
week2-trading/
├── 01_data_loading.ipynb          ← Notebook 1: download + explore
├── 02_technical_indicators.ipynb  ← Notebook 2: the indicators
├── 03_trading_bot.ipynb           ← Notebook 3: the bot
├── data/
│   ├── raw/                       ← raw OHLCV CSVs  (Notebook 1)
│   │   ├── AAPL.csv
│   │   ├── NVDA.csv
│   │   └── ...
│   └── processed/                 ← indicator CSVs  (Notebook 2)
│       ├── AAPL_features.csv
│       └── NVDA_features.csv
└── README.md
```

> `data/` is created automatically when you run the notebooks.  
> so you would have to do mkdir data and .

---

## Notebooks

### Notebook 1 — `01_data_loading.ipynb`

**What you do:**
- Define project constants: directory paths, date range, and the full symbol universe across four markets (India, US, Crypto, Forex)
- Implement `safe_symbol()` and `download_symbol()` from scratch
- Download all 16 symbols and save raw CSVs to `data/raw/`
- `END_DATE` is fixed to `'2026-12-12'`, so every student downloads identical data
- Explore AAPL: return statistics, monthly resampling, annualised volatility
- Build normalised cumulative return plots to compare symbols across markets

**Key skills:** `yfinance`, `pathlib`, `pandas` resampling, MultiIndex handling

---

### Notebook 2 — `02_technical_indicators.ipynb`

**What you do:**  
Implement **10 indicators** using only `pandas` and `numpy` — no TA libraries.

| # | Indicator | Category | Feature columns |
|---|---|---|---|
| 1 | Simple Moving Average | Trend | `sma_ratio_20`, `sma_ratio_50` |
| 2 | Exponential Moving Average | Trend | `ema_ratio_20` |
| 3 | RSI (14) | Momentum | `rsi_14` |
| 4 | MACD | Momentum | `macd`, `macd_signal` |
| 5 | Bollinger Bands | Volatility | `bb_width`, `bb_pct_b` |
| 6 | Rate of Change | Momentum | `roc_5`, `roc_10` |
| 7 | ATR (14) | Volatility | `atr_ratio` |
| 8 | Stochastic Oscillator | Momentum | `stoch_k`, `stoch_d` |
| 9 | On-Balance Volume | Volume | `obv_change` |
| 10 | VWAP (rolling 20-day) | Volume / Price | `vwap_ratio` |
| — | Z-Score (20-day) | Mean-reversion | `z_score_20` |

**Important notes:**
- RSI and ATR use **Wilder smoothing** (`ewm(com=n-1, adjust=False)`), not the standard EMA span
- All oscillators are normalised to `[0, 1]`
- You draw two plots yourself: **1.2** (SMA crosses) and **3.2** (RSI with its bands). Every other plot is done for you
- The last cell saves everything to `data/processed/<SYMBOL>_features.csv`. **Run the notebook twice:** once with `SYMBOL = 'AAPL'`, then again with `SYMBOL = 'NVDA'`

---

### Notebook 3 — `03_trading_bot.ipynb`

Reads `AAPL_features.csv` and `NVDA_features.csv`. The charts are done for you; you write the bot.

**Part 1 — The Dry Run (AAPL):**
- Flash's buy-and-hold baseline from ₹10,000 (the Sacred Timeline)
- Bot 1: SMA-20/50 trend follower, written as a function
- Bot 2: RSI 0.30/0.70 spider-sense, written as a function
- Transaction fees on every trade
- Scoreboard: bots vs Flash on one chart, plus a results table
- Every position is shifted by one day — no lookahead

**Part 2 — The Job (NVDA):**
- Run the same two bot functions on NVDA, from 28 October 2026 to the end of the data
- The Watcher's whisper: a hand-written override that includes **short** positions (`-1`) and **3× leverage**
- Why the whisper is cheating: lookahead bias

---

## Setup

```bash
pip install yfinance pandas numpy matplotlib
```

Run the notebooks in order:

```
1. 01_data_loading.ipynb          → populates data/raw/
2. 02_technical_indicators.ipynb  → run twice (AAPL, then NVDA) → populates data/processed/
3. 03_trading_bot.ipynb           → reads data/processed/, runs the bot
```

---

## Market Symbols

| Market | Tickers |
|---|---|
| India | `^NSEI`, `^BSESN`, `RELIANCE.NS`, `TCS.NS`, `INFY.NS` |
| US | `^GSPC`, `^IXIC`, `SPY`, `AAPL`, `MSFT`, `NVDA`, `TSLA` |
| Crypto | `BTC-USD`, `ETH-USD` |
| Forex | `EURUSD=X`, `JPY=X` |

Indian equity tickers on the NSE use the `.NS` suffix.  
Indices start with `^`. Crypto pairs use the `-USD` suffix.

---

## Submission Checklist

- [ ] All TODO cells in Notebooks 1, 2 and 3 are executed with visible outputs
- [ ] `data/processed/AAPL_features.csv` and `data/processed/NVDA_features.csv` both exist (Notebook 2, run twice)
- [ ] Both answer cells in Notebook 3 are filled in
- [ ] Your two plots (Notebook 2, 1.2 and 3.2) have titles, labelled axes, and legends
- [ ] Committed under `week2-trading/` — `data/` folder is gitignored

---

## Bonus

- Explore Hugging Face
- Run your bots on another symbol

---

## References for Week 2

- [yfinance documentation](https://ranaroussi.github.io/yfinance/) — downloading market data from Yahoo Finance
- [Kaggle: Yfinance World Indices Price Data](https://www.kaggle.com/datasets/code1110/yfinance-world-indices-price-data) — example OHLCV dataset fetched using yfinance
- [Investopedia Financial Terms Dictionary](https://www.investopedia.com/financial-term-dictionary-4769738) — quick reference for market and finance terms
- [pandas documentation](https://pandas.pydata.org/docs/) — DataFrame operations, time series, resampling, and rolling windows

---
