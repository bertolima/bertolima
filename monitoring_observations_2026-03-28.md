# Model Monitoring Observations — Mar 28, 2026

Analysis of monitoring reports for **Psyduck v4v2**, **Mr-mime v3**, and **Homenum-revelio v2**, covering 2026-03-21 to 2026-03-27.

---

## Overall Assessment

The monitoring makes sense. Calibrated predictions are stable across all three models. Feature anomalies are substantial and largely credible. Two key themes dominate this period: a cross-model **identity fraud wave on Mar 22–25** and a **Boavista data outage on Mar 27**. One numerical bug (astronomically large z-score) should be fixed in the monitoring code.

---

## 1. Boavista Data Outage on Mar 27 — P0 (Psyduck)

Four Boavista features spike simultaneously on 2026-03-27:

| Feature | Baseline | Max missing rate | Jump |
|---|---|---|---|
| `boa_vista__postcode_match_size` | 31.10% | 53.37% | +22.37pp |
| `boavista__nb__score` | 16.79% | 42.22% | +27.40pp |
| `boavista__10__score` | 16.34% | 35.94% | +19.00pp |
| `boavista__nu__score` | 12.85% | 32.89% | +19.40pp |

Correlated same-day onset strongly points to a **Boavista API/ingestion outage**, not population drift. The `reapp__mean__inviter__boavista__*` score distributions also collapsed on the same day as a secondary effect. Recommended action: investigate the Boavista pipeline for Mar 27.

---

## 2. Cross-Model Identity Fraud Wave, Mar 22–25 — P1

All three models independently flagged `identity-fraud-high-risk` anomalies concentrated on the same days:

- **Homenum-revelio**: Mar 24 08h spike at z=+12.6 (value=250, expected=17 — ~15× expected volume).
- **Mr-mime**: 76 total Stadium anomalies; high-risk spike Mar 25 02h (z=+12.0, value=82 vs. expected=51).
- **Psyduck**: Mar 23 18h z=+93.7 (value=288, expected=19); confirmed-frauds-in-dict spikes on Mar 23–24.

Independent detection across three models serving different populations confirms this was a real event. Most anomalies appear transient/recovered by Mar 27. The high-risk valley on Psyduck (Mar 24 22h, z=−11.7, reason=confirmed-frauds-in-dict-above-threshold) is consistent with a downstream block triggered by the fraud detection.

---

## 3. `first_name_email_similarity` Shifts Across All Three Models — P1

All three models flag this feature on/around Mar 27, with different directional patterns:

- **Homenum-revelio**: P99.9 → 1.0 (z=+8.3); P01 → 0.08 (z=+5.5) — both tails widening.
- **Psyduck**: P99.9 dropped to 0.9524 (z=−6.3, ongoing since Mar 24); P01 rose to 0.08 (z=+6.2).
- **Mr-mime**: P50 = 0.3846 vs. baseline 0.4 (z = −136 trillion — see bug #9 below).

Same-day onset across all models suggests an **upstream feature computation change**, not genuine applicant behavior shift. Worth checking if the similarity function or its input data was updated around Mar 24–27.

---

## 4. Application Timing Shift to ~3 AM — Mr-mime (Mar 27) — P1

`day_hour__applied_at` P50 = 3 vs. baseline = 15.67 (z=−23.2). The median application time shifted from ~3 PM to ~3 AM overnight. This is a strong behavioral signal and is consistent with **automated or bot-driven submissions**. Correlates temporally with the identity fraud wave from preceding days.

---

## 5. `ip_prospect__cpf_collisions_lag_30` — Psyduck (Ongoing since Mar 21–27) — P1

- P50: 1 vs. baseline 0.033 (z=+5.3) — 30× increase in median collisions.
- P999: 90 vs. baseline 68.97 (z=+4.8) — upper tail also elevated.

The typical applicant now arrives from an IP that has been associated with 1 other CPF in the past 30 days. This is an independent fraud signal not explained by the Boavista outage.

---

## 6. `prospect_ip_address__tax_id_ip_collision` Missing Rate Jump — Homenum-revelio (Mar 24) — P2

`prospect_ip_address__tax_id_ip_collision_15_days_censored` and `_90_days_censored` both jumped +6.00pp on Mar 24 (max ~62%, baseline ~56%). Simultaneous missing rate increase for both lag windows on the same day is more consistent with a **data pipeline issue** for this IP collision feature than with real behavior.

---

## 7. Circulo Credit Mix Drift — Mr-mime (Ongoing since ~Mar 20) — P2

`circulo__proportion_of_tipo_credito_tc` (credit card proportion) has been depressed for ~1 week:
- P50: 0.3636 vs. baseline 0.3997 (z=−6.5, ongoing)
- P10: 0.09091 vs. baseline 0.1323 (z=−5.2, ongoing)

Multi-week gradual drift is more consistent with a real applicant population shift (fewer credit card holders applying) than a pipeline bug, but worth confirming with the Circulo data team.

---

## 8. Transunion Phone Age Linear Trend — Homenum-revelio — P2

`transunion_ubica_phones__phone_first_report_months` P10 shows a perfectly linear upward trend (+6.9%/week, R²=1.00). A perfect R² over many weeks is unusual and could be a **date offset accumulating in a pipeline** rather than genuine behavior. If real, the signal is that applicants' phone numbers at the low end of age are getting progressively newer — a known fraud pattern (fresh SIM cards).

---

## 9. Numerical Bug: Z-score Overflow — Monitoring Code — P0 Fix

Two anomalies have clearly broken z-scores:

1. **Mr-mime `first_name_email_similarity` P50**: z=−136,243,184,192,256.7. The baseline std is effectively zero, causing numerical overflow. Actual deviation is small (0.4 → 0.3846). Nonsensical on its face.
2. **Psyduck `customer__reported_income` P01**: z=−273.7. Practically impossible under Gaussian assumptions — again, baseline std is negligibly small.

**Fix:** add a minimum std floor (e.g., `max(std, mean * 0.01)`) before z-score computation to avoid uninterpretable values.

---

## 10. `customer__reported_income` P01 Diverges Across Models — P3

- **Psyduck + Mr-mime**: P01 near 0 (values 0.5–2) — lowest-income applicants have very low reported incomes.
- **Homenum-revelio**: P01 = 50,000 (z=+4.0, baseline=9,478) — the *floor* of reported income has risen significantly.

The divergence likely reflects different product/population segments. The Homenum-revelio signal is the more unusual one — a rising income floor could indicate **income inflation or manipulation** in that applicant channel.

---

## Summary

| Priority | Signal | Model(s) | Status |
|---|---|---|---|
| P0 | Boavista data outage (4 features) | Psyduck | Ongoing since Mar 27 |
| P0 | Z-score overflow bug in monitoring code | Mr-mime, Psyduck | Needs fix |
| P1 | Identity fraud wave Mar 22–25 | All three | Mostly recovered |
| P1 | `first_name_email_similarity` upstream change | All three | Ongoing since Mar 24–27 |
| P1 | Application hour shift to 3 AM | Mr-mime | Ongoing since Mar 27 |
| P1 | `ip_prospect__cpf_collisions_lag_30` spike | Psyduck | Ongoing since Mar 21 |
| P2 | IP collision missing rate jump | Homenum-revelio | Ongoing since Mar 24 |
| P2 | Circulo credit mix drift | Mr-mime | Ongoing since Mar 20 |
| P2 | Phone age linear trend (possible pipeline) | Homenum-revelio | Ongoing |
| P3 | `customer__reported_income` P01 divergence | All three | Ongoing |
