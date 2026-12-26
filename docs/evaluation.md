# Does the score predict anything?

The daily monitor describes how well price, volume and trend line up today. This page
tests a stronger claim: **is a higher score at today's close followed by better
performance relative to the S&P 500 over the next 5 trading days?**

## Summary

*Last evaluated 2026-12-26 on 18,730 ticker-days (2022-01-25 to 2026-12-17), 5-day horizon, data: yahoo.*

| Metric | Estimate | 95% CI |
|---|---:|---:|
| Rank IC: score vs forward return over SPY | -0.013 | [-0.047, +0.027] |
| Rank IC, non-overlapping windows only | -0.002 | |
| Mean return gap: POSITIVE-or-better minus WEAK | +0.27% | [-0.25%, +0.94%] |
| Out-of-sample AUC: hand weights vs learned weights | 0.492 vs 0.500 | |

The 95% interval for the IC includes zero, so the data do not support a claim that the score predicts forward relative returns. That is a legitimate finding: the score is useful as a description of today's move, not as a forecast.



## Setup

- **Universe:** ALAB, AMD, AMZN, BE, CEG, DELL, ETN, FSLR, GEV, GOOG, IBM, MRVL, NVDA, SKHY, SPCX, TSLA, TSM, VST; benchmark SPY.
- **Sample:** 1,230 trading days, 18,730 ticker-days with a full score.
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
| STRONG PRICE/VOLUME | 1,530 | +0.82% | +0.02% | +1.72% | +0.31% | 52.5% |
| POSITIVE | 3,832 | +0.74% | +0.28% | +1.27% | +0.25% | 52.3% |
| WATCH | 3,960 | +0.56% | +0.08% | +1.09% | +0.17% | 51.6% |
| WEAK | 9,408 | +0.49% | +0.07% | +0.86% | +0.25% | 52.3% |

## Stability

The full-sample IC can hide periods where the relationship flips sign.

![Rolling IC](figures/rolling_ic.png)

| year | n | ic |
|---|---:|---:|
| 2022 | 3,278 | -0.008 |
| 2023 | 3,500 | -0.061 |
| 2024 | 3,876 | +0.037 |
| 2025 | 4,000 | -0.002 |
| 2026 | 4,076 | -0.078 |

By ticker:

| ticker | n | ic | first_date |
|---|---:|---:|---:|
| ALAB | 670 | +0.086 | 2024-04-18 |
| AMD | 1,230 | +0.007 | 2022-01-25 |
| AMZN | 1,230 | -0.125 | 2022-01-25 |
| BE | 1,230 | -0.006 | 2022-01-25 |
| CEG | 1,204 | -0.005 | 2022-03-03 |
| DELL | 1,230 | -0.040 | 2022-01-25 |
| ETN | 1,230 | -0.037 | 2022-01-25 |
| FSLR | 1,230 | -0.072 | 2022-01-25 |
| GEV | 662 | -0.009 | 2024-04-30 |
| GOOG | 1,230 | -0.018 | 2022-01-25 |
| IBM | 1,230 | +0.025 | 2022-01-25 |
| MRVL | 1,230 | -0.052 | 2022-01-25 |
| NVDA | 1,230 | -0.030 | 2022-01-25 |
| SKHY | 93 | -0.260 | 2026-08-07 |
| SPCX | 111 | -0.100 | 2026-07-14 |
| TSLA | 1,230 | +0.013 | 2022-01-25 |
| TSM | 1,230 | -0.010 | 2022-01-25 |
| VST | 1,230 | +0.012 | 2022-01-25 |

## Baselines and ablation

A composite only earns its complexity if it beats its simplest ingredients. Each ablation row
re-scores the full history with one component removed and the rest re-weighted to 100.

![Signal comparison](figures/signal_comparison.png)

| signal | ic |
|---|---:|
| Composite score (this model) | -0.013 |
| 20-day return only (momentum) | +0.000 |
| 20-day return vs SPY only | +0.003 |
| RVOL20 only | +0.025 |
| Shuffled score (null) | -0.001 |

| removed | ic | change |
|---|---:|---:|
| trend | -0.008 | +0.005 |
| volume | -0.014 | -0.001 |
| breakout | -0.016 | -0.002 |
| momentum | -0.012 | +0.001 |
| relative_strength | -0.013 | +0.000 |

A negative *change* means removing the component hurts, i.e. it was contributing.

## Hand-chosen vs learned weights

The 25/25/20/15/15 weights were set by judgement. To check whether data would choose
differently, a logistic regression on the five component scores is refit every quarter on an
expanding window and used only to score later dates. A 5-day gap separates
each training cut-off from the test period so overlapping targets cannot leak.

Out-of-sample period: 2023-01-26 onward, 15,228 ticker-days.

| Model | AUC (target: beats SPY) | Spearman IC |
|---|---:|---:|
| Hand-weighted score | 0.492 | -0.018 |
| Walk-forward logistic regression | 0.500 | -0.002 |

Learning the weights from data does not beat the hand-chosen weights out of sample. With this little data, the simpler fixed-weight model is preferable.

## Limitations

- 18 stocks is a small, concentrated, highly correlated universe. Results may not
  generalise to other sectors or periods. Recent listings contribute only a few months of data.
- Several baselines, ablations and a model are compared on the same data. Treat any single
  small difference as noise unless it holds up out of sample.
- Yahoo Finance adjusted prices; no transaction costs, no survivorship-bias control.
- A positive IC is a statistical association, not a trading strategy and not evidence of
  institutional buying.
