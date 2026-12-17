# Two-stage LGD model and pools on the reference data set

Fits the standard two-stage structure on the RDS of
[`scr_workout()`](https://evandeilton.github.io/scorecraft/reference/scr_workout.md):
\$\$\mathrm{LGD} = P(\mathrm{cure}\mid
x)\\\mathrm{LGD}^{\mathrm{cure}} + \big(1 - P(\mathrm{cure}\mid
x)\big)\\\mathrm{E}\[\mathrm{LGD}\mid \mathrm{no\\ cure}, x\]\$\$ The
**cure stage** is a binary model on `is_cure` with the scorecard
machinery: optimal binning of the drivers on the training cohorts, WOE,
hold-out revalidation with frozen bins and a logistic regression on the
WOE columns with the sign check (every coefficient positive). The
**severity stage** bins the same drivers against the realized LGD of the
non-cures with
[`scr_bin_continuous()`](https://evandeilton.github.io/scorecraft/reference/scr_bin_continuous.md)
(bin means, monotone, at least `lgd_min_defaults_bin` defaults per bin,
hold-out revalidated) and fits a fractional logit (`glm` with a
quasi-binomial family on the bin means) or, with
`lgd_severity = "beta"`, a beta regression through the `betareg`
package. `LGD^cure` is the mean realized LGD of the cures on train
(costs and the discount effect, never zero by decree).

## Usage

``` r
scr_lgd(
  x,
  drivers,
  config = scr_config(),
  holdout = 0.3,
  date_col = "default_date"
)
```

## Arguments

- x:

  An
  [`scr_workout()`](https://evandeilton.github.io/scorecraft/reference/scr_workout.md)
  object.

- drivers:

  Column names of the RDS to use as drivers.

- config:

  A
  [`scr_config()`](https://evandeilton.github.io/scorecraft/reference/scr_config.md);
  keys `lgd_*`, the binning and hold-out keys of stage 2,
  `max_abs_coef`, `n_boot`, `ci_level`, `seed`, `nthread`.

- holdout:

  Share of the cohorts held out (by default date).

- date_col:

  Column of the RDS with the default date.

## Value

An object of class `scr_lgd`: `split`, `drivers`, `cure` (fit, features,
coef, sign_check, bins, holdout), `severity` (fit, features, coef,
engine, sign_check, bins), `lgd_cure`, `has_cures`, `scored` (one row
per default: `sample`, `p_cure`, `severity`, `lgd_pred`, `pool`,
`lgd_real`), `bins_idx`, `samples` (predicted vs realized by decile of
the prediction), `metrics`, `pools`, `downturn`, `floors`, `workout`
(the profile and summary of the RDS), `model_card`, `ledger`, `config`.

## Details

The split is by cohort of default: the last `holdout` share of the
default dates is the hold-out. Metrics on both samples: RMSE, MAE,
R-squared, Spearman rho, Somers' D of the prediction with respect to the
realized LGD (generalized AUC `(D + 1) / 2`) with a bootstrap confidence
interval, and the loss capture ratio. Pools come from
[`scr_lgd_pools()`](https://evandeilton.github.io/scorecraft/reference/scr_lgd_pools.md).
The object carries a provisional downturn (type 3 add-on, or none, by
configuration) and no floor until
[`scr_lgd_downturn()`](https://evandeilton.github.io/scorecraft/reference/scr_lgd_downturn.md)
and
[`scr_lgd_floor()`](https://evandeilton.github.io/scorecraft/reference/scr_lgd_floor.md)
run.

## See also

Other irb-lgd:
[`scr_elbe()`](https://evandeilton.github.io/scorecraft/reference/scr_elbe.md),
[`scr_lgd_downturn()`](https://evandeilton.github.io/scorecraft/reference/scr_lgd_downturn.md),
[`scr_lgd_floor()`](https://evandeilton.github.io/scorecraft/reference/scr_lgd_floor.md),
[`scr_lgd_pools()`](https://evandeilton.github.io/scorecraft/reference/scr_lgd_pools.md),
[`scr_lgd_validate()`](https://evandeilton.github.io/scorecraft/reference/scr_lgd_validate.md),
[`scr_workout()`](https://evandeilton.github.io/scorecraft/reference/scr_workout.md)

## Examples

``` r
cfg <- scr_config(verbose = FALSE, nthread = 1, n_boot = 20)
wo <- scr_workout(scr_demo_lgd, scr_demo_lgd_cashflows, rates = scr_demo_rates, config = cfg)
m <- scr_lgd(wo, drivers = c("product", "ltv", "prior_dpd_max", "months_on_book", "region"),
             config = cfg)
m
#> <scr_lgd> 885 defaults | train 620 / hold-out 265 (cohort split after 2024-01-01) | cure rate 37.5%
#>   cure stage: prior_dpd_max, months_on_book, region | severity stage (fractional_logit): product, prior_dpd_max, months_on_book | LGD of a cure 4.5%
#>   train    n 620   RMSE 0.2719  R2 0.248  Spearman 0.478  gAUC 0.674 [0.658, 0.689]  LCR 0.417
#>   holdout  n 265   RMSE 0.2643  R2 0.282  Spearman 0.536  gAUC 0.694 [0.649, 0.723]  LCR 0.430
#>   pools 3 | downturn type1 (provisional) | floor not applied
#>   pool   n     pred        LRA     LRA ew   MoC C    LGD DT   floor    final
#>   1    181    0.235     23.6%     21.2%   0.026     41.1%   0.000     41.1%
#>   2    262    0.390     38.1%     35.0%   0.028     55.9%   0.000     55.9%
#>   3    177    0.566     59.4%     43.1%   0.044     78.8%   0.000     78.8%
m$pools[, c("pool", "n", "lra", "lra_ew", "moc_c", "lgd_dt")]
#>     pool     n       lra    lra_ew      moc_c    lgd_dt
#>    <int> <int>     <num>     <num>      <num>     <num>
#> 1:     1   181 0.2355183 0.2123429 0.02597508 0.4114934
#> 2:     2   262 0.3810237 0.3500046 0.02793099 0.5589547
#> 3:     3   177 0.5944400 0.4310525 0.04356159 0.7880016
m$metrics
#> Index: <sample>
#>     sample     n      rmse       mae        r2  spearman  somers_d      gauc
#>     <char> <int>     <num>     <num>     <num>     <num>     <num>     <num>
#> 1:   train   620 0.2718613 0.2415869 0.2478396 0.4781675 0.3486841 0.6743421
#> 2: holdout   265 0.2643121 0.2328817 0.2817257 0.5363630 0.3887364 0.6943682
#>          lcr somers_lo somers_hi   gauc_lo   gauc_hi    lcr_lo    lcr_hi n_boot
#>        <num>     <num>     <num>     <num>     <num>     <num>     <num>  <int>
#> 1: 0.4166215 0.3158309 0.3779374 0.6579155 0.6889687 0.3339503 0.5176504     20
#> 2: 0.4299036 0.2988095 0.4464613 0.6494048 0.7232306 0.2929078 0.5155600     20
#>    level
#>    <num>
#> 1:  0.95
#> 2:  0.95
```
