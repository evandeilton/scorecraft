# Gains table, at bin level

One row per variable and bin, with counts, event rate, WOE, IV, lift,
cumulative KS, precision and recall, plus the hold-out IV and the PSI of
the variable.

## Usage

``` r
scr_gains(x, only_selected = TRUE)
```

## Arguments

- x:

  An object from
  [`scr_select()`](https://evandeilton.github.io/scorecraft/reference/scr_select.md).

- only_selected:

  If `TRUE` (default), only the approved variables.

## Value

A `data.table` at bin level.

## See also

Other accessors:
[`scr_funnel()`](https://evandeilton.github.io/scorecraft/reference/scr_funnel.md),
[`scr_leakage()`](https://evandeilton.github.io/scorecraft/reference/scr_leakage.md),
[`scr_result`](https://evandeilton.github.io/scorecraft/reference/scr_result.md),
[`scr_score_gains()`](https://evandeilton.github.io/scorecraft/reference/scr_score_gains.md),
[`scr_score_metrics()`](https://evandeilton.github.io/scorecraft/reference/scr_score_metrics.md),
[`scr_selected()`](https://evandeilton.github.io/scorecraft/reference/scr_selected.md)

## Examples

``` r
cfg <- scr_config(verbose = FALSE, nthread = 1, use_ranger = FALSE,
                  xgb_rounds = 60, n_boot = 20)
res <- scr_select(scr_demo, "default", config = cfg, drop = "id",
                  date_col = "ref_date")
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met; control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff): vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp, vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
g <- scr_gains(res)
g[feature == scr_selected(res)[1], .(bin, count, pos_rate, woe, iv)]
#>              bin count   pos_rate        woe          iv
#>           <char> <num>      <num>      <num>       <num>
#> 1:  (-Inf;33.36]   145 0.02068966 -1.9191769 0.097049373
#> 2: (33.36;48.06]   829 0.08202654 -0.6210543 0.090991606
#> 3: (48.06;53.88]   523 0.09751434 -0.4290538 0.029414313
#> 4:  (53.88;57.4]   327 0.16207951  0.1521326 0.002853749
#> 5:  (57.4;59.75]   205 0.18536585  0.3170771 0.008241188
#> 6: (59.75;63.94]   288 0.19444444  0.3727526 0.016281449
#> 7:  (63.94;+Inf]   483 0.26915114  0.7908919 0.140152049
```
