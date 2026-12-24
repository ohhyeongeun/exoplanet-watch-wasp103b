# NASA Exoplanet Watch — WASP-103 b EXOTIC Analysis & AAVSO Package

**WASP-103 b** 외계행성 식(transit) 관측 데이터(MicroObservatory *Cecilia*, 2021-07-20 UTC)를 **EXOTIC v4.3.1**로 환원하고 **AAVSO Exoplanet Section Database** 제출용 파일을 정리한 공개 저장소입니다.

> **English Summary:** Light-curve reduction and AAVSO submission preparation package for **WASP-103 b** observed by MicroObservatory "Cecilia" (Whipple Observatory) on **2021-07-20 UTC** (`52` science + `2` dark frames, `Clear` → `CV`, `60 s` exposures). Astrometry was verified with **Gaia DR3** (26 inliers, RMS `0.32 px` / `1.66″`), and fitting was completed using **EXOTIC v4.3.1** (`-pre` UltraNest nested sampler) with local `pylightcurve.exotethys` Claret 4-parameter nonlinear limb-darkening coefficients. Due to intermittent clouds and missing post-egress baseline (partial transit), the result is a **marginal (~1.7σ) detection** and is **not yet submitted** to AAVSO.

---

## 관측 및 환원 요약 (Observation & Fit Summary)

| 항목 (Field) | 값 (Value) |
|---|---|
| 천체 / 행성 | `WASP-103` / `WASP-103 b` |
| 관측소 / 망원경 | Whipple Observatory / MicroObservatory **Cecilia** (`31.68°N, 110.88°W`, `1268 m`, `5.171″/px`) |
| 좌표 (J2000) | RA `16:37:15.57` (`249.31486°`), Dec `+07:11:00.15` (`+7.18338°`) |
| 관측 시각 (UTC) | `2021-07-20 04:48:12` – `07:21:12` (~2.55 h, Epoch 3194 부분 식) |
| 예측 식 시각 (UTC) | 입식 `05:26:27` / 중심 `06:44:14` (`JD 2459415.78072`) / 출식 `08:02:01` |
| 프레임 구성 | 과학 이미지 **52장** (`60.0 s`, `Clear`→`CV`, `650×500`), 다크 **2장** (`60.0 s`) |
| 플레이트 솔브 | **Gaia DR3** (26 인라이어, RMS `0.320 px` / `1.66″`), WASP-103 `(338.0, 187.9)` |
| 환원 소프트웨어 | **EXOTIC v4.3.1** (`-pre` 중첩 샘플러, UltraNest) |
| 유지 프레임 | **25 / 52장** (구름 및 높은 하늘 배경 프레임 제외) |
| 중심 식 시각 ($T_c$) | **`2459415.79 ± 0.14 BJD_TDB`** |
| 반지름 비 ($R_p/R_*$) | **`0.135 ± 0.04`** (NASA Exoplanet Archive 기준 `0.1093 ± 0.0019`) |
| 식 깊이 ($(R_p/R_*)^2$) | **`1.81 ± 1.07 %`** (아카이브 기준 `1.19%`) |
| 궤도 경사각 ($i$) | **`83.71 ± 2.49°`** (아카이브 기준 `86.3 ± 2.7°`) |
| 잔차 산포 (Residual Scatter) | **`19.4 %`** |

## 품질 유의사항 및 방법론 노트 (Quality Caveat & Methodology Notes)

- **한계적 검출 (~1.7σ):** 52장 중 32장에서 구름/높은 하늘 배경(`median > 1000 ADU`) 영향이 확인되었고, 출식 이후 기준선(post-egress baseline)이 관측 창에 포함되지 않아 잔차 산포가 `19.4%`로 큽니다. AAVSO 제출 전 광도곡선 품질을 직접 검토해야 합니다.
- **주연감광 계수 (Limb Darkening):** 실행 환경의 아웃바운드 FTP 차단으로 LDTk/PHOENIX 모델 다운로드가 불가능해, `pylightcurve.exotethys`의 **Claret 4계수 비선형 주연감광**(`clear` 필터, $T_{\rm eff}=6110\text{ K}, \log g=4.22, [{\rm Fe/H}]=0.06$) 값 `u0=0.364, u1=0.065, u2=0.633, u3=-0.338` (±0.05)을 사용했습니다.
- **정렬 및 측광:** 첫 프레임의 높은 하늘 배경 때문에 최저 배경 프레임(`2021-07-19T23:21:12-0700`)을 기준으로 다크 차감·정렬·중심 보정 구경 측광(Gaia DR3 비교성 6개, $G=11.58\text{–}12.04$)을 수행한 뒤 EXOTIC `-pre`로 최종 피팅했습니다.
- **미제출 상태:** `AAVSO_WASP-103b_2021-07-19.txt`의 `#OBSCODE=` 항목은 비워 두었으며, 실제 AAVSO 업로드는 사용자 계정 로그인 및 코드 입력 후 직접 진행해야 합니다.

## 포함 파일 (Repository Contents)

- `AAVSO_WASP-103b_2021-07-19.txt` — EXOTIC v4.3.1 AAVSO 제출용 광도곡선 파일 (`#OBSCODE=` 공란)
- `AAVSO_Submission_Guide_WASP-103b.md` — MicroObservatory AAVSO 프로필 입력값 및 제출 절차 체크리스트
- `inits_wasp103b.json` — 익명화·상대경로 정리된 EXOTIC 초기화 파일
- `LICENSE` — CC-BY-4.0 / MIT 이중 라이선스

> **참고:** 생성된 시각화 PNG 파일(`FinalLightCurve_WASP-103b_2021-07-19.png`, `field_solved_WASP-103.png`, `Triangle_WASP-103b_2021-07-19.png`)은 현재 API 텍스트 커밋 제약으로 본 저장소에 포함되지 않았으며, 로컬 환원 결과로 보관되어 있습니다.

## 출처 및 라이선스 (Credits, Disclosure & License)

- **Data & Tools:** [NASA Exoplanet Watch](https://science.nasa.gov/citizen-science/exoplanet-watch/), Harvard-Smithsonian Center for Astrophysics **MicroObservatory**, **EXOTIC v4.3.1**, **AAVSO Exoplanet Section**, **ESA Gaia DR3**, **NASA Exoplanet Archive**
- **AI-Assisted Analysis Disclosure:** 데이터 점검, Gaia DR3 플레이트 솔브, EXOTIC 실행 및 저장소 정리는 AI 보조 워크플로를 활용해 수행했으며, 제출 전 관측자 본인 검토를 권장합니다.
- **License:** 본 저장소의 문서 및 설정 파일은 **MIT** 및 **CC-BY-4.0** 이중 라이선스로 공개합니다(관측 데이터 이용은 원 제공 기관 및 AAVSO 데이터 사용 지침을 따릅니다).
