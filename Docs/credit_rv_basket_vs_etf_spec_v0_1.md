# Spec — Sparse Bond Basket vs HY ETF: Executability Kill Test

**Version** 0.1 · **Scope** one falsification test, static implementation
**Companion to** the spread-reversion tracking spec (v0.2). Same valuation engine; different question.

## 0. Objective and decision

One narrow, falsifiable question:

> Among bonds plausibly **executable** at the signal date, do large positive par-adjusted curve residuals predict **positive realised 5/10/20-business-day package returns** after a HY-ETF credit hedge, a rates hedge, and realistic costs?

This resolves the **squeeze**: is there any overlap between *meaningful residual cheapness* and *actual tradability*, or do large residuals live only in illiquid bonds (gone after cost) while liquid bonds carry residuals too small to matter? Real data only — **no synthetic generator**. Static and transparent: **no** Kalman, cointegration, OU half-lives, assumed convergence fraction `q(h)`, generic expected-loss term, or callable-bond models. Those are evaluated only if this minimal static residual survives executable cost.

Relationship to the reversion spec: that one tracks whether a package *spread* mean-reverts in bp; this one tests whether residual cheapness survives as a *net return* against a tradable hedge. Both share the par-adjusted valuation engine, the point-in-time discipline, and the squeeze/breadth concerns. Note the deliberate scope difference: **this test does compute returns, costs, and capacity, and does hedge rates with DV01** — that is intended.

---

## 1. Software stack (open-source)

| Capability | Package | License | Notes |
|---|---|---|---|
| Delta tables (Databricks) | `pyspark` (+ Delta runtime) | Apache-2 | `--input-mode delta-table` |
| Delta path / Parquet / CSV | `deltalake` (delta-rs) or `polars`; `pandas`+`pyarrow` | Apache / MIT / BSD | `delta-path`, `parquet`, `csv` |
| Panel / numerics | `pandas`, `numpy` | BSD | calendar reindex, forward returns |
| Bootstrap CIs / inference | `arch.bootstrap` | NCSA | `StationaryBootstrap`, `optimal_block_length` |
| Multiple-testing (surface cells) | `statsmodels.stats.multitest` | BSD-3 | `multipletests(method='fdr_bh')` |
| Effective rank / PCA | `numpy.linalg.eigh`, `sklearn.decomposition.PCA` | BSD-3 | breadth diagnostic |
| Plots | `matplotlib` | PSF/BSD | headline PNGs |

No commercial dependencies. Deflated-Sharpe / PBO are **not** required here (the test reports event-study and approximate non-overlapping statistics, not a production Sharpe).

---

## 2. Data contract (point-in-time)

### 2.1 Bond daily — one row per `(date, bond_id)`
`date, bond_id, issuer_id, sector, rating_bucket, pa_spread_bp, fair_spread_bp, cs01_per_dollar, dv01_per_dollar, total_return_1d, bid_ask_pct, daily_vol, adv_20d_usd, quote_age_days, issue_size_usd, maturity_years, callable_flag, distress_flag`

Conventions: `cs01_per_dollar`, `dv01_per_dollar` are **positive** value changes per $1 of market value for 1bp spread tightening / 1bp rate decline. `total_return_1d` is close(t−1)→close(t), decimal. `bid_ask_pct` = full width / mid (`0.002` = 20bp of price).

### 2.2 Market daily — one row per `date`, ETF columns prefixed by `--etf-prefix` (e.g. `hyg_*`)
`{etf}_total_return_1d` (incl. distributions), `{etf}_cs01_per_dollar`, `{etf}_dv01_per_dollar`, `{etf}_bid_ask_pct`, `{etf}_borrow_bps` (annualised), `rate_total_return_1d`, `rate_dv01_per_dollar`, `rate_bid_ask_pct`.

### 2.3 Requirements
R2.1 All ratings, sector, call, distress flags **point-in-time**. Retain bonds that later default, downgrade, or leave the universe (no survivorship filter).
R2.2 ETF choice (HYG vs JNK) must be **pre-specified**, or selected on an earlier training period and frozen. No retrospective selection of the better full-sample ETF without a separate holdout.
R2.3 **Hedge-segment match.** The bond universe's `rating_bucket` must match the ETF's credit segment (HYG/JNK are high yield). Mixing IG bonds with a HY ETF leaves an IG/HY basis the CS01 hedge does not remove; if the universe spans segments, partition by segment or flag the basis as uncontrolled.

---

## 3. Timing convention

T1. Signal observed at **close of `t`**. With `--execution-lag-days L` (default 1), entry at **close of `t+L`**. Horizon `h` compounds `total_return_1d` from `t+L+1` through `t+L+h` (position held close `t+L` → close `t+L+h`).
T2. Use the **actual market-table dates** as the trading calendar (weekends/holidays not assumed). Reindex every bond to this calendar **before** computing forward returns and shifted execution fields.
T3. A forward return is **missing** if any required daily return in the holding window is missing. This prevents a thinly observed bond from being treated as if its next print were exactly one business day later. No forward-fill of returns.
T4. Eligibility and ranking use information at `t`; entry exposures/costs use values at the realised execution date; exit bid/offer and impact inputs use values at the realised exit date.

---

## 4. Eligibility funnel

E1. A row is eligible iff all configured rules pass. Defaults: non-callable; not distressed; `issue_size_usd ≥ 300e6`; `adv_20d_usd ≥ 1.5e6`; `quote_age_days ≤ 1`; `bid_ask_pct ≤ 0.0060`; `2 ≤ maturity_years ≤ 10`; spread/risk/return data present.
E2. Emit `eligibility_funnel.csv`: rows, bonds, issuers surviving **each** rule in order. **Filters are not relaxed before the funnel is inspected** — a near-empty liquid universe is itself a result.

---

## 5. Signal

S1. Residual `e_{i,t} = pa_spread_bp − fair_spread_bp` (bp). Positive = cheap.
S2. **Sparse-issuer fair value.** `fair_spread_bp` should come from a pooled sector/rating curve with a parsimonious issuer adjustment, **not** an under-identified 4-parameter issuer curve on 2–3 remaining bonds.
S3. No assumption that `e` is stationary or that a fixed fraction closes. The test asks only whether `e` predicts a realised hedge-adjusted package return.

---

## 6. Edge-tradability surface (the squeeze test)

The first empirical object. Treat every eligible bond as a one-bond package (§7.1) and estimate
`E[ R^net_{i,t:t+h} | residual quantile, liquidity quantile ]`.

X1. Quantiles computed **cross-sectionally each date**. Highest residual quantile = cheapest; liquidity quantile 1 = tightest `bid_ask_pct`.
X2. Report `corr(|e|, bid_ask_pct)` and the full surface (`edge_surface_<h>d.csv`) plus counts (`edge_surface_counts_<h>d.csv`).
X3. **Inference.** Per-cell mean with bootstrap CI (`arch.bootstrap`); control false discovery across cells with `multipletests(method='fdr_bh')`. Cells with thin counts are reported but not interpreted.
X4. **Read.** The decisive cells are **high-residual, low-cost**. A signal that works only in the least-liquid bucket fails the minimal test.

---

## 7. Package construction

One-sided by design: **long cheap cash bonds, short HY ETF**, plus a rates hedge. Does not assume rich bonds are economically borrowable.

### 7.1 Single-bond package (surface)
Entry sensitivities bond `C_i,D_i`, ETF `C_E,D_E`, rates `D_R`. Default credit beta `β_C = 1`.
`q_E = −β_C · C_i/C_E` ; `q_R = −(D_i + q_E D_E)/D_R` ; `R^gross_{i,h} = R_{i,h} + q_E R_{E,h} + q_R R_{R,h}`.
The empirical target — no residual-to-return conversion via an assumed closing fraction.

### 7.2 Sparse basket (the strategy)
Per signal date: retain eligible bonds with `e ≥ min_residual_bp`; rank cheapest→richest; break ties toward tighter `bid_ask_pct`; **at most one bond per issuer**; take top `K`; **skip the date if fewer than `K` remain**.
Weights equalise CS01 contribution, normalised to $1 gross: `w_i = (1/C_i) / Σ_j (1/C_j)`. Basket `C_B = Σ w_i C_i`, `D_B = Σ w_i D_i`. Then `q_E = −β_C C_B/C_E`, `q_R = −(D_B + q_E D_E)/D_R`, and `R^gross_{B,h} = Σ w_i R_{i,h} + q_E R_{E,h} + q_R R_{R,h}`.
Persist `package_constituents.csv` (selected bonds, rank, residual, weight, entry sensitivities) for reproducibility and concentration analysis.

---

## 8. Cost model

C1. **Bond bid/offer:** `C^BA_{i,h} = ½ BA_{i,entry} + ½ BA_{i,exit}`.
C2. **Bond impact (placeholder):** one-way `I_{i,t}(Q) = η · σ_{i,t} · √(Q_i/ADV_{i,t})`, `Q_i = AUM·w_i`, `η = --impact-eta`; round-trip = entry+exit; **no participation cap** (a trade ≫ ADV gets a very large cost). Not credible until `η`, side asymmetry, and regressors are calibrated on RFQ/TRACE executions.
C3. **ETF:** `C^E_h = |q_E|[ ½ BA_{E,entry} + ½ BA_{E,exit} + b_E h/252 ]`, `b_E` = annualised borrow. ETF total return already includes distributions; the short's distribution is in the P&L automatically — **do not deduct it twice**.
C4. **Rates:** `C^R_h = |q_R|[ ½ BA_{R,entry} + ½ BA_{R,exit} ]`.
C5. **Financing (optional, package-level):** `C^F_h = (f/10000)(h/252)`, default 0. Zero is valid only if fully funded or returns are already relative to the cash benchmark; a levered run must substitute actual package economics.
C6. **Net:** `R^net_{B,h} = R^gross_{B,h} − C^B_h − C^E_h − C^R_h − C^F_h`. **No generic `EL` term** — defaults/migration/gaps enter through the actual point-in-time return history and, later, hard issuer/JTD limits.

---

## 9. Statistical summaries

9.1 **Overlapping event study** (`package_summary_overlapping.csv`): a package on every eligible signal date — conditional means, hit rates, diagnostics only. Observations overlap and are **not** independent; do not quote a Sharpe from them.
9.2 **Approximately non-overlapping** (`package_summary_non_overlapping.csv`): sample one observation every `h+L` rows. Report n, mean, vol, SE, ~95% CI, t-stat, annualised Sharpe, hit rate, worst-period return, max drawdown. Strengthen CIs with `arch` block bootstrap. This remains an **event-study approximation** — a production backtest must model persistent positions, staggered entries, partial fills, turnover, and capital reuse.

---

## 10. Capacity

Rerun §7.2 over an AUM grid (`--aum-grid-millions`); gross return fixed, impact scales with size: `μ̂^net(A,h) = μ̂^gross(h) − Ĉ(A,h)`. The capacity frontier is the largest `A` for which net return and the chosen risk criterion stay acceptable (`capacity_analysis.csv`). **Not a commercial number until the impact model is calibrated on real executions.**

---

## 11. Breadth and concentration

`N_eff = (Σ_k λ_k)² / Σ_k λ_k²` from the eigenvalues of standardised residual-innovation covariance; also report the first-five-component variance share and issuer selection frequency (`issuer_selection_concentration.csv`). A 200-bond book with `N_eff ≈ 5` is ~5 common-factor bets, not 200 trades. **Next step** (not in this script): repeat the rank analysis on residuals neutralised to liquidity/age/dollar-price/downgrade-recency/sector/rating/maturity, on realised package-alpha returns, and in crisis vs normal regimes separately.

---

## 12. Configuration (defaults)

`--etf-prefix {hyg,jnk}` · `--horizons 5,10,20` · `--execution-lag-days 1` · `--top-k 5` · `--min-residual-bp` · `--credit-beta 1.0` · `--impact-eta` · `--base-aum-millions 10` · `--aum-grid-millions 1,5,10,25,50,100` · `--financing-cost-bps 0` · `--start-date/--end-date` · `--input-mode {delta-table,delta-path,parquet,csv}` · `--bond-source/--market-source/--output-dir`.

---

## 13. Outputs

`run_metadata.json` (config + audit + rank diagnostic) · `eligibility_funnel.csv` · `edge_surface_<h>d.csv` + `edge_surface_counts_<h>d.csv` · `alpha_tradability_profile.csv` (gross/cost/net/liquidity by residual quantile) · `package_observations.csv` · `package_constituents.csv` · `package_summary_overlapping.csv` · `package_summary_non_overlapping.csv` + `package_observations_non_overlapping.csv` · `capacity_analysis.csv` · `issuer_selection_concentration.csv` · headline `*.png` (heatmap, tradability profile, cumulative return, capacity).

---

## 14. Acceptance gates (pre-commit; pass = first gate cleared)

| # | Condition | Source |
|---|---|---|
| G1 | High residuals predict **positive gross** package returns | §6, §9 |
| G2 | Edge stays positive in the **most liquid** buckets | §6 X4 |
| G3 | **Net** return positive after entry+exit costs | §8, §9.2 |
| G4 | Results survive the **one-day execution lag** | §3 |
| G5 | Not driven by **one issuer / sector / handful of dates** | §11 |
| G6 | Net return positive at **commercial AUM** under a **calibrated** impact model | §10 |
| G7 | Effective breadth **≫** the number of obvious common cheapness factors | §11 |

Failure is informative: if gross alpha exists only in stale or expensive bonds, the residual is a valuation **diagnostic**, not an executable stat-arb signal in this universe.

---

## 15. Out of scope / sequencing

Excluded by design (evaluate only after this test passes): synthetic data; assumed `q(h)`; per-bond AR/OU half-lives; generic `EL` deduction; dynamic Kalman hedge ratios; cointegration; callable bonds; persistent-position/turnover simulator; ex-post HYG/JNK selection.

**Next implementation, only on pass:** a persistent-position simulator (trades held to a defined exit; staggered/overlapping holdings; actual turnover and capital usage; RFQ acceptance and partial fills; issuer-CS01 and jump-to-default limits; separate attribution of cash-bond / ETF / rates / basis / carry / cost P&L). Dynamic fair value, Kalman betas, cointegration, news gates, and callable models are considered only after that simulator survives.
