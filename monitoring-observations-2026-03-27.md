# Model Monitoring Observations — Mar 27, 2026

Models reviewed: **Homenum-revelio v2** and **Mr-mime v3**  
Monitoring window: 2026-03-20 to 2026-03-26

---

## Overall Assessment

Both models show real, actionable signals this week. The monitoring is surfacing genuine anomalies worth investigating, though one likely computation bug needs a fix. The `:monitoring-attention:` vs `:monitoring-ok:` severity distinction is appropriate given what the data shows.

---

## Critical Issue: Corrupted Z-Score

**`first_name_email_similarity` (Mr-mime v3):** The reported z-score of `z = -136,243,184,192,256.7` for the P50 anomaly since 2026-03-26 is not physically meaningful. A z-score of this magnitude is almost certainly caused by a near-zero or zero baseline standard deviation (division by ~0). The feature value (0.3846 vs baseline 0.4) is a tiny shift—completely unremarkable—that would never generate a real z-score anywhere near this. This is a **monitoring computation bug**, not a genuine feature anomaly. The standard deviation of `first_name_email_similarity` in the baseline likely collapsed to near-zero (e.g., if the baseline window contained near-constant values or a single quantile was used). Recommend adding a floor on the denominator (e.g., `max(std, epsilon)`) or excluding features with near-zero baseline variance from z-score alerting.

---

## Cross-Model Signal: `customer__reported_income`

This feature is anomalous in **both models simultaneously**, but in opposite directions:
- **Homenum-revelio v2:** P01 spiked upward (z=+6.1), meaning the very lowest-income applicants are reporting unusually high incomes (or the bottom tail of the distribution shifted right).
- **Mr-mime v3:** P01 went down to near-zero values (z=-3.0 to -8.4, values as low as 0–2), meaning some applicants are reporting essentially no income.

The fact that both directions are anomalous at the same time suggests a **data collection or encoding change** at the source (e.g., a front-end change allowing free-text income entry, a new application channel with different income ranges, or a normalization/unit change). This is the highest-priority feature anomaly to trace back to ingestion.

---

## Synchronized IP Collision Missing Rate Spike (Homenum-revelio v2)

Both `prospect_ip_address__tax_id_ip_collision_15_days_censored` and `prospect_ip_address__tax_id_ip_collision_90_days_censored` show a **+6.00pp missing rate jump on exactly 2026-03-24**, and both have the same period mean (54.39%) vs the same baseline (56.62% ± 3.92%). The perfect synchrony across two separate features on the same date strongly points to an **upstream data pipeline change**—likely the IP enrichment service stopped returning data for a subset of records on that date (e.g., a provider outage, a schema change, or a filtering rule added to the feature store). The concurrent P99 drops in the non-missing values further support this: the population of records still getting values may have become more restrictive. This is not a model behavior issue but a data availability issue that should be escalated to the data engineering team.

---

## `prospect__mgm_id_counter` High Values (Homenum-revelio v2)

P99 of 170 vs a baseline of 28.93 (z=+4.3, ongoing since 2026-03-23) indicates a small number of applicants are showing extremely high member-get-member referral counts. The baseline missing rate (~95%) means this feature is populated for only ~5% of applicants, so even a handful of high-value outliers can shift P99 substantially. Worth checking whether a referral campaign launched around 2026-03-23, or whether there is a referral-counter reset bug creating artificial accumulation.

---

## `is_zipcode_discrepant` Missing Rate Sustained Jump (Mr-mime v3)

Missing rate rose from baseline 11.98% ± 7.51% to 16.94% (peak 24.01%), with a single-day +8.66pp jump on 2026-03-22 that has been **sustained** through 2026-03-26. Given the baseline std is already high (7.51%), this was a large and persistent shock. A 5pp sustained increase in missingness for a boolean flag likely indicates a change in how zip code discrepancy is computed or sourced—possibly an address validation API change or a new data source used for one of the two addresses being compared. Since the change is sustained (not recovering), this is almost certainly a pipeline change rather than transient noise.

---

## Trends Worth Watching

**`transunion_ubica_phones__phone_first_report_months` (Homenum-revelio v2):** P10 increasing at +7.0%/week with R²=1.00. A perfect linear fit over a week-long window is statistically suspicious—it may reflect a genuine drift (phone number data aging, fewer recent phone registrations being reported) or could be an artifact of a rolling baseline that is itself drifting. The R²=1.00 suggests a very clean monotonic increase across daily data points, which is unusual for organic behavioral data. This warrants a longer lookback to see if it pre-dates the monitoring window.

**`emailage__first_seen_days` (both models):** P99.9 elevated since 2026-03-20 in Mr-mime (z=+6.8, value=7668 vs 6748) and the same feature appears in Homenum-revelio context. This means the oldest email addresses in the tail are getting older—possibly a new customer segment (older accounts, established emails) or Emailage updating their database coverage. Directionally this could mean lower fraud risk at the tail (older emails are generally less fraudulent), so it may not be actionable but is worth confirming with Emailage.

---

## Operational (Stadium/Big Mama) Observations

**Mr-mime v3** recorded 83 stadium anomalies across the week, including the largest spike z=+32.0 at 2026-03-20 22h (value=19 vs expected 3) and a significant valley z=-10.6 at 2026-03-22 02h (value=644 vs expected 854). The spike/valley pattern concentrated around 2026-03-20–22 aligns with the timing of several feature anomalies, suggesting a real applicant volume or queue processing event drove both operational and feature signals simultaneously.

**Homenum-revelio v2** had 13 high-risk (`identity-fraud-high-risk`) stadium output spikes ranging z=+2.6 to z=+8.2 across the full week. This is a sustained elevated fraud signal, not a single-day event. Together with the `transunion_ubica_emails` and `transunion_ubica_phones` anomalies, this is consistent with a fraud campaign targeting the product during this period.

The deep valleys in `:fast-analysis-queue` (Homenum-revelio: z=-6.2 on 2026-03-21 20h; Mr-mime: z=-10.6 on 2026-03-22 02h) may indicate the same queue saturation or processing delay event, given they occur within ~6 hours of each other across two models. Likely a shared infrastructure event.

---

## Summary of Action Items

| Priority | Issue | Owner |
|----------|-------|-------|
| High | Fix `first_name_email_similarity` z-score computation bug | ML/Monitoring Engineering |
| High | Investigate `customer__reported_income` bidirectional anomaly across models | Data Engineering + Risk |
| High | Trace IP collision missing rate +6pp jump on 2026-03-24 to upstream pipeline | Data Engineering |
| Medium | Investigate `is_zipcode_discrepant` sustained +5pp missing rate since 2026-03-22 | Data Engineering |
| Medium | Check for referral campaign or counter bug driving `prospect__mgm_id_counter` P99=170 | Product + Data Engineering |
| Low | Validate `transunion_ubica_phones__phone_first_report_months` trend with longer lookback | ML Team |
| Low | Confirm `emailage__first_seen_days` shift with Emailage (likely benign, new customer segment) | ML Team |
