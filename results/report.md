# Optimization report

Generated: 2026-12-20 12:51 UTC

## Setup
- Random trials completed: 6 (max 200); time used: 307 min of 300 min budget - **stopped early on time budget**
- Minimum in-sample trades to qualify: 30
- Ranked on in-sample net P&L; out-of-sample shown only for the top 5
- In-sample before 2026-11-17 08:30:00+00:00; out-of-sample from 2026-11-17 08:30:00+00:00
- Costs: spread 0.3 + fee 0.1 per oz. P&L is $ per oz. Seed 42, replay step 4
- Trials that qualified (>= 30 in-sample trades): 5

## Current params.yaml (baseline)
| | trades | win | net | max DD |
|---|---|---|---|---|
| In-sample | 71 | 35% | 68.02 | 118.90 |
| Out-of-sample | 28 | 39% | -45.37 | 105.40 |

## Top 5 by in-sample net P&L
| Rank | Trial | IS trades | IS win | IS net | IS max DD | OOS trades | OOS win | OOS net | OOS max DD |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 3 | 34 | 38% | 236.26 | 36.43 | 24 | 42% | 42.21 | 54.54 |
| 2 | 1 | 66 | 39% | 191.70 | 52.17 | 27 | 41% | -100.43 | 139.97 |
| 3 | 6 | 82 | 40% | 147.53 | 67.27 | 34 | 53% | -122.43 | 164.44 |
| 4 | 4 | 52 | 35% | 35.10 | 98.31 | 22 | 36% | -214.19 | 253.17 |
| 5 | 2 | 51 | 33% | 13.06 | 96.95 | 25 | 52% | 40.85 | 80.82 |

## Parameters of the top trials
| Parameter | Current | #1 | #2 | #3 | #4 | #5 |
|---|---|---|---|---|---|---|
| combined.mss_max_age_bars | 15 | 10 | 28 | 11 | 20 | 12 |
| combined.weekly_pullback_bull | 0.985 | 0.9914 | 0.9728 | 0.9918 | 0.9767 | 0.9754 |
| combined.weekly_pullback_bear | 1.015 | 1.0267 | 1.0235 | 1.0125 | 1.0103 | 1.0241 |
| combined.sl_buffer_ob_mult | 0.2 | 0.2521 | 0.198 | 0.3556 | 0.4772 | 0.1409 |
| combined.fallback_rr | 2.0 | 2.1801 | 1.7093 | 2.4135 | 2.8146 | 2.0699 |
| percentage.d1_min_pullback_pct | 25.0 | 35.8528 | 17.5624 | 18.821 | 22.8669 | 23.9745 |
| percentage.h1_min_pullback_pct | 37.5 | 29.0664 | 43.5167 | 44.0628 | 41.386 | 33.5989 |
| percentage.h1_zone_entry_fib | 0.375 | 0.3388 | 0.3863 | 0.3848 | 0.3489 | 0.3161 |
| percentage.m5_mss_max_age_bars | 20 | 31 | 28 | 34 | 39 | 11 |
| percentage.sl_buffer_ob_mult | 0.1 | 0.1167 | 0.1555 | 0.2806 | 0.2107 | 0.2324 |
| percentage.monthly_lookback_candles | 3 | 2 | 2 | 2 | 3 | 6 |
| liquidity_msnr.max_swing_sl_pips | 50 | 51 | 41 | 71 | 63 | 45 |
| liquidity_msnr.fibo2_shallow_entry | 0.145 | 0.1534 | 0.1219 | 0.1489 | 0.114 | 0.1973 |
| liquidity_msnr.fibo2_deep_entry | 0.25 | 0.2367 | 0.2758 | 0.2168 | 0.3117 | 0.2568 |
| liquidity_msnr.mss_max_age_bars | 15 | 22 | 8 | 19 | 25 | 25 |
| liquidity_msnr.fibo_lookback | 50 | 78 | 55 | 69 | 63 | 67 |
| liquidity_msnr.fallback_rr | 3.0 | 2.5399 | 3.432 | 2.4789 | 3.494 | 3.6588 |
| msnr_detector.qm_swing_lookback | 5 | 8 | 8 | 4 | 6 | 7 |
| msnr_detector.qm_tolerance_pct | 2.0 | 2.2204 | 1.8624 | 2.695 | 2.7446 | 2.7136 |
| order_block.displacement_avg_window | 14 | 17 | 17 | 12 | 22 | 21 |
| order_block.displacement_range_mult | 1.5 | 2.09 | 1.784 | 1.3113 | 1.6706 | 1.9506 |
| order_block.displacement_body_ratio | 0.7 | 0.795 | 0.5974 | 0.6701 | 0.8491 | 0.7466 |
| confluence.min_combined | 6 | 4 | 4 | 4 | 5 | 4 |
| confluence.min_percentage | 5 | 4 | 4 | 7 | 7 | 8 |
| liquidity_msnr.fibo2_shallow_sl | 0.109 | 0.1389 | 0.1066 | 0.1327 | 0.0939 | 0.1494 |
| liquidity_msnr.fibo2_deep_sl | 0.214 | 0.2133 | 0.2165 | 0.1587 | 0.2771 | 0.1983 |

## How to read this
- 2 of the top 5 are also profitable out-of-sample.
- Few trades means noisy results; treat small gaps between trials as luck.
- Picking the best of many random trials overfits. Only trust a setting that also holds out-of-sample, and ideally re-test on newer data before using it.
- This report does not change params.yaml.
