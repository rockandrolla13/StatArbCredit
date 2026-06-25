# Spec — Trade-Spread Construction & Mean-Reversion Tracking

**Version** 0.2 · supersedes 0.1 · **Scope** spread construction + reversion test + tracking only

## 0. Objective and non-objectives

For each canonical relative-value trade type (buy one cheap leg, sell one rich leg), **construct the package spread** `z_t` in bp from database inputs, then **test and track whether `z_t` mean-reverts in actual spread terms**.

**Out of scope — do not build:** P&L, carry/rolldown, transaction cost, Sharpe/IR, position sizing for return, rates DV01 hedging, portfolio optimization. This spec produces *spread series and reversion diagnostics*, nothing downstream of them.

The tracked object is a credit spread, weighted by **CR01/CS01 (not DV01)**. Rates risk is not part of `z_t`; interest-rate hedging is irrelevant here because we track the credit-spread dislocation only.

---

## 1. Database inputs (read-only)

The pipeline reads four logical tables/views. Required fields:

**1.1 Bond reference** `bond_ref`
`bond_id, issuer_id, sector, rating, seniority, currency, maturity_date, coupon, callable_flag, amt_out, issue_date`

**1.2 Daily marks** `bond_marks`
`date, bond_id, s_pa_bp` (observed par-adjusted spread, bp). If the DB stores price not spread, also `price` + the fields needed to derive `s_pa_bp` via your existing convention. `traded_flag` (bool: a genuine print/quote refresh occurred, not a carried mark) — **required**.

**1.3 Par curves** `par_curve`
`date, curve_id, curve_type∈{issuer,sector,rating,cds}` plus a way to evaluate the fitted par spread at any tenor: either curve parameters (`a,b,c,gamma` hazard form) **or** constant-maturity nodes (`tenor, s_fit_bp`). The reader must expose `s_fit(curve_id, date, T) → bp`, and a leave-one-out variant `s_fit_loo(curve_id, date, T, exclude_bond)` for own-issuer curves.

**1.4 Risk / positions** `risk`
`date, bond_id, notional, cs01, cr01` where `cs01`/`cr01` are the dollar sensitivities to a 1bp credit-spread / credit-curve move for the stored notional. These are the **only** weighting inputs used. (If only per-unit sensitivity is stored, the reader scales by `notional`.) DV01 columns, if present, are ignored.

**1.5 CDS marks** `cds_marks` (for the basis trade only)
`date, ref_id, tenor, cds_spread_bp`.

---

## 2. Derived per-bond quantities

D1. **Observed spread** `s^PA_{i,t}` from `bond_marks` (or computed from price via your convention).
D2. **Fitted spread** `ŝ_{i,t} = s_fit(curve_of(i), t, T_{i,t})`, using `s_fit_loo` when the bond belongs to the curve being judged (own-issuer). `T_{i,t}` = year-fraction `(maturity_date − t)`.
D3. **Single-leg residual** `e_{i,t} = s^PA_{i,t} − ŝ_{i,t}` (bp). Positive = cheap.
D4. **Credit-sensitivity weight** `c_{i,t} = cs01_{i,t}` (cash legs) or `cr01_{i,t}` (curve/CDS legs), read from `risk`. Hedge ratios below are ratios of these — never DV01.

---

## 3. Trade-spread definitions

Each trade type maps to one tracked series `z_t` (bp) and an equilibrium target `μ` it should revert to. Legs are signed `+` long-cheap / `−` short-rich; the credit-neutral hedge ratio is `r = c_long / c_short` so the package carries ≈zero net CR01/CS01. **`z_t` is the package spread we test for reversion.**

| # | Type | Tracked spread `z_t` (bp) | Reverts to `μ` | Notes |
|---|---|---|---|---|
| 1 | Bond vs own issuer curve | `e_{i,t} = s^PA_i − ŝ_{-i}(T_i)` | ~0 or persistent issue premium | single residual; LOO curve mandatory |
| 2 | Same-issuer pair | `s^PA_{A} − r·s^PA_{B}`, `r = c_A/c_B` | long-run mean of the combo | subtract maturity term `g(T_A,T_B)` if tenors differ materially |
| 3 | Three-bond butterfly | `s_belly − r_1 s_w1 − r_2 s_w2` | ~0 | `r_1,r_2` solve CR01 **level + slope** neutrality (§3.1) |
| 4 | Issuer vs peer curve | `s_issuer(T) − r·s_peer(T)` at a constant tenor node | long-run issuer-vs-peer mean | use constant-maturity nodes from `par_curve`, not ageing bonds |
| 5 | Rating compression | `s_lowR(5y) − r·s_hiR(5y)` or `log s_lowR − β log s_hiR` | historical rating gap | constant tenor; log form if level-dependent |
| 6 | Cash–CDS basis | `s^PA_cash − s_cds(matched T)` | basis mean | tenor-matched; recovery/deliverability noted, not modeled |
| 7 | New-issue concession | `s^PA_new − ŝ_curve(T_new)` | →0 as absorbed | event series; short expected reversion |
| 8 | Curve factor (slope / curvature) | slope `ŝ(10y)−ŝ(5y)`; curvature `2ŝ(7y)−ŝ(5y)−ŝ(10y)` | — | **test for reversion AND trend** (this one may be persistent, not mean-reverting) |

**3.1 Butterfly weights.** Given belly `b`, wings `1,2` with sensitivities `c`: solve `r_1 c_1 + r_2 c_2 = c_b` (level-neutral) and `r_1 c_1 T_1 + r_2 c_2 T_2 = c_b T_b` (slope-neutral). Two equations, two unknowns. `z_t` then carries pure curvature.

**3.2 Constant-maturity nodes.** For trades 4–5 and 8, evaluate spreads at fixed tenors (e.g. 5y) from `par_curve`, so a bond ageing down its curve cannot masquerade as a moving equilibrium.

**3.3 General form.** For an arbitrary package, `z_t = Σ_k φ_k s^PA_{k,t}` with leg ratios `φ` set from the CR01/CS01 neutrality conditions the trade requires (level always; plus slope for butterflies; plus rating/sector for 4–5). Store `z_t` and the weights used.

---

## 4. Mean-reversion measurement — in actual (bp) terms

Run on each raw `z_t` series. Report everything in **bp and days**; robust z is computed only for cross-trade ranking, never as a substitute for the bp series.

M1. **Stationarity / random-walk test.** `arch.unitroot`: `ADF`, `DFGLS`, `KPSS`, `VarianceRatio`. A series that fails to reject a unit root (or whose variance ratio rises with horizon) is **trending, not reverting** — record and down-rank. (Trade 8 is expected to land here on the trend side.)

M2. **Equilibrium level `μ` (bp).** The mean `z_t` reverts to — from the AR/OU fit below, reported in bp, with the **current deviation `z_t − μ̂` in bp** and in σ-units.

M3. **Half-life in days.**
 - AR(1) via `statsmodels.tsa.ar_model.AutoReg(z, lags=1)`: `φ̂`, half-life `= ln(0.5)/ln φ̂`.
 - Continuous-time OU for irregular trade gaps: MLE (`scipy.optimize.minimize`) on the exact transition `m_j=μ+e^{−κΔ_j}(z_{j−1}−μ)`, `V_j=σ²/(2κ)(1−e^{−2κΔ_j})`; half-life `= ln2/κ`. Use OU when `traded_flag` gaps are uneven.
 - Report half-life as a **bootstrap distribution** (`arch.bootstrap.StationaryBootstrap`, block length via `optimal_block_length`), not a point — near a unit root the point estimate is unstable.

M4. **Reversion strength / Hurst.** Variance-ratio statistic and (optionally) a Hurst exponent: `H<0.5` reverting, `≈0.5` random walk, `>0.5` trending. This is the actual-terms read on whether the spread reverts at all.

M5. **First-passage (days).** From the `z_t` history (or simulation of the fitted OU): median days to return to `μ`, median days to re-enter a `±k·σ` band, fraction of `2σ` excursions that reach `3σ`. These are the path facts that matter for tracking, in days.

M6. **Stale-mark control (mandatory).** Re-estimate M3 on `traded_flag=True` observations only vs the full series. If the half-life **shortens materially** when stale marks are included, the reversion is mark catch-up, not real — flag the series and report the traded-only number as primary. Forward-filled marks are never used to manufacture observations.

M7. **Multiplicity.** Across many constructed trades, control false discovery with `statsmodels.stats.multitest.multipletests(method='fdr_bh')` on the stationarity p-values, and require evidence across sub-periods rather than one low p-value.

---

## 5. Tracking layer

Persist a monitor record per defined trade, updated each `date`:

`spread_monitor`:
`trade_id, type, legs[(bond_id, sign, ratio)], date, z_bp, mu_bp, sigma_bp, dev_bp = z−mu, dev_sigma, phi_ar, kappa_ou, halflife_days, hurst, vr_stat, stationary_flag, traded_flag, last_break_date, status`

T1. **Build & append** the daily `z_t` for every trade from §3; recompute the rolling reversion stats on an expanding/rolling window ending at `date` (point-in-time: parameters use only past data).
T2. **Break / drift detection.** Run `ruptures` (`Pelt`/`Window`) and/or `statsmodels.stats.diagnostic.breaks_cusumolsresid` on the residuals; when a change point or CUSUM alarm fires, set `status=broken`, stamp `last_break_date`, and stop trusting the reversion stats until re-established. The break flag must not be triggered by the same excursion being evaluated — require independent confirmation (e.g. parameter instability over a window).
T3. **Stationarity monitor.** Track the rolling unit-root p-value and half-life; surface trades whose half-life is drifting up or whose VR statistic is turning trend-like.
T4. **Ranking view.** For the trades that are currently stationary and unbroken, rank by `dev_sigma` (cross-trade) while always displaying `dev_bp`, `halflife_days`, and `mu_bp` so the read stays in actual terms.

---

## 6. Outputs

O1. **Spread series** — `z_t` (bp) per trade, with `μ̂`, `±k·σ` bands.
O2. **Reversion table** — per trade: stationarity verdict, `μ̂` (bp), half-life distribution (days), Hurst/VR, first-passage stats, traded-only-vs-all half-life delta.
O3. **`spread_monitor`** — the live tracking table (§5), refreshed daily, with break/drift flags.

---

## 7. Open-source bindings (summary)

`pandas`/`numpy`/`pyarrow` (IO, panel) · `arch.unitroot` (ADF/DFGLS/KPSS/VarianceRatio) · `arch.bootstrap` (StationaryBootstrap, optimal_block_length) · `statsmodels` (AutoReg, breaks_cusumolsresid, multitest) · `scipy.optimize` (OU MLE) · `ruptures` (change points). No commercial dependencies; no P&L or portfolio libraries are needed because those are out of scope.
