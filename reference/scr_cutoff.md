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
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met; control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff): vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp, vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
sc <- scr_scorecard(res)
ct <- scr_cutoff(sc, n_cuts = 10)
ct
#> <scr_cutoff> target "default" | 10 cuts frozen on train | safe side: high score
#>        cut     %safe    ev.safe   ev.risky   ev.avoid       KS
#>      505.6     90.8%     12.27%     36.43%      23.2%    0.163
#>      520.2     83.6%     10.76%     33.62%      37.9%    0.252
#>      531.1     72.1%      9.12%     28.39%      54.7%    0.313
#>      539.2     65.0%      8.24%     26.12%      63.1%    0.328
#>      547.4     55.7%      7.18%     23.71%      72.4%    0.329
#>      556.4     43.9%      5.20%     21.78%      84.2%    0.329
#>      564.3     35.8%      4.39%     20.13%      89.2%    0.292
#>      573.8     26.6%      2.95%     18.70%      94.6%    0.248
#>      582.3     19.1%      2.61%     17.31%      96.6%    0.184
#>      597.1     11.1%      3.21%     15.92%      97.5%    0.102
st <- scr_strategy(sc, revenue_good = 1080, loss_bad = 4500)
st
#> <scr_strategy> target "default" | objective risk | rule breakeven | sample holdout
#>   break-even event rate: 19.35% (revenue 1080, loss 4500)
#>   band                       vol%    event log_odds decision     EP/acct       profit
#>   (595, Inf]                12.3%    2.91%   -1.734 approve       917.79       157860
#>   (580,595]                  8.7%    3.28%   -1.610 approve       897.05       109440
#>   (571,580]                  8.3%    5.17%   -1.134 approve       791.38        91800
#>   (561,571]                  9.4%    6.87%   -0.832 approve       696.64        91260
#>   (552,561]                 11.6%   12.96%   -0.130 approve       356.67        57780
#>   (543,552]                 11.0%   16.23%    0.133 approve       174.16        26820
#>   (533,543]                  9.0%   15.08%    0.046 approve       238.57        30060
#>   (522,533]                 11.5%   19.25%    0.341 approve         5.59          900
#>   (507,522]                  8.5%   29.41%    0.899 decline      -561.18       -66780
#>   [-Inf,507]                 9.8%   35.04%    1.157 decline      -875.04      -119880
#>   event and non-event distributions cross at score 551.6 (KS 0.328)
rj <- scr_reject(sc)
rj
#> <scr_reject> target "default" | multipliers 2x, 4x, 8x
#>   The scorecard describes the population WITH an observed outcome. No extrapolation to rejects was made; the sensitivity band shows the effect of declared assumptions, not an inferred number.
#>   observed event rate: 14.50%
#>   implied rate if the population without outcome is 2x worse: 14.50%
#>   implied rate if the population without outcome is 4x worse: 14.50%
#>   implied rate if the population without outcome is 8x worse: 14.50%
#>   bands with weak coverage: (595, Inf] (few_events), (580,595] (few_events), (571,580] (few_events), (561,571] (few_events), (552,561] (few_events), (543,552] (few_events), (533,543] (few_events)
```
