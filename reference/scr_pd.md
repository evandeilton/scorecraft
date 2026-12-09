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
#>   calibration: scorecard alignment | grades: geometric, PD source lra | HHI 0.298
#>   grade  score_lo  score_hi      n    pd_be   moc_a   moc_b   moc_c   pd_moc pd_final floor
#>   1        564.93       Inf    492    4.07%     0.0     0.0   146.4    5.53%    5.53%      
#>   2        536.24    564.93    464   13.36%     0.0     0.0   259.8   15.96%   15.96%      
#>   3        501.71    536.24    341   24.34%     0.0     0.0   382.2   28.16%   28.16%      
#>   4          -Inf    501.71    103   36.89%     0.0     0.0   782.0   44.71%   44.71%      
#>   portfolio: PD_BE 14.500% | MoC 288.2 bp (A/B/C in bp) | PD_final 17.382% | 0.0% of obligors at the floor
pd$table[, c("grade", "pd_be", "moc_c", "pd_final", "floor_applied")]
#>    grade      pd_be      moc_c  pd_final floor_applied
#>    <int>      <num>      <num>     <num>        <lgcl>
#> 1:     1 0.04065041 0.01464420 0.0552946         FALSE
#> 2:     2 0.13362069 0.02598120 0.1596019         FALSE
#> 3:     3 0.24340176 0.03822474 0.2816265         FALSE
#> 4:     4 0.36893204 0.07820237 0.4471344         FALSE
head(predict(pd, score = c(480, 560, 640), type = "pd_final"))
#> [1] 0.4471344 0.1596019 0.0552946
head(scr_apply(pd, head(scr_demo, 5)))
#>       score score_points grade         pd     pd_be  pd_final
#>       <num>        <num> <int>      <num>     <num>     <num>
#> 1: 547.0411          548     2 0.11139143 0.1336207 0.1596019
#> 2: 564.0232          564     2 0.06506060 0.1336207 0.1596019
#> 3: 559.6272          560     2 0.07496504 0.1336207 0.1596019
#> 4: 503.9151          503     3 0.35847812 0.2434018 0.2816265
#> 5: 528.0718          528     3 0.19479017 0.2434018 0.2816265
cat(tail(scr_sql(pd), 8), sep = "\n")
#> )
#> 
#> -- Block 4: rating grade and final PD from the score cut points (4 grades, higher_is_safer)
#> SELECT
#>     s.*,
#>     CASE WHEN score <= 501.71486703524516 THEN 4 WHEN score <= 536.239821345177 THEN 3 WHEN score <= 564.92726870519925 THEN 2 ELSE 1 END AS grade,
#>     CASE WHEN score <= 501.71486703524516 THEN 0.44713440548265204 WHEN score <= 536.239821345177 THEN 0.28162650370252373 WHEN score <= 564.92726870519925 THEN 0.15960188673499809 ELSE 0.055294604759352231 END AS pd_final
#> FROM score_scr s;
```
