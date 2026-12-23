# DOVE2

Core snapshot of `dove_data_pipeline_v2` (DOVE HQ-VSR data filtering pipeline v2).

The archive `DOVE_data_pipeline_v2_core_20261223.tar.gz` contains:

- `src/`, `scripts/`, `tests/`, `pyproject.toml` — pipeline code
- `configs/` — experiment configurations
- `README.md`, `run_report_openvid1m_v1head_20260913_0334.md`, paper/supplementary reference files
- final selected clip lists:
  - `outputs/outputs_openvid1m_v1head_20260913_0334/w{0..3}.txt` (2,053 entries)
  - `outputs/outputs_openvid1m_r2055_20260916_0941/w{0..3}.txt` (998 entries)
  - small per-worker summaries (`archive_summary.json`, `stage_funnel.csv`, `score_statistics.csv`)

Raw videos, staging/work caches, model weights and intermediate outputs are not included.

SHA-256: see `DOVE_data_pipeline_v2_core_20261223.tar.gz.sha256`.
