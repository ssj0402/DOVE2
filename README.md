# DOVE2

Core snapshot of `dove_data_pipeline_v2` (DOVE HQ-VSR data filtering pipeline v2).

The archive `DOVE_data_pipeline_v2_core_20261223.tar.gz` contains:

- `src/`, `scripts/`, `tests/`, `pyproject.toml` — pipeline code
- `configs/` — experiment configurations, including the **final tuned config** `configs/paper_full_v1_r2055.yaml`
- `README.md`, `run_report_openvid1m_v1head_20260913_0334.md`, paper/supplementary reference files
- final selected clip lists:
  - `outputs/outputs_openvid1m_v1head_20260913_0334/w{0..3}.txt` (2,053 entries)
  - `outputs/outputs_openvid1m_r2055_20260916_0941/w{0..3}.txt` (998 entries)
  - small per-worker summaries (`archive_summary.json`, `stage_funnel.csv`, `score_statistics.csv`)

## Final tuned configuration (project result)

Final run uses `configs/paper_full_v1_r2055.yaml`:

- metadata: short side >= 720, frames >= 50
- scene: PySceneDetect AdaptiveDetector, threshold 3.0, min scene frames 50
- image quality: LAION Aesthetic V1 >= 6.5, CLIP-IQA >= 0.5 (10 frames, batch 5)
- video quality: FasterVQA >= 0.898663, DOVER >= 0.8
- motion: UniMatch GMFlow `scale2-regrefine6`, 16 pairs, flow max side 1024, threshold 1.0, vote ratio 0.10, padding 200, min motion area 0.005, required crop 960x480
- encoding: FFV1/yuv444p intermediate, libx264/yuv420p CRF 18 output

The final report `run_report_openvid1m_v1head_20260913_0334.md` records the
funnels and the r2055 recalibration (2,053 selected clips; target 2,055).

Raw videos, staging/work caches, model weights and intermediate outputs are not included.

SHA-256: see `DOVE_data_pipeline_v2_core_20261223.tar.gz.sha256`.
