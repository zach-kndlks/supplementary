Agronomy 4727502 | Supplementary tables
Crop-specific estimation of leaf area index from chlorophyll content index and meteorological covariates
Kandylakis, Andronis, Ouzoun and Karantzalos

The seven CSV files are UTF-8, comma-separated, with a decimal point. LAI and RMSE are in square metres of leaf per square metre of ground. CCI is a relative chlorophyll meter index. gdd30 is the sum of daily growing degree days over the 30 days preceding each observation (degree Celsius days). vpd_proxy is the mean of daily saturation vapor pressure at maximum temperature minus saturation vapor pressure at minimum temperature over those 30 days (kPa). It is denoted VPDp in the paper. Each year from 2022 to 2025 is held out once per crop. All models in a comparison use matched rows.

S1 | Table_S1_original_models.csv | 24 rows
One row per crop, covariate and held-out year in the original comparison. The breakpoint is chosen on training residuals in covariate units. train_years lists the other three seasons. n_train and n_test are record counts. bp_status indicates whether the grid search succeeded. min_side_n_fold is the minimum allowed count on each side. mse_linear and mse_segmented are training residual regression mean squared errors. mse_gain is their difference. mse_gain_relative equals mse_gain divided by mse_linear, expressed as a fraction. slope1 and slope2 are residual slopes below and above the breakpoint. unique_* counts distinct training inputs. hinge_positive counts training observations with D > b. k_* records basis dimensions. The last three columns are the clamped test RMSEs of M0, M1 and M2. Summaries in the article are calculated before rounding. This table consolidates the relative-gain field and omits the original internal line number.

S2 | Table_S2_predictor_ranges.csv | 24 rows
Same keys as S1, with year denoting test_year. The *_n fields count test observations and *_pct fields use 100 times count / n_test. CCI and hinge are compared with their separate training ranges, inclusive of endpoints. any_clamped_n counts the union for CCI and hinge. in_range_n counts its complement. driver_train_min/max and driver_test_min/max refer to D before transformation. raw_driver_out_n counts D outside its training range. Values below the minimum can still yield a supported hinge of zero. calendar_day_out_n refers to the calendar predictor used in the seasonal models. Neither the raw weather input nor calendar day enters the CCI/hinge union. This table covers the original sample.

S3 | Table_S3_annual_RMSE.csv | 288 rows
Each crop × covariate × year appears once per analysis below. Each row gives the training count, number scored, breakpoint, fitted marginal basis dimensions and test RMSE of each model. The same breakpoint is used in all models containing Z within a row. Positive delta_M1 and delta_M2 indicate lower RMSE than M0. Positive delta_date_M1 and delta_date_M2 indicate lower RMSE than DateGAM for DateM1 and DateM2, respectively.
  reference   Original records, predictors clamped separately to training ranges. Extra model columns provide revision benchmarks.
  unclamped   Same fits, same test observations, unrestricted predictors.
  in_range    Same fits. Score only test rows where CCI and Z are within their respective marginal training ranges. This subset depends on the weather variable. All other predictors retain the reference clamping rule. This is not a joint-support test.
  calendar    Refit on 9 July through 19 August inclusive in every year and score only that same window. 1,075 records. Calendar overlap is defined across campaigns, not by crop stage.
  positive    Refit and evaluate after removing 16 stored zeros. 1,874 records. No pre-rounding LAI values were imputed.
  precision   Recompute both weather inputs from the two stations without the extra rounding to one decimal place after IDW. Refit and evaluate on all 1,890 records.
  untrimmed     Replace New_CCI (trimmed mean) with CCI (arithmetic mean of all readings) for all 1,890 records. No individual meter readings were inferred. All remaining inputs match the reference analysis.
  zero_restored Replace only the 16 LAI values stored as zero with the geometric estimates in S6. All 1,890 rows are scored.
  geometry      Recompute 1,121 LAI values from the original 2022 and 2023 dimensions, counts and spacings without intermediate rounding. Keep five early archived responses (one spacing interval, three missing spacing pairs, one crop discrepancy) and all 764 records from 2024 and 2025 unchanged. All 1,890 rows are scored.
  strict_stored Repeat reference fitting on 1,883 observations after removing the five exceptions above and two additional rows with a photo-based point link or a one-day date mismatch. Obvious century errors in source dates were checked against the campaign and point identifiers. The submitted analysis dates were retained.
  strict_geometry Repeat on the same 1,883 observations, recomputing the 1,119 eligible early LAI estimates and keeping the 764 later values unchanged. Compare with strict_stored on the same rows.
  omit811       Repeat reference fitting after excluding the one 2022 record labeled sunflower in the modeling data and cotton in the field worksheet. The main analysis keeps the submitted crop designation. There are 1,889 records.
Except for unclamped, each model uses its own marginal training bounds. All refits repeat the training-only breakpoint search, including both members of the strict matched comparison. The unrestricted and in-range analyses reuse the reference fits. A date predictor in a model and restricting the campaign calendar are distinct operations.

Model codes
  X = CCI. D = raw weather variable. Z = max(0, D - b). Day = ordinal calendar day in the common non-leap year 2023 for the observed month and day.
  M0 = s(X). M1 = s(X) + s(Z). M2 = s(X) + s(Z) + ti(X,Z).
  L0 = X. LD = X + D. LH = X + Z. LX = X + Z + X*Z (product term).
  DateGAM = T0 = M0 + s(Day). DateM1 = T1 = M1 + s(Day). DateM2 = T2 = M2 + s(Day).
All models include an intercept. L models are ordinary least squares. The others are Gaussian identity-link GAMs with shrinkage cubic splines, REML and select=TRUE. Smooths are re-estimated jointly. CCI has maximum k=6, hinge and Day k=5. The interaction uses a tensor product with the corresponding marginal dimensions. The original CCI-only baseline determines b even in the date-adjusted models. Repeated M0, L0 and T0 results for the same crop and year are not independent replications.

S4 | Table_S4_paired_summary.csv | 720 rows
Summaries use four equally weighted annual test errors. SD is the sample standard deviation (denominator 3), not a standard error. n_test_total sums the four test sizes. Delta = RMSE(comparator) - RMSE(model). pct_reduction = 100 times mean_delta / mean_comparator. improved_years counts strictly positive differences. M0 compared with itself has zero gains by definition. Comparators are M0 except for T1 and T2, which are compared with T0. For a direct linear-model comparison, L0 and LD, LH or LX are available on the same annual rows of S3. Fold scores share training seasons. Selection among model averages has no independent test set.

S5 | Table_S5_sampling.csv | 12 rows
One row per crop and year. n, dates, first and last describe original paired records and distinct sampling dates. n_common_window and pct_common_window describe coverage within 9 July to 19 August using the crop-year as denominator. pct_of_crop uses the four-year total for the crop. n_zero counts stored zero LAI values. Sampling dates may be shared across crops.

S6 | Table_S6_zero_LAI.csv | 16 rows
The audit identifiers are local to S6. For each value stored as 0.0, calculate 0.75 times width_cm times length_cm times median_leaves divided by the product of row_spacing_cm and plant_spacing_cm. Both areas use cm squared before division. The response is dimensionless (m2/m2). Reconstructed values are calculated from original geometry, not an independent measurement. Every estimate is positive and below 0.05. Two links are flagged. The photograph identifier, date and crop resolved one point code discrepancy. For a second record, the field date agrees with the CCI measurement date but differs from the geolocation timestamp by one day. The model uses the submitted timestamp date. Both checks are excluded in the strict pair.

S7 | Table_S7_field_checks.csv | 12 rows
Each record contributes an ordinary CCI mean and a trimmed New_CCI mean. The signed difference equals ordinary minus trimmed. All absolute differences are in relative meter units. equal_summaries counts exactly equal stored values. n_numeric counts records with one numeric value for each input of the geometric formula. n_reconstructed counts the subset without a conflict in crop assignment. n_strict counts the early reconstructions retained in strict_geometry. The zeros in these last three columns for 2024 and 2025 indicate that the geometry audit covered only 2022 and 2023. No later observations were dropped.

Data provenance
Kandylakis, Z., Ouzoun, M., Andronis, V. and Karantzalos, K. (2026). THALLOS. Zenodo. https://doi.org/10.5281/zenodo.24115406. The tables combine the submitted model inputs with geometric estimates reconstructed from the authors’ 2022 and 2023 field worksheets. The original workbook and individual meter readings are not part of this supplement. Calendar, linear, range, sample and precision checks were added during revision.
