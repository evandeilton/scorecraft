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
g <- scr_gains(res)
g[feature == scr_selected(res)[1], .(bin, count, pos_rate, woe, iv)]
#>                      bin count   pos_rate        woe          iv
#>                   <char> <num>      <num>      <num>       <num>
#> 1:      (-Inf;33.360000]   145 0.02068966 -2.0625356 0.106474743
#> 2: (33.360000;48.060000]   829 0.08202654 -0.6204465 0.090911047
#> 3: (48.060000;53.880000]   523 0.09751434 -0.4304742 0.029601646
#> 4: (53.880000;57.400000]   327 0.16207951  0.1518430 0.002841432
#> 5: (57.400000;59.750000]   205 0.18536585  0.3142715 0.008071669
#> 6: (59.750000;63.940000]   288 0.19444444  0.3732935 0.016322061
#> 7:      (63.940000;+Inf]   483 0.26915114  0.7957456 0.142273310
```
