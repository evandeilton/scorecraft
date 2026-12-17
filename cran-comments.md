## Resubmission

Version 0.3.4 (submitted 2026-12-17) was archived by the incoming pre-tests for
one NOTE on r-devel-windows-x86_64: "Overall checktime 13 min > 10 min". The
slowest test files are now skipped on CRAN with `skip_on_cran()`; they still run
in GitHub Actions.

## R CMD check results

0 errors | 0 warnings | 0 notes

* This update changes tests only. Some expectations of version 0.3.3 depend on
  the cut points and other output of 'OptimalBinningWoE' and fail with its
  version 1.16.1 (in submission). They now check properties that hold for any
  bins, and two tests tied to the engine's output are skipped. The tests pass
  with 'OptimalBinningWoE' 1.15.0 and 1.16.1.

## Test environments

* Local: Ubuntu 26.04, R 4.6.1
* GitHub Actions: macOS, Windows and Ubuntu (R-devel, release, oldrel)
