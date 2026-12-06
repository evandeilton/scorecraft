# Result of a selection

Object returned by
[`scr_select()`](https://evandeilton.github.io/scorecraft/reference/scr_select.md).
The methods below are the supported way of inspecting the result in the
console; to extract data, use the accessors
([`scr_selected()`](https://evandeilton.github.io/scorecraft/reference/scr_selected.md),
[`scr_funnel()`](https://evandeilton.github.io/scorecraft/reference/scr_funnel.md),
[`scr_gains()`](https://evandeilton.github.io/scorecraft/reference/scr_gains.md)).

## Usage

``` r
# S3 method for class 'scr_result'
print(x, ...)

# S3 method for class 'scr_result'
summary(object, ...)

# S3 method for class 'scr_result'
as.data.frame(x, ...)

# S3 method for class 'scr_result'
plot(x, ...)
```

## Arguments

- x, object:

  An `scr_result` object.

- ...:

  Ignored, present for compatibility with the generic.

## Value

[`print()`](https://rdrr.io/r/base/print.html) and
[`plot()`](https://rdrr.io/r/graphics/plot.default.html) return `x`
invisibly; [`summary()`](https://rdrr.io/r/base/summary.html) returns an
`scr_summary` object;
[`as.data.frame()`](https://rdrr.io/r/base/as.data.frame.html) returns
the funnel.

## See also

Other accessors:
[`scr_funnel()`](https://evandeilton.github.io/scorecraft/reference/scr_funnel.md),
[`scr_gains()`](https://evandeilton.github.io/scorecraft/reference/scr_gains.md),
[`scr_leakage()`](https://evandeilton.github.io/scorecraft/reference/scr_leakage.md),
[`scr_score_gains()`](https://evandeilton.github.io/scorecraft/reference/scr_score_gains.md),
[`scr_score_metrics()`](https://evandeilton.github.io/scorecraft/reference/scr_score_metrics.md),
[`scr_selected()`](https://evandeilton.github.io/scorecraft/reference/scr_selected.md)

## Examples

``` r
cfg <- scr_config(verbose = FALSE, nthread = 1, use_ranger = FALSE,
                  xgb_rounds = 60, n_boot = 20)
res <- scr_select(scr_demo, "default", config = cfg, drop = "id",
                  date_col = "ref_date")
res                      # print: the funnel in one screen
#> <scr_result> target "default"
#>   4,200 rows (train 2,800 / hold-out 1,400) | split out-of-time at 2026-05-01
#>   event: 14.25% on train, 14.50% on hold-out | 0.9s
#>   convention: risk (target=1 is the bad case)
#> 
#> Funnel
#>   candidates        38 ############################
#>   1. triage         37 ###########################
#>   2. binning        37 ###########################
#>   3. screening      20 ###############
#>   4. hold-out       16 ############
#>   5. correlation    12 #########
#>   6. consensus      12 #########
#> 
#> Approved: 12
#>    1. vl_score_01                                  IV  0.396  KS 0.267
#>    2. vl_redundant                                 IV  0.180  KS 0.160
#>    3. vl_score_04                                  IV  0.128  KS 0.131
#>    4. ds_band                                      IV  0.081  KS 0.110
#>    5. vl_late                                      IV  0.071  KS 0.120
#>   ... (+7) - scr_selected() for the list
#> 
#> Models (hold-out)
#>   glmnet    AUC 0.7267 [0.6893, 0.7663]  KS 0.3335
#>   xgboost   AUC 0.7294 [0.6859, 0.7716]  KS 0.3540
#>   lightgbm  AUC 0.7206 [0.6782, 0.7615]  KS 0.3410
#> 
#> Warnings
#>   - 3 derived flag(s) outside the deliverable by policy (allow_derived_final)
summary(res)             # full text report
#> # scorecraft - default
#> 
#> - Rows: 4,200 (train 2,800 / hold-out 1,400) - split out-of-time (cut: 2026-05-01)
#> - Event rate: train 14.25% | hold-out 14.50%
#> - Convention (objective = "risk"): target = 1 is the BAD case. Score: more points = lower probability of the event (safer).
#> - Class modeled as the event: `1`
#> - Preset: moderate | seed: 2203 | variables target: 10 to 25 | algorithm: jedi
#> 
#> ## Funnel
#> 
#> | Stage | In | Survived |
#> |---|---:|---:|
#> | 0. Columns in the table | 41 | 38 candidates |
#> | 1. Descriptive triage | 38 | 37 |
#> | 2. Binning | 37 | 37 |
#> | 3. Screening | 37 | 20 |
#> | 4. Hold-out revalidation | 20 | 16 |
#> | 5. Redundancy | 16 | 12 |
#> | 6. Consensus (3 models) | 12 | **12 approved** |
#> 
#> Derived flags created at Stage 1: 7
#> Consensus relaxation: none
#> 
#> ## Models (hold-out)
#> 
#> | Model | AUC | 95% CI | KS | Gini | Votes | Weight | Note |
#> |---|---:|---|---:|---:|---:|---:|---|
#> | glmnet | 0.7267 | [0.6893, 0.7663] | 0.3335 | 0.4535 | 12 | 0.453 |  |
#> | xgboost | 0.7294 | [0.6859, 0.7716] | 0.3540 | 0.4588 | 12 | 0.459 | 58 trees |
#> | lightgbm | 0.7206 | [0.6782, 0.7615] | 0.3410 | 0.4413 | 12 | 0.441 | 60 trees |
#> 
#> ## Approved variables (12)
#> 
#> | # | Variable | Type | Bins | IV train | IV hold-out | KS | PSI | Votes | Score |
#> |---:|---|---|---:|---:|---:|---:|---:|---:|---:|
#> | 1 | vl_score_01 | numeric | 7 | 0.3965 | 0.2862 | 0.2669 | 0.003 | 3 | 1.000 |
#> | 2 | vl_redundant | numeric | 7 | 0.1802 | 0.1146 | 0.1603 | 0.007 | 3 | 0.909 |
#> | 3 | vl_score_04 | numeric | 7 | 0.1276 | 0.1352 | 0.1314 | 0.003 | 3 | 0.818 |
#> | 4 | ds_band | categorical | 4 | 0.0805 | 0.0780 | 0.1101 | 0.001 | 3 | 0.696 |
#> | 5 | vl_late | numeric | 7 | 0.0711 | 0.0641 | 0.1201 | 0.103 | 3 | 0.637 |
#> | 6 | ds_region | categorical | 5 | 0.0846 | 0.0971 | 0.1141 | 0.006 | 3 | 0.576 |
#> | 7 | vl_score_06 | numeric | 7 | 0.0483 | 0.0754 | 0.0943 | 0.003 | 3 | 0.424 |
#> | 8 | vl_score_05 | numeric | 5 | 0.0363 | 0.0289 | 0.0842 | 0.002 | 3 | 0.364 |
#> | 9 | vl_score_07 | numeric | 6 | 0.0505 | 0.0705 | 0.0955 | 0.007 | 3 | 0.302 |
#> | 10 | ds_channel | categorical | 3 | 0.0279 | 0.0438 | 0.0804 | 0.000 | 3 | 0.121 |
#> | 11 | vl_hist_04 | numeric | 3 | 0.0332 | 0.0809 | 0.0732 | 0.005 | 3 | 0.091 |
#> | 12 | vl_score_10 | numeric | 3 | 0.0282 | 0.0432 | 0.0500 | 0.002 | 3 | 0.061 |
#> 
#> ## Derived flags outside the deliverable (3)
#> 
#> They passed every gate but are columns the pipeline creates, not columns of the table (allow_derived_final = FALSE). The MISSING/sentinel state of the source column carries this signal.
#> 
#> | Derived | Source | % sentinel | IV train | IV hold-out | KS |
#> |---|---|---:|---:|---:|---:|
#> | vl_hist_04__sp | vl_hist_04 | 47.6% | 0.0642 | 0.1053 | 0.1262 |
#> | vl_hist_03__sp | vl_hist_03 | 29.0% | 0.0357 | 0.0764 | 0.0881 |
#> | vl_hist_02__sp | vl_hist_02 | 15.0% | 0.0296 | 0.0464 | 0.0647 |
#> 
#> ## Highest IVs failed (for manual review)
#> 
#> | Variable | IV | Stage | Reason |
#> |---|---:|---|---|
#> | vl_score_02 | 0.1748 | 05.correlation | REDUNDANT_WITH:vl_redundant(1.00) |
#> | vl_score_11 | 0.0781 | 04.holdout | IV_DROPS_ON_HOLDOUT;IV_LOW_ON_HOLDOUT |
#> | vl_score_12 | 0.0717 | 04.holdout | IV_DROPS_ON_HOLDOUT |
#> | vl_hist_04__sp | 0.0642 | 05b.derived_excluded |  |
#> | vl_score_03 | 0.0576 | 03.screening | NOT_MONOTONIC |
#> | vl_hist_03__sp | 0.0357 | 05b.derived_excluded |  |
#> | vl_hist_01__sp | 0.0315 | 04.holdout | IV_DROPS_ON_HOLDOUT;IV_LOW_ON_HOLDOUT |
#> | vl_hist_02__sp | 0.0296 | 05b.derived_excluded |  |
#> | vl_hist_03 | 0.0205 | 04.holdout | IV_DROPS_ON_HOLDOUT;IV_LOW_ON_HOLDOUT |
#> | vl_hist_05__sp | 0.0191 | 03.screening | IV_BELOW_MIN |
#> 
head(as.data.frame(res)) # the funnel as a data.frame
#>        feature derived_from        type approved  exit_stage consensus_rank
#> 1  vl_score_01         <NA>     numeric     TRUE 07.approved              1
#> 2 vl_redundant         <NA>     numeric     TRUE 07.approved              2
#> 3  vl_score_04         <NA>     numeric     TRUE 07.approved              3
#> 4      ds_band         <NA> categorical     TRUE 07.approved              4
#> 5      vl_late         <NA>     numeric     TRUE 07.approved              5
#> 6    ds_region         <NA> categorical     TRUE 07.approved              6
#>   consensus_score votes n_bins   total_iv iv_holdout        ks         psi
#> 1       1.0000000     3      7 0.39649591 0.28622340 0.2669136 0.002979283
#> 2       0.9090909     3      7 0.18021640 0.11464995 0.1603279 0.006635318
#> 3       0.8181818     3      7 0.12758455 0.13524382 0.1314365 0.003063543
#> 4       0.6964578     3      4 0.08054551 0.07804157 0.1100565 0.001317467
#> 5       0.6367218     3      7 0.07110010 0.06407538 0.1201400 0.102676704
#> 6       0.5759113     3      5 0.08464808 0.09714339 0.1141337 0.006365199
#>   psi_flag_adjusted iv_suspect triage_reason screen_reason holdout_reason
#> 1            stable      FALSE            OK            OK             OK
#> 2            stable      FALSE            OK            OK             OK
#> 3            stable      FALSE            OK            OK             OK
#> 4            stable      FALSE            OK            OK             OK
#> 5             shift      FALSE            OK            OK             OK
#> 6            stable      FALSE            OK            OK             OK
#>   prune_corr_with
#> 1            <NA>
#> 2            <NA>
#> 3            <NA>
#> 4            <NA>
#> 5            <NA>
#> 6            <NA>
plot(res)
```
