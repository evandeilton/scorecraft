# Score studies

A score is validated with an AUC, but it is used through cuts: who is
approved, who is reviewed, who gets the retention offer. The score
studies of `scorecraft` answer the questions that come with the cuts.
How does the event rate move along the score? Which few groups can be
named and defended? Is the score still fit on new data? What can be
promised about a group, and with what confidence? Where should the cut
be under a budget or a team’s capacity? How do two scores read on the
same customers relate? When the event rate moves, is it the population
or the score bands? Does one score serve every segment?

Every study aggregates the scored rows once into a table of counts and
works on that table afterwards, so a study of millions of rows costs one
grouped pass plus work proportional to the number of distinct scores.
The exceptions are the rank association of
[`scr_score_cross()`](https://evandeilton.github.io/scorecraft/reference/scr_score_cross.md),
which sorts the rows of the two scores once more, and
[`scr_detection()`](https://evandeilton.github.io/scorecraft/reference/scr_detection.md),
which sorts the rows of the entities with an event.

## 1. Three scores on the demo data

The demo table carries a risk target (`default`) and a propensity target
(`churn`) on the same customers. A light configuration fits a credit
scorecard, a mirrored copy of it read as a fraud score (a higher score
means more risk), and a churn scorecard. The split is out-of-time on
`ref_date`, so both targets share the same hold-out rows.

``` r

library(scorecraft)
library(data.table)
cfg <- scr_config(verbose = FALSE, nthread = 1, use_glmnet = TRUE, use_ranger = FALSE,
                  use_lightgbm = FALSE, xgb_rounds = 60, n_boot = 20)
res <- scr_select(scr_demo, "default", config = cfg, drop = c("id", "churn"),
                  date_col = "ref_date")
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns
#> min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met;
#> control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff):
#> vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp,
#> vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
credit <- scr_scorecard(res)
fraud <- scr_scorecard(res, direction = "higher_is_riskier")

cfg_churn <- scr_config(objective = "propensity", verbose = FALSE, nthread = 1, use_glmnet = TRUE,
                        use_ranger = FALSE, use_lightgbm = FALSE, xgb_rounds = 60, n_boot = 20)
res_churn <- scr_select(scr_demo, "churn", config = cfg_churn, drop = c("id", "default"),
                        date_col = "ref_date")
#> Warning: 5 feature(s) do not meet the binning constraints (see summary columns
#> min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met;
#> control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff):
#> vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp,
#> vl_partial_01__sp.
churn <- scr_scorecard(res_churn)
```

## 2. Credit: bands, tiers and lights

[`scr_bands()`](https://evandeilton.github.io/scorecraft/reference/scr_bands.md)
cuts the score into bands of equal share **frozen on the training
sample** and reads them on the hold-out. Each band reports its event
rate with a Jeffreys interval, the lift over the overall rate, the
cumulative capture of events and the KS at its lower edge; the last
column is the Holm-adjusted p-value of a one-sided Fisher test that the
band is riskier than the band before it (a rank-order reversal).

``` r

b <- scr_bands(credit, n_bands = 10, n_boot = 50, seed = 1)
b
#> <scr_study_bands> target "default" | objective risk | higher_is_safer
#>   bands frozen on 'train', read on 'holdout' | 10 requested, 10 effective (uniform)
#>   sample             n    events     rate AUC [95% CI]           Gini     KS     IV     PSI  reversals
#>   train          2,800       399   14.25% 0.8176 [0.798, 0.833]  0.635  0.496  1.549       -         0
#>   holdout        1,400       203   14.50% 0.7510 [0.716, 0.769]  0.502  0.385  0.896  0.0078         0
#> 
#> Bands on 'holdout' (event-richest first; 95% Jeffreys interval of the rate)
#>   band score                        pct rate [lo, hi]                 lift  capture     KS p_rev_adj
#>      1 [-Inf, 504.7274)           10.5% 40.14% [32.47%, 48.19%]       2.77    29.1%  0.217         -
#>      2 [504.7274, 521.291)         9.1% 28.91% [21.59%, 37.17%]       1.99    47.3%  0.323     1.000
#>      3 [521.291, 533.7367)         8.5% 15.13% [9.56%, 22.37%]        1.04    56.2%  0.328     1.000
#>      4 [533.7367, 545.1158)       12.1% 18.93% [13.58%, 25.34%]       1.31    71.9%  0.371     1.000
#>      5 [545.1158, 555.2283)       10.2% 11.89% [7.36%, 17.94%]        0.82    80.3%  0.349     1.000
#>      6 [555.2283, 566.0878)        9.8% 11.68% [7.11%, 17.84%]        0.81    88.2%  0.327     1.000
#>      7 [566.0878, 576.8057)       10.1% 7.09% [3.70%, 12.21%]         0.49    93.1%  0.267     1.000
#>      8 [576.8057, 588.4253)        9.6% 4.44% [1.88%, 8.93%]          0.31    96.1%  0.189     1.000
#>      9 [588.4253, 605.419)         9.7% 2.94% [1.00%, 6.84%]          0.20    98.0%  0.098     1.000
#>     10 [605.419, Inf)             10.4% 2.76% [0.94%, 6.42%]          0.19   100.0%  0.000     1.000
```

The hold-out shows 0 significant reversal(s) of the rank order, and the
summary compares the AUC on train and on the hold-out with bootstrap
intervals. A band with a wide interval is a band with few events; the
interval, not the point rate, is what a policy should be read against.

Ten bands are too many to name in a credit policy.
[`scr_tiers()`](https://evandeilton.github.io/scorecraft/reference/scr_tiers.md)
groups the score into a few tiers by an exact dynamic program: every
tier holds at least 5% of the volume and 20 events and non-events,
adjacent tiers differ by a one-sided Fisher test, and among the
segmentations that meet those constraints the one with the best binomial
likelihood wins. `round_to` moves the cuts to round numbers, and
`n_boot` refits on resampled counts to show how stable each cut is.

``` r

tr <- scr_tiers(credit, n_tiers = 5, round_to = 5, n_boot = 30, seed = 1)
tr
#> <scr_study_tiers> target "default" | measure risk | higher_is_safer
#>   optimal (deviance) | 5 tiers requested, 5 achieved | fitted on 'train' | cuts rounded to 5
#>   cuts: 500, 515, 540, 565
#>   sample             n    events     rate     IV     PSI  tiers  monotone  distinct
#>   train          2,800       399   14.25%  1.474       -      5       yes       yes
#>   holdout        1,400       203   14.50%  0.846  0.0018      5       yes        no
#> 
#> Tiers on 'holdout' (event-richest first)
#>   tier label              score                        pct     rate [95% CI]               p_adj
#>      5 01.very high       [-Inf, 500)                 8.6%   41.32% [32.84%, 50.22%]       0.110
#>      4 02.high            [500, 515)                  6.9%   32.29% [23.57%, 42.06%]       0.033
#>      3 03.medium          [515, 540)                 19.1%   20.60% [16.08%, 25.75%]       0.008
#>      2 04.low             [540, 565)                 25.0%   12.00% [8.91%, 15.71%]        0.000
#>      1 05.very low        [565, Inf)                 40.4%    4.42% [2.95%, 6.35%]             -
#> 
#> Stability (30 resamples): tier agreement 89.6%, same tier count 100.0%
tr$stability$cuts
#>      cut    score   median      q25      q75      iqr n_same
#>    <int>    <num>    <num>    <num>    <num>    <num>  <num>
#> 1:     1 499.4756 502.4280 499.4756 506.2669 6.791281     30
#> 2:     2 515.3074 518.5146 515.3074 518.5146 3.207158     30
#> 3:     3 541.1000 541.1000 539.8470 542.2368 2.389807     30
#> 4:     4 567.2144 567.2144 561.5624 568.1807 6.618370     30
```

The tiers are fitted on train, so the hold-out tells whether they hold.
Its summary line reads `monotone` “yes”: the event rate rises from tier
to tier on the hold-out too. The interquartile range of each refitted
cut, in score points, shows which boundaries the data pins down and
which ones a different sample would move.

[`scr_rag()`](https://evandeilton.github.io/scorecraft/reference/scr_rag.md)
turns the comparison of the hold-out with train into red, amber and
green lights for discrimination, calibration, stability and the
variables of the scorecard, each lit only when its confidence interval
or test shows a deviation.

``` r

rg <- scr_rag(credit, n_boot = 50, seed = 1)
rg$summary
#>     sample  group discrimination calibration stability variables overall reason
#>     <char> <char>         <char>      <char>    <char>    <char>  <char> <char>
#> 1: holdout    all            red       green     green     amber     red
```

## 3. Fraud: tail bands, action tiers and a daily capacity

A fraud score is read at its tail: the riskiest 2%, 5% or 10% of the
traffic, not its deciles. `spacing = "tail"` places the cuts at
cumulative shares counted from the event-rich end, here the high scores.

``` r

bf <- scr_bands(fraud, spacing = "tail", tail_probs = c(0.02, 0.05, 0.10, 0.20, 0.50), n_boot = 0)
bf$table[sample == "holdout", .(band, label, pct, rate, lift, capture)]
#>     band                label        pct       rate      lift   capture
#>    <int>               <char>      <num>      <num>     <num>     <num>
#> 1:     1      [502.0733, Inf) 0.01642857 0.52173913 3.5982009 0.0591133
#> 2:     2 [483.2725, 502.0733) 0.03928571 0.34545455 2.3824451 0.1527094
#> 3:     3 [469.5183, 483.2725) 0.04928571 0.40579710 2.7986007 0.2906404
#> 4:     4 [452.9548, 469.5183) 0.09142857 0.28906250 1.9935345 0.4729064
#> 5:     5 [419.0175, 452.9548) 0.30785714 0.15545244 1.0720858 0.8029557
#> 6:     6     [-Inf, 419.0175) 0.49571429 0.05763689 0.3974958 1.0000000
```

Three actions (pass, review, block) are three tiers; the labels follow
the event rate, lowest first.

``` r

tf <- scr_tiers(fraud, n_tiers = 3, labels = c("pass", "review", "block"))
tf$table[sample == "holdout", .(tier, label, score_lo, score_hi, pct, rate)]
#>     tier  label score_lo score_hi       pct       rate
#>    <int> <char>    <num>    <num>     <num>      <num>
#> 1:     3  block 458.9383      Inf 0.1571429 0.37272727
#> 2:     2 review 418.0468 458.9383 0.3542857 0.16532258
#> 3:     1   pass     -Inf 418.0468 0.4885714 0.05701754
```

How deep can the review queue go? A review team has a capacity per day.
[`scr_operating()`](https://evandeilton.github.io/scorecraft/reference/scr_operating.md)
accumulates the score from its event-rich end and, with a date column,
reads the selected volume of every date at each candidate cut. In the
demo the date is monthly, so the capacity is read per month: here at
most 80 cases on nine months in ten (`day_quantile = 0.9`), over the six
months of the whole table. The rates of this curve include the training
months and are therefore optimistic; the volumes, which is what a
capacity is about, are not.

``` r

d_fraud <- data.frame(score = scr_apply(fraud, scr_demo)$score, y = scr_demo$default,
                      month = scr_demo$ref_date)
op_f <- scr_operating(d_fraud, objective = "risk", direction = "higher_is_riskier",
                      max_per_day = 80, date = "month")
op_f
#> <scr_operating> target "y" | objective risk | higher_is_riskier | side event (from the high scores, score >= cut)
#>   sample 'all' | 4200 score values | 6 dates | economics: none
#>   constraints: max_per_day 80
#> 
#> Optimum: cut 469.1223 | depth 10.4% (n 438) | rate 46.3% [41.7%, 51.0%] | capture 33.7% | value -
#>   binding: max_per_day | shadow price - per additional case | next marginal rate 35.4%
#> 
#> Curve (selected rows)
#>     depth          cut      n_sel rate [lo, hi]             capture   lift  marginal          value     day_q feasible
#>      1.0%      510.748         42 69.0% [54.2%, 81.4%]         4.8%   4.82     63.6%              -       9.5      yes
#>      5.0%     484.3881        210 52.4% [45.6%, 59.1%]        18.3%   3.65     42.1%              -      42.5      yes
#>     10.0%     469.8739        420 47.9% [43.1%, 52.6%]        33.4%   3.34     35.4%              -      78.0      yes
#>     10.4%     469.1223        438 46.3% [41.7%, 51.0%]        33.7%   3.23     35.4%              -      80.0      yes  <- optimum
#>     20.0%     452.8749        840 38.9% [35.7%, 42.3%]        54.3%   2.72     18.3%              -     152.0       no
#>     50.0%     419.1678      2,100 24.4% [22.6%, 26.3%]        85.2%   1.70     10.6%              -     360.0       no
#>    100.0%         -Inf      4,200 14.3% [13.3%, 15.4%]       100.0%   1.00      0.0%              -     700.0       no
```

Without economics the optimum is the deepest cut that fits the capacity,
and `binding` names the constraint that stops it. The curve shows what
the capacity costs: the optimum captures 33.7% of the defaults, and the
next score value beyond it still has a smoothed default rate of 35.4%,
against an overall rate of 14.3%.

## 4. Churn: anchored tiers, claims and a budget

Under propensity the event is the outcome sought, and tiers can be
anchored on event rates that mean something to the business: below 15%,
around the overall churn rate and above 50%.

``` r

ta <- scr_tiers(churn, method = "anchored", anchors = c(0.15, "overall", 0.5))
ta
#> <scr_study_tiers> target "churn" | measure propensity | higher_is_riskier
#>   anchored | 4 tiers requested, 4 achieved | fitted on 'train'
#>   cuts: 445.9210, 454.5610, 485.5923
#>   sample             n    events     rate     IV     PSI  tiers  monotone  distinct
#>   train          2,800       797   28.46%  0.932       -      4       yes       yes
#>   holdout        1,400       424   30.29%  0.849  0.0001      4       yes        no
#> 
#> Tiers on 'holdout' (event-richest first)
#>   tier label              score                        pct     rate [95% CI]               p_adj
#>      4 01.high            [485.5923, Inf)            16.1%   64.89% [58.49%, 70.90%]       0.000
#>      3 02.medium high     [454.561, 485.5923)        32.9%   39.26% [34.88%, 43.78%]       0.000
#>      2 03.medium low      [445.921, 454.561)         10.7%   15.33% [10.25%, 21.74%]       0.280
#>      1 04.low             [-Inf, 445.921)            40.3%   13.12% [10.52%, 16.09%]           -
```

[`scr_claims()`](https://evandeilton.github.io/scorecraft/reference/scr_claims.md)
turns such statements into tests. Each claim names a group (a tier, a
band or a score range), a direction and a rate; it is tested on the
hold-out with an exact one-sided binomial test, Holm-adjusted across the
claims, and reported with its one-sided Jeffreys bound. A claim is
“supported” when the data show it, “refuted” when they show the opposite
and “not proven” otherwise.

``` r

claims <- data.frame(
  name = c("high tier churns", "top of the score", "low tier is quiet"),
  label = c("high", NA, "low"), score_lo = c(NA, 480, NA),
  op = c(">=", ">=", "<="), rate = c(0.50, 0.60, 0.15))
cl <- scr_claims(ta, claims)
cl
#> <scr_claims> target "churn" | objective propensity | sample 'holdout' | level 95% (one-sided) | adjustment holm | average
#>   claim                    group                              n     rate    bound claimed       p_adj  verdict
#>   high tier churns         high                             225    64.9%    59.5% >= 50.0%     0.0000  supported
#>   top of the score         score >= 480                     297    60.3%    55.5% >= 60.0%     0.4874  not proven
#>   low tier is quiet        low                              564    13.1%    15.6% <= 15.0%     0.2311  not proven
#> 
#> On 'holdout' (n = 225), rows in tier 'high' had an event rate of 64.9% (95% one-sided lower bound
#>   59.5%); the claim 'high tier churns' (rate >= 50%) is supported.
#> On 'holdout' (n = 297), rows with score >= 480 had an event rate of 60.3% (95% one-sided lower
#>   bound 55.5%); the claim 'top of the score' (rate >= 60%) is not proven.
#> On 'holdout' (n = 564), rows in tier 'low' had an event rate of 13.1% (95% one-sided upper bound
#>   15.6%); the claim 'low tier is quiet' (rate <= 15%) is not proven.
```

The claim on the top of the score shows the difference between a point
rate and a statement: the observed rate is 60.3% against a claim of 60%,
so the one-sided lower bound sits below the claim and the claim is not
proven.

A rate of a group is an average. `type = "floor"` tests the claim on the
weakest end of the group instead: the reference rows of the group are
cut into ten pre-bins (`floor_bins`), a monotone fit of their rates
along the score (pool adjacent violators) finds the end where the claim
is hardest to meet (the lowest rates for a “rate \>= r” claim, the
highest for “rate \<= r”), and the claim is tested on the hold-out rows
of that end. A dip inside the group is averaged with its neighbors by
the fit, and the pre-bins set the resolution, so the floor speaks for
the weakest tenth or more of the group, not for each customer.

``` r

fl <- scr_claims(ta, claims, type = "floor")
fl$table[, .(name, group, score_lo, score_hi, n, rate, bound, verdict)]
#>                 name        group score_lo score_hi     n      rate     bound
#>               <char>       <char>    <num>    <num> <num>     <num>     <num>
#> 1:  high tier churns         high 485.5923 490.8050    42 0.4285714 0.3091762
#> 2:  top of the score score >= 480 480.0000 482.2809    33 0.4545455 0.3186804
#> 3: low tier is quiet          low 434.5589 445.9210   195 0.2256410 0.2776886
#>       verdict
#>        <char>
#> 1: not proven
#> 2: not proven
#> 3:    refuted
```

An average can be supported while its floor is not: on the tier “high”,
the average claim is supported but its floor is not proven, because the
customers at the low end of the tier churn less than the tier as a
whole.

A retention campaign has a gain per event reached (a churner who gets
the offer; how many of them stay is part of that gain), a cost per
contact and a budget.
[`scr_operating()`](https://evandeilton.github.io/scorecraft/reference/scr_operating.md)
maximizes the value of the campaign along the score within the budget
and reports the shadow price, what one more contact beyond the optimum
would be worth.

``` r

op_c <- scr_operating(churn, gain_event = 100, cost_select = 20, budget = 3000)
op_c$optimum[, .(cut, depth, n_sel, rate_sel, value, binding, shadow_price)]
#>         cut     depth n_sel  rate_sel value binding shadow_price
#>       <num>     <num> <num>     <num> <num>  <char>        <num>
#> 1: 496.2872 0.1071429   150 0.7533333  8300  budget     37.14286
```

The binding constraint is the budget, and the shadow price of 37.1 per
contact is positive: the next contacts would still pay, so the budget,
not the score, limits the campaign.

## 5. Credit and churn on the same customers

The two scorecards score the same hold-out rows.
[`scr_score_cross()`](https://evandeilton.github.io/scorecraft/reference/scr_score_cross.md)
crosses their tiers, reports the event rate of both targets in every
cell, the rank association of the scores, and the overlap of the
customers each score puts first.

``` r

ho <- scr_demo[res$split$holdout_idx, ]
d_x <- data.frame(credit = scr_apply(credit, ho)$score, churn = scr_apply(churn, ho)$score,
                  default = ho$default, churned = ho$churn)
cx <- scr_score_cross(d_x, "credit", "churn", y_a = "default", y_b = "churned",
                      objective_b = "propensity", cuts_a = tr, cuts_b = ta)
cx
#> <scr_score_cross> A "credit" (risk, higher_is_safer) | B "churn" (propensity, higher_is_riskier)
#>   1,400 rows | outcomes: default, churned | bands: A tiers, B tiers
#>   association (raw scores): Spearman -0.756, Kendall tau-b -0.562 | oriented to the event-rich ends: 0.756, 0.562
#> 
#> Share of rows
#>   A \ B                           B1        B2        B3        B4     total
#>   A1 very low                  29.6%      4.1%      6.5%      0.3%     40.4%
#>   A2 low                        7.9%      4.4%     11.1%      1.6%     25.0%
#>   A3 medium                     2.5%      2.0%     10.3%      4.3%     19.1%
#>   A4 high                       0.2%      0.2%      3.1%      3.3%      6.9%
#>   A5 very high                  0.1%      0.0%      1.9%      6.6%      8.6%
#>   total                        40.3%     10.7%     32.9%     16.1%    100.0%
#> 
#> Event rate of "default"
#>   A \ B                           B1        B2        B3        B4     total
#>   A1 very low                   3.1%     17.5%      2.2%      0.0%      4.4%
#>   A2 low                        9.0%     17.7%     11.0%     18.2%     12.0%
#>   A3 medium                    31.4%      7.1%     18.8%     25.0%     20.6%
#>   A4 high                      33.3%      0.0%     36.4%     30.4%     32.3%
#>   A5 very high                100.0%         -     37.0%     41.9%     41.3%
#>   total                         6.4%     15.3%     15.6%     32.0%     14.5%
#> 
#> Event rate of "churned"
#>   A \ B                           B1        B2        B3        B4     total
#>   A1 very low                   9.7%     19.3%     20.9%     50.0%     12.7%
#>   A2 low                       19.8%     11.3%     41.9%     40.9%     29.4%
#>   A3 medium                    31.4%     14.3%     43.1%     55.0%     41.2%
#>   A4 high                       0.0%     33.3%     47.7%     67.4%     55.2%
#>   A5 very high                100.0%         -     51.9%     76.3%     71.1%
#>   total                        13.1%     15.3%     39.3%     64.9%     30.3%
#>   B bands: B1 low, B2 medium low, B3 medium high, B4 high
#> 
#> Overlap (each score selects from its event-rich end)
#>    depth  share_a  share_b       n_a       n_b      both    A only    B only  Jaccard
#>     5.0%     5.0%     5.0%        70        70        36        34        34    0.346
#>    10.0%    10.0%    10.0%       140       140        87        53        53    0.451
#>    20.0%    20.0%    20.0%       280       280       191        89        89    0.518
#> 
#> Event rate of each set (B only = swap-in, A only = swap-out)
#>    depth outcome              A         B      both    A only    B only
#>     5.0% churned          72.9%     77.1%     72.2%     73.5%     82.4%
#>    10.0% churned          70.7%     77.1%     79.3%     56.6%     73.6%
#>    20.0% churned          61.1%     61.8%     70.2%     41.6%     43.8%
#>     5.0% default          38.6%     40.0%     38.9%     38.2%     41.2%
#>    10.0% default          40.7%     34.3%     40.2%     41.5%     24.5%
#>    20.0% default          35.0%     30.0%     37.7%     29.2%     13.5%
```

The oriented association (Spearman 0.76) is positive: the customers the
credit score calls risky tend to be those the churn score calls likely
to leave. The overlap table says how far that goes at the top of each
score, and the rates of the “A only” and “B only” sets say what changes
when one list is replaced by the other.

## 6. Why the default rate moved

The hold-out defaults at a different rate than the training sample. Two
things can move a rate: the population shifted along the score (the
mix), or the same score now carries a different risk (the rates).
[`scr_mix_shift()`](https://evandeilton.github.io/scorecraft/reference/scr_mix_shift.md)
splits the change between the two, band by band, on bands frozen on the
base. The two effects add up to the change exactly.

``` r

ms <- scr_mix_shift(credit, n_bands = 5)
ms
#> <scr_mix_shift> target "default" | objective risk | higher_is_safer
#>   base 'train' | 5 bands frozen on the base | 1 comparison
#>   holdout      rate 14.2% -> 14.5% (+0.25 pp): mix -0.05 pp, rate +0.30 pp | PSI 0.0003 (critical 0.0102)
#> 
#> Largest band effects on 'holdout' (p_adj: Holm-adjusted test of the band rate)
#>   band score                               share               rate        mix       rate      total   p_adj
#>      1 [-Inf, 521.291)            20.0% -> 19.6%     41.1% -> 34.9%   -0.14 pp   -1.22 pp   -1.36 pp   0.431
#>      3 [545.1158, 566.0878)       20.0% -> 20.0%      8.9% -> 11.8%   +0.00 pp   +0.57 pp   +0.57 pp   0.622
#>      4 [566.0878, 588.4253)       20.0% -> 19.7%       3.8% -> 5.8%   -0.01 pp   +0.41 pp   +0.39 pp   0.622
#>      2 [521.291, 545.1158)        20.0% -> 20.6%     16.1% -> 17.4%   +0.10 pp   +0.26 pp   +0.36 pp   0.632
#>      5 [588.4253, Inf)            20.0% -> 20.1%       1.4% -> 2.8%   +0.00 pp   +0.28 pp   +0.29 pp   0.622
```

Of the change of +0.25 percentage points, -0.05 come from the mix and
+0.30 from the band rates; 0 band(s) changed their rate significantly
after the Holm adjustment, and the PSI of the band shares sits below its
critical value. With `by`, every period is compared with the base, here
the first month of the scored rows:

``` r

scr_mix_shift(credit, by = "date", n_bands = 5)$summary[
  , .(group, rate_base, rate_cmp, delta, mix_total, rate_total, psi)]
#>         group rate_base  rate_cmp        delta     mix_total    rate_total
#>        <char>     <num>     <num>        <num>         <num>         <num>
#> 1: 2026-02-01 0.1414286 0.1457143  0.004285714 -0.0073449377  0.0116306520
#> 2: 2026-03-01 0.1414286 0.1371429 -0.004285714  0.0030079030 -0.0072936173
#> 3: 2026-04-01 0.1414286 0.1457143  0.004285714 -0.0118321846  0.0161178989
#> 4: 2026-05-01 0.1414286 0.1400000 -0.001428571 -0.0008940541 -0.0005345174
#> 5: 2026-06-01 0.1414286 0.1500000  0.008571429 -0.0056266374  0.0141980659
#>            psi
#>          <num>
#> 1: 0.007420463
#> 2: 0.005806838
#> 3: 0.014827695
#> 4: 0.003582577
#> 5: 0.009054106
```

## 7. One score, many segments

A single scorecard is applied to every channel.
[`scr_segments()`](https://evandeilton.github.io/scorecraft/reference/scr_segments.md)
reads the score within each segment against the pooled rows: the AUC
with its DeLong standard error and a chi-square test of equal AUC across
the segments, the observed events against those expected from the pooled
bands (indirect standardization), the offset on the log-odds scale and
the slope of the score relative to the pooled slope. The `action` column
summarizes them under stated tolerances: a shared score, an intercept
offset, a separate model, or too few events to say.

``` r

sg <- scr_segments(credit, ho, segment = "ds_channel")
sg
#> <scr_segments> target "default" | objective risk | higher_is_safer | segments of 'ds_channel'
#>   tolerances: AUC 0.03, offset 0.25, slope 0.25 | fewest events 20 | level 95%
#> 
#> Pooled: n 1,400 | rate 14.5% | AUC 0.7510 | equal AUC across 3 segments: chi-square 0.72 (df 2), p 0.6975
#>   segment                n     rate AUC [lo, hi]                 PSI O/E [lo, hi]          offset slope ratio  action
#>   APP                  701    17.1% 0.7341 [0.686, 0.782]     0.0245 1.06 [0.90, 1.24]      +0.07        0.91  shared
#>   STORE                267    12.0% 0.7680 [0.686, 0.850]     0.0968 1.02 [0.72, 1.39]      +0.02        1.15  shared
#>   WEB                  432    11.8% 0.7625 [0.693, 0.832]     0.0358 0.87 [0.67, 1.11]      -0.16        1.07  shared
```

The test of equal AUC has a p-value of 0.70, and the O/E intervals all
cover 1: the hold-out gives no reason to treat a channel apart.

## 8. Time, treatment, rules and episodes

Four more studies need columns the demo table does not have; each help
page has a worked example.

- [`scr_maturity()`](https://evandeilton.github.io/scorecraft/reference/scr_maturity.md)
  follows each band over time with censoring (a Kaplan-Meier curve per
  band) and shows where the event rate flattens: the performance window.
- [`scr_uplift()`](https://evandeilton.github.io/scorecraft/reference/scr_uplift.md)
  reads a score on a treated and a control group: the uplift per band
  with its interval, the Qini coefficient and a check of the
  randomization.
- [`scr_overlap()`](https://evandeilton.github.io/scorecraft/reference/scr_overlap.md)
  compares expert rules with the alerts of a score: what each catches
  alone, and which rules the score already covers.
- [`scr_detection()`](https://evandeilton.github.io/scorecraft/reference/scr_detection.md)
  measures, per alert threshold, how many fraud episodes are detected,
  after how many fraudulent transactions and with how much of the loss
  prevented.

## 9. Production

Bands and tiers are assigned to new scores in R and in SQL from the same
frozen cuts, and every study writes a workbook. A tier label carries its
order in front, `01` for the tier with the highest event rate, so that
the labels sort from the event-richest tier in a report or an
`ORDER BY`; the tiers table has the same value in `tier_label`, and
`numbered = FALSE` returns the plain labels.

``` r

head(scr_apply(tr, c(495, 520, 560)))
#>    score  tier   tier_label
#>    <num> <int>       <char>
#> 1:   495     5 01.very high
#> 2:   520     3    03.medium
#> 3:   560     2       04.low
sql <- scr_sql(tr, table = "scored", dialect = "postgres")
substr(sql[9], 1, 80)
#> [1] "    CASE WHEN s.score IS NULL THEN NULL WHEN s.score < 500 THEN 5 WHEN s.score <"
substr(sql[10], 1, 80)
#> [1] "    CASE WHEN s.score IS NULL THEN NULL WHEN s.score < 500 THEN '01.very high' W"
```

[`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md)
writes `study_tiers_<target>.xlsx`, `claims_<target>.xlsx`,
`operating_<target>.xlsx`, `score_cross_<a>_<b>.xlsx`,
`mix_shift_<target>.xlsx` and `segments_<target>.xlsx` for the objects
above.
