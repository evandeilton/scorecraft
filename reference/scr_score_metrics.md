# Score metrics per sample, with CI

`n`, events, AUC, KS and Gini of the scorecard score on train and
hold-out, with a bootstrap confidence interval and the direction used:
the AUC is always reported above 0.5 when the score ranks correctly in
its own direction.

## Usage

``` r
scr_score_metrics(x)
```

## Arguments

- x:

  An object from
  [`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md).

## Value

A `data.table` with one row per sample.

## See also

Other accessors:
[`scr_funnel()`](https://evandeilton.github.io/scorecraft/reference/scr_funnel.md),
[`scr_gains()`](https://evandeilton.github.io/scorecraft/reference/scr_gains.md),
[`scr_leakage()`](https://evandeilton.github.io/scorecraft/reference/scr_leakage.md),
[`scr_result`](https://evandeilton.github.io/scorecraft/reference/scr_result.md),
[`scr_score_gains()`](https://evandeilton.github.io/scorecraft/reference/scr_score_gains.md),
[`scr_selected()`](https://evandeilton.github.io/scorecraft/reference/scr_selected.md)

## Examples

``` r
cfg <- scr_config(verbose = FALSE, nthread = 1, use_ranger = FALSE,
                  xgb_rounds = 60, n_boot = 20)
res <- scr_select(scr_demo, "default", config = cfg, drop = "id",
                  date_col = "ref_date")
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met; control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff): vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp, vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
sc <- scr_scorecard(res)
scr_score_metrics(sc)
#> Index: <sample>
#>     sample       direction     n events       auc    auc_lo    auc_hi        ks
#>     <char>          <char> <int>  <int>     <num>     <num>     <num>     <num>
#> 1:   train higher_is_safer  2800    399 0.7934946 0.7804642 0.8149768 0.4497395
#> 2: holdout higher_is_safer  1400    203 0.7322699 0.6984546 0.7706939 0.3554864
#>        ks_lo     ks_hi      gini   gini_lo   gini_hi n_boot level
#>        <num>     <num>     <num>     <num>     <num>  <int> <num>
#> 1: 0.4304692 0.4985434 0.5869891 0.5609285 0.6299536     20  0.95
#> 2: 0.3326772 0.4394326 0.4645398 0.3969091 0.5413877     20  0.95
```
