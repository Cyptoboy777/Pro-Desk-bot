wrote data/REPORT.md
elemetry — Empirical Report

Generated from the append-only forward-test data. Descriptive research; not financial advice or a trading recommendation.

- Recorded tokens: **2401**
- Judged at 24h: **307**
- v1 (live rules), full sample: **NO_EDGE** — pass-group survival is not separable from reject-group survival (95% Wilson intervals overlap, or pass is worse)
- v2 (shadow rubric), full sample: **NO_EDGE** — pass-group survival is not separable from reject-group survival (95% Wilson intervals overlap, or pass is worse)

## Full-sample comparison (24h) — in-sample for v2

| version | group | bad / n | bad rate | 95% Wilson CI |
|---|---|---:|---:|---:|
| v1 | pass | 49/59 | 83.0% | 71.5%–90.5% |
| v1 | reject | 97/248 | 39.1% | 33.2%–45.3% |
| v2 shadow | pass | 24/38 | 63.2% | 47.3%–76.6% |
| v2 shadow | reject | 122/269 | 45.4% | 39.5%–51.3% |

## Out-of-time comparison (24h): tokens first seen on/after 2026-11-24 only

Judged tokens in the held-out window: **106**. v2 defaults were designed and locked on tokens first seen before this date.

| version | group | bad / n | bad rate | 95% Wilson CI |
|---|---|---:|---:|---:|
| v1 | pass | 18/20 | 90.0% | 69.9%–97.2% |
| v1 | reject | 33/86 | 38.4% | 28.8%–48.9% |
| v2 shadow | pass | 7/10 | 70.0% | 39.7%–89.2% |
| v2 shadow | reject | 44/96 | 45.8% | 36.2%–55.8% |

- v1 held-out status: **INSUFFICIENT_DATA**
- v2 shadow held-out status: **INSUFFICIENT_DATA**

## Time-series coverage

| window | expected | observed | missing | status | median LP delta % | median holder growth/h | median volume ratio |
|---|---:|---:|---:|---|---:|---:|---:|
| T+0m | 2401 | 2401 | 0 | NONE | n/a | n/a | n/a |
| T+30m | 2377 | 1245 | 1132 | PARTIAL | -100 | -0.295 | 0 |
| T+2h | 2377 | 1245 | 1132 | PARTIAL | -100 | -0.295 | 0 |
| T+6h | 2377 | 1245 | 1132 | PARTIAL | -100 | -0.295 | 0 |
| T+24h | 2290 | 1245 | 1045 | PARTIAL | -100 | -0.295 | 0 |

## Signals (24h)

| signal | flagged / known | sample (smaller group) | status | bad if flagged | lift over base rate | p-value (Fisher exact, two-sided) |
|---|---:|---:|---|---:|---:|---:|
| Buys < 40% of last-hour trades | 23/130 | 23 | INSUFFICIENT_DATA | 9% | 0.177x | 1.4e-05 |
| Rejected by v1 rules | 248/307 | 59 | PRELIMINARY | 39% | 0.822x | 7.18e-10 |
| Liquidity < $20k | 237/307 | 70 | PRELIMINARY | 39% | 0.825x | 6.89e-08 |
| 24h volume >= 200x liquidity | 24/307 | 24 | INSUFFICIENT_DATA | 8% | 0.175x | 2.87e-05 |
| Single wallet >= 10% | 1/20 | 1 | INSUFFICIENT_DATA | 0% | 0x | 1 |
| Insider-linked wallets present | 60/130 | 60 | PRELIMINARY | 42% | 0.846x | 0.118 |
| Top-10 holders >= 25% | 73/307 | 73 | PRELIMINARY | 59% | 1.24x | 0.0316 |
| Rejected by v2 rules | 269/307 | 38 | PRELIMINARY | 45% | 0.954x | 0.0553 |
| Token younger than 4h | 275/307 | 32 | PRELIMINARY | 49% | 1.02x | 0.265 |
| No social links | 3/130 | 3 | INSUFFICIENT_DATA | 33% | 0.677x | 1 |
| Liquidity < 3% of market cap | 0/20 | 0 | INSUFFICIENT_DATA | n/a | n/ax | n/a |

## Interpretation

`STATISTICAL_EDGE_DETECTED` is reserved for a comparison with 30+ judged tokens per group and non-overlapping Wilson intervals; otherwise the status is `NO_EDGE` or `INSUFFICIENT_DATA`. Signal p-values are unadjusted for multiple comparisons, so with a dozen signals one will look significant by chance; only out-of-time confirmation counts. Holder-count and rolling-volume deltas are proxies: the data does not identify unique wallets, early-wallet distributions or causal mechanisms. No trading edge is asserted.
