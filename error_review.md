# Error Review — Scheme B (GroupKFold by `loom_id`)

Out of **201** usable labeled recordings, Scheme B (`GroupKFold`, 4 folds) made **21 errors** (Macro-F1: **0.859 ± 0.078**).

## Key Error Patterns
- **`belt_slip` → `normal` (9 cases):** Mild slip events where `running_speed_hz` stayed close to 10 Hz, causing overlap with normal looms.
- **`normal` → `bearing_wear` (6 cases):** Healthy looms with higher ambient/structural energy in `band_500_1000`.
- **`misalignment` → `normal` (4 cases):** Lower-severity misalignment where `harmonic_2x_ratio` was weaker on unseen looms.
- **`bearing_wear` → `normal` (2 cases):** Early-stage bearing wear with subtle high-frequency bursts.

## Misclassified Recordings Table

| recording_id | loom_id | hall | sample_rate_hz | true_label | predicted_label | confidence | running_speed_hz | band_500_1000 | harmonic_2x_ratio |
|---|---|---|---:|---|---|---:|---:|---:|---:|
| LV-0117 | B-05 | B | 2000 | belt_slip | normal | 0.990 | 10.00 | 0.0249 | 0.094 |
| LV-0134 | B-05 | B | 2000 | belt_slip | normal | 0.960 | 10.00 | 0.0251 | 0.081 |
| LV-0132 | B-04 | B | 2000 | bearing_wear | normal | 0.720 | 10.00 | 0.0661 | 0.223 |
| LV-0106 | B-04 | B | 2000 | bearing_wear | normal | 0.695 | 10.50 | 0.0557 | 0.085 |
| LV-0196 | C-07 | C | 2000 | belt_slip | normal | 0.595 | 9.00 | 0.0070 | 0.183 |
| LV-0109 | C-07 | C | 2000 | belt_slip | normal | 0.580 | 9.00 | 0.0061 | 0.096 |
| LV-0066 | C-07 | C | 2000 | belt_slip | normal | 0.560 | 8.50 | 0.0072 | 0.018 |
| LV-0156 | B-05 | B | 2000 | belt_slip | normal | 0.560 | 9.50 | 0.0233 | 0.061 |
| LV-0129 | A-01 | A | 2000 | belt_slip | normal | 0.560 | 9.00 | 0.0108 | 0.103 |
| LV-0194 | B-05 | B | 2000 | belt_slip | normal | 0.520 | 9.50 | 0.0222 | 0.102 |
| LV-0061 | B-06 | B | 2000 | misalignment | normal | 0.520 | 20.50 | 0.0062 | 2.173 |
| LV-0095 | A-01 | A | 2000 | belt_slip | normal | 0.500 | 9.00 | 0.0098 | 0.056 |
| LV-0144 | B-06 | B | 2000 | misalignment | normal | 0.495 | 20.50 | 0.0061 | 4.292 |
| LV-0206 | A-05 | A | 2000 | normal | bearing_wear | 0.470 | 10.00 | 0.0529 | 0.130 |
| LV-0159 | A-05 | A | 2000 | normal | bearing_wear | 0.470 | 10.00 | 0.0523 | 0.134 |
| LV-0069 | A-05 | A | 2000 | normal | bearing_wear | 0.470 | 10.00 | 0.0587 | 0.090 |
| LV-0091 | A-05 | A | 2000 | normal | bearing_wear | 0.465 | 10.00 | 0.0513 | 0.081 |
| LV-0085 | B-06 | B | 2000 | misalignment | normal | 0.455 | 20.50 | 0.0055 | 6.468 |
| LV-0118 | B-06 | B | 2000 | misalignment | normal | 0.450 | 20.50 | 0.0054 | 6.309 |
| LV-0019 | A-05 | A | 2000 | normal | bearing_wear | 0.430 | 10.00 | 0.0569 | 0.111 |
| LV-0098 | A-05 | A | 2000 | normal | bearing_wear | 0.405 | 10.00 | 0.0606 | 0.127 |
