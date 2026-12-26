# WASP-103 b Re-analysis Log & Baseline Comparison (2021-07-19)

**Date:** 2026-12-26  
**Target:** `WASP-103 b` (MicroObservatory *Cecilia*, Whipple Observatory, `CV`, `60 s` exposures)  
**Input Series:** `AAVSO_WASP-103b_2021-07-19.txt` (25 reduced points from 52 raw frames; EXOTIC v4.3.1)  
**Original File Status:** Preserved intact for reproducibility; upgraded metadata file saved as `AAVSO_WASP-103b_2021-07-19_v2.txt`.

---

## 1. Raw FITS Data Availability Check

Both earlier raw data checkout links were tested prior to re-analysis on `2026-12-26`:

| Source | Endpoint | Status |
|---|---|---|
| Ephemeral Caltech IPAC ZIP | `https://epw.ipac.caltech.edu/data/ephemeral/fa44684a-cc26-4114-8025-92b8e8e3c675.zip` | **Unavailable** (`HTTP/2 503` — remote connection failure) |
| Google Drive ZIP | File ID `1VwS79yuqYmZJ4F5GkNW8A52tmXvPQ_TB` | **Unavailable** (Drive API `Item not found`; public download redirect `HTTP/2 404`) |

Per scientific integrity rules, **no synthetic photometry, re-aperture optimization, or fabricated `field_solved_WASP-103.png` was produced.** All quantitative results and figures below derive strictly from the existing 25-point reduced AAVSO time series.

---

## 2. Before vs. After Summary

| Metric | Baseline (EXOTIC v4.3.1) | Upgraded Re-analysis (v2, 25-pt TXT) | Notes |
|---|---|---|---|
| Raw FITS available? | Yes (original run) | **No** (503 / 404 expired) | Aperture & comp-star re-extraction impossible |
| Kept frames | `25 / 52` | `25 / 52` (all 25 weighted by $1/\sigma^2$) | 10/25 frames have `ERR > 0.10` (clouds) |
| Best flat baseline model | Exponential airmass | **`M0_const`** (`BIC = -40.77`) | Linear/quad airmass & time penalized by BIC |
| Residual scatter | `19.4%` | **`7.15%` wRMS** / `20.68%` uRMS | Clean subset (`ERR ≤ 0.05`, `n=12`): `3.72%` wRMS |
| Fixed lit. depth (`1.47%`) vs flat | — | **`ΔBIC = +0.83`** (`ΔAICc = +0.83`) | Statistically inconclusive (`|ΔBIC| < 2`) |
| Free-depth WLS (`M0` / `M1`) | — | `+20.66 ± 6.11%` / `+19.46 ± 6.60%` | **Spurious artifact** (14× lit. depth; see §5) |
| MCMC `Rp/R*` (`Rp/R* < 0.40` prior) | `0.135 ± 0.04` | `0.239 (+0.116 / -0.157)` | Linear airmass + ephemeris prior on $T_c$ |
| MCMC transit depth | `1.81 ± 1.07%` | **`5.73% (+6.90% / -5.06%)`** | 95% upper limit: **`14.88%`** |
| Detection significance (`σ`) | **`~1.7σ`** (marginal) | **`0.96σ`** (marginal / non-detection) | Honest SNR accounting for baseline loss |
| Mid-transit time ($T_c$, `BJD_TDB`) | `2459415.79 ± 0.14` | `2459415.7804 (+0.0434 / -0.0333)` | Dominated by ephemeris prior (`±0.0607 d`) |
| Red-noise factor ($\beta_{\max}$) | Not reported | **`1.21`** (`M0`) / **`1.20`** (`M1`) | Mild cloud-induced correlated noise |

---

## 3. Ephemeris & Partial-Transit Geometry Check

Using `inits_wasp103b.json` priors (`P = 0.925542 ± 1.9e-5 d`, `T0 = 2456459.59957 ± 0.00075 BJD_UTC`, `a/R* = 2.978`, `Rp/R* = 0.1093`, `inc = 86.3°`, Claret 4-param LD `u0=0.364, u1=0.065, u2=0.633, u3=-0.338`):

- **Epoch:** `3194`
- **Predicted $T_c$:** `2459415.78072 ± 0.06069 BJD_UTC` (`2459415.78152 ± 0.06069 BJD_TDB`, i.e., **±87.4 min** uncertainty solely from propagating `P_err` over 3194 epochs)
- **Physical duration:** `b = 0.192`, `T14 = 0.11091 d (2.66 h)`, `T23 = 0.08750 d (2.10 h)`
- **Claret 4-param LD literature transit depth:** **`1.470%`** (geometric $(R_p/R_*)^2 = 1.195\%$)
- **Observation window (`2459415.72327` to `2459415.81076`, span `2.10 h`):**
  - Pre-ingress (`t < T1`): **2 frames** (first frame only `4.0 min` before `T1`, with `ERR = 0.420`)
  - Ingress (`T1 ≤ t < T2`): **2 frames** (both `ERR > 0.10`)
  - Full transit (`T2 ≤ t ≤ T3`): **21 frames**
  - Egress (`T3 < t ≤ T4`): **0 frames** (ends `37.8 min` before `T4`)
  - Post-egress (`t > T4`): **0 frames**

Without clean pre-ingress or post-egress out-of-transit baseline, transit depth is strongly degenerate with airmass/baseline normalization.

- **EXOTIC `DETREND_2` verification:** Exact match to `1.10450 * exp(-0.23918 * AIRMASS)` (max residual `9.7e-8`), confirming the baseline EXOTIC parameters (`Am1 = 1.1 ± 0.22`, `Am2 = -0.24 ± 0.14`).

---

## 4. Detrending Model Comparison (All 25 Points, Inverse-Variance WLS)

| Model | $k$ (flat) | $\chi^2$/dof (flat) | $\chi^2_\nu$ (flat) | wRMS (%) | uRMS (%) | BIC (flat) | `ΔBIC` (fix lit. vs flat) | `ΔBIC` (free vs flat) |
|---|---|---|---|---|---|---|---|---|
| **`M0_const`** | 1 | `39.59 / 24` | `1.65` | `7.15%` | `20.68%` | **`-40.77`** | `+0.83` | `+4.16` |
| `M3_lin_time` | 2 | `36.79 / 23` | `1.60` | `6.86%` | `19.74%` | `-40.36` | `+0.63` | `+1.59` |
| `M1_lin_am` | 2 | `37.65 / 23` | `1.64` | `6.93%` | `20.06%` | `-39.49` | `+0.72` | `+2.57` |
| `M4_quad_time` | 3 | `34.52 / 22` | `1.57` | `6.67%` | `18.96%` | `-39.41` | `+0.26` | `+1.34` |
| `M2_quad_am` | 3 | `36.20 / 22` | `1.65` | `6.82%` | `19.40%` | `-37.73` | `+0.49` | `+1.80` |

Positive `ΔBIC` favors the transit model over the flat baseline. Every **physically valid fixed-literature-depth** comparison has `|ΔBIC| < 0.9` — well below the conventional `ΔBIC = 2` weak-evidence threshold.

---

## 5. Why Free-Depth WLS (`3.38σ`) Is a Spurious Artifact (Anti-P-Hacking Check)

A naive free-depth WLS fit on all 25 points yields `delta = +20.66 ± 6.11%` (`+3.38σ`, `M0`) and `+19.46 ± 6.60%` (`+2.95σ`, `M1`), corroborated by 10,000 bootstrap resamples (`M0`: median `+20.67%`, 16–84% `[+12.22, +29.64]%`; `M1`: median `+19.58%`, 16–84% `[+10.74, +28.81]%`) and Huber robust regression (`M1`: `+18.78%`).

However, **this is physically impossible (~14× deeper than WASP-103 b's `1.47%` transit)** and is driven entirely by the 2–4 bright, high-error frames near/before ingress (`ERR = 0.11–0.42`):

| Error Threshold | Frames Kept | Free-Depth `delta` (`M1`) | SNR | Flat $\chi^2_\nu$ | Flat wRMS | `ΔBIC` (free vs flat) |
|---|---|---|---|---|---|---|
| All frames | `25 / 25` | `+19.46 ± 6.60%` | `+2.95σ` | `1.64` | `6.93%` | `+2.57` |
| `ERR ≤ 0.20` | `20 / 25` | `+19.88 ± 6.62%` | `+3.00σ` | `1.84` | `6.49%` | `+2.94` |
| `ERR ≤ 0.10` | `15 / 25` | **`-64.75 ± 109.39%`** | **`-0.59σ`** | `1.47` | `5.04%` | **`-1.78`** |
| `ERR ≤ 0.05` | `12 / 25` | `+31.08 ± 26.18%` | `+1.19σ` | **`1.01`** | **`3.72%`** | **`-1.80`** |

When cloud-corrupted points are excluded (`ERR ≤ 0.10`), all remaining data lie inside full transit, the apparent depth collapses completely, and the flat model is preferred (`ΔBIC = -1.78`).

---

## 6. Correlated (Red) Noise Check (Pont et al. 2006)

| Bin Size | M0 Binned RMS | M0 Expected $1/\sqrt{N}$ | Ratio | M1 Binned RMS | Ratio |
|---|---|---|---|---|---|
| 1 | `21.10%` | `21.53%` | `0.98` | `20.46%` | `0.98` |
| 2 | `18.92%` | `15.58%` | **`1.21`** | `18.18%` | **`1.20`** |
| 3 | `14.81%` | `13.02%` | `1.14` | `13.97%` | `1.11` |
| 4 | `13.70%` | `11.56%` | `1.19` | `12.61%` | `1.13` |
| 5 | `9.82%` | `10.55%` | `0.93` | `8.44%` | `0.82` |
| 6 | `9.77%` | `9.95%` | `0.98` | `7.78%` | `0.81` |

Peak correlated-noise factor: **`β_max = 1.21`** (`M0`), **`1.20`** (`M1`).

---

## 7. Recommendation for AAVSO Submission

- **Do NOT claim this dataset as a confirmed WASP-103 b transit detection.**
- Ask the **Exoplanet Watch Slack** community whether they prefer archiving this cloudy partial transit in AAVSO (with explicit `#NOTES=` caveats and `#OBSCODE=` entered) for completeness, or holding it offline.
- Re-running aperture photometry / comparison-star optimization is only possible if the original MicroObservatory FITS archive is re-requested from Exoplanet Watch.

## 8. Figures Generated from the 25-Point Reduced Series

- `FinalLightCurve_WASP-103b_2021-07-19.png` — Light curve stratified by error bar, weighted bins, MCMC credible band, literature Claret 4-param LD template, EXOTIC airmass trend, and residuals.
- `Diagnostics_WASP-103b_2021-07-19.png` — Frame error & airmass vs time, BIC model comparison, red-noise binning check, and `emcee` depth posterior.
