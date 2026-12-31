# PBHT7003 Pilot Study: Type 2 Diabetes QOF Prevalence & Health Inequalities (South East England)

## Overview
Level 7 pilot study exploring trends in GP-recorded Diabetes QOF prevalence across upper-tier local authorities in South East England (**Hampshire**, **Portsmouth**, and **Southampton**) benchmarked against **England**, using open data from OHID Fingertips (Open Government Licence v3.0).

## Methodology & Data Governance
- **Source:** OHID Fingertips Diabetes profile (Counties & UAs post-Apr 2023 export; Indicator ID `241`, QOF prevalence).
- **Geography Pivot:** Lower-tier districts (e.g., Basingstoke & Deane, Winchester) were not published for these prevalence indicators in the selected export, so analysis pivoted transparently to upper-tier authorities.
- **Cleaning & Audit:** Converted `Value` to numeric, audited missing/non-numeric entries, removed deprivation-decile sub-rows for the headline series, sorted `Time period` chronologically, checked normality (Shapiro-Wilk), and exported `outputs/fingertips_pilot_clean.csv` (`n = 59` headline rows).

## Key Outputs
- `PBHT7003_Pilot/outputs/pilot_trends_headline.png`: Chronological QOF prevalence trend comparison (n = 59 headline rows).
- `PBHT7003_Pilot/outputs/england_imd_gradient.png`: England diabetes QOF prevalence by IMD decile (2025/26, pooled n = 20).
- `PBHT7003_Pilot/outputs/fingertips_pilot_clean.csv`: Cleaned dataset for reporting and reproducibility.
- `PBHT7003_Pilot/pbht7003_pilot_analysis.ipynb`: Reproducible Colab/Jupyter workflow.
