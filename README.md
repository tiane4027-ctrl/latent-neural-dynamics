# Latent Neural Dynamics — a self-directed methods project

Reproducing and building population **state-space / latent-dynamics** analyses of neural
recordings from scratch, working toward dynamical-systems models of neural population activity.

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
