# Does the pre-market score predict the regular session?

The [pre-market snapshot](premarket.md) describes how each stock is trading before the open.
This page tests whether that description carries information about what happens next:
**is a higher pre-market score followed by a better return from the 09:30 open to the 16:00
close, relative to SPY over the same hours?**

## Summary

*Last evaluated 2026-11-28 on 11,692 ticker-days (2023-11-29 to 2026-11-27), pre-market bars through 08:30 ET, data: alpaca-sip.*

| Metric | Estimate | 95% CI |
|---|---:|---:|
| Rank IC: pre-market score vs open-to-close return over SPY | -0.025 | [-0.055, +0.000] |
| Mean return gap: POSITIVE-or-better minus WEAK | +0.04% | [-0.18%, +0.22%] |
| Rank IC: gap vs SPY alone (negative = gaps fade) | -0.013 | |

The 95% interval includes zero, so the data do not show that the pre-market score predicts the regular session. It describes the pre-market well; it is not a forecast.


## Setup

- **Universe:** ALAB, AMD, AMZN, BE, CEG, DELL, ETN, FSLR, GEV, GOOG, IBM, MRVL, NVDA, SKHY, SPCX, TSLA, TSM, VST; benchmark SPY.
- **Sample:** 752 trading days, 11,692 ticker-days with a full pre-market score.
  0 ticker-days with a gap larger than 40% were dropped as
  likely data errors or corporate actions.
- **Data:** Alpaca SIP feed (trades from every U.S. exchange), 30-minute bars over about 3 years, split-adjusted. Includes pre-market volume.
- **Snapshot time:** pre-market bars that closed by 08:30 ET, the same
  snapshot the [daily pre-market page](premarket.md) shows.
- **Target:** open-to-close return minus SPY's open-to-close return. It begins after every input is
  known, so there is no look-ahead. Daily context comes from the previous completed session.
- **Uncertainty:** one-day targets do not overlap, but stocks move together within a day, so
  intervals come from a block bootstrap over dates.

## Returns by pre-market label

![Open-to-close relative return by pre-market label](figures/premarket_label_returns.png)

| label | n | mean | ci_lo | ci_hi | median | hit_rate |
|---|---:|---:|---:|---:|---:|---:|
| STRONG PRICE/VOLUME | 403 | +0.09% | -0.20% | +0.37% | -0.10% | 47.4% |
| POSITIVE | 729 | +0.06% | -0.12% | +0.26% | +0.02% | 50.6% |
| WATCH | 1,907 | -0.11% | -0.26% | +0.04% | -0.06% | 48.6% |
| WEAK | 8,653 | +0.03% | -0.05% | +0.13% | -0.03% | 49.3% |

## Baselines

| signal | ic |
|---|---:|
| Pre-market score (this model) | -0.025 |
| Gap vs SPY only | -0.013 |
| Gap / ATR only | -0.012 |
| Pre-market RVOL only | +0.001 |
| Prior close end-of-day score only | -0.019 |
| Shuffled score (null) | -0.020 |

The gap rows answer a classic market-microstructure question directly: a negative IC means
pre-market moves have tended to reverse after the open (gap fade); a positive IC means they
have tended to extend (gap continuation).

## Ablation

| removed | ic | change |
|---|---:|---:|
| gap | -0.022 | +0.003 |
| volume | -0.018 | +0.007 |
| level | -0.029 | -0.004 |
| context | -0.019 | +0.005 |

A negative *change* means removing the component lowers the IC, i.e. it was contributing.

## By ticker

| ticker | n | ic | mean_gap_abs |
|---|---:|---:|---:|
| ALAB | 656 | -0.006 | 2.10% |
| AMD | 752 | +0.017 | 1.57% |
| AMZN | 752 | -0.031 | 0.82% |
| BE | 751 | -0.005 | 2.10% |
| CEG | 685 | -0.002 | 1.10% |
| DELL | 747 | -0.055 | 1.44% |
| ETN | 567 | -0.072 | 1.10% |
| FSLR | 741 | -0.030 | 1.11% |
| GEV | 644 | -0.076 | 1.26% |
| GOOG | 752 | -0.031 | 0.81% |
| IBM | 738 | +0.003 | 0.65% |
| MRVL | 752 | -0.048 | 1.86% |
| NVDA | 752 | -0.058 | 1.21% |
| SKHY | 85 | +0.018 | 3.17% |
| SPCX | 103 | +0.002 | 1.55% |
| TSLA | 752 | -0.031 | 1.28% |
| TSM | 752 | -0.101 | 1.28% |
| VST | 711 | -0.017 | 1.32% |

## Limitations

- A few years of history for a handful of stocks; SPCX and SKHY add only a few months.
- Intraday prices are not dividend-adjusted; on ex-dividend days the measured gap includes the
  dividend. The effect is small for this universe.
- Open-to-close returns ignore the cost of trading at the open, when spreads are widest.
- 18 correlated stocks; several comparisons on the same data. Not investment advice.
