# Loom Fault Classifier from Vibration Data

End-to-end maintenance analytics project for **Tantuvi Textiles** (Torodo AI & ML Virtual Internship — Task 2), classifying power-loom vibration recordings (`.wav`) into `normal`, `bearing_wear`, `belt_slip`, and `misalignment`.

## Data Audit & Bug Catch
Applying cleaning rules 1–6 to `loom_recordings_sep2026.csv` (224 rows) yielded **201 usable labeled recordings**, **6 uninspected** (missing labels, Rule 4), and **1 orphan WAV** ignored (Rule 1). Full decisions are documented in `cleaning_log.md`.

Crucially, the starter loader hardcoded `FS = 2000 Hz`. Reading WAV headers directly (`wf.getframerate()`) revealed **35 recordings sampled at 4000 Hz** (166 at 2000 Hz). Hardcoding 2000 Hz would halve their apparent frequencies and corrupt speed/harmonic features. Normal recordings across all three halls average ~10 Hz (Hall A: `10.05 Hz`, Hall B: `10.11 Hz`, Hall C: `9.99 Hz`).

## Validation & Results (Macro-F1)
To prevent data leakage across recordings from the same machine, we compare random `StratifiedKFold` (Scheme A) against `GroupKFold` grouped by `loom_id` (Scheme B, zero loom overlap):

| Model / Scheme | Macro-F1 |
|---|---|
| Baseline (`most_frequent`) — Scheme A | 0.191 ± 0.002 |
| Baseline (`most_frequent`) — Scheme B | 0.222 ± 0.037 |
| RandomForest — Scheme A (`StratifiedKFold`, 5-fold) | 0.964 ± 0.023 |
| **RandomForest — Scheme B (`GroupKFold`, 4-fold)** | **0.859 ± 0.078** |

The **0.105 drop** from Scheme A to Scheme B shows that random splits leak loom-specific signatures.

## Top 3 Features & Physical Meaning
1. **`running_speed_hz` (0.2468):** Detects `belt_slip`, where belt slippage slows loom speed below 10 Hz.
2. **`band_500_1000` (0.1899):** Captures high-frequency impulsive energy caused by `bearing_wear`.
3. **`harmonic_2x_ratio` (0.1216, custom):** Ratio of 20 Hz (2×) to 10 Hz (1×) energy, isolating `misalignment`.

## Artifacts
- `features.csv` — Extracted time- and frequency-domain features (201 × 17)
- `cleaning_log.md` — Audit trail for Rules 1–6
- `uninspected_predictions.csv` — Final model predictions for the 6 unlabeled recordings
- `error_review.md` — Analysis of the 21 Scheme B misclassifications
- `confusion_matrix_scheme_b.png` — Unseen-loom confusion matrix
