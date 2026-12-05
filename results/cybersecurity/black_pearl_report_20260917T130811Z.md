# Black Pearl V3 – Controlled Validation Benchmark

**Version:** V3.5
**Run ID:** BPV3-CISA-2026-09-17-RUN007
**Generated (UTC):** 2026-09-17T13:08:11.168459+00:00

## Population

- Total records: **642**
- Positives (KEV): **271**
- Negatives (NVD-only): **371**

## Validation notice

Positive class = CVE in CISA KEV. Negative class = CVE present in NVD but not in KEV. This evaluates discrimination between KEV-listed and non-KEV vulnerabilities. It does NOT measure prediction of future exploitation.

## Methodology

Coherence is an internal deterministic prioritisation score. It is not CVSS, a calibrated exploit probability, a breach probability, or measured detection accuracy.

## Feature sets

### 9-key EF

1. `cvss_base_norm`
2. `attack_vector_norm`
3. `attack_complexity_norm`
4. `privileges_required_norm`
5. `user_interaction_norm`
6. `impact_norm`
7. `exploitability_norm`
8. `vendor_criticality`
9. `recency_norm`

### 10-key EF

1. `cvss_base_norm`
2. `attack_vector_norm`
3. `attack_complexity_norm`
4. `privileges_required_norm`
5. `user_interaction_norm`
6. `impact_norm`
7. `exploitability_norm`
8. `vendor_criticality`
9. `recency_norm`
10. `ransomware_flag`

## Validation results

| Method | AUC | AUC 95% CI | P@10 | P@50 | P@100 |
|---|---|---|---|---|---|
| Random | 0.4720 | [0.426, 0.518] | 0.1000 | 0.3800 | 0.3400 |
| CVSS-only | 0.8169 | [0.784, 0.847] | 1.0000 | 0.9000 | 0.9100 |
| EPSS-only | 0.9791 | [0.965, 0.990] | 1.0000 | 1.0000 | 1.0000 |
| 9_EF Coherence | 0.7664 | [0.727, 0.803] | 1.0000 | 1.0000 | 0.8600 |
| 10_EF Coherence | 0.7796 | [0.740, 0.816] | 1.0000 | 1.0000 | 0.9700 |

## Ablation: feature set × weights

| Config | Feature set | Weights | AUC | P@50 | P@100 |
|---|---|---|---|---|---|
| `9_EF_canonical` | 9_EF | 0.40/0.35/0.25 | 0.7664 | 1.0000 | 0.8600 |
| `9_EF_equal` | 9_EF | 0.33/0.33/0.33 | 0.7642 | 1.0000 | 0.9100 |
| `10_EF_canonical` | 10_EF | 0.40/0.35/0.25 | 0.7796 | 1.0000 | 0.9700 |
| `10_EF_equal` | 10_EF | 0.33/0.33/0.33 | 0.7797 | 1.0000 | 0.9800 |

## Limitations

- Positives (KEV) and negatives (NVD-only) may differ in publication windows.
- The 10-key EF includes `ransomware_flag`, which is only non-zero for KEV-listed ransomware CVEs. This creates target leakage in the KEV-vs-non-KEV task and is included as an ablation.
- Vendor criticality for non-KEV records defaults to 0.5.
- CVSS coverage from NVD may be incomplete for very recent CVEs.
- Sample size is limited in this run due to NVD rate limits.
- No operational telemetry, no endpoint events, no live IDS alerts.
- Results are preliminary and require independent replication.

## Next steps

1. Increase NVD coverage (API key or repeated cached runs).
2. Match positives and negatives to a common publication window.
3. Independent replication using the frozen KEV snapshot hash above.
4. Technical review by a cybersecurity practitioner and a statistician.
