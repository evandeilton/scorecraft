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
sc <- scr_scorecard(res)
gr <- scr_moc(scr_grades(sc, n_grades = 6, min_defaults = 10), "C", method = "ci_binomial")
pd <- scr_pd(gr)
pd
#> <scr_pd> target "default" | bcb | retail_other | floor 0.05% | 4 grades | ttc
#>   calibration: scorecard alignment | grades: geometric, PD source lra | HHI 0.296
#>   grade  score_lo  score_hi      n    pd_be   moc_a   moc_b   moc_c   pd_moc pd_final floor
#>   1        565.01       Inf    486    4.32%     0.0     0.0   151.7    5.84%    5.84%      
#>   2        536.40    565.01    463   12.96%     0.0     0.0   256.7   15.53%   15.53%      
#>   3        502.03    536.40    345   24.06%     0.0     0.0   378.5   27.84%   27.84%      
#>   4          -Inf    502.03    106   36.79%     0.0     0.0   770.4   44.50%   44.50%      
#>   portfolio: PD_BE 14.500% | MoC 289.2 bp (A/B/C in bp) | PD_final 17.392% | 0.0% of obligors at the floor
pd$table[, c("grade", "pd_be", "moc_c", "pd_final", "floor_applied")]
#>    grade      pd_be      moc_c   pd_final floor_applied
#>    <int>      <num>      <num>      <num>        <lgcl>
#> 1:     1 0.04320988 0.01517082 0.05838069         FALSE
#> 2:     2 0.12958963 0.02567343 0.15526306         FALSE
#> 3:     3 0.24057971 0.03785195 0.27843166         FALSE
#> 4:     4 0.36792453 0.07704388 0.44496841         FALSE
head(predict(pd, score = c(480, 560, 640), type = "pd_final"))
#> [1] 0.44496841 0.15526306 0.05838069
head(scr_apply(pd, head(scr_demo, 5)))
#>       score score_points grade         pd     pd_be  pd_final
#>       <num>        <num> <int>      <num>     <num>     <num>
#> 1: 547.9025          549     2 0.10847038 0.1295896 0.1552631
#> 2: 563.4982          563     2 0.06617619 0.1295896 0.1552631
#> 3: 559.3652          560     2 0.07559713 0.1295896 0.1552631
#> 4: 503.6397          503     3 0.36067653 0.2405797 0.2784317
#> 5: 527.7110          528     3 0.19675841 0.2405797 0.2784317
cat(tail(scr_sql(pd), 8), sep = "\n")
#> )
#> 
#> -- Block 4: rating grade and final PD from the score cut points (4 grades, higher_is_safer)
#> SELECT
#>     s.*,
#>     CASE WHEN score <= 502.02773686228494 THEN 4 WHEN score <= 536.40262271618053 THEN 3 WHEN score <= 565.012610721408 THEN 2 ELSE 1 END AS grade,
#>     CASE WHEN score <= 502.02773686228494 THEN 0.44496841142885324 WHEN score <= 536.40262271618053 THEN 0.27843166435348593 WHEN score <= 565.012610721408 THEN 0.15526306423246647 ELSE 0.058380693789931958 END AS pd_final
#> FROM score_scr s;
```
