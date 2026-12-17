# scorecraft: from raw table to production SQL and monitoring

This vignette takes one target from a raw table to a scorecard, a
cut-off policy, production SQL checked against R, a monitoring run and
the deliverables. It runs on `scr_demo`, a synthetic table built with
the defects real data has: the sentinel `-999`, missing values,
constants, duplicates, a redundant pair, high cardinality, pure noise
and a column (`vl_late`) that degrades in the last period only. Two
companion vignettes go deeper:
[`vignette("coarse-classing", package = "scorecraft")`](https://evandeilton.github.io/scorecraft/articles/coarse-classing.md)
on manual binning with an audit trail, and
[`vignette("alignment-and-portfolio", package = "scorecraft")`](https://evandeilton.github.io/scorecraft/articles/alignment-and-portfolio.md)
on the points scale.

## 1. Configuration

One
[`scr_config()`](https://evandeilton.github.io/scorecraft/reference/scr_config.md)
object drives every stage. A preset fixes the admission rules of the
funnel;
[`scr_presets()`](https://evandeilton.github.io/scorecraft/reference/scr_presets.md)
lists them and
[`scr_config_keys()`](https://evandeilton.github.io/scorecraft/reference/scr_config_keys.md)
documents every key.

``` r

library(scorecraft)
library(data.table)
#> 
#> Attaching package: 'data.table'
#> The following object is masked from 'package:base':
#> 
#>     %notin%
scr_presets()[, c("preset", "target_max", "min_votes", "corr_cutoff", "iv_min")]
#>       preset target_max min_votes corr_cutoff iv_min
#> 1 aggressive         15         3         0.6   0.03
#> 2   moderate         25         2         0.7   0.02
#> 3       lazy         40         1         0.8   0.02
```

The overrides below only make the run light: one thread, two consensus
voters (elastic net and xgboost), a short boosting schedule and twenty
bootstrap resamples. A development run would keep the defaults.

``` r

cfg <- scr_config("moderate", objective = "risk", verbose = FALSE, nthread = 1,
                  use_glmnet = TRUE, use_ranger = FALSE, use_lightgbm = FALSE,
                  xgb_rounds = 60, n_boot = 20)
cfg
#> <scr_config> preset "moderate" | objective "risk" | seed 2203 | threads 1
#> 
#> Convention
#>   target = 1             target = 1 is the BAD case
#>   points scale           more points = lower probability of the event (safer) [higher_is_safer]
#> 
#> Funnel
#>   variables at the end   10 to 25
#>   minimum votes          2
#>   admissible IV          [0.02, 1)  warning at 0.5
#>   correlation            0.7 (spearman)
#> 
#> Binning
#>   bins                   3 to 7, algorithm "jedi"
#>   monotonicity           numeric (weak)
#>   smallest bin           2.0%
#> 
#> Scorecard
#>   scale                  600 points at odds 50:1, PDO 20
#>   alignment              regression (10 bands)
#>   challenger             none
#>   bootstrap CI           20 resamples, 95%
#> 
#> Data
#>   sentinels              -999
#>   derived at the end     no (diagnostic only)
#>   hold-out               30.0%
#> 
#> Models
#>   enabled                glmnet, xgboost
#>   row cap                200,000
```

## 2. Selection and the funnel

[`scr_select()`](https://evandeilton.github.io/scorecraft/reference/scr_select.md)
chains the split, the triage, the optimal binning with screening and
hold-out revalidation, the redundancy pruning and the consensus of the
models. Each stage is also exported on its own
([`scr_split()`](https://evandeilton.github.io/scorecraft/reference/scr_split.md),
[`scr_triage()`](https://evandeilton.github.io/scorecraft/reference/scr_triage.md),
[`scr_bin()`](https://evandeilton.github.io/scorecraft/reference/scr_bin.md),
[`scr_model()`](https://evandeilton.github.io/scorecraft/reference/scr_model.md)).
With `date_col` the split is out-of-time by whole periods: the last
periods form the hold-out. The sibling target `churn` is dropped so that
it cannot become a candidate.

``` r

res <- scr_select(scr_demo, "default", config = cfg, drop = c("id", "churn"),
                  date_col = "ref_date")
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns
#> min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met;
#> control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff):
#> vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp,
#> vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
res
#> <scr_result> target "default"
#>   4,200 rows (train 2,800 / hold-out 1,400) | split out-of-time at 2026-05-01
#>   event: 14.25% on train, 14.50% on hold-out | 0.9s
#>   convention: risk (target=1 is the bad case)
#> 
#> Funnel
#>   candidates        37 ############################
#>   1. triage         37 ############################
#>   2. binning        37 ############################
#>   3. screening      22 #################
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
#> 
#> Warnings
#>   - 3 derived flag(s) outside the deliverable by policy (allow_derived_final)
```

Binning works on the weight of evidence. For bin $`i`$ of a variable,
with $`e_i`$ events and $`n_i`$ non-events out of totals $`E`$ and
$`N`$,

``` math
\mathrm{WOE}_i = \ln\frac{e_i / E}{n_i / N}, \qquad
\mathrm{IV} = \sum_i \left(\frac{e_i}{E} - \frac{n_i}{N}\right)\mathrm{WOE}_i .
```

The WOE is the log of the event share over the non-event share, so a bin
riskier than average has a positive WOE. This is the opposite sign to
the good-over-bad convention of Siddiqi (2017); under it the logistic
coefficients on the WOE columns are expected to be positive, and the
sign check of the scorecard tests exactly that. The preset admits an IV
in $`[0.02, 1)`$ and warns from 0.5, where leakage is more likely than
signal.

The funnel is the audit trail: every input column, the stage it left at
and why. No candidate is dropped from the report.

``` r

table(scr_funnel(res, cols = "all")$exit_stage)
#> 
#>            00.config            01.triage         03.screening 
#>                    3                    7                   15 
#>           04.holdout       05.correlation 05b.derived_excluded 
#>                    3                    1                    3 
#>          07.approved 
#>                   15
head(scr_funnel(res, only_selected = TRUE)[, .(feature, total_iv, iv_holdout, ks, psi, psi_flag_adjusted)])
#>         feature   total_iv iv_holdout        ks         psi psi_flag_adjusted
#>          <char>      <num>      <num>     <num>       <num>            <char>
#> 1:  vl_score_01 0.38498373 0.28622340 0.2669136 0.002979283            stable
#> 2: vl_redundant 0.17892419 0.11464995 0.1603279 0.006635318            stable
#> 3:  vl_score_03 0.12780482 0.09368258 0.1325325 0.007906538            stable
#> 4:  vl_score_04 0.12534567 0.13524382 0.1314365 0.003063543            stable
#> 5:      ds_band 0.07980052 0.07804157 0.1100565 0.001317467            stable
#> 6:    ds_region 0.08497314 0.09714339 0.1141337 0.006365199            stable
```

`vl_late` is approved, but its PSI between train and hold-out is already
flagged as a shift. Section 8 shows where that comes from.

## 3. The scorecard

[`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md)
fits a logistic regression on the WOE columns of the shortlist, checks
the signs and aligns the logit to the declared scale: 600 points at odds
of 50:1 (non-event to event), doubling every 20 points. How the
alignment and the points are computed is the subject of the alignment
vignette.

``` r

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
all(sc$sign_check$coef > 0)
#> [1] TRUE
scr_score_metrics(sc)[, .(sample, auc, auc_lo, auc_hi, ks, gini)]
#>     sample       auc    auc_lo    auc_hi        ks      gini
#>     <char>     <num>     <num>     <num>     <num>     <num>
#> 1:   train 0.8175823 0.7989855 0.8306014 0.4958387 0.6351645
#> 2: holdout 0.7510278 0.7154129 0.7866212 0.3853023 0.5020556
```

Every discrimination figure carries a bootstrap interval. The hold-out
figures, not the training ones, are the ones to quote.

## 4. Cut-off and strategy

### The sweep

[`scr_cutoff()`](https://evandeilton.github.io/scorecraft/reference/scr_cutoff.md)
takes candidate cuts at quantiles of the score **on train** and applies
them **frozen** to the hold-out, so both samples answer the same
question at the same score.

``` r

ct <- scr_cutoff(sc, n_cuts = 8)
ct
#> <scr_cutoff> target "default" | 8 cuts frozen on train | safe side: high score
#>        cut     %safe    ev.safe   ev.risky   ev.avoid       KS
#>      507.0     88.4%     11.47%     37.65%      30.0%    0.216
#>      524.1     78.6%      9.36%     33.44%      49.3%    0.326
#>      537.9     67.9%      7.89%     28.51%      63.1%    0.362
#>      549.6     55.4%      6.32%     24.64%      75.9%    0.365
#>      561.3     43.4%      4.78%     21.94%      85.7%    0.340
#>      572.8     33.0%      3.46%     19.94%      92.1%    0.294
#>      585.4     22.7%      3.46%     17.74%      94.6%    0.202
#>      602.7     12.0%      2.98%     16.07%      97.5%    0.112
ct$table[cut == ct$cuts[4], .(sample, cut, pct_safe, event_rate_safe, events_avoided_pct, ks_at_cut)]
#>     sample   cut  pct_safe event_rate_safe events_avoided_pct ks_at_cut
#>     <char> <num>     <num>           <num>              <num>     <num>
#> 1:   train 549.6 0.5553571      0.04180064          0.8370927 0.4576675
#> 2: holdout 549.6 0.5535714      0.06322581          0.7586207 0.3651370
```

`%safe` is the approval rate, `ev.safe` and `ev.risky` the event rates
on each side, and `ev.avoid` the share of all events that fall on the
risky side, the events the cut would decline. `KS` at the cut is the
distance between that share and the share of non-events declined with
them. The cut with the largest KS separates the populations best; it is
not the cut the business should necessarily choose.

### The strategy table

[`scr_strategy()`](https://evandeilton.github.io/scorecraft/reference/scr_strategy.md)
gives each score band (the training deciles, frozen) an expected profit
per account,
$`EP = (1 - p)\,\text{revenue\_good} - p\,\text{loss\_bad}`$, with
break-even event rate `revenue_good / (revenue_good + loss_bad)`. With
1,080 per good account and 4,500 per bad one, break-even is 19.35%. A
band below break-even is approved, one up to 25% above it goes to
review, and the rest is declined; `decisions` imposes a policy by hand.

``` r

st <- scr_strategy(sc, revenue_good = 1080, loss_bad = 4500)
st
#> <scr_strategy> target "default" | objective risk | rule breakeven | sample holdout
#>   break-even event rate: 19.35% (revenue 1080, loss 4500)
#>   band                       vol%    event log_odds decision     EP/acct       profit
#>   (605, Inf]                10.4%    2.76%   -1.788 approve       926.07       134280
#>   (588,605]                  9.7%    2.94%   -1.722 approve       915.88       124560
#>   (577,588]                  9.6%    4.44%   -1.294 approve       832.00       112320
#>   (566,577]                 10.1%    7.09%   -0.798 approve       684.26        96480
#>   (555,566]                  9.8%   11.68%   -0.249 approve       428.32        58680
#>   (545,555]                 10.2%   11.89%   -0.229 approve       416.64        59580
#>   (534,545]                 12.1%   18.93%    0.320 approve        23.43         3960
#>   (521,534]                  8.5%   15.13%    0.050 approve       235.97        28080
#>   (505,521]                  9.1%   28.91%    0.874 decline      -532.97       -68220
#>   [-Inf,505]                10.5%   40.14%    1.375 decline     -1159.59      -170460
#>   event and non-event distributions cross at score 545.1 (KS 0.371)
st$table[, .(band, event_rate = round(event_rate, 4), decision, cum_pct = round(cum_pct, 3), cum_profit)]
#>           band event_rate decision cum_pct cum_profit
#>         <char>      <num>   <char>   <num>      <num>
#>  1: (605, Inf]     0.0276  approve   0.104     134280
#>  2:  (588,605]     0.0294  approve   0.201     258840
#>  3:  (577,588]     0.0444  approve   0.297     371160
#>  4:  (566,577]     0.0709  approve   0.398     467640
#>  5:  (555,566]     0.1168  approve   0.496     526320
#>  6:  (545,555]     0.1189  approve   0.598     585900
#>  7:  (534,545]     0.1893  approve   0.719     589860
#>  8:  (521,534]     0.1513  approve   0.804     617940
#>  9:  (505,521]     0.2891  decline   0.895     549720
#> 10: [-Inf,505]     0.4014  decline   1.000     379260
```

The lowest approved band has an event rate of 17.4%, above the portfolio
rate of 14.5%, yet a positive expected profit: declining it would look
prudent and lose money. The cumulative profit peaks at that band.
`loss_bad` is a flat loss per bad account here; in an IRB setting it is
the product of the exposure at default and the loss given default,
modeled in the article on [LGD and
EAD](https://evandeilton.github.io/scorecraft/articles/lgd-and-ead-under-irb.html)
and combined in [expected loss and
capital](https://evandeilton.github.io/scorecraft/articles/expected-loss-and-capital.html).

The table also carries the two distributions the score separates:
`pct_event` and `pct_nonevent` are the band’s shares of all events and
of all non-events, and `log_odds`, the log of their ratio `odds_event`,
is the WOE of the band, positive exactly when the band event rate is
above the portfolio rate. The two distributions cross where their
cumulative shares are furthest apart, at the KS of the table;
`st$crossing` records that boundary, and `rule = "crossing"` approves
the bands on its safe side and declines the rest, a cut that needs no
revenue or loss figures.

``` r

st$crossing[c("cut", "ks", "single_crossing")]
#> $cut
#> [1] 545.1158
#> 
#> $ks
#> [1] 0.3708409
#> 
#> $single_crossing
#> [1] TRUE
scr_strategy(sc, rule = "crossing")$table[, .(band, event_rate = round(event_rate, 4),
                                              log_odds = round(log_odds, 3), decision)]
#>           band event_rate log_odds decision
#>         <char>      <num>    <num>   <char>
#>  1: (605, Inf]     0.0276   -1.788  approve
#>  2:  (588,605]     0.0294   -1.722  approve
#>  3:  (577,588]     0.0444   -1.294  approve
#>  4:  (566,577]     0.0709   -0.798  approve
#>  5:  (555,566]     0.1168   -0.249  approve
#>  6:  (545,555]     0.1189   -0.229  approve
#>  7:  (534,545]     0.1893    0.320  decline
#>  8:  (521,534]     0.1513    0.050  decline
#>  9:  (505,521]     0.2891    0.874  decline
#> 10: [-Inf,505]     0.4014    1.375  decline
```

The crossing falls one band above break-even and declines the 17.4%
band: the prudent cut that loses money.

## 5. Reject inference

The scorecard is fitted on accounts that were accepted and therefore
have an outcome. Classical reject inference (parceling, augmentation,
extrapolation) assigns outcomes to the declined applicants, and it
cannot be validated on the data at hand: every method rests on an
assumption about the rejects that the accepts cannot test (Hand and
Henley, 1993).
[`scr_reject()`](https://evandeilton.github.io/scorecraft/reference/scr_reject.md)
therefore makes no such assignment. It states the population scope,
measures the coverage of each score band and reports a sensitivity band:
the event rate each band would have if the applicants without an outcome
were 2, 4 or 8 times worse than the accepted ones in the same band.

To see the coverage problem, the hold-out vintages play the booked
accounts and an old policy is simulated on the training rows: an older
score (the new one plus noise) declined its lowest 30%, and policy rules
declined a further 5% above that cut (high-side overrides). The declined
rows form the applicants without an outcome. The booked accounts also
contain applicants below the old cut (low-side overrides), which is why
the lowest bands keep some outcomes.

``` r

set.seed(11)
train <- scr_demo[res$split$train_idx, ]
old_score <- scr_apply(sc, train)$score + stats::rnorm(nrow(train), sd = 20)
declined <- old_score < stats::quantile(old_score, 0.30) | stats::runif(nrow(train)) < 0.05
ttd <- rbind(scr_demo[res$split$holdout_idx, ], train[declined, ])
booked <- rep(c(TRUE, FALSE), c(length(res$split$holdout_idx), sum(declined)))
rj <- scr_reject(sc, population = ttd, accepted = booked)
rj
#> <scr_reject> target "default" | multipliers 2x, 4x, 8x
#>   The full population has 2,326 rows, of which 1,400 (60.2%) have an observed outcome. The rest enter only the sensitivity band, under declared multipliers.
#>   observed event rate: 14.50%
#>   implied rate if the population without outcome is 2x worse: 28.78%
#>   implied rate if the population without outcome is 4x worse: 40.31%
#>   implied rate if the population without outcome is 8x worse: 46.76%
#>   bands with weak coverage: (605, Inf] (few_events), (588,605] (few_events), (577,588] (few_events), (566,577] (few_events), (555,566] (few_events), (545,555] (few_events), (521,534] (few_events)
rj$coverage[, .(band, n_dev, n_unknown, coverage = round(coverage, 2), coverage_flag)]
#>           band n_dev n_unknown coverage coverage_flag
#>         <char> <int>     <int>    <num>        <char>
#>  1: (605, Inf]   145        12     0.92    few_events
#>  2:  (588,605]   136        12     0.92    few_events
#>  3:  (577,588]   135        17     0.89    few_events
#>  4:  (566,577]   141        15     0.90    few_events
#>  5:  (555,566]   137        33     0.81    few_events
#>  6:  (545,555]   143        68     0.68    few_events
#>  7:  (534,545]   169       106     0.61            ok
#>  8:  (521,534]   119       168     0.41    few_events
#>  9:  (505,521]   128       226     0.36            ok
#> 10: [-Inf,505]   147       269     0.35            ok
```

Coverage falls from the safest band to the riskiest, which is where the
rejects sit. `few_events` marks bands with fewer than 30 events, where
the observed rate is itself fragile, and `no_outcome` bands with none.
The `TOTAL` rows of `rj$sensitivity` are the headline: the observed rate
and what it becomes under each declared multiplier. The analyst states
the multiplier the business is prepared to defend; the package does not
choose it.

## 6. Scoring and reasons

[`scr_apply()`](https://evandeilton.github.io/scorecraft/reference/scr_apply.md)
reproduces in R what the production SQL does: the frozen pre-processing
(training median for missing and sentinel values, `"MISSING"` for absent
categories), the frozen bins and the points. Nothing is refitted.

``` r

new <- head(scr_demo, 5)
scr_apply(sc, new, what = "all")[, .(prob = round(prob, 4), score = round(score, 2), score_points,
                                     vl_score_01_woe = round(vl_score_01_woe, 3), vl_score_01_points)]
#>      prob  score score_points vl_score_01_woe vl_score_01_points
#>     <num>  <num>        <num>           <num>              <num>
#> 1: 0.0429 574.78          575           0.791                -26
#> 2: 0.0454 573.13          574          -0.621                 21
#> 3: 0.2469 519.56          521           0.152                 -5
#> 4: 0.3493 505.90          505           0.152                 -5
#> 5: 0.2963 512.63          511           0.152                 -5
```

`score` is exact (`a + b * logit`); `score_points` is the sum of the
whole points of each bin, which is what a points table on paper gives.
[`scr_reasons()`](https://evandeilton.github.io/scorecraft/reference/scr_reasons.md)
returns the decline reasons: the variables whose points fall furthest
below a reference, the mean points on the training population by default
(`reference = "max"` uses the best bin).

``` r

scr_reasons(sc, new, k = 2)
#>        reason_1 shortfall_1     reason_2 shortfall_2
#>          <char>       <num>       <char>       <num>
#> 1:  vl_score_01    31.03821 vl_redundant   16.972143
#> 2:  vl_score_04    10.53643      vl_late    5.779643
#> 3:  vl_score_03    21.45464      vl_late   14.779643
#> 4:    ds_region    16.02071      ds_band   14.900357
#> 5: vl_redundant    24.97214  vl_score_08   12.234643
```

## 7. Production SQL

[`scr_sql()`](https://evandeilton.github.io/scorecraft/reference/scr_sql.md)
on a scorecard emits three blocks: a CTE with the pre-processing frozen
on train, a CTE with the WOE and bin index from the cut points at full
precision, and the final `SELECT` with the exact score, the points per
variable and the whole-points score. `what = "all"` adds the bin label
and the WOE of every variable next to its points, and `keep_columns`
carries key columns through untransformed, so the output can be joined
back to the customer. Fourteen dialects are supported; `file` writes the
script.

``` r

sql <- scr_sql(sc, table = "prd.customers", dialect = "databricks",
               what = "all", keep_columns = c("id", "ref_date"))
length(sql)
#> [1] 576
cat(grep("^-- (Scale|score =)", sql, value = TRUE), sep = "\n")
#> -- Scale: 600 points at odds 50:1 (safe:event), PDO 20 | higher_is_safer
#> -- score = 488.6450084717751 + -27.731628030542179 * logit | base_points = 539
i <- max(which(sql == "SELECT"))
cat(sql[i:(i + 6)], sep = "\n")
#> SELECT
#>     id,
#>     ref_date,
#>     538.71171457023877
#>       + -33.171157784988424 * vl_score_01_woe
#>       + -29.393716290733934 * vl_redundant_woe
#>       + -33.644386091137221 * vl_score_03_woe
```

The claim that R and SQL agree is tested in the package; here it is also
demonstrated. DuckDB runs in-process and executes the `duckdb` dialect
on `scr_demo`.

``` r

con <- DBI::dbConnect(duckdb::duckdb(), config = list(threads = "1"))
DBI::dbWriteTable(con, "scr_demo", scr_demo)
got <- DBI::dbGetQuery(con, paste(scr_sql(sc, table = "scr_demo", dialect = "duckdb", what = "all",
                                          keep_columns = "id"), collapse = "\n"))
DBI::dbDisconnect(con, shutdown = TRUE)
got <- got[order(got$id), ]
exp <- scr_apply(sc, scr_demo, what = "all")
all.equal(got$score, exp$score)
#> [1] TRUE
identical(as.numeric(got$score_points), as.numeric(exp$score_points))
#> [1] TRUE
all(vapply(sc$features, function(f) isTRUE(all.equal(got[[paste0(f, "_points")]], exp[[paste0(f, "_points")]])) &&
             isTRUE(all.equal(got[[paste0(f, "_woe")]], exp[[paste0(f, "_woe")]])), logical(1)))
#> [1] TRUE
```

The exact score agrees to floating-point precision; the whole points and
the WOE of every variable agree for every row.

## 8. Monitoring

[`scr_monitor()`](https://evandeilton.github.io/scorecraft/reference/scr_monitor.md)
scores a new table with the frozen scorecard and recomputes, per period
of `date_col`, the score PSI against the training distribution on frozen
bands, the CSI of every variable with the signed points shift and, when
the target is present, the performance by vintage. It schedules nothing.
Here the new data are `scr_demo` itself: the first four periods are the
training vintages, the last two the hold-out.

``` r

mo <- scr_monitor(sc, scr_demo, date_col = "ref_date", target = "default", n_boot = 20)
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
```

Every PSI carries two thresholds. `fixed` is the rule of thumb of 0.10
for a moderate shift and 0.25 for action (Siddiqi, 2017), which has no
statistical derivation and ignores how many rows produced the number.
`critical` is the sample-size-adjusted value at level `alpha`: with no
shift, the PSI over $`B`$ bands from $`n`$ base and $`m`$ comparison
rows behaves like $`(1/n + 1/m)\,\chi^2_{B-1}`$ (Yurdakul and Naranjo,
2020). With 2,800 training rows, 700 rows per period and ten bands the
critical value is about 0.03, so the fixed 0.10 would let a real shift
pass unflagged.

The CSI applies the same statistic to each variable’s bins. It is
unsigned; the `points_shift` gives the direction: the change in bin
shares weighted by the points of each bin, the amount by which the
variable moved the mean score. `vl_late` is stable for five periods and
then shifts far above both thresholds:

``` r

mo$csi[variable == "vl_late", .(period, csi = round(csi, 4), flag_fixed, flag_adjusted,
                                points_shift = round(points_shift, 2))]
#>        period    csi flag_fixed flag_adjusted points_shift
#>        <char>  <num>     <char>        <char>        <num>
#> 1: 2026-01-01 0.0068     stable        stable         0.52
#> 2: 2026-02-01 0.0148     stable        stable        -0.21
#> 3: 2026-03-01 0.0029     stable        stable        -0.02
#> 4: 2026-04-01 0.0037     stable        stable        -0.30
#> 5: 2026-05-01 0.0081     stable        stable        -0.36
#> 6: 2026-06-01 0.4188      shift         shift         1.84
```

A vintage with fewer events than the plan’s minimum (100) is marked
`insufficient events`: its AUC is shown but no verdict is drawn from it.
The first four vintages were used for training, so their higher AUC is
expected; the comparison that matters is between successive production
periods and the scorecard’s own hold-out interval. For grade migration
and the traffic lights of a PD model, see [PD calibration and rating
grades](https://evandeilton.github.io/scorecraft/articles/pd-calibration-and-grades.html).

### The monitoring plan

The thresholds are a contract, not a default buried in code.
[`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md)
stores it as `sc$monitoring_plan`,
[`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md)
writes it to the `Monitoring_Plan` sheet, and `scr_monitor(plan = )`
reads it back, from the table or from the workbook. Edit the plan and
the flags follow it:

``` r

plan <- sc$monitoring_plan
plan[plan$item != "threshold_source", ]
#>                          item
#> 1    psi_score_fixed_moderate
#> 2      psi_score_fixed_action
#> 3          psi_adjusted_alpha
#> 4 csi_variable_fixed_moderate
#> 5   csi_variable_fixed_action
#> 6                 score_bands
#> 7       min_events_per_period
#>                                                                           value
#> 1                                                                          0.10
#> 2                                                                          0.25
#> 3                                                                          0.05
#> 4                                                                          0.10
#> 5                                                                          0.25
#> 6 504.74 | 521.3 | 533.75 | 545.12 | 555.23 | 566.09 | 576.78 | 588.39 | 605.41
#> 7                                                                           100
plan$value[plan$item == "min_events_per_period"] <- "90"
mo2 <- scr_monitor(sc, scr_demo, date_col = "ref_date", target = "default", n_boot = 20, plan = plan)
data.table(period = mo$vintage$period, events = mo$vintage$events,
           status_default = mo$vintage$status, status_edited = mo2$vintage$status)
#>        period events status_default status_edited
#>        <char>  <int>         <char>        <char>
#> 1: 2026-01-01     99   insufficient            ok
#> 2: 2026-02-01    102             ok            ok
#> 3: 2026-03-01     96   insufficient            ok
#> 4: 2026-04-01    102             ok            ok
#> 5: 2026-05-01     98   insufficient            ok
#> 6: 2026-06-01    105             ok            ok
```

With the minimum lowered to 90 events, the three vintages that were
marked insufficient now receive a verdict. The change lives in the plan,
where a validator can see it, not in the code.

## 9. Deliverables

[`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md)
writes the selection workbook, the SQL and a Markdown summary for an
`scr_result`, and the scorecard, validation and strategy workbooks plus
the SQL for an `scr_scorecard`. The objects computed above can be passed
in, so the workbooks carry what was read in this session. `stamp = TRUE`
(the default) writes into a new timestamped directory, so an earlier run
is never overwritten.

``` r

out <- file.path(tempdir(), "scorecraft-get-started")
files_res <- scr_export(res, out, stamp = FALSE)$files
files_sc  <- scr_export(sc, out, stamp = FALSE, cutoff = ct, strategy = st, reject = rj,
                        monitor = mo)$files
basename(unlist(c(files_res, files_sc)))
#> [1] "selection_default.xlsx"  "sql_woe_default.sql"    
#> [3] "summary_default.md"      "scorecard_default.xlsx" 
#> [5] "validation_default.xlsx" "strategy_default.xlsx"  
#> [7] "sql_score_default.sql"   "sql_woe_default.sql"
mo3 <- scr_monitor(sc, scr_demo, date_col = "ref_date", target = "default", n_boot = 20,
                   plan = files_sc$strategy)
identical(mo3$psi$flag_adjusted, mo$psi$flag_adjusted)
#> [1] TRUE
```

Every sheet is sanitized before it is written (a cell starting with `=`,
`+`, `-` or `@` cannot become a formula), and each workbook is verified
after writing.
[`?scr_export`](https://evandeilton.github.io/scorecraft/reference/scr_export.md)
lists the sheets.

## 10. Before go-live

1.  **Split and figures.** The split is out-of-time and the hold-out
    figures, with their intervals, are the ones quoted.
2.  **Policy.** The cut-off and the bands come from
    [`scr_cutoff()`](https://evandeilton.github.io/scorecraft/reference/scr_cutoff.md)
    and
    [`scr_strategy()`](https://evandeilton.github.io/scorecraft/reference/scr_strategy.md)
    with revenue and loss figures the business signed off, and the
    reject coverage and multiplier are written down with them.
3.  **SQL.** The script in production is the exported one, with `table`
    and `keep_columns` set, and its output was compared with
    [`scr_apply()`](https://evandeilton.github.io/scorecraft/reference/scr_apply.md)
    on the same rows after deployment.
4.  **Reasons.**
    [`scr_reasons()`](https://evandeilton.github.io/scorecraft/reference/scr_reasons.md)
    is the source of decline reasons, with the reference stated in the
    policy.
5.  **Monitoring.** The monitoring plan is filed with the deliverables,
    and `scr_monitor(plan = )` runs on every new period.

## Appendix: from a database

In production the table lives in a warehouse.
[`scr_connect()`](https://evandeilton.github.io/scorecraft/reference/scr_connect.md)
opens a DBI connection: with a `dsn` through ODBC (forcing
`bigint = "numeric"`, so a BIGINT is not read as a high-cardinality
categorical), with a `driver` through any DBI driver. SQLite stands in
for the warehouse here. It has no date type, so `ref_date` is stored as
text, which the split reads as a date.

``` r

con <- scr_connect(driver = RSQLite::SQLite(), dbname = ":memory:")
d <- scr_demo
d$ref_date <- as.character(d$ref_date)
DBI::dbWriteTable(con, "dtm", d)
nrow(scr_fetch(con, "dtm", sample_frac = 0.5, seed = 42))
#> SQL: select * from dtm where ((abs(random()) % 1000000) / 1000000.0) <= 0.5
#> [1] 2052
nrow(scr_fetch(con, "dtm", max_rows = 1000))
#>   cap of 1,000 rows: fraction reduced from 1.0000 to 0.2381 (table has 4,200)
#> SQL: select * from dtm where ((abs(random()) % 1000000) / 1000000.0) <= 0.23809523809523808
#> [1] 1011
```

[`scr_fetch()`](https://evandeilton.github.io/scorecraft/reference/scr_fetch.md)
samples **on the server**: the fraction becomes a `WHERE` clause on a
random expression chosen by the connection class, and `max_rows` lowers
the fraction so that the expected count fits under the cap. The query is
echoed while
[`scr_verbose()`](https://evandeilton.github.io/scorecraft/reference/scr_verbose.md)
is on.

[`scr_run()`](https://evandeilton.github.io/scorecraft/reference/scr_run.md)
chains fetch and selection over several targets, dropping each sibling
target from the candidates and recording a failure on one target without
stopping the others. With `date_col` the split is out-of-time, as in
section 2, and the table name is recorded for the SQL.

``` r

rs <- scr_run(con, "dtm", targets = c("default", "churn"), config = cfg, drop = "id",
              date_col = "ref_date")
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns
#> min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met;
#> control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff):
#> vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp,
#> vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
#> Warning: 5 feature(s) do not meet the binning constraints (see summary columns
#> min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met;
#> control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff):
#> vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp,
#> vl_partial_01__sp.
rs
#> <scr_runset> 2 target(s): 2 succeeded, 0 failed
#> 
#>   target           rows approved      AUC       KS
#>   default         4,200       15   0.7462   0.3773
#>   churn           4,200       11   0.7624   0.3973
c(split = rs$default$split$method, cutoff = rs$default$split$cutoff,
  table = rs$default$config$sql_table)
#>         split        cutoff         table 
#> "out-of-time"  "2026-05-01"         "dtm"
DBI::dbDisconnect(con)
```

## Next steps

- [`vignette("coarse-classing", package = "scorecraft")`](https://evandeilton.github.io/scorecraft/articles/coarse-classing.md):
  replacing optimal bins by business bands, with every decision in a
  ledger.
- [`vignette("alignment-and-portfolio", package = "scorecraft")`](https://evandeilton.github.io/scorecraft/articles/alignment-and-portfolio.md):
  the points scale, odds orientation, challengers and rescaling.
- From the scorecard to IRB risk parameters: [PD calibration and rating
  grades](https://evandeilton.github.io/scorecraft/articles/pd-calibration-and-grades.html),
  [LGD and
  EAD](https://evandeilton.github.io/scorecraft/articles/lgd-and-ead-under-irb.html)
  and [expected loss and
  capital](https://evandeilton.github.io/scorecraft/articles/expected-loss-and-capital.html).

## References

Hand, D. J. and Henley, W. E. (1993). Can reject inference ever work?
*IMA Journal of Mathematics Applied in Business and Industry*, 5(1),
45-55.

Siddiqi, N. (2017). *Intelligent Credit Scoring: Building and
Implementing Better Credit Risk Scorecards*, 2nd edition. Wiley.

Yurdakul, B. and Naranjo, J. (2020). Statistical properties of the
population stability index. *Journal of Risk Model Validation*, 14(4),
89-100.
