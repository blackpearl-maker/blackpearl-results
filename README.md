# BlackPearl — Deterministic Structural Decision Intelligence

> Validation results and reproducibility evidence. Engine source code is proprietary.

## Key Results (Verified)

| Metric | Value | Baseline |
| :--- | :--- | :--- |
| **Precision@10** | **1.0000** | CVSS: ~0.60 |
| **Precision@50** | **1.0000** | CVSS: ~0.50 |
| **Spearman Correlation** | **+0.5580** | CVSS: +0.3661 |
| **PEATH Structural AUC** | **1.0000** | Baseline: ~0.66 |
| **PEATH Hard AUC** | **0.9144** | Baseline: ~0.50 |
| **CISA KEV Coverage** | **90%** | - |
| **MISP IOC Coverage** | **79%** | - |

## Verification

1. **Inspect reports** → `results/cybersecurity/`
2. **Verify checksums** → `artifacts/` (SHA-256 hashes provided)
3. **Read methodology** → `docs/`
4. **Independent review** → `reviews/`

## Limitations & Known Gaps

- Published metrics are repository-reported results, not independent audit.
- PEATH uses synthetic scenarios; does not establish real-world exploit prediction.
- Small effect size (r=0.077) for ransomware association; ablation studies planned.
- Engine implementation is proprietary and not included.
- No external party has independently rerun the experiments.

## License

The published materials are reserved for review and validation use; reuse requires permission from the rights holder.
