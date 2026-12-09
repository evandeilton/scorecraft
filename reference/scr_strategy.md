# Stage 6: strategy table per band, with marginal expected profit

Score bands (by default the deciles frozen on train) with volume, event
rate, the event and non-event distributions, decision and the expected
result per account. The good case is the non-event under
`objective = "risk"` (credit, fraud) and the event under `"propensity"`;
the bad case is the other one. With \\p\\ the rate of the bad case in
the band (the event rate under risk, one minus it under propensity):
\$\$EP = (1 - p)\\\mathrm{revenue\\good} - p\\\mathrm{loss\\bad},\$\$
which makes visible the band that is profitable **at the margin** even
with a high rate of the bad case. `EP = 0` at the break-even rate of the
bad case, `revenue_good / (revenue_good + loss_bad)`. The object stores
it as an event rate (`breakeven`): the same value under risk, and
`loss_bad / (revenue_good + loss_bad)` under propensity, where a band is
targeted at or above it.

## Usage

``` r
scr_strategy(
  x,
  breaks = NULL,
  decisions = NULL,
  revenue_good = 1,
  loss_bad = 1,
  sample = "holdout",
  rule = c("breakeven", "crossing")
)
```

## Arguments

- x:

  An object from
  [`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md).

- breaks:

  Band cut points. `NULL` uses the deciles frozen on train.

- decisions:

  Vector of decisions, one per band (from the first row of the table to
  the last). `NULL` derives them from `rule`; when given, it overrides
  `rule`.

- revenue_good:

  Expected revenue per account of the good case (the non-event under
  risk, the event under propensity; default `1`).

- loss_bad:

  Expected loss per account of the bad case (default `1`; with both
  defaults the break-even is 50%). `revenue_good` and `loss_bad` cannot
  both be 0.

- sample:

  `"holdout"` (default) or `"train"`.

- rule:

  `"breakeven"` (default) or `"crossing"`; see the section Decision
  rules.

## Value

An `scr_strategy` object with

- `table`:

  One row per band: `id`, `band`, `min_score`, `max_score`, `n`, `pct`,
  `events`, `event_rate`, `pct_event`, `pct_nonevent`, `odds_event`,
  `log_odds`, `decision`, `ep_per_account`, `band_profit`, `cum_pct`,
  `cum_event_rate` and `cum_profit`.

- `breakeven`:

  The break-even event rate.

- `crossing`:

  A list: `cut`, the score where the upper side of the crossing starts
  (`score >= cut`, the convention of
  [`scr_cutoff()`](https://evandeilton.github.io/scorecraft/reference/scr_cutoff.md)),
  frozen on the training scores like the bands: midway between the
  largest training score at or below the band edge of the crossing and
  the smallest training score above it. `score >= cut` then reproduces
  the split of the bands on train and on any score seen in training; a
  score of another sample strictly between those two training scores can
  fall on the other side. When `breaks` is a number of intervals (whose
  edges come from `sample`), or no training score lies on one side of
  the edge, the cut is the midpoint between the bands on `sample`; `ks`,
  the distance \\D_k\\ at it; `after_band`, the last band on the good
  side; `single_crossing`, whether `log_odds` changes sign exactly once
  along the table. All `NA` when undefined.

- `objective`, `rule`:

  The objective of the scorecard and the rule used.

- `revenue_good`, `loss_bad`, `sample`, `direction`, `target`:

  The parameters and the scorecard's direction and target.

## Details

The table runs from the band richest in the good case to the poorest:
the safest band first under risk, the most likely first under
propensity.

## Event and non-event distributions

With \\e_k\\ events and \\m_k\\ non-events in band \\k\\, and \\E\\ and
\\M\\ their totals over the sample: \$\$\mathrm{pct\\event}\_k = e_k /
E, \qquad \mathrm{pct\\nonevent}\_k = m_k / M,\$\$
\$\$\mathrm{odds\\event}\_k = \mathrm{pct\\event}\_k /
\mathrm{pct\\nonevent}\_k, \qquad \mathrm{log\\odds}\_k = \ln
\mathrm{odds\\event}\_k.\$\$ `log_odds` is the WOE of the band,
event-oriented like the WOE of the variables: `log_odds > 0` if and only
if the band event rate is above the overall event rate, that is, the
lift of the band is above 1 (exact when every band has both classes;
under the smoothing below, a band at the overall rate can fall on either
side). When a band has no events or no non-events, 0.5 is added to the
counts of every band for `odds_event` and `log_odds`; the shares stay
exact. With a single class in the sample, the shares of the missing
class and every ratio are `NA`. This `log_odds` is the `woe` column of
[`scr_score_gains()`](https://evandeilton.github.io/scorecraft/reference/scr_score_gains.md),
not its `log_odds`, which is the log of the band odds in the orientation
of the scale.

## Decision rules

`rule = "breakeven"` (default) gives the good label (`"approve"` under
risk, `"target"` under propensity) to a band whose rate of the bad case
is at or below break-even, `"review"` to one up to 25% above it, and the
bad label (`"decline"` or `"skip"`) to the rest.

`rule = "crossing"` cuts where the event and non-event distributions are
furthest apart. With \$\$D_k = \left\|\sum\_{j \le k}
\mathrm{pct\\event}\_j - \sum\_{j \le k}
\mathrm{pct\\nonevent}\_j\right\|\$\$ over the first \\k\\ rows of the
table, the first maximum of \\D_k\\ over the boundaries between rows is
the KS of the table; the rows up to it get the good label and the rest
the bad label, with no review band. When `log_odds` is monotone along
the table this is where it changes sign, the band event rate crossing
the overall rate; when it is not, the cut still gives a contiguous set
of bands. The boundary is always computed and stored in `crossing`. It
is undefined with fewer than two bands or a single class in the sample,
and `rule = "crossing"` is then an error. Scores outside `breaks` form a
last row with a missing `band`, which gets no decision (`NA`) under the
crossing rule; the shares, and hence `ks`, stay relative to the whole
sample, that row included.

`decisions`, when given, overrides either rule.

## See also

Other stages:
[`scr_align()`](https://evandeilton.github.io/scorecraft/reference/scr_align.md),
[`scr_bin()`](https://evandeilton.github.io/scorecraft/reference/scr_bin.md),
[`scr_cutoff()`](https://evandeilton.github.io/scorecraft/reference/scr_cutoff.md),
[`scr_model()`](https://evandeilton.github.io/scorecraft/reference/scr_model.md),
[`scr_reject()`](https://evandeilton.github.io/scorecraft/reference/scr_reject.md),
[`scr_scorecard()`](https://evandeilton.github.io/scorecraft/reference/scr_scorecard.md),
[`scr_select()`](https://evandeilton.github.io/scorecraft/reference/scr_select.md),
[`scr_split()`](https://evandeilton.github.io/scorecraft/reference/scr_split.md),
[`scr_triage()`](https://evandeilton.github.io/scorecraft/reference/scr_triage.md)

## Examples

``` r
cfg <- scr_config(verbose = FALSE, nthread = 1, use_ranger = FALSE,
                  xgb_rounds = 60, n_boot = 20)
res <- scr_select(scr_demo, "default", config = cfg, drop = "id",
                  date_col = "ref_date")
#> Warning: 7 feature(s) do not meet the binning constraints (see summary columns min_bin_pct, n_bins_below_cutoff, monotonic, constraints_met; control.obwoe(enforce_constraints = TRUE) merges bins below bin_cutoff): vl_hist_01__sp, vl_hist_02__sp, vl_hist_03__sp, vl_hist_04__sp, vl_partial_01__sp, vl_partial_02__sp, vl_hist_05__sp.
sc <- scr_scorecard(res)
scr_strategy(sc, revenue_good = 1080, loss_bad = 4500)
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
# approve down to where the event and non-event distributions cross
st <- scr_strategy(sc, rule = "crossing")
st$crossing
#> $cut
#> [1] 551.5785
#> 
#> $ks
#> [1] 0.3280327
#> 
#> $after_band
#> [1] "(552,561]"
#> 
#> $single_crossing
#> [1] TRUE
#> 
st$table[, .(band, event_rate, log_odds, decision)]
#>           band event_rate    log_odds decision
#>         <char>      <num>       <num>   <char>
#>  1: (595, Inf] 0.02906977 -1.73418817  approve
#>  2:  (580,595] 0.03278689 -1.61002254  approve
#>  3:  (571,580] 0.05172414 -1.13435317  approve
#>  4:  (561,571] 0.06870229 -0.83242874  approve
#>  5:  (552,561] 0.12962963 -0.12986973  approve
#>  6:  (543,552] 0.16233766  0.13343115  decline
#>  7:  (533,543] 0.15079365  0.04597787  decline
#>  8:  (522,533] 0.19254658  0.34082048  decline
#>  9:  (507,522] 0.29411765  0.89889899  decline
#> 10: [-Inf,507] 0.35036496  1.15693237  decline
```
