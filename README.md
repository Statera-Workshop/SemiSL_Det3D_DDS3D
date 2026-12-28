# SemiSL_Det3D_DDS3D

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.detection` |
| Learning paradigm (method) | semi_supervised |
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
| Data | KITTI object LiDAR scans, 10 % labelled |
| Verdict | **pass** - converged, above the 10 % supervised reference |
| Metric | val mAP (3 classes, centre distance < 1 m) = **0.6383** (reference: chance / trivial baseline = 0.6277) |
| Training loss, first 10 % → last 10 % | 2.49294 → 0.5502 |
| Compute | 0.16 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

DDS3D (Li et al. 2023): dense pseudo labels, the whole teacher heatmap supervises the student without suppression, with a threshold that rises during training; class AP [0.878, 0.575, 0.462], reference [0.845, 0.55, 0.487]; 300 labelled / 2700 unlabelled scans, 12000 steps, 375859 pseudo boxes; peak VRAM 2.4 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/semidet3d.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/semidet3d.py --model dds3d
python - <<'EOF'
import json; print(json.load(open("runs/semi3d_dds3d/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
