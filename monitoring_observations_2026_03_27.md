# Model Monitoring Observations — 2026-03-27

Reports reviewed: **Homenum-revelio v2** and **Mr-mime v3** (period 2026-03-20 to 2026-03-26).

---

## Overall Assessment

Both reports are broadly sensible in structure and content. A few items stand out as worth immediate attention, one of which is a clear **bug in the z-score calculation** for `first_name_email_similarity` in the Mr-mime report.

---

## Mr-mime v3

### Bug: `first_name_email_similarity` z-score is numerically broken
- Reported z = **-136,243,184,192,256.7** for a P50 shift of 0.3846 vs baseline 0.4 (delta of ~0.015).
- A z-score of that magnitude is physically impossible for a percentile shift of this size.
- The most likely cause is that the baseline standard deviation for this feature is near-zero (the feature is very stable historically), causing a divide-by-near-zero in the z-score computation.
- **Action needed:** cap z-scores or use a minimum std floor before computing z; otherwise this anomaly drowns out real signals and may break sorting/ranking logic.

### `circulo__proportion_of_tipo_credito_tc` — sustained drift
- P50 and P10 have both been below baseline since 2026-03-20 (>7 days), with z values of -8.4 to -12.1 at P50.
- The feature measures the proportion of credit-card-type credit, so a sustained drop could reflect a genuine portfolio shift (fewer TC products in the applicant pool) or an upstream feature-engineering change.
- Marked as `:monitoring-attention:` — correct. Worth correlating with any product or data changes around 03-20.

### `is_zipcode_discrepant` — missing rate sustained increase
- Missing rate went from ~12% baseline to a period mean of ~17% (peak 24.01%), with the step change on 2026-03-22.
- The pattern looks like a step, not a gradual drift, which suggests a **pipeline/data source change** rather than population shift.
- This has been ongoing for 5+ days and does not appear to be self-correcting.

### `customer__reported_income` P01 — anomalously low values
- Values of 0, 1, 2 at P01 (vs. baseline ~9) suggest a data quality issue: customers submitting implausibly low or zero income values.
- Notably, in Homenum-revelio P01 of the same feature spikes *upward* — these models likely see different sub-populations, so the directions are not necessarily contradictory, but the divergence is worth understanding.

### Stadium outputs — 83 anomalies is elevated
- The z=+32 and z=+24.2 spikes in isolated hours (value=19 and 15 vs. expected 3 and 1) are very high-z but with small absolute counts, suggesting intermittent bursts of fraud tags or system noise, not volume-level emergencies.
- The 8 Big Mama spikes across 7 days (vs. 4 in the prior week) indicate elevated but manageable operational signal.

---

## Homenum-revelio v2

### Stadium output — large spike requires investigation
- 2026-03-24 08h: value=250, expected=17, z=+12.6 (~14.7x above expected). This is the most operationally significant single point in either report.
- 13 identity-fraud-high-risk spikes across the period (z=+2.6 to z=+8.2) are elevated but individually moderate.
- The big spike coincides with Big Mama peaks on 2026-03-24, corroborating a real event rather than a monitoring artifact.

### `prospect__mgm_id_counter` P99 — 5.9x above baseline
- Value=170 vs. baseline=28.93 (z=+4.3, ongoing since 2026-03-23).
- This is a large relative change. Could indicate a referral/MGM campaign burst, a data pipeline issue where IDs are being over-counted, or a fraud vector using synthetic MGM IDs.
- The missing rate (94.68–95.63%) is within the ±1.17% band around baseline 94.99%, so the missing rate flag ("critical" label) appears **overly sensitive** — the actual deviation is at most ~0.6pp outside the baseline band. Worth recalibrating the threshold for this feature.

### `customer__reported_income` P01 — upward spike
- P01 = 50,000 (z=+6.1) on 2026-03-20, then ongoing at z=+6.1. Baseline P01=7,895.
- The lowest-income applicants are now reporting higher minimums. Could be a filtering/population change or a form validation change that prevents very low values.
- The chart shows this is not a new pattern (several prior spikes visible), suggesting the baseline may not be well-calibrated for a volatile feature.

### `transunion_ubica_phones__phone_first_report_months` P10 — linear trend
- +7.0%/week with R²=1.00 (perfectly linear) is almost certainly a real trend, not noise.
- P10 of phone age at first report steadily increasing means the youngest applicants are getting older phones. This is a slow demographic or product shift and is unlikely to cause model degradation immediately, but should be tracked for future retraining needs.

### `:monitoring-ok:` status may be slightly understated
- Given the z=+12.6 Stadium spike (the single largest operational anomaly across both reports) and 13 identity-fraud spikes, a `:monitoring-attention:` status would be more appropriate for Homenum-revelio. The large spike was transient and recovered, but investigation is warranted.

---

## Cross-model Observations

| Feature | Homenum-revelio | Mr-mime | Note |
|---|---|---|---|
| `customer__reported_income` P01 | Spiking **up** (z=+6.1) | Spiking **down** (z=-3.0) | Different sub-populations; directions make sense if different applicant segments |
| `identity-fraud-high-risk` Stadium spikes | 13 spikes | Present in 83 anomalies | Both elevated in same week — likely systemic fraud uptick |
| `prospect_ip_address__tax_id_ip_collision_*` missing rate | +6pp jump on 2026-03-24 | N/A | Single-day step suggests pipeline issue; both 15-day and 90-day variants affected identically — the source is upstream |

---

## Summary of Actions

| Priority | Item |
|---|---|
| High | Fix z-score overflow bug for `first_name_email_similarity` in Mr-mime |
| High | Investigate 2026-03-24 08h Stadium spike in Homenum-revelio (z=+12.6) |
| Medium | Root-cause `is_zipcode_discrepant` missing rate step change on 2026-03-22 |
| Medium | Investigate `prospect_ip_address__tax_id_ip_collision` missing rate +6pp step on 2026-03-24 |
| Medium | Investigate `prospect__mgm_id_counter` P99 spike — campaign event or fraud vector? |
| Low | Recalibrate missing-rate threshold for `prospect__mgm_id_counter` (currently over-sensitive) |
| Low | Recalibrate baseline for `customer__reported_income` P01 in Homenum-revelio (high historical volatility) |
| Low | Track `transunion_ubica_phones__phone_first_report_months` P10 trend for future retraining signal |
