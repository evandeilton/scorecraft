# Write the deliverables

For an `scr_result`: the selection workbook (`selection_<target>.xlsx`:
funnel, gains, screening, hold-out, models, votes, consensus, ledger,
redundancy), the WOE SQL and the executive summary in Markdown. For an
`scr_scorecard`: three workbooks, as separate files, plus the score SQL:

## Usage

``` r
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_capital'
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_claims'
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_classing'
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_detection'
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_ead'
scr_export(x, dir, stamp = TRUE, validation = NULL, tag = "ccf", ...)

# S3 method for class 'scr_result'
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_scorecard'
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_lgd'
scr_export(
  x,
  dir,
  stamp = TRUE,
  validation = NULL,
  elbe = NULL,
  tag = "model",
  ...
)

# S3 method for class 'scr_maturity'
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_mix_shift'
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_operating'
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_overlap'
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_pd'
scr_export(x, dir, stamp = TRUE, validation = NULL, ...)

# S3 method for class 'scr_rag'
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_score_cross'
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_segments'
scr_export(x, dir, stamp = TRUE, ...)

# S3 method for class 'scr_study'
scr_export(x, dir, stamp = TRUE, rag = NULL, ...)

# S3 method for class 'scr_uplift'
scr_export(x, dir, stamp = TRUE, ...)
```

## Arguments

- x:

  An object from
  [`scr_select()`](https://evandeilton.github.io/scorecraft/reference/scr_select.md),
  [`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md),
  [`scr_coarse_classing()`](https://evandeilton.github.io/scorecraft/reference/scr_coarse_classing.md),
  [`scr_pd()`](https://evandeilton.github.io/scorecraft/reference/scr_pd.md),
  [`scr_lgd()`](https://evandeilton.github.io/scorecraft/reference/scr_lgd.md),
  [`scr_ead()`](https://evandeilton.github.io/scorecraft/reference/scr_ead.md),
  [`scr_capital()`](https://evandeilton.github.io/scorecraft/reference/scr_capital.md),
  [`scr_bands()`](https://evandeilton.github.io/scorecraft/reference/scr_bands.md),
  [`scr_tiers()`](https://evandeilton.github.io/scorecraft/reference/scr_tiers.md),
  [`scr_rag()`](https://evandeilton.github.io/scorecraft/reference/scr_rag.md),
  [`scr_claims()`](https://evandeilton.github.io/scorecraft/reference/scr_claims.md),
  [`scr_operating()`](https://evandeilton.github.io/scorecraft/reference/scr_operating.md),
  [`scr_score_cross()`](https://evandeilton.github.io/scorecraft/reference/scr_score_cross.md),
  [`scr_mix_shift()`](https://evandeilton.github.io/scorecraft/reference/scr_mix_shift.md),
  [`scr_segments()`](https://evandeilton.github.io/scorecraft/reference/scr_segments.md),
  [`scr_maturity()`](https://evandeilton.github.io/scorecraft/reference/scr_maturity.md),
  [`scr_uplift()`](https://evandeilton.github.io/scorecraft/reference/scr_uplift.md),
  [`scr_overlap()`](https://evandeilton.github.io/scorecraft/reference/scr_overlap.md)
  or
  [`scr_detection()`](https://evandeilton.github.io/scorecraft/reference/scr_detection.md).

- dir:

  Output directory. Created if it does not exist.

- stamp:

  If `TRUE` (default), writes to a timestamped subdirectory, preserving
  earlier runs.

- ...:

  For `scr_scorecard`: precomputed `cutoff`, `strategy`, `reject` and
  `monitor` objects, and `revenue_good`/`loss_bad` for the default
  strategy table.

- validation:

  For the IRB models (`scr_pd`, `scr_lgd`, `scr_ead`): the matching
  validation object
  ([`scr_pd_validate()`](https://evandeilton.github.io/scorecraft/reference/scr_pd_validate.md),
  [`scr_lgd_validate()`](https://evandeilton.github.io/scorecraft/reference/scr_lgd_validate.md),
  [`scr_ead_validate()`](https://evandeilton.github.io/scorecraft/reference/scr_ead_validate.md));
  `NULL` runs it on the hold-out where possible.

- tag:

  For `scr_lgd` and `scr_ead`: the file tag (`lgd_<tag>.xlsx`,
  `ead_<tag>.xlsx`). `scr_pd` names its files after the target
  (`pd_<target>.xlsx`) and `scr_capital` after the framework
  (`capital_<framework>.xlsx`).

- elbe:

  For `scr_lgd`: an
  [`scr_elbe()`](https://evandeilton.github.io/scorecraft/reference/scr_elbe.md)
  object; `NULL` computes it.

- rag:

  For `scr_study`: an optional
  [`scr_rag()`](https://evandeilton.github.io/scorecraft/reference/scr_rag.md)
  object whose lights are written to the same workbook.

## Value

The object `x`, with `$files` filled, invisibly.

## Details

- `scorecard_<target>.xlsx`:

  `Score_Summary` (with `odds_orientation`), `Final_Scorecard`,
  `Coefficients`, `Sign_Check`, `Alignment`, `Alignment_Bands`,
  `Model_Card`, `Challenger` and `Swap_Set` (when a challenger exists),
  `Coarse_Classing` and `Decision_Ledger` (after a lab commit).

- `validation_<target>.xlsx`:

  `Score_Gains_Frozen`, `Variable_Gains_IV`, `Discrimination_CI`,
  `Stability_PSI_Timeline`, `Stability_CSI_Timeline`,
  `Stability_Variables`, `Calibration`, `Calibration_Bands`,
  `Performance_By_Vintage`, `Rank_Order_Diagnostics`.

- `strategy_<target>.xlsx`:

  `Population_Scope`, `Band_Coverage`, `Cutoff_Sweep`, `Strategy_Bands`,
  `Reject_Sensitivity`, `Monitoring_Plan`.

For an `scr_classing` lab: one workbook (`classing_<target>.xlsx`) with
the specification, the bins, the checks and the decision ledger. The IRB
models write one workbook and one SQL file each (`pd_<target>.xlsx`,
`lgd_<tag>.xlsx`, `ead_<tag>.xlsx`, `capital_<framework>.xlsx`), with
the validation, the ledger and the model card as sheets.

A score study
([`scr_bands()`](https://evandeilton.github.io/scorecraft/reference/scr_bands.md),
[`scr_tiers()`](https://evandeilton.github.io/scorecraft/reference/scr_tiers.md))
writes one workbook, `study_bands_<target>.xlsx` or
`study_tiers_<target>.xlsx`, with its summary, its table, the cuts and
the settings (plus the ledger and the stability of the tiers, and the
lights of `rag` when given); a set of lights from
[`scr_rag()`](https://evandeilton.github.io/scorecraft/reference/scr_rag.md)
writes `rag_<target>.xlsx`; claims from
[`scr_claims()`](https://evandeilton.github.io/scorecraft/reference/scr_claims.md)
write `claims_<target>.xlsx`; an operating point from
[`scr_operating()`](https://evandeilton.github.io/scorecraft/reference/scr_operating.md)
writes `operating_<target>.xlsx` (curve, optimum, constraints); two
crossed scores from
[`scr_score_cross()`](https://evandeilton.github.io/scorecraft/reference/scr_score_cross.md)
write `score_cross_<score_a>_<score_b>.xlsx` (cross table, overlap,
overlap rates, association). The other score studies write one workbook
each: `mix_shift_<target>.xlsx` from
[`scr_mix_shift()`](https://evandeilton.github.io/scorecraft/reference/scr_mix_shift.md),
`segments_<target>.xlsx` from
[`scr_segments()`](https://evandeilton.github.io/scorecraft/reference/scr_segments.md),
`maturity_<event>.xlsx` from
[`scr_maturity()`](https://evandeilton.github.io/scorecraft/reference/scr_maturity.md),
`uplift_<target>.xlsx` from
[`scr_uplift()`](https://evandeilton.github.io/scorecraft/reference/scr_uplift.md),
`overlap_<target>.xlsx` from
[`scr_overlap()`](https://evandeilton.github.io/scorecraft/reference/scr_overlap.md)
and `detection_<target>.xlsx` from
[`scr_detection()`](https://evandeilton.github.io/scorecraft/reference/scr_detection.md).

The timeline and vintage sheets need the date column of the split; when
it is absent they carry an availability row instead of a fabricated
number.

## See also

Other production:
[`predict.scr_align()`](https://evandeilton.github.io/scorecraft/reference/predict.scr_align.md),
[`scr_apply()`](https://evandeilton.github.io/scorecraft/reference/scr_apply.md),
[`scr_monitor()`](https://evandeilton.github.io/scorecraft/reference/scr_monitor.md),
[`scr_monitoring_plan()`](https://evandeilton.github.io/scorecraft/reference/scr_monitoring_plan.md),
[`scr_reasons()`](https://evandeilton.github.io/scorecraft/reference/scr_reasons.md),
[`scr_sql()`](https://evandeilton.github.io/scorecraft/reference/scr_sql.md)

## Examples

``` r
cfg <- scr_config(verbose = FALSE, nthread = 1, use_ranger = FALSE,
                  xgb_rounds = 60, n_boot = 20)
res <- scr_select(scr_demo, "default", config = cfg, drop = "id",
                  date_col = "ref_date")
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met; control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff): vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp, vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
out <- file.path(tempdir(), "scorecraft-example")
res <- scr_export(res, out, stamp = FALSE)
basename(unlist(res$files))
#> [1] "selection_default.xlsx" "sql_woe_default.sql"    "summary_default.md"    
sc <- scr_export(scr_scorecard(res), out, stamp = FALSE)
basename(unlist(sc$files))
#> [1] "scorecard_default.xlsx"  "validation_default.xlsx"
#> [3] "strategy_default.xlsx"   "sql_score_default.sql"  
#> [5] "sql_woe_default.sql"    
```
