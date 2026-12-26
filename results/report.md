# Optimization report

Generated: 2026-12-26 13:32 UTC

## Setup
- Random trials completed: 4 (max 200); time used: 314 min of 300 min budget - **stopped early on time budget**
- Minimum in-sample trades to qualify: 30
- Ranked on in-sample net P&L; out-of-sample shown only for the top 5
- In-sample before 2026-11-22 07:30:00+00:00; out-of-sample from 2026-11-22 07:30:00+00:00
- Costs: spread 0.3 + fee 0.1 per oz. P&L is $ per oz. Seed 42, replay step 4
- Trials that qualified (>= 30 in-sample trades): 4

## Current params.yaml (baseline)
| | trades | win | net | max DD |
|---|---|---|---|---|
| In-sample | 74 | 35% | 46.02 | 118.90 |
| Out-of-sample | 34 | 38% | -10.19 | 113.48 |

## Top 5 by in-sample net P&L
| Rank | Trial | IS trades | IS win | IS net | IS max DD | OOS trades | OOS win | OOS net | OOS max DD |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 3 | 38 | 37% | 214.13 | 36.43 | 27 | 44% | 71.45 | 54.54 |
| 2 | 1 | 69 | 39% | 169.70 | 52.17 | 31 | 39% | -44.76 | 144.00 |
| 3 | 4 | 55 | 35% | 33.76 | 98.31 | 26 | 38% | -205.70 | 253.17 |
| 4 | 2 | 54 | 33% | -8.94 | 96.95 | 30 | 50% | 114.30 | 80.82 |

## Parameters of the top trials
| Parameter | Current | #1 | #2 | #3 | #4 |
|---|---|---|---|---|---|
| combined.mss_max_age_bars | 15 | 10 | 28 | 20 | 12 |
| combined.weekly_pullback_bull | 0.985 | 0.9914 | 0.9728 | 0.9767 | 0.9754 |
| combined.weekly_pullback_bear | 1.015 | 1.0267 | 1.0235 | 1.0103 | 1.0241 |
| combined.sl_buffer_ob_mult | 0.2 | 0.2521 | 0.198 | 0.4772 | 0.1409 |
| combined.fallback_rr | 2.0 | 2.1801 | 1.7093 | 2.8146 | 2.0699 |
| percentage.d1_min_pullback_pct | 25.0 | 35.8528 | 17.5624 | 22.8669 | 23.9745 |
| percentage.h1_min_pullback_pct | 37.5 | 29.0664 | 43.5167 | 41.386 | 33.5989 |
| percentage.h1_zone_entry_fib | 0.375 | 0.3388 | 0.3863 | 0.3489 | 0.3161 |
| percentage.m5_mss_max_age_bars | 20 | 31 | 28 | 39 | 11 |
| percentage.sl_buffer_ob_mult | 0.1 | 0.1167 | 0.1555 | 0.2107 | 0.2324 |
| percentage.monthly_lookback_candles | 3 | 2 | 2 | 3 | 6 |
| liquidity_msnr.max_swing_sl_pips | 50 | 51 | 41 | 63 | 45 |
| liquidity_msnr.fibo2_shallow_entry | 0.145 | 0.1534 | 0.1219 | 0.114 | 0.1973 |
| liquidity_msnr.fibo2_deep_entry | 0.25 | 0.2367 | 0.2758 | 0.3117 | 0.2568 |
| liquidity_msnr.mss_max_age_bars | 15 | 22 | 8 | 25 | 25 |
| liquidity_msnr.fibo_lookback | 50 | 78 | 55 | 63 | 67 |
| liquidity_msnr.fallback_rr | 3.0 | 2.5399 | 3.432 | 3.494 | 3.6588 |
| msnr_detector.qm_swing_lookback | 5 | 8 | 8 | 6 | 7 |
| msnr_detector.qm_tolerance_pct | 2.0 | 2.2204 | 1.8624 | 2.7446 | 2.7136 |
| order_block.displacement_avg_window | 14 | 17 | 17 | 22 | 21 |
| order_block.displacement_range_mult | 1.5 | 2.09 | 1.784 | 1.6706 | 1.9506 |
| order_block.displacement_body_ratio | 0.7 | 0.795 | 0.5974 | 0.8491 | 0.7466 |
| confluence.min_combined | 6 | 4 | 4 | 5 | 4 |
| confluence.min_percentage | 5 | 4 | 4 | 7 | 8 |
| liquidity_msnr.fibo2_shallow_sl | 0.109 | 0.1389 | 0.1066 | 0.0939 | 0.1494 |
| liquidity_msnr.fibo2_deep_sl | 0.214 | 0.2133 | 0.2165 | 0.2771 | 0.1983 |

## How to read this
- 2 of the top 4 are also profitable out-of-sample.
- Few trades means noisy results; treat small gaps between trials as luck.
- Picking the best of many random trials overfits. Only trust a setting that also holds out-of-sample, and ideally re-test on newer data before using it.
- This report does not change params.yaml.
