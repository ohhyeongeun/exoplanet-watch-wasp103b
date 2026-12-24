# AAVSO Exoplanet Database Submission Package — WASP-103 b (2021-07-19)

> **Status:** Prepared locally, **NOT submitted**. Submission requires your personal AAVSO account, Observer Code (`OBSCODE`), and login at `https://www.aavso.org/`.

## 1. Required Files Ready for Review / Upload
- `AAVSO_WASP-103b_2021-07-19.txt` — Official EXOTIC v4.3.1 AAVSO-formatted light curve report (25 aligned frames, `BJD_TDB`, `CV` filter)
  - **Before uploading**, open this TXT file and fill in your personal AAVSO Observer Code on line 2:
    `#OBSCODE=YOUR_CODE`
- `inits_wasp103b.json` — Sanitized EXOTIC initialization file used for the reduction
- Local visualization artifacts (kept offline due to text-only API upload): `FinalLightCurve_WASP-103b_2021-07-19.png` / `.pdf`, `Triangle_WASP-103b_2021-07-19.png`, `field_solved_WASP-103.png`

## 2. Dataset & Reduction Summary
| Field | Value |
|---|---|
| Target / Planet | `WASP-103` / `WASP-103 b` |
| Observatory / Telescope | Whipple Observatory / MicroObservatory "Cecilia" |
| Coordinates (J2000) | RA `16:37:15.57` (`249.31486°`), Dec `+07:11:00.15` (`+7.18338°`) |
| Observation Window (UTC) | `2021-07-20 04:48:12` – `07:21:12` (~2.55 h, Epoch 3194 partial transit) |
| Frames | 52 science (`60.0 s`, `Clear`→`CV`, `650×500`), 2 darks (`60.0 s`) |
| Frames Aligned & Retained | 25 / 52 (high sky background / clouds in 32/52 frames) |
| Software | EXOTIC v4.3.1 (`-pre` nested sampler + local ExoTETHyS Claret 4-param LD) |
| Fitted Mid-Transit ($T_c$) | `2459415.79 ± 0.14 BJD_TDB` (predicted `2459415.78072 JD_UTC`) |
| Fitted $R_p/R_*$ | `0.135 ± 0.04` (depth `1.81 ± 1.07 %`; residual scatter `19.4 %`) |
| Quality Caveat | Partial transit (no post-egress baseline) + intermittent clouds → **marginal (~1.7σ) detection**. Review carefully before submitting; consider noting cloud conditions or re-reducing interactively in EXOTIC Colab. |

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
1. Create or sign in to your free **AAVSO account** and note your assigned **Observer Code**.
2. Add the **MicroObservatory** site, equipment, and camera profile above in your AAVSO account settings (if not already added).
3. Enter your Observer Code into line 2 (`#OBSCODE=`) of `AAVSO_WASP-103b_2021-07-19.txt`.
4. Upload `AAVSO_WASP-103b_2021-07-19.txt` to the **AAVSO Exoplanet Section Database** via the official portal (linked from NASA's submission guide).
