# WSL_3D_PointMatch

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.segmentation` |
| Learning paradigm (method) | weakly_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object LiDAR scans, about 0.1 % of the points labelled |
| Verdict | **pass** - converged, above the weak-label-only reference |
| Metric | val point mIoU (4 classes) = **0.5334** (reference: chance / trivial baseline = 0.5001) |
| Training loss, first 10 % → last 10 % | 0.58754 → 0.06033 |
| Compute | 0.712 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

PointMatch (Wu et al. 2022): confident predictions of one view supervise the other view, votes shared inside super-points. Workshop: super-points are 1.6 x 1.6 x 1 m blocks; class IoU [0.968, 0.596, 0.304, 0.265], reference [0.963, 0.569, 0.258, 0.21]; 8000 steps, batch 8, 35147 labelled points; peak VRAM 6.4 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/wsl_scene.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/wsl_scene.py --model pointmatch
python - <<'EOF'
import json; print(json.load(open("runs/wsl4_pointmatch/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
