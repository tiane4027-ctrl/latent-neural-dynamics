# Latent Neural Dynamics — a self-directed methods project

Reproducing and building population **state-space / latent-dynamics** analyses of neural
recordings from scratch, working toward dynamical-systems models of neural population activity.

## Project at a glance

```mermaid
flowchart LR
    D["Neuropixels spikes<br/>Steinmetz 2019"]
    M1["M1 · PCA<br/>neural state-space trajectories<br/>✓ done"]
    M2["M2 · Kalman + EM<br/>fitting engine, from scratch<br/>✓ done"]
    M3["M3 · GPFA + LDS<br/>latent dynamics on real data<br/>▫ planned"]
    M4["M4 · condition-dependent dynamics<br/>CLDS-style<br/>▫ planned"]
    G["state-space models of<br/>neural population dynamics"]
    D --> M1 --> M3 --> M4 --> G
    M2 --> M3
    classDef done fill:#0b8b98,stroke:#075c66,color:#ffffff;
    classDef todo fill:#eef1f8,stroke:#9aa2b1,color:#222222,stroke-dasharray:4 3;
    class M1,M2 done;
    class M3,M4 todo;
```

**Read it left to right:** first describe the *geometry* of population activity (PCA — M1); build the
*machinery* to fit its *dynamics* from scratch (Kalman + EM — M2); fit real latent dynamics on data
(GPFA + LDS — M3); then test whether those dynamics change with what the animal sees or chooses (M4).

![VISp population trajectories](figure_visp_trajectories.png)

*Population activity of 178 primary-visual-cortex (VISp) neurons during a visual-contrast
discrimination task, projected onto its principal components. Left: the neural state in the
PC1–PC2 plane, one trajectory per stimulus condition (○ trial start, ◇ stimulus onset).
Right: PC1 aligned to stimulus onset. Data: Steinmetz et al. (2019).*

---

## Milestone 1 — PCA population trajectories  →  [`milestone1_visp_pca.ipynb`](milestone1_visp_pca.ipynb)

**Question.** When a mouse discriminates visual contrast, does the *low-dimensional* activity of a
VISp population trace systematically different trajectories depending on which side the stimulus is on?

**Approach.** Build the neurons × trials × time spike tensor for VISp → condition-average →
soft-normalize → PCA → visualize the population trajectory through neural state space.

**Result.** At stimulus onset the condition-averaged trajectories separate from a shared baseline,
with the largest excursion for left-side stimuli (consistent with contralateral drive); the first two
principal components capture ~43% of the trial-averaged variance, i.e. the stimulus-evoked response is
genuinely low-dimensional. PCA describes the *geometry* but not the *dynamics* — which is what the later
milestones model explicitly.

## Roadmap

- [x] **M1** — PCA neural state-space trajectories (VISp, Steinmetz 2019) — *this notebook*
- [x] **M2** — Kalman filter + RTS smoother + EM for a linear dynamical system, implemented from scratch,
  verified by parameter recovery on simulated data (recovers the true transition matrix and its eigenvalues)
- [ ] **M3** — Gaussian-Process Factor Analysis + a linear dynamical system fit to real VISp activity
- [ ] **M4** — condition-dependent dynamics: do the latent dynamics change with an observed covariate
  (stimulus / choice)? — the premise behind recent conditionally-linear state-space models

## Repository structure

```text
latent-neural-dynamics/
├── milestone1_visp_pca.ipynb      # M1 · PCA population trajectories (runs top-to-bottom)
├── figure_visp_trajectories.png   # M1 result figure
├── requirements.txt               # numpy · scipy · scikit-learn · matplotlib
└── README.md                      # this file — project blueprint, roadmap, methods
```

## About

A self-directed project by **Abdullah (Tian)**, undergraduate research assistant, building Python and
state-space–modeling skills toward computational / systems neuroscience. Coming from a MATLAB background,
I implemented every method from scratch and hand-verified it — including a by-hand PCA on a small example
and a from-scratch Kalman filter + EM whose fitted parameters recover known ground truth — to build a
working (not black-box) understanding before using library tools.

## Data & reproducibility

- **Data:** Steinmetz, N.A., Zatka-Haas, P., Carandini, M. & Harris, K.D. (2019). *Distributed coding of
  choice, action and engagement across the mouse brain.* **Nature** 576, 266–273. Neuropixels recordings
  during a two-alternative visual-contrast discrimination task; arrays repackaged by Neuromatch Academy
  (OSF `agvxh`), session 0.
- **Run:** `pip install -r requirements.txt`, then run the notebook top-to-bottom from a clean kernel
  (the first cell downloads the dataset). Python 3.12; NumPy / SciPy / scikit-learn / Matplotlib.
