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
#> <scr_scorecard> target "default" | 15 variables | higher_is_safer
#>   scale: 600 points at odds 50:1 (safe:event), PDO 20 | alignment regression
#>   score = 488.6450 + -27.7316 * logit | base_points = 539
#>   train    n 2,800   AUC 0.8176 [0.7927, 0.8383]  KS 0.4958  Gini 0.6352
#>   holdout  n 1,400   AUC 0.7510 [0.7205, 0.7847]  KS 0.3853  Gini 0.5021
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
#>   event ln(odds)* = -0.529340 +1.000000 * ln(odds)   [prior shift -0.464482]
#>   alignment: I 0.052753 -> 0.582093 | S -0.961105 -> -0.961105
#>   mean PD 14.175% -> 9.632% | AR observed 0.5021 -> 0.5021 | AR implied 0.6187 -> 0.6265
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
#> 1:  intercept      0.1417526    0.09631563   1.0000000  0.7510278 0.7510278
#> 2: logodds_ab      0.1417526    0.09631563   0.7323641  0.7510278 0.7510278
#> 3:        qmm      0.1417526    0.09631563   0.9806360  0.7510278 0.7510278
#> 4:    scaling      0.1417526    0.09631563   0.9412813  0.7510278 0.7510278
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
#>   concentration: HHI 0.234 | CV 0.413 | HI 0.098 | repairs 2 | calibrated to CT 9.632%
#>   grade label    score_lo  score_hi      n  share   def       dr  pd_mean    pd_be
#>   1     1+2+3      580.72       Inf    376  26.9%    12    3.19%    1.19%    3.19%
#>   2     4          553.50    580.72    345  24.6%    31    8.99%    3.76%    8.99%
#>   3     5          524.65    553.50    376  26.9%    60   15.96%    8.83%   15.96%
#>   4     6          490.62    524.65    226  16.1%    69   30.53%   21.61%   30.53%
#>   5     7            -Inf    490.62     77   5.5%    31   40.26%   45.90%   40.26%
#>   repair (min_counts): 1 -> 2 | n 36, defaults 1 (minimum 30 / 10)
#>   repair (min_counts): 1+2 -> 3 | n 136, defaults 4 (minimum 30 / 10)
gr$master_scale
#> <scr_master_scale> 7 grades (geometric) | ratio between midpoints 2.480
#>   grade  label         pd_lo     pd_mid      pd_hi
#>   1      1            0.000%     0.232%     0.365%
#>   2      2            0.365%     0.575%     0.906%
#>   3      3            0.906%     1.426%     2.247%
#>   4      4            2.247%     3.538%     5.573%
#>   5      5            5.573%     8.777%    13.823%
#>   6      6           13.823%    21.770%    34.286%
#>   7      7           34.286%    53.999%   100.000%
gr$repairs
#>          step merged   into                              reason
#>        <char> <char> <char>                              <char>
#> 1: min_counts      1      2  n 36, defaults 1 (minimum 30 / 10)
#> 2: min_counts    1+2      3 n 136, defaults 4 (minimum 30 / 10)
```

Seven grades were asked for and five survive: the two safest grades of
the scale hold too few defaults on the hold-out and are folded into the
third. Concentration is reported as the Herfindahl index of the grade
shares, the coefficient of variation of the shares and the
Herfindahl-based `hi` index, the three numbers the stability test of
section 6 compares against.

``` r

unlist(gr$concentration)
#>        hhi         cv         hi          k 
#> 0.23407245 0.41274962 0.09774426 5.00000000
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
#>    grade  label score_lo score_hi     n defaults         dr      pd_be
#>    <int> <char>    <num>    <num> <int>    <int>      <num>      <num>
#> 1:     1  1+2+3 578.8715      Inf   392       13 0.03316327 0.03316327
#> 2:     2      4 560.1871 578.8715   225       16 0.07111111 0.07111111
#> 3:     3      5 540.9244 560.1871   288       37 0.12847222 0.12847222
#> 4:     4      6 520.4743 540.9244   227       42 0.18502203 0.18502203
#> 5:     5      7 497.3353 520.4743   159       49 0.30817610 0.30817610
#> 6:     6      8     -Inf 497.3353   109       46 0.42201835 0.42201835
gs$repairs
#>          step merged   into                              reason
#>        <char> <char> <char>                              <char>
#> 1: min_counts      1      2  n 94, defaults 4 (minimum 30 / 10)
#> 2: min_counts      3    1+2 n 178, defaults 7 (minimum 30 / 10)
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
#> 1: 2023-01-01      1   376       16 0.04255319
#> 2: 2023-01-01      2    85       10 0.11764706
#> 3: 2023-01-01      3    57        8 0.14035088
#> 4: 2023-01-01      4    56       13 0.23214286
#> 5: 2023-01-01      5    26       12 0.46153846
gr2 <- scr_grades(sc, cal, n_grades = 7, min_obligors = 30, min_defaults = 10, dr = drg)
identical(gr2$breaks, gr$breaks)
#> [1] TRUE
gr2$table[, .(grade, label, n, dr, pd_mean, pd_be, n_series, t_series)]
#>    grade  label     n         dr    pd_mean      pd_be n_series t_series
#>    <int> <char> <int>      <num>      <num>      <num>    <int>    <int>
#> 1:     1  1+2+3   376 0.03191489 0.01188820 0.04455235     2961        8
#> 2:     2      4   345 0.08985507 0.03759835 0.12395734      645        8
#> 3:     3      5   376 0.15957447 0.08833639 0.16519198      426        8
#> 4:     4      6   226 0.30530973 0.21611506 0.22181399      404        8
#> 5:     5      7    77 0.40259740 0.45901308 0.41646851      172        8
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
#>   concentration: HHI 0.234 | CV 0.413 | HI 0.098 | repairs 2 | calibrated to CT 9.632%
#>   grade label    score_lo  score_hi      n  share   def       dr  pd_mean    pd_be
#>   1     1+2+3      580.72       Inf    376  26.9%    12    3.19%    1.19%    4.46%
#>   2     4          553.50    580.72    345  24.6%    31    8.99%    3.76%   12.40%
#>   3     5          524.65    553.50    376  26.9%    60   15.96%    8.83%   16.52%
#>   4     6          490.62    524.65    226  16.1%    69   30.53%   21.61%   22.18%
#>   5     7            -Inf    490.62     77   5.5%    31   40.26%   45.90%   41.65%
#>   repair (min_counts): 1 -> 2 | n 36, defaults 1 (minimum 30 / 10)
#>   repair (min_counts): 1+2 -> 3 | n 136, defaults 4 (minimum 30 / 10)
#>   margin of conservatism (active, mean over grades): C 222.6 bp | A 10.0 bp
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
#>   calibration: intercept to CT 9.632% | grades: geometric, PD source lra | HHI 0.234
#>   grade  score_lo  score_hi      n    pd_be   moc_a   moc_b   moc_c   pd_moc pd_final floor
#>   1        580.72       Inf    376    4.46%    10.0     0.0    56.9    5.12%    5.12%      
#>   2        553.50    580.72    345   12.40%    10.0     0.0   147.3   13.97%   13.97%      
#>   3        524.65    553.50    376   16.52%    10.0     0.0   284.5   19.46%   19.46%      
#>   4        490.62    524.65    226   22.18%    10.0     0.0   298.5   25.27%   25.27%      
#>   5          -Inf    490.62     77   41.65%    10.0     0.0   325.8   45.00%   45.00%      
#>   portfolio: PD_BE 14.559% | MoC 204.1 bp (A/B/C in bp) | PD_final 16.600% | 0.0% of obligors at the floor
```

The floor does not bind on this portfolio, whose safest grade sits above
5%. The table carries every intermediate column, so a validator can
follow the number from the sample default rate to the final PD:

``` r

pd$table[, .(grade, label, n, dr, pd_be, moc_a, moc_c, pd_moc, floor, pd_final, floor_applied)]
#>    grade  label     n         dr      pd_be moc_a       moc_c     pd_moc floor
#>    <int> <char> <int>      <num>      <num> <num>       <num>      <num> <num>
#> 1:     1  1+2+3   376 0.03191489 0.04455235 0.001 0.005687493 0.05123984 5e-04
#> 2:     2      4   345 0.08985507 0.12395734 0.001 0.014726959 0.13968430 5e-04
#> 3:     3      5   376 0.15957447 0.16519198 0.001 0.028449758 0.19464173 5e-04
#> 4:     4      6   226 0.30530973 0.22181399 0.001 0.029852418 0.25266641 5e-04
#> 5:     5      7    77 0.40259740 0.41646851 0.001 0.032579974 0.45004848 5e-04
#>      pd_final floor_applied
#>         <num>        <lgcl>
#> 1: 0.05123984         FALSE
#> 2: 0.13968430         FALSE
#> 3: 0.19464173         FALSE
#> 4: 0.25266641         FALSE
#> 5: 0.45004848         FALSE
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
#> 1: 574.7757          575     2 0.02746071 0.1239573 0.1396843
#> 2: 573.1302          574     2 0.02902542 0.1239573 0.1396843
#> 3: 519.5645          521     4 0.16061188 0.2218140 0.2526664
#> 4: 505.8953          505     4 0.23506280 0.2218140 0.2526664
#> 5: 512.6283          511     4 0.19571547 0.2218140 0.2526664
predict(pd, score = c(480, 560, 640), type = "pd_final")
#> [1] 0.45004848 0.13968430 0.05123984
```

``` r

sql <- scr_sql(pd, table = "customers", dialect = "duckdb")
cat(tail(sql, 6), sep = "\n")
#> -- Block 4: rating grade and final PD from the score cut points (5 grades, higher_is_safer)
#> SELECT
#>     s.*,
#>     CASE WHEN score <= 490.62059268984075 THEN 5 WHEN score <= 524.654883759177 THEN 4 WHEN score <= 553.50479714904179 THEN 3 WHEN score <= 580.71562273023721 THEN 2 ELSE 1 END AS grade,
#>     CASE WHEN score <= 490.62059268984075 THEN 0.45004848320152935 WHEN score <= 524.654883759177 THEN 0.25266640904865828 WHEN score <= 553.50479714904179 THEN 0.19464173305366364 WHEN score <= 580.71562273023721 THEN 0.13968429846983249 ELSE 0.0512398383380319 END AS pd_final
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
#> 1 574.7757     2 0.1396843
#> 2 573.1302     2 0.1396843
#> 3 519.5645     4 0.2526664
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
#>   portfolio: N 4,608 | D 444 | DR 9.64% vs pd_final 10.94% | Jeffreys p 0.9981 | binomial p 0.9982 (critical 540) | HL chi2 9.11 (p 0.1046) | multi-period z -9.93
#>   grade       n     d       dr       pd    p_jeff   p_binom light 
#>   1        2961   132    4.46%    5.12%    0.9522    0.9564 green 
#>   2         645    80   12.40%   13.97%    0.8753    0.8869 green 
#>   3         426    70   16.43%   19.46%    0.9453    0.9521 green 
#>   4         404    90   22.28%   25.27%    0.9181    0.9266 green 
#>   5         172    72   41.86%   45.00%    0.7962    0.8173 green 
#>   discrimination (score): AUC 0.7564 [0.7344, 0.7781] vs initial 0.7510 | S -0.45, p 0.6751 | KS 0.4027
#>   stability: grade PSI 0.6583 (shift, adjusted shift) at cohort 2024-10-01 | MWB up - / down - | CV 1.144 vs 0.413 (p 0.1709)
```

The summary is one row per test with its statistic, p-value and light;
the overall light is the worst of them. A row without a testable result
is grey, and grey never counts as green.

``` r

v$summary
#>                    test     level    statistic   p_value  light
#>                  <char>    <char>        <num>     <num> <char>
#>  1:            jeffreys portfolio   0.09635417 0.9980609  green
#>  2: jeffreys_grades_red     grade   0.00000000 0.7961594  green
#>  3:            binomial portfolio 540.00000000 0.9982066  green
#>  4:              normal portfolio  -2.84183069 0.9977572  green
#>  5:     hosmer_lemeshow portfolio   9.11478543 0.1045724  green
#>  6:        multi_period portfolio  -9.93415403 1.0000000  green
#>  7:      auc_vs_initial portfolio  -0.45399303 0.6750831  green
#>  8:          psi_grades portfolio   0.65828248        NA    red
#>  9: migration_mwb_upper portfolio           NA        NA   grey
#> 10:    concentration_cv portfolio   1.14435421 0.1709242  green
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
#> 1: 2023-01-01   600    59 0.1134742 0.09833333  0.8802590  green
#> 2: 2023-04-01   590    59 0.1116516 0.10000000  0.8147690  green
#> 3: 2023-07-01   572    55 0.1081034 0.09615385  0.8206871  green
#> 4: 2023-10-01   570    53 0.1086492 0.09298246  0.8870222  green
#> 5: 2024-01-01   572    53 0.1087936 0.09265734  0.8943562  green
#> 6: 2024-04-01   574    59 0.1093992 0.10278746  0.6894902  green
#> 7: 2024-07-01   565    51 0.1078757 0.09026549  0.9139784  green
#> 8: 2024-10-01   565    55 0.1071177 0.09734513  0.7713685  green
head(v$stability$psi, 3)
#>        cohort     n       psi flag_fixed   critical flag_adjusted
#>        <Date> <int>     <num>     <char>      <num>        <char>
#> 1: 2023-01-01   600 0.5818813      shift 0.02258983         shift
#> 2: 2023-04-01   590 0.6046259      shift 0.02285785         shift
#> 3: 2023-07-01   572 0.6314120      shift 0.02336389         shift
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
#>   1       95.5%    0.0%    0.0%    0.0%    0.0%    4.5%    0.0% 
#>   2        0.0%   87.6%    0.0%    0.0%    0.0%   12.4%    0.0% 
#>   3        0.0%    0.0%   83.6%    0.0%    0.0%   16.4%    0.0% 
#>   4        0.0%    0.0%    0.0%   77.7%    0.0%   22.3%    0.0% 
#>   5        0.0%    0.0%    0.0%    0.0%   58.1%   41.9%    0.0%
```

On a panel where grades move, the same function on two grade vectors
gives the full reading:

``` r

set.seed(2)
g0 <- pnl[date == as.Date("2023-01-01"), grade]
g1 <- pmin(5L, pmax(1L, g0 + sample(c(-1L, 0L, 0L, 0L, 1L), length(g0), TRUE)))
g1[sample(length(g1), 25)] <- NA
scr_migration(g0, g1, K = 5)
#> <scr_migration> 5 grades | 600 obligors | stable 70.3% | up 22.3% | down 7.5% | default 0.0% | closed 4.2%
#>   MWB upper 0.2795 | MWB lower 0.3258 | mean distance 0.297 | 0 cell(s) not decaying from the diagonal (z > 1.645)
#>   from        1       2       3       4       5 default  closed 
#>   1       73.1%   22.1%    0.0%    0.0%    0.0%    0.0%    4.8% 
#>   2       22.4%   47.1%   27.1%    0.0%    0.0%    0.0%    3.5% 
#>   3        0.0%    8.8%   73.7%   15.8%    0.0%    0.0%    1.8% 
#>   4        0.0%    0.0%   19.6%   55.4%   23.2%    0.0%    1.8% 
#>   5        0.0%    0.0%    0.0%   30.8%   61.5%    0.0%    7.7%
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
#>    grade      pd_be pd_pit_stressed back_to_ttc
#>    <int>      <num>           <num>       <num>
#> 1:     1 0.04455235      0.06490006  0.04455235
#> 2:     2 0.12395734      0.16952862  0.12395734
#> 3:     3 0.16519198      0.22088407  0.16519198
#> 4:     4 0.22181399      0.28891165  0.22181399
#> 5:     5 0.41646851      0.50518599  0.41646851
```

`scr_pd(philosophy = "pit")` applies the same map inside the PD model,
to `pd_moc` and before the floor, for a regulatory-style point-in-time
grade PD:

``` r

pd_pit <- scr_pd(gm, params = prm, philosophy = "pit", rho = rho, z = -1)
pd_pit$table[, .(grade, pd_ttc, pd_pit, pd_final)]
#>    grade     pd_ttc     pd_pit   pd_final
#>    <int>      <num>      <num>      <num>
#> 1:     1 0.05123984 0.07409494 0.07409494
#> 2:     2 0.13968430 0.18931459 0.18931459
#> 3:     3 0.19464173 0.25659874 0.25659874
#> 4:     4 0.25266641 0.32491027 0.32491027
#> 5:     5 0.45004848 0.54007219 0.54007219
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
#>        id category        method level grade       value
#>     <int>   <char>        <char> <num> <int>       <num>
#>  1:     1        C ci_timeseries  0.95     1 0.005687493
#>  2:     1        C ci_timeseries  0.95     2 0.014726959
#>  3:     1        C ci_timeseries  0.95     3 0.028449758
#>  4:     1        C ci_timeseries  0.95     4 0.029852418
#>  5:     1        C ci_timeseries  0.95     5 0.032579974
#>  6:     2        A        manual    NA     1 0.001000000
#>  7:     2        A        manual    NA     2 0.001000000
#>  8:     2        A        manual    NA     3 0.001000000
#>  9:     2        A        manual    NA     4 0.001000000
#> 10:     2        A        manual    NA     5 0.001000000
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
#> 1: min_counts      1      2  n 36, defaults 1 (minimum 30 / 10)
#> 2: min_counts    1+2      3 n 136, defaults 4 (minimum 30 / 10)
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
#> 2: 5 grades (geometric, from 7) on sample holdout | min obligors 30, min defaults 10 | 2 merge(s) | HHI 0.234, CV 0.413, HI 0.098
#> 3:                                               ci_timeseries | mean 222.6 bp | estimation error, ci_timeseries at 95% one-sided
#> 4:                                                  manual | mean 10.0 bp | unlikeliness-to-pay trigger not available before 2024
#> 5:                                                                                             PD floor 0.05% (retail_other, bcb)
#> 6:                                       5 grades | portfolio PD 14.559% -> 16.600% (MoC 204.1 bp) -> 16.600% | 0.0% at the floor
```
