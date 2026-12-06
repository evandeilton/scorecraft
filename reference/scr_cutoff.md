# Stage 6: cut-off sweep with frozen cuts

For each candidate cut, what happens in each sample: the fraction of the
population on the safe side (approval), the event rate on both sides,
the events avoided (share of events falling on the risky side), the
non-events lost and the KS at the cut. The candidate cuts are quantiles
of the score **on train**, applied frozen to the hold-out: both samples
answer on the same numbers, and the comparison between them measures the
stability of the decision, not a sample difference.

## Usage

``` r
scr_cutoff(x, n_cuts = NULL, cuts = NULL)
```

## Arguments

- x:

  An object from
  [`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md).

- n_cuts:

  Number of candidate cuts. `NULL` uses `config$cutoff_n`.

- cuts:

  Explicit vector of cuts; overrides `n_cuts`.

## Value

An `scr_cutoff` object with `table` (one row per sample and cut) and
`direction`.

## Details

The "safe side" is the high-score side under `higher_is_safer` (credit)
and the low-score side under `higher_is_riskier` (fraud, propensity).

## See also

Other stages:
[`scr_align()`](https://evandeilton.github.io/scorecraft/reference/scr_align.md),
[`scr_bin()`](https://evandeilton.github.io/scorecraft/reference/scr_bin.md),
[`scr_model()`](https://evandeilton.github.io/scorecraft/reference/scr_model.md),
[`scr_reject()`](https://evandeilton.github.io/scorecraft/reference/scr_reject.md),
[`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md),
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
sc <- scr_scorecard(res)
ct <- scr_cutoff(sc, n_cuts = 10)
ct
#> <scr_cutoff> target "default" | 10 cuts frozen on train | safe side: high score
#>        cut     %safe    ev.safe   ev.risky   ev.avoid       KS
#>      505.9     90.9%     12.26%     36.72%      23.2%    0.164
#>      520.5     83.6%     10.85%     33.04%      37.4%    0.246
#>      531.2     72.1%      9.11%     28.46%      54.7%    0.314
#>      539.2     65.1%      8.23%     26.18%      63.1%    0.329
#>      547.4     55.6%      7.19%     23.67%      72.4%    0.328
#>      556.1     43.9%      5.21%     21.76%      84.2%    0.329
#>      564.0     35.9%      4.38%     20.16%      89.2%    0.293
#>      573.5     27.0%      3.17%     18.69%      94.1%    0.247
#>      582.4     19.0%      2.63%     17.28%      96.6%    0.182
#>      597.0     11.2%      3.18%     15.93%      97.5%    0.102
st <- scr_strategy(sc, revenue_good = 1080, loss_bad = 4500)
st
#> <scr_strategy> target "default" | objective risk | rule breakeven | sample holdout
#>   break-even event rate: 19.35% (revenue 1080, loss 4500)
#>   band                       vol%    event log_odds decision     EP/acct       profit
#>   (595, Inf]                12.0%    2.98%   -1.710 approve       913.93       153540
#>   (580,595]                  8.6%    2.48%   -1.898 approve       941.65       113940
#>   (571,580]                  8.9%    5.65%   -1.042 approve       765.00        94860
#>   (561,571]                  9.1%    7.09%   -0.799 approve       684.57        86940
#>   (551,561]                 11.6%   12.96%   -0.130 approve       356.67        57780
#>   (543,551]                 11.1%   15.38%    0.070 approve       221.54        34560
#>   (533,543]                  9.0%   15.87%    0.107 approve       194.29        24480
#>   (522,533]                 11.7%   18.90%    0.318 approve        25.24         4140
#>   (508,522]                  8.1%   29.82%    0.919 decline      -584.21       -66600
#>   [-Inf,508]                 9.9%   35.51%    1.178 decline      -901.30      -124380
#>   event and non-event distributions cross at score 551.5 (KS 0.327)
rj <- scr_reject(sc)
rj
#> <scr_reject> target "default" | multipliers 2x, 4x, 8x
#>   The scorecard describes the population WITH an observed outcome. No extrapolation to rejects was made; the sensitivity band shows the effect of declared assumptions, not an inferred number.
#>   observed event rate: 14.50%
#>   implied rate if the population without outcome is 2x worse: 14.50%
#>   implied rate if the population without outcome is 4x worse: 14.50%
#>   implied rate if the population without outcome is 8x worse: 14.50%
#>   bands with weak coverage: (595, Inf] (few_events), (580,595] (few_events), (571,580] (few_events), (561,571] (few_events), (551,561] (few_events), (543,551] (few_events), (533,543] (few_events)
```
