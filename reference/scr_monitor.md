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
#>   2026-01-01        700      553.7   0.0111 stable       0.0302 stable  
#>   2026-02-01        700      556.8   0.0048 stable       0.0302 stable  
#>   2026-03-01        700      554.1   0.0069 stable       0.0302 stable  
#>   2026-04-01        700      555.9   0.0105 stable       0.0302 stable  
#>   2026-05-01        700      554.5   0.0097 stable       0.0302 stable  
#>   2026-06-01        700      556.5   0.0206 stable       0.0302 stable  
#>   largest points shifts (variable @ period):
#>     vl_late                      2026-06-01   CSI 0.4188  shift +1.84 pts
#>     vl_score_01                  2026-06-01   CSI 0.0125  shift -1.28 pts
#>     vl_score_04                  2026-02-01   CSI 0.0181  shift +0.97 pts
#>     vl_score_01                  2026-04-01   CSI 0.0035  shift +0.88 pts
#>     vl_score_01                  2026-02-01   CSI 0.0055  shift -0.88 pts
#>   performance by vintage:
#>     2026-01-01   n 700     event  14.14%  AUC 0.8355 [0.8073, 0.8719]  KS 0.5338  (insufficient events)
#>     2026-02-01   n 700     event  14.57%  AUC 0.8328 [0.7969, 0.8641]  KS 0.5299
#>     2026-03-01   n 700     event  13.71%  AUC 0.7850 [0.7356, 0.8183]  KS 0.4558  (insufficient events)
#>     2026-04-01   n 700     event  14.57%  AUC 0.8167 [0.7692, 0.8528]  KS 0.4934
#>     2026-05-01   n 700     event  14.00%  AUC 0.7659 [0.7173, 0.8084]  KS 0.4058  (insufficient events)
#>     2026-06-01   n 700     event  15.00%  AUC 0.7376 [0.6967, 0.7745]  KS 0.3742
mo$psi
#>        period     n mean_score         psi flag_fixed   critical flag_adjusted
#>        <char> <int>      <num>       <num>     <char>      <num>        <char>
#> 1: 2026-01-01   700   553.7473 0.011053046     stable 0.03021246        stable
#> 2: 2026-02-01   700   556.7648 0.004750170     stable 0.03021246        stable
#> 3: 2026-03-01   700   554.1368 0.006857274     stable 0.03021246        stable
#> 4: 2026-04-01   700   555.8653 0.010491270     stable 0.03021246        stable
#> 5: 2026-05-01   700   554.5098 0.009729147     stable 0.03021246        stable
#> 6: 2026-06-01   700   556.4504 0.020622426     stable 0.03021246        stable
head(mo$csi)
#>        period     variable     n         csi flag_fixed   critical
#>        <char>       <char> <int>       <num>     <char>      <num>
#> 1: 2026-01-01  vl_score_01   700 0.002086793     stable 0.02248498
#> 2: 2026-01-01 vl_redundant   700 0.002680028     stable 0.02248498
#> 3: 2026-01-01  vl_score_03   700 0.001469823     stable 0.02248498
#> 4: 2026-01-01  vl_score_04   700 0.004580081     stable 0.02248498
#> 5: 2026-01-01      ds_band   700 0.002128715     stable 0.01395487
#> 6: 2026-01-01    ds_region   700 0.005328940     stable 0.01694237
#>    flag_adjusted points_shift
#>           <char>        <num>
#> 1:        stable  -0.08535714
#> 2:        stable  -0.28071429
#> 3:        stable   0.08678571
#> 4:        stable  -0.21500000
#> 5:        stable   0.15964286
#> 6:        stable  -0.09214286
```
