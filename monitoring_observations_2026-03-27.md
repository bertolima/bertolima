# Monitoring Observations — Mar 27, 2026

**Models reviewed:** `Homenum-revelio - v2` and `Mr-mime - v3`
**Period covered:** 2026-03-20 to 2026-03-26

---

## Overall Assessment

Both models have real signals worth investigating, but the reports also contain at least one clear monitoring artifact that needs a code fix. Findings are grouped below by priority.

---

## 1. Monitoring Bug — first_name_email_similarity (Mr-mime)

The z-score reported for `first_name_email_similarity` P50 is **z = −136,243,184,192,256.7**. This is numerically impossible in a well-behaved detector — the actual value (0.3846) is only 0.0154 below the baseline of 0.4, a difference far too small to produce a z-score on the order of 10^14. This is a **division by near-zero standard deviation** bug in the monitoring code. The baseline std dev for this feature must be essentially zero, causing the z-score computation to blow up.

**Action needed:** Add a floor/guard on the standard deviation used in z-score computation (e.g., `max(std, epsilon)` or clip z-scores at a sensible bound like ±1000). This anomaly should be suppressed until the fix is deployed.

---

## 2. Suspicious Trend — transunion_ubica_phones__phone_first_report_months (Homenum-revelio)

P10 is showing a perfectly linear increase of +7.0%/week with **R² = 1.00**. An R² of exactly 1.0 essentially never occurs in organic data. This almost certainly indicates a systematic issue such as:

- A reference date or anchor timestamp shifting in the phone age computation pipeline
- A bug where phone ages are accumulating day-by-day without being re-anchored

This is likely a **data pipeline artifact** rather than a real shift in the applicant population.

---

## 3. Cross-Model Contradiction — customer__reported_income P01

`customer__reported_income` P01 is anomalous in **both** models, but in **opposite directions**:

- **Homenum-revelio:** P01 spiked *up* to 50,000 (baseline = 7,895, z = +6.1). The lowest incomes in the sample are now higher than usual.
- **Mr-mime:** P01 dropped *down* to values of 0–2 (baseline P01 = 9.133, z as low as −8.4). The lowest incomes are lower than usual.

Both models receive reported income as an input but are seeing opposite distributional shifts at the low end. This is worth investigating — possible explanations include:
  - The two models are applied to different applicant segments (e.g., different channels or products) that are genuinely diverging
  - Different feature transformation/preprocessing pipelines for the same raw field
  - A data routing issue where each model is receiving a subset with different income characteristics

---

## 4. Sustained Infrastructure Issues — IP Collision Features (Homenum-revelio)

Both `prospect_ip_address__tax_id_ip_collision_15_days_censored` and `_90_days_censored` show:
- Missing rate spike with a **+6.00pp jump on 2026-03-24** (ongoing)
- P99 and P999 values dropping significantly vs baseline

The near-identical timing (+6.00pp on 2026-03-24 for both) strongly suggests a **shared upstream data outage or schema change** affecting IP-based collision lookups starting 2026-03-24.

---

## 5. Sustained Data Quality — is_zipcode_discrepant (Mr-mime)

Missing rate jumped from baseline ~12% to a period mean of ~17%, peaking at 24.01%, with a step-change of **+8.66pp on 2026-03-22**, sustained across multiple weekly reports. This has now persisted for at least 5+ days without recovery. At this point it should be treated as a **new baseline shift** rather than a transient anomaly, unless there is a known root cause.

---

## 6. Elevated Identity Fraud Signal — Stadium Outputs (both models)

- **Homenum-revelio:** 13 distinct high-risk spikes (`identity-fraud-high-risk`) with z between +2.6 and +8.2, spread across 2026-03-21 to 2026-03-26. The largest stadium spike on 2026-03-24 08h (value=250, expected=17, z=+12.6) is also under the analysis-queue reason.
- **Mr-mime:** 83 total stadium anomalies including high-risk spikes. Most extreme transient: 2026-03-20 22h (value=19, expected=3, z=+32.0).

The fraud-tagged spikes are spread across multiple days and both models simultaneously — this is consistent with a **genuine fraud campaign** or a new fraud pattern that the models are catching at elevated rates. Worth cross-referencing with fraud operations.

---

## 7. prospect__mgm_id_counter P99 Shift (Homenum-revelio)

P99 is 170 vs a baseline of 28.93 (z=+4.3, ongoing since 2026-03-23). A 6× jump at the 99th percentile suggests that a small fraction of applicants now have unusually high MGM ID counters (referral chain counts). This could indicate a viral referral campaign, a data ingestion batch, or MGM counter logic change.

---

## 8. Stable Predictions Despite Feature Shifts

Both reports note that calibrated predictions remain stable within historical ranges despite the feature anomalies. This is a positive signal — the models are not immediately destabilized by the input shifts. However, the sustained feature drifts (especially IP collision missing rates, is_zipcode_discrepant, and circulo proportion features in Mr-mime) should be monitored for eventual prediction impact.

---

## Summary Table

| Issue | Model | Type | Priority |
|---|---|---|---|
| first_name_email_similarity z-score bug | Mr-mime | Monitoring code bug | High — fix immediately |
| phone_first_report_months R²=1.0 trend | Homenum-revelio | Likely pipeline artifact | High — investigate pipeline |
| customer__reported_income P01 opposite directions | Both | Cross-model inconsistency | High — needs root cause |
| IP collision features missing rate spike (+6pp, 2026-03-24) | Homenum-revelio | Upstream data issue | High — ongoing |
| is_zipcode_discrepant sustained missing rate (+5pp since 2026-03-22) | Mr-mime | Sustained data quality | Medium — re-baseline or fix |
| Identity-fraud-high-risk stadium spikes (ongoing) | Both | Potential fraud campaign | Medium — flag ops |
| mgm_id_counter P99 ~6× baseline | Homenum-revelio | Behavioral shift | Low — monitor |
| emailage__first_seen_days P99.9 | Mr-mime | Ongoing input drift | Low — monitor |
