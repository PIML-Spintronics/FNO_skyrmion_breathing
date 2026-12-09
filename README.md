# FNO-Based Surrogate for Skyrmion Breathing Dynamics Governed by the Landau–Lifshitz–Gilbert Equation

A Fourier Neural Operator (FNO) surrogate model for the Landau–Lifshitz–Gilbert
(LLG) dynamics of skyrmion breathing under an oscillating perpendicular
anisotropy field. The model is trained on micromagnetic (MuMax3) simulation
data across a sweep of drive frequencies and evaluated on unseen, held-out
frequencies.

This repository contains the code required to reproduce the results reported
in the accompanying paper. Methodological details, architectural rationale,
loss function formulation, and all scientific discussion are provided
therein; this README is limited to the repository's contents and instructions
for execution.

## Contents
- `FNO_for_LLG.ipynb` — training/evaluation notebook: data loading, FNO
  architecture, curriculum training (K=1 → K=10 → K=50 autoregressive
  rollout), and evaluation across held-out test frequencies.
- `LICENSE.md` — MIT license.
- `requirements.txt` — Python package dependencies.
- `data/` — geometric mask for skyrmion on substrate and Ku1 field tables
  (see **Data** below).

## Model
FNO2d, in_ch=9 (magnetization + anisotropy + their increments), out_ch=3,
modes=64, width=48, depth=4.

## Environment
See `requirements.txt` for exact package versions. Core dependencies: PyTorch,
NumPy, SciPy, Pillow, discretisedfield, Matplotlib.

## Notebook structure (run order)
The notebook is organized into numbered blocks ("Blk 1" ... "Blk 25"), meant
to be run top to bottom. Grouped by stage:

| Blks | Stage |
|---|---|
| 1–8 | Setup: imports, paths, mask/geometry loading, OVF data loading, ROI, PyTorch Dataset, normalization stats |
| 9–13 | Model definition: FNO architecture, loss functions, evaluation function |
| 14–18 | Phase-1 (single-step) training, loss curves, validation metrics, OVF export |
| 19–22 | K=10 autoregressive curriculum stage, short rollout export |
| 23–25 | K=50 autoregressive curriculum stage (final), full-length rollouts on held-out frequencies (including a third, extrapolated or outside training-range frequency) |

Each block's own header comment describes its specific purpose in detail.

## Data
`data/` includes the geometric mask for the skyrmion on substrate
(`mask.png`) and the Ku1 field tables used for training and evaluation. A representative 
sample of the micromagnetic simulation data (20 OVF frames) used to train and
evaluate the model in this work has been deposited on Zenodo:
https://doi.org/10.5281/zenodo.24298049. The complete dataset is available upon request.

## Citation
Cite as: arXiv:2612.12522 [cond-mat.mes-hall]
(or arXiv:2612.12522v1 [cond-mat.mes-hall] for this version)

https://arxiv.org/abs/2612.12522
https://doi.org/10.48550/arXiv.2612.12522

## License
MIT — see `LICENSE.md`.

## Contact
For queries or issues regarding running this code, contact:
sabyasachis@vcu.edu / saadi.buet@gmail.com
