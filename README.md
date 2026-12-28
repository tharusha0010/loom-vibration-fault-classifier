# Loom Vibration Fault Classifier

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-RandomForest-orange.svg)](https://scikit-learn.org/)
[![Domain](https://img.shields.io/badge/Domain-Predictive%20Maintenance-green.svg)]()

End-to-end machine learning pipeline for industrial power-loom fault detection from raw vibration audio (`.wav`), developed for **Tantuvi Textiles** (Torodo AI & ML Virtual Internship — Task 2). The system classifies loom health into four states: `normal`, `bearing_wear`, `belt_slip`, and `misalignment`.

---

## Key Engineering Highlights

* **Data-Centric Auditing & Bug Catch:** Applied 6 strict quality-control rules to `loom_recordings_sep2026.csv` (224 rows), producing **201 usable labeled recordings**, **6 uninspected** (missing labels, Rule 4), and **1 orphan WAV** ignored (Rule 1).
* **Mixed Sample-Rate Discovery:** Caught a critical bug in the starter loader (`FS = 2000 Hz` hardcoded). Parsing WAV headers directly via `wf.getframerate()` revealed **35 recordings sampled at 4000 Hz** (166 at 2000 Hz). Fixing this prevented halved frequency estimates and preserved true ~10 Hz running speeds across all halls (Hall A: `10.05 Hz`, Hall B: `10.11 Hz`, Hall C: `9.99 Hz`).
* **Physics-Informed Signal Processing:** Engineered 12 time- and frequency-domain (FFT) features, including two domain-specific custom features (`high_to_low_ratio` and `harmonic_2x_ratio`), verified against a 10 Hz synthetic sine-wave sanity test (`rms=0.707`, `peak=1.000`, `crest=1.414`, `speed=10.0 Hz`).
* **Leakage-Free Validation:** Compared random `StratifiedKFold` against `GroupKFold` grouped by `loom_id` (zero machine overlap across folds) to evaluate real-world generalization to unseen looms.

---

## Vibration Signal Analysis (Time & Frequency Domains)

Each fault type produces distinct signatures in both the acceleration waveform (0–0.5 s) and the FFT magnitude spectrum (0–600 Hz):

* **`normal`:** Clean, periodic 10 Hz beats with frame resonance near 180–200 Hz.
* **`bearing_wear`:** Extra sharp, high-frequency impact bursts between normal beats and elevated energy in the 300–600 Hz range.
* **`belt_slip`:** Longer intervals between beats (slower than 10 Hz) with shifted resonance near 310 Hz.
* **`misalignment`:** Dominant **20 Hz (2× running speed)** peak in the FFT spectrum.

![Vibration Waveforms and FFT Spectra](waveforms_fft.png)

---

## Validation Strategy & Model Performance

To prevent machine-level data leakage, a `RandomForestClassifier` (`n_estimators=200`, `class_weight="balanced"`) was evaluated under two cross-validation schemes:

| Model / Validation Scheme | Macro-F1 (Mean ± Std) |
| :--- | :---: |
| Baseline (`most_frequent`) — Scheme A (`StratifiedKFold`, 5-fold) | `0.191 ± 0.002` |
| Baseline (`most_frequent`) — Scheme B (`GroupKFold`, 4-fold) | `0.222 ± 0.037` |
| RandomForest — Scheme A (`StratifiedKFold`, 5-fold) | `0.964 ± 0.023` |
| **RandomForest — Scheme B (`GroupKFold`, 4-fold, Unseen Looms)** | **`0.859 ± 0.078`** |

The **`-0.105` drop** from Scheme A to Scheme B demonstrates that random splits leak loom-specific vibration signatures, making `GroupKFold` essential for honest production evaluation.

### Unseen-Loom Confusion Matrix (Scheme B)

Out of 201 usable recordings, Scheme B produced **21 misclassifications** (primarily mild `belt_slip` events predicted as `normal` when speed remained close to 10 Hz):

![Scheme B GroupKFold Confusion Matrix](confusion_matrix_scheme_b.png)

---

## Top 3 Most Important Features

1. **`running_speed_hz` (`0.2468`)** — Primary indicator of `belt_slip`, where belt slippage pulls loom speed below 10 Hz.
2. **`band_500_1000` (`0.1899`)** — Captures high-frequency impulsive energy caused by `bearing_wear`.
3. **`harmonic_2x_ratio` (`0.1216`, custom feature)** — Ratio of 20 Hz (2×) to 10 Hz (1×) spectral energy, isolating `misalignment`.

---

## Uninspected Recordings Predictions

Using the final model trained on all 201 usable recordings, fault predictions were generated for the 6 unlabeled recordings (`uninspected_predictions.csv`):

| `recording_id` | `predicted_label` | `probability` |
| :--- | :--- | :---: |
| `LV-0006` | `normal` | `0.985` |
| `LV-0008` | `misalignment` | `1.000` |
| `LV-0052` | `normal` | `0.780` |
| `LV-0058` | `normal` | `0.990` |
| `LV-0104` | `normal` | `0.990` |
| `LV-0180` | `bearing_wear` | `0.930` |

---

## Repository Structure

```text
loom-vibration-fault-classifier/
├── *.ipynb                        # Full Colab notebook with visible outputs & plots
├── features.csv                   # Extracted time & FFT features (201 × 17)
├── cleaning_log.md                # Audit trail for cleaning rules 1–6
├── error_review.md                # Analysis of the 21 Scheme B misclassifications
├── uninspected_predictions.csv    # Final model predictions for the 6 unlabeled recordings
├── waveforms_fft.png              # Time-domain & FFT spectrum comparison plot
├── confusion_matrix_scheme_b.png  # GroupKFold confusion matrix plot
└── README.md                      # Project documentation