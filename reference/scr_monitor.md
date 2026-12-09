# Monitor the scorecard on new data

Recomputes, per period of `date_col` (or for the whole data), the score
PSI against train with frozen bands, the CSI of every variable with
frozen bins plus the signed points shift and, when the target is
present, the performance by vintage (event rate, AUC/KS/Gini with CI).
Always reports both thresholds (fixed and n-adjusted). Schedules
nothing: the analyst calls it when needed.

## Usage

``` r
scr_monitor(
  x,
  newdata,
  date_col = NULL,
  target = NULL,
  alpha = NULL,
  n_boot = NULL,
  plan = NULL
)
```

## Arguments

- x:

  An object from
  [`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md).

- newdata:

  New table with the source columns.

- date_col:

  Period column. `NULL` treats `newdata` as a single period. Rows with a
  missing date form a period of their own (`NA`, last).

- target:

  Target column in `newdata`, for the performance by vintage. `NULL`
  skips it.

- alpha:

  Level of the adjusted threshold. `NULL` (default) takes it from the
  plan.

- n_boot:

  CI resamples per vintage. `NULL` uses the configuration.

- plan:

  The monitoring contract: `NULL` (default) uses the plan stored in the
  scorecard
  ([`scr_monitoring_plan()`](https://evandeilton.github.io/scorecraft/reference/scr_monitoring_plan.md));
  otherwise an `item`/`value` table, or the path of a strategy workbook
  written by
  [`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md),
  whose `Monitoring_Plan` sheet is read. The fixed thresholds of the PSI
  and CSI flags, the alpha of the adjusted threshold and
  `min_events_per_period` come from it.

## Value

An `scr_monitor` object with `psi` (score, per period), `csi` (per
variable and period), `vintage` (or `NULL`; `status` says
`"insufficient"` when a period has fewer events than the plan requires)
and `plan` (the contract actually used).

## See also

Other production:
[`predict.scr_align()`](https://evandeilton.github.io/scorecraft/reference/predict.scr_align.md),
[`scr_apply()`](https://evandeilton.github.io/scorecraft/reference/scr_apply.md),
[`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md),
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
sc <- scr_scorecard(res)
mo <- scr_monitor(sc, scr_demo, date_col = "ref_date", target = "default")
mo
#> <scr_monitor> target "default" | 6 period(s) | plan: PSI 0.1/0.25, CSI 0.1/0.25, alpha 0.05, min events 100
#>   period              n      score      PSI fixed      critical adj.    
#>   2026-01-01        700      550.9   0.0072 stable       0.0302 stable  
#>   2026-02-01        700      552.2   0.0112 stable       0.0302 stable  
#>   2026-03-01        700      551.6   0.0061 stable       0.0302 stable  
#>   2026-04-01        700      552.5   0.0113 stable       0.0302 stable  
#>   2026-05-01        700      551.9   0.0305 stable       0.0302 shift   
#>   2026-06-01        700      553.3   0.0159 stable       0.0302 stable  
#>   largest points shifts (variable @ period):
#>     vl_late                      2026-06-01   CSI 0.4188  shift +1.86 pts
#>     vl_score_01                  2026-06-01   CSI 0.0125  shift -1.25 pts
#>     vl_score_04                  2026-02-01   CSI 0.0181  shift +0.90 pts
#>     vl_score_01                  2026-04-01   CSI 0.0035  shift +0.86 pts
#>     vl_score_01                  2026-02-01   CSI 0.0055  shift -0.83 pts
#>   performance by vintage:
#>     2026-01-01   n 700     event  14.14%  AUC 0.8159 [0.7890, 0.8584]  KS 0.4943  (insufficient events)
#>     2026-02-01   n 700     event  14.57%  AUC 0.8042 [0.7678, 0.8417]  KS 0.4872
#>     2026-03-01   n 700     event  13.71%  AUC 0.7695 [0.7182, 0.7995]  KS 0.4365  (insufficient events)
#>     2026-04-01   n 700     event  14.57%  AUC 0.7845 [0.7362, 0.8244]  KS 0.4553
#>     2026-05-01   n 700     event  14.00%  AUC 0.7388 [0.6995, 0.7829]  KS 0.3657  (insufficient events)
#>     2026-06-01   n 700     event  15.00%  AUC 0.7266 [0.6856, 0.7513]  KS 0.3681
mo$psi
#>        period     n mean_score         psi flag_fixed   critical flag_adjusted
#>        <char> <int>      <num>       <num>     <char>      <num>        <char>
#> 1: 2026-01-01   700   550.9452 0.007169516     stable 0.03021246        stable
#> 2: 2026-02-01   700   552.2015 0.011215217     stable 0.03021246        stable
#> 3: 2026-03-01   700   551.5666 0.006051188     stable 0.03021246        stable
#> 4: 2026-04-01   700   552.5149 0.011326868     stable 0.03021246        stable
#> 5: 2026-05-01   700   551.9383 0.030527429     stable 0.03021246         shift
#> 6: 2026-06-01   700   553.2533 0.015877222     stable 0.03021246        stable
head(mo$csi)
#>        period     variable     n         csi flag_fixed   critical
#>        <char>       <char> <int>       <num>     <char>      <num>
#> 1: 2026-01-01  vl_score_01   700 0.002086793     stable 0.02248498
#> 2: 2026-01-01 vl_redundant   700 0.002680028     stable 0.02248498
#> 3: 2026-01-01  vl_score_04   700 0.004580081     stable 0.02248498
#> 4: 2026-01-01      ds_band   700 0.002128715     stable 0.01395487
#> 5: 2026-01-01      vl_late   700 0.006813002     stable 0.02248498
#> 6: 2026-01-01    ds_region   700 0.005328940     stable 0.01694237
#>    flag_adjusted points_shift
#>           <char>        <num>
#> 1:        stable  -0.09535714
#> 2:        stable  -0.25928571
#> 3:        stable  -0.18142857
#> 4:        stable   0.12678571
#> 5:        stable   0.51714286
#> 6:        stable  -0.06857143
```
