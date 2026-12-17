# Apply the WOE transformation or the scorecard to new data

Materializes in R exactly what the production SQL does: the frozen Stage
1 pre-processing (training median, special-population flags,
`"MISSING"`) followed by the frozen Stage 2 binning and, for a
scorecard, by the points. Nothing is refitted. The two paths, R and SQL,
produce the same numbers, and a test guarantees it.

## Usage

``` r
scr_apply(x, newdata, ...)

# S3 method for class 'scr_result'
scr_apply(
  x,
  newdata,
  features = scr_selected(x),
  what = c("woe", "bin", "both"),
  ...
)

# S3 method for class 'scr_scorecard'
scr_apply(x, newdata, what = c("score", "points", "woe", "all"), ...)

# S3 method for class 'scr_ead'
scr_apply(x, newdata, what = c("all", "ead", "pool"), ...)

# S3 method for class 'scr_lgd'
scr_apply(x, newdata, what = c("pool", "lgd", "all"), ...)

# S3 method for class 'scr_pd'
scr_apply(x, newdata, ...)

# S3 method for class 'scr_study'
scr_apply(x, newdata, score = "score", numbered = TRUE, ...)
```

## Arguments

- x:

  An object from
  [`scr_select()`](https://evandeilton.github.io/scorecraft/reference/scr_select.md)
  (returns WOE/bin of the approved variables), from
  [`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md)
  (returns score and points), or a score study from
  [`scr_bands()`](https://evandeilton.github.io/scorecraft/reference/scr_bands.md)
  or
  [`scr_tiers()`](https://evandeilton.github.io/scorecraft/reference/scr_tiers.md)
  (returns the band or tier of a score).

- newdata:

  New table with the source columns of the requested variables. The
  target column is not needed.

- ...:

  Passed on to the methods.

- features:

  For `scr_result`: which variables to transform. Defaults to the
  approved ones.

- what:

  For `scr_result`: `"woe"`, `"bin"` or `"both"`. For `scr_scorecard`:
  `"score"`, `"points"`, `"woe"` or `"all"`. For `scr_lgd`: `"pool"`
  (pool and pool LGDs), `"lgd"` (adds the predicted LGD) or `"all"`
  (adds the cure probability and the severity). For `scr_ead`: `"all"`
  (default), `"ead"` (pool, measure, applied CCF, predicted EAD and the
  floor flag) or `"pool"` (pool and measure).

- score:

  For `scr_study`: name of the score column of `newdata`. `newdata` may
  also be a numeric vector of scores.

- numbered:

  For a tiers study: `TRUE` (default) returns the tier labels with their
  order in front (`"01.very high"`), `FALSE` the plain labels. Band
  labels are intervals and never get a prefix.

## Value

A `data.table` with one row per row of `newdata`.

## Output columns

For `scr_result`: `<f>_woe` and/or `<f>_bin` per variable. For
`scr_scorecard`, `"score"` gives `link` (logit), `prob` (model
probability), `score` (exact, `a + b * logit`) and `score_points` (base
plus the whole points per bin); `"points"` gives `score`, `score_points`
and `<f>_points`; `"woe"` gives `link`, `score` and `<f>_woe`; `"all"`
gives everything.

## IRB models

`scr_pd` returns `score`, `score_points`, `grade`, `pd` (calibrated
individual PD), `pd_be` and `pd_final` of the grade. `scr_lgd` returns
`pool`, `lgd_lra`, `lgd_dt`, `lgd_final` and, with `what`, `p_cure`,
`severity` and `lgd_pred`. `scr_ead` returns `pool`, `measure`,
`utilisation`, `undrawn`, `ccf_applied`, `ead_model`, `ead_floor`,
`ead_predicted` and `ead_floor_binding`; the predicted EAD is never
below the drawn amount.
[`scr_capital()`](https://evandeilton.github.io/scorecraft/reference/scr_capital.md)
reads `pd_final`, `lgd_final` and `ead_predicted` from these outputs in
its list form.

## Score studies

For a score study
([`scr_bands()`](https://evandeilton.github.io/scorecraft/reference/scr_bands.md),
[`scr_tiers()`](https://evandeilton.github.io/scorecraft/reference/scr_tiers.md)),
`newdata` is returned (as a copy) with `tier`, the band or tier number,
and `tier_label`. The intervals are left-closed: `score >= cut` is the
upper side, and a missing score gives a missing tier.

The labels of a tiers study carry their order, `"01."` for the tier with
the highest event rate (the first row of the tiers table) down to the
tier with the lowest, so they sort from the event-richest tier under any
objective and direction; `tier` is unchanged and still rises with the
event rate. The result joins to the `tier_label` column of the tiers
table. `numbered = FALSE` returns the plain labels (its `label` column).

## See also

Other production:
[`predict.scr_align()`](https://evandeilton.github.io/scorecraft/reference/predict.scr_align.md),
[`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md),
[`scr_monitor()`](https://evandeilton.github.io/scorecraft/reference/scr_monitor.md),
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
new <- head(scr_demo, 50)
str(scr_apply(res, new)[, 1:3])
#> Classes ‘data.table’ and 'data.frame':   50 obs. of  3 variables:
#>  $ vl_score_01_woe : num  0.791 -0.621 0.152 0.152 0.152 ...
#>  $ vl_redundant_woe: num  0.508 -0.819 -0.819 0.345 0.79 ...
#>  $ vl_score_03_woe : num  -0.6037 -0.0684 0.6082 -0.0684 -0.0684 ...
#>  - attr(*, ".internal.selfref")=<pointer: 0x55e6de66e570> 
sc <- scr_scorecard(res)
head(scr_apply(sc, new))
#>          link        prob    score score_points
#>         <num>       <num>    <num>        <num>
#> 1: -3.1058636 0.042866035 574.7757          575
#> 2: -3.0465301 0.045367517 573.1302          574
#> 3: -1.1149555 0.246948186 519.5645          521
#> 4: -0.6220422 0.349317122 505.8953          505
#> 5: -0.8648358 0.296329994 512.6283          511
#> 6: -4.6797189 0.009196266 618.4212          618
head(scr_apply(sc, new, what = "points"))
#>       score score_points vl_score_01_points vl_redundant_points
#>       <num>        <num>              <num>               <num>
#> 1: 574.7757          575                -26                 -15
#> 2: 573.1302          574                 21                  24
#> 3: 519.5645          521                 -5                  24
#> 4: 505.8953          505                 -5                 -10
#> 5: 512.6283          511                 -5                 -23
#> 6: 618.4212          618                 21                   7
#>    vl_score_03_points vl_score_04_points ds_band_points ds_region_points
#>                 <num>              <num>          <num>            <num>
#> 1:                 20                 30              3                5
#> 2:                  2                 -9             -1                0
#> 3:                -20                  3              3               11
#> 4:                  2                  3            -14              -15
#> 5:                  2                  3             -1                0
#> 6:                  2                 10             16                5
#>    vl_late_points vl_score_06_points vl_score_05_points vl_score_07_points
#>             <num>              <num>              <num>              <num>
#> 1:              5                 -4                -11                 14
#> 2:             -5                  5                 -3                  1
#> 3:            -14                  5                 -3                 -8
#> 4:             -5                 -4                 -3                  6
#> 5:              5                 10                -11                  6
#> 6:              5                -15                  8                 14
#>    vl_score_10_points vl_score_09_points vl_score_08_points ds_channel_points
#>                 <num>              <num>              <num>             <num>
#> 1:                  1                  7                  1                 9
#> 2:                  7                  0                  1                -5
#> 3:                  1                 -8                -12                -5
#> 4:                  7                 -4                  2                 9
#> 5:                  1                 -4                -12                 4
#> 6:                  7                 -8                  1                 9
#>    vl_hist_04_points
#>                <num>
#> 1:                -3
#> 2:                -3
#> 3:                10
#> 4:                -3
#> 5:                -3
#> 6:                -3
```
