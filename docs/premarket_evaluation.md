# Does the pre-market score predict the regular session?

The [pre-market snapshot](premarket.md) describes how each stock is trading before the open.
This page tests whether that description carries information about what happens next:
**is a higher pre-market score followed by a better return from the 09:30 open to the 16:00
close, relative to SPY over the same hours?**

## Summary

*Last evaluated 2026-12-26 on 11,817 ticker-days (2023-12-27 to 2026-12-24), pre-market bars through 08:30 ET, data: alpaca-sip.*

| Metric | Estimate | 95% CI |
|---|---:|---:|
| Rank IC: pre-market score vs open-to-close return over SPY | -0.029 | [-0.058, +0.000] |
| Mean return gap: POSITIVE-or-better minus WEAK | -0.00% | [-0.21%, +0.21%] |
| Rank IC: gap vs SPY alone (negative = gaps fade) | -0.014 | |

The 95% interval includes zero, so the data do not show that the pre-market score predicts the regular session. It describes the pre-market well; it is not a forecast.


## Setup

- **Universe:** ALAB, AMD, AMZN, BE, CEG, DELL, ETN, FSLR, GEV, GOOG, IBM, MRVL, NVDA, SKHY, SPCX, TSLA, TSM, VST; benchmark SPY.
- **Sample:** 752 trading days, 11,817 ticker-days with a full pre-market score.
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
| STRONG PRICE/VOLUME | 399 | +0.10% | -0.22% | +0.39% | -0.10% | 47.6% |
| POSITIVE | 728 | +0.03% | -0.16% | +0.20% | -0.01% | 49.6% |
| WATCH | 1,883 | -0.11% | -0.27% | +0.02% | -0.09% | 48.2% |
| WEAK | 8,807 | +0.05% | -0.04% | +0.14% | -0.01% | 49.7% |

## Baselines

| signal | ic |
|---|---:|
| Pre-market score (this model) | -0.029 |
| Gap vs SPY only | -0.014 |
| Gap / ATR only | -0.013 |
| Pre-market RVOL only | +0.004 |
| Prior close end-of-day score only | -0.025 |
| Shuffled score (null) | +0.017 |

The gap rows answer a classic market-microstructure question directly: a negative IC means
pre-market moves have tended to reverse after the open (gap fade); a positive IC means they
have tended to extend (gap continuation).

## Ablation

| removed | ic | change |
|---|---:|---:|
| gap | -0.027 | +0.002 |
| volume | -0.025 | +0.005 |
| level | -0.032 | -0.002 |
| context | -0.022 | +0.008 |

A negative *change* means removing the component lowers the IC, i.e. it was contributing.

## By ticker

| ticker | n | ic | mean_gap_abs |
|---|---:|---:|---:|
| ALAB | 675 | -0.008 | 2.13% |
| AMD | 752 | +0.017 | 1.61% |
| AMZN | 752 | -0.038 | 0.82% |
| BE | 751 | -0.011 | 2.14% |
| CEG | 701 | -0.005 | 1.11% |
| DELL | 749 | -0.074 | 1.48% |
| ETN | 581 | -0.068 | 1.11% |
| FSLR | 742 | -0.019 | 1.11% |
| GEV | 663 | -0.079 | 1.28% |
| GOOG | 752 | -0.025 | 0.82% |
| IBM | 739 | -0.002 | 0.67% |
| MRVL | 752 | -0.050 | 1.90% |
| NVDA | 752 | -0.057 | 1.25% |
| SKHY | 104 | +0.025 | 3.12% |
| SPCX | 122 | -0.067 | 1.47% |
| TSLA | 752 | -0.033 | 1.30% |
| TSM | 752 | -0.108 | 1.31% |
| VST | 726 | -0.027 | 1.33% |

## Limitations

- A few years of history for a handful of stocks; SPCX and SKHY add only a few months.
- Intraday prices are not dividend-adjusted; on ex-dividend days the measured gap includes the
  dividend. The effect is small for this universe.
- Open-to-close returns ignore the cost of trading at the open, when spreads are widest.
- 18 correlated stocks; several comparisons on the same data. Not investment advice.
