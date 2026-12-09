# PD calibration and rating grades

This is the first of three articles on the IRB risk parameters. It
starts where [Get
started](https://evandeilton.github.io/scorecraft/articles/scorecraft.html)
ends and builds the probability of default; [LGD and EAD under
IRB](https://evandeilton.github.io/scorecraft/articles/lgd-and-ead-under-irb.md)
builds the other two parameters, and [Expected loss and regulatory
capital](https://evandeilton.github.io/scorecraft/articles/expected-loss-and-capital.md)
turns the three into expected loss, capital and accounting ECL.

The regulatory texts behind the parameter tables are listed in
[`scr_irb_params()`](https://evandeilton.github.io/scorecraft/reference/scr_irb_params.md).
Regulation changes and each supervisor interprets it: check the tables
against the texts in force before any regulatory use.

The introductory guide ends with a scorecard whose alignment turns a
score into a probability. That probability is a good ranking device and
a fair estimate of the event rate **of the development sample**; it is
not yet a probability of default (PD) in the sense a capital or
provisioning model needs. Four things separate the two:

- the **default definition**: the target must be a default event built
  by a stated rule (days past due with material arrears, unlikeliness to
  pay, a probation before cure), not whatever flag happened to be in the
  table;
- the **long-run average**: the level of the PD must be anchored to the
  average one-year default rate observed over many cohorts, not to the
  event rate of one sample, which is a single draw of the cycle;
- **grades**: obligors are pooled into rating grades with a monotone PD,
  enough obligors and defaults to estimate it, and a stable
  distribution;
- the **margin of conservatism** and the **floor**: the grade PD carries
  an explicit add-on for estimation error and for known deficiencies,
  and it is never reported below the floor of its asset class.

Every step below leaves a record: the merges and repairs of the grades,
the entries of the margin ledger, the parameter table used for the
floor. The names follow the public frameworks (the Basel Framework of
the BCBS, the EBA guidelines on PD and LGD estimation, BCB Resolution
303/2023) only where they explain a name; the package is a technical
tool and the frameworks are tables of numbers it reads, not prose it
interprets.

``` r

library(scorecraft)
library(data.table)
cfg <- scr_config(verbose = FALSE, nthread = 2, use_ranger = FALSE,
                  use_lightgbm = FALSE, n_boot = 200)
```

## 1. The default flag and the default-rate series

`scr_demo_panel` is a monthly panel: 600 obligors over 36 months with
days past due, arrears, exposure, a restructuring flag and a behavioral
score.
[`scr_default()`](https://evandeilton.github.io/scorecraft/reference/scr_default.md)
runs the definition of default over it as a small state machine per
obligor: a trigger (`dpd >= 90` with arrears above both the absolute and
the relative materiality thresholds) opens an event, the event closes
after three consecutive months without a trigger (twelve when the
obligor was restructured during the event). The row-level flags are the
product; the events table and the ledger document what the rule did.

``` r

d <- scr_default(scr_demo_panel, id = "id", date = "ref_date", dpd = "dpd",
                 arrears = "arrears", exposure = "exposure",
                 restructured = "restructured", config = cfg)
d
#> <scr_default> 600 units x 21,600 rows | 176 events | level obligor
#>   rule: dpd >= 90 with material arrears | probation 3 months (12 after restructuring)
#>   triggers: dpd 100.0% | median 5 months in default | cured 87.5%
head(d$events, 4)
#>    event_id     id      start        end trigger months cured
#>      <char> <char>     <Date>     <Date>  <char>  <int> <int>
#> 1:  O0003#1  O0003 2024-10-01 2025-05-01     dpd      8     1
#> 2:  O0011#1  O0011 2025-08-01 2025-11-01     dpd      4     1
#> 3:  O0013#1  O0013 2023-05-01 2023-08-01     dpd      4     1
#> 4:  O0016#1  O0016 2023-05-01 2023-08-01     dpd      4     1
d$ledger$detail
#> [1] "dpd >= 90 and arrears >= 100 and arrears/exposure > 0.01; probation 3 (12 after restructuring); level obligor"
```

[`scr_default_rate()`](https://evandeilton.github.io/scorecraft/reference/scr_default_rate.md)
turns the flagged panel into one-year default rates by cohort: at every
cohort start the non-defaulted obligors form the population and the
outcome is a default within the next twelve months. The long-run average
is the arithmetic mean of the cohort rates. When the analyst proposes an
adjusted average (`lra_adjusted`, for instance because the period lacks
bad years), it is compared with a benchmark, the larger of the last five
years’ mean and the whole period’s mean, and flagged when it sits below;
the adjusted value is recorded, never applied. The panel covers less
than two years of complete windows, so the print says plainly that the
average is not a long-run one yet.

``` r

dr <- scr_default_rate(d, by = "quarter", config = cfg)
dr
#> <scr_dr> 8 quarterly cohorts over 1.7 years | horizon 12 months
#>   default rate: mean 9.63% | weighted 9.64% | min 9.03% | max 10.28% | sd 0.42%
#>   long-run average 9.63% | benchmark 9.63% (max of last-5-years 9.63% and all-years 9.63%)
#>   note: fewer than five years of cohorts; the average is not a long-run one yet
dr$table
#>        cohort     n defaults         dr
#>        <Date> <int>    <int>      <num>
#> 1: 2023-01-01   600       59 0.09833333
#> 2: 2023-04-01   590       59 0.10000000
#> 3: 2023-07-01   572       55 0.09615385
#> 4: 2023-10-01   570       53 0.09298246
#> 5: 2024-01-01   572       53 0.09265734
#> 6: 2024-04-01   574       59 0.10278746
#> 7: 2024-07-01   565       51 0.09026549
#> 8: 2024-10-01   565       55 0.09734513
```

## 2. Calibrating the scorecard to the central tendency

The scorecard comes from `scr_demo` with the fast configuration. Its
hold-out event rate is 14.5%, well above the 9.6% long-run average of
the panel: a sample of the development window, not the cycle.

``` r

res <- scr_select(scr_demo, "default", config = cfg, drop = c("id", "churn"),
                  date_col = "ref_date")
#> Warning: 6 feature(s) do not meet the binning constraints (see summary columns
#> min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met;
#> control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff):
#> vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp,
#> vl_partial_01__sp, vl_partial_02__sp.
#> Warning: 1 feature(s) do not meet the binning constraints (see summary columns
#> min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met;
#> control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff):
#> vl_hist_05__sp.
sc <- scr_scorecard(res)
sc
#> <scr_scorecard> target "default" | 12 variables | higher_is_safer
#>   scale: 600 points at odds 50:1 (safe:event), PDO 20 | alignment regression
#>   score = 489.0074 + -27.6025 * logit | base_points = 539
#>   train    n 2,800   AUC 0.7935 [0.7712, 0.8168]  KS 0.4497  Gini 0.5870
#>   holdout  n 1,400   AUC 0.7323 [0.7029, 0.7658]  KS 0.3555  Gini 0.4645
#>   score PSI (hold-out): 0.0190 - fixed: stable | adjusted (0.0181): shift
#> 
#> Points (first rows)
#>   vl_score_01                  (-Inf;33.36]                 -1.919      61
#>   vl_score_01                  (33.36;48.06]                -0.621      20
#>   vl_score_01                  (48.06;53.88]                -0.429      14
#>   vl_score_01                  (53.88;57.4]                  0.152      -5
#>   vl_score_01                  (57.4;59.75]                  0.317     -10
#>   vl_score_01                  (59.75;63.94]                 0.373     -12
#>   vl_score_01                  (63.94;+Inf]                  0.791     -25
#>   vl_redundant                 (-Inf;42.78]                 -0.819      23
#>   ... (+56 rows)
```

[`scr_calibrate()`](https://evandeilton.github.io/scorecraft/reference/scr_calibrate.md)
re-anchors the probability to the central tendency (CT) without touching
the points: it returns a **new** alignment `(I*, S*)` whose
`predict(..., type = "prob")` is the calibrated PD, while the scorecard
keeps its own alignment for the score. Passing an `scr_dr` object as
`target` uses its long-run average and records where the CT came from.

``` r

cal <- scr_calibrate(sc, target = dr)
cal
#> <scr_pd_calibration> method intercept | CT 9.632% (scr_dr long-run average (8 quarterly cohorts)) | sample rate 14.500% | n 1,400
#>   event ln(odds)* = -0.483603 +1.000000 * ln(odds)   [prior shift -0.464482]
#>   alignment: I 0.065313 -> 0.548916 | S -0.956631 -> -0.956631
#>   mean PD 13.947% -> 9.632% | AR observed 0.4645 -> 0.4645 | AR implied 0.5598 -> 0.5658
```

Four methods are available. `"intercept"` is the prior-correction shift
of King and Zeng, refined by a one-dimensional root so that the mean PD
equals the CT exactly; the slope is untouched, so every rank statistic
is untouched. `"logodds_ab"` and `"qmm"` fit both intercept and slope of
`ln(odds*) = a + b ln(odds)` so that the mean PD equals the CT and the
accuracy ratio implied by the calibrated PDs equals a target.
`"logodds_ab"` takes the target from `ar_target` or, by default, from
the accuracy ratio observed on the sample, which is Tasche’s
quasi-moment matching proper; the package’s `"qmm"` is the outcome-free
variant, whose target is the implied accuracy ratio of the uncalibrated
PDs. `"scaling"` is the proportional rescaling `PD * CT / ybar`,
projected back onto a logit map. All four hit the CT; only the slope
differs, and a monotone map of the ln(odds) never changes the AUC of the
hold-out.

``` r

ho <- sc$samples$holdout
auc_score <- sc$metrics[sample == "holdout", auc]
compare <- rbindlist(lapply(c("intercept", "logodds_ab", "qmm", "scaling"), function(m) {
  cm <- scr_calibrate(sc, target = dr, method = m)
  p  <- predict(cm$alignment, ho$link, type = "prob")
  data.table(method = m, mean_pd_before = cm$mean_pd_before, mean_pd_after = cm$mean_pd_after,
             slope_ratio = cm$slope_ratio, auc_before = auc_score,
             auc_after = scr_metrics(p, ho$y, ci = FALSE)$auc)
}))
compare
#>        method mean_pd_before mean_pd_after slope_ratio auc_before auc_after
#>        <char>          <num>         <num>       <num>      <num>     <num>
#> 1:  intercept      0.1394692    0.09631563   1.0000000  0.7322699 0.7322699
#> 2: logodds_ab      0.1394692    0.09631563   0.7695484  0.7322699 0.7322699
#> 3:        qmm      0.1394692    0.09631563   0.9849859  0.7322699 0.7322699
#> 4:    scaling      0.1394692    0.09631563   0.9451833  0.7322699 0.7322699
```

## 3. Rating grades

[`scr_grades()`](https://evandeilton.github.io/scorecraft/reference/scr_grades.md)
cuts the production score into grades whose PD is monotone. The default
construction is `"geometric"`: a master scale whose midpoints form a
geometric sequence from percentile 1 to percentile 99 of the calibrated
PD, with ratio `(p99 / p1)^(1 / (K - 1))` for `K` grades, and whose PD
boundaries are converted into score cut points through the calibrated
alignment. Grade 1 is the safest, the highest scores under
`higher_is_safer`. Grades with fewer than `min_obligors` obligors or
`min_defaults` defaults are merged with the neighbor of closer default
rate; the sequence of grade PDs is then repaired by
pool-adjacent-violators when it is not monotone. Every merge is recorded
in `repairs`.

``` r

gr <- scr_grades(sc, cal, n_grades = 7, min_obligors = 30, min_defaults = 10)
gr
#> <scr_grades> target "default" | 5 grades (geometric) on holdout | PD source: lra (sample default rate; pass `dr` for the series) | higher_is_safer
#>   concentration: HHI 0.237 | CV 0.431 | HI 0.106 | repairs 2 | calibrated to CT 9.632%
#>   grade label    score_lo  score_hi      n  share   def       dr  pd_mean    pd_be
#>   1     1+2+3      573.55       Inf    375  26.8%    11    2.93%    1.62%    2.93%
#>   2     4          549.80    573.55    365  26.1%    40   10.96%    4.73%   10.96%
#>   3     5          524.61    549.80    370  26.4%    57   15.41%    9.91%   15.41%
#>   4     6          495.48    524.61    222  15.9%    71   31.98%   20.82%   31.98%
#>   5     7            -Inf    495.48     68   4.9%    24   35.29%   42.11%   35.29%
#>   repair (min_counts): 1 -> 2 | n 45, defaults 2 (minimum 30 / 10)
#>   repair (min_counts): 1+2 -> 3 | n 157, defaults 5 (minimum 30 / 10)
gr$master_scale
#> <scr_master_scale> 7 grades (geometric) | ratio between midpoints 2.194
#>   grade  label         pd_lo     pd_mid      pd_hi
#>   1      1            0.000%     0.420%     0.622%
#>   2      2            0.622%     0.921%     1.364%
#>   3      3            1.364%     2.020%     2.992%
#>   4      4            2.992%     4.432%     6.563%
#>   5      5            6.563%     9.721%    14.397%
#>   6      6           14.397%    21.323%    31.580%
#>   7      7           31.580%    46.772%   100.000%
gr$repairs
#>          step merged   into                              reason
#>        <char> <char> <char>                              <char>
#> 1: min_counts      1      2  n 45, defaults 2 (minimum 30 / 10)
#> 2: min_counts    1+2      3 n 157, defaults 5 (minimum 30 / 10)
```

Seven grades were asked for and five survive: the two safest grades of
the scale hold too few defaults on the hold-out and are folded into the
third. Concentration is reported as the Herfindahl index of the grade
shares, the coefficient of variation of the shares and the
Herfindahl-based `hi` index, the three numbers the stability test of
section 6 compares against.

``` r

unlist(gr$concentration)
#>       hhi        cv        hi         k 
#> 0.2370704 0.4305253 0.1056517 5.0000000
```

A master scale can also be supplied, when the institution already has
one.
[`scr_master_scale()`](https://evandeilton.github.io/scorecraft/reference/scr_master_scale.md)
builds it from the first and last midpoints (or from supplied midpoints
or bands); `method = "supplied"` grades by its PD bands and keeps its
labels through the merges.

``` r

ms <- scr_master_scale(0.005, 0.40, n_grades = 8)
ms
#> <scr_master_scale> 8 grades (geometric) | ratio between midpoints 1.870
#>   grade  label         pd_lo     pd_mid      pd_hi
#>   1      1            0.000%     0.500%     0.684%
#>   2      2            0.684%     0.935%     1.279%
#>   3      3            1.279%     1.749%     2.391%
#>   4      4            2.391%     3.270%     4.472%
#>   5      5            4.472%     6.116%     8.363%
#>   6      6            8.363%    11.437%    15.641%
#>   7      7           15.641%    21.389%    29.250%
#>   8      8           29.250%    40.000%   100.000%
gs <- scr_grades(sc, cal, method = "supplied", master_scale = ms, min_defaults = 10)
gs$table[, .(grade, label, score_lo, score_hi, n, defaults, dr, pd_be)]
#>    grade   label score_lo score_hi     n defaults         dr      pd_be
#>    <int>  <char>    <num>    <num> <int>    <int>      <num>      <num>
#> 1:     1 1+2+3+4 561.5068      Inf   533       24 0.04502814 0.04502814
#> 2:     2       5 542.2441 561.5068   331       46 0.13897281 0.13897281
#> 3:     3       6 521.7940 542.2441   283       51 0.18021201 0.18021201
#> 4:     4       7 498.6550 521.7940   164       48 0.29268293 0.29268293
#> 5:     5       8     -Inf 498.6550    89       34 0.38202247 0.38202247
gs$repairs
#>          step merged   into                              reason
#>        <char> <char> <char>                              <char>
#> 1: min_counts      1      2  n 54, defaults 3 (minimum 30 / 10)
#> 2: min_counts    1+2      3 n 144, defaults 4 (minimum 30 / 10)
#> 3: min_counts  1+2+3      4 n 294, defaults 9 (minimum 30 / 10)
```

### The two-pass path: grade PDs from the cohort series

So far `pd_be` is the default rate of the grade on the hold-out, one
sample again. The grade PD should be the long-run average of the grade’s
own cohort default rates, and that series can only be built once the
grades exist. Hence two passes: grade the cohort panel with the cut
points of the first call, build the series by grade with
[`scr_default_rate()`](https://evandeilton.github.io/scorecraft/reference/scr_default_rate.md),
and pass it as `dr` to a second call with identical arguments. The cut
points are the same; only the source of `pd_be` changes, and the ledger
says so.

``` r

pnl <- merge(d$flags, as.data.table(scr_demo_panel)[, .(id, date = ref_date, score)],
             by = c("id", "date"))
pnl[, grade := predict(gr, score = score)]
drg <- scr_default_rate(pnl, id = "id", date = "date", default = "default",
                        grade = "grade", by = "quarter", config = cfg)
head(drg$table, 5)
#>        cohort  grade     n defaults         dr
#>        <Date> <char> <int>    <int>      <num>
#> 1: 2023-01-01      1   396       20 0.05050505
#> 2: 2023-01-01      2    74        6 0.08108108
#> 3: 2023-01-01      3    48        8 0.16666667
#> 4: 2023-01-01      4    54       12 0.22222222
#> 5: 2023-01-01      5    28       13 0.46428571
gr2 <- scr_grades(sc, cal, n_grades = 7, min_obligors = 30, min_defaults = 10, dr = drg)
identical(gr2$breaks, gr$breaks)
#> [1] TRUE
gr2$table[, .(grade, label, n, dr, pd_mean, pd_be, n_series, t_series)]
#>    grade  label     n         dr    pd_mean     pd_be n_series t_series
#>    <int> <char> <int>      <num>      <num>     <num>    <int>    <int>
#> 1:     1  1+2+3   375 0.02933333 0.01615046 0.0458954     3113        8
#> 2:     2      4   365 0.10958904 0.04734623 0.1350180      565        8
#> 3:     3      5   370 0.15405405 0.09905803 0.1785132      354        8
#> 4:     4      6   222 0.31981982 0.20817633 0.2193476      391        8
#> 5:     5      7    68 0.35294118 0.42113931 0.4082335      185        8
gr2$ledger[action == "grade_pd_source", detail]
#> [1] "grade PD from the long-run average of 8 cohorts (quarter)"
```

## 4. Margin of conservatism, floor and the PD model

[`scr_moc()`](https://evandeilton.github.io/scorecraft/reference/scr_moc.md)
appends entries to the margin-of-conservatism ledger of the grades.
Category `C`, the general estimation error, is quantified from the data:
`"ci_timeseries"` takes the one-sided `t` interval of the long-run
average over the cohort series, per grade; `"ci_binomial"` and
`"bootstrap"` work on the obligors when no series exists. Categories `A`
(data and methodological deficiencies) and `B` (changes in standards or
environment) are expert quantities: a value in PD units and a non-empty
reason are both mandatory. The ledger is append-only: `A` and `B`
entries accumulate, a new `C` supersedes the previous one, which stays
in the ledger with `active = FALSE`.

One caveat applies to the series here. Quarterly cohorts with a
twelve-month window overlap: consecutive cohorts share nine of their
twelve months and most of their obligors, so the eight cohort rates are
far from eight independent observations and the `t` interval understates
the estimation error. On a series of that kind use annual cohorts
(`by = "year"`) for the margin, or widen it and say so in the reason;
this panel is too short for annual cohorts, which is why the quarterly
series is kept.

``` r

gm <- scr_moc(gr2, "C", method = "ci_timeseries", dr = drg)
gm <- scr_moc(gm, "A", value = 0.001,
              reason = "unlikeliness-to-pay trigger not available before 2024")
gm
#> <scr_grades> target "default" | 5 grades (geometric) on holdout | PD source: lra | higher_is_safer
#>   concentration: HHI 0.237 | CV 0.431 | HI 0.106 | repairs 2 | calibrated to CT 9.632%
#>   grade label    score_lo  score_hi      n  share   def       dr  pd_mean    pd_be
#>   1     1+2+3      573.55       Inf    375  26.8%    11    2.93%    1.62%    4.59%
#>   2     4          549.80    573.55    365  26.1%    40   10.96%    4.73%   13.50%
#>   3     5          524.61    549.80    370  26.4%    57   15.41%    9.91%   17.85%
#>   4     6          495.48    524.61    222  15.9%    71   31.98%   20.82%   21.93%
#>   5     7            -Inf    495.48     68   4.9%    24   35.29%   42.11%   40.82%
#>   repair (min_counts): 1 -> 2 | n 45, defaults 2 (minimum 30 / 10)
#>   repair (min_counts): 1+2 -> 3 | n 157, defaults 5 (minimum 30 / 10)
#>   margin of conservatism (active, mean over grades): C 248.1 bp | A 10.0 bp
```

[`scr_pd()`](https://evandeilton.github.io/scorecraft/reference/scr_pd.md)
assembles the PD model: `pd_moc = pd_be + A + B + C`, then the floor of
the asset class under the framework of `params`, and
`pd_final = max(pd_moc, floor)`.
[`scr_irb_params()`](https://evandeilton.github.io/scorecraft/reference/scr_irb_params.md)
is a table of numbers selected by a preset; the floors are one of its
tables, editable, and an edited table is flagged in the ledger.

``` r

prm <- scr_irb_params("bcb")
prm$pd_floor
#>        asset_class floor
#>             <char> <num>
#> 1:       corporate 5e-04
#> 2:            bank 5e-04
#> 3:       sovereign    NA
#> 4: retail_mortgage 5e-04
#> 5: qrre_transactor 5e-04
#> 6:   qrre_revolver 1e-03
#> 7:    retail_other 5e-04
pd <- scr_pd(gm, params = prm, asset_class = "retail_other")
pd
#> <scr_pd> target "default" | bcb | retail_other | floor 0.05% | 5 grades | ttc
#>   calibration: intercept to CT 9.632% | grades: geometric, PD source lra | HHI 0.237
#>   grade  score_lo  score_hi      n    pd_be   moc_a   moc_b   moc_c   pd_moc pd_final floor
#>   1        573.55       Inf    375    4.59%    10.0     0.0    70.1    5.39%    5.39%      
#>   2        549.80    573.55    365   13.50%    10.0     0.0   339.8   17.00%   17.00%      
#>   3        524.61    549.80    370   17.85%    10.0     0.0   206.8   20.02%   20.02%      
#>   4        495.48    524.61    222   21.93%    10.0     0.0   262.8   24.66%   24.66%      
#>   5          -Inf    495.48     68   40.82%    10.0     0.0   361.1   44.53%   44.53%      
#>   portfolio: PD_BE 14.928% | MoC 231.2 bp (A/B/C in bp) | PD_final 17.241% | 0.0% of obligors at the floor
```

The floor does not bind on this portfolio, whose safest grade sits above
5%. The table carries every intermediate column, so a validator can
follow the number from the sample default rate to the final PD:

``` r

pd$table[, .(grade, label, n, dr, pd_be, moc_a, moc_c, pd_moc, floor, pd_final, floor_applied)]
#>    grade  label     n         dr     pd_be moc_a      moc_c     pd_moc floor
#>    <int> <char> <int>      <num>     <num> <num>      <num>      <num> <num>
#> 1:     1  1+2+3   375 0.02933333 0.0458954 0.001 0.00700703 0.05390243 5e-04
#> 2:     2      4   365 0.10958904 0.1350180 0.001 0.03397735 0.16999532 5e-04
#> 3:     3      5   370 0.15405405 0.1785132 0.001 0.02068181 0.20019497 5e-04
#> 4:     4      6   222 0.31981982 0.2193476 0.001 0.02628224 0.24662989 5e-04
#> 5:     5      7    68 0.35294118 0.4082335 0.001 0.03611214 0.44534566 5e-04
#>      pd_final floor_applied
#>         <num>        <lgcl>
#> 1: 0.05390243         FALSE
#> 2: 0.16999532         FALSE
#> 3: 0.20019497         FALSE
#> 4: 0.24662989         FALSE
#> 5: 0.44534566         FALSE
```

Two readings of this table would stop a validator. Grades 2 and 3 end
within half a point of each other (18.4% and 18.7%), which is not a
meaningful differentiation of risk: the long-run series of grade 2 is
much worse than its hold-out default rate (14.4% against 8.4%) and its
margin is the widest, so the two grades collapse after the margin. On a
real portfolio the answer is to merge them, or to revisit the cut points
once more cohorts exist.

## 5. Production: R and SQL agree

[`scr_apply()`](https://evandeilton.github.io/scorecraft/reference/scr_apply.md)
scores new rows with the scorecard and adds the grade, the calibrated
individual PD and the grade PD;
[`predict()`](https://rdrr.io/r/stats/predict.html) does the same from a
vector of scores. The production SQL of the PD model is the SQL of the
scorecard plus one block: a `CASE` over the score cut points for the
grade and another for the final PD.

``` r

new <- head(scr_demo, 5)
scr_apply(pd, new)
#>       score score_points grade         pd     pd_be  pd_final
#>       <num>        <num> <int>      <num>     <num>     <num>
#> 1: 547.0411          548     3 0.07174358 0.1785132 0.2001950
#> 2: 564.0232          564     2 0.04113994 0.1350180 0.1699953
#> 3: 559.6272          560     2 0.04758819 0.1350180 0.1699953
#> 4: 503.9151          503     4 0.25624478 0.2193476 0.2466299
#> 5: 528.0718          528     3 0.12979380 0.1785132 0.2001950
predict(pd, score = c(480, 560, 640), type = "pd_final")
#> [1] 0.44534566 0.16999532 0.05390243
```

``` r

sql <- scr_sql(pd, table = "customers", dialect = "duckdb")
cat(tail(sql, 6), sep = "\n")
#> -- Block 4: rating grade and final PD from the score cut points (5 grades, higher_is_safer)
#> SELECT
#>     s.*,
#>     CASE WHEN score <= 495.47708399116868 THEN 5 WHEN score <= 524.60673797625088 THEN 4 WHEN score <= 549.79804374881564 THEN 3 WHEN score <= 573.54510420756048 THEN 2 ELSE 1 END AS grade,
#>     CASE WHEN score <= 495.47708399116868 THEN 0.44534566116911861 WHEN score <= 524.60673797625088 THEN 0.24662988720215417 WHEN score <= 549.79804374881564 THEN 0.20019497169043285 WHEN score <= 573.54510420756048 THEN 0.16999532280897653 ELSE 0.053902431423799725 END AS pd_final
#> FROM score_scr s;
```

The SQL is run on a few hundred rows in DuckDB and compared with
[`scr_apply()`](https://evandeilton.github.io/scorecraft/reference/scr_apply.md):
the score, the grade and the final PD are the same numbers.

``` r

con <- DBI::dbConnect(duckdb::duckdb())
DBI::dbWriteTable(con, "customers", head(scr_demo, 300))
got <- DBI::dbGetQuery(con, paste(sql, collapse = "\n"))
DBI::dbDisconnect(con, shutdown = TRUE)
ref <- scr_apply(pd, head(scr_demo, 300))
head(got[, c("score", "grade", "pd_final")], 3)
#>      score grade  pd_final
#> 1 547.0411     3 0.2001950
#> 2 564.0232     2 0.1699953
#> 3 559.6272     2 0.1699953
all.equal(got$score, ref$score)
#> [1] TRUE
identical(as.integer(got$grade), ref$grade)
#> [1] TRUE
all.equal(got$pd_final, ref$pd_final)
#> [1] TRUE
```

## 6. Validation on the cohort panel

[`scr_pd_validate()`](https://evandeilton.github.io/scorecraft/reference/scr_pd_validate.md)
runs the standard battery on a monthly panel with the default flag and
the grade at every month, building the cohorts exactly as
[`scr_default_rate()`](https://evandeilton.github.io/scorecraft/reference/scr_default_rate.md)
does. The panel is graded with the cut points of the PD model through
[`predict()`](https://rdrr.io/r/stats/predict.html), the same path the
production SQL follows.

- **Calibration**, per grade pooled over cohorts and per cohort: the
  Jeffreys test, the binomial test with its critical count, the normal
  `z`, the traffic light on the Jeffreys p-value; for the portfolio, the
  same tests on the totals, Hosmer-Lemeshow over the grades, the
  multi-period test over the cohort default rates and the Brier score.
- **Discrimination**: AUC, Gini and KS with a bootstrap interval on the
  score, and the `S` statistic against the development AUC, with the
  DeLong standard error of the current AUC.
- **Stability**: the PSI of the grade distribution per cohort against
  the development sample, the migration matrix pooled over the cohorts,
  and the concentration test on the coefficient of variation.

The overlap noted in section 4 matters here as well: the tests pooled
over quarterly cohorts count the same obligor once per cohort, over
windows that overlap, and the multi-period test treats overlapping
cohort rates as independent, so their p-values are more confident than
the data allow. Read them as indicators, and confirm on annual cohorts
when the series is long enough.

``` r

pnl[, grade := predict(pd, score = score)]
v <- scr_pd_validate(pd, pnl, id = "id", date = "date", default = "default",
                     grade = "grade", score = "score", by = "quarter")
v
#> <scr_pd_validation> target "default" | 8 quarterly cohorts, 12-month window | overall light: RED
#>   portfolio: N 4,608 | D 444 | DR 9.64% vs pd_final 11.14% | Jeffreys p 0.9995 | binomial p 0.9996 (critical 550) | HL chi2 12.40 (p 0.0297) | multi-period z -11.38
#>   grade       n     d       dr       pd    p_jeff   p_binom light 
#>   1        3113   143    4.59%    5.39%    0.9775    0.9796 green 
#>   2         565    76   13.45%   17.00%    0.9893    0.9909 green 
#>   3         354    63   17.80%   20.02%    0.8524    0.8676 green 
#>   4         391    86   21.99%   24.66%    0.8905    0.9014 green 
#>   5         185    76   41.08%   44.53%    0.8276    0.8459 green 
#>   discrimination (score): AUC 0.7564 [0.7344, 0.7781] vs initial 0.7323 | S -2.04, p 0.9796 | KS 0.4027
#>   stability: grade PSI 0.8053 (shift, adjusted shift) at cohort 2024-10-01 | MWB up - / down - | CV 1.228 vs 0.431 (p 0.1797)
```

The summary is one row per test with its statistic, p-value and light;
the overall light is the worst of them. A row without a testable result
is grey, and grey never counts as green.

``` r

v$summary
#>                    test     level    statistic   p_value  light
#>                  <char>    <char>        <num>     <num> <char>
#>  1:            jeffreys portfolio   0.09635417 0.9995456  green
#>  2: jeffreys_grades_red     grade   0.00000000 0.8276146  green
#>  3:            binomial portfolio 550.00000000 0.9995837  green
#>  4:              normal portfolio  -3.25522683 0.9994335  green
#>  5:     hosmer_lemeshow portfolio  12.39874981 0.0297142  green
#>  6:        multi_period portfolio -11.37920324 1.0000000  green
#>  7:      auc_vs_initial portfolio  -2.04478039 0.9795617  green
#>  8:          psi_grades portfolio   0.80525730        NA    red
#>  9: migration_mwb_upper portfolio           NA        NA   grey
#> 10:    concentration_cv portfolio   1.22780076 0.1796742  green
```

One red, and it is readable. The one-sided tests are green on every
grade because the tested PD is `pd_final`, which carries the margin of
conservatism: the observed default rates sit below it, as they should.
Hosmer-Lemeshow is two-sided and its p-value would charge that same
conservatism as miscalibration; its light is green because every grade
sits on the conservative side, and the statistic stays in the table so
that a validator sees both readings. The grade PSI is large because the
panel is a different population from the development sample: its
behavioral score puts two thirds of the obligors in grade 1 where the
hold-out had a quarter. That is exactly what the PSI is there to flag; a
validator would now ask whether the cut points belong on that population
at all.

``` r

v$portfolio[, .(cohort, n, d, pd, dr, p_jeffreys, light)]
#>        cohort     n     d        pd         dr p_jeffreys  light
#>        <Date> <int> <int>     <num>      <num>      <num> <char>
#> 1: 2023-01-01   600    59 0.1155368 0.09833333  0.9085229  green
#> 2: 2023-04-01   590    59 0.1139597 0.10000000  0.8576857  green
#> 3: 2023-07-01   572    55 0.1104469 0.09615385  0.8631455  green
#> 4: 2023-10-01   570    53 0.1109939 0.09298246  0.9171071  green
#> 5: 2024-01-01   572    53 0.1107943 0.09265734  0.9191826  green
#> 6: 2024-04-01   574    59 0.1111445 0.10278746  0.7345705  green
#> 7: 2024-07-01   565    51 0.1094237 0.09026549  0.9306913  green
#> 8: 2024-10-01   565    55 0.1089200 0.09734513  0.8104270  green
head(v$stability$psi, 3)
#>        cohort     n       psi flag_fixed   critical flag_adjusted
#>        <Date> <int>     <num>     <char>      <num>        <char>
#> 1: 2023-01-01   600 0.7156003      shift 0.02258983         shift
#> 2: 2023-04-01   590 0.7312906      shift 0.02285785         shift
#> 3: 2023-07-01   572 0.7595381      shift 0.02336389         shift
```

### Migration

[`scr_migration()`](https://evandeilton.github.io/scorecraft/reference/scr_migration.md)
counts the obligors in grade `i` at the cohort start and grade `j`
twelve months later, with defaults and closed accounts in their own
columns, and reports the upper and lower matrix-weighted bandwidths, the
`z` of every off-diagonal cell against its neighbor closer to the
diagonal, and the mobility summary. The validation pools it over the
cohorts whose end date is observed. On this panel the matrix is
diagonal: the behavioral score of `scr_demo_panel` is constant per
obligor, so an obligor either stays in its grade or defaults, and the
bandwidths are undefined for want of a single move.

``` r

v$stability$migration
#> <scr_migration> 5 grades | 4,608 obligors | stable 100.0% | up 0.0% | down 0.0% | default 9.6% | closed 0.0%
#>   MWB upper - | MWB lower - | mean distance 0.000 | 0 cell(s) not decaying from the diagonal (z > 1.645)
#>   from        1       2       3       4       5 default  closed 
#>   1       95.4%    0.0%    0.0%    0.0%    0.0%    4.6%    0.0% 
#>   2        0.0%   86.5%    0.0%    0.0%    0.0%   13.5%    0.0% 
#>   3        0.0%    0.0%   82.2%    0.0%    0.0%   17.8%    0.0% 
#>   4        0.0%    0.0%    0.0%   78.0%    0.0%   22.0%    0.0% 
#>   5        0.0%    0.0%    0.0%    0.0%   58.9%   41.1%    0.0%
```

On a panel where grades move, the same function on two grade vectors
gives the full reading:

``` r

set.seed(2)
g0 <- pnl[date == as.Date("2023-01-01"), grade]
g1 <- pmin(5L, pmax(1L, g0 + sample(c(-1L, 0L, 0L, 0L, 1L), length(g0), TRUE)))
g1[sample(length(g1), 25)] <- NA
scr_migration(g0, g1, K = 5)
#> <scr_migration> 5 grades | 600 obligors | stable 70.8% | up 22.3% | down 7.0% | default 0.0% | closed 4.2%
#>   MWB upper 0.2735 | MWB lower 0.3252 | mean distance 0.292 | 0 cell(s) not decaying from the diagonal (z > 1.645)
#>   from        1       2       3       4       5 default  closed 
#>   1       72.0%   23.2%    0.0%    0.0%    0.0%    0.0%    4.8% 
#>   2       21.6%   55.4%   20.3%    0.0%    0.0%    0.0%    2.7% 
#>   3        0.0%   10.4%   70.8%   16.7%    0.0%    0.0%    2.1% 
#>   4        0.0%    0.0%   20.4%   53.7%   24.1%    0.0%    1.9% 
#>   5        0.0%    0.0%    0.0%   28.6%   64.3%    0.0%    7.1%
```

### The point-in-time view

The grade PDs above are through-the-cycle: the long-run average with a
margin.
[`scr_pd_pit_ttc()`](https://evandeilton.github.io/scorecraft/reference/scr_pd_pit_ttc.md)
is Vasicek’s one-factor bridge between a through-the-cycle PD and the
conditional PD of a given state of the systematic factor `z` (negative
for a stressed year, positive for a benign one), with the correlation
`rho`; the map is invertible, and averaging the conditional PD over `z`
returns the through-the-cycle value.

A point-in-time PD for provisioning or stress testing starts from the
best estimate `pd_be`, not from `pd_final`: the margin of conservatism
and the floor are regulatory devices that an unbiased estimate must not
carry. The value of `rho` is the other choice to make explicitly. The
asset correlation of the capital formula is a supervisory parameter, not
an estimate of how strongly this portfolio’s default rates move with the
cycle; the value below is illustrative and should be replaced by one
fitted to a default-rate series long enough to contain a cycle.

``` r

rho <- 0.05   # illustrative; fit it to a long default-rate series
pit <- scr_pd_pit_ttc(pd$table$pd_be, z = -1, rho = rho)
data.table(grade = pd$table$grade, pd_be = pd$table$pd_be, pd_pit_stressed = pit,
           back_to_ttc = scr_pd_pit_ttc(pit, z = -1, rho = rho, to = "ttc"))
#>    grade     pd_be pd_pit_stressed back_to_ttc
#>    <int>     <num>           <num>       <num>
#> 1:     1 0.0458954      0.06675407   0.0458954
#> 2:     2 0.1350180      0.18347063   0.1350180
#> 3:     3 0.1785132      0.23713225   0.1785132
#> 4:     4 0.2193476      0.28600282   0.2193476
#> 5:     5 0.4082335      0.49652726   0.4082335
```

`scr_pd(philosophy = "pit")` applies the same map inside the PD model,
to `pd_moc` and before the floor, for a regulatory-style point-in-time
grade PD:

``` r

pd_pit <- scr_pd(gm, params = prm, philosophy = "pit", rho = rho, z = -1)
pd_pit$table[, .(grade, pd_ttc, pd_pit, pd_final)]
#>    grade     pd_ttc     pd_pit   pd_final
#>    <int>      <num>      <num>      <num>
#> 1:     1 0.05390243 0.07773116 0.07773116
#> 2:     2 0.16999532 0.22676104 0.22676104
#> 3:     3 0.20019497 0.26325088 0.26325088
#> 4:     4 0.24662989 0.31792245 0.31792245
#> 5:     5 0.44534566 0.53522700 0.53522700
```

## 7. Deliverables

[`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md)
writes the PD workbook and the SQL file. With the validation supplied
the workbook carries the test sheets; without it the sheets exist with
an availability row, never a fabricated number.

``` r

out <- file.path(tempdir(), "scorecraft-pd")
ex <- scr_export(pd, out, stamp = FALSE, validation = v)
basename(unlist(ex$files))
#> [1] "pd_default.xlsx"    "sql_pd_default.sql"
openxlsx::getSheetNames(ex$files$pd)
#>  [1] "PD_Grades"                 "Master_Scale"             
#>  [3] "Calibration"               "MoC_Ledger"               
#>  [5] "Floors"                    "Grade_Series"             
#>  [7] "Validation_Calibration"    "Validation_Cohorts"       
#>  [9] "Validation_Discrimination" "Validation_Stability"     
#> [11] "Validation_Summary"        "Migration"                
#> [13] "Decision_Ledger"           "Model_Card"
```

## 8. What the ledger recorded

Nothing in the PD model depends on a number that was typed into a script
and forgotten. The margin ledger keeps every entry with its category,
method, value and reason, active or superseded; the grade repairs keep
every merge with the count that forced it; the decision ledger of the
model strings the stages together.

``` r

pd$moc_ledger[, .(id, category, method, level, grade, value, reason, active)]
#>        id category        method level grade      value
#>     <int>   <char>        <char> <num> <int>      <num>
#>  1:     1        C ci_timeseries  0.95     1 0.00700703
#>  2:     1        C ci_timeseries  0.95     2 0.03397735
#>  3:     1        C ci_timeseries  0.95     3 0.02068181
#>  4:     1        C ci_timeseries  0.95     4 0.02628224
#>  5:     1        C ci_timeseries  0.95     5 0.03611214
#>  6:     2        A        manual    NA     1 0.00100000
#>  7:     2        A        manual    NA     2 0.00100000
#>  8:     2        A        manual    NA     3 0.00100000
#>  9:     2        A        manual    NA     4 0.00100000
#> 10:     2        A        manual    NA     5 0.00100000
#>                                                    reason active
#>                                                    <char> <lgcl>
#>  1:      estimation error, ci_timeseries at 95% one-sided   TRUE
#>  2:      estimation error, ci_timeseries at 95% one-sided   TRUE
#>  3:      estimation error, ci_timeseries at 95% one-sided   TRUE
#>  4:      estimation error, ci_timeseries at 95% one-sided   TRUE
#>  5:      estimation error, ci_timeseries at 95% one-sided   TRUE
#>  6: unlikeliness-to-pay trigger not available before 2024   TRUE
#>  7: unlikeliness-to-pay trigger not available before 2024   TRUE
#>  8: unlikeliness-to-pay trigger not available before 2024   TRUE
#>  9: unlikeliness-to-pay trigger not available before 2024   TRUE
#> 10: unlikeliness-to-pay trigger not available before 2024   TRUE
pd$repairs
#>          step merged   into                              reason
#>        <char> <char> <char>                              <char>
#> 1: min_counts      1      2  n 45, defaults 2 (minimum 30 / 10)
#> 2: min_counts    1+2      3 n 157, defaults 5 (minimum 30 / 10)
pd$ledger[, .(action, detail)]
#>             action
#>             <char>
#> 1: grade_pd_source
#> 2:          grades
#> 3:           moc_C
#> 4:           moc_A
#> 5:        pd_floor
#> 6:        pd_model
#>                                                                                                                            detail
#>                                                                                                                            <char>
#> 1:                                                                      grade PD from the long-run average of 8 cohorts (quarter)
#> 2: 5 grades (geometric, from 7) on sample holdout | min obligors 30, min defaults 10 | 2 merge(s) | HHI 0.237, CV 0.431, HI 0.106
#> 3:                                               ci_timeseries | mean 248.1 bp | estimation error, ci_timeseries at 95% one-sided
#> 4:                                                  manual | mean 10.0 bp | unlikeliness-to-pay trigger not available before 2024
#> 5:                                                                                             PD floor 0.05% (retail_other, bcb)
#> 6:                                       5 grades | portfolio PD 14.928% -> 17.241% (MoC 231.2 bp) -> 17.241% | 0.0% at the floor
```
