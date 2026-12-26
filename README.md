# NASA Exoplanet Watch — WASP-103 b EXOTIC Analysis & AAVSO Package

**WASP-103 b** 외계행성 식(transit) 관측 데이터(MicroObservatory *Cecilia*, 2021-07-20 UTC)를 **EXOTIC v4.3.1**로 환원하고, 25개 환원 시계열에 대해 **엄격한 재분석(v2)** 및 **AAVSO Exoplanet Section Database** 제출 검토용 파일을 정리한 공개 저장소입니다.

> **English Summary:** Light-curve reduction, rigorous v2 statistical re-analysis, and AAVSO submission package for **WASP-103 b** observed by MicroObservatory "Cecilia" (Whipple Observatory) on **2021-07-20 UTC** (`52` science + `2` dark frames, `Clear` → `CV`, `60 s` exposures). Raw FITS files were expired/unavailable on `2026-12-26` (IPAC ephemeral ZIP `HTTP 503`, Drive `HTTP 404`), so v2 re-analyzed the existing 25-point reduced TXT series without fabricating new photometry. Due to intermittent clouds (`10/25` frames `ERR > 0.10`) and missing egress/post-egress baseline, the result remains a **marginal / inconclusive detection** (`emcee` depth `5.73% +6.90/-5.06%`, `0.96σ`; fixed literature depth `1.47%` vs flat `ΔBIC = +0.83`). **Not yet submitted** to AAVSO.

---

## 재분석 비교 요약 (Before vs. After Summary)

| 항목 (Field) | Baseline (EXOTIC v4.3.1) | Upgraded Re-analysis (v2, 25-pt TXT) |
|---|---|---|
| 유지 프레임 | `25 / 52장` | `25 / 52장` (역분산 가중치 적용; 원본 FITS 만료) |
| 최적 기준선 모델 | 지수 공기질량 | **`M0_const`** (`BIC = -40.77`) |
| 잔차 산포 (Scatter) | `19.4%` | **`7.15%` wRMS** (`20.68%` uRMS; `ERR≤0.05` `n=12`: `3.72%`) |
| 문헌 깊이(`1.47%`) vs Flat | — | **`ΔBIC = +0.83`** (판단 불가 / `|ΔBIC| < 2`) |
| 자유 깊이(`M0`/`M1` WLS) | — | `+20.7 ± 6.1%` (**구름·기준선 아티팩트**, `ERR≤0.10` 시 붕괴) |
| `emcee` 깊이 (`Rp/R* < 0.40`) | `1.81 ± 1.07%` (`Rp/R* = 0.135 ± 0.04`) | **`5.73% (+6.90% / -5.06%)`** (95% 상한 `14.88%`) |
| 검출 유의성 (`σ`) | **`~1.7σ`** (한계적) | **`0.96σ`** (한계적 / 비검출) |
| 중심 식 시각 ($T_c$, `BJD_TDB`) | `2459415.79 ± 0.14` | `2459415.7804 (+0.0434 / -0.0333)` |
| 적색 잡음 계수 ($\beta_{\max}$) | 미보고 | **`1.21`** (`M0`) / **`1.20`** (`M1`) |

자세한 모델 비교, 민감도 검증 및 아티팩트 진단 과정은 [`REANALYSIS_LOG.md`](REANALYSIS_LOG.md)에서 확인할 수 있습니다.

## 시각화 결과 (Figures — 25-Point Reduced Series)

- [`FinalLightCurve_WASP-103b_2021-07-19.png`](FinalLightCurve_WASP-103b_2021-07-19.png) — 오차 수준별 광도곡선, 가중 평균 빈, `emcee` 신뢰구간, 문헌 Claret 4계수 LD 곡선 및 잔차
- [`Diagnostics_WASP-103b_2021-07-19.png`](Diagnostics_WASP-103b_2021-07-19.png) — 프레임 오차·공기질량, BIC 모델 비교, 적색 잡음(`β`) 검증, `emcee` 깊이 사후분포

> **참고:** 원본 FITS 이미지가 만료되어 재측광 및 `field_solved_WASP-103.png`는 생성하지 않았습니다.

## 포함 파일 (Repository Contents)

- `AAVSO_WASP-103b_2021-07-19.txt` — 원본 EXOTIC v4.3.1 AAVSO 파일 (재현성 보존, `#OBSCODE=` 공란)
- `AAVSO_WASP-103b_2021-07-19_v2.txt` — v2 재분석 메타데이터 및 주의사항 반영 파일 (`#OBSCODE=` 공란)
- `REANALYSIS_LOG.md` — 상세 재분석 보고서 및 Before/After 검증 로그
- `AAVSO_Submission_Guide_WASP-103b.md` — MicroObservatory AAVSO 프로필 입력값 및 제출 절차 체크리스트
- `inits_wasp103b.json` — 익명화·상대경로 정리된 EXOTIC 초기화 파일
- `FinalLightCurve_WASP-103b_2021-07-19.png`, `Diagnostics_WASP-103b_2021-07-19.png` — 25-pt 재분석 진단 플롯
- `LICENSE` — CC-BY-4.0 / MIT 이중 라이선스

## 출처 및 라이선스 (Credits, Disclosure & License)

- **Data & Tools:** [NASA Exoplanet Watch](https://science.nasa.gov/citizen-science/exoplanet-watch/), Harvard-Smithsonian Center for Astrophysics **MicroObservatory**, **EXOTIC v4.3.1**, **AAVSO Exoplanet Section**, **ESA Gaia DR3**, **NASA Exoplanet Archive**
- **AI-Assisted Analysis Disclosure:** 데이터 점검, 재분석 스크립트 실행, 시각화 및 저장소 정리는 AI 보조 워크플로를 활용해 수행했으며, 제출 전 관측자 본인 검토 및 Exoplanet Watch Slack 확인을 권장합니다.
- **License:** 본 저장소의 문서 및 설정 파일은 **MIT** 및 **CC-BY-4.0** 이중 라이선스로 공개합니다.
