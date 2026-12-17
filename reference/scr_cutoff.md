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
#>      502.8     90.6%     11.75%     40.91%      26.6%    0.201
#>      518.8     82.4%      9.62%     37.40%      45.3%    0.325
#>      530.4     74.3%      8.94%     30.56%      54.2%    0.333
#>      541.5     63.9%      7.15%     27.52%      68.5%    0.379
#>      550.4     54.8%      6.13%     24.64%      76.8%    0.370
#>      560.1     44.2%      4.68%     22.28%      85.7%    0.350
#>      569.5     36.4%      3.93%     20.54%      90.1%    0.310
#>      579.8     27.1%      3.16%     18.73%      94.1%    0.248
#>      590.6     18.4%      2.71%     17.16%      96.6%    0.175
#>      607.5      9.7%      2.94%     15.74%      98.0%    0.091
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
rj <- scr_reject(sc)
rj
#> <scr_reject> target "default" | multipliers 2x, 4x, 8x
#>   The scorecard describes the population WITH an observed outcome. No extrapolation to rejects was made; the sensitivity band shows the effect of declared assumptions, not an inferred number.
#>   observed event rate: 14.50%
#>   implied rate if the population without outcome is 2x worse: 14.50%
#>   implied rate if the population without outcome is 4x worse: 14.50%
#>   implied rate if the population without outcome is 8x worse: 14.50%
#>   bands with weak coverage: (605, Inf] (few_events), (588,605] (few_events), (577,588] (few_events), (566,577] (few_events), (555,566] (few_events), (545,555] (few_events), (521,534] (few_events)
```
