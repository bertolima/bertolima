# Model Monitoring Observations — Mar 28, 2026

Analysis of the latest monitoring reports for Psyduck v4v2, Mr-mime v3, and Homenum-revelio v2 (covering 2026-03-21 to 2026-03-27).

---

## Overall Assessment

The reports are structurally sound and the monitoring makes sense. Several genuine signals are present, but two numerical bugs dilute trust in specific z-score readings. Below are the key observations grouped by theme.

---

## 1. Boavista Data Outage on Mar 27 (Psyduck)

All four Boavista-related features spike simultaneously on 2026-03-27, strongly pointing to a data source issue rather than a model/distribution shift:

| Feature | Baseline | Max missing rate | Single-day jump |
|---------|----------|-----------------|-----------------|
| boa_vista__postcode_match_size | 31.10% | 53.37% | +22.37pp |
| boavista__nb__score | 16.79% | 42.22% | +27.40pp |
| boavista__10__score | 16.34% | 35.94% | +19.00pp |
| boavista__nu__score | 12.85% | 32.89% | +19.40pp |

The correlated timing and the fact that `reapp__mean__inviter__boavista__nt__score` and `reapp__mean__inviter__boavista__nu__score` also dropped in distribution on the same day confirms this is a Boavista API/ingestion outage, not genuine applicant drift. **Recommended action:** check the Boavista data pipeline for Mar 27.

---

## 2. Identity Fraud Wave Concentrated on Mar 22–25 (Cross-model)

All three models show elevated `identity-fraud-high-risk` anomalies concentrated around Mar 22–25, with the clearest signal on Mar 24:

- **Homenum-revelio**: Mar 24 08h spike at z=+12.6 (value=250, expected=17 — nearly 15x the expected volume).
- **Mr-mime**: 76 total Stadium anomalies, high-risk spike on Mar 25 02h (z=+12.0, value=82, expected=51).
- **Psyduck**: confirmed-frauds-in-dict-above-threshold spike on Mar 23 22h (z=+6.9), with extreme overall traffic spikes on Mar 22–23 (z up to +93.7).

The co-occurrence across all three models on these dates is a credible cross-model fraud signal. The different model populations each picked it up independently, which increases confidence.

---

## 3. Suspicious Shift in Application Hours — Mr-mime (Mar 27)

`day_hour__applied_at` P50 = 3 vs baseline = 15.67 (z=-23.2) on 2026-03-27. The median application submission time shifted from ~3pm to ~3am. This is a major behavioral signal: if real, it could indicate a surge of automated/bot applications submitted overnight. Worth correlating with the identity-fraud spikes from the preceding days.

---

## 4. `first_name_email_similarity` Anomalies Across All Three Models on Mar 27

All three models flag `first_name_email_similarity` on 2026-03-27, each with a different directional pattern:

- **Homenum-revelio**: P99.9 rose to 1.0 (z=+8.3) and P01 rose to 0.08 (z=+5.5) — both tails widening.
- **Psyduck**: P99.9 dropped to 0.9524 (z=-6.3) and P01 rose to 0.08 (z=+6.2).
- **Mr-mime**: P50 = 0.3846 vs baseline = 0.4 (z=-136 trillion — see bug note below).

The joint cross-model signal is real and meaningful. The same-day onset (Mar 27) across all models suggests a change in how this feature is being computed or populated upstream, rather than a genuine shift in applicant behavior.

---

## 5. Boavista Credit Scores Dropping — Psyduck (Mar 27, same day as outage)

`reapp__mean__inviter__boavista__nt__score` P50 dropped from 65.98 to 43 (z=-5.6) and `reapp__mean__inviter__boavista__nu__score` P50 dropped from 127.5 to 86 (z=-7.0), both on Mar 27. These are linked to the Boavista missing rate spike: when Boavista data is unavailable, the reapp aggregation likely falls back to older/different data or produces lower scores. Not an independent signal.

---

## 6. ip_prospect__cpf_collisions_lag_30 — Psyduck (Ongoing since Mar 27)

P50 jumped from baseline 0.033 to 1.0 (z=+5.3) — a 30x increase in the median. This means the typical applicant's IP address now has 1 CPF collision in the last 30 days vs near-zero before. This is a potential fraud signal independent of the Mar 22–25 wave: it could indicate that more applicants are sharing IPs that were previously associated with other CPFs.

---

## 7. Persistent Circulo Feature Drift — Mr-mime (Ongoing since Mar 20)

`circulo__proportion_of_tipo_credito_tc` (proportion of credit card-type accounts) has been depressed since Mar 20:
- P50: 0.375 vs baseline 0.4006 (ongoing), recovered partially
- P10: 0.09091 vs baseline 0.134 (ongoing)

This is a multi-week downward trend in the credit mix of applicants. Could reflect a genuine population shift away from credit card users applying, or a Circulo data issue.

---

## 8. Transunion Phone Age Trend — Homenum-revelio

`transunion_ubica_phones__phone_first_report_months` P10 has a perfect linear upward trend (+6.9%/week, R²=1.00). The phones at the low end of the age distribution are getting progressively newer by the week. A perfectly linear trend with R²=1.00 over multiple weeks could be a data pipeline artifact (e.g., a date offset accumulating), or could genuinely reflect applicants using fresher phone numbers — a known fraud pattern.

---

## 9. Numerical Bugs in Z-scores (Monitoring Code Issue)

Two anomalies have clearly broken z-scores:

1. **Mr-mime `first_name_email_similarity` P50**: z=-136,243,184,192,256.7 — this is a near-zero standard deviation in the baseline, producing numerical overflow/infinity. The actual deviation is small (0.4 → 0.3846). The monitoring code needs a minimum std floor to avoid nonsensical z-scores.

2. **Psyduck `customer__reported_income` P01**: z=-273.7. Extreme but less obviously broken. Still, a z-score of -273 standard deviations is practically impossible in a Gaussian sense and suggests the baseline std is negligibly small, making the z-score uninterpretable.

**Recommended fix:** add a minimum standard deviation threshold (e.g., max(std, mean * 0.01)) before z-score computation in the monitoring pipeline.

---

## 10. `customer__reported_income` Diverges Across Models

The P01 of `customer__reported_income` moves in opposite directions across models:
- **Psyduck** and **Mr-mime**: P01 is near zero (values 0.5, 2) — the lowest-income applicants have very low incomes.
- **Homenum-revelio**: P01 = 50,000 (z=+4.0, baseline=9,478) — the lowest-income applicants report much *higher* incomes than historical.

If this is the same raw feature, the divergence likely reflects different applicant populations served by each model (e.g., Homenum-revelio may serve a higher-income product segment). Nonetheless, the signal in Homenum-revelio is worth investigating — a rising floor in reported income could indicate income inflation/manipulation in that channel.

---

## Summary Priority Table

| Priority | Signal | Model(s) | Status |
|----------|--------|----------|--------|
| P0 | Boavista data outage | Psyduck | Ongoing since Mar 27 |
| P0 | Numerical z-score bugs | Mr-mime, Psyduck | Fix needed |
| P1 | Identity fraud wave Mar 22–25 | All | Mostly resolved |
| P1 | first_name_email_similarity shift | All | Ongoing since Mar 27 |
| P1 | Application hour shift to 3am | Mr-mime | Ongoing since Mar 27 |
| P2 | ip_prospect__cpf_collisions_lag_30 spike | Psyduck | Ongoing since Mar 27 |
| P2 | Phone age linear trend | Homenum-revelio | Ongoing |
| P2 | Circulo credit mix drift | Mr-mime | Ongoing since Mar 20 |
| P3 | customer__reported_income P01 divergence | All | Ongoing |
