# Experiments — Regularization by Change Budget

This repository contains the experimental notebooks associated with the preprint:

**Regularization by Change Budget: Controlling Model Adaptation via Constrained Optimization**  
Preprint (Zenodo): https://doi.org/10.5281/zenodo.18166848
Temporal: https://lnkd.in/eUgaxXKE

The experiments are designed to **validate qualitative and structural properties** of the proposed method rather than to benchmark state-of-the-art performance.

---

## Overview

The core idea explored in these experiments is to control model adaptation by explicitly constraining the **parameter drift** with respect to a reference model, using a change budget ε.

Each notebook studies a different regime of the base model in order to analyze how the budget ε regulates the trade-off between:

- **Adaptation to a target domain**
- **Stability in a source domain**

The results are analyzed using **Pareto frontiers**, drift measurements, and loss evolution.

---

## Experiments

### Experiment 2 — Budget Compliance
- Verifies that the final parameter drift respects the imposed budget ε.
- Shows when the constraint is active and when it becomes non-binding.

### Experiment 3 — Overfitted Base Model
- Studies adaptation starting from an overfitted source model.
- Demonstrates steep Pareto trade-offs and high sensitivity to drift.
- Highlights the need for explicit control of adaptation.

### Experiment 4 — Underfitting Regime
- Analyzes behavior when the base model has limited capacity.
- Shows conservative adaptation and reduced sensitivity to ε.

### Experiment 5 — Noisy Training Conditions
- Introduces noise during training to assess robustness.
- Confirms that the change budget limits unnecessary parameter drift.

---

## How to Use

- Each experiment is provided as a standalone Jupyter notebook.
- Notebooks can be executed independently.
- No specific hardware requirements are assumed.
- Results may vary slightly due to random initialization.

Recommended environment:
- Python 3.9+
- NumPy, PyTorch (or equivalent), Matplotlib

---

## Notes

- These experiments are **illustrative and diagnostic**, not competitive benchmarks.
- The goal is to reveal **structural properties** of the optimization process.
- The notebooks correspond to the **first public version (v1.0)** of the experiments.

---

## Citation

If you use these experiments or the associated ideas, please cite the preprint:


