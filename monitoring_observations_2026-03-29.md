# Model Monitoring Observations — Mar 29, 2026

**Trigger:** `[Model Monitoring Mar 28, 2026]`
**Models reviewed:** Psyduck v4v2, Mr-mime v3, Homenum-revelio v2
**Monitoring window:** 2026-03-21 to 2026-03-27

> This review synthesises the Mar 28 monitoring data. Multiple prior agent runs on Mar 27–28 independently reached consistent conclusions, which strengthens confidence in the signals described here. Cross-model corroboration is noted throughout.

---

## Overall Assessment

The monitoring **makes sense** and is surfacing real, actionable signals. Calibrated predictions remain stable across all three models — the models themselves are not drifting. The anomalies are input-feature anomalies with identifiable upstream causes. The week of 2026-03-21 to 2026-03-27 is clearly above-baseline noise levels, driven by three distinct overlapping events:

1. A **sustained cross-model fraud campaign** (Mar 22–25, now corroborated by all three models independently)
2. A **Boavista data outage starting Mar 27** (affecting Psyduck v4v2 with synchronized missing rate jumps)
3. A **name-similarity pipeline change around Mar 24–27** (simultaneous tail movements across all three models)

There is also one **known unfixed monitoring code bug** (z-score overflow) that is now appearing in its fourth consecutive report.

---

## Confirmed Issues — Requiring Action

### 1. Boavista Data Outage (Psyduck v4v2) — Mar 27 — P0

Four Boavista-sourced features spiked simultaneously on 2026-03-27 and have not recovered:

| Feature | Baseline Missing | Peak Missing | Jump |
|---|---|---|---|
| `boa_vista__postcode_match_size` | 31.10% | 53.37% | +22.37pp |
| `boavista__nb__score` | 16.79% | 42.22% | +25.43pp |
| `boavista__nu__score` | 12.85% | 32.89% | +20.04pp |
| `boavista__10__score` | 16.34% | 35.94% | +19.60pp |

The synchronized same-day onset across four separate Boavista features rules out organic drift. A smaller Boavista-adjacent event also appears on 2026-03-24 (`reapp__mean__inviter__boavista__*` features at 97.13% missing). The pattern suggests a graduated degradation: partial disruption on Mar 24, full outage on Mar 27. The `serasa__postcode_match_size` feature also jumped +3.84pp on 2026-03-27, possibly a related or separate Serasa issue worth confirming.

**Action required:** Data Engineering to verify Boavista API/ingestion health since Mar 27.

---

### 2. Z-Score Overflow Bug — `first_name_email_similarity` (Mr-mime v3) — P0 Fix

The z-score of `−136,243,184,192,256.7` for a 3.8% relative feature shift (P50: 0.3846 vs baseline 0.4) is a numerical artifact of near-zero baseline standard deviation. The `customer__reported_income` P01 in Psyduck shows a z-score of `−273.7` — another value that is impossible under Gaussian assumptions and likely has the same root cause.

This bug has appeared in **four consecutive monitoring reports** (Mar 20–Mar 28) without a fix. Each report that carries this row adds triage noise and can obscure real anomalies.

**Action required:** ML/Monitoring Engineering to apply a denominator floor: `max(std, ε)` with ε ≈ 0.001 × |mean|` before z-score computation, or gate z-score alerts on a minimum baseline std.

---

### 3. Cross-Model Fraud Campaign — Mar 22–25 — P1

All three models independently flag coordinated identity-fraud-high-risk anomalies in the same 4-day window:

- **Psyduck:** stadium spikes z=+93.7 (288 vs expected 19) on Mar 23 18h; z=+91.5 (525 vs expected 13) on Mar 23 20h; `confirmed-frauds-in-dict-above-threshold` spike (Mar 23 22h) followed immediately by a valley (Mar 24 22h, z=−11.7)
- **Mr-mime:** high-risk queue spike Mar 25 02h (z=+12.0, value=82 vs expected 51); 76 total stadium anomalies across the week
- **Homenum-revelio:** 11 high-risk identity-fraud-high-risk stadium anomalies across the week; Mar 24 08h spike at z=+12.6 (250 vs expected 17)

The `confirmed-frauds-in-dict-above-threshold` spike-then-valley in Psyduck is worth specific attention: a burst of fraud dictionary additions creates a spike, then a processing backlog or dictionary exhaustion creates a subsequent valley. If the valley window represents cases that should have been blocked but were not, there is a potential risk gap on Mar 24.

**Action required:** Risk/Fraud Team to cross-reference the Mar 22–25 high-risk stadium counts with decision outcomes. Confirm whether the Psyduck Mar 24 22h valley represents a real gap in fraud coverage.

---

### 4. `ip_prospect__cpf_collisions_lag_30` — Population-Level Shift (Psyduck) — P1

- P50: 1 vs baseline 0.033 (z=+5.3) — ongoing since Mar 27
- P99.9: 90 vs baseline 68.63 (z=+4.6) — ongoing since Mar 21

The P50 shift from near-zero to 1 means that IP-to-CPF collision in the last 30 days has become characteristic of the **typical applicant**, not a tail anomaly. Over half of applicants in Psyduck's segment now arrive from an IP associated with at least one other CPF in the past 30 days. This is an independent fraud signal corroborating the stadium anomalies above, and is large enough to affect model inputs materially.

**Action required:** Risk/Fraud Team to assess whether this population-level shift warrants a policy or threshold update.

---

### 5. `customer__reported_income` — Cross-Model Bottom-Percentile Instability — P1

All three models show P01 anomalies in `customer__reported_income` starting from the **same date (2026-03-21)**:

- **Psyduck:** P01 = 0.5 vs baseline ~1.0 (z=−273.7) — normalized representation, collapsing to near-zero
- **Mr-mime:** P01 = 2 vs baseline ~9 (z=−3.0) — raw values near-zero
- **Homenum-revelio:** P01 = 50,000 vs baseline 9,478 (z=+4.0) — rising floor (opposite direction)

Three models, three different scales, all showing bottom-percentile instability from the same date. The directional divergence (Homenum-revelio's income floor rising while Mr-mime and Psyduck's floor falls) is consistent with segment mix changes: different applicant populations served by each model responding differently to the same upstream encoding or channel change introduced around Mar 21.

**Action required:** Data Engineering + Risk to trace the income feature's upstream computation or collection change introduced on or before 2026-03-21.

---

## Ongoing Signals — Worth Tracking

### 6. `first_name_email_similarity` and `given_names_email_similarity` — Pipeline Change — P1

Both tails of `first_name_email_similarity` shifted simultaneously on Mar 27 across all three models, but not in a consistent direction:

- **Homenum-revelio:** P99.9 → 1.0 (+z), P01 → 0.08 (+z) — both tails widened
- **Psyduck:** P99.9 → 0.9524 (−z), P01 → 0.08 (+z) — top tail contracted, bottom tail rose
- **Mr-mime:** P50 shifted (z-score is the broken overflow value, see issue #2)

The P01 rising toward 0.08 in the same direction across both Homenum-revelio and Psyduck while P99.9 moves differently is a recognizable pattern for a similarity function update (e.g., new fuzzy matching library, email normalization change, encoding change). `given_names_email_similarity` P99.9 spiking simultaneously in Homenum-revelio confirms this is a shared infrastructure change, not organic behavior.

**Action required:** ML Engineering to check whether the name-similarity computation library or input normalization was updated around Mar 24–27.

---

### 7. `day_hour__applied_at` P50 Shift to 3 AM (Mr-mime v3) — P2

P50 of application hour shifted from 15.67 (mid-afternoon) to 3 (z=−23.2), ongoing as of Mar 27. This is a large population-level time-of-day shift. Three candidate causes: (a) a new bulk-submission integration partner operating on an overnight schedule, (b) a UTC/timezone computation bug (e.g., DST change or server timezone reconfiguration), or (c) genuine behavioral shift consistent with automated submissions. The temporal correlation with the fraud campaign (Mar 22–25) makes the bot-driven hypothesis plausible.

**Action required:** Data Engineering to distinguish timezone artifact from real channel change before this affects model decision quality.

---

### 8. IP + SCR Data Event on 2026-03-24 — P2

Both models show multi-feature missing rate jumps on the same date, involving different data providers:

- **Homenum-revelio:** `prospect_ip_address__tax_id_ip_collision_15_days_censored` and `_90_days_censored` both +6.00pp on Mar 24
- **Psyduck:** `scr__mean__2_7m__modalidades_principais__creditos_inicio` missing rate peaked +4.72pp on Mar 24; `reapp__mean__inviter__boavista__*` also showed early degradation

IP collision and SCR features from different providers spiking on the same date suggests a shared enrichment infrastructure event (network outage, latency spike, or deployment) on Mar 24 rather than individual provider issues. This event appears to precede the larger Boavista outage on Mar 27.

**Action required:** Data Engineering to correlate deployment logs from Mar 24 with the affected enrichment providers.

---

### 9. Circulo Credit Mix Drift — Mr-mime v3 — P2

`circulo__proportion_of_tipo_credito_tc` (credit card proportion):
- P50: 0.3636 vs baseline 0.3997 (z=−6.5, ongoing since ~Mar 20)
- P10: 0.09091 vs baseline 0.1323 (z=−5.2, ongoing)

This has been consistently anomalous across multiple weeks. The sustained multi-percentile gradual drift is more consistent with a real applicant population shift (fewer credit card holders applying) than a pipeline artifact, but the duration (~1 week+ as of Mar 28) now warrants explicit confirmation with the Circulo data team.

---

### 10. Transunion Phone Age Linear Trend — Homenum-revelio v2 — P3

`transunion_ubica_phones__phone_first_report_months` P10 shows a perfectly linear upward trend with R²=1.00. Perfect linearity over many weeks in an organic feature is unusual and is more consistent with an accumulating date offset in a pipeline (e.g., a "days since epoch" field computed against a fixed reference date that drifts) than genuine applicant behavior. If real, this signal (applicants' phone numbers at the low end progressively getting newer) is a known fraud precursor (fresh SIM cards).

**Action required (low):** ML Team to validate with a longer lookback and check whether the Transunion pipeline uses an anchored date.

---

### 11. Inviter Pipeline Degradation — Psyduck v4v2 — P3

`inviter__account_age` (95.42% missing) and `inviter__mean_ticket` (96.35% missing, reaching 97.10% on Mar 24) are already near-total absence. The tight baseline variance (~0.4pp) means even small jumps are statistically flagged. The model appears to handle imputation correctly (calibration is stable), but the Mar 24 step-up in inviter missing rate is consistent with the broader data event on that date.

---

## Summary Table

| Priority | Issue | Model(s) | Status | Owner |
|---|---|---|---|---|
| **P0** | Boavista outage — 4 features +19–27pp missing rate (Mar 27) | Psyduck | Sustained, not recovered | Data Engineering |
| **P0** | Z-score overflow bug (4th consecutive report) | Mr-mime, Psyduck | Unfixed | ML/Monitoring Engineering |
| **P1** | Cross-model fraud campaign, Mar 22–25 | All three | Mostly recovered; valley gap TBD | Risk / Fraud Team |
| **P1** | `ip_prospect__cpf_collisions_lag_30` P50=1 (baseline ~0.03) | Psyduck | Ongoing | Risk / Fraud Team |
| **P1** | `customer__reported_income` P01 — all 3 models since Mar 21 | All three | Ongoing | Data Engineering + Risk |
| **P1** | `first_name_email_similarity` tail movements — pipeline change | All three | Ongoing since Mar 24–27 | ML Engineering |
| **P2** | `day_hour__applied_at` P50 shift to 3am | Mr-mime | Ongoing since Mar 27 | Data Engineering / ML |
| **P2** | Mar 24 data event — IP + SCR features across models | Psyduck, Homenum-rev. | Ongoing | Data Engineering |
| **P2** | Circulo credit mix drift | Mr-mime | Ongoing since ~Mar 20 | Risk + Circulo team |
| **P3** | Transunion phone age linear trend (possible date offset) | Homenum-revelio | Ongoing | ML Team |
| **P3** | Inviter pipeline missing rate — step-up on Mar 24 | Psyduck | Ongoing | Data Engineering |
| **OK** | Calibrated predictions | All three | Stable, within range | — |
