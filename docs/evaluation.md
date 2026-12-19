# Does the score predict anything?

The daily monitor describes how well price, volume and trend line up today. This page
tests a stronger claim: **is a higher score at today's close followed by better
performance relative to the S&P 500 over the next 5 trading days?**

## Summary

*Last evaluated 2026-12-19 on 18,710 ticker-days (2022-01-19 to 2026-12-11), 5-day horizon, data: yahoo.*

| Metric | Estimate | 95% CI |
|---|---:|---:|
| Rank IC: score vs forward return over SPY | -0.009 | [-0.043, +0.030] |
| Rank IC, non-overlapping windows only | -0.007 | |
| Mean return gap: POSITIVE-or-better minus WEAK | +0.33% | [-0.24%, +0.94%] |
| Out-of-sample AUC: hand weights vs learned weights | 0.493 vs 0.500 | |

The 95% interval for the IC includes zero, so the data do not support a claim that the score predicts forward relative returns. That is a legitimate finding: the score is useful as a description of today's move, not as a forecast.



## Setup

- **Universe:** ALAB, AMD, AMZN, BE, CEG, DELL, ETN, FSLR, GEV, GOOG, IBM, MRVL, NVDA, SKHY, SPCX, TSLA, TSM, VST; benchmark SPY.
- **Sample:** 1,230 trading days, 18,710 ticker-days with a full score.
  Rows labelled *INSUFFICIENT DATA* (too little history, e.g. right after an IPO) are excluded.
- **Target:** 5-day forward return minus SPY's forward return over the same days.
- **No look-ahead:** every indicator at day *t* uses data through the close of *t* only;
  this is enforced by a unit test that perturbs future prices.
- **Uncertainty:** forward windows overlap and stocks move together, so observations are not
  independent. Confidence intervals use a moving-block bootstrap that resamples 20-day blocks
  of dates, keeping both serial and cross-sectional correlation intact.

## Returns by signal label

![Forward relative return by label](figures/label_returns.png)

| label | n | mean | ci_lo | ci_hi | median | hit_rate |
|---|---:|---:|---:|---:|---:|---:|
| STRONG PRICE/VOLUME | 1,535 | +0.82% | +0.05% | +1.72% | +0.31% | 52.4% |
| POSITIVE | 3,832 | +0.75% | +0.27% | +1.24% | +0.26% | 52.4% |
| WATCH | 3,965 | +0.56% | +0.04% | +1.10% | +0.15% | 51.5% |
| WEAK | 9,378 | +0.44% | +0.03% | +0.85% | +0.21% | 52.0% |

## Stability

The full-sample IC can hide periods where the relationship flips sign.

![Rolling IC](figures/rolling_ic.png)

| year | n | ic |
|---|---:|---:|
| 2022 | 3,330 | -0.000 |
| 2023 | 3,500 | -0.060 |
| 2024 | 3,876 | +0.037 |
| 2025 | 4,000 | -0.002 |
| 2026 | 4,004 | -0.068 |

By ticker:

| ticker | n | ic | first_date |
|---|---:|---:|---:|
| ALAB | 666 | +0.092 | 2024-04-18 |
| AMD | 1,230 | +0.018 | 2022-01-19 |
| AMZN | 1,230 | -0.119 | 2022-01-19 |
| BE | 1,230 | +0.004 | 2022-01-19 |
| CEG | 1,200 | -0.002 | 2022-03-03 |
| DELL | 1,230 | -0.035 | 2022-01-19 |
| ETN | 1,230 | -0.038 | 2022-01-19 |
| FSLR | 1,230 | -0.073 | 2022-01-19 |
| GEV | 658 | -0.003 | 2024-04-30 |
| GOOG | 1,230 | -0.012 | 2022-01-19 |
| IBM | 1,230 | +0.022 | 2022-01-19 |
| MRVL | 1,230 | -0.044 | 2022-01-19 |
| NVDA | 1,230 | -0.021 | 2022-01-19 |
| SKHY | 89 | -0.246 | 2026-08-07 |
| SPCX | 107 | -0.067 | 2026-07-14 |
| TSLA | 1,230 | +0.014 | 2022-01-19 |
| TSM | 1,230 | -0.007 | 2022-01-19 |
| VST | 1,230 | +0.015 | 2022-01-19 |

## Baselines and ablation

A composite only earns its complexity if it beats its simplest ingredients. Each ablation row
re-scores the full history with one component removed and the rest re-weighted to 100.

![Signal comparison](figures/signal_comparison.png)

| signal | ic |
|---|---:|
| Composite score (this model) | -0.009 |
| 20-day return only (momentum) | +0.005 |
| 20-day return vs SPY only | +0.006 |
| RVOL20 only | +0.024 |
| Shuffled score (null) | -0.010 |

| removed | ic | change |
|---|---:|---:|
| trend | -0.004 | +0.004 |
| volume | -0.010 | -0.001 |
| breakout | -0.011 | -0.002 |
| momentum | -0.007 | +0.002 |
| relative_strength | -0.008 | +0.000 |

A negative *change* means removing the component hurts, i.e. it was contributing.

## Hand-chosen vs learned weights

The 25/25/20/15/15 weights were set by judgement. To check whether data would choose
differently, a logistic regression on the five component scores is refit every quarter on an
expanding window and used only to score later dates. A 5-day gap separates
each training cut-off from the test period so overlapping targets cannot leak.

Out-of-sample period: 2023-01-20 onward, 15,212 ticker-days.

| Model | AUC (target: beats SPY) | Spearman IC |
|---|---:|---:|
| Hand-weighted score | 0.493 | -0.014 |
| Walk-forward logistic regression | 0.500 | -0.004 |

Learning the weights from data does not beat the hand-chosen weights out of sample. With this little data, the simpler fixed-weight model is preferable.

## Limitations

- 18 stocks is a small, concentrated, highly correlated universe. Results may not
  generalise to other sectors or periods. Recent listings contribute only a few months of data.
- Several baselines, ablations and a model are compared on the same data. Treat any single
  small difference as noise unless it holds up out of sample.
- Yahoo Finance adjusted prices; no transaction costs, no survivorship-bias control.
- A positive IC is a statistical association, not a trading strategy and not evidence of
  institutional buying.
