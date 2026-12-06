## R CMD check results

0 errors | 0 warnings | 0 notes

* This update changes one test only. The test of `scr_cutoff()` compared the
  hold-out KS with a 10-point grid of cuts under a fixed tolerance, which
  fails with the bins fitted by 'OptimalBinningWoE' 1.15.0 (in submission).
  The test now uses a fine grid and passes with 'OptimalBinningWoE' 1.14.1
  and 1.15.0.

## Test environments

* Local: Ubuntu 26.04, R 4.6.1
* GitHub Actions: macOS, Windows and Ubuntu (R-devel, release, oldrel)
