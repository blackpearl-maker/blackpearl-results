# Non-KEV Validation — Frozen Artifacts

**Status: PARTIAL.** The two evidence JSON files and two matching reports were supplied and are published here as separate timestamps for the same reported run ID. Their reported Spearman results are +0.6325 (Coherence vs EPSS) and +0.3876 (CVSS vs EPSS) on 3,000 records. The reports state this is a correlation/self-consistency study without ground-truth labels, not a classification task.

The manifest supplied with the package also names two `nonkev_scores_*.csv` files and provides claimed SHA-256 values, but their contents were not included in the materials available for this commit. Those CSV files are therefore **not committed**, and their hashes have not been independently checked here. The supplied manifest lists equal hashes for both score files; this is recorded as a claim, not verified evidence.

`NONKEV_HASHES.sha256` includes only the four JSON/Markdown files actually present in this directory. Run `sha256sum -c NONKEV_HASHES.sha256` from this directory to check those files' bytes. This does not independently validate the metrics or rerun the analysis.
