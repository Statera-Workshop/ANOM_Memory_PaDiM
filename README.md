# ANOM_Memory_PaDiM

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | fitted on the normal training data (no gradient training) |
| Data | Crop36: Fashion classes normal, letters anomalous |
| Verdict | **pass** - AUROC above 0.6 |
| Metric | AUROC = **0.9133** (reference: chance / trivial baseline = 0.5) |
| Compute | 0.001 GPU-h on one RTX 4090, seed 777 |


## Notes

PaDiM (Defard et al. 2021): layer1-3 embedding, random 100 dims, Gaussian per position, Mahalanobis; normal train 7433, test 6699 (4848 anomalies)

## Method and Workshop deviations

See the docstring at the top of `code/anom.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/anom.py --model padim
python - <<'EOF'
import json; print(json.load(open("runs/anom_padim/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
