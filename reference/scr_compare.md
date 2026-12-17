# Compare runs across targets

One row per target, with the funnel, the hold-out performance of the
best model (with CI) and the warning signs.

## Usage

``` r
scr_compare(x)
```

## Arguments

- x:

  An object from
  [`scr_run()`](https://evandeilton.github.io/scorecraft/reference/scr_run.md),
  or a named list of `scr_result`.

## Value

A `data.table` with one row per successful target.

## See also

Other portfolio:
[`scr_core()`](https://evandeilton.github.io/scorecraft/reference/scr_core.md),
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
scr_compare(list(default = r1, churn = r2))
#>     target  rows train holdout event_rate candidates triage screening
#>     <char> <int> <int>   <int>      <num>      <int>  <int>     <int>
#> 1: default  4200  2800    1400     0.1425         37     37        22
#> 2:   churn  4200  2800    1400     0.2846         37     34        16
#>    holdout_ok  pool approved max_iv_approved n_iv_suspect best_model    auc
#>         <int> <int>    <int>           <num>        <int>     <char>  <num>
#> 1:         19    15       15           0.385            0     glmnet 0.7462
#> 2:         13    11       11           0.311            0     glmnet 0.7624
#>    auc_lo auc_hi     ks seconds relaxation
#>     <num>  <num>  <num>   <num>     <char>
#> 1: 0.7099 0.7819 0.3773       1       none
#> 2: 0.7368 0.7910 0.3973       1       none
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
