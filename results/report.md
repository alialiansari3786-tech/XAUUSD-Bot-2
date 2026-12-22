# Optimization report

Generated: 2026-12-05 15:47 UTC

## Setup
- Random trials completed: 8 (max 200); time used: 327 min of 300 min budget - **stopped early on time budget**
- Minimum in-sample trades to qualify: 30
- Ranked on in-sample net P&L; out-of-sample shown only for the top 5
- In-sample before 2026-11-07 15:30:00+00:00; out-of-sample from 2026-11-07 15:30:00+00:00
- Costs: spread 0.3 + fee 0.1 per oz. P&L is $ per oz. Seed 42, replay step 4
- Trials that qualified (>= 30 in-sample trades): 7

## Current params.yaml (baseline)
| | trades | win | net | max DD |
|---|---|---|---|---|
| In-sample | 65 | 34% | 7.00 | 118.90 |
| Out-of-sample | 19 | 47% | 233.51 | 52.91 |

## Top 5 by in-sample net P&L
| Rank | Trial | IS trades | IS win | IS net | IS max DD | OOS trades | OOS win | OOS net | OOS max DD |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 60 | 40% | 173.01 | 52.17 | 17 | 41% | 36.16 | 58.46 |
| 2 | 3 | 30 | 37% | 172.81 | 36.43 | 15 | 40% | 91.81 | 34.42 |
| 3 | 7 | 55 | 47% | 168.97 | 43.81 | 17 | 41% | 63.41 | 70.81 |
| 4 | 6 | 74 | 39% | 99.72 | 67.27 | 25 | 48% | 120.75 | 102.58 |
| 5 | 8 | 40 | 35% | 79.35 | 57.29 | 15 | 40% | 23.76 | 67.18 |

## Parameters of the top trials
| Parameter | Current | #1 | #2 | #3 | #4 | #5 |
|---|---|---|---|---|---|---|
| combined.mss_max_age_bars | 15 | 28 | 10 | 23 | 11 | 9 |
| combined.weekly_pullback_bull | 0.985 | 0.9728 | 0.9914 | 0.9937 | 0.9918 | 0.9757 |
| combined.weekly_pullback_bear | 1.015 | 1.0235 | 1.0267 | 1.0091 | 1.0125 | 1.0276 |
| combined.sl_buffer_ob_mult | 0.2 | 0.198 | 0.2521 | 0.3111 | 0.3556 | 0.4439 |
| combined.fallback_rr | 2.0 | 1.7093 | 2.1801 | 2.4099 | 2.4135 | 1.6063 |
| percentage.d1_min_pullback_pct | 25.0 | 17.5624 | 35.8528 | 39.1091 | 18.821 | 20.9501 |
| percentage.h1_min_pullback_pct | 37.5 | 43.5167 | 29.0664 | 48.2228 | 44.0628 | 41.7244 |
| percentage.h1_zone_entry_fib | 0.375 | 0.3863 | 0.3388 | 0.4388 | 0.3848 | 0.3036 |
| percentage.m5_mss_max_age_bars | 20 | 28 | 31 | 32 | 34 | 14 |
| percentage.sl_buffer_ob_mult | 0.1 | 0.1555 | 0.1167 | 0.1003 | 0.2806 | 0.2308 |
| percentage.monthly_lookback_candles | 3 | 2 | 2 | 4 | 2 | 6 |
| liquidity_msnr.max_swing_sl_pips | 50 | 41 | 51 | 81 | 71 | 90 |
| liquidity_msnr.fibo2_shallow_entry | 0.145 | 0.1219 | 0.1534 | 0.1995 | 0.1489 | 0.1243 |
| liquidity_msnr.fibo2_deep_entry | 0.25 | 0.2758 | 0.2367 | 0.2975 | 0.2168 | 0.2709 |
| liquidity_msnr.mss_max_age_bars | 15 | 8 | 22 | 22 | 19 | 21 |
| liquidity_msnr.fibo_lookback | 50 | 55 | 78 | 96 | 69 | 54 |
| liquidity_msnr.fallback_rr | 3.0 | 3.432 | 2.5399 | 2.903 | 2.4789 | 2.1887 |
| msnr_detector.qm_swing_lookback | 5 | 8 | 8 | 4 | 4 | 8 |
| msnr_detector.qm_tolerance_pct | 2.0 | 1.8624 | 2.2204 | 1.0617 | 2.695 | 1.5776 |
| order_block.displacement_avg_window | 14 | 17 | 17 | 20 | 12 | 23 |
| order_block.displacement_range_mult | 1.5 | 1.784 | 2.09 | 1.2273 | 1.3113 | 1.7344 |
| order_block.displacement_body_ratio | 0.7 | 0.5974 | 0.795 | 0.6939 | 0.6701 | 0.8023 |
| confluence.min_combined | 6 | 4 | 4 | 8 | 4 | 4 |
| confluence.min_percentage | 5 | 4 | 4 | 4 | 7 | 8 |
| liquidity_msnr.fibo2_shallow_sl | 0.109 | 0.1066 | 0.1389 | 0.14 | 0.1327 | 0.1073 |
| liquidity_msnr.fibo2_deep_sl | 0.214 | 0.2165 | 0.2133 | 0.2609 | 0.1587 | 0.2334 |

## How to read this
- 5 of the top 5 are also profitable out-of-sample.
- Few trades means noisy results; treat small gaps between trials as luck.
- Picking the best of many random trials overfits. Only trust a setting that also holds out-of-sample, and ideally re-test on newer data before using it.
- This report does not change params.yaml.
