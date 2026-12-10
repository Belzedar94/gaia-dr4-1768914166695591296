# Independent Adversarial Refereeing Report — Gaia DR4 1768914166695591296 (`WISE J215013.66+140653.3`)

**Author:** David Jiménez Alba (`@noemascope` / `@Belzedar94`)  
**Date:** 2026-12-10  
**Offline verifier:** `python3 scripts/reproduce_all_numbers.py`

| Check | Hypothesis Tested | Result | Quantitative Proof |
|---|---|---|---|
| **C1** | Could it be a young PMS star or close binary? | **PASS** | `Delta(BP-RP) = -0.001m` vs 2,126 Gaia MS twins; `P_rot = 15.596 d` (0.6-1.5 Gyr); 39 constant Gaia DR4 RVs (`+8.38 +/- 0.56 km/s`, `RUWE=1.017`); `>= 14.6 km/s` from all 27 BANYAN-Sigma groups. |
| **C2** | Could the warm IR excess be a static background galaxy? | **PASS** | 4.6 um emission co-moves with the K7V star in **CatWISE2020** (`>12 sigma`) and differential **unWISE** (`neo2->neo11`: `+107.9, -63.1 mas` vs Gaia `+122.6, -64.1 mas`); empirical 1-deg AllWISE cone yields **`P_chance = 5.8e-8` (1 in 17.3 million)**. |
| **C3** | Could NEOWISE W2 variability be color-dependent drift or scan parity? | **PASS** | 28 all-sky red controls stay flat (`sigma_W2 = 0.0078m`, 12x smaller than target `0.096m`); independent **unWISE image coadds** reproduce `Delta W2 = 0.269m` vs `0.003m` across 12 red controls; scan parity `H2-H1 = -0.019m`. |
| **C4** | Is the optical star changing or only the warm dust? | **PASS** | 2,719 clean ZTF optical epochs stay flat (`Delta g = +0.0001m`, TESS S55 `1957 ppm`), while 2025 NASA SPHEREx DR1 confirms both the rising `>2.5 um` thermal excess (`1.68x` photosphere at 4.9 um) and the 2025.6 low state (`W2 = 9.514`). |
