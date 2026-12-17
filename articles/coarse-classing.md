# Coarse classing with an audit trail

## Why manual coarse classing still matters

Optimal binning does one job well: it finds the cut points and the
groupings that maximize the information value of a variable subject to
the admission rules (minimum bin size, monotonicity, hold-out
stability). What it cannot know is how the business reads the variable.
A bureau score is communicated to underwriters in policy bands; a region
is priced as edge and core, not as five regions; an age is quoted in
decades. A scorecard whose bins cut at 33.36 and 48.06 is correct, but
nobody in the credit committee can explain it, and a bin nobody can
explain is a bin nobody will defend when the model is challenged.

There is also a stability argument. The optimal cut points are estimated
on one training window, and a handful of them sit on thin slices of the
distribution. Coarser, rounder bands lose a little information value on
train and often lose nothing on hold-out, while being far less likely to
drift when the population shifts. The lab in `scorecraft` lets the
analyst make exactly that trade, and shows the price of it on train and
hold-out before anything is committed.

What the lab refuses to do is let a manual decision enter silently.
Every proposal is compared against the optimal bins, every acceptance
carries a reason, every override of a blocking rule is a row in an
append-only ledger, and the automatic artifacts are frozen alongside the
manual ones. The scorecard, the R scoring function and the production
SQL consume the manual bins through the very same code path as the
optimal ones, so there is no second implementation to keep in step.

## A fast selection run

The lab opens on an
[`scr_select()`](https://evandeilton.github.io/scorecraft/reference/scr_select.md)
result. The configuration below is a light one: a single thread, two
consensus voters (elastic net and xgboost) and a short bootstrap. The
selection itself is described in
[`vignette("scorecraft", package = "scorecraft")`](https://evandeilton.github.io/scorecraft/articles/scorecraft.md).

``` r

library(scorecraft)
cfg <- scr_config(verbose = FALSE, nthread = 1, use_glmnet = TRUE, use_ranger = FALSE,
                  use_lightgbm = FALSE, xgb_rounds = 60, n_boot = 20)
res <- scr_select(scr_demo, "default", config = cfg,
                  drop = c("id", "churn"), date_col = "ref_date")
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns
#> min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met;
#> control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff):
#> vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp,
#> vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
scr_selected(res)
#>  [1] "vl_score_01"  "vl_redundant" "vl_score_03"  "vl_score_04"  "ds_band"     
#>  [6] "ds_region"    "vl_late"      "vl_score_05"  "vl_score_06"  "vl_score_10" 
#> [11] "vl_score_07"  "vl_score_09"  "vl_score_08"  "vl_hist_04"   "ds_channel"
```

## Opening the lab

[`scr_coarse_classing()`](https://evandeilton.github.io/scorecraft/reference/scr_coarse_classing.md)
covers every variable that reached binning, not only the consensus
shortlist, so a variable failed by screening can be rebinned and forced
in later with a reason. `author` is free text recorded in the ledger; it
defaults to the system user.

``` r

lab <- scr_coarse_classing(res, author = "analyst")
lab
#> <scr_classing> target "default" | opened 2026-12-17 13:38 by analyst | 37 variables | 0 proposals: 0 accepted, 0 discarded
#>   final choice: 15 variables | consensus 15 | force: (none) | drop: (none)
```

Without a variable,
[`scr_classing_view()`](https://evandeilton.github.io/scorecraft/reference/scr_classing_view.md)
prints one line per variable: its current source (optimal or manual),
the number of bins, the train and hold-out IV, the PSI and a verdict
computed with the same rules a proposal will face. The last column says
whether the variable is currently in the final shortlist (`yes`, or
`-`).

``` r

ov <- scr_classing_view(lab)
#> <scr_classing> target "default" | 37 variables
#>   variable                     source    bins  IV train   IV hold     PSI verdict     shortlist
#>   vl_score_01                  optimal      7    0.3850    0.2862  0.0030 ACCEPTABLE  yes
#>   vl_score_02                  optimal      7    0.1722    0.1111  0.0079 ACCEPTABLE  -
#>   vl_score_03                  optimal      7    0.1278    0.0937  0.0079 ACCEPTABLE  yes
#>   vl_score_04                  optimal      7    0.1253    0.1352  0.0031 ACCEPTABLE  yes
#>   vl_score_05                  optimal      5    0.0376    0.0289  0.0024 ACCEPTABLE  yes
#>   vl_score_06                  optimal      7    0.0487    0.0754  0.0028 ACCEPTABLE  yes
#>   vl_score_07                  optimal      6    0.0486    0.0705  0.0071 ACCEPTABLE  yes
#>   vl_score_08                  optimal      6    0.0331    0.0747  0.0046 ACCEPTABLE  yes
#>   vl_score_09                  optimal      7    0.0387    0.0437  0.0038 ACCEPTABLE  yes
#>   vl_score_10                  optimal      7    0.0461    0.0385  0.0063 ACCEPTABLE  yes
#>   vl_score_11                  optimal      6    0.0744    0.0177  0.0064 REVIEW      -
#>   vl_score_12                  optimal      6    0.0708    0.0321  0.0061 REVIEW      -
#>   vl_hist_01                   optimal      4    0.0160    0.0179  0.0075 REVIEW      -
#>   vl_hist_01__sp               optimal      2    0.0325    0.0069  0.0017 REVIEW      -
#>   vl_hist_02                   optimal      5    0.0078    0.0730  0.0033 REVIEW      -
#>   vl_hist_02__sp               optimal      2    0.0300    0.0464  0.0000 ACCEPTABLE  -
#>   vl_hist_03                   optimal      3    0.0196    0.0092  0.0013 REVIEW      -
#>   vl_hist_03__sp               optimal      2    0.0359    0.0764  0.0006 ACCEPTABLE  -
#>   vl_hist_04                   optimal      3    0.0311    0.0809  0.0047 ACCEPTABLE  yes
#>   vl_hist_04__sp               optimal      2    0.0640    0.1053  0.0058 ACCEPTABLE  -
#>   vl_partial_01                optimal      5    0.0038    0.0144  0.0051 REVIEW      -
#>   vl_partial_01__sp            optimal      2    0.0022    0.0036  0.0002 REVIEW      -
#>   vl_partial_02                optimal      4    0.0032    0.0111  0.0013 REVIEW      -
#>   vl_partial_02__sp            optimal      2    0.0031    0.0062  0.0002 REVIEW      -
#>   vl_late                      optimal      7    0.0697    0.0641  0.1027 ACCEPTABLE  yes
#>   vl_noise_01                  optimal      3    0.0034    0.0079  0.0015 REVIEW      -
#>   vl_noise_02                  optimal      6    0.0074    0.0231  0.0062 REVIEW      -
#>   vl_noise_03                  optimal      5    0.0184    0.0173  0.0039 REVIEW      -
#>   vl_noise_04                  optimal      3    0.0102    0.0006  0.0031 REVIEW      -
#>   vl_noise_05                  optimal      6    0.0131    0.0431  0.0144 REVIEW      -
#>   vl_noise_06                  optimal      6    0.0025    0.0501  0.0032 REVIEW      -
#>   vl_redundant                 optimal      7    0.1789    0.1146  0.0066 ACCEPTABLE  yes
#>   ds_region                    optimal      5    0.0850    0.0971  0.0064 ACCEPTABLE  yes
#>   ds_band                      optimal      4    0.0798    0.0780  0.0013 ACCEPTABLE  yes
#>   ds_channel                   optimal      3    0.0273    0.0438  0.0003 ACCEPTABLE  yes
#>   ds_optin                     optimal      3    0.0068    0.0032  0.0019 REVIEW      -
#>   vl_hist_05__sp               optimal      2    0.0183    0.0428  0.0006 REVIEW      -
```

With a variable, the view is the bin table with train and hold-out side
by side, plus a text bar chart of the event rate. `vl_score_01` is a
numeric with seven optimal bins; `ds_region` is a categorical with one
bin per state.

``` r

scr_classing_view(lab, "vl_score_01")
#> <scr_classing> vl_score_01 (numerical) | current: optimal (jedi) | 7 bins | train IV 0.3850, hold-out IV 0.2862 (ratio 0.74)
#>   monotone: yes | min bin 5.2% | PSI 0.0030 (stable) | KS 0.267 | degenerate bins: 0 | verdict: ACCEPTABLE
#>    id  bin                                  n      %  events   rate      WOE      IV |  n.hold      %    rate WOE.hold
#>     1  (-Inf;33.36]                       145   5.2%       3   2.1%   -1.919   0.097 |      69   4.9%    4.3%   -1.317
#>     2  (33.36;48.06]                      829  29.6%      68   8.2%   -0.621   0.091 |     405  28.9%    8.1%   -0.648
#>     3  (48.06;53.88]                      523  18.7%      51   9.8%   -0.429   0.029 |     259  18.5%   13.5%   -0.082
#>     4  (53.88;57.4]                       327  11.7%      53  16.2%    0.152   0.003 |     153  10.9%   13.7%   -0.064
#>     5  (57.4;59.75]                       205   7.3%      38  18.5%    0.317   0.008 |      96   6.9%   11.5%   -0.270
#>     6  (59.75;63.94]                      288  10.3%      56  19.4%    0.373   0.016 |     156  11.1%   21.8%    0.497
#>     7  (63.94;+Inf]                       483  17.2%     130  26.9%    0.791   0.140 |     262  18.7%   25.2%    0.686
#>   event rate by bin (train | hold-out)
#>     1  #                    2.1% | ###                  4.3%
#>     2  #####                8.2% | #####                8.1%
#>     3  #######              9.8% | #########           13.5%
#>     4  ###########         16.2% | #########           13.7%
#>     5  ############        18.5% | ########            11.5%
#>     6  #############       19.4% | ###############     21.8%
#>     7  ##################  26.9% | #################   25.2%
```

``` r

scr_classing_view(lab, "ds_region")
#> <scr_classing> ds_region (categorical) | current: optimal (jedi) | 5 bins | train IV 0.0850, hold-out IV 0.0971 (ratio 1.14)
#>   monotone: yes | min bin 7.9% | PSI 0.0064 (stable) | KS 0.114 | degenerate bins: 0 | verdict: ACCEPTABLE
#>    id  bin                                  n      %  events   rate      WOE      IV |  n.hold      %    rate WOE.hold
#>     1  CENTRE                             539  19.2%      57  10.6%   -0.338   0.019 |     301  21.5%   13.0%   -0.130
#>     2  EAST                             1,139  40.7%     144  12.6%   -0.140   0.008 |     551  39.4%   13.8%   -0.058
#>     3  WEST                               582  20.8%      82  14.1%   -0.013   0.000 |     269  19.2%   10.0%   -0.419
#>     4  NORTH                              318  11.4%      66  20.8%    0.455   0.028 |     178  12.7%   23.6%    0.599
#>     5  SOUTH                              222   7.9%      50  22.5%    0.561   0.030 |     101   7.2%   18.8%    0.312
#>   event rate by bin (train | hold-out)
#>     1  ########            10.6% | ##########          13.0%
#>     2  ##########          12.6% | ###########         13.8%
#>     3  ###########         14.1% | ########            10.0%
#>     4  ################    20.8% | ##################  23.6%
#>     5  #################   22.5% | ##############      18.8%
```

## Proposing bins

[`scr_classing_propose()`](https://evandeilton.github.io/scorecraft/reference/scr_classing_propose.md)
takes exactly one instruction per call. For a numeric variable the
instruction is `breaks` (absolute interior cut points), `merge`
(adjacent bin ids) or `split` (`c(id, at)`). For a categorical it is
`groups` (a list of character vectors, optionally named), `merge` (bin
ids), `missing_to` (which bin receives the `"MISSING"` category) or
`other_to` (the catch-all bin for every training category not listed). A
proposal is a value: nothing changes in the lab until it is accepted.

### Numeric: breaks, merge, split

Suppose underwriting quotes `vl_score_01` in the bands below 40, 40 to
55, 55 to 70 and above 70.

``` r

p_breaks <- scr_classing_propose(lab, "vl_score_01", breaks = c(40, 55, 70))
p_breaks
#> <scr_classing_proposal> P001 vl_score_01 | breaks = c(40, 55, 70) | 2026-12-17 13:38
#>                         optimal     manual      delta
#>   n_bins                      7          4         -3
#>   iv_train               0.3850     0.2993    -0.0857
#>   iv_holdout             0.2862     0.2740    -0.0122
#>   iv_ratio               0.7435     0.9236     0.1801
#>   ks                     0.2669     0.2472    -0.0197
#>   psi                    0.0030     0.0032     0.0002
#>   min_bin_pct            0.0518     0.0786     0.0268
#>   largest_bin_pct        0.2961     0.4307     0.1346
#>   n_degenerate                0          0          0
#>   monotonic                   1          1          0
#>   manual bins (train | hold-out)
#>     1  (-Inf;40.000000]                   405  14.5%   5.9%  -0.970 |     193  13.8%   5.2%  -1.133
#>     2  (40.000000;55.000000]            1,206  43.1%  10.0%  -0.399 |     588  42.0%  11.4%  -0.277
#>     3  (55.000000;70.000000]              969  34.6%  19.6%   0.384 |     520  37.1%  18.1%   0.263
#>     4  (70.000000;+Inf]                   220   7.9%  29.1%   0.904 |      99   7.1%  32.3%   1.035
#>   Verdict: ACCEPTABLE - no warning raised.
```

The header repeats the instruction. The comparison table has one row per
metric and three columns: the optimal bins, the proposal and the
difference. Here the four policy bands cost about 0.05 of IV on train
and about 0.014 on hold-out, while the IV ratio (hold-out over train),
the KS and the smallest bin all improve, and the PSI halves. Below the
table are the manual bins themselves with count, share, event rate and
WOE on train and on hold-out. No warning was raised, so the verdict is
`ACCEPTABLE`.

`merge` and `split` are relative to the *current* bins of the variable
and resolve to absolute cut points, which is what the header shows.

``` r

p_merge <- scr_classing_propose(lab, "vl_score_01", merge = c(1, 2))
p_merge$entry$cutpoints
#> [1] 48.06 53.88 57.40 59.75 63.94
p_split <- scr_classing_propose(lab, "vl_score_01",
                                split = c(1, res$fit$results$vl_score_01$cutpoints[1] - 5))
p_split
#> <scr_classing_proposal> P003 vl_score_01 | split = c(1, 28.36) | 2026-12-17 13:38
#>                         optimal     manual      delta
#>   n_bins                      7          8          1
#>   iv_train               0.3850     0.4063     0.0213
#>   iv_holdout             0.2862     0.2880     0.0018
#>   iv_ratio               0.7435     0.7514     0.0079
#>   ks                     0.2669     0.2669     0.0000
#>   psi                    0.0030     0.0030     0.0001
#>   min_bin_pct            0.0518     0.0211    -0.0307
#>   largest_bin_pct        0.2961     0.2961     0.0000
#>   n_degenerate                0          0          0
#>   monotonic                   1          0         -1
#>   manual bins (train | hold-out)
#>     1  (-Inf;28.360000]                    59   2.1%   3.4%  -1.555 |      27   1.9%   7.4%  -0.751
#>     2  (28.360000;33.360000]               86   3.1%   1.2%  -2.648 |      42   3.0%   2.4%  -1.939
#>     3  (33.360000;48.060000]              829  29.6%   8.2%  -0.620 |     405  28.9%   8.1%  -0.648
#>     4  (48.060000;53.880000]              523  18.7%   9.8%  -0.430 |     259  18.5%  13.5%  -0.082
#>     5  (53.880000;57.400000]              327  11.7%  16.2%   0.152 |     153  10.9%  13.7%  -0.064
#>     6  (57.400000;59.750000]              205   7.3%  18.5%   0.314 |      96   6.9%  11.5%  -0.270
#>     7  (59.750000;63.940000]              288  10.3%  19.4%   0.373 |     156  11.1%  21.8%   0.497
#>     8  (63.940000;+Inf]                   483  17.2%  26.9%   0.796 |     262  18.7%  25.2%   0.686
#>   Warnings
#>     - NOT_MONOTONIC
#>     - TOO_MANY_BINS
#>   Verdict: REVIEW - advisory warnings only; accept with a reason or discard.
```

The split proposal is a `REVIEW` on two counts: the new first bin holds
2% of the training rows and breaks the monotone pattern of the event
rate (`NOT_MONOTONIC`), and eight bins exceed the configured maximum of
seven (`TOO_MANY_BINS`). A `REVIEW` verdict is advisory: the proposal
can be accepted with a reason or discarded. Every proposal takes the
next id from the lab’s counter (`P001`, `P002`, …), whether or not it is
later acted on, so the ids in a session count the proposals made, not
the decisions taken. A proposal is a value and can be kept for as long
as the lab is open; the lab only refuses a proposal that has already
been accepted or discarded.

### Categorical: groups, other_to, missing_to

Pricing works with two regions. Names given to the groups are display
labels; the bin label stored in the entry is the categories joined by
the configuration’s separator, exactly as the binning engine writes it.

``` r

p_groups <- scr_classing_propose(lab, "ds_region",
                                 groups = list(edge = c("NORTH", "SOUTH"),
                                               core = c("EAST", "WEST", "CENTRE")))
p_groups
#> <scr_classing_proposal> P004 ds_region | groups = list(edge = c("NORTH", "SOUTH"), core = c("EAST", "WEST", "CENTRE")) | 2026-12-17 13:38
#>                         optimal     manual      delta
#>   n_bins                      5          2         -3
#>   iv_train               0.0850     0.0739    -0.0110
#>   iv_holdout             0.0971     0.0786    -0.0186
#>   iv_ratio               1.1432     1.0568    -0.0864
#>   ks                     0.1141     0.1141     0.0000
#>   psi                    0.0064     0.0003    -0.0061
#>   min_bin_pct            0.0793     0.1929     0.1136
#>   largest_bin_pct        0.4068     0.8071     0.4004
#>   n_degenerate                0          0          0
#>   monotonic                   1          1          0
#>   manual bins (train | hold-out)
#>     1  NORTH | SOUTH                      540  19.3%  21.5%   0.499 |     279  19.9%  21.9%   0.501
#>     2  EAST | WEST | CENTRE             2,260  80.7%  12.5%  -0.149 |   1,121  80.1%  12.7%  -0.156
#>   Warnings
#>     - IV_LOSS_VS_OPTIMAL
#>   Verdict: REVIEW - advisory warnings only; accept with a reason or discard.
```

Every training category must land somewhere. Listing them all is one
option; the other is to name a catch-all bin with `other_to`, which is
also how a reviewer says “everything else goes here”. The result is the
same grouping, and the entry records that the second bin is the
catch-all (`is_other`).

``` r

p_other <- scr_classing_propose(lab, "ds_region",
                                groups = list(edge = c("NORTH", "SOUTH"), rest = "EAST"),
                                other_to = "rest")
p_other$entry$bin
#> [1] "NORTH%;%SOUTH"        "EAST%;%WEST%;%CENTRE"
p_other$entry$manual$is_other
#> [1] FALSE  TRUE
```

`ds_optin` carries a `"MISSING"` category, which the optimal binning
kept on its own. `missing_to` folds it into another bin.

``` r

p_missing <- scr_classing_propose(lab, "ds_optin", missing_to = 1)
p_missing$entry$bin
#> [1] "YES%;%MISSING" "NO"
p_missing$verdict
#> [1] "REVIEW"
p_missing$warnings
#> [1] "IV_BELOW_MIN"       "IV_LOW_ON_HOLDOUT"  "IV_LOSS_VS_OPTIMAL"
#> [4] "IV_RATIO_UNSTABLE"
```

The optimal bins of `ds_optin` carried a training IV of 0.0065 (see the
overview); folding `"MISSING"` into `YES` leaves almost none, below the
admission minimum, and loses more than the lab allows on hold-out. With
a training IV that close to zero, the hold-out/train IV ratio says
nothing either, hence `IV_RATIO_UNSTABLE`.

### Reading the warnings and the verdict

Every proposal is screened with the eight engine rules on train,
revalidated on hold-out with the bins frozen, and checked against a few
lab-specific rules. Codes fall into two tiers.

- **Warnings** (advisory) give a `REVIEW` verdict: the engine screening
  codes (`NOT_MONOTONIC`, `SMALL_BIN`, `IV_BELOW_MIN`, `IV_SUSPECT`, …),
  the hold-out codes (`IV_DROPS_ON_HOLDOUT`, `IV_LOW_ON_HOLDOUT`,
  `PSI_UNSTABLE`, …), `IV_LOSS_VS_OPTIMAL`, raised when the hold-out IV
  falls more than `lab_max_iv_loss` (10% by default) below the optimal
  one, and `IV_RATIO_UNSTABLE`, raised when the train IV is below
  `iv_min` and the hold-out/train IV ratio therefore carries little
  information. The `ds_region` grouping is a `REVIEW` for
  `IV_LOSS_VS_OPTIMAL` alone: two regions lose about a fifth of the
  hold-out IV of five states.
- **Blocking** codes give a `BLOCKED` verdict: an empty bin, a
  degenerate bin (no events or no non-events, unless the lab was opened
  with `laplace > 0`), a bin below `lab_min_bin_pct_hard` (0.5%) and a
  manual IV crossing `iv_max`, the leakage ceiling. The lab must not be
  the place where leakage is manufactured.

`ACCEPTABLE` means no code at all. The verdict, the codes and the reason
travel with the decision into the ledger.

## Accepting, discarding and the blocked path

`reason` is mandatory, at least five characters, and it is the audit
trail: write what a reviewer would need to read a year from now. Both
verbs return the updated lab, so the idiom is to reassign.

``` r

lab <- scr_classing_accept(lab, p_breaks, reason = "policy bands 40/55/70 used by underwriting")
```

The grouping proposed in the previous section is still valid and is
accepted in turn.

``` r

lab <- scr_classing_accept(lab, p_groups, reason = "edge/core is what pricing uses")
```

The `ds_optin` proposal erased what little signal the variable had, so
it is discarded, with a reason, and the variable keeps its optimal bins.
A discarded proposal is a ledger row too.

``` r

lab <- scr_classing_discard(lab, p_missing, reason = "folding MISSING into YES erases the signal")
```

A blocking rule cannot be accepted through the normal path. A break at
-5000 on `vl_score_04`, whose minimum is above 16, leaves the first bin
empty:

``` r

p_blocked <- scr_classing_propose(lab, "vl_score_04", breaks = c(-5000, 50))
p_blocked$verdict
#> [1] "BLOCKED"
p_blocked$blocking
#> [1] "EMPTY_BIN"
```

``` r

scr_classing_accept(lab, p_blocked, reason = "we need this band for the policy")
#> Error:
#> ! scr_classing_accept(): proposal P007 is BLOCKED (EMPTY_BIN). Pass override = TRUE to accept it anyway; the override is recorded.
```

The override path is `override = TRUE`. It exists because there are
legitimate reasons to carry a band the training data does not populate
(a policy floor that will bind on a future population, for example), but
it is never silent: the ledger receives an `override` row naming the
blocking codes, followed by the `accept` row. Here it is exercised on a
copy of the lab so that the session carries on without the empty bin.

``` r

lab_override <- scr_classing_accept(lab, p_blocked, reason = "deliberate policy floor at -5000",
                                    override = TRUE)
scr_decisions(lab_override)[variable == "vl_score_04", .(seq, action, proposal_id, verdict, warnings, reason)]
#>      seq   action proposal_id verdict
#>    <int>   <char>      <char>  <char>
#> 1:     4 override        P007 BLOCKED
#> 2:     5   accept        P007 BLOCKED
#>                                                                                         warnings
#>                                                                                           <char>
#> 1:                                                                                     EMPTY_BIN
#> 2: IV_UNDEFINED;NOT_MONOTONIC;SMALL_BIN;IV_DROPS_ON_HOLDOUT;IV_LOW_ON_HOLDOUT;IV_LOSS_VS_OPTIMAL
#>                              reason
#>                              <char>
#> 1: deliberate policy floor at -5000
#> 2: deliberate policy floor at -5000
```

## Choosing the variables

[`scr_classing_choose()`](https://evandeilton.github.io/scorecraft/reference/scr_classing_choose.md)
builds the final list as `(consensus shortlist + force) - drop`,
optionally intersected with `keep`. `force` is allowed for any variable
that reached binning, with two exceptions that need `override = TRUE`: a
variable failed for `IV_SUSPICIOUS` (the leakage ceiling) and a derived
`__sp` flag when `allow_derived_final = FALSE`. `reason` is one string
for every variable named, or a character vector named by variable.

`vl_score_10` is in the consensus shortlist but will not be available at
decision time; `vl_score_03` was failed by screening for `NOT_MONOTONIC`
but policy requires it on the card.

``` r

scr_funnel(res, cols = "all")[feature %in% c("vl_score_10", "vl_score_03"),
                              .(feature, exit_stage, screen_reason)]
#>        feature  exit_stage screen_reason
#>         <char>      <char>        <char>
#> 1: vl_score_03 07.approved            OK
#> 2: vl_score_10 07.approved            OK
lab <- scr_classing_choose(lab, drop = "vl_score_10", force = "vl_score_03",
                           reason = c(vl_score_10 = "not available at decision time",
                                      vl_score_03 = "policy: bureau band must be scored"))
```

## The session summary and the ledger

Printing the lab summarizes the session: the variables touched with bins
and IV before and after, the verdicts, the reasons, the discards and the
final choice.

``` r

lab
#> <scr_classing> target "default" | opened 2026-12-17 13:38 by analyst | 37 variables | 7 proposals: 2 accepted, 1 discarded
#>   variable                   action      bins          IV train       IV hold-out verdict     reason
#>   vl_score_01                accepted  7->4     0.3850->0.2993     0.2862->0.2740   ACCEPTABLE  policy bands 40/55/70 used by underwriti
#>   ds_region                  accepted  5->2     0.0850->0.0739     0.0971->0.0786   REVIEW      edge/core is what pricing uses
#>   ds_optin                   discard  P006: folding MISSING into YES erases the sign
#>   final choice: 14 variables | consensus 15 | force: vl_score_03 | drop: vl_score_10
```

[`scr_decisions()`](https://evandeilton.github.io/scorecraft/reference/scr_decisions.md)
returns the ledger: one row per decision, append-only, with the author,
the timestamp, the instruction, the metrics before and after, the
verdict, the codes and the reason. The same function reads the ledger
from the committed result and from the scorecard fitted on it.

``` r

scr_decisions(lab)[, .(seq, variable, action, proposal_id, verdict, reason)]
#>      seq    variable  action proposal_id    verdict
#>    <int>      <char>  <char>      <char>     <char>
#> 1:     1 vl_score_01  accept        P001 ACCEPTABLE
#> 2:     2   ds_region  accept        P004     REVIEW
#> 3:     3    ds_optin discard        P006     REVIEW
#> 4:     4 vl_score_03   force        <NA>       <NA>
#> 5:     5 vl_score_10    drop        <NA>       <NA>
#>                                        reason
#>                                        <char>
#> 1: policy bands 40/55/70 used by underwriting
#> 2:             edge/core is what pricing uses
#> 3: folding MISSING into YES erases the signal
#> 4:         policy: bureau band must be scored
#> 5:             not available at decision time
```

## The spec round trip: a reviewer edits in a spreadsheet

Not every reviewer works in R.
[`scr_classing_spec()`](https://evandeilton.github.io/scorecraft/reference/scr_classing_spec.md)
writes the classing as a long table, one row per bin of every variable,
optimal and manual. The authoritative columns a reviewer may edit are
`lower` and `upper` for numerics, `categories` and `is_other` for
categoricals, and `reason`; everything else (counts, rates, WOE) is
context and is regenerated on read. Open ends are written as empty
cells. A `.xlsx` path writes a workbook through openxlsx; a `.csv` path
needs nothing.

``` r

spec <- scr_classing_spec(lab)
spec
#> <scr_classing_spec> 168 bins | 37 variables (2 manual)
#>     variable    type bin_id             bin_label lower upper categories
#>  vl_score_01 numeric      1      (-Inf;40.000000]    NA 40.00       <NA>
#>  vl_score_01 numeric      2 (40.000000;55.000000] 40.00 55.00       <NA>
#>  vl_score_01 numeric      3 (55.000000;70.000000] 55.00 70.00       <NA>
#>  vl_score_01 numeric      4      (70.000000;+Inf] 70.00    NA       <NA>
#>  vl_score_02 numeric      1           (-Inf;42.7]    NA 42.70       <NA>
#>  vl_score_02 numeric      2           (42.7;45.6] 42.70 45.60       <NA>
#>  vl_score_02 numeric      3          (45.6;48.66] 45.60 48.66       <NA>
#>  vl_score_02 numeric      4         (48.66;58.03] 48.66 58.03       <NA>
#>  vl_score_02 numeric      5         (58.03;64.44] 58.03 64.44       <NA>
#>  vl_score_02 numeric      6         (64.44;70.58] 64.44 70.58       <NA>
#>  vl_score_02 numeric      7          (70.58;+Inf] 70.58    NA       <NA>
#>  vl_score_03 numeric      1          (-Inf;47.39]    NA 47.39       <NA>
#>  is_other  source                                     reason
#>     FALSE  manual policy bands 40/55/70 used by underwriting
#>     FALSE  manual policy bands 40/55/70 used by underwriting
#>     FALSE  manual policy bands 40/55/70 used by underwriting
#>     FALSE  manual policy bands 40/55/70 used by underwriting
#>     FALSE optimal                                       <NA>
#>     FALSE optimal                                       <NA>
#>     FALSE optimal                                       <NA>
#>     FALSE optimal                                       <NA>
#>     FALSE optimal                                       <NA>
#>     FALSE optimal                                       <NA>
#>     FALSE optimal                                       <NA>
#>     FALSE optimal                                       <NA>
#>   ... (+156 rows)
spec_file <- file.path(tempdir(), "classing_default.csv")
scr_classing_spec(lab, file = spec_file)
```

A reviewer opens the file, moves the first cut of `vl_score_01` from 40
to 42 and writes why in `reason`. Done in R, as it would be done in a
spreadsheet cell by cell:

``` r

sheet <- read.csv(spec_file, stringsAsFactors = FALSE)
i1 <- sheet$variable == "vl_score_01" & sheet$bin_id == 1
sheet$upper[i1]  <- 42
sheet$reason[sheet$variable == "vl_score_01"] <- "reviewer: first cut moved to 42 to match the bureau band"
write.csv(sheet, spec_file, row.names = FALSE, na = "")
```

[`scr_classing_read()`](https://evandeilton.github.io/scorecraft/reference/scr_classing_spec.md)
validates the file before anything else happens: `bin_id` must run from
1 to k without gaps, `upper` must be finite and strictly increasing
except on the last bin, and the `lower` of every bin must equal the
`upper` of the one before it. The edit above touched only `upper`, so
the file is refused with a named reason.

``` r

scr_classing_read(spec_file)
#> Error:
#> ! scr_classing_read(): invalid spec
#>   - vl_score_01: `lower` of bin i must equal `upper` of bin i-1 (contiguity)
```

Fixing the neighboring `lower` makes the spec contiguous again.

``` r

sheet$lower[sheet$variable == "vl_score_01" & sheet$bin_id == 2] <- 42
write.csv(sheet, spec_file, row.names = FALSE, na = "")
spec_back <- scr_classing_read(spec_file)
```

[`scr_classing_import()`](https://evandeilton.github.io/scorecraft/reference/scr_classing_spec.md)
compares the file with the lab’s current bins and turns every variable
that differs into a proposal, with the same checks and the same
comparison as a proposal made by hand. The reviewer’s reason arrives as
`imported_reason`; nothing is accepted on the analyst’s behalf.

``` r

imported <- scr_classing_import(lab, spec_back)
names(imported)
#> [1] "vl_score_01"
imported$vl_score_01$imported_reason
#> [1] "reviewer: first cut moved to 42 to match the bureau band"
imported$vl_score_01
#> <scr_classing_proposal> P008 vl_score_01 | breaks = c(42, 55, 70) | 2026-12-17 13:38
#>                         optimal    current     manual      delta
#>   n_bins                      7          4          4         -3
#>   iv_train               0.3850     0.2993     0.2990    -0.0860
#>   iv_holdout             0.2862     0.2740     0.2631    -0.0231
#>   iv_ratio               0.7435     0.9236     0.8867     0.1432
#>   ks                     0.2669     0.2472     0.2472    -0.0197
#>   psi                    0.0030     0.0032     0.0035     0.0005
#>   min_bin_pct            0.0518     0.0786     0.0786     0.0268
#>   largest_bin_pct        0.2961     0.4307     0.3904     0.0943
#>   n_degenerate                0          0          0          0
#>   monotonic                   1          1          1          0
#>   manual bins (train | hold-out)
#>     1  (-Inf;42.000000]                   518  18.5%   6.4%  -0.893 |     242  17.3%   6.2%  -0.943
#>     2  (42.000000;55.000000]            1,093  39.0%  10.2%  -0.375 |     539  38.5%  11.5%  -0.266
#>     3  (55.000000;70.000000]              969  34.6%  19.6%   0.384 |     520  37.1%  18.1%   0.263
#>     4  (70.000000;+Inf]                   220   7.9%  29.1%   0.904 |      99   7.1%  32.3%   1.035
#>   Verdict: ACCEPTABLE - no warning raised.
```

The comparison now has a fourth column, `current`, because the variable
already carries an accepted manual proposal. Accepting the imported one
supersedes it, and the ledger records both facts.

``` r

lab <- scr_classing_accept(lab, imported$vl_score_01, reason = imported$vl_score_01$imported_reason)
scr_decisions(lab)[variable == "vl_score_01", .(seq, action, proposal_id, instruction, verdict)]
#>      seq    action proposal_id            instruction    verdict
#>    <int>    <char>      <char>                 <char>     <char>
#> 1:     1    accept        P001 breaks = c(40, 55, 70) ACCEPTABLE
#> 2:     6 supersede        P001                   <NA>       <NA>
#> 3:     7    accept        P008 breaks = c(42, 55, 70) ACCEPTABLE
```

## Committing the lab: what changed

[`scr_classing_apply()`](https://evandeilton.github.io/scorecraft/reference/scr_classing_apply.md)
returns a new `scr_result`. The input result is not modified. Inside the
new one, the accepted manual entries replace the optimal ones in `fit`,
the screening and hold-out rows of those variables are recomputed with
the same pipeline functions, the final shortlist is the one implied by
the choice, and the funnel, gains, SQL and summary are rebuilt.

``` r

res2 <- scr_classing_apply(lab)
res2
#> <scr_result> target "default"
#>   4,200 rows (train 2,800 / hold-out 1,400) | split out-of-time at 2026-05-01
#>   event: 14.25% on train, 14.50% on hold-out | 0.6s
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
#>   7. manual         14 ###########
#> 
#> Approved: 14
#>    1. vl_score_01                                  IV  0.299  KS 0.247
#>    2. vl_redundant                                 IV  0.179  KS 0.160
#>    3. vl_score_03                                  IV  0.128  KS 0.133
#>    4. vl_score_04                                  IV  0.125  KS 0.131
#>    5. ds_band                                      IV  0.080  KS 0.110
#>   ... (+9) - scr_selected() for the list
#> 
#> Models (hold-out)
#>   glmnet    AUC 0.7462 [0.7099, 0.7819]  KS 0.3773
#>   xgboost   AUC 0.7362 [0.7054, 0.7757]  KS 0.3506
#> 
#> Warnings
#>   - 3 derived flag(s) outside the deliverable by policy (allow_derived_final)
#> 
#> Coarse classing: 2 manual bin(s), 0 forced in, 1 dropped, 7 decision(s) by analyst - scr_decisions()
```

[`scr_selected()`](https://evandeilton.github.io/scorecraft/reference/scr_selected.md)
on the new result returns the final list; the automatic one is still
there under `which = "consensus"`.

``` r

scr_selected(res2)
#>  [1] "vl_score_01"  "vl_redundant" "vl_score_03"  "vl_score_04"  "ds_band"     
#>  [6] "ds_region"    "vl_late"      "vl_score_05"  "vl_score_06"  "vl_score_07" 
#> [11] "vl_score_09"  "vl_score_08"  "vl_hist_04"   "ds_channel"
scr_selected(res2, "consensus")
#>  [1] "vl_score_01"  "vl_redundant" "vl_score_03"  "vl_score_04"  "ds_band"     
#>  [6] "ds_region"    "vl_late"      "vl_score_05"  "vl_score_06"  "vl_score_10" 
#> [11] "vl_score_07"  "vl_score_09"  "vl_score_08"  "vl_hist_04"   "ds_channel"
setdiff(scr_selected(res2), scr_selected(res2, "consensus"))
#> character(0)
setdiff(scr_selected(res2, "consensus"), scr_selected(res2))
#> [1] "vl_score_10"
```

The funnel gains two columns. `provenance` says what the lab did to each
variable (`auto`, `manual:rebin`, `manual:add`, `manual:drop`, or
`manual:rebin+add` / `manual:rebin+drop` when both happened) and
`manual_reason` carries the reason. A dropped variable exits at a new
stage, `08.manual_drop`; a forced one is `07.approved` even though the
consensus never selected it.

``` r

touched <- c("vl_score_01", "ds_region", "vl_score_03", "vl_score_10")
scr_funnel(res2, cols = "all")[feature %in% touched,
                               .(feature, exit_stage, provenance, manual_reason)]
#>        feature     exit_stage   provenance
#>         <char>         <char>       <char>
#> 1: vl_score_01    07.approved manual:rebin
#> 2: vl_score_03    07.approved         auto
#> 3:   ds_region    07.approved manual:rebin
#> 4: vl_score_10 08.manual_drop  manual:drop
#>                                               manual_reason
#>                                                      <char>
#> 1: reviewer: first cut moved to 42 to match the bureau band
#> 2:                       policy: bureau band must be scored
#> 3:                           edge/core is what pricing uses
#> 4:                           not available at decision time
```

The automatic fit is frozen as `fit_auto`, so the optimal cut points
remain available next to the manual ones for as long as the result
lives.

``` r

res2$fit_auto$results$vl_score_01$cutpoints
#> [1] 33.36 48.06 53.88 57.40 59.75 63.94
res2$fit$results$vl_score_01$cutpoints
#> [1] 42 55 70
res2$fit$summary[res2$fit$summary$feature %in% c("vl_score_01", "ds_region"),
                 c("feature", "algorithm", "n_bins", "total_iv")]
#>        feature algorithm n_bins   total_iv
#> 1  vl_score_01    manual      4 0.29898958
#> 33   ds_region    manual      2 0.07392963
```

## Refitting the scorecard

[`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md)
on the committed result fits the logistic regression on the WOE columns
of the final list, the manual ones included, and aligns the score
exactly as before. The points of a manually binned variable are
distributed over its four policy bands.

``` r

sc <- scr_scorecard(res2)
sc
#> <scr_scorecard> target "default" | 14 variables | higher_is_safer
#>   scale: 600 points at odds 50:1 (safe:event), PDO 20 | alignment regression
#>   score = 489.9232 + -26.9741 * logit | base_points = 538
#>   train    n 2,800   AUC 0.8005 [0.7810, 0.8178]  KS 0.4471  Gini 0.6010
#>   holdout  n 1,400   AUC 0.7467 [0.7110, 0.7830]  KS 0.3916  Gini 0.4934
#>   score PSI (hold-out): 0.0125 - fixed: stable | adjusted (0.0181): stable
#> 
#> Points (first rows)
#>   vl_score_01                  (-Inf;42.000000]             -0.893      29
#>   vl_score_01                  (42.000000;55.000000]        -0.375      12
#>   vl_score_01                  (55.000000;70.000000]         0.384     -12
#>   vl_score_01                  (70.000000;+Inf]              0.904     -29
#>   vl_redundant                 (-Inf;42.78]                 -0.819      23
#>   vl_redundant                 (42.78;48.42]                -0.227       6
#>   vl_redundant                 (48.42;58.07]                -0.164       5
#>   vl_redundant                 (58.07;64.48]                 0.029      -1
#>   ... (+67 rows)
sc$points[variable == "vl_score_01", .(variable, bin, woe, points)]
#>       variable                   bin        woe points
#>         <char>                <char>      <num>  <num>
#> 1: vl_score_01      (-Inf;42.000000] -0.8929622     29
#> 2: vl_score_01 (42.000000;55.000000] -0.3753944     12
#> 3: vl_score_01 (55.000000;70.000000]  0.3836922    -12
#> 4: vl_score_01      (70.000000;+Inf]  0.9037063    -29
sc$points[variable == "ds_region", .(variable, bin, woe, points)]
#>     variable                  bin        woe points
#>       <char>               <char>      <num>  <num>
#> 1: ds_region        NORTH%;%SOUTH  0.4985359    -15
#> 2: ds_region EAST%;%WEST%;%CENTRE -0.1492097      5
```

The manual decisions have a price, and the committee should see it. The
scorecard fitted on the optimal bins and the consensus shortlist is the
benchmark:

``` r

sc_auto <- scr_scorecard(res)
rbind(scr_score_metrics(sc_auto)[, .(card = "optimal", sample, auc, auc_lo, auc_hi, ks)],
      scr_score_metrics(sc)[, .(card = "manual", sample, auc, auc_lo, auc_hi, ks)])
#>       card  sample       auc    auc_lo    auc_hi        ks
#>     <char>  <char>     <num>     <num>     <num>     <num>
#> 1: optimal   train 0.8175823 0.7989855 0.8306014 0.4958387
#> 2: optimal holdout 0.7510278 0.7154129 0.7866212 0.3853023
#> 3:  manual   train 0.8005071 0.7810142 0.8177509 0.4471163
#> 4:  manual holdout 0.7467108 0.7110264 0.7830301 0.3915824
```

On hold-out the manual card gives up about 0.005 of AUC and 0.03 of KS,
well inside the bootstrap interval of either card. Whether policy bands,
a two-region grouping, a forced bureau variable and a dropped
unavailable one are worth that is a business decision; the lab makes
sure it is taken with the numbers on the table.

The model card states the provenance in words: which binning algorithms
the card mixes, whether the shortlist came from the consensus or from
the lab, how many manual bins it carries and which variables were forced
in or dropped. The ledger travels into the scorecard as well.

``` r

str(sc$model_card[c("binning_algorithm", "shortlist_source", "n_manual_bins",
                    "manual_bins", "forced_in", "manual_dropped", "n_decisions")])
#> List of 7
#>  $ binning_algorithm: chr "manual, jedi"
#>  $ shortlist_source : chr "manual"
#>  $ n_manual_bins    : int 2
#>  $ manual_bins      : chr "vl_score_01, ds_region"
#>  $ forced_in        : chr ""
#>  $ manual_dropped   : chr "vl_score_10"
#>  $ n_decisions      : int 7
nrow(scr_decisions(sc))
#> [1] 7
```

## Production: R and SQL follow the manual bins

Nothing downstream needs to know that a bin was drawn by hand.
[`scr_apply()`](https://evandeilton.github.io/scorecraft/reference/scr_apply.md)
scores new rows in R with the frozen pre-processing and the frozen bins;
the points for `vl_score_01` fall in one of the four policy bands and
the points for `ds_region` in one of the two regions.

``` r

new <- head(scr_demo, 5)
new[, c("vl_score_01", "ds_region")]
#>   vl_score_01 ds_region
#> 1       71.94      EAST
#> 2       39.02      WEST
#> 3       57.39    CENTRE
#> 4       57.38     NORTH
#> 5       54.20      WEST
scr_apply(sc, new, what = "points")[, .(score, score_points, vl_score_01_points, ds_region_points)]
#>       score score_points vl_score_01_points ds_region_points
#>       <num>        <num>              <num>            <num>
#> 1: 568.0247          569                -29                5
#> 2: 577.9249          577                 29                5
#> 3: 505.5422          506                -12                5
#> 4: 490.8984          490                -12              -15
#> 5: 534.0822          534                 12                5
```

[`scr_sql()`](https://evandeilton.github.io/scorecraft/reference/scr_sql.md)
emits the same thing for the database. The header carries the provenance
line; for the two variables touched, the lines below show the frozen
pre-processing, the WOE `CASE` on the manual cut points and groupings
with full precision, and the bin-index `CASE` on the same cuts. The tail
composes the whole points from that index.

``` r

sql <- scr_sql(sc, table = "prd.customers", dialect = "databricks")
sql_lines <- unlist(strsplit(sql, "\n", fixed = TRUE))
cat(grep("^-- Provenance", sql_lines, value = TRUE), sep = "\n")
#> -- Provenance: 2 manually binned (vl_score_01, ds_region), 0 forced in ((none)), 1 dropped (vl_score_10) - see the decision ledger
cat(grep("WHEN (vl_score_01|ds_region) ", sql_lines, value = TRUE), sep = "\n")
#>     CASE WHEN vl_score_01 IS NULL OR vl_score_01 IN (-999) THEN 52.75 ELSE vl_score_01 END AS vl_score_01,
#>     WHEN vl_score_01 IS NULL THEN 0
#>     WHEN vl_score_01 <= 42 THEN -0.8929621501396132
#>     WHEN vl_score_01 > 42 AND vl_score_01 <= 55 THEN -0.37539440893887893
#>     WHEN vl_score_01 > 55 AND vl_score_01 <= 70 THEN 0.3836922056211275
#>     WHEN vl_score_01 > 70 THEN 0.9037062554415245
#>     WHEN ds_region IS NULL THEN 0
#>     WHEN ds_region IN ('NORTH', 'SOUTH') THEN 0.4985359152057967
#>     WHEN ds_region IN ('EAST', 'WEST', 'CENTRE') THEN -0.1492097461959896
#>     WHEN vl_score_01 IS NULL THEN NULL
#>     WHEN vl_score_01 <= 42 THEN 1
#>     WHEN vl_score_01 > 42 AND vl_score_01 <= 55 THEN 2
#>     WHEN vl_score_01 > 55 AND vl_score_01 <= 70 THEN 3
#>     WHEN vl_score_01 > 70 THEN 4
#>     WHEN ds_region IS NULL THEN NULL
#>     WHEN ds_region IN ('NORTH', 'SOUTH') THEN 1
#>     WHEN ds_region IN ('EAST', 'WEST', 'CENTRE') THEN 2
cat(tail(sql, 8), sep = "\n")
#>       CASE vl_score_06_idx WHEN 1 THEN 9 WHEN 2 THEN 4 WHEN 3 THEN 0 WHEN 4 THEN -4 WHEN 5 THEN -5 WHEN 6 THEN -5 WHEN 7 THEN -14 ELSE 0 END AS vl_score_06_points,
#>       CASE vl_score_07_idx WHEN 1 THEN 14 WHEN 2 THEN 6 WHEN 3 THEN 6 WHEN 4 THEN 1 WHEN 5 THEN -2 WHEN 6 THEN -7 ELSE 0 END AS vl_score_07_points,
#>       CASE vl_score_09_idx WHEN 1 THEN 17 WHEN 2 THEN 6 WHEN 3 THEN 2 WHEN 4 THEN 0 WHEN 5 THEN -1 WHEN 6 THEN -4 WHEN 7 THEN -7 ELSE 0 END AS vl_score_09_points,
#>       CASE vl_score_08_idx WHEN 1 THEN 6 WHEN 2 THEN 4 WHEN 3 THEN 2 WHEN 4 THEN 1 WHEN 5 THEN -4 WHEN 6 THEN -11 ELSE 0 END AS vl_score_08_points,
#>       CASE vl_hist_04_idx WHEN 1 THEN 19 WHEN 2 THEN 10 WHEN 3 THEN -3 ELSE 0 END AS vl_hist_04_points,
#>       CASE ds_channel_idx WHEN 1 THEN 8 WHEN 2 THEN 4 WHEN 3 THEN -5 ELSE 0 END AS ds_channel_points
#>   FROM woe_scr
#> ) pts;
```

That the two paths agree number for number, including a value sitting
exactly on a manual cut point, is verified by the package tests, which
run the generated SQL in DuckDB and compare it with
[`scr_apply()`](https://evandeilton.github.io/scorecraft/reference/scr_apply.md)
on the same rows. This vignette does not need a database to run.

## Governance

A reviewer can reconstruct every manual decision from the deliverables.
The ledger is append-only, with one row per `accept`, `discard`,
`supersede`, `restore` (a `reset = TRUE` proposal that takes a variable
back to its optimal bins), `override`, `force`, `drop` and `keep`, and
it travels from the lab into the result, the scorecard and the workbooks
written by
[`scr_export()`](https://evandeilton.github.io/scorecraft/reference/scr_export.md).
Four conditions block a proposal: an empty bin, a degenerate bin without
smoothing, a bin below the hard minimum share and a manual IV above the
leakage ceiling. Accepting a blocked proposal, forcing a variable failed
for `IV_SUSPICIOUS` and forcing a derived `__sp` flag under
`allow_derived_final = FALSE` each need `override = TRUE`, which adds
its own ledger row.
