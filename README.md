# Abdullah Al Raisi

Petroleum Engineer from Oman (MSc, University of Oklahoma, GPA 4.00/4.00) applying machine learning to real field problems in artificial lift and production optimization. Field experience from production technologist internships at **PDO** and **OQEP**, graduate research combining physics-based simulation with data-driven modeling, and two papers submitted to SPE conferences. Fluent in Arabic and English.

📫 raisiabdullah3@gmail.com · [LinkedIn](https://www.linkedin.com/in/abdullah-f-alraisi) · Personal website (coming soon)

---

## Background

- **M.S. Petroleum Engineering**, University of Oklahoma (2025–2026), GPA 4.00/4.00 — Thesis: *Hybrid Framework for Gas Lift Optimization: Physics-Based Models and Data-Driven Methods*
- **B.S. Petroleum Engineering**, University of Oklahoma (2021–2025), GPA 3.60/4.00
- **OQ Exploration & Production (OQEP)** — Production Technologist Intern: built and calibrated ESP well models for ~115 wells in PROSPER; supported production optimization and real-time surveillance with the WRFM team in Block 60.
- **Petroleum Development Oman (PDO)** — Production Technologist Intern: ran GOHFER simulations for hydraulic fracturing design on tight gas wells; analyzed casing/tubing deformation data for completions engineering.
- **Graduate Teaching Assistant**, Production Engineering — taught and mentored undergraduates in PROSPER, PIPESIM, and PVTSIM.

## What I work on

My MSc research built a dual-track workflow combining real field data with synthetic PIPESIM data, so the model learns simulation physics in regions where field data is sparse or absent. As part of it, I wrote a Python toolkit that automated 11,000 PIPESIM simulations in under six hours to generate the synthetic dataset. The full pipeline (Random Forest, XGBoost, neural networks) forecasts oil rate and optimizes gas injection, using Bayesian optimization and SHAP for explainability. The repos below are that research, organized as a three-stage study:

### 🔹 [gas-lift-optimization-track-a](./gas-lift-optimization-track-a) — Real Field Data Modeling
ANN, Random Forest, and XGBoost models predicting oil production from real gas-lifted well data. Rigorous Leave-One-Well-Out validation exposed that high accuracy on a random split (R² > 0.94) doesn't mean the models generalize to unseen wells — a finding that shaped the rest of the study.
📄 Basis for a paper to be presented at **SPE Artificial Lift Conference and Exhibition (ALCE), Americas, 2026**.

### 🔹 [gas-lift-optimization-track-b](./gas-lift-optimization-track-b) — Synthetic Simulation Study
A Latin Hypercube Sampling design driving PIPESIM simulations across a wide range of well/reservoir conditions, used to classify how gas lift response shape changes (monotonic, plateau, post-peak decline) and identify what drives overinjection risk.

### 🔹 [gas-lift-optimization-integration](./gas-lift-optimization-integration) — Transfer Learning
A staged PyTorch transfer learning framework: pretrain on synthetic data, fine-tune on real field data, and test — via the same LOWO protocol — whether that closes the generalization gap Track A exposed.
📄 Track B and Integration are the basis for a paper to be presented at **SPE Annual Technical Conference and Exhibition (ATCE), Houston, 2026**.

## Other research

**Undergraduate Research Fellow**, Integrated Core Characterization Center — evaluated CO2 sequestration and petrophysical alteration in carbonate reservoirs via coreflooding, MICP, NMR, and acoustic velocity testing. Findings presented at the **American Geophysical Union Fall Meeting, 2023**.

**Team Lead**, Asset Development Plan (Senior Capstone) — led a five-member team developing an 11-well unconventional gas asset, forecasting production/reserves via decline curve analysis and pricing across economic scenarios.

## How I work

I don't like making calls on assumptions alone — my process leans on structured, multi-angle validation: real data checked against physics-based simulation, models checked against held-out wells, single opinions checked against outside perspectives before committing to a direction.

## Technical skills

- **Petroleum engineering software:** PROSPER, PIPESIM, GOHFER, CMG, Petrel, PVTSIM, Whitson+, PHDWin
- **AI / data science:** Python, R, pandas, scikit-learn, XGBoost, PyTorch, SHAP, scikit-optimize, Bayesian optimization, design of experiments
- **Computational / lab:** ANSYS Fluent CFD, coreflooding, MICP, NMR, RCAL, SCAL
- **Engineering & commercial:** field development planning, artificial lift design, well surveillance, hydraulic fracturing, decline curve analysis, economics

## Outside the lab

President, Omani Students Association at the University of Oklahoma (2023–2025, two elected terms). National tennis player, representing Oman on the national team in regional and international competitions.

---
*Papers referenced above are submitted, not yet published — links will be added once available.*
