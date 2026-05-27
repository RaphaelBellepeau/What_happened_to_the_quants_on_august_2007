# What Happened to the Quants in August 2007?

A data project exploring the Khandani & Lo paper on the 2007 quant crisis, with a focus on decimalization and its lasting impact on contrarian trading strategies.

## Background

In August 2007, quantitative hedge funds across Wall Street took simultaneous heavy losses over just a few days, with no obvious macro trigger. The MIT paper [*"What Happened to the Quants in August 2007?"*](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1015987) by Amir Khandani and Andrew Lo is one of the most compelling forensic analyses of that event.

Their argument: a large fund, bleeding from subprime exposure, was forced to rapidly unwind a massive equity long-short book. Because so many quant funds had converged on similar strategies, the fire sale cascaded into a market-wide drawdown.

One detail from the paper caught my attention: **decimalization**. Before 2001, U.S. stocks were priced in fractions of a dollar, with a minimum tick of 1/8 (12.5 cents). That spread was a structural profit source for contrarian strategies. When markets moved to penny increments, those margins collapsed.

The question I wanted to test: if you artificially restore fractional pricing today, does the contrarian strategy come back to life? And more broadly, when exactly did the rounding stop making a difference?

## What this notebook does

The notebook implements the contrarian strategy from the paper on current S&P 500 constituents and runs three experiments:

- **May 2026** — how does the strategy perform today, with and without artificial rounding?
- **May / August 2007** — how did it perform 19 years ago? Does rounding improve results?
- **2007 to 2026, year by year** — a rolling scan to find when the rounding edge disappears

## Structure

| Section | What it covers |
|---|---|
| Section 1 — May 2026 | Baseline performance today, with and without rounding, at three leverage levels |
| Section 2 — May 2007 | Same analysis for a pre-crisis month |
| Section 3 — August 2007 | The crash month itself — does rounding prevent the dip? |
| Section 4 — 2007 to 2026 | Year-by-year scan showing the evolution of the rounding edge |

## Key findings

Rounding did give the strategy a measurable edge in 2007, consistent with the microstructure argument. But it was small, and it didn't prevent the August crash at all. The drawdown came from forced selling, not pricing mechanics.

By 2026, the rounding edge has essentially vanished. Markets are more competitive and efficient now, and the small inefficiencies this strategy exploits get corrected too fast.

## Important caveat

This project uses the **current S&P 500 composition** for all time periods, including 2007. Yahoo Finance did not have sufficient coverage for the actual 2007 constituents. This introduces survivorship bias — the companies still in the index today are by definition the ones that made it. Results for earlier years are likely somewhat optimistic as a consequence.

## Setup

```bash
pip install yfinance pandas numpy matplotlib seaborn
```

Then run the notebook top to bottom. The full history download in Section 4 covers 1993 to 2026 and takes a few minutes.

## Dependencies

- `yfinance`
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`

## Reference

Khandani, A. E., & Lo, A. W. (2007). *What Happened to the Quants in August 2007?*
Available at SSRN: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1015987
