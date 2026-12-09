# Stages 3 and 4: multi-strategy selection and consensus

Trains the classifiers enabled in the configuration on the WOE columns
of the eligible pool, measures each on the hold-out (AUC/KS/Gini with a
bootstrap CI) and combines the votes:

## Usage

``` r
scr_model(bins, config = scr_config())
```

## Arguments

- bins:

  An object from
  [`scr_bin()`](https://evandeilton.github.io/scorecraft/reference/scr_bin.md).

- config:

  An object from
  [`scr_config()`](https://evandeilton.github.io/scorecraft/reference/scr_config.md).

## Value

An `scr_models` object with `votes` (one row per model and feature),
`metrics` (one row per model, with CI), `consensus` (`table`,
`selected`, `meta`) and the originating `bins`.

## Details


    consensus_score = mean of the importance rank percentiles, weighted by the
                      hold-out Gini of each model
    votes           = how many models elected the feature (top-K, or non-zero
                      coefficient in the elastic net)

The final cut respects `[target_min, target_max]`. If the strict
consensus does not reach `target_min`, relaxation happens in **named**,
recorded steps (`min_votes` reduced; completed by score), never
resurrecting a feature failed by an earlier gate.

## See also

Other stages:
[`scr_align()`](https://evandeilton.github.io/scorecraft/reference/scr_align.md),
[`scr_bin()`](https://evandeilton.github.io/scorecraft/reference/scr_bin.md),
[`scr_cutoff()`](https://evandeilton.github.io/scorecraft/reference/scr_cutoff.md),
[`scr_reject()`](https://evandeilton.github.io/scorecraft/reference/scr_reject.md),
[`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md),
[`scr_select()`](https://evandeilton.github.io/scorecraft/reference/scr_select.md),
[`scr_split()`](https://evandeilton.github.io/scorecraft/reference/scr_split.md),
[`scr_strategy()`](https://evandeilton.github.io/scorecraft/reference/scr_strategy.md),
[`scr_triage()`](https://evandeilton.github.io/scorecraft/reference/scr_triage.md)

## Examples

``` r
cfg <- scr_config(verbose = FALSE, nthread = 1, use_ranger = FALSE,
                  xgb_rounds = 60, n_boot = 20)
sp <- scr_split(scr_demo, "default", date_col = "ref_date", drop = "id")
#>   OOT: 4 period(s) in train, 2 in hold-out (hold-out starts at 2026-05-01, 33.3% of rows)
md <- scr_model(scr_bin(scr_triage(sp, cfg), cfg), cfg)
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met; control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff): vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp, vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
md
#> <scr_models> 3 model(s) | pool 12 | approved 12 | relaxation: none
#>   glmnet    AUC 0.7267 [0.6889, 0.7663]  KS 0.3357  votes 12
#>   xgboost   AUC 0.7298 [0.6889, 0.7712]  KS 0.3535  votes 12
#>   lightgbm  AUC 0.7236 [0.6810, 0.7642]  KS 0.3440  votes 12
md$consensus$selected
#>  [1] "vl_score_01"  "vl_redundant" "vl_score_04"  "ds_band"      "vl_late"     
#>  [6] "ds_region"    "vl_score_06"  "vl_score_05"  "vl_score_07"  "ds_channel"  
#> [11] "vl_hist_04"   "vl_score_10" 
```
