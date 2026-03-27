# Model Monitoring Observations — Mar 27, 2026

Review of the monitoring reports published on 2026-03-27 for the period 2026-03-20 to 2026-03-26.

---

## Homenum-revelio v2

### Overall assessment
The report carries a `:monitoring-ok:` badge, but the volume of anomalies is substantial enough to warrant attention. The overall situation looks reasonable from a model perspective — feature drift has not yet translated into a prediction distribution shift — but several signals point to upstream data quality / pipeline issues that should be investigated.

### Stadium Outputs (Operational)
- The extreme spike on **2026-03-24 08h** (`value=250, expected=17, z=+12.6`) for the `analysis-queue` reason is the single most concerning operational anomaly. A 15× volume surge in a single hour is unlikely to be organic traffic; a burst-replay, retry storm, or upstream system event should be ruled out.
- The valleys on **2026-03-21 20h** (`z=-6.2`) and **22h** (`z=-5.6`) for `fast-analysis-queue` suggest a simultaneous throughput drop — possibly a scheduled maintenance window or queue routing issue coinciding with that date. The spike/valley pair pattern across queue types on similar dates is suggestive of **traffic re-routing** rather than genuine demand changes.
- The **13 ongoing `identity-fraud-high-risk` spikes** (z=+2.6 to z=+8.2) spanning six days are worth tracking closely. Sustained elevation in high-risk scores could indicate a real fraud wave, or could indicate a upstream data change (e.g. new IP ranges, new ID resellers) inflating risk signals.
- Big Mama spikes on 2026-03-23–24 (z up to +6.9) align temporally with the stadium anomalies, which is internally consistent.

### Feature Monitoring
- **`customer__reported_income` (P01):** A P01 spike to 5e+04 vs. baseline 7895 (z=+6.1) signals that the lowest-income applicants are suddenly reporting very high incomes. This is either a data entry / encoding change on the front end, or a segment of applicants behaving unusually. Given it is ongoing as of 2026-03-21, this deserves a data pipeline check.
- **`prospect__mgm_id_counter` (P99 + missing rate):** The combination of P99 rising to 170 (baseline≈29, z=+4.3) **and** a critical missing rate of 94.68–95.63% (baseline 94.99%) is a red flag. The high missing rate is stable (baseline is already ~95%), so that alone is not alarming, but the P99 jump in the non-missing tail means the feature values when present have shifted significantly. This could indicate a referral/MGM program change.
- **`prospect_ip_address__tax_id_ip_collision_*`:** Both the 15-day and 90-day versions show concurrent P99/P999 drops and a +6pp missing rate jump on 2026-03-24. The timing and coherence across related features strongly suggest a **change in the IP data provider or censoring logic** around that date rather than organic applicant behavior.
- **`transunion_ubica_emails__email_count_recent_reports` (P99.9):** Ongoing since 2026-03-21, z=+5.7. Elevated extreme values in bureau email lookups may mean TransUnion updated their data (more historical records now returned), or a batch of applicants with unusual bureau history is being processed.
- **`transunion_ubica_phones__phone_first_report_months` (P10 trend):** A +7%/week trend with R²=1.00 is a near-perfect linear trend — almost certainly a systematic shift, not noise. This feature measures how long ago a phone was first seen by the bureau; a steadily rising P10 means the lowest-tenure phones are aging consistently. This could just reflect bureau data maturing, but should be cross-checked against model score distributions.

### Key question
None of the above anomalies have (yet) produced a visible prediction distribution shift, but the concentration of anomalies on **2026-03-21** and **2026-03-24** suggests at least two distinct upstream events. Recommend triaging those two dates specifically.

---

## Mr-mime v3

### Overall assessment
The report carries a `:monitoring-attention:` badge — appropriately so. The `first_name_email_similarity` anomaly has an astronomically large z-score that signals a monitoring bug, and several ongoing feature drifts suggest real distributional changes in the applicant population.

### Stadium Outputs (Operational)
- The spike on **2026-03-20 22h** (`value=19, expected=3, z=+32.0`) and **2026-03-22 00h** (`value=15, expected=1, z=+24.2`) for sub-queues with reason `:NA` are very high z-scores for small absolute counts. The model is being triggered for a very small subset of cases in an unusual queue context — worth checking whether `:NA` queues are a new routing type or a labeling artifact.
- The **83 total anomalies** across low/medium/high risk and multiple reasons in just 7 days is notably higher volume than Homenum-revelio, which may partly reflect that Mr-mime processes more diverse traffic segments.
- The valley on **2026-03-22 02h** (`value=644, expected=854, z=-10.6`) in what appears to be the main queue echoes the Homenum-revelio valley on 2026-03-21, suggesting a **shared infrastructure disruption around that time**.
- Multiple Big Mama spikes (8 events, z up to +7.6) are denser than the previous week. The recurrence on 2026-03-24–25 aligns with the same dates flagged in Homenum-revelio, reinforcing the hypothesis of a platform-level event on those days.

### Feature Monitoring
- **`first_name_email_similarity` (P50, z=-136 trillion):** This z-score (`z=-136243184192256.7`) is clearly a numerical artifact — likely a near-zero variance in the baseline that blows up the z-score denominator. The actual value (0.3846 vs. baseline 0.4) represents a ~3.8% drop in P50, which on its own is borderline meaningful. **This is a monitoring system bug that should be fixed** — the baseline standard deviation for this feature is likely computed incorrectly (possibly zero or near-zero), producing nonsensical z-scores.
- **`circulo__proportion_of_tipo_credito_tc`:** P50 and P10 are both depressed and ongoing since 2026-03-23, with P50 at 0.375 vs. baseline 0.4006 (z=-8.4). This proportion of credit card-type credits from bureau data has been persistently lower for over a week — a real signal. This could mean fewer applicants have credit cards, or bureau data coverage for credit-card-type accounts changed.
- **`circulo__proportion_of_clave_unidad_monetaria_mx`:** P90 is elevated since 2026-03-24 (z=+7.4). The timing (same date as other anomalies) and the fact it is a bureau proportion feature again points to a Circulo (credit bureau) data change event around 2026-03-24.
- **`emailage__first_seen_days` (P99.9):** Ongoing since 2026-03-20, z=+6.8. Extreme-tail email ages are rising — oldest emails in the tail are even older than baseline. Also seen in Homenum-revelio data, suggesting this is cross-model.
- **`customer__reported_income`:** P01 is depressed (value=2, ongoing), opposite direction from Homenum-revelio where P01 spiked upward. These two models may serve different customer segments, but monitoring the divergence is useful.
- **`is_zipcode_discrepant`:** Missing rate jumped from baseline ~12% to a period mean of 16.94%, peaking at 24%, with a +8.66pp single-day jump on 2026-03-22. This is sustained and represents a meaningful increase in the proportion of applications where the reported zipcode doesn't match. Either the zipcode matching data source changed, or there's a genuine increase in address discrepancies among applicants.
- **`ip_prospect__tax_id_collisions_lag_30` and `circulo_cuentas__kurtosis_numero_pagos`:** Both flagged with ongoing anomalies since 2026-03-26 and 2026-03-20 respectively, suggesting these drifts are not self-correcting.

### Key question
The near-zero denominator bug on `first_name_email_similarity` should be triaged first (monitoring bug vs. feature computation bug). The cluster of Circulo-sourced feature anomalies all activating around 2026-03-24 is likely a single root cause — a Circulo data pipeline or schema change on that date.

---

## Cross-model observations

1. **Shared infrastructure event around 2026-03-21–22:** Both models show volume valleys in their primary queue signals on the night of 2026-03-21, consistent with a platform disruption (deployment, maintenance, or outage).
2. **Shared event around 2026-03-24:** Both models show multiple anomalies clustering on 2026-03-24. Homenum-revelio's IP collision feature and Mr-mime's Circulo proportion features both activate this date, suggesting a **bureau / third-party data provider change** (likely Circulo or IP data source) that affected both models simultaneously.
3. **`emailage__first_seen_days` P99.9** is elevated in both models since 2026-03-20, with similar z-scores and values. This cross-model consistency points to a single upstream Emailage data change rather than model-specific behavior.
4. **`customer__reported_income`** moves in opposite directions across the two models (P01 up in Homenum-revelio, P01 down in Mr-mime), which makes sense if the models serve different customer risk segments. Worth confirming whether the applicant populations are truly segmented.
5. **Prediction stability:** Neither model reports an anomaly in its calibrated prediction or score output distribution, which is reassuring — the feature drifts have not yet propagated to score drift. This gives a window to investigate root causes before model performance is impacted.

---

## Recommended actions

| Priority | Action |
|----------|--------|
| High | Investigate `first_name_email_similarity` z-score artifact in Mr-mime — fix baseline std computation |
| High | Audit 2026-03-24 for Circulo / IP data provider changes; cross-reference with data engineering team |
| High | Investigate 2026-03-21 queue valley — check for infrastructure events (deployments, outages) |
| Medium | Monitor `is_zipcode_discrepant` missing rate — if it doesn't recover, check zipcode matching data source |
| Medium | Investigate `customer__reported_income` P01 spike in Homenum-revelio — check for front-end encoding changes |
| Medium | Track `transunion_ubica_phones__phone_first_report_months` P10 trend — confirm it is bureau data aging, not a real population shift |
| Low | Review `identity-fraud-high-risk` spike cadence in Homenum-revelio — 13 spikes over 6 days may warrant fraud team review |
