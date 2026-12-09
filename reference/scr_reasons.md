# Reason codes: the variables that took the most points from each row

For each row of `newdata`, the `k` variables whose contribution in
points fell furthest below the reference. The reference is the mean
points of the variable on the training population (`"mean"`, the
Regulation B safe harbor referenced to the average) or the maximum
points of the variable (`"max"`). Only applies to the additive
scorecard; a tree challenger has no reason codes.

## Usage

``` r
scr_reasons(x, newdata, k = 4L, reference = c("mean", "max"))
```

## Arguments

- x:

  An object from
  [`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md).

- newdata:

  New table.

- k:

  Number of reasons per row.

- reference:

  `"mean"` (default) or `"max"`.

## Value

A `data.table` with `reason_1` ... `reason_k` (variable names) and
`shortfall_1` ... `shortfall_k` (points below the reference).

## Details

Under `higher_is_riskier` the shortfall is measured the other way round:
the reasons are the variables that added the most points.

## References

12 CFR 1002.9 (Regulation B), official commentary to paragraph 9(b)(2).

## See also

Other production:
[`predict.scr_align()`](https://evandeilton.github.io/scorecraft/reference/predict.scr_align.md),
[`scr_apply()`](https://evandeilton.github.io/scorecraft/reference/scr_apply.md),
[`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md),
[`scr_monitor()`](https://evandeilton.github.io/scorecraft/reference/scr_monitor.md),
[`scr_monitoring_plan()`](https://evandeilton.github.io/scorecraft/reference/scr_monitoring_plan.md),
[`scr_sql()`](https://evandeilton.github.io/scorecraft/reference/scr_sql.md)

## Examples

``` r
cfg <- scr_config(verbose = FALSE, nthread = 1, use_ranger = FALSE,
                  xgb_rounds = 60, n_boot = 20)
res <- scr_select(scr_demo, "default", config = cfg, drop = "id",
                  date_col = "ref_date")
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met; control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff): vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp, vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
sc <- scr_scorecard(res)
scr_reasons(sc, head(scr_demo, 5), k = 3)
#>        reason_1 shortfall_1     reason_2 shortfall_2     reason_3 shortfall_3
#>          <char>       <num>       <char>       <num>       <char>       <num>
#> 1:  vl_score_01    29.83250 vl_redundant   15.813571  vl_score_05   10.277500
#> 2:  vl_score_04    10.52429      vl_late    5.731429   ds_channel    5.387857
#> 3:      vl_late    14.73143  vl_score_01    9.832500  vl_score_07    7.605357
#> 4:    ds_region    14.61429      ds_band   13.170357 vl_redundant   11.813571
#> 5: vl_redundant    23.81357  vl_score_05   10.277500  vl_score_01    9.832500
```
