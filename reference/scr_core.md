# Variables that cross several targets

Which variables were approved on how many targets. A stable core across
targets is the best argument in favor of a variable.

## Usage

``` r
scr_core(x, min_targets = 2L)
```

## Arguments

- x:

  An object from
  [`scr_run()`](https://evandeilton.github.io/scorecraft/reference/scr_run.md),
  or a named list of `scr_result`.

- min_targets:

  Minimum number of targets to enter the result.

## Value

A `data.table` with `feature`, `n_targets`, `targets` and `mean_rank`.

## See also

Other portfolio:
[`scr_compare()`](https://evandeilton.github.io/scorecraft/reference/scr_compare.md),
[`scr_run()`](https://evandeilton.github.io/scorecraft/reference/scr_run.md),
[`scr_runset`](https://evandeilton.github.io/scorecraft/reference/scr_runset.md)

## Examples

``` r
cfg <- scr_config(verbose = FALSE, nthread = 1, use_ranger = FALSE,
                  xgb_rounds = 60, n_boot = 20)
r1 <- scr_select(scr_demo, "default", config = cfg, drop = c("id", "churn"),
                  date_col = "ref_date")
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met; control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff): vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp, vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
r2 <- scr_select(scr_demo, "churn", config = cfg, drop = c("id", "default"),
                 date_col = "ref_date")
#> Warning: 5 feature(s) do not meet the binning constraints (see summary columns min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met; control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff): vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp, vl_partial_01__sp.
scr_core(list(default = r1, churn = r2), min_targets = 2)
#>          feature n_targets mean_rank        targets
#>           <char>     <int>     <num>         <char>
#>  1:  vl_score_01         2       2.0 churn, default
#>  2: vl_redundant         2       2.0 churn, default
#>  3:  vl_score_03         2       2.0 churn, default
#>  4:  vl_score_04         2       4.5 churn, default
#>  5:  vl_score_05         2       6.5 churn, default
#>  6:    ds_region         2       7.0 churn, default
#>  7:      vl_late         2       7.0 churn, default
#>  8:  vl_score_06         2       7.0 churn, default
#>  9:  vl_score_07         2       9.5 churn, default
#> 10:   vl_hist_04         2      12.5 churn, default
```
