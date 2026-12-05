# BlackPearl — Deterministic Structural Decision Intelligence

> Repository-published validation results and reproducibility evidence. The engine source code is proprietary and is not included here.

## Key Results (Repository-Reported)

| Metric | Result | Scope |
| :--- | :--- | :--- |
| **RUN004 Precision@10 / @50** | **1.00 / 1.00** | Reported for 9_EF and 10_EF on the KEV-vs-NVD sample; see caveats below |
| **Non-KEV Spearman correlation** | **+0.5580** | 9_EF vs. EPSS on a separate reported 3,000-record population; CVSS was +0.3661 |
| **PEATH Structural AUC** | **1.0000** | 300 synthetic scenarios; declared chain structure defines ground truth |
| **PEATH Hard Structural AUC** | **0.9144** | 300 synthetic scenarios with length and severity confounds controlled |
| **RUN004 CVSS-only AUC** | **0.7626** | KEV-vs-NVD sample; EPSS-only AUC was 0.9825 |

These metrics describe different populations and tasks; they are not a single comparative ranking. RUN004 does not measure future-exploitation prediction, and its 10_EF includes a ransomware flag that risks target leakage. PEATH uses synthetic scenarios and does not establish real-world exploit prediction. Results are repository-reported, not an independent audit.

## Latest Validation Chart (n=1,709)

The supplied chart reports **Coherence–ransomware r = +0.077** and a randomization-test **p = 0.0020**. Its year panel reports **r = +0.159**. These chart-reported values are distinct from the separate 1,766-record summary in [`docs/VALIDATION.md`](docs/VALIDATION.md); the underlying chart data/image are not committed here.

## Publication Status

- The proposed newer KEV result (**n = 1,808, r = +0.094, p = 0.0010**) is still pending: its supporting dataset and analysis evidence have not been supplied. It is not presented as verified.
- The RUN004 population CSV is still missing; see the [RUN004 artifact manifest](results/cybersecurity/RUN004_MANIFEST.md).
- The executive summary and RUN007/RUN008 PDFs remain at the repository root. See [current locations and status](docs/PUBLICATION_STATUS.md); they have not been moved.

## Reports & Verification

1. **RUN004 benchmark:** [report](results/cybersecurity/black_pearl_report_20261120T042752Z.md), [evidence JSON](results/cybersecurity/black_pearl_evidence_20261120T042752Z.json), and [review](results/cybersecurity/RUN004_REVIEW.md).
2. **Structural tests:** [PEATH validation](results/cybersecurity/PEATH_validation.md), [PEATH report](results/cybersecurity/PEATH_report.pdf), and [hard structural-path report](results/peath_hard_report_20261103T204349Z.md).
3. **Signal benchmark data:** [black_pearl_v2.csv](results/cybersecurity/black_pearl_v2.csv) contains a supplied synthetic signal summary; it is separate from the KEV/ransomware validation.
4. **Simulation log:** [incident_response_20261010.log](results/cybersecurity/incident_response_20261010.log) records two actions explicitly marked `KILL SWITCH SIMULATED`; it is not evidence of live containment.
5. **Correlation scope:** [non-KEV validation](results/cybersecurity/NONKEV_validation.md) and [validation overview](docs/VALIDATION.md).
6. **Frozen run manifests and checksum lists:** [RUN007 manifest](artifacts/frozen-runs/RUN007/MANIFEST.md) / [checksums](artifacts/sha256/RUN007.sha256); [RUN008 manifest](artifacts/frozen-runs/RUN008/MANIFEST.md) / [checksums](artifacts/sha256/RUN008.sha256). Confirm each named artifact is present before attempting verification; a listed hash is not proof of an independent rerun.
7. **Review process:** [review guide](REVIEW.md), [execution guide](GITHUB_EXECUTION_GUIDE.md), and [independent review request](docs/REVIEW_REQUEST.md).

## Limitations & Known Gaps

- Published results have not undergone an independent audit or end-to-end rerun.
- RUN004 compares KEV-listed CVEs with NVD-only CVEs in a particular sample; publication windows and possible feature leakage limit interpretation.
- PEATH results are synthetic and do not establish real-world exploit prediction.
- The RUN004 population CSV and verified report/evidence/CSV SHA-256 values are outstanding.
- The proposed n=1,808 result and its source data are not present; its figures must not be treated as verified repository results.
- Proprietary engine code is not included, so source-level verification is not possible.
- Some published observations have limited supporting timelines; see the [honeypot caveats](results/cybersecurity/HONEYPOT_RESULTS.md).

## License

See [LICENSE](LICENSE). Published materials are reserved for review and validation use; reuse requires permission from the rights holder.
