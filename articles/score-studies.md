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
credit <- scr_scorecard(res)
fraud <- scr_scorecard(res, direction = "higher_is_riskier")

cfg_churn <- scr_config(objective = "propensity", verbose = FALSE, nthread = 1, use_glmnet = TRUE,
                        use_ranger = FALSE, use_lightgbm = FALSE, xgb_rounds = 60, n_boot = 20)
res_churn <- scr_select(scr_demo, "churn", config = cfg_churn, drop = c("id", "default"),
                        date_col = "ref_date")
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
#>   train          2,800       399   14.25% 0.7936 [0.773, 0.810]  0.587  0.446  1.284       -         0
#>   holdout        1,400       203   14.50% 0.7320 [0.698, 0.750]  0.464  0.355  0.764  0.0183         0
#> 
#> Bands on 'holdout' (event-richest first; 95% Jeffreys interval of the rate)
#>   band score                        pct rate [lo, hi]                 lift  capture     KS p_rev_adj
#>      1 [-Inf, 507.5813)            9.8% 35.04% [27.43%, 43.27%]       2.42    23.6%  0.162         -
#>      2 [507.5813, 522.3293)        8.2% 30.43% [22.59%, 39.25%]       2.10    40.9%  0.268     1.000
#>      3 [522.3293, 533.4546)       11.7% 18.90% [13.48%, 25.41%]       1.30    56.2%  0.309     1.000
#>      4 [533.4546, 542.5473)        9.0% 15.87% [10.30%, 22.99%]       1.09    66.0%  0.319     1.000
#>      5 [542.5473, 551.4655)       11.1% 15.38% [10.38%, 21.66%]       1.06    77.8%  0.327     1.000
#>      6 [551.4655, 560.7045)       11.6% 12.96% [8.46%, 18.78%]        0.89    88.2%  0.313     1.000
#>      7 [560.7045, 570.785)         9.1% 7.09% [3.56%, 12.53%]         0.49    92.6%  0.259     1.000
#>      8 [570.785, 580.3126)         8.9% 5.65% [2.56%, 10.76%]         0.39    96.1%  0.195     1.000
#>      9 [580.3126, 595.0917)        8.7% 2.46% [0.70%, 6.42%]          0.17    97.5%  0.111     1.000
#>     10 [595.0917, Inf)            11.9% 2.99% [1.15%, 6.44%]          0.21   100.0%  0.000     1.000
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
#>   cuts: 510, 530, 555, 570
#>   sample             n    events     rate     IV     PSI  tiers  monotone  distinct
#>   train          2,800       399   14.25%  1.242       -      5       yes       yes
#>   holdout        1,400       203   14.50%  0.754  0.0012      5       yes        no
#> 
#> Tiers on 'holdout' (event-richest first)
#>   tier label              score                        pct     rate [95% CI]               p_adj
#>      5 01.very high       [-Inf, 510)                11.0%   33.12% [26.05%, 40.81%]       0.104
#>      4 02.high            [510, 530)                 15.4%   26.51% [20.95%, 32.70%]       0.006
#>      3 03.medium          [530, 555)                 28.2%   15.95% [12.59%, 19.80%]       0.009
#>      2 04.low             [555, 570)                 15.3%    7.94% [4.88%, 12.14%]        0.031
#>      1 05.very low        [570, Inf)                 30.1%    3.55% [2.09%, 5.65%]             -
#> 
#> Stability (30 resamples): tier agreement 75.3%, same tier count 100.0%
tr$stability$cuts
#>      cut    score   median      q25      q75       iqr n_same
#>    <int>    <num>    <num>    <num>    <num>     <num>  <num>
#> 1:     1 507.5813 507.5813 505.6820 507.5813  1.899227     30
#> 2:     2 529.7159 524.6414 521.3875 530.5747  9.187203     30
#> 3:     3 554.7777 547.0559 536.0483 547.0559 11.007599     30
#> 4:     4 570.7850 564.3034 559.2544 566.0601  6.805746     30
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
#> 1:     1      [492.3812, Inf) 0.01642857 0.47826087 3.2983508 0.05418719
#> 2:     2 [478.3315, 492.3812) 0.03214286 0.28888889 1.9923372 0.11822660
#> 3:     3 [466.6645, 478.3315) 0.04928571 0.34782609 2.3988006 0.23645320
#> 4:     4 [451.9165, 466.6645) 0.08214286 0.30434783 2.0989505 0.40886700
#> 5:     5 [422.7803, 451.9165) 0.31857143 0.16816143 1.1597340 0.77832512
#> 6:     6     [-Inf, 422.7803) 0.50142857 0.06410256 0.4420866 1.00000000
```

Three actions (pass, review, block) are three tiers; the labels follow
the event rate, lowest first.

``` r

tf <- scr_tiers(fraud, n_tiers = 3, labels = c("pass", "review", "block"))
tf$table[sample == "holdout", .(tier, label, score_lo, score_hi, pct, rate)]
#>     tier  label score_lo score_hi       pct       rate
#>    <int> <char>    <num>    <num>     <num>      <num>
#> 1:     3  block 453.9358      Inf 0.1621429 0.33039648
#> 2:     2 review 419.4680 453.9358 0.3814286 0.17977528
#> 3:     1   pass     -Inf 419.4680 0.4564286 0.05007825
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
#> Optimum: cut 465.2304 | depth 10.5% (n 443) | rate 43.6% [39.0%, 48.2%] | capture 32.1% | value -
#>   binding: max_per_day | shadow price - per additional case | next marginal rate 32.0%
#> 
#> Curve (selected rows)
#>     depth          cut      n_sel rate [lo, hi]             capture   lift  marginal          value     day_q feasible
#>      1.0%     501.5061         42 64.3% [49.2%, 77.4%]         4.5%   4.49     51.9%              -      10.0      yes
#>      5.0%      478.282        210 47.1% [40.5%, 53.9%]        16.4%   3.29     39.9%              -      39.5      yes
#>     10.0%     466.5762        420 44.3% [39.6%, 49.1%]        30.9%   3.09     38.3%              -      75.5      yes
#>     10.5%     465.2304        443 43.6% [39.0%, 48.2%]        32.1%   3.04     32.0%              -      80.0      yes  <- optimum
#>     20.0%     451.2608        840 36.4% [33.2%, 39.7%]        50.8%   2.54     26.4%              -     154.5       no
#>     50.0%     422.7305      2,100 23.6% [21.8%, 25.5%]        82.4%   1.65     12.0%              -     357.5       no
#>    100.0%         -Inf      4,200 14.3% [13.3%, 15.4%]       100.0%   1.00      0.0%              -     700.0       no
```

Without economics the optimum is the deepest cut that fits the capacity,
and `binding` names the constraint that stops it. The curve shows what
the capacity costs: the optimum captures 32.1% of the defaults, and the
next score value beyond it still has a smoothed default rate of 32.0%,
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
#>   cuts: 436.6501, 460.3035, 488.9339
#>   sample             n    events     rate     IV     PSI  tiers  monotone  distinct
#>   train          2,800       797   28.46%  0.776       -      4       yes       yes
#>   holdout        1,400       424   30.29%  0.749  0.0031      4       yes       yes
#> 
#> Tiers on 'holdout' (event-richest first)
#>   tier label              score                        pct     rate [95% CI]               p_adj
#>      4 01.high            [488.9339, Inf)            13.6%   68.06% [61.22%, 74.37%]       0.000
#>      3 02.medium high     [460.3035, 488.9339)       29.1%   36.36% [31.80%, 41.12%]       0.000
#>      2 03.medium low      [436.6501, 460.3035)       32.5%   24.18% [20.41%, 28.27%]       0.000
#>      1 04.low             [-Inf, 436.6501)           24.8%   10.37% [7.50%, 13.91%]            -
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
#>   low tier is quiet        low                              347    10.4%    13.3% <= 15.0%     0.0151  supported
#> 
#> On 'holdout' (n = 191), rows in tier 'high' had an event rate of 68.1% (95% one-sided lower bound
#>   62.3%); the claim 'high tier churns' (rate >= 50%) is supported.
#> On 'holdout' (n = 282), rows with score >= 480 had an event rate of 59.6% (95% one-sided lower
#>   bound 54.7%); the claim 'top of the score' (rate >= 60%) is not proven.
#> On 'holdout' (n = 347), rows in tier 'low' had an event rate of 10.4% (95% one-sided upper bound
#>   13.3%); the claim 'low tier is quiet' (rate <= 15%) is supported.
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
#> 1:  high tier churns         high 488.9339 497.6599    74 0.6756757 0.5821966
#> 2:  top of the score score >= 480 480.0000 481.8271    28 0.4285714 0.2848229
#> 3: low tier is quiet          low 434.0456 436.6501    50 0.2000000 0.3043864
#>       verdict
#>        <char>
#> 1:  supported
#> 2: not proven
#> 3: not proven
```

An average can be supported while its floor is not: on the tier “high”,
the average claim is supported but its floor is supported, because the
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
#> 1: 493.2921 0.1071429   150     0.68  7200  budget     44.10256
```

The binding constraint is the budget, and the shadow price of 44.1 per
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
#>   association (raw scores): Spearman -0.455, Kendall tau-b -0.314 | oriented to the event-rich ends: 0.455, 0.314
#> 
#> Share of rows
#>   A \ B                           B1        B2        B3        B4     total
#>   A1 very low                  12.9%     10.9%      5.3%      1.1%     30.1%
#>   A2 low                        4.5%      5.6%      4.1%      1.1%     15.3%
#>   A3 medium                     5.1%      9.9%      9.8%      3.4%     28.2%
#>   A4 high                       1.9%      4.4%      5.3%      3.8%     15.4%
#>   A5 very high                  0.5%      1.6%      4.6%      4.3%     11.0%
#>   total                        24.8%     32.5%     29.1%     13.6%    100.0%
#> 
#> Event rate of "default"
#>   A \ B                           B1        B2        B3        B4     total
#>   A1 very low                   1.1%      7.2%      1.4%      6.7%      3.6%
#>   A2 low                        3.2%     11.5%      6.9%     13.3%      7.9%
#>   A3 medium                     9.9%     12.9%     17.5%     29.2%     15.9%
#>   A4 high                      26.9%     21.0%     27.0%     32.1%     26.5%
#>   A5 very high                 14.3%     26.1%     37.5%     33.3%     33.1%
#>   total                         5.5%     12.5%     17.9%     28.3%     14.5%
#> 
#> Event rate of "churned"
#>   A \ B                           B1        B2        B3        B4     total
#>   A1 very low                   7.2%     16.3%     20.3%     46.7%     14.2%
#>   A2 low                       11.1%     21.8%     25.9%     60.0%     22.4%
#>   A3 medium                    16.9%     29.5%     35.8%     66.7%     33.9%
#>   A4 high                      11.5%     25.8%     43.2%     67.9%     40.5%
#>   A5 very high                 14.3%     47.8%     57.8%     76.7%     61.7%
#>   total                        10.4%     24.2%     36.4%     68.1%     30.3%
#>   B bands: B1 low, B2 medium low, B3 medium high, B4 high
#> 
#> Overlap (each score selects from its event-rich end)
#>    depth  share_a  share_b       n_a       n_b      both    A only    B only  Jaccard
#>     5.0%     5.0%     5.0%        70        70        22        48        48    0.186
#>    10.0%    10.0%    10.0%       140       140        45        95        95    0.191
#>    20.0%    20.0%    20.0%       280       280       132       148       148    0.308
#> 
#> Event rate of each set (B only = swap-in, A only = swap-out)
#>    depth outcome              A         B      both    A only    B only
#>     5.0% churned          68.6%     74.3%     68.2%     68.8%     77.1%
#>    10.0% churned          63.6%     67.9%     75.6%     57.9%     64.2%
#>    20.0% churned          55.7%     60.0%     72.0%     41.2%     49.3%
#>     5.0% default          35.7%     30.0%     40.9%     33.3%     25.0%
#>    10.0% default          35.0%     27.1%     35.6%     34.7%     23.2%
#>    20.0% default          32.9%     25.7%     34.1%     31.8%     18.2%
```

The oriented association (Spearman 0.45) is positive: the customers the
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
#>   holdout      rate 14.2% -> 14.5% (+0.25 pp): mix -0.36 pp, rate +0.61 pp | PSI 0.0083 (critical 0.0102)
#> 
#> Largest band effects on 'holdout' (p_adj: Holm-adjusted test of the band rate)
#>   band score                               share               rate        mix       rate      total   p_adj
#>      1 [-Inf, 522.3293)           20.0% -> 18.0%     38.6% -> 32.9%   -0.72 pp   -1.07 pp   -1.79 pp   0.494
#>      3 [542.5473, 560.7045)       20.0% -> 22.7%     10.0% -> 14.2%   +0.33 pp   +0.89 pp   +1.21 pp   0.320
#>      2 [522.3293, 542.5473)       20.0% -> 20.7%     16.2% -> 17.6%   +0.12 pp   +0.27 pp   +0.39 pp   1.000
#>      4 [560.7045, 580.3126)       20.0% -> 17.9%       4.3% -> 6.4%   -0.11 pp   +0.40 pp   +0.29 pp   0.612
#>      5 [580.3126, Inf)            20.0% -> 20.6%       2.1% -> 2.8%   +0.02 pp   +0.13 pp   +0.14 pp   1.000
```

Of the change of +0.25 percentage points, -0.36 come from the mix and
+0.61 from the band rates; 0 band(s) changed their rate significantly
after the Holm adjustment, and the PSI of the band shares sits below its
critical value. With `by`, every period is compared with the base, here
the first month of the scored rows:

``` r

scr_mix_shift(credit, by = "date", n_bands = 5)$summary[
  , .(group, rate_base, rate_cmp, delta, mix_total, rate_total, psi)]
#>         group rate_base  rate_cmp        delta    mix_total    rate_total
#>        <char>     <num>     <num>        <num>        <num>         <num>
#> 1: 2026-02-01 0.1414286 0.1457143  0.004285714 -0.001427099  0.0057128131
#> 2: 2026-03-01 0.1414286 0.1371429 -0.004285714  0.003493551 -0.0077792654
#> 3: 2026-04-01 0.1414286 0.1457143  0.004285714 -0.008019034  0.0123047482
#> 4: 2026-05-01 0.1414286 0.1400000 -0.001428571 -0.002078809  0.0006502379
#> 5: 2026-06-01 0.1414286 0.1500000  0.008571429 -0.005025816  0.0135972442
#>            psi
#>          <num>
#> 1: 0.020757921
#> 2: 0.005774612
#> 3: 0.009339219
#> 4: 0.015254977
#> 5: 0.007910566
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
#> Pooled: n 1,400 | rate 14.5% | AUC 0.7320 | equal AUC across 3 segments: chi-square 1.14 (df 2), p 0.5649
#>   segment                n     rate AUC [lo, hi]                 PSI O/E [lo, hi]          offset slope ratio  action
#>   APP                  701    17.1% 0.7113 [0.663, 0.760]     0.0313 1.05 [0.89, 1.23]      +0.06        0.90  shared
#>   STORE                267    12.0% 0.7315 [0.645, 0.818]     0.0829 1.00 [0.71, 1.37]      +0.01        1.02  shared
#>   WEB                  432    11.8% 0.7569 [0.688, 0.826]     0.0248 0.89 [0.68, 1.14]      -0.13        1.15  shared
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
#> [1] "    CASE WHEN s.score IS NULL THEN NULL WHEN s.score < 510 THEN 5 WHEN s.score <"
substr(sql[10], 1, 80)
#> [1] "    CASE WHEN s.score IS NULL THEN NULL WHEN s.score < 510 THEN '01.very high' W"
```

[`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md)
writes `study_tiers_<target>.xlsx`, `claims_<target>.xlsx`,
`operating_<target>.xlsx`, `score_cross_<a>_<b>.xlsx`,
`mix_shift_<target>.xlsx` and `segments_<target>.xlsx` for the objects
above.
