# Monitoring Report Observations — Mr-mime v3 (2026-03-16 to 2026-03-22)

**Review date:** 2026-03-26  
**Report version:** Mr-mime v3  
**Overall:** The report is internally consistent and coherent. The structure is sound. Below are observations on whether each signal makes sense and what warrants follow-up.

---

## Operational Monitoring

### Stadium Outputs

**Makes sense, but extremely elevated — warrants investigation.**

- The largest spike (z=+32.0 on 2026-03-20 22h, value=19 vs expected=3) represents a ~6x burst in output volume. A z-score of 32 is well into "almost certainly not random noise" territory — this is a real event.
- Six distinct spikes over six consecutive days (Mar 16, 18, 19, 20, 21) tagged `identity-fraud-high-risk` (z=+2.9 to +7.4) is a meaningful pattern. Isolated incidents can be noise; near-daily recurrence over a week is a potential fraud wave or a systematic scoring/labeling issue. Worth distinguishing between:
  - Real increase in fraud attempts
  - Model over-triggering due to feature distribution shifts (see below)
  - Batch reprocessing artifacts causing duplicate flags
- The spike timing (22h, 00h, 02h) is consistent with off-hours attack patterns or batch processing windows. Worth checking if these hours correlate with scheduled jobs.
- The **valleys** (z as low as -7.0) in `fast-analysis-queue` and `analysis-queue` alongside the spikes suggest queue backup and drain cycles — the system may be accumulating cases during low-processing periods and flushing them as spikes. This would explain the extreme amplitude without necessarily implying a real fraud spike.

**Key question:** Do the identity-fraud-high-risk spikes represent net-new decisions, or are they reprocessed/replayed cases?

### Big Mama Reports

**Makes sense and is consistent with Stadium Outputs.**

- Spikes cluster around 2026-03-18 to 2026-03-20, overlapping with the Stadium Output spike window. The alignment suggests a common driver.
- Z-scores (+4.2 to +5.5) are significant but lower than Stadium Outputs, which is expected if Big Mama Reports aggregate or filter Stadium-level outputs.
- The transient nature (not listed as "ongoing") is reassuring.

---

## Features Monitoring

### `customer__reported_income` — **Ongoing concern, partially recovered**

- P01 values of 0–2 (vs baseline P01=9.7) are extreme and indicate the bottom 1% of reported income is near zero. This is not a small drift.
- Some daily anomalies recovered, but P01 on Mar 21 (value=2) and P10 on Mar 22 (value=1000 vs baseline=1700) remain elevated. A P10 of 1000 vs 1700 means the bottom 10% of applicants are reporting significantly lower incomes.
- Possible explanations:
  - New customer acquisition channel targeting lower-income segments
  - Data quality degradation (zero-filling, missing income mapped to 0)
  - Seasonal/campaign-driven applicant pool shift
- Since `customer__reported_income` is a fraud signal, its lower tail shifting down could influence model scores. The reported stable predictions may deserve a closer look if this persists.

### `circulo__proportion_of_tipo_credito_tc` — **Ongoing, structural shift**

- Both P50 (median) and P10 are anomalous simultaneously (z=-8.4 and z=-5.0 respectively), indicating a broad distributional shift, not just outliers.
- The median credit-card proportion dropped from 0.4006 to 0.375 — a ~6% relative decline. This is a meaningful change in the applicant pool's credit mix.
- Possible explanations:
  - Change in the bureau data provider or query logic
  - Genuine shift in the credit mix of incoming applicants
  - Encoding or pipeline change in how `tipo_credito` categories are aggregated
- The simultaneous P10 and P50 shifts make a pipeline/computation issue more likely than a pure population shift. **Recommend verifying the feature computation logic hasn't changed.**

### `circulo_consulta_efectuadas__sum_importe_credito` — **Ongoing, tail concern**

- Only P99.9 is anomalous (doubled from ~2.3M to ~4.8M, z=+2.9). The bulk of the distribution appears normal.
- A z of +2.9 at the very extreme tail is notable but not alarming on its own. The "ongoing" status since Mar 18 means this isn't a one-off event.
- Could reflect a few extremely large credit inquiries entering the system — e.g., a new institutional customer segment or a data error on a handful of records.
- Worth checking whether the top-N records driving the P99.9 shift are legitimate applications.

### `circulo_cuentas__kurtosis_numero_pagos` — **Ambiguous, low priority**

- Baseline kurtosis ≈ 0 (near-normal distribution). The P50 spiked to 0.17 on Mar 20 (recovered) and is 0.12 on Mar 17 (ongoing).
- A shift from kurtosis 0 to 0.12–0.17 means the payment count distribution is becoming slightly more peaked, but this is a subtle change.
- The reporting of Mar 20 as "recovered" while Mar 17 is "ongoing" is worth clarifying — if Mar 20 has already recovered, the ongoing Mar 17 anomaly implies a persistent but mild elevation since mid-week.
- This signal is likely lower priority relative to the income and credit-card proportion shifts, but worth monitoring if it continues to drift.

### `emailage__first_seen_days` — **Ongoing, extreme tail**

- P99.9 jumped from ~6,748 days (~18.5 years) to 7,668 days (~21 years), z=+7.3, ongoing since Mar 20.
- A z of +7.3 at P99.9 is a strong signal. The top 0.1% of email ages have increased significantly.
- Since email age is a fraud risk factor (older emails generally = lower risk, newer emails = higher risk), an upward tail shift here alone does not increase fraud risk — however, it may indicate a new data source or cohort contributing very old email accounts.
- If this reflects a new legitimate customer segment (e.g., older demographics), it may be benign. If it correlates with specific fraud patterns, it needs attention.

### `is_zipcode_discrepant` — **Sustained, operationally important**

- Missing rate rose from baseline 12.42% (±8.16%) to a period mean of 16.88%, peaking at 24.01%, with a +8.66pp jump on Mar 22 — sustained.
- This is one of the more operationally impactful findings. `is_zipcode_discrepant` is presumably a fraud detection signal (address mismatch). Losing this feature for ~24% of cases (up from ~12%) means reduced fraud detection coverage.
- The baseline standard deviation of ±8.16% is notably high (66% of the mean), suggesting this feature already has inconsistent availability. This may indicate an upstream address verification dependency that is unreliable.
- **Recommend investigating the upstream data source** for ZIP code verification around Mar 22. A deployment, API quota issue, or data pipeline change is plausible.

### `device_frequency` — **Recovered, baseline concern**

- The transient +3.60% spike on Mar 20 recovered — this specific event is not a concern.
- However, the **baseline missing rate of 73.31% deserves attention independently**. If device frequency is missing for 73% of all cases at baseline, its utility as a feature is limited. This is worth reviewing in model documentation.

---

## Cross-Cutting Observations

1. **Temporal clustering (Mar 18–22):** The majority of anomalies onset or peak between Mar 18 and Mar 22. This is unlikely to be coincidental — there may be a common upstream cause (deployment, data pipeline change, external event, fraud wave). A deployment log review for this window is recommended.

2. **Internal consistency:** The co-occurrence of Stadium Output spikes (especially identity-fraud-high-risk tags) with feature distribution shifts (lower reported income, lower credit card proportion) is internally consistent — a shift in applicant population characteristics would plausibly drive both. This consistency increases confidence in the monitoring system's correctness.

3. **Stable calibrated predictions despite feature shifts:** The report notes prediction stability. This is reassuring but warrants scrutiny: if input features have shifted materially (income, credit mix), stable predictions could mean the model is robust, or it could mean the calibration layer is absorbing genuine score changes. It's worth checking the raw (uncalibrated) score distribution for the same period.

4. **Ongoing anomalies as of report date:** `customer__reported_income`, `circulo__proportion_of_tipo_credito_tc`, `circulo_consulta_efectuadas__sum_importe_credito`, `emailage__first_seen_days`, and `is_zipcode_discrepant` are all flagged as ongoing. These require active monitoring and probable root-cause investigation.

---

## Summary Priority

| Signal | Status | Priority |
|---|---|---|
| `is_zipcode_discrepant` missing rate | Sustained | High — loss of fraud signal coverage |
| Stadium Outputs identity-fraud-high-risk | Ongoing | High — possible fraud wave or model over-triggering |
| `customer__reported_income` P01/P10 | Partially ongoing | Medium-High — applicant pool shift |
| `circulo__proportion_of_tipo_credito_tc` | Ongoing | Medium-High — likely pipeline or population change |
| `emailage__first_seen_days` P99.9 | Ongoing | Medium — tail shift, direction is lower-risk |
| `circulo_consulta_efectuadas__sum_importe_credito` P99.9 | Ongoing | Medium — extreme tail only |
| Stadium Output volume spikes | Transient (mostly) | Medium — investigate queue dynamics |
| `circulo_cuentas__kurtosis_numero_pagos` | Mild, ongoing | Low |
| `device_frequency` missing rate | Recovered | Low — but baseline 73% is worth reviewing separately |
