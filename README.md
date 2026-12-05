# BlackPearl — Deterministic Structural Decision Intelligence

> Validation results and reproducibility evidence. The engine source code is proprietary and is not included in this repository.

## Key Results (Repository-Reported)

| Metric | Result | Scope |
| :--- | :--- | :--- |
| **RUN004 Precision@10 / @50** | **1.00 / 1.00** | 9_EF and 10_EF, within the reported KEV-vs-NVD sample; see leakage and sampling caveats below |
| **Non-KEV Spearman correlation** | **+0.5580** | 9_EF vs. EPSS on a separate reported 3,000-record population; CVSS was +0.3661 |
| **PEATH Structural AUC** | **1.0000** | 300 synthetic scenarios; declared chain structure defines ground truth |
| **PEATH Hard Structural AUC** | **0.9144** | 300 synthetic scenarios with length and severity confounds controlled |
| **RUN004 CVSS-only AUC** | **0.7626** | KEV-vs-NVD sample; EPSS-only AUC was 0.9825 |

These are results reported in the repository, not independently audited findings. They concern different datasets and tasks and should not be combined into a single performance comparison. RUN004's 10_EF includes a ransomware flag that risks target leakage; the RUN004 comparison does not measure future-exploitation prediction. PEATH uses synthetic scenarios and does not establish real-world exploit prediction. See the linked reports and reviews for full context.

## Reports & Verification

1. **RUN004 benchmark:** [report](results/cybersecurity/black_pearl_report_20261120T042752Z.md), [evidence JSON](results/cybersecurity/black_pearl_evidence_20261120T042752Z.json), and [review](results/cybersecurity/RUN004_REVIEW.md).
2. **Structural tests:** [PEATH validation](results/cybersecurity/PEATH_validation.md), [PEATH report](results/cybersecurity/PEATH_report.pdf), and [hard structural-path report](results/peath_hard_report_20261103T204349Z.md).
3. **Correlation methodology and scope:** [non-KEV validation](results/cybersecurity/NONKEV_validation.md) and [validation overview](docs/VALIDATION.md).
4. **Frozen reports and SHA-256 lists:** [RUN007](RUN007_report.pdf) / [RUN007 checksums](artifacts/sha256/RUN007.sha256) and [RUN008](RUN008_report.pdf) / [RUN008 checksums](artifacts/sha256/RUN008.sha256). Check each hash against the exact committed artifact; a checksum alone does not establish an independent rerun.
5. **Independent review:** [review request](docs/REVIEW_REQUEST.md) and [results index](results/cybersecurity/README.md).

## Limitations & Known Gaps

- Published metrics are repository-reported and have not undergone an independent audit or end-to-end rerun.
- PEATH results are based on synthetic scenarios; they do not establish real-world exploit prediction.
- RUN004 compares KEV-listed CVEs with NVD-only CVEs in a particular sample; publication windows and possible feature leakage limit interpretation. Its reported metrics are not a prediction of future exploitation.
- A separate ransomware association reports a small effect size (r=0.090); this does not establish causality.
- RUN004's population CSV and verified report/evidence/CSV SHA-256 values are outstanding.
- The engine implementation is proprietary and is not included, so source-level verification is not possible.

## License

See [LICENSE](LICENSE). Published materials are reserved for review and validation use; reuse requires permission from the rights holder.
