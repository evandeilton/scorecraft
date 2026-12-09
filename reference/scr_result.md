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
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met; control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff): vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp, vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
res                      # print: the funnel in one screen
#> <scr_result> target "default"
#>   4,200 rows (train 2,800 / hold-out 1,400) | split out-of-time at 2026-05-01
#>   event: 14.25% on train, 14.50% on hold-out | 0.5s
#>   convention: risk (target=1 is the bad case)
#> 
#> Funnel
#>   candidates        38 ############################
#>   1. triage         37 ###########################
#>   2. binning        37 ###########################
#>   3. screening      19 ##############
#>   4. hold-out       16 ############
#>   5. correlation    12 #########
#>   6. consensus      12 #########
#> 
#> Approved: 12
#>    1. vl_score_01                                  IV  0.385  KS 0.267
#>    2. vl_redundant                                 IV  0.179  KS 0.160
#>    3. vl_score_04                                  IV  0.125  KS 0.131
#>    4. ds_band                                      IV  0.080  KS 0.110
#>    5. vl_late                                      IV  0.070  KS 0.120
#>   ... (+7) - scr_selected() for the list
#> 
#> Models (hold-out)
#>   glmnet    AUC 0.7267 [0.6889, 0.7663]  KS 0.3357
#>   xgboost   AUC 0.7298 [0.6889, 0.7712]  KS 0.3535
#>   lightgbm  AUC 0.7236 [0.6810, 0.7642]  KS 0.3440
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
#> | 3. Screening | 37 | 19 |
#> | 4. Hold-out revalidation | 19 | 16 |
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
#> | glmnet | 0.7267 | [0.6889, 0.7663] | 0.3357 | 0.4533 | 12 | 0.453 |  |
#> | xgboost | 0.7298 | [0.6889, 0.7712] | 0.3535 | 0.4597 | 12 | 0.460 | 60 trees |
#> | lightgbm | 0.7236 | [0.6810, 0.7642] | 0.3440 | 0.4472 | 12 | 0.447 | 53 trees |
#> 
#> ## Approved variables (12)
#> 
#> | # | Variable | Type | Bins | IV train | IV hold-out | KS | PSI | Votes | Score |
#> |---:|---|---|---:|---:|---:|---:|---:|---:|---:|
#> | 1 | vl_score_01 | numeric | 7 | 0.3850 | 0.2862 | 0.2669 | 0.003 | 3 | 1.000 |
#> | 2 | vl_redundant | numeric | 7 | 0.1789 | 0.1146 | 0.1603 | 0.007 | 3 | 0.909 |
#> | 3 | vl_score_04 | numeric | 7 | 0.1253 | 0.1352 | 0.1314 | 0.003 | 3 | 0.818 |
#> | 4 | ds_band | categorical | 4 | 0.0798 | 0.0780 | 0.1101 | 0.001 | 3 | 0.697 |
#> | 5 | vl_late | numeric | 7 | 0.0697 | 0.0641 | 0.1201 | 0.103 | 3 | 0.607 |
#> | 6 | ds_region | categorical | 5 | 0.0850 | 0.0971 | 0.1141 | 0.006 | 3 | 0.606 |
#> | 7 | vl_score_06 | numeric | 7 | 0.0487 | 0.0754 | 0.0943 | 0.003 | 3 | 0.424 |
#> | 8 | vl_score_05 | numeric | 5 | 0.0376 | 0.0289 | 0.0842 | 0.002 | 3 | 0.334 |
#> | 9 | vl_score_07 | numeric | 6 | 0.0486 | 0.0705 | 0.0955 | 0.007 | 3 | 0.303 |
#> | 10 | ds_channel | categorical | 3 | 0.0273 | 0.0438 | 0.0804 | 0.000 | 3 | 0.151 |
#> | 11 | vl_hist_04 | numeric | 3 | 0.0311 | 0.0809 | 0.0732 | 0.005 | 3 | 0.091 |
#> | 12 | vl_score_10 | numeric | 3 | 0.0294 | 0.0432 | 0.0500 | 0.002 | 3 | 0.061 |
#> 
#> ## Derived flags outside the deliverable (3)
#> 
#> They passed every gate but are columns the pipeline creates, not columns of the table (allow_derived_final = FALSE). The MISSING/sentinel state of the source column carries this signal.
#> 
#> | Derived | Source | % sentinel | IV train | IV hold-out | KS |
#> |---|---|---:|---:|---:|---:|
#> | vl_hist_04__sp | vl_hist_04 | 47.6% | 0.0640 | 0.1053 | 0.1262 |
#> | vl_hist_03__sp | vl_hist_03 | 29.0% | 0.0359 | 0.0764 | 0.0881 |
#> | vl_hist_02__sp | vl_hist_02 | 15.0% | 0.0300 | 0.0464 | 0.0647 |
#> 
#> ## Highest IVs failed (for manual review)
#> 
#> | Variable | IV | Stage | Reason |
#> |---|---:|---|---|
#> | vl_score_02 | 0.1722 | 05.correlation | REDUNDANT_WITH:vl_redundant(1.00) |
#> | vl_score_11 | 0.0744 | 04.holdout | IV_DROPS_ON_HOLDOUT;IV_LOW_ON_HOLDOUT |
#> | vl_score_12 | 0.0708 | 04.holdout | IV_DROPS_ON_HOLDOUT |
#> | vl_hist_04__sp | 0.0640 | 05b.derived_excluded |  |
#> | vl_score_03 | 0.0593 | 03.screening | NOT_MONOTONIC |
#> | vl_hist_03__sp | 0.0359 | 05b.derived_excluded |  |
#> | vl_hist_01__sp | 0.0325 | 04.holdout | IV_DROPS_ON_HOLDOUT;IV_LOW_ON_HOLDOUT |
#> | vl_hist_02__sp | 0.0300 | 05b.derived_excluded |  |
#> | vl_hist_03 | 0.0196 | 03.screening | IV_BELOW_MIN; IV_DROPS_ON_HOLDOUT;IV_LOW_ON_HOLDOUT |
#> | vl_noise_03 | 0.0184 | 03.screening | IV_BELOW_MIN; IV_LOW_ON_HOLDOUT |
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
#> 1       1.0000000     3      7 0.38498373 0.28622340 0.2669136 0.002979283
#> 2       0.9090909     3      7 0.17892419 0.11464995 0.1603279 0.006635318
#> 3       0.8181818     3      7 0.12534567 0.13524382 0.1314365 0.003063543
#> 4       0.6965509     3      4 0.07980052 0.07804157 0.1100565 0.001317467
#> 5       0.6068982     3      7 0.06973088 0.06407538 0.1201400 0.102676704
#> 6       0.6056418     3      5 0.08497314 0.09714339 0.1141337 0.006365199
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
