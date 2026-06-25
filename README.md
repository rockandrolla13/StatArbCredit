# StatArbCredit

Research notes and an implementation architecture for **statistical arbitrage on credit
spread curves** — liquidity, cointegration, dynamic equilibria, mean reversion, structural
fair value, momentum, market impact, and execution.

The work turns a survival-curve and par-adjusted-spread framework into a research-and-trading
architecture for credit relative value. The central principle: **a curve residual is not
automatically alpha.** A residual can be temporary mispricing, a persistent issue-specific
liquidity premium, a structural bond feature, a stale mark, or genuine issuer deterioration —
and the strategy must separate these before assigning a convergence forecast.

## Contents

All documents live in [`Docs/`](Docs/) as Markdown (and LaTeX sources where applicable):

| Document | Topic |
|---|---|
| `credit_spread_stat_arb_liquidity_cointegration_mean_reversion_v0_3` | Main framework: residual decomposition, cointegration, mean-reversion estimation, strategy designs, backtest discipline, and critical reviews of adjacent literature |
| `credit_spread_stat_arb_architecture_bridge_v0_1` | Bridge from framework to implementation architecture |
| `credit_spread_dynamic_equilibrium_fls_kalman_v0_1` | Dynamic equilibrium via flexible least squares / Kalman filtering |
| `credit_rv_spread_reversion_spec_basic` | Spread-reversion signal specification |
| `credit_rv_basket_vs_etf_spec_v0_1` | Basket-vs-ETF relative value specification |
| `credit_rv_sparse_basket_vs_etf_methodology` | Sparse-basket-vs-ETF methodology |

## Modeling layers

1. **Valuation** — survival curves, par-adjusted spread, RPV01 (consumed as input).
2. **Equilibrium** — cointegration / stationary-residual modeling.
3. **Dynamics** — AR / OU / state-space convergence estimation at the intended horizon.
4. **Portfolio** — RPV01-weighted, cost-aware sizing and neutralization.
5. **Execution** — size-, side-, and state-dependent market impact and scheduling.

## v1 prototype architecture (lightweight magnitude test)

A first implementation isolates the question *"does the within-issuer curve-residual
convergence effect exist out-of-sample, and at what magnitude?"* — modeled, not full
backtested. Build starts at the residual (PAR curve data is an input):

- **Decomposition** — residual → minus liquidity premium `f(L)` → minus issuer-common
  component → transitory state `z`.
- **Dynamics** — pooled (sector × rating) Ornstein–Uhlenbeck, plain and
  measurement-error-corrected (latent) variants, giving `q(h) = 1 - e^{-κh}`.
- **Validation** — whole-issuer (cross-sectional) holdout; estimation is cross-fitted to
  avoid leakage; the model emits a per-bond signal panel consumed by an external evaluation
  suite for ranking, metrics, and stratification.

## Reference framework

Richard J. Martin, *The Credit Spread Curve I: Fundamental Concepts, Fitting, Par-Adjusted
Spread, and Expected Return*, April 2024.

## Status

Research and architecture stage. No production code in this repository yet.
