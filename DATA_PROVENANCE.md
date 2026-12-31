# Data Provenance, Licensing & Audit Log

## Primary Data Source
- **Profile:** Office for Health Improvement and Disparities (OHID) Fingertips — Diabetes Profile (Counties and Unitary Authorities, post-April 2023 geography export)
- **Indicator:** Indicator ID 241 — GP-recorded diabetes Quality and Outcomes Framework (QOF) prevalence (% of registered patients aged 17+)
- **Licence:** Open Government Licence (OGL) v3.0 (requires clear source attribution and preservation of licensing metadata)
- **Repository:** `https://github.com/ChhatraB/pbht7003-diabetes-inequalities-pilot`

## Geographic Scope & Transparent Pilot Pivot
- **Initial protocol:** Lower-tier Hampshire local authorities (e.g., Basingstoke and Deane, Winchester).
- **Audit finding:** Indicator 241 was not disaggregated at district level in the selected export.
- **Pivot:** Upper-tier authorities in South East England (**Hampshire, Portsmouth, Southampton**) benchmarked against **England** (`n = 59` cleaned headline area-period observations).

## Deprivation Audit & Methodological Caveats
- **IMD decile rows:** Embedded deprivation-stratified rows (`n = 700`) were available at the England level only in this export.
- **Index vintage overlap:** The `2025/26` extract contained overlapping `IMD2019` and `IMD2025` county/unitary authority decile series (`n = 20` pooled rows vs a single `n = 10` cross-section; Spearman $\rho = -0.664$, $p = 0.0014$).
- **Planned full-study safeguard:** Restrict cross-sectional sensitivity checks to a single harmonised index (`IMD2025`, `n = 10`) and link age-standardised denominators / ONS small-area geographies (LSOA) where available.

## File Inventory
- `PBHT7003_Pilot/data/fingertips_pilot_raw.csv`: Raw Fingertips export (retained for provenance)
- `PBHT7003_Pilot/outputs/fingertips_pilot_clean.csv`: Cleaned headline dataset (`n = 59`)
- `PBHT7003_Pilot/outputs/pilot_trends_headline.png`: Longitudinal QOF prevalence chart
- `PBHT7003_Pilot/outputs/england_imd_gradient.png`: IMD deprivation gradient chart (verify path matches `PBHT7003_Pilot/outputs/` if moving it out of `PBHT7003_Pilot/`)
- `PBHT7003_Pilot/pbht7003_pilot_analysis.ipynb`: Reproducible Python/Colab workflow

## Ethics & AI Transparency
- Uses aggregated, anonymised public secondary data only (no NHS REC approval or UK GDPR personal-data exemptions triggered).
- Editorial and technical assistance from Google Gemini is documented in the report appendix; all analytical decisions and verification remain the author's responsibility.
