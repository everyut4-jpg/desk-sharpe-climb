# Sharpe Climb: cost-aware experiment

[![make.fun bounty](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![Live rank](https://make.fun/badge/desk-sharpe-climb-20261224/everyut4-jpg/desk-sharpe-climb/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![Live reward](https://make.fun/badge/desk-sharpe-climb-20261224/everyut4-jpg/desk-sharpe-climb/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)

This repository contains an experimental candidate based on [makedotfun/sharpe-climb](https://github.com/makedotfun/sharpe-climb) at commit `f83ba547fbf010c83d6a652a8b9ab4e321239422`. Its strategy is for simulated markets, not a live trading system. The upstream MIT license is preserved in `LICENSE.upstream`; the repository's original license is in `LICENSE`.

The candidate adjusts the cost horizon and gross-exposure incentive in `strategy/joint-book.js`. On the upstream public samples it did **not** meet the paired acceptance test; it has not been submitted to the desk. See [RESULTS.md](RESULTS.md) and [backtest.json](backtest.json) for the measured results and limitations. The public samples were used while developing the candidate and are not an independent evaluation.

To reproduce the comparison, obtain the upstream repository at the commit above, copy this repository's `strategy/` into a separate copy of that checkout, and from that candidate checkout run `node tools/backtest.mjs --head <path-to-upstream-checkout>/strategy --json`. The upstream checkout supplies the sample data and backtester. Node.js 22.18 or later is required.
