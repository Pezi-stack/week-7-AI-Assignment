# COMPAS Bias Audit

This assignment documents a complete workflow for detecting and addressing racial bias in COMPAS risk scores using IBM’s AI Fairness 360 (AIF360) toolkit, scikit-learn, and Matplotlib.

## Repository Contents
- `compas_bias_analysis.py` – end-to-end pipeline that loads the ProPublica COMPAS dataset, cleans it, builds an `AIF360 StandardDataset`, trains a logistic regression baseline, evaluates fairness metrics, applies the Reweighing mitigation, regenerates metrics, saves a disparity chart (`fpr_disparity.png`), and writes a 300-word report (`bias_report.txt`).
- `practical Audit` – instructional notebook-style script that mirrors the same workflow step-by-step for hands-on experimentation.
- `bias_report.txt` – narrative summary of findings and remediation steps, exactly 300 words.
- `fpr_disparity.png` – visualization comparing privileged vs. unprivileged false positive rates.
- `compas-scores-two-years.csv` – local copy of the ProPublica dataset required for analysis.
- `Ethical Reflection`, `Theoritical Understanding` – supplementary write-ups supplied in the assignment brief.

## How to Run
1. Install dependencies (Python 3.10+ recommended):
   ```bash
   pip install -r requirements.txt  # or pip install aif360 matplotlib scikit-learn pandas
   ```
2. Ensure `compas-scores-two-years.csv` sits in the repository root. If missing, download:
   ```bash
   curl -o compas-scores-two-years.csv https://raw.githubusercontent.com/propublica/compas-analysis/master/compas-scores-two-years.csv
   ```
3. Execute the main script:
   ```bash
   python compas_bias_analysis.py
   ```
   Outputs:
   - Console metrics (disparate impact, statistical parity, FPR/FNR differences pre/post mitigation).
   - `fpr_disparity.png` (bar chart of false-positive-rate disparity).
   - `bias_report.txt` (300-word text report).

## Findings Summary
- **Dataset diagnostics**: After filtering to African-American vs. Caucasian defendants (5,278 rows), the baseline system shows disparate impact ~0.78 and statistical parity difference −0.13, indicating higher likelihood of “high risk” labels for African-American defendants.
- **Model performance**: Logistic regression with balanced class weights reaches ~67% accuracy but exhibits FPR difference −0.28 (African-American higher false positives) and FNR difference 0.21 (Caucasian higher false negatives).
- **Mitigation**: Applying AIF360 Reweighing to the training split reduces FPR difference to ~0.03 and FNR difference to −0.08 with minimal accuracy loss (~66%), demonstrating meaningful disparity reduction.
- **Visualization**: The saved bar chart highlights the gap between privileged and unprivileged false-positive rates before mitigation.
- **Governance recommendations**: The report proposes calibration checks per cohort, quarterly fairness scorecards, feature audits for structural bias, and documentation of decision policies for community oversight.

This README provides the overview required for instructors or reviewers to rerun the analysis, inspect outputs, and understand the mitigation approach used in the assignment.

