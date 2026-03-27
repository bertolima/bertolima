# Mr-mime v3 — Monitoring Observations (2026-03-27)

Report period: 2026-03-20 to 2026-03-26

---

## Overall Assessment

The report is internally consistent and the anomalies described are plausible. The structure is correct and the z-scores are proportionate to the described deviations. One **critical issue** stands out that needs immediate attention: a likely numerical/computational bug in the `first_name_email_similarity` z-score.

---

## Issues Found

### 1. `first_name_email_similarity` — Implausible z-score (likely bug)

The reported z-score of **z = -136,243,184,192,256.7** for a P50 change from 0.4 (baseline) to 0.3846 (value) is physically impossible for a well-calibrated monitoring system.

- The actual shift is only ~3.8% below baseline (0.3846 vs 0.4).
- A z-score of this magnitude (~1.3×10¹⁴) implies the computed standard deviation in the baseline is essentially zero (or a floating point underflow/division-by-near-zero occurred).
- This is almost certainly a **numerical instability in the z-score computation**, not a real anomaly of that magnitude.
- **Action**: Check the baseline standard deviation stored for this feature's P50. If it is 0 or extremely close to 0 (e.g., the feature had no variance in the reference window), the z-score formula needs a floor or regularization to avoid division by near-zero.
- **The :monitoring-attention: flag is still appropriate**, but the z-score value itself should be treated as a monitoring system artifact, not a real signal.

---

## Genuine Anomalies Worth Tracking

### 2. `circulo__proportion_of_tipo_credito_tc` — Persistent structural shift

- P50 has been repeatedly anomalous (2026-03-20, 2026-03-23, 2026-03-24), with the 03-23 and 03-24 instances still ongoing at time of report.
- The magnitude is meaningful: P50 dropped from baseline 0.4006 to ~0.375 (about -6.4%), with P10 dropping from 0.134 to ~0.091 (about -32%).
- The recurrence pattern (not just noise — multiple days, both P50 and P10 affected) suggests a real change in the population applying for credit using "TC" (credit card) type.
- **Priority: Medium-High.** Sustained multi-percentile drop warrants investigating whether there was a product or credit policy change.

### 3. `is_zipcode_discrepant` — Sustained missing rate increase

- Baseline: 11.98% ± 7.51%. Current period mean: 16.94%, peak 24.01%.
- The +8.66pp single-day jump on 2026-03-22 and sustained elevation are consistent with an upstream data pipeline change or a change in how zipcode is collected/validated.
- This field is likely a fraud signal; higher missingness reduces its utility.
- **Priority: Medium-High.** The +4.96pp mean increase sustained over a week is notable. Worth checking if a pipeline deployment happened on or just before 2026-03-22.

### 4. `customer__reported_income` — Low-end ongoing anomaly

- P01 value of 2 (vs. baseline 9.133) ongoing since 2026-03-21, and P10 value of 1000 (vs. baseline 1693) ongoing since 2026-03-22.
- Low-end income values shifting down could reflect a change in the applicant population mix or a data entry/validation change.
- Worth noting this has been ongoing for ~5 days without recovery.
- **Priority: Medium.**

### 5. `emailage__first_seen_days` — P99.9 elevated since 2026-03-20

- P99.9 has been elevated at 7668 days vs. baseline 6765 (z=+6.8), ongoing for ~7 days.
- This indicates the oldest email ages seen at the tail of the distribution are getting older, which could mean a cohort of very old (potentially dormant or reused) email accounts is appearing in applications.
- Stable at a single elevated level (no escalation) — monitor for trend.
- **Priority: Low-Medium.**

### 6. `circulo__proportion_of_clave_unidad_monetaria_mx` — P90 elevated since 2026-03-24

- P90 at 0.8 vs. baseline 0.7496 (z=+7.4). A 3-day-old anomaly in a proportion feature.
- Not yet multi-week; worth watching.
- **Priority: Low.**

### 7. `circulo_cuentas__kurtosis_numero_pagos` — P50 ongoing since 2026-03-20

- Baseline is near zero (-0.003535), current value 0.1707. Mathematically this is a shift in the distributional shape of payment counts.
- High kurtosis at the median suggests more applicants with payment patterns concentrated around a central value (less spread). Context-dependent interpretation.
- **Priority: Low.**

### 8. `ip_prospect__tax_id_collisions_lag_30` — P99.9 since 2026-03-26

- Very recent (1-day-old), z=+2.5, value=103 vs. baseline 81.47. Borderline but worth monitoring.
- Higher tail collisions could indicate synthetic identity patterns or IP sharing.
- **Priority: Low (too new to assess trend).**

---

## Operational Monitoring Assessment

- **Stadium Outputs**: 83 anomalies over the week is elevated, but the distribution across multiple sub-queues and the mix of transient vs. recurring patterns is consistent with a noisy operational system without a single catastrophic failure. The 2026-03-25 02h spike (value=82, expected=51, z=+12.0, risk=high) in the identity-fraud-high-risk queue is the most operationally significant item and warrants a review of that batch.
- **Big Mama Reports**: Frequent transient spikes (8 over 7 days) but all described as transient — no structural shift pattern here.

---

## Summary

| Feature | Status | Priority |
|---|---|---|
| `first_name_email_similarity` z-score | Monitoring bug (numerical instability) | Fix monitoring |
| `circulo__proportion_of_tipo_credito_tc` | Ongoing structural shift | Medium-High |
| `is_zipcode_discrepant` | Sustained missing rate increase | Medium-High |
| `customer__reported_income` | Ongoing low-end shift | Medium |
| `emailage__first_seen_days` | Ongoing P99.9 elevation | Low-Medium |
| `circulo__proportion_of_clave_unidad_monetaria_mx` | Recent P90 elevation | Low |
| `circulo_cuentas__kurtosis_numero_pagos` | Ongoing since 03-20 | Low |
| `ip_prospect__tax_id_collisions_lag_30` | Very recent | Watch |
| Calibrated prediction | Stable | OK |
