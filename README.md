# Thermodynamic chromium equivalent for SIMP steel weld metals

Companion data repository for **An equilibrium thermodynamics-based chromium equivalent for predicting δ-ferrite in SIMP steel weld metals**.

## 1. Data and release

| Material | Where to find it |
| --- | --- |
| 353 compositions used to fit Eq. (11), JMatPro integrals, and fitted values | [Eq11_fit_353.csv](data/Eq11_fit_353.csv) |
| Mapping coefficients for all three thermodynamic predictors | [Eq11_fit_parameters.csv](data/Eq11_fit_parameters.csv) |
| J01–J24 compositions, JMatPro reference values, frozen predictions, and residuals | [J01_J24_validation.csv](data/J01_J24_validation.csv) |
| Area fractions for 218 metallographic fields of view, grouped by weld composition and pass | [microscopy_field_measurements.csv](data/microscopy_field_measurements.csv) |
| Ten-group, leave-one-composition-group-out errors and the post hoc −C benchmark | [Comparison metrics](data/organization_LOOCV_comparators.csv) · [Carbon-only predictions](data/carbon_only_LOOCV.csv) |
| Reported ferrite contents and equivalent rankings for 29 literature heats | [Ryu_29_heats_and_ranks.csv](data/Ryu_29_heats_and_ranks.csv) |
| Complete numerical data, figure source tables, and runnable Python scripts | [Analysis bundle](https://github.com/DongChen9996/SIMP-Cr-equivalent-data/releases/download/v1.0.0/simp-analysis.zip) |
| JMatPro text inputs, phase-boundary outputs, and phase-summary outputs | [Native thermodynamic archive](https://github.com/DongChen9996/SIMP-Cr-equivalent-data/releases/download/v1.0.0/simp-thermodynamics-native.zip) |

[View release v1.0.0](https://github.com/DongChen9996/SIMP-Cr-equivalent-data/releases/tag/v1.0.0) · [SHA-256 manifest](https://github.com/DongChen9996/SIMP-Cr-equivalent-data/releases/download/v1.0.0/release-manifest.csv)

## 2. Calculation and validation scope

The analysis includes 757 verified SIMP calculations, of which 353 distinct compositions were used for the integral mapping. A further 24 compositions were evaluated with frozen parameters. On those 24 cases the revised equivalent gave an MAE of 464.470 wt.%·°C. For the ten measured weld-metal groups, the revised equivalent gave leave-one-group-out MAE/RMSE of 1.434/1.783 percentage points. The post hoc −C benchmark gave 1.393/1.664 percentage points on the same groups and splits. These area-fraction comparisons use the measured weld-metal data.

## 3. Reproduce the numerical results

Extract `simp-analysis.zip` and, from the extracted directory, run:

```sh
python -B outputs/supplement_20261206_compact/numerical_reproduction/reproduce.py
python -B outputs/ryu_single_dual_20261201/check_results.py
python -B reviewer_checks.py
```

See the [release data guide](https://github.com/DongChen9996/SIMP-Cr-equivalent-data/releases/download/v1.0.0/README.md) for units, dependencies, temperature-step and integration-floor checks, data provenance, and the distinction between field-level measurements and independent weld replicates. The metallographic images and masks are held by the research team.

## 4. Citation

Please cite the associated paper and [versioned data release](https://github.com/DongChen9996/SIMP-Cr-equivalent-data/releases/tag/v1.0.0). The literature heat data are attributed to [Ryu and Yu (1998)](https://doi.org/10.1007/s11661-998-0080-7).
