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
sc <- scr_scorecard(res)
scr_score_gains(sc, "holdout")[, .(band, n, event_rate, min_score, max_score, ks)]
#>           band     n event_rate min_score max_score        ks
#>         <char> <int>      <num>     <num>     <num>     <num>
#>  1: [-Inf,508]   138 0.35507246  450.6587  507.5854 0.1670268
#>  2:  (508,522]   114 0.29824561  507.8227  522.0068 0.2676807
#>  3:  (522,533]   164 0.18902439  522.4128  533.3957 0.3092789
#>  4:  (533,543]   126 0.15873016  533.6035  542.2277 0.3192464
#>  5:  (543,551]   156 0.15384615  542.5738  551.4547 0.3271973
#>  6:  (551,561]   162 0.12962963  551.4820  560.6716 0.3128511
#>  7:  (561,571]   127 0.07086614  560.7063  570.6902 0.2586063
#>  8:  (571,580]   124 0.05645161  570.8002  580.1924 0.1953447
#>  9:  (580,595]   121 0.02479339  580.4102  594.8862 0.1115432
#> 10: (595, Inf]   168 0.02976190  595.0701  663.5915 0.0000000
scr_score_metrics(sc)
#> Index: <sample>
#>     sample       direction     n events       auc    auc_lo    auc_hi        ks
#>     <char>          <char> <int>  <int>     <num>     <num>     <num>     <num>
#> 1:   train higher_is_safer  2800    399 0.7935697 0.7805241 0.8151222 0.4456476
#> 2: holdout higher_is_safer  1400    203 0.7320065 0.6986775 0.7704350 0.3553136
#>        ks_lo     ks_hi      gini   gini_lo   gini_hi n_boot level
#>        <num>     <num>     <num>     <num>     <num>  <int> <num>
#> 1: 0.4302473 0.4953561 0.5871394 0.5610483 0.6302445     20  0.95
#> 2: 0.3340766 0.4408658 0.4640131 0.3973550 0.5408700     20  0.95
```
