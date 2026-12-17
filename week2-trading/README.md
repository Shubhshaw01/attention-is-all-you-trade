# Week 2: The Variant Builds a Bot
### The Watcher's Tapes

> **TVA case file:** Timeline: outside all of them. Orientation complete. First real posting: the guy in the chair needs a guy in the chair.

> **The Watcher:** "Hello, Variant. I've watched every timeline, so I've watched every price, every day. Week 1 was easy, this one is a bit lengthy"

> **Miss Minutes:** "Howdy, y'all! Big Blue's too busy watchin' to help with the code, so that part's on me. Any line that starts with `Miss Minutes:` is me helpin' you out, sugar."

## Your posting

Flash got fact-checked. Rent's still due, and Peter can't know about this one.

So it's you and Ned, the guy in the chair, with a plan: build a bot that reads stock prices better than Flash does.

Somebody else is on the way too. You'll know him when he falls through the wall.

---

## Setup

Same venv as Week 1. First pull Week 2 into your branch (root README, *Every week after that*), then from the repo root:

```bash
source .venv/bin/activate
pip install yfinance
```

Everything else came with Week 1. Pick `.venv` as the kernel, same as last week.

---

## What to do (in order)

1. **`01_data_loading.ipynb`**, *Mission 1: The Watcher's Tapes.* Download 16 tapes (stocks, indices, crypto, forex) and rewatch Flash's AAPL tape. *(Core)*
2. **`02_technical_indicators.ipynb`**, *Mission 2: The Gadgets.* 10 indicators from scratch. **Run it twice:** once with `SYMBOL = 'AAPL'`, then with `SYMBOL = 'NVDA'`. *(Core)*
3. **`03_trading_bot.ipynb`**, *Mission 3: The Job.* Two bots, ₹10,000 each. Dry run on Flash's tape, then the real job on the tape that broke. *(Core)*

---

## How the notebooks work

- Fill in every `...` in the `# TODO` cells. Cells that say **Given** or *done for you* are done, just run them and look.
- You draw two plots yourself (Notebook 2, sections 1.2 and 3.2). Every other plot is given. matplotlib is manual labour, and this course is about attention.
- Before you push, **Restart + Run All** on each notebook. Runs top to bottom without errors? Done.
- `data/` is gitignored. Don't fight it, the notebooks rebuild it.

---

## Market symbols

Mission 1 asks you to put these into a dict.

| Market | Tickers |
|---|---|
| India | `^NSEI`, `^BSESN`, `RELIANCE.NS`, `TCS.NS`, `INFY.NS` |
| US | `^GSPC`, `^IXIC`, `SPY`, `AAPL`, `MSFT`, `NVDA`, `TSLA` |
| Crypto | `BTC-USD`, `ETH-USD` |
| Forex | `EURUSD=X`, `JPY=X` |

`^` = index, `.NS` = listed on the NSE, `-USD` = crypto priced in dollars, `=X` = currency pair.

---

## Resources

Read these when you're stuck, i know you won't even open these lol.

| Topic | Link |
|---|---|
| Downloading prices | [yfinance docs](https://ranaroussi.github.io/yfinance/) |
| `resample`, dates, time series | [pandas: Time series](https://pandas.pydata.org/docs/user_guide/timeseries.html) |
| `rolling`, `ewm` | [pandas: Windowing operations](https://pandas.pydata.org/docs/user_guide/window.html) |
| Any finance word you don't know | [Investopedia dictionary](https://www.investopedia.com/financial-term-dictionary-4769738) |

---

## Job done?

Rent: maybe paid. Multiverse: probably fine.

Push it like every week (root README, *Save your work*).

Week 3, neural networks. And someone else has been watching the tapes.
