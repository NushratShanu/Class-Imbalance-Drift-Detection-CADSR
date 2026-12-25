# Class-Aware Drift Detection and Selective Recovery (CADSR)

Research repository for **Class-Aware Drift Detection and Selective Recovery for Multiclass Imbalanced Data Streams**.

## Research question

When concept drift affects only one class in an imbalanced data stream, can class-wise recall monitoring with an adaptive reference detect the degradation and support selective recovery without unnecessarily harming unaffected classes?

## Scope

The research workflow investigates:

- Class-specific gradual concept drift in multiclass imbalanced streams.
- Per-class recall monitoring and adaptive reference updates.
- Selective recovery strategies.
- Comparisons against online-learning and drift-detection baselines.
- Evaluation using affected-class recall, unaffected-class recall, macro-F1, accuracy, G-mean, false alarms, missed detections, and detection delay.

## Experimental workflow

The research notebook documents:

1. Exploratory analysis of the UCI Gas Sensor Array Drift dataset.
2. Construction of controlled synthetic multiclass streams.
3. Implementation of the learner, CADSR method, baselines, and metrics.
4. Hyperparameter selection using separate tuning seeds.
5. Multi-seed experiments, ablation studies, and statistical analysis.
6. Supplementary evaluation on the real dataset.

The documented synthetic evaluation protocol uses test-then-train (prequential) evaluation, an initial training period, and separate tuning and evaluation seeds. Consult the notebook for the exact configuration.

## Repository status

This repository is being organized. The README describes the research direction and intended workflow; it does **not** claim that every experiment has been independently rerun or that CADSR outperforms the baselines.

## Reproducibility

- Run the notebook from top to bottom in a fresh Google Colab runtime.
- Follow its dataset instructions and use the specified UCI dataset.
- Keep tuning data separate from held-out evaluation data.
- Do not present exploratory or synthetic results as real-dataset results.
- Regenerate figures and tables from the code used for the final reported results.

## Contents

The repository will contain the research notebook, source code where separated, paper materials, figures, and reproducibility instructions as these materials are finalized.

## Citation

A formal citation will be added when the manuscript's author list, venue, and publication status are finalized.

---

**Research project:** CADSR — Class-Aware Drift Detection and Selective Recovery  
**Topic:** Concept drift detection, class imbalance, data stream learning, adaptive machine learning.
