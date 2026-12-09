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
#>   train          2,800       399   14.25% 0.7935 [0.773, 0.810]  0.587  0.450  1.276       -         0
#>   holdout        1,400       203   14.50% 0.7323 [0.698, 0.750]  0.465  0.355  0.743  0.0191         0
#> 
#> Bands on 'holdout' (event-richest first; 95% Jeffreys interval of the rate)
#>   band score                        pct rate [lo, hi]                 lift  capture     KS p_rev_adj
#>      1 [-Inf, 507.2209)            9.7% 35.29% [27.64%, 43.57%]       2.43    23.6%  0.163         -
#>      2 [507.2209, 522.3392)        8.6% 29.17% [21.60%, 37.72%]       2.01    40.9%  0.264     1.000
#>      3 [522.3392, 533.4698)       11.5% 19.25% [13.74%, 25.86%]       1.33    56.2%  0.308     1.000
#>      4 [533.4698, 542.5379)        9.0% 15.08% [9.65%, 22.09%]        1.04    65.5%  0.313     1.000
#>      5 [542.5379, 551.5785)       11.0% 16.23% [11.06%, 22.66%]       1.12    77.8%  0.328     1.000
#>      6 [551.5785, 560.8667)       11.6% 12.88% [8.40%, 18.67%]        0.89    88.2%  0.313     1.000
#>      7 [560.8667, 571.0596)        9.3% 6.92% [3.48%, 12.25%]         0.48    92.6%  0.256     1.000
#>      8 [571.0596, 580.1514)        8.3% 5.17% [2.19%, 10.35%]         0.36    95.6%  0.194     1.000
#>      9 [580.1514, 594.8362)        8.7% 3.28% [1.12%, 7.61%]          0.23    97.5%  0.115     1.000
#>     10 [594.8362, Inf)            12.3% 2.91% [1.12%, 6.25%]          0.20   100.0%  0.000     1.000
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
#>   cuts: 505, 530, 550, 565
#>   sample             n    events     rate     IV     PSI  tiers  monotone  distinct
#>   train          2,800       399   14.25%  1.220       -      5       yes       yes
#>   holdout        1,400       203   14.50%  0.705  0.0020      5       yes        no
#> 
#> Tiers on 'holdout' (event-richest first)
#>   tier label              score                        pct     rate [95% CI]               p_adj
#>      5 01.very high       [-Inf, 505)                 8.9%   36.80% [28.73%, 45.48%]       0.025
#>      4 02.high            [505, 530)                 17.6%   24.39% [19.34%, 30.03%]       0.025
#>      3 03.medium          [530, 550)                 20.9%   15.75% [11.92%, 20.26%]       0.185
#>      2 04.low             [550, 565)                 17.5%   12.65% [8.93%, 17.25%]        0.000
#>      1 05.very low        [565, Inf)                 35.1%    4.07% [2.58%, 6.09%]             -
#> 
#> Stability (30 resamples): tier agreement 83.0%, same tier count 100.0%
tr$stability$cuts
#>      cut    score   median      q25      q75       iqr n_same
#>    <int>    <num>    <num>    <num>    <num>     <num>  <num>
#> 1:     1 507.2209 507.2209 503.2750 511.1037  7.828764     30
#> 2:     2 529.6652 523.8812 521.0803 529.6652  8.584916     30
#> 3:     3 547.8369 547.8369 535.2887 547.8369 12.548222     30
#> 4:     4 567.4784 565.3864 560.4457 567.4784  7.032604     30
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
#>     band                label        pct       rate      lift    capture
#>    <int>               <char>      <num>      <num>     <num>      <num>
#> 1:     1      [493.1556, Inf) 0.01642857 0.47826087 3.2983508 0.05418719
#> 2:     2 [478.4164, 493.1556) 0.03214286 0.28888889 1.9923372 0.11822660
#> 3:     3 [467.0249, 478.4164) 0.04857143 0.35294118 2.4340771 0.23645320
#> 4:     4 [451.9065, 467.0249) 0.08571429 0.29166667 2.0114943 0.40886700
#> 5:     5 [422.6673, 451.9065) 0.31500000 0.17006803 1.1728829 0.77832512
#> 6:     6     [-Inf, 422.6673) 0.50214286 0.06401138 0.4414578 1.00000000
```

Three actions (pass, review, block) are three tiers; the labels follow
the event rate, lowest first.

``` r

tf <- scr_tiers(fraud, n_tiers = 3, labels = c("pass", "review", "block"))
tf$table[sample == "holdout", .(tier, label, score_lo, score_hi, pct, rate)]
#>     tier  label score_lo score_hi       pct       rate
#>    <int> <char>    <num>    <num>     <num>      <num>
#> 1:     3  block 463.1420      Inf 0.1150000 0.33540373
#> 2:     2 review 426.4089 463.1420 0.3328571 0.19957082
#> 3:     1   pass     -Inf 426.4089 0.5521429 0.07244502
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
#> Optimum: cut 465.4567 | depth 10.7% (n 448) | rate 42.6% [38.1%, 47.2%] | capture 31.7% | value -
#>   binding: max_per_day | shadow price - per additional case | next marginal rate 33.0%
#> 
#> Curve (selected rows)
#>     depth          cut      n_sel rate [lo, hi]             capture   lift  marginal          value     day_q feasible
#>      1.0%     502.4502         42 64.3% [49.2%, 77.4%]         4.5%   4.49     51.4%              -      10.0      yes
#>      5.0%     478.3724        210 47.1% [40.5%, 53.9%]        16.4%   3.29     41.1%              -      39.0      yes
#>     10.0%     466.7709        420 43.8% [39.1%, 48.6%]        30.6%   3.06     33.0%              -      75.5      yes
#>     10.7%     465.4567        448 42.6% [38.1%, 47.2%]        31.7%   2.97     33.0%              -      80.0      yes  <- optimum
#>     20.0%     451.4407        840 36.3% [33.1%, 39.6%]        50.7%   2.53     23.6%              -     154.5       no
#>     50.0%     422.6142      2,100 23.6% [21.8%, 25.5%]        82.4%   1.65     12.2%              -     358.0       no
#>    100.0%         -Inf      4,200 14.3% [13.3%, 15.4%]       100.0%   1.00      0.0%              -     700.0       no
```

Without economics the optimum is the deepest cut that fits the capacity,
and `binding` names the constraint that stops it. The curve shows what
the capacity costs: the optimum captures 31.7% of the defaults, and the
next score value beyond it still has a smoothed default rate of 33.0%,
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
#>   cuts: 437.2515, 460.3349, 489.0526
#>   sample             n    events     rate     IV     PSI  tiers  monotone  distinct
#>   train          2,800       797   28.46%  0.779       -      4       yes       yes
#>   holdout        1,400       424   30.29%  0.757  0.0032      4       yes       yes
#> 
#> Tiers on 'holdout' (event-richest first)
#>   tier label              score                        pct     rate [95% CI]               p_adj
#>      4 01.high            [489.0526, Inf)            13.6%   68.06% [61.22%, 74.37%]       0.000
#>      3 02.medium high     [460.3349, 489.0526)       29.0%   36.21% [31.64%, 40.97%]       0.000
#>      2 03.medium low      [437.2515, 460.3349)       31.6%   24.83% [20.98%, 29.01%]       0.000
#>      1 04.low             [-Inf, 437.2515)           25.7%   10.28% [7.46%, 13.73%]            -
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
#>   high tier churns         high                             191    68.1%    62.3% >= 50.0%     0.0000  supported
#>   top of the score         score >= 480                     282    59.6%    54.7% >= 60.0%     0.5833  not proven
#>   low tier is quiet        low                              360    10.3%    13.1% <= 15.0%     0.0112  supported
#> 
#> On 'holdout' (n = 191), rows in tier 'high' had an event rate of 68.1% (95% one-sided lower bound
#>   62.3%); the claim 'high tier churns' (rate >= 50%) is supported.
#> On 'holdout' (n = 282), rows with score >= 480 had an event rate of 59.6% (95% one-sided lower
#>   bound 54.7%); the claim 'top of the score' (rate >= 60%) is not proven.
#> On 'holdout' (n = 360), rows in tier 'low' had an event rate of 10.3% (95% one-sided upper bound
#>   13.1%); the claim 'low tier is quiet' (rate <= 15%) is supported.
```

The claim on the top of the score shows the difference between a point
rate and a statement: the observed rate is 59.6% against a claim of 60%,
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
#> 1:  high tier churns         high 489.0526 490.9360    19 0.6842105 0.4968271
#> 2:  top of the score score >= 480 480.0000 481.7686    24 0.3750000 0.2288302
#> 3: low tier is quiet          low 429.7253 437.2515   104 0.1153846 0.1746304
#>       verdict
#>        <char>
#> 1: not proven
#> 2: not proven
#> 3: not proven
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
#>         cut     depth n_sel rate_sel value binding shadow_price
#>       <num>     <num> <num>    <num> <num>  <char>        <num>
#> 1: 493.5834 0.1071429   150     0.68  7200  budget     43.52941
```

The binding constraint is the budget, and the shadow price of 43.5 per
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
#>   association (raw scores): Spearman -0.457, Kendall tau-b -0.315 | oriented to the event-rich ends: 0.457, 0.315
#> 
#> Share of rows
#>   A \ B                           B1        B2        B3        B4     total
#>   A1 very low                  15.1%     12.2%      6.4%      1.5%     35.1%
#>   A2 low                        4.8%      5.4%      5.9%      1.5%     17.5%
#>   A3 medium                     3.2%      8.1%      7.0%      2.6%     20.9%
#>   A4 high                       2.4%      5.0%      6.0%      4.2%     17.6%
#>   A5 very high                  0.3%      1.0%      3.8%      3.9%      8.9%
#>   total                        25.7%     31.6%     29.0%     13.6%    100.0%
#> 
#> Event rate of "default"
#>   A \ B                           B1        B2        B3        B4     total
#>   A1 very low                   1.4%      8.2%      2.2%      4.8%      4.1%
#>   A2 low                        9.0%      9.3%     15.9%     23.8%     12.7%
#>   A3 medium                     6.7%     15.0%     15.3%     30.6%     15.8%
#>   A4 high                      21.2%     21.4%     25.0%     28.8%     24.4%
#>   A5 very high                 25.0%     28.6%     39.6%     37.0%     36.8%
#>   total                         5.6%     12.9%     17.7%     28.3%     14.5%
#> 
#> Event rate of "churned"
#>   A \ B                           B1        B2        B3        B4     total
#>   A1 very low                   8.5%     17.5%     21.3%     52.4%     15.9%
#>   A2 low                        9.0%     28.0%     30.5%     52.4%     25.7%
#>   A3 medium                    20.0%     28.3%     36.7%     72.2%     35.3%
#>   A4 high                       9.1%     27.1%     42.9%     67.8%     39.8%
#>   A5 very high                 25.0%     57.1%     58.5%     77.8%     65.6%
#>   total                        10.3%     24.8%     36.2%     68.1%     30.3%
#>   B bands: B1 low, B2 medium low, B3 medium high, B4 high
#> 
#> Overlap (each score selects from its event-rich end)
#>    depth  share_a  share_b       n_a       n_b      both    A only    B only  Jaccard
#>     5.0%     5.0%     5.0%        70        70        22        48        48    0.186
#>    10.0%    10.0%    10.0%       140       140        46        94        94    0.197
#>    20.0%    20.0%    20.0%       280       280       132       148       148    0.308
#> 
#> Event rate of each set (B only = swap-in, A only = swap-out)
#>    depth outcome              A         B      both    A only    B only
#>     5.0% churned          68.6%     74.3%     68.2%     68.8%     77.1%
#>    10.0% churned          62.9%     67.9%     73.9%     57.4%     64.9%
#>    20.0% churned          55.0%     60.0%     71.2%     40.5%     50.0%
#>     5.0% default          35.7%     30.0%     40.9%     33.3%     25.0%
#>    10.0% default          35.0%     27.1%     34.8%     35.1%     23.4%
#>    20.0% default          32.9%     25.7%     34.1%     31.8%     18.2%
```

The oriented association (Spearman 0.46) is positive: the customers the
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
#>   holdout      rate 14.2% -> 14.5% (+0.25 pp): mix -0.32 pp, rate +0.57 pp | PSI 0.0086 (critical 0.0102)
#> 
#> Largest band effects on 'holdout' (p_adj: Holm-adjusted test of the band rate)
#>   band score                               share               rate        mix       rate      total   p_adj
#>      1 [-Inf, 522.3392)           20.0% -> 18.3%     38.6% -> 32.4%   -0.61 pp   -1.18 pp   -1.79 pp   0.363
#>      3 [542.5379, 560.8667)       20.0% -> 22.6%      9.3% -> 14.5%   +0.31 pp   +1.11 pp   +1.43 pp   0.091
#>      2 [522.3392, 542.5379)       20.0% -> 20.5%     16.6% -> 17.4%   +0.09 pp   +0.16 pp   +0.25 pp   0.942
#>      5 [580.1514, Inf)            20.0% -> 21.0%       2.0% -> 3.1%   +0.03 pp   +0.22 pp   +0.25 pp   0.942
#>      4 [560.8667, 580.1514)       20.0% -> 17.6%       4.8% -> 6.1%   -0.13 pp   +0.24 pp   +0.11 pp   0.942
```

Of the change of +0.25 percentage points, -0.32 come from the mix and
+0.57 from the band rates; 0 band(s) changed their rate significantly
after the Holm adjustment, and the PSI of the band shares sits below its
critical value. With `by`, every period is compared with the base, here
the first month of the scored rows:

``` r

scr_mix_shift(credit, by = "date", n_bands = 5)$summary[
  , .(group, rate_base, rate_cmp, delta, mix_total, rate_total, psi)]
#>         group rate_base  rate_cmp        delta    mix_total    rate_total
#>        <char>     <num>     <num>        <num>        <num>         <num>
#> 1: 2026-02-01 0.1414286 0.1457143  0.004285714 -0.001510965  5.796679e-03
#> 2: 2026-03-01 0.1414286 0.1371429 -0.004285714  0.004065317 -8.351032e-03
#> 3: 2026-04-01 0.1414286 0.1457143  0.004285714 -0.007533641  1.181935e-02
#> 4: 2026-05-01 0.1414286 0.1400000 -0.001428571 -0.001458805  3.023312e-05
#> 5: 2026-06-01 0.1414286 0.1500000  0.008571429 -0.005402609  1.397404e-02
#>            psi
#>          <num>
#> 1: 0.018596828
#> 2: 0.006767683
#> 3: 0.006359954
#> 4: 0.018513555
#> 5: 0.009912438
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
#> Pooled: n 1,400 | rate 14.5% | AUC 0.7323 | equal AUC across 3 segments: chi-square 1.16 (df 2), p 0.5603
#>   segment                n     rate AUC [lo, hi]                 PSI O/E [lo, hi]          offset slope ratio  action
#>   APP                  701    17.1% 0.7115 [0.663, 0.760]     0.0300 1.06 [0.89, 1.24]      +0.07        0.90  shared
#>   STORE                267    12.0% 0.7316 [0.645, 0.818]     0.0863 1.00 [0.71, 1.36]      +0.00        1.02  shared
#>   WEB                  432    11.8% 0.7573 [0.689, 0.826]     0.0253 0.88 [0.68, 1.13]      -0.14        1.15  shared
```

The test of equal AUC has a p-value of 0.56, and the O/E intervals all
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
#> 2:   520     4      02.high
#> 3:   560     2       04.low
sql <- scr_sql(tr, table = "scored", dialect = "postgres")
substr(sql[9], 1, 80)
#> [1] "    CASE WHEN s.score IS NULL THEN NULL WHEN s.score < 505 THEN 5 WHEN s.score <"
substr(sql[10], 1, 80)
#> [1] "    CASE WHEN s.score IS NULL THEN NULL WHEN s.score < 505 THEN '01.very high' W"
```

[`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md)
writes `study_tiers_<target>.xlsx`, `claims_<target>.xlsx`,
`operating_<target>.xlsx`, `score_cross_<a>_<b>.xlsx`,
`mix_shift_<target>.xlsx` and `segments_<target>.xlsx` for the objects
above.
