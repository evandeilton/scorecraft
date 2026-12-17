# Score gains per frozen band

How the score behaves in each band: count, event rate, the event and
non-event distributions, KS, lift, cumulative capture, odds and the
score interval of the band, which is what lets a cut-off be read
straight from the table. The bands are the deciles of the score on
**train**, applied frozen to the other samples.

## Usage

``` r
scr_score_gains(x, sample = NULL)
```

## Arguments

- x:

  An object from
  [`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md).

- sample:

  `NULL` (all), `"train"` or `"holdout"`.

## Value

A `data.table` with one row per sample and band, the band richest in
events first (the riskiest under `objective = "risk"`): `sample`, `id`,
`band`, `n`, `pct`, `events`, `non_events`, `event_rate`, `pct_event`
and `pct_nonevent` (the band's share of all events and of all
non-events), `woe`, `min_score`, `mean_score`, `max_score`, `cum_pct`,
`cum_event_pct`, `cum_nonevent_pct`, `ks`, `lift`, `cum_lift`, `odds`
and `log_odds`.

## Details

`woe` is `log(pct_event / pct_nonevent)`, event-oriented like the WOE of
the variables (positive when the band event rate is above the overall
rate) and equal to `log_odds` in
[`scr_strategy()`](https://evandeilton.github.io/scorecraft/reference/scr_strategy.md)
for the same sample and bands; when a band has no events or no
non-events, 0.5 is added to the counts of every band for `woe` only.
`odds` follows the odds orientation of the scale: non-events per event
under `higher_is_safer`, events per non-event under `higher_is_riskier`,
with 0.5 added to each count. `log_odds` therefore rises with the score
under both directions, and its slope against `mean_score` can be read
against `log(2) / pdo`.

## See also

Other accessors:
[`scr_funnel()`](https://evandeilton.github.io/scorecraft/reference/scr_funnel.md),
[`scr_gains()`](https://evandeilton.github.io/scorecraft/reference/scr_gains.md),
[`scr_leakage()`](https://evandeilton.github.io/scorecraft/reference/scr_leakage.md),
[`scr_result`](https://evandeilton.github.io/scorecraft/reference/scr_result.md),
[`scr_score_metrics()`](https://evandeilton.github.io/scorecraft/reference/scr_score_metrics.md),
[`scr_selected()`](https://evandeilton.github.io/scorecraft/reference/scr_selected.md)

## Examples

``` r
cfg <- scr_config(verbose = FALSE, nthread = 1, use_ranger = FALSE,
                  xgb_rounds = 60, n_boot = 20)
res <- scr_select(scr_demo, "default", config = cfg, drop = "id",
                  date_col = "ref_date")
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met; control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff): vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp, vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
sc <- scr_scorecard(res)
scr_score_gains(sc, "holdout")[, .(band, n, event_rate, min_score, max_score, ks)]
#>           band     n event_rate min_score max_score         ks
#>         <char> <int>      <num>     <num>     <num>      <num>
#>  1: [-Inf,505]   147 0.40136054  437.0127  504.7228 0.21712327
#>  2:  (505,521]   128 0.28906250  504.7679  521.2649 0.32336589
#>  3:  (521,534]   119 0.15126050  521.3224  533.6770 0.32765823
#>  4:  (534,545]   169 0.18934911  533.7693  545.0278 0.37084090
#>  5:  (545,555]   143 0.11888112  545.1364  555.1966 0.34932158
#>  6:  (555,566]   137 0.11678832  555.2721  565.8833 0.32705327
#>  7:  (566,577]   141 0.07092199  566.1192  576.6786 0.26687408
#>  8:  (577,588]   135 0.04444444  577.0280  588.2823 0.18866131
#>  9:  (588,605]   136 0.02941176  588.5187  605.4011 0.09809005
#> 10: (605, Inf]   145 0.02758621  605.6319  667.3789 0.00000000
scr_score_metrics(sc)
#> Index: <sample>
#>     sample       direction     n events       auc    auc_lo    auc_hi        ks
#>     <char>          <char> <int>  <int>     <num>     <num>     <num>     <num>
#> 1:   train higher_is_safer  2800    399 0.8175823 0.7989855 0.8306014 0.4958387
#> 2: holdout higher_is_safer  1400    203 0.7510278 0.7154129 0.7866212 0.3853023
#>        ks_lo     ks_hi      gini   gini_lo   gini_hi n_boot level
#>        <num>     <num>     <num>     <num>     <num>  <int> <num>
#> 1: 0.4620737 0.5179954 0.6351645 0.5979710 0.6612029     20  0.95
#> 2: 0.3490710 0.4740198 0.5020556 0.4308258 0.5732424     20  0.95
```
