# Model Monitoring Observations — Mar 28, 2026

Models reviewed: **Homenum-revelio v2** and **Mr-mime v3**  
Monitoring window: 2026-03-20 to 2026-03-26

> Note: The Mar 28 report covers the same weekly window as the late-Mar 27 run. Findings are consistent across both runs, which increases confidence in the anomalies flagged below.

---

## Overall Assessment

Both models show real, actionable signals this week. The monitoring is functioning correctly — anomalies are genuine and well-described — with one confirmed computation bug that needs fixing. The `:monitoring-attention:` severity label is appropriate. The consistency between the Mar 27 and Mar 28 runs (identical findings, identical values) validates the monitoring pipeline's stability.

---

## 1. Computation Bug — `first_name_email_similarity` z-score (Mr-mime v3)

**Status: confirmed bug**

The reported z-score of `z = -136,243,184,192,256.7` for the P50 anomaly since 2026-03-26 is not physically meaningful. A magnitude of ~10^14 is almost certainly caused by near-zero baseline standard deviation (division by ≈ 0). The actual value shift (0.3846 vs baseline 0.4) represents a ~3.8% relative change — trivial and not anomalous. This is a **monitoring computation bug**, not a genuine feature anomaly.

**Root cause:** The baseline std for this feature likely collapsed to near-zero (e.g., the baseline window had near-constant values, a single-quantile point estimate was used, or the feature was recently added with insufficient history). Division by a near-zero std produces arbitrarily large z-scores.

**Recommended fix:** Add a floor on the denominator (`max(std, ε)` where ε is a small minimum, e.g., 0.001 × |mean|) or suppress z-score alerts entirely when baseline std falls below a minimum threshold.

---

## 2. Cross-Model Signal — `customer__reported_income`

**Status: ongoing, high priority**

This feature is anomalous in **both models simultaneously**, but in opposite directions:
- **Homenum-revelio v2:** P01 spiked *upward* to 50,000 (baseline 7,895, z=+6.1) on 2026-03-20, with the signal ongoing through 2026-03-21. The bottom tail of the income distribution shifted right — lowest-income applicants are reporting unusually high values.
- **Mr-mime v3:** P01 dropped to near-zero (z=-3.0, value=2 on 2026-03-21, ongoing); P10 dropped to 1,000 (z=-3.4 on 2026-03-22, ongoing) vs baseline of 9 and 1,693 respectively. Some applicants are reporting essentially no income.

Bidirectional drift in the same feature across two independently monitored models, both starting around 2026-03-20–21, is a strong indicator of a **data collection or encoding change at the source**. Possible causes: a front-end change allowing free-text or out-of-range income entry, a new application channel with a different customer income profile, or a unit/normalization change (e.g., monthly vs annual income toggling). The opposite directions suggest the change may affect different applicant segments that happen to be routed to different models.

**This is the highest-priority feature anomaly this week.**

---

## 3. Upstream Pipeline Issue — IP Collision Missing Rate

**Status: ongoing, data engineering escalation needed**

Both `prospect_ip_address__tax_id_ip_collision_15_days_censored` and `prospect_ip_address__tax_id_ip_collision_90_days_censored` show a **+6.00pp missing rate jump on exactly 2026-03-24**, with:
- Identical period means (54.39%) across both features
- Identical baseline (56.62% ± 3.92%) across both features
- Concurrent P99/P999 drops in non-missing values

Perfect synchrony across two separate features derived from the same upstream source on the same calendar date is a textbook signature of an **upstream data pipeline event**: IP enrichment service outage, schema change, or a filtering rule added to the feature store on 2026-03-24. This is not a model behavior issue.

Note that the 15-day and 90-day variants showing identical missing rate jumps rules out a lookback-window artifact — the missingness is at the IP-record level, not the aggregation level.

---

## 4. Sustained Fraud Campaign Signal (Homenum-revelio v2)

**Status: ongoing, all-week pattern**

Multiple signals converge on a fraud campaign active during the full 2026-03-20 to 2026-03-26 window:
- **13 high-risk (`identity-fraud-high-risk`) stadium spikes** sustained across all 7 days, z ranging +2.6 to +8.2. This is not a single-day event — it is a week-long elevated fraud pattern.
- **`transunion_ubica_emails__email_count_recent_reports`:** P99.9 elevated since 2026-03-21 (z=+5.7, value=5 vs baseline=3.967), meaning a small subset of applicants have unusually many recent email-linked reports — consistent with email addresses used in fraud activity.
- **`transunion_ubica_phones__phone_first_report_months`:** P10 increasing at +7.0%/week (R²=1.00) — phones appearing in applications are getting "older" at the bottom of the distribution. A perfectly linear trend (R²=1.00) over 7 daily points is unusual for organic behavioral data; this warrants a longer-lookback validation before drawing conclusions.
- **`prospect__mgm_id_counter`:** P99 = 170 vs baseline 28.93 (z=+4.3, ongoing since 2026-03-23). A small number of applicants have accumulated extraordinarily high referral counts. High MGM counts in a fraud period could indicate synthetic referral networks.

Taken together, these signals are consistent with an organized fraud attempt targeting the product during this period. The fraud-high-risk stadium counts should be cross-referenced with actual decisions to assess model response effectiveness.

---

## 5. Sustained Data Degradation — `is_zipcode_discrepant` (Mr-mime v3)

**Status: non-recovering, data engineering escalation needed**

Missing rate jumped +8.66pp on 2026-03-22 and **has not recovered** through 2026-03-26 (period mean 16.94%, peak 24.01%, vs baseline 11.98% ± 7.51%). A non-recovering step-change in missingness for a boolean flag is almost always a pipeline or computation change, not transient noise. Likely causes: address validation API change, new data source for one side of the zip comparison, or a schema/key mismatch introduced on 2026-03-22.

Since the feature is used as a model input and missingness is up ~5pp permanently, the imputation strategy matters for model output stability.

---

## 6. Shared Infrastructure Queue Event

**Status: resolved (transient), but worth correlating**

The `:fast-analysis-queue` valleys in both models are closely aligned in time:
- Homenum-revelio: z=-6.2 at 2026-03-21 20h (value=381, expected=1,442)
- Homenum-revelio: z=-5.6 at 2026-03-21 22h (value=288, expected=1,469)
- Mr-mime: z=-10.6 at 2026-03-22 02h (value=644, expected=854)

These valley events are separated by ~6 hours across two independently tracked models, and both are in the `:fast-analysis-queue` reason. This timing overlap strongly suggests a **shared infrastructure event** — queue saturation, deployment, or processing delay — around 2026-03-21 20h–2026-03-22 02h. The Mr-mime spike at 2026-03-20 22h (z=+32.0, value=19 vs expected=3) may be the initial trigger event. Cross-reference with infra/deployment logs for this window.

---

## 7. Lower-Priority Items

**`circulo__proportion_of_tipo_credito_tc` (Mr-mime v3):** P50 and P10 drops ongoing since 2026-03-23 (P50 z=-12.1 recovered on 2026-03-24, P50 z=-8.4 ongoing on 2026-03-23). This is a proportion feature — a sustained lower proportion of `tipo_credito_tc` in the Circulo credit mix. Could reflect a change in Circulo's data reporting or a shift in the applicant pool's credit product mix. Borderline severity but persistent.

**`emailage__first_seen_days` P99.9 (Mr-mime v3):** Elevated since 2026-03-20 (z=+6.8, value=7,668 vs baseline=6,765). Older email ages at the 99.9th percentile mean the tail of oldest email addresses in applications is growing. Directionally benign (older emails correlate with lower fraud risk) but worth confirming with Emailage whether a database update or coverage expansion occurred.

**`ip_prospect__tax_id_collisions_lag_30` P99.9 (Mr-mime v3):** Ongoing since 2026-03-26 (z=+2.5, value=103 vs baseline=81.47). A small increase in the upper tail of IP-to-tax-ID collision counts. May be part of the same fraud campaign signal visible in Homenum-revelio.

**`circulo_cuentas__kurtosis_numero_pagos` P50 (Mr-mime v3):** Ongoing since 2026-03-20 (z=+2.8, value=0.1707 vs baseline=0.003535). The distribution of payment count kurtosis has shifted. Marginal signal on its own but consistent with a change in the credit bureau data.

---

## Summary of Action Items

| Priority | Issue | Recommended Owner |
|----------|-------|-------------------|
| High | Fix z-score computation bug (near-zero std) for `first_name_email_similarity` | ML/Monitoring Engineering |
| High | Trace `customer__reported_income` bidirectional anomaly to source — both models affected since 2026-03-20 | Data Engineering + Risk |
| High | Investigate IP enrichment pipeline change on 2026-03-24 (both `_15_days` and `_90_days` features) | Data Engineering |
| Medium | Root-cause `is_zipcode_discrepant` sustained missing rate increase since 2026-03-22 | Data Engineering |
| Medium | Cross-reference sustained fraud signals (stadium + TU emails + MGM counter) with decision outcomes | Risk/Fraud Team |
| Medium | Check for referral campaign or counter bug behind `prospect__mgm_id_counter` P99=170 | Product + Data Engineering |
| Low | Validate `transunion_ubica_phones__phone_first_report_months` trend with longer lookback | ML Team |
| Low | Confirm `emailage__first_seen_days` shift with Emailage — likely benign | ML Team |
| Low | Cross-reference `ip_prospect__tax_id_collisions_lag_30` P99.9 with fraud campaign evidence | Risk Team |
