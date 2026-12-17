# The PD model: grades, margin of conservatism and the floor

Assembles the final grade table: `pd_be` from
[`scr_grades()`](https://evandeilton.github.io/scorecraft/reference/scr_grades.md),
the active entries of the MoC ledger by category (`A` and `B` summed
over their entries, the latest `C`), `pd_moc = pd_be + A + B + C`, the
PD floor of the asset class under the framework of `params`, and
`pd_final = max(pd_moc, floor)`. With `philosophy = "pit"` the
through-the-cycle `pd_moc` is converted with the one-factor bridge of
[`scr_pd_pit_ttc()`](https://evandeilton.github.io/scorecraft/reference/scr_pd_pit_ttc.md)
before the floor (`rho` and `z` required).

## Usage

``` r
scr_pd(
  grades,
  moc = NULL,
  params = NULL,
  asset_class = NULL,
  philosophy = c("ttc", "pit"),
  rho = NULL,
  z = NULL
)
```

## Arguments

- grades:

  An
  [`scr_grades()`](https://evandeilton.github.io/scorecraft/reference/scr_grades.md)
  object, after
  [`scr_moc()`](https://evandeilton.github.io/scorecraft/reference/scr_moc.md).

- moc:

  `NULL` uses `grades$moc`; otherwise a ledger in the same format.

- params:

  An
  [`scr_irb_params()`](https://evandeilton.github.io/scorecraft/reference/scr_irb_params.md);
  `NULL` uses `config$framework`.

- asset_class:

  Asset class of the floor; `NULL` uses `config$asset_class`.

- philosophy:

  `"ttc"` (default) or `"pit"`.

- rho, z:

  Asset correlation and systematic factor for `"pit"`.

## Value

An object of class `scr_pd`: `table` (`grade`, `label`, `score_lo`,
`score_hi`, `n`, `share`, `defaults`, `dr`, `pd_be`, `moc_a`, `moc_b`,
`moc_c`, `pd_moc`, `pd_ttc`, `pd_pit`, `floor`, `pd_final`,
`floor_applied`), `breaks`, `band_grade`, `direction`, `alignment`,
`alignment_score`, `master_scale`, `asset_class`, `framework`, `floor`,
`philosophy`, `rho`, `z`, `moc_ledger`, `calibration`, `concentration`,
`portfolio` (weighted `pd_be`, `pd_moc`, `pd_final`, `moc_bp`,
`share_at_floor`), `scorecard`, `ledger`, `model_card`. Also
`params_modified`, `repairs`, `dr`, `rows`, `pd_source`, `grade_method`,
`sample`, `target`, `config` and, after
[`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md),
`files`.

## See also

Other irb-pd:
[`predict.scr_grades()`](https://evandeilton.github.io/scorecraft/reference/predict.scr_grades.md),
[`predict.scr_pd()`](https://evandeilton.github.io/scorecraft/reference/predict.scr_pd.md),
[`scr_calibrate()`](https://evandeilton.github.io/scorecraft/reference/scr_calibrate.md),
[`scr_grades()`](https://evandeilton.github.io/scorecraft/reference/scr_grades.md),
[`scr_master_scale()`](https://evandeilton.github.io/scorecraft/reference/scr_master_scale.md),
[`scr_migration()`](https://evandeilton.github.io/scorecraft/reference/scr_migration.md),
[`scr_moc()`](https://evandeilton.github.io/scorecraft/reference/scr_moc.md),
[`scr_pd_pit_ttc()`](https://evandeilton.github.io/scorecraft/reference/scr_pd_pit_ttc.md),
[`scr_pd_validate()`](https://evandeilton.github.io/scorecraft/reference/scr_pd_validate.md)

## Examples

``` r
cfg <- scr_config(verbose = FALSE, nthread = 1, use_ranger = FALSE,
                  use_lightgbm = FALSE, xgb_rounds = 40, n_boot = 10)
res <- scr_select(scr_demo, "default", config = cfg, drop = c("id", "churn"),
                  date_col = "ref_date")
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met; control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff): vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp, vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
sc <- scr_scorecard(res)
gr <- scr_moc(scr_grades(sc, n_grades = 6, min_defaults = 10), "C", method = "ci_binomial")
pd <- scr_pd(gr)
pd
#> <scr_pd> target "default" | bcb | retail_other | floor 0.05% | 4 grades | ttc
#>   calibration: scorecard alignment | grades: geometric, PD source lra | HHI 0.292
#>   grade  score_lo  score_hi      n    pd_be   moc_a   moc_b   moc_c   pd_moc pd_final floor
#>   1        571.39       Inf    484    3.72%     0.0     0.0   141.5    5.13%    5.13%      
#>   2        538.84    571.39    455   11.87%     0.0     0.0   249.4   14.36%   14.36%      
#>   3        498.99    538.84    343   23.62%     0.0     0.0   377.2   27.39%   27.39%      
#>   4          -Inf    498.99    118   42.37%     0.0     0.0   748.2   49.86%   49.86%      
#>   portfolio: PD_BE 14.500% | MoC 285.4 bp (A/B/C in bp) | PD_final 17.354% | 0.0% of obligors at the floor
pd$table[, c("grade", "pd_be", "moc_c", "pd_final", "floor_applied")]
#>    grade      pd_be      moc_c   pd_final floor_applied
#>    <int>      <num>      <num>      <num>        <lgcl>
#> 1:     1 0.03719008 0.01414778 0.05133787         FALSE
#> 2:     2 0.11868132 0.02493901 0.14362033         FALSE
#> 3:     3 0.23615160 0.03772066 0.27387226         FALSE
#> 4:     4 0.42372881 0.07482448 0.49855329         FALSE
head(predict(pd, score = c(480, 560, 640), type = "pd_final"))
#> [1] 0.49855329 0.14362033 0.05133787
head(scr_apply(pd, head(scr_demo, 5)))
#>       score score_points grade         pd      pd_be   pd_final
#>       <num>        <num> <int>      <num>      <num>      <num>
#> 1: 574.7757          575     1 0.04574650 0.03719008 0.05133787
#> 2: 573.1302          574     1 0.04830138 0.03719008 0.05133787
#> 3: 519.5645          521     3 0.24520671 0.23615160 0.27387226
#> 4: 505.8953          505     3 0.34285412 0.23615160 0.27387226
#> 5: 512.6283          511     3 0.29235968 0.23615160 0.27387226
cat(tail(scr_sql(pd), 8), sep = "\n")
#> )
#> 
#> -- Block 4: rating grade and final PD from the score cut points (4 grades, higher_is_safer)
#> SELECT
#>     s.*,
#>     CASE WHEN score <= 498.99498737589823 THEN 4 WHEN score <= 538.83806432969845 THEN 3 WHEN score <= 571.38685357620523 THEN 2 ELSE 1 END AS grade,
#>     CASE WHEN score <= 498.99498737589823 THEN 0.49855329304316892 WHEN score <= 538.83806432969845 THEN 0.27387225905394147 WHEN score <= 571.38685357620523 THEN 0.14362032975313455 ELSE 0.051337866793868737 END AS pd_final
#> FROM score_scr s;
```
