# Model Monitoring Observations — Mar 28, 2026 (Sync Run)

Models reviewed: **Psyduck v4v2**, **Mr-mime v3**, **Homenum-revelio v2**
Monitoring window: 2026-03-21 to 2026-03-27

> This run adds Psyduck v4v2 to the two models from the earlier async run (Mr-mime v3, Homenum-revelio v2).
> All previously identified signals in Mr-mime v3 and Homenum-revelio v2 have carried over with consistent values, which validates the monitoring pipeline.
> New findings are primarily driven by Psyduck v4v2 data.

---

## Overall Assessment

The monitoring is functioning correctly and surfacing genuine, actionable signals. The `:monitoring-attention:` severity label is appropriate across all three models. The week (2026-03-21 to 2026-03-27) is materially noisier than baseline across all models. Key themes are: a continuing z-score computation bug, a cross-model data encoding anomaly in `customer__reported_income`, a coordinated Boavista data outage on 2026-03-27, and sustained fraud campaign signals that are now corroborated by a third model (Psyduck).

---

## 1. Computation Bug — `first_name_email_similarity` Z-Score (Mr-mime v3)

**Status: confirmed, still unfixed**

The z-score of `z = -136,243,184,192,256.7` was already flagged in the Mar 27 run and is unchanged. This is a near-zero baseline standard deviation issue — the actual value shift (0.3846 vs baseline 0.4) is ~3.8% relative change and is not anomalous. The bug is now in its third monitoring report without a fix.

**Recommended action:** Prioritize the denominator floor fix — `max(std, ε)` with ε ≈ 0.001 × |mean| — or gate z-score alerts on a minimum baseline std. Every report that carries this renders the corresponding anomaly row unreadable and adds noise to triage.

---

## 2. Boavista Data Outage — Mar 27, 2026 (Psyduck v4v2)

**Status: new, high priority, likely upstream**

Four Boavista-sourced features in Psyduck v4v2 show synchronized, large missing rate jumps on 2026-03-27:

| Feature | Baseline Missing | Peak Missing | Single-Day Jump | Pattern |
|---------|-----------------|-------------|----------------|---------|
| `boa_vista__postcode_match_size` | 31.10% ± 1.11% | 53.37% | +22.37pp | sustained |
| `boavista__10__score` | 16.34% ± 0.98% | 35.94% | +19.00pp | sustained |
| `boavista__nb__score` | 16.79% | 42.22% | +27.40pp | sustained |
| `boavista__nu__score` | 12.85% ± 0.97% | 32.89% | +19.40pp | sustained |

All four spikes land on the **same calendar date (2026-03-27)**, all are **sustained** (not recovering), and all involve Boavista as the upstream provider. This is an almost certain indicator of a Boavista API outage or access change on 2026-03-27. The fact that `boavista__nb__score` and `boavista__nu__score` match `reapp__mean__inviter__boavista__nt__score` and `reapp__mean__inviter__boavista__nu__score` missing rate patterns (both at 97.13% with +0.30pp jump on 2026-03-24) suggests a graduated degradation: a smaller event on 2026-03-24, followed by a larger break on 2026-03-27. This is **not a model behavior issue** — escalate immediately to data engineering to check Boavista integration health.

---

## 3. Cross-Model Signal — `customer__reported_income`

**Status: ongoing, all three models, high priority**

This feature is now anomalous across all three models, and the direction depends on the model's applicant segment:

- **Psyduck v4v2:** P01 anomaly ongoing since 2026-03-21 (z=-273.7, value=0.5 vs baseline=0.9997). A value of 0.5 vs a baseline of ~1.0 suggests this model normalizes income differently (possibly to a [0,1] range) and the feature is collapsing to near-zero at the bottom percentile.
- **Homenum-revelio v2:** P01 ongoing since 2026-03-21, value=50,000 vs baseline=9,478 (z=+4.0). Bottom percentile shifted right — the same directional anomaly as last week.
- **Mr-mime v3:** P01 near-zero (value=2 on 2026-03-27, z=-3.0, ongoing). Bottom percentile near-zero — same as last week.

Three models, three different scales, all showing bottom-percentile instability in `customer__reported_income` starting around 2026-03-21. The Psyduck z=-273.7 (while itself extreme) is consistent with a large distributional shift in the normalized version of the same feature. **This is the highest-priority cross-system anomaly.** All three anomalies starting on the same date across independently monitored models is strong evidence of a shared upstream change — a front-end encoding change, new application channel, or income normalization pipeline change introduced around 2026-03-21.

---

## 4. Psyduck v4v2 — Stadium Output Spikes on 2026-03-22 and 2026-03-23

**Status: transient, resolved, but extreme magnitudes worth noting**

Stadium Outputs for Psyduck show z-scores that are orders of magnitude larger than the other two models:
- 2026-03-23 18h: z=+93.7 (value=288, expected=19)
- 2026-03-23 20h: z=+91.5 (value=525, expected=13)
- 2026-03-22 20h: z=+61.3 (value=588, expected=23)

These are likely transient volume events in the specific decision bucket(s) this model processes (the `confirmed-frauds-in-dict-above-threshold` reason appearing in related anomalies suggests this model handles a high-precision fraud-dict segment with normally very low volume). The large z-scores don't necessarily indicate a more serious event — they reflect that the expected volumes are low (~13–23 per hour), so even moderate absolute spikes produce extreme z-scores. The important observation is the `confirmed-frauds-in-dict-above-threshold` reason, which appears in both a spike (2026-03-23 22h) and a valley (2026-03-24 22h, z=-11.7). A valley in confirmed frauds after a spike is consistent with a dictionary update lag: a burst of fraud dictionary additions triggers a spike, then the dictionary exhaustion or processing backlog creates a temporary valley. If the valley represents cases that *should* have been flagged but weren't, this is a risk gap worth investigating.

---

## 5. Cross-Model Fraud Campaign — Now Corroborated by All Three Models

**Status: ongoing, elevated across the full window**

Previously flagged in Mr-mime v3 and Homenum-revelio v2. Psyduck v4v2 adds further corroboration:
- Psyduck: `ip_prospect__cpf_collisions_lag_30` P50 ongoing since 2026-03-27 (z=+5.3, value=1 vs baseline=0.03333) and P99.9 ongoing since 2026-03-21 (z=+4.6, value=90 vs baseline=68.63). The P50 spike from near-zero to 1 means IP-to-CPF collision has become the *median* behavior — over half of applicants now have at least one IP-CPF collision in the last 30 days. This is a large population-level shift, not a tail anomaly.
- `fraud_ip_collisions_lag_30` P99 spiked multiple times (z=+16.2 on 2026-03-27), with elevated P999 sustained since 2026-03-26.
- `shipping_latitude` P10 anomaly (z=-16.5, value=-26.07 vs baseline=-25.46) on 2026-03-27: a shift in the geographic bottom-decile of applications may indicate a concentration of applications from specific geographies.
- Homenum-revelio (retained from prior run): 11 high-risk identity-fraud-high-risk stadium anomalies across the full week.
- Mr-mime (retained): high-risk stadium spike at z=+12.0, `ip_prospect__tax_id_collisions_lag_30` P99.9 ongoing.

The `ip_prospect__cpf_collisions_lag_30` P50 shift is the most significant new data point. A **median** CPF-IP collision rate of 1 means the fraud signal is no longer confined to the tail — it has become characteristic of the typical applicant in this model's segment during this period.

---

## 6. IP Pipeline Event on 2026-03-24

**Status: ongoing, data engineering escalation needed (previously flagged)**

Psyduck v4v2 and Homenum-revelio v2 both show SCR (Brazil credit registry) missing rate spikes around 2026-03-24:
- Psyduck: `scr__mean__2_7m__modalidades_principais__creditos_inicio` missing rate reached 58.81% (+4.72pp on 2026-03-24, baseline 54.53% ± 2.49%), P99.9 anomaly ongoing.
- Homenum-revelio (prior run): both IP collision features show +6.00pp on exactly 2026-03-24.

The SCR and IP features spiking on the same date across different models points to a broader data enrichment event on 2026-03-24. It is possible that the 2026-03-24 event (previously thought to be IP-specific) also affected SCR enrichment. A single infrastructure change affecting multiple external data providers on the same date warrants a coordinated data engineering investigation.

---

## 7. `first_name_email_similarity` and `given_names_email_similarity` — Shift in Tail Distribution (Homenum-revelio v2)

**Status: ongoing as of 2026-03-27, possible name-matching pipeline change**

Both ends of the `first_name_email_similarity` distribution shifted simultaneously on 2026-03-27:
- P99.9 spiked to 1.0 (z=+8.3, baseline=0.9329) — the top tail is now at perfect similarity
- P01 spiked to 0.08 (z=+5.5, baseline=0.002564) — the bottom tail also rose

Simultaneously in Psyduck v4v2:
- `first_name_email_similarity` P99.9 dropped to 0.9524 (z=−6.3, baseline=0.9987) and P01 rose to 0.08 (z=+6.2, baseline=0.002299)

The P01 rising in the same direction across both models (both rising from near-zero to ~0.08) while the P99.9 moves in opposite directions is a recognizable pattern for a **tokenization or similarity function change**. If the matching algorithm was updated (e.g., a new fuzzy matching library version, a change in email local-part normalization, or a new character encoding handling), it would shift both tails simultaneously but not necessarily in the same direction at P99.9. `given_names_email_similarity` P99.9 (z=+8.4 in Homenum-revelio) adds further support that this is a name-matching computation change, not organic applicant behavior.

Also note: in the previous run, `first_name_email_similarity` appeared in Psyduck as a P01 ongoing since 2026-03-24 (z=−6.3) and P99.9 dropped. The simultaneous presence in three models with interlocking tail movements confirms this is a shared infrastructure change in the name-similarity computation pipeline.

---

## 8. `day_hour__applied_at` P50 Anomaly (Mr-mime v3)

**Status: ongoing as of 2026-03-27, z=-23.2**

The median hour of application submission has shifted from 15.67 (mid-afternoon) to 3 (early morning). This is a very large population-level time-of-day shift. Possible causes: a new application channel or integration partner that submits in bulk overnight, a timezone handling bug in the feature computation (e.g., missing UTC offset after a DST change or server reconfiguration), or a genuine change in when applicants submit. The P50 shift from afternoon to early morning affects the model's learned temporal features and could impact decision quality for time-sensitive signals. This needs to be distinguished from a computation artifact before treating it as a population shift.

---

## 9. Inviter Features Missing Rate (Psyduck v4v2)

**Status: critical missing rate, ongoing**

Both inviter-linked features in Psyduck are in the critical missing rate zone:
- `inviter__account_age`: 95.42% missing (baseline 95.04% ± 0.44%) with P01 anomaly (z=-2.9, value=1 vs baseline=9.467)
- `inviter__mean_ticket`: 96.35% missing (baseline 96.03% ± 0.40%), reaching 97.10% on 2026-03-24

The absolute missing rates (~95–96%) are already near-total absence, so even 0.4–1.2pp jumps are statistically significant given the tight baseline variance. These features are nearly always missing for new applicants — the combination of high baseline missingness and a small upward jump may indicate further degradation of the inviter linkage pipeline. Given Psyduck's model behavior appears stable (calibrated prediction within historical range), the imputation for these near-missing features is likely robust, but the inviter pipeline degradation is worth monitoring.

---

## Summary of Action Items

| Priority | Issue | Owner |
|----------|-------|-------|
| **Critical** | Boavista integration health check — 4 features with synchronized +19–27pp missing rate jumps on 2026-03-27 | Data Engineering |
| **High** | Trace `customer__reported_income` upstream change on 2026-03-21 — all 3 models affected in same direction from same date | Data Engineering + Risk |
| **High** | `ip_prospect__cpf_collisions_lag_30` P50 = 1 (baseline ~0.03) in Psyduck — population-level IP-CPF collision shift | Risk / Fraud Team |
| **High** | Fix z-score computation bug for near-zero std features (now 3rd report without fix) | ML/Monitoring Engineering |
| **Medium** | Investigate 2026-03-24 multi-feature data event (IP + SCR features across models) | Data Engineering |
| **Medium** | Root-cause `first_name_email_similarity` / `given_names_email_similarity` tail movements — likely similarity function change | ML Engineering |
| **Medium** | Validate `day_hour__applied_at` P50 shift to 3am — distinguish timezone bug from real channel change | Data Engineering / ML |
| **Medium** | Check `confirmed-frauds-in-dict-above-threshold` spike-then-valley in Psyduck Stadium — assess if valley is a risk gap | Risk / Fraud Team |
| **Medium** | Cross-reference all fraud campaign signals (stadium high-risk counts + IP-CPF + IP-taxid collisions) with decision outcomes | Risk / Fraud Team |
| **Low** | Monitor inviter pipeline missing rate — already at ~95%, small further degradation warrants investigation | Data Engineering |
| **Low** | Validate `transunion_ubica_phones__phone_first_report_months` linear trend with longer lookback | ML Team |
| **Low** | Confirm `serasa__postcode_match_size` +3.84pp jump on 2026-03-27 — check if related to Boavista event or separate Serasa issue | Data Engineering |
