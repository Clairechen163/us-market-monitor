# Does the score predict anything?

The daily monitor describes how well price, volume and trend line up today. This page
tests a stronger claim: **is a higher score at today's close followed by better
performance relative to the S&P 500 over the next 5 trading days?**

## Summary

*Last evaluated 2026-12-13 on 18,685 ticker-days (2022-01-11 to 2026-12-04), 5-day horizon, data: yahoo.*

| Metric | Estimate | 95% CI |
|---|---:|---:|
| Rank IC: score vs forward return over SPY | -0.002 | [-0.042, +0.032] |
| Rank IC, non-overlapping windows only | -0.006 | |
| Mean return gap: POSITIVE-or-better minus WEAK | +0.39% | [-0.21%, +0.98%] |
| Out-of-sample AUC: hand weights vs learned weights | 0.495 vs 0.493 | |

The 95% interval for the IC includes zero, so the data do not support a claim that the score predicts forward relative returns. That is a legitimate finding: the score is useful as a description of today's move, not as a forecast.



## Setup

- **Universe:** ALAB, AMD, AMZN, BE, CEG, DELL, ETN, FSLR, GEV, GOOG, IBM, MRVL, NVDA, SKHY, SPCX, TSLA, TSM, VST; benchmark SPY.
- **Sample:** 1,230 trading days, 18,685 ticker-days with a full score.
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
| STRONG PRICE/VOLUME | 1,534 | +0.80% | +0.05% | +1.73% | +0.29% | 52.3% |
| POSITIVE | 3,825 | +0.76% | +0.28% | +1.23% | +0.26% | 52.5% |
| WATCH | 3,962 | +0.56% | +0.07% | +1.06% | +0.18% | 51.6% |
| WEAK | 9,364 | +0.38% | +0.00% | +0.82% | +0.17% | 51.6% |

## Stability

The full-sample IC can hide periods where the relationship flips sign.

![Rolling IC](figures/rolling_ic.png)

| year | n | ic |
|---|---:|---:|
| 2022 | 3,395 | +0.011 |
| 2023 | 3,500 | -0.060 |
| 2024 | 3,876 | +0.037 |
| 2025 | 4,000 | -0.002 |
| 2026 | 3,914 | -0.054 |

By ticker:

| ticker | n | ic | first_date |
|---|---:|---:|---:|
| ALAB | 661 | +0.105 | 2024-04-18 |
| AMD | 1,230 | +0.028 | 2022-01-11 |
| AMZN | 1,230 | -0.110 | 2022-01-11 |
| BE | 1,230 | +0.011 | 2022-01-11 |
| CEG | 1,195 | +0.005 | 2022-03-03 |
| DELL | 1,230 | -0.037 | 2022-01-11 |
| ETN | 1,230 | -0.034 | 2022-01-11 |
| FSLR | 1,230 | -0.068 | 2022-01-11 |
| GEV | 653 | +0.008 | 2024-04-30 |
| GOOG | 1,230 | -0.013 | 2022-01-11 |
| IBM | 1,230 | +0.026 | 2022-01-11 |
| MRVL | 1,230 | -0.033 | 2022-01-11 |
| NVDA | 1,230 | -0.011 | 2022-01-11 |
| SKHY | 84 | -0.238 | 2026-08-07 |
| SPCX | 102 | -0.063 | 2026-07-14 |
| TSLA | 1,230 | +0.021 | 2022-01-11 |
| TSM | 1,230 | -0.004 | 2022-01-11 |
| VST | 1,230 | +0.018 | 2022-01-11 |

## Baselines and ablation

A composite only earns its complexity if it beats its simplest ingredients. Each ablation row
re-scores the full history with one component removed and the rest re-weighted to 100.

![Signal comparison](figures/signal_comparison.png)

| signal | ic |
|---|---:|
| Composite score (this model) | -0.002 |
| 20-day return only (momentum) | +0.010 |
| 20-day return vs SPY only | +0.010 |
| RVOL20 only | +0.023 |
| Shuffled score (null) | -0.002 |

| removed | ic | change |
|---|---:|---:|
| trend | +0.001 | +0.004 |
| volume | -0.003 | -0.001 |
| breakout | -0.005 | -0.002 |
| momentum | -0.001 | +0.001 |
| relative_strength | -0.002 | +0.000 |

A negative *change* means removing the component hurts, i.e. it was contributing.

## Hand-chosen vs learned weights

The 25/25/20/15/15 weights were set by judgement. To check whether data would choose
differently, a logistic regression on the five component scores is refit every quarter on an
expanding window and used only to score later dates. A 5-day gap separates
each training cut-off from the test period so overlapping targets cannot leak.

Out-of-sample period: 2023-01-12 onward, 15,192 ticker-days.

| Model | AUC (target: beats SPY) | Spearman IC |
|---|---:|---:|
| Hand-weighted score | 0.495 | -0.010 |
| Walk-forward logistic regression | 0.493 | -0.019 |

Learning the weights from data does not beat the hand-chosen weights out of sample. With this little data, the simpler fixed-weight model is preferable.

## Limitations

- 18 stocks is a small, concentrated, highly correlated universe. Results may not
  generalise to other sectors or periods. Recent listings contribute only a few months of data.
- Several baselines, ablations and a model are compared on the same data. Treat any single
  small difference as noise unless it holds up out of sample.
- Yahoo Finance adjusted prices; no transaction costs, no survivorship-bias control.
- A positive IC is a statistical association, not a trading strategy and not evidence of
  institutional buying.
