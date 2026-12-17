# Stages 4 and 5: points scorecard, aligned to the declared scale

Fits a logistic regression on the WOE columns of the shortlist, checks
the sign of the coefficients, aligns the logit to the declared scale
with
[`scr_align()`](https://evandeilton.github.io/scorecraft/reference/scr_align.md)
(always) and distributes the points per bin. Measures the score on train
and hold-out with a bootstrap CI (always), builds the gains with bands
**frozen on train**, the score PSI and the CSI per variable (fixed and
n-adjusted thresholds), the calibration and the rank-order diagnostics
(a one-sided Fisher exact test of each band against the previous,
riskier one). Optionally fits a tree challenger on the same WOE columns,
aligned to the same scale, with an explicit
`supports_scorecard = FALSE`: it compares, it never produces points or
reason codes.

## Usage

``` r
scr_scorecard(
  x,
  features = NULL,
  base_score = NULL,
  base_odds = NULL,
  pdo = NULL,
  direction = NULL,
  align_method = NULL,
  challenger = NULL,
  points_style = NULL,
  n_boot = NULL,
  seed = NULL
)
```

## Arguments

- x:

  An object from
  [`scr_select()`](https://evandeilton.github.io/scorecraft/reference/scr_select.md).

- features:

  Variables of the scorecard. Defaults to
  [`scr_selected()`](https://evandeilton.github.io/scorecraft/reference/scr_selected.md).

- base_score, base_odds, pdo, direction:

  The scale; `NULL` uses the configuration of `x`. See
  [`scr_config()`](https://evandeilton.github.io/scorecraft/reference/scr_config.md)
  and
  [`scr_align()`](https://evandeilton.github.io/scorecraft/reference/scr_align.md).

- align_method:

  `"regression"` or `"direct"`; `NULL` uses the configuration.

- challenger:

  `NULL`, `"xgboost"` or `"lightgbm"`; `NULL` uses the configuration.

- points_style:

  `"base_plus_deviation"` or `"distributed"`; `NULL` uses the
  configuration.

- n_boot:

  CI resamples; `NULL` uses the configuration.

- seed:

  Seed; `NULL` uses the configuration.

## Value

An `scr_scorecard` object. Main components: `features`, `coef`,
`sign_check`, `alignment` (an `scr_align` object), `points`,
`base_points`, `samples` (train and hold-out: `link`, `prob`, `score`,
`score_points`, `y`, `date`), `metrics`, `gains`, `stability` (`score`
and `variables`), `calibration`, `rank_order`, `challenger`,
`model_card` and `sql`. Also `scale` (`base_score`, `base_odds`, `pdo`,
`factor`, `offset`, `direction`, `odds_orientation`), `breaks` (the
score bands frozen on train), `monitoring_plan` (see
[`scr_monitoring_plan()`](https://evandeilton.github.io/scorecraft/reference/scr_monitoring_plan.md)),
`holdout_bins`, `fit` and `ledger` (the frozen binning and
pre-processing that
[`scr_apply()`](https://evandeilton.github.io/scorecraft/reference/scr_apply.md)
and
[`scr_sql()`](https://evandeilton.github.io/scorecraft/reference/scr_sql.md)
reproduce) and, after a lab commit, `decisions` and `provenance`.

## Sign check

The engine's WOE is event-oriented, so every glm coefficient must be
positive. A variable with a non-positive coefficient (or above
`max_abs_coef` in absolute value) is explaining what another already
explained, with the sign reversed; it is removed and the model refitted,
one at a time, the most negative first, and each removal is recorded in
`sign_check`. The last remaining variable is never removed: it is kept
and flagged `NON_POSITIVE_COEF_KEPT_LAST`. The final shortlist of the
scorecard (`features`) is what
[`scr_sql()`](https://evandeilton.github.io/scorecraft/reference/scr_sql.md)
covers.

## Points per bin

With `score = a + b * logit` and `logit = alpha + sum(beta_j * woe_ij)`:
\$\$\mathrm{points}\_{ij} = b\\\beta_j\\\mathrm{woe}\_{ij},\qquad
\mathrm{base} = a + b\\\alpha.\$\$ `points_style = "distributed"`
spreads `base / k` over each characteristic (Siddiqi, 2006, chapter 6),
leaving `base_points = 0`. The exact points stay in `points_raw`;
`points` is the rounded version when `points_round = TRUE`. The exact
score (`score`) and the whole-points score (`score_points`) are both
returned by
[`scr_apply()`](https://evandeilton.github.io/scorecraft/reference/scr_apply.md)
and both emitted by
[`scr_sql()`](https://evandeilton.github.io/scorecraft/reference/scr_sql.md).
A row that falls in no fitted bin (a category never seen on train, a
missing value without a missing bin) gets a WOE of 0 from the binning
engine, hence the points of a WOE of 0: `0`, or `base / k` under
`"distributed"`.

## See also

Other stages:
[`scr_align()`](https://evandeilton.github.io/scorecraft/reference/scr_align.md),
[`scr_bin()`](https://evandeilton.github.io/scorecraft/reference/scr_bin.md),
[`scr_cutoff()`](https://evandeilton.github.io/scorecraft/reference/scr_cutoff.md),
[`scr_model()`](https://evandeilton.github.io/scorecraft/reference/scr_model.md),
[`scr_reject()`](https://evandeilton.github.io/scorecraft/reference/scr_reject.md),
[`scr_select()`](https://evandeilton.github.io/scorecraft/reference/scr_select.md),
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
sc <- scr_scorecard(res)
sc
#> <scr_scorecard> target "default" | 15 variables | higher_is_safer
#>   scale: 600 points at odds 50:1 (safe:event), PDO 20 | alignment regression
#>   score = 488.6450 + -27.7316 * logit | base_points = 539
#>   train    n 2,800   AUC 0.8176 [0.7990, 0.8306]  KS 0.4958  Gini 0.6352
#>   holdout  n 1,400   AUC 0.7510 [0.7154, 0.7866]  KS 0.3853  Gini 0.5021
#>   score PSI (hold-out): 0.0078 - fixed: stable | adjusted (0.0181): stable
#> 
#> Points (first rows)
#>   vl_score_01                  (-Inf;33.36]                 -1.919      64
#>   vl_score_01                  (33.36;48.06]                -0.621      21
#>   vl_score_01                  (48.06;53.88]                -0.429      14
#>   vl_score_01                  (53.88;57.4]                  0.152      -5
#>   vl_score_01                  (57.4;59.75]                  0.317     -11
#>   vl_score_01                  (59.75;63.94]                 0.373     -12
#>   vl_score_01                  (63.94;+Inf]                  0.791     -26
#>   vl_redundant                 (-Inf;42.78]                 -0.819      24
#>   ... (+80 rows)
head(sc$points[, c("variable", "bin", "woe", "points")])
#>       variable           bin        woe points
#>         <char>        <char>      <num>  <num>
#> 1: vl_score_01  (-Inf;33.36] -1.9191769     64
#> 2: vl_score_01 (33.36;48.06] -0.6210543     21
#> 3: vl_score_01 (48.06;53.88] -0.4290538     14
#> 4: vl_score_01  (53.88;57.4]  0.1521326     -5
#> 5: vl_score_01  (57.4;59.75]  0.3170771    -11
#> 6: vl_score_01 (59.75;63.94]  0.3727526    -12
sc$metrics
#> Index: <sample>
#>     sample       direction     n events       auc    auc_lo    auc_hi        ks
#>     <char>          <char> <int>  <int>     <num>     <num>     <num>     <num>
#> 1:   train higher_is_safer  2800    399 0.8175823 0.7989855 0.8306014 0.4958387
#> 2: holdout higher_is_safer  1400    203 0.7510278 0.7154129 0.7866212 0.3853023
#>        ks_lo     ks_hi      gini   gini_lo   gini_hi n_boot level
#>        <num>     <num>     <num>     <num>     <num>  <int> <num>
#> 1: 0.4620737 0.5179954 0.6351645 0.5979710 0.6612029     20  0.95
#> 2: 0.3490710 0.4740198 0.5020556 0.4308258 0.5732424     20  0.95
sc$alignment
#> <scr_align> 600 points at odds 50:1 (safe:event), PDO 20 | higher_is_safer
#>   factor = 28.853901 | offset = 487.122876
#>   calibration: ln(odds) = 0.052753 + -0.961105 * raw  (adj. R2 = 0.9880, 10 bands)
#>   score = 488.645008 + -27.731628 * raw
```
