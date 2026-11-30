# CANCER-RESEARCH

LS-SN: Leakage-Aware Benchmark of Flat and Two-Stage Calibrated Classifiers for Three-Class Urinary Biomarker Triage of Pancreatic Cancer
Official repository accompanying the research paper:
A Leakage-Aware Benchmark of Flat and Two-Stage Calibrated Classifiers for Three-Class Urinary Biomarker Triage of Pancreatic Cancer
Saiful Siddiky Labib, Shah Naohaj Khan
Department of Computer Science, Southeast University
Overview
Early detection of pancreatic ductal adenocarcinoma (PDAC) using non-invasive urinary biomarkers (LYVE1, REG1B, TFF1, normalized to creatinine) is complicated by overlapping biomarker elevation in benign hepatobiliary conditions (Benign) and structural missingness across clinical centers.
This repository provides a leakage-aware benchmarking pipeline for three-class PDAC triage (Healthy, Benign, PDAC) on the public cohort of Debernardi et al. (2020) (N = 590 across four clinical centers: BPTB, LIV, ESP, UCL). Within a strict fold-isolated protocol, we benchmark standard flat classifiers (LR, HGB, SVM-RBF, EBM, CatBoost) against LS-SN (Leakage-Aware, Sensitivity-Calibrated Two-Stage Cascade), which decomposes three-class triage into sequential binary probability models (p_1, p_2) with out-of-fold (OOF) quantile threshold calibration (\tau) targeting \ge 90\% PDAC sensitivity.
Key Methodological Safeguards
1. Zero Cross-Center Imputation & Fold Isolation: All feature scaling, hyperparameter tuning, Platt sigmoid calibration, and OOF threshold selection (\tau) are confined strictly inside outer training folds.
2. Dual-Track Evaluation:
Track A (N = 590): Full cohort using non-invasive urinary biomarkers and demographic covariates (age, sex), plus a No-Age biochemical ablation.
Track B (n = 350): Matched complete-case subset incorporating plasma_CA19-9, compared directly against Track A (Matched) (n = 350).
3. Repeated Stratified Resampling & Corrected Inference: 5 \times 5 repeated stratified cross-validation (25 outer splits stratified by diagnosis × sample_origin) evaluated with Nadeau–Bengio corrected resampled t-tests and Holm–Bonferroni multiple-testing adjustment.
4. Site Confounding & Cross-Hospital Audits:
Single-center audit within the primary hospital (BPTB-only, n = 409), where all Healthy controls originate.
Leave-One-Center-Out (LOCO) evaluation on held-out ESP (6 Benign / 23 PDAC) and LIV (39 Benign / 93 PDAC).
5. Clinical Utility & Interpretability Audits: Stage-stratified sensitivity (Stage I–II vs. Stage III–IV) with 95% Wilson confidence intervals, Bayes prevalence-adjusted PPV/NPV projections, Decision Curve Analysis (DCA), exploratory two-tier reflex triage bands, and stage-wise SHAP / LIME / counterfactual audits.
Cohort Summary (N = 590)
