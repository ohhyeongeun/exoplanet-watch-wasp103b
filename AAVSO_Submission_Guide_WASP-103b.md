# AAVSO Exoplanet Database Submission Package — WASP-103 b (2021-07-19)

> **Status:** Prepared and re-analyzed (v2, `2026-12-26`), **NOT submitted**. Submission requires your personal AAVSO account, Observer Code (`OBSCODE`), and login at `https://www.aavso.org/`.

## 1. Files Ready for Review / Upload
- `AAVSO_WASP-103b_2021-07-19_v2.txt` — Updated AAVSO-formatted report with honest v2 re-analysis metadata & cloud/partial-transit notes (original `AAVSO_WASP-103b_2021-07-19.txt` kept intact for reproducibility)
  - **Before uploading**, open the TXT file and fill in your personal AAVSO Observer Code on line 2:
    `#OBSCODE=YOUR_CODE`
- `REANALYSIS_LOG.md` — Complete statistical comparison log (`M0`–`M4`, `ΔBIC`, red-noise `β`, sensitivity checks)
- `inits_wasp103b.json` — Sanitized EXOTIC initialization file used for the baseline reduction
- Diagnostic plots (from 25-pt reduced series; raw FITS unavailable):
  - `FinalLightCurve_WASP-103b_2021-07-19.png`
  - `Diagnostics_WASP-103b_2021-07-19.png`

## 2. Dataset & Re-analysis Summary
| Field | Value |
|---|---|
| Target / Planet | `WASP-103` / `WASP-103 b` |
| Observatory / Telescope | Whipple Observatory / MicroObservatory "Cecilia" |
| Coordinates (J2000) | RA `16:37:15.57` (`249.31486°`), Dec `+07:11:00.15` (`+7.18338°`) |
| Observation Window (UTC) | `2021-07-20 04:48:12` – `07:21:12` (~2.55 h raw; 2.10 h kept, Epoch 3194 partial transit) |
| Frames | 52 science (`60.0 s`, `Clear`→`CV`, `650×500`), 2 darks (`60.0 s`); `25 / 52` retained |
| Baseline (EXOTIC v4.3.1) | `Rp/R* = 0.135 ± 0.04` (depth `1.81 ± 1.07%`, **~1.7σ**), `Tc = 2459415.79 ± 0.14 BJD_TDB`, scatter `19.4%` |
| Upgraded v2 Re-analysis | Best flat model: `M0_const` (`BIC = -40.77`, `wRMS = 7.15%`, `uRMS = 20.68%`, `β = 1.21`) |
| Fixed Lit. Depth (`1.47%`) | `ΔBIC = +0.83` vs flat (**inconclusive**, `|ΔBIC| < 2`) |
| `emcee` Free-Depth (`Rp/R* < 0.40`) | Depth `5.73% (+6.90% / -5.06%)`, **`0.96σ`**, 95% upper limit `14.88%`, `Tc = 2459415.7804 (+0.0434 / -0.0333) BJD_TDB` |
| Quality Caveat | Raw FITS expired (`HTTP 503`/`404`). Partial transit (0 egress/post-egress frames) + intermittent clouds (`10/25` frames `ERR > 0.10`) → **marginal / non-detection**. Ask Exoplanet Watch Slack for sanity check before uploading! |

## 3. MicroObservatory Profile Parameters (Required in AAVSO Account)
From NASA Exoplanet Watch (`https://science.nasa.gov/citizen-science/exoplanet-watch/how-to-contribute/how-to-submit-your-data/`):

### Site Details
- **My Site Name:** `MicroObservatory`
- **Latitude (deg, north is +):** `31.68`
- **Longitude (deg, west is -):** `-110.88`
- **Altitude (m):** `1268`

### Equipment Details
- **My Equipment Name:** `MicroObservatory`
- **Observing Type:** `CCD`
- **Telescope/Binoculars:** `MicroObservatory`
- **Aperture (mm):** `152`
- **Focal Length (mm):** `560`

### Camera Characteristics
- **Camera:** `KAF-1402ME`
- **Gain (e/ADU):** `53.600`
- **Readout Noise (e):** `15.000`
- **Dark Current (e/pixel/sec):** `15.00000`
- **Linearity Threshold (ADU):** `4095`
- **CCD Detector Pixel Count (width × height):** `650` × `500`
- **CCD Detector Pixel Width × Height (microns):** `13.8` × `13.8`
- **Filters:** `CV`

## 4. Next Steps to Complete Submission
1. Post a quick sanity-check question in the **Exoplanet Watch Slack** sharing `FinalLightCurve_WASP-103b_2021-07-19.png` and `REANALYSIS_LOG.md`.
2. If recommended to archive as a partial/cloudy observation, sign in to your **AAVSO account**, configure the MicroObservatory profile above, and enter your Observer Code into line 2 (`#OBSCODE=`) of `AAVSO_WASP-103b_2021-07-19_v2.txt`.
3. Upload `AAVSO_WASP-103b_2021-07-19_v2.txt` to the **AAVSO Exoplanet Section Database**.
