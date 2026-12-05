wrote data/REPORT.md
elemetry — Empirical Report

Generated from the append-only forward-test data. Descriptive research; not financial advice or a trading recommendation.

- Recorded tokens: **930**
- Judged at 24h: **303**
- v1 (live rules), full sample: **NO_EDGE** — pass-group survival is not separable from reject-group survival (95% Wilson intervals overlap, or pass is worse)
- v2 (shadow rubric), full sample: **NO_EDGE** — pass-group survival is not separable from reject-group survival (95% Wilson intervals overlap, or pass is worse)

## Full-sample comparison (24h) — in-sample for v2

| version | group | bad / n | bad rate | 95% Wilson CI |
|---|---|---:|---:|---:|
| v1 | pass | 49/59 | 83.0% | 71.5%–90.5% |
| v1 | reject | 95/244 | 38.9% | 33.0%–45.2% |
| v2 shadow | pass | 24/38 | 63.2% | 47.3%–76.6% |
| v2 shadow | reject | 120/265 | 45.3% | 39.4%–51.3% |

## Out-of-time comparison (24h): tokens first seen on/after 2026-11-24 only

Judged tokens in the held-out window: **102**. v2 defaults were designed and locked on tokens first seen before this date.

| version | group | bad / n | bad rate | 95% Wilson CI |
|---|---|---:|---:|---:|
| v1 | pass | 18/20 | 90.0% | 69.9%–97.2% |
| v1 | reject | 31/82 | 37.8% | 28.1%–48.6% |
| v2 shadow | pass | 7/10 | 70.0% | 39.7%–89.2% |
| v2 shadow | reject | 42/92 | 45.6% | 35.9%–55.8% |

- v1 held-out status: **INSUFFICIENT_DATA**
- v2 shadow held-out status: **INSUFFICIENT_DATA**

## Time-series coverage

| window | expected | observed | missing | status | median LP delta % | median holder growth/h | median volume ratio |
|---|---:|---:|---:|---|---:|---:|---:|
| T+0m | 930 | 930 | 0 | NONE | n/a | n/a | n/a |
| T+30m | 904 | 255 | 649 | PARTIAL | -98.7 | n/a | 0 |
| T+2h | 904 | 255 | 649 | PARTIAL | -98.7 | n/a | 0 |
| T+6h | 904 | 255 | 649 | PARTIAL | -98.7 | n/a | 0 |
| T+24h | 826 | 255 | 571 | PARTIAL | -98.7 | n/a | 0 |

## Signals (24h)

| signal | flagged / known | sample (smaller group) | status | bad if flagged | lift over base rate | p-value (Fisher exact, two-sided) |
|---|---:|---:|---|---:|---:|---:|
| Buys < 40% of last-hour trades | 23/126 | 23 | INSUFFICIENT_DATA | 9% | 0.177x | 1.32e-05 |
| Rejected by v1 rules | 244/303 | 59 | PRELIMINARY | 39% | 0.819x | 6.66e-10 |
| Liquidity < $20k | 234/303 | 69 | PRELIMINARY | 39% | 0.827x | 1.23e-07 |
| 24h volume >= 200x liquidity | 24/303 | 24 | INSUFFICIENT_DATA | 8% | 0.175x | 2.88e-05 |
| Insider-linked wallets present | 59/126 | 59 | PRELIMINARY | 41% | 0.827x | 0.0778 |
| Top-10 holders >= 25% | 71/303 | 71 | PRELIMINARY | 59% | 1.24x | 0.0297 |
| Rejected by v2 rules | 265/303 | 38 | PRELIMINARY | 45% | 0.953x | 0.055 |
| Token younger than 4h | 271/303 | 32 | PRELIMINARY | 49% | 1.02x | 0.264 |
| No social links | 3/126 | 3 | INSUFFICIENT_DATA | 33% | 0.677x | 1 |
| Single wallet >= 10% | 0/16 | 0 | INSUFFICIENT_DATA | n/a | n/ax | n/a |
| Liquidity < 3% of market cap | 0/16 | 0 | INSUFFICIENT_DATA | n/a | n/ax | n/a |

## Interpretation

`STATISTICAL_EDGE_DETECTED` is reserved for a comparison with 30+ judged tokens per group and non-overlapping Wilson intervals; otherwise the status is `NO_EDGE` or `INSUFFICIENT_DATA`. Signal p-values are unadjusted for multiple comparisons, so with a dozen signals one will look significant by chance; only out-of-time confirmation counts. Holder-count and rolling-volume deltas are proxies: the data does not identify unique wallets, early-wallet distributions or causal mechanisms. No trading edge is asserted.
