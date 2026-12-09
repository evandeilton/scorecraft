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
#>           band     n event_rate min_score max_score        ks
#>         <char> <int>      <num>     <num>     <num>     <num>
#>  1: [-Inf,507]   137 0.35036496  449.7502  507.2239 0.1621007
#>  2:  (507,522]   119 0.29411765  507.4651  522.1398 0.2643390
#>  3:  (522,533]   161 0.19254658  522.4387  533.4276 0.3084435
#>  4:  (533,543]   126 0.15079365  533.6644  542.5301 0.3126494
#>  5:  (543,552]   154 0.16233766  542.5402  551.5515 0.3280327
#>  6:  (552,561]   162 0.12962963  551.6006  560.4056 0.3136865
#>  7:  (561,571]   131 0.06870229  560.8635  570.9670 0.2561000
#>  8:  (571,580]   116 0.05172414  571.1211  580.1179 0.1937603
#>  9:  (580,595]   122 0.03278689  580.2739  594.7186 0.1148849
#> 10: (595, Inf]   172 0.02906977  594.9200  659.7167 0.0000000
scr_score_metrics(sc)
#> Index: <sample>
#>     sample       direction     n events       auc    auc_lo    auc_hi        ks
#>     <char>          <char> <int>  <int>     <num>     <num>     <num>     <num>
#> 1:   train higher_is_safer  2800    399 0.7934946 0.7804642 0.8149768 0.4497395
#> 2: holdout higher_is_safer  1400    203 0.7322699 0.6984546 0.7706939 0.3554864
#>        ks_lo     ks_hi      gini   gini_lo   gini_hi n_boot level
#>        <num>     <num>     <num>     <num>     <num>  <int> <num>
#> 1: 0.4304692 0.4985434 0.5869891 0.5609285 0.6299536     20  0.95
#> 2: 0.3326772 0.4394326 0.4645398 0.3969091 0.5413877     20  0.95
```
