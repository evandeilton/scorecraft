# Select variables for the scorecard

Shortcut that chains
[`scr_split()`](https://evandeilton.github.io/scorecraft/reference/scr_split.md),
[`scr_triage()`](https://evandeilton.github.io/scorecraft/reference/scr_triage.md),
[`scr_bin()`](https://evandeilton.github.io/scorecraft/reference/scr_bin.md)
and
[`scr_model()`](https://evandeilton.github.io/scorecraft/reference/scr_model.md)
on a table and a binary target, and returns an object with the
shortlist, the complete audit funnel, the gains table and the production
SQL of the approved variables. Every stage remains callable on its own
for whoever wants more control (hybrid interface).

## Usage

``` r
scr_select(
  data,
  target,
  config = scr_config(),
  drop = character(),
  date_col = config$oot_date_col,
  event_level = NULL,
  export = NULL,
  copy = TRUE
)
```

## Arguments

- data:

  A `data.frame` or `data.table` with the target, the candidates and, if
  any, the date column of the out-of-time cut.

- target:

  Name of the target column (0/1, logical, or a two-level
  factor/character).

- config:

  An object from
  [`scr_config()`](https://evandeilton.github.io/scorecraft/reference/scr_config.md).

- drop:

  Columns that are never candidates. They stay in the funnel as
  `00.config`.

- date_col:

  Date column of the out-of-time cut. Defaults to `config$oot_date_col`.

- event_level:

  Which target value counts as the event; see
  [`scr_split()`](https://evandeilton.github.io/scorecraft/reference/scr_split.md).

- export:

  Directory to write the deliverables to. `NULL` (default) writes
  nothing; use
  [`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md)
  later.

- copy:

  If `TRUE` (default), works on a copy of `data`.

## Value

An object of class `scr_result`. Read it with
[`scr_selected()`](https://evandeilton.github.io/scorecraft/reference/scr_selected.md),
[`scr_funnel()`](https://evandeilton.github.io/scorecraft/reference/scr_funnel.md),
[`scr_gains()`](https://evandeilton.github.io/scorecraft/reference/scr_gains.md),
[`scr_sql()`](https://evandeilton.github.io/scorecraft/reference/scr_sql.md),
[`scr_leakage()`](https://evandeilton.github.io/scorecraft/reference/scr_leakage.md)
and [`summary()`](https://rdrr.io/r/base/summary.html); continue with
[`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md);
write it with
[`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md).

## Reproducibility

With the same `data`, the same `target` and the same `config$seed`, the
result is identical with one or several `nthread`: the seed governs the
random split, the cross-validation, the classifier subsample, the trees
and the bootstrap, and the binning is deterministic per column.

## See also

[`scr_run()`](https://evandeilton.github.io/scorecraft/reference/scr_run.md)
for several targets straight from the database,
[`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md)
for the next step.

Other stages:
[`scr_align()`](https://evandeilton.github.io/scorecraft/reference/scr_align.md),
[`scr_bin()`](https://evandeilton.github.io/scorecraft/reference/scr_bin.md),
[`scr_cutoff()`](https://evandeilton.github.io/scorecraft/reference/scr_cutoff.md),
[`scr_model()`](https://evandeilton.github.io/scorecraft/reference/scr_model.md),
[`scr_reject()`](https://evandeilton.github.io/scorecraft/reference/scr_reject.md),
[`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md),
[`scr_split()`](https://evandeilton.github.io/scorecraft/reference/scr_split.md),
[`scr_strategy()`](https://evandeilton.github.io/scorecraft/reference/scr_strategy.md),
[`scr_triage()`](https://evandeilton.github.io/scorecraft/reference/scr_triage.md)

## Examples

``` r
cfg <- scr_config(verbose = FALSE, nthread = 1, use_ranger = FALSE,
                  xgb_rounds = 60, n_boot = 20)
res <- scr_select(scr_demo, "default", config = cfg, drop = "id",
                  date_col = "ref_date")
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met; control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff): vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp, vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
res
#> <scr_result> target "default"
#>   4,200 rows (train 2,800 / hold-out 1,400) | split out-of-time at 2026-05-01
#>   event: 14.25% on train, 14.50% on hold-out | 1.0s
#>   convention: risk (target=1 is the bad case)
#> 
#> Funnel
#>   candidates        38 ############################
#>   1. triage         37 ###########################
#>   2. binning        37 ###########################
#>   3. screening      22 ################
#>   4. hold-out       19 ##############
#>   5. correlation    15 ###########
#>   6. consensus      15 ###########
#> 
#> Approved: 15
#>    1. vl_score_01                                  IV  0.385  KS 0.267
#>    2. vl_redundant                                 IV  0.179  KS 0.160
#>    3. vl_score_03                                  IV  0.128  KS 0.133
#>    4. vl_score_04                                  IV  0.125  KS 0.131
#>    5. ds_band                                      IV  0.080  KS 0.110
#>   ... (+10) - scr_selected() for the list
#> 
#> Models (hold-out)
#>   glmnet    AUC 0.7462 [0.7099, 0.7819]  KS 0.3773
#>   xgboost   AUC 0.7362 [0.7054, 0.7757]  KS 0.3506
#>   lightgbm  AUC 0.7334 [0.7002, 0.7714]  KS 0.3655
#> 
#> Warnings
#>   - 3 derived flag(s) outside the deliverable by policy (allow_derived_final)
scr_selected(res)
#>  [1] "vl_score_01"  "vl_redundant" "vl_score_03"  "vl_score_04"  "ds_band"     
#>  [6] "ds_region"    "vl_late"      "vl_score_06"  "vl_score_05"  "vl_score_07" 
#> [11] "vl_score_10"  "vl_score_09"  "vl_score_08"  "ds_channel"   "vl_hist_04"  
head(scr_funnel(res, only_selected = TRUE))
#>         feature derived_from        type approved  exit_stage consensus_rank
#>          <char>       <char>      <char>   <lgcl>      <char>          <int>
#> 1:  vl_score_01         <NA>     numeric     TRUE 07.approved              1
#> 2: vl_redundant         <NA>     numeric     TRUE 07.approved              2
#> 3:  vl_score_03         <NA>     numeric     TRUE 07.approved              3
#> 4:  vl_score_04         <NA>     numeric     TRUE 07.approved              4
#> 5:      ds_band         <NA> categorical     TRUE 07.approved              5
#> 6:    ds_region         <NA> categorical     TRUE 07.approved              6
#>    consensus_score votes n_bins   total_iv iv_holdout        ks         psi
#>              <num> <int>  <int>      <num>      <num>     <num>       <num>
#> 1:       1.0000000     3      7 0.38498373 0.28622340 0.2669136 0.002979283
#> 2:       0.9285714     3      7 0.17892419 0.11464995 0.1603279 0.006635318
#> 3:       0.8571429     3      7 0.12780482 0.09368258 0.1325325 0.007906538
#> 4:       0.7857143     3      7 0.12534567 0.13524382 0.1314365 0.003063543
#> 5:       0.7142857     3      4 0.07980052 0.07804157 0.1100565 0.001317467
#> 6:       0.6192870     3      5 0.08497314 0.09714339 0.1141337 0.006365199
#>    psi_flag_adjusted iv_suspect triage_reason screen_reason holdout_reason
#>               <char>     <lgcl>        <char>        <char>         <char>
#> 1:            stable      FALSE            OK            OK             OK
#> 2:            stable      FALSE            OK            OK             OK
#> 3:            stable      FALSE            OK            OK             OK
#> 4:            stable      FALSE            OK            OK             OK
#> 5:            stable      FALSE            OK            OK             OK
#> 6:            stable      FALSE            OK            OK             OK
#>    prune_corr_with
#>             <char>
#> 1:            <NA>
#> 2:            <NA>
#> 3:            <NA>
#> 4:            <NA>
#> 5:            <NA>
#> 6:            <NA>
```
