# Model Monitoring Observations — Mar 28, 2026

> Auto-generated review of monitoring reports for: **Psyduck v4v2**, **Mr-mime v3**, **Homenum-revelio v2**
> Period covered: 2026-03-21 to 2026-03-27

---

## Overall Assessment

The monitoring looks **broadly coherent** — anomaly detection is firing on real signals across all three models. However, several observations are worth flagging, including one likely computation bug, one probable upstream data outage, and multiple sustained feature drifts requiring attention.

---

## Cross-Model Observations

### 1. `customer__reported_income` anomalies appear in all three models — but in opposite directions

- **Psyduck**: P01 ongoing since Mar 21 — value=0.5 vs baseline≈1.0 (z=−273.7)
- **Mr-mime**: P01 values of 0–2 vs baseline=9.133 (z as low as −3.9), multiple dates
- **Homenum-revelio**: P01 *spiked to 50,000* vs baseline=9,478 (z=+6.1) on Mar 20

The fact that Psyduck/Mr-mime show extremely **low** P01 values while Homenum-revelio shows an extremely **high** P01 value could reflect legitimately different applicant populations across the models, but it's worth confirming there's no data preprocessing difference or feature engineering inconsistency causing this divergence.

The z=−273.7 in Psyduck is unusually large even for a real anomaly — worth verifying the baseline variance estimate is not near zero.

### 2. Identity-fraud-high-risk spikes are consistent and persistent across all models

All three models logged high-risk `identity-fraud-high-risk` stadium anomalies throughout Mar 21–27. The concentration is notably elevated on **Mar 24–25**, with Mr-mime logging 83 total anomalies and Homenum-revelio logging 65 across the period. This consistent cross-model signal is worth triaging against fraud operations data to determine if there was a genuine fraud wave or a pipeline/labeling artifact.

### 3. Mar 22–24 is a period of elevated anomaly density across all models

Stadium outputs, Big Mama reports, and feature anomalies all cluster around Mar 22–24. This is likely a real event (high application volume, fraud wave, or upstream data change) rather than a monitoring artifact.

---

## Model-Specific Observations

### Psyduck v4v2

**Boavista data pipeline — likely outage on Mar 27**

All four Boavista-derived features simultaneously show massive missing rate spikes on Mar 27:
- `boa_vista__postcode_match_size`: +22.37pp (31% → 53%)
- `boavista__nb__score`: +27.40pp (17% → 42%)
- `boavista__nu__score`: +19.40pp (13% → 33%)
- `boavista__10__score`: +19.00pp (16% → 36%)

A simultaneous drop of this magnitude across all Boavista features points to an upstream API outage or ingestion failure on Mar 27, not a real input distribution shift. This should be verified against Boavista ingestion logs.

**`reapp__mean__inviter__boavista__*` features also affected**

`reapp__mean__inviter__boavista__nt__score` and `reapp__mean__inviter__boavista__nu__score` both show P50 drops (z=−5.6 and z=−7.0 respectively) as of Mar 27 — consistent with the same Boavista data gap reducing aggregated scores.

**`ip_prospect__cpf_collisions_lag_30` — elevated since Mar 21**

P99.9 elevated since Mar 21 (value=90 vs baseline=68.63), and a new P50 anomaly since Mar 27 (value=1 vs baseline=0.033, z=+5.3). An uptick in same-IP CPF collisions in the 30-day lag window may indicate a coordinated fraud pattern worth investigating.

**`shipping_latitude` P10 drop — small absolute shift, high z**

P10 dropped to −26.07 vs baseline −25.46 (z=−16.5). The absolute shift is ~0.6 degrees latitude, which is small geographically but the tight historical variance makes this statistically significant. Worth checking if there's been a routing or address-parsing change.

---

### Mr-mime v3

**`first_name_email_similarity` — z=−136,243,184,192,256.7 is a computation bug**

This z-score is numerically nonsensical (~136 trillion). It almost certainly results from a near-zero variance estimate in the baseline denominator causing overflow or catastrophic cancellation. The feature itself may still be anomalous, but the monitoring system cannot be trusted to correctly characterize this anomaly until the baseline variance is recalculated. This is a bug in the monitoring system to fix.

**`day_hour__applied_at` — P50 = 3 vs baseline ≈ 15.67 (z=−23.2)**

The median application hour shifted from ~3pm (hour 15–16) to 3am (hour 3). This is a striking behavioral shift. Possible causes: bot activity, change in geographic distribution of applicants (timezone effect), or a data timestamp recording issue. This warrants urgent investigation given that fraudulent applications often spike at unusual hours.

**`circulo__proportion_of_tipo_credito_tc` — persistent drift**

P50 has been below baseline since Mar 20 and remains ongoing. The feature measures proportion of credit type TC in a bureau snapshot — a steady downward drift (baseline 0.40 → current 0.36–0.375) over a week suggests a real shift in the credit composition of the incoming applicant population or a Circulo data feed change.

**`circulo__proportion_of_clave_unidad_monetaria_mx` P90 elevated since Mar 24**

P90 at 0.8 vs baseline 0.7496 (z=+7.4), ongoing. Together with the `tipo_credito_tc` drift, this points to a persistent change in the Circulo data distribution for this model's applicant population that may need baseline recalibration.

**`is_zipcode_discrepant` — missing rate spiked +8.66pp on Mar 22 (sustained)**

The missing rate jumped from ~12% to a peak of 24% and remains elevated (period mean ~17%). If this feature is used in the model, a sustained missing rate increase of this magnitude may affect prediction quality.

---

### Homenum-revelio v2

**`transunion_ubica_phones__phone_first_report_months` — clean linear trend (R²=1.00)**

P10 is increasing at +6.9–7.0%/week with a perfect R² of 1.00. A perfectly linear trend with no noise is unusual for a real distributional shift — it may indicate a systematic reporting change in TransUnion Ubica (e.g., a rolling-window calculation anchored to a fixed date that is incrementing over time). Worth confirming with the data team whether TransUnion Ubica changed the phone age calculation methodology recently.

**`transunion_ubica_emails__email_count_recent_reports` P99.9 elevated since Mar 21**

Consistently elevated (value=5 vs baseline≈4, z=+5.7), now 7 days ongoing. Given it's a tail percentile, this may reflect a small population of applicants with unusually high email report counts — could be a fraud signal worth flagging to the fraud team.

**`prospect__mgm_id_counter` — high missing rate (94–96%) with P99 spike**

P99 at 170 vs baseline≈29, z=+4.3, ongoing since Mar 23. The high base missing rate (≈95%) means MGM ID is rarely populated, but the distribution of non-missing values has shifted significantly — potentially indicating a change in the MGM program or a data quality issue in how MGM IDs are populated.

**`first_name_email_similarity` — directionally opposite to Mr-mime**

Homenum-revelio sees P99.9 spike to 1.0 (z=+8.3, more similarity) while Mr-mime sees a drop (less similarity at P50). These models may serve different applicant segments, but the cross-model divergence in the same feature is notable.

---

## Summary of Action Items

| Priority | Item | Model(s) |
|----------|------|----------|
| **High** | Investigate Boavista data outage on Mar 27 — check ingestion logs | Psyduck |
| **High** | Investigate `day_hour__applied_at` P50 shift to 3am — possible bot activity or timestamp bug | Mr-mime |
| **High** | Fix monitoring bug: `first_name_email_similarity` z-score overflow | Mr-mime |
| **Medium** | Triage identity-fraud-high-risk stadium spike cluster on Mar 24–25 against fraud ops data | All |
| **Medium** | Investigate `ip_prospect__cpf_collisions_lag_30` elevation since Mar 21 | Psyduck |
| **Medium** | Verify if `transunion_ubica_phones__phone_first_report_months` trend is a methodology change | Homenum-revelio |
| **Medium** | Investigate `circulo` feature drift (tipo_credito_tc, clave_unidad_monetaria_mx) | Mr-mime |
| **Low** | Clarify why `customer__reported_income` P01 direction is opposite across Psyduck/Mr-mime vs Homenum-revelio | All |
| **Low** | Consider baseline recalibration for `circulo` features if drift is real | Mr-mime |
| **Low** | Verify `shipping_latitude` routing/address-parsing change | Psyduck |
