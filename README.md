# Quantifying the Financial Burden of Heat-Related Hospital Admissions in Switzerland under a Changing Climate

## A Scalable Analytical Framework

**Vaghefi et al. (2026)**

This repository contains the data and analysis code for the paper:

> Vaghefi, S.A. et al. (2026). *Quantifying the Financial Burden of Heat-Related Hospital Admissions in Switzerland under a Changing Climate: A Scalable Analytical Framework.*

## Repository Structure

```
├── data/                          # Processed and raw datasets
│   ├── SSP_processed.csv          # Processed SSP scenario data
│   ├── SSP_raw_data.csv           # Raw SSP scenario data
│   ├── annual_cost_and_hospitalizations.csv
│   ├── baseprice_cantons.csv      # Base prices by canton
│   ├── baseprice_hospitals.csv    # Base prices by hospital
│   ├── cost_weight.csv            # DRG cost weights
│   ├── cost_weight_age.csv        # Cost weights by age group
│   ├── cost_weight_dispersion.csv # Cost weight dispersion
│   ├── freq_exposure_days.csv     # Frequency of exposure days
│   ├── frequency_decades          # Frequency data by decades
│   ├── frequency_years.csv        # Frequency data by year
│   ├── future_paths.csv           # Future projection paths
│   ├── predictions_age_group_ref_temp.pkl
│   ├── projected_morbidity.csv    # Projected morbidity estimates
│   ├── temp_freq_scenarios.csv    # Temperature frequency scenarios
│   └── temp_morbidity_df.csv      # Temperature-morbidity data
│
├── notebooks/                     # Jupyter notebooks for analysis
│   ├── data_preparation.ipynb     # Data cleaning and preparation
│   ├── DLNM_meta_analysis.ipynb   # Distributed lag non-linear model meta-analysis
│   ├── DLNM_sensitivity_analysis.ipynb  # DLNM sensitivity analysis
│   ├── RR_curves_plot.ipynb       # Relative risk curves visualization
│   └── results_analysis_plots.ipynb     # Results analysis and figures
```

## Overview

This study develops a scalable analytical framework to quantify the financial burden of heat-related hospital admissions in Switzerland under current and future climate scenarios. The analysis combines:

- **Distributed Lag Non-Linear Models (DLNM)** to estimate temperature–morbidity associations
- **Swiss DRG cost weighting** to translate morbidity into financial costs
- **SSP climate scenarios** to project future health and economic impacts

## License

Please refer to the paper for citation and usage guidelines.
