# Sparse cash-bond basket versus HYG/JNK: minimal real-data kill test

## 1. Purpose

This document describes the methodology implemented in `credit_rv_sparse_basket_vs_etf.py`.

The script answers one deliberately narrow and falsifiable question:

> Among bonds that were plausibly executable at the signal date, do large positive par-adjusted curve residuals predict positive realised 5-, 10-, or 20-business-day **package returns** after a high-yield ETF credit hedge, a rates hedge, and realistic trading costs?

The script uses only the user's real data. It contains no synthetic-data generator.

The test is designed to resolve the most important empirical uncertainty in the broader framework: whether there is any overlap between meaningful residual cheapness and actual tradability. It therefore starts with a static, transparent implementation and does **not** begin with Kalman filters, cointegration, OU half-lives, news sentiment, or callable-bond models.

## 2. Relationship to the spread-curve framework

The upstream valuation engine remains unchanged. For each bond and date it supplies:

- a par-adjusted spread, `pa_spread_bp`;
- a point-in-time fair-value spread, `fair_spread_bp`;
- spread sensitivity, `cs01_per_dollar`;
- rates sensitivity, `dv01_per_dollar`.

The raw relative-value signal is

\[
e_{i,t}=s^{PA}_{i,t}-\widehat{s}^{FV}_{i,t}.
\]

A positive residual means that the bond is wide or cheap relative to the selected fair-value curve.

For sparse issuers, `fair_spread_bp` should normally come from a pooled sector/rating curve with a parsimonious issuer adjustment. It should not come from an under-identified four-parameter issuer curve fitted to only two or three remaining bonds.

The script does not assume that the residual is stationary or that a fixed fraction will close. It asks whether the residual predicts a realised, hedge-adjusted package return in the user's data.

## 3. What the test includes and excludes

### Included

- point-in-time par-adjusted residuals;
- explicit liquidity and universe filters;
- one bond per issuer and a sparse top-`K` basket;
- a static CS01 hedge using HYG or JNK;
- a residual DV01 hedge using a rates instrument;
- realised forward total returns;
- entry and exit bid/offer costs;
- nonlinear size-dependent bond impact;
- ETF borrow cost;
- an optional user-supplied package financing charge;
- residual-by-liquidity diagnostics;
- approximate non-overlapping performance statistics;
- capacity and effective-rank diagnostics.

### Excluded by design

- synthetic data;
- an assumed convergence fraction \(q(h)\);
- per-bond AR or OU half-lives;
- a generic expected-loss deduction;
- dynamic Kalman hedge ratios;
- cointegration;
- callable bonds;
- a persistent-position and turnover simulator;
- ex-post selection between HYG and JNK.

The exclusion of these layers is intentional. They should be evaluated only after the minimal static residual survives executable costs.

## 4. Input data contract

The script accepts Delta tables, Delta paths, Parquet files, or CSV files.

### 4.1 Bond data

There must be one row per `date` and `bond_id`.

| Column | Definition |
|---|---|
| `date` | Observation date on the common market trading calendar. |
| `bond_id` | Stable security identifier. |
| `issuer_id` | Point-in-time issuer or obligor identifier. |
| `sector` | Point-in-time sector classification. |
| `rating_bucket` | Point-in-time rating bucket. |
| `pa_spread_bp` | Par-adjusted spread in basis points. |
| `fair_spread_bp` | Point-in-time fair-value spread in basis points. |
| `cs01_per_dollar` | Positive change in bond value per dollar of market value for 1 bp of spread tightening. |
| `dv01_per_dollar` | Positive change in bond value per dollar of market value for 1 bp of rate decline. |
| `total_return_1d` | Close-to-close total return as a decimal. Date \(t\) should represent the return from close \(t-1\) to close \(t\). |
| `bid_ask_pct` | Full bid/offer width divided by mid-price. A value of `0.002` means 20 bp of price. |
| `daily_vol` | Daily price-return volatility used in the impact proxy. |
| `adv_20d_usd` | Trailing 20-day average daily trading volume in USD. |
| `quote_age_days` | Age of the executable or composite quote. |
| `issue_size_usd` | Amount outstanding or issue size in USD. |
| `maturity_years` | Remaining maturity in years. |
| `callable_flag` | Boolean callable indicator. |
| `distress_flag` | Point-in-time distress or event exclusion flag. |

All ratings, sector labels, call flags, and distress flags must be point-in-time. The backtest must retain bonds that later default, are downgraded, or leave the universe.

### 4.2 Market data

There must be one row per market date. The ETF columns use the chosen `--etf-prefix`. For `--etf-prefix hyg`, the required fields are:

| Column | Definition |
|---|---|
| `hyg_total_return_1d` | HYG total return, including distributions. |
| `hyg_cs01_per_dollar` | ETF spread sensitivity per dollar. |
| `hyg_dv01_per_dollar` | ETF rates sensitivity per dollar. |
| `hyg_bid_ask_pct` | Full ETF bid/offer width divided by price. |
| `hyg_borrow_bps` | Annualised ETF stock-borrow fee in basis points. |
| `rate_total_return_1d` | Total return of the selected rates hedge. |
| `rate_dv01_per_dollar` | Rates-hedge DV01 per dollar or per normalised position unit. |
| `rate_bid_ask_pct` | Full bid/offer cost of the rates hedge under the same position convention. |

For JNK, use equivalent `jnk_*` columns and run with `--etf-prefix jnk`.

HYG and JNK should not be selected retrospectively on the same sample used to evaluate the signal. Run the specification chosen in advance, or choose the hedge using an earlier training period and freeze it for the test period.

## 5. Point-in-time timing convention

The signal is observed at the close of date \(t\).

With the default `--execution-lag-days 1`, the package is entered at the close of the next market date, \(t+1\). A horizon of \(h\) days compounds returns from \(t+2\) through \(t+h+1\), corresponding to a position held from the close of \(t+1\) to the close of \(t+h+1\).

The script uses the actual dates in the market table as the trading calendar. It does not assume that every weekday is a trading day.

For every bond, the script reindexes to the market calendar before calculating forward returns and shifted execution fields. A forward return is set to missing when any required daily return in the holding window is missing. This prevents a thinly observed bond from being treated as though its next available observation occurred exactly one business day later.

Eligibility and ranking use information available at \(t\). Entry exposures and entry costs use values observed at the actual execution date. Exit bid/offer and impact inputs use values at the realised exit date.

## 6. Eligibility and the alpha-tradability test

A row is eligible only if all configured rules pass. The default rules require:

- non-callable bond;
- not distressed;
- issue size at least USD 300 million;
- 20-day ADV at least USD 1.5 million;
- quote age no greater than one day;
- bid/offer no wider than 60 bp of price;
- maturity between two and ten years;
- available spread, risk, and return data.

The output `eligibility_funnel.csv` reports how many rows, bonds, and issuers survive each rule. Filters should not be relaxed until the user has inspected this funnel.

The first empirical test is the relationship between residual magnitude and liquidity. The script reports the correlation between absolute residual and bid/offer and constructs a two-dimensional surface:

\[
\mathbb{E}\left[R^{net}_{i,t:t+h}\mid
\text{residual quantile},\text{liquidity quantile}\right].
\]

Residual quantiles are calculated cross-sectionally on each date. The highest residual quantile contains the cheapest bonds. Liquidity quantile one contains the tightest bid/offer bonds.

This surface directly tests the possible vise:

- large residuals that disappear after costs because the bonds are illiquid;
- liquid bonds whose residuals are too small to create net alpha.

The most important cells are the high-residual, low-cost cells. A strategy that works only in the least-liquid bucket does not pass the minimal test.

## 7. Individual bond-versus-ETF package

For the edge-tradability surface, every eligible bond is treated as a one-bond package with a broad HY hedge and a rates hedge.

Let the entry-date bond sensitivities be \(C_i\) and \(D_i\), and the ETF sensitivities be \(C_E\) and \(D_E\). The ETF position per dollar of long bond is

\[
q_E=-\beta_C\frac{C_i}{C_E},
\]

where the default credit beta \(\beta_C\) is one.

The remaining rate exposure is

\[
D_i+q_E D_E,
\]

so the rates position is

\[
q_R=-\frac{D_i+q_E D_E}{D_R}.
\]

The gross package return is

\[
R^{gross}_{i,h}
=R_{i,h}+q_E R_{E,h}+q_R R_{R,h}.
\]

This is the empirical target. The script does not convert a residual into expected return using an assumed closing fraction.

## 8. Sparse basket construction

On each signal date:

1. retain eligible bonds with `resid_bp >= min_residual_bp`;
2. rank by residual from cheapest to richest;
3. break ties in favour of the tighter bid/offer;
4. retain at most one bond per issuer;
5. select the first `top_k` bonds;
6. skip the date if fewer than `top_k` bonds remain.

The initial implementation is one-sided: long cheap cash bonds and short HYG or JNK. It does not assume that rich bonds can be borrowed economically.

### 8.1 Basket weights

The long-bond basket is normalised to one dollar of gross market value. Bonds are weighted to approximately equalise their CS01 contributions:

\[
\widetilde{w}_i=\frac{1}{C_i},
\qquad
w_i=\frac{\widetilde{w}_i}{\sum_j\widetilde{w}_j}.
\]

The basket sensitivities are

\[
C_B=\sum_i w_i C_i,
\qquad
D_B=\sum_i w_i D_i.
\]

The ETF and rates hedge positions are then

\[
q_E=-\beta_C\frac{C_B}{C_E},
\qquad
q_R=-\frac{D_B+q_E D_E}{D_R}.
\]

The realised gross package return is

\[
R^{gross}_{B,h}
=\sum_i w_i R_{i,h}+q_E R_{E,h}+q_R R_{R,h}.
\]

The output `package_constituents.csv` stores every selected bond, its rank, residual, weight, and entry sensitivities. This makes the portfolio selection reproducible and allows concentration analysis.

## 9. Trading-cost model

The script separates bond, ETF, rates, borrow, and financing costs.

### 9.1 Bond bid/offer

For a long bond, entry at offer and exit at bid imply an approximate round-trip spread cost of

\[
C^{BA}_{i,h}
=\frac{1}{2}BA_{i,entry}
+\frac{1}{2}BA_{i,exit}.
\]

### 9.2 Bond market impact

The default one-way impact proxy is

\[
I_{i,t}(Q_i)
=\eta\,\sigma_{i,t}
\sqrt{\frac{Q_i}{ADV_{i,t}}},
\]

where \(Q_i=AUM\times w_i\), \(\sigma\) is daily volatility, and \(\eta\) is `--impact-eta`.

Round-trip impact is the entry impact plus the exit impact. The script does not cap participation; a trade substantially larger than ADV therefore receives a very large cost.

This is only a placeholder functional form. Capacity conclusions are not credible until \(\eta\), side asymmetry, and the explanatory variables are calibrated on the user's RFQ or TRACE execution data.

### 9.3 ETF cost

The ETF cost is

\[
C^E_h=|q_E|\left[
\frac{1}{2}BA_{E,entry}
+\frac{1}{2}BA_{E,exit}
+b_E\frac{h}{252}
\right],
\]

where \(b_E\) is the annualised stock-borrow fee.

ETF total return already includes distributions. Since the ETF position is negative, the package P&L automatically includes the distribution paid by the short. It must not be deducted a second time.

### 9.4 Rates-hedge cost

\[
C^R_h=|q_R|\left[
\frac{1}{2}BA_{R,entry}
+\frac{1}{2}BA_{R,exit}
\right].
\]

### 9.5 Financing

A generic per-bond financing deduction is not used. The command-line option `--financing-cost-bps` is an explicit annual package-level charge per dollar of long-bond gross:

\[
C^F_h=\frac{f}{10{,}000}\frac{h}{252}.
\]

Its default is zero. Zero is appropriate only when the portfolio is fully funded or the return series is already measured relative to the relevant cash benchmark. A levered implementation should replace it with the actual package economics.

### 9.6 Net return

\[
R^{net}_{B,h}
=R^{gross}_{B,h}
-C^B_h-C^E_h-C^R_h-C^F_h.
\]

There is no generic `EL` term. Defaults, distressed exits, migration losses, and spread gaps should enter through the actual point-in-time return history and through hard issuer/JTD controls in a later portfolio simulator.

## 10. Statistical summaries

### 10.1 Overlapping event study

The script calculates a package on every eligible signal date. These observations overlap and are useful for conditional means, hit rates, and diagnostics. They are not independent observations and should not be used directly to claim a Sharpe ratio.

### 10.2 Approximately non-overlapping sample

For horizon \(h\) and execution lag \(L\), the script samples one observation every \(h+L\) rows. It reports:

- number of observations;
- mean and volatility;
- standard error and an approximate 95% confidence interval;
- t-statistic;
- annualised Sharpe;
- hit rate;
- worst period return;
- maximum drawdown.

This remains an event-study approximation. A production backtest must model persistent positions, staggered entries, partial fills, turnover, and capital reuse.

## 11. Capacity analysis

The same package construction is rerun over the configured AUM grid. Gross return is unchanged, while impact rises with trade size.

The capacity output shows

\[
\widehat{\mu}^{net}(A,h)
=\widehat{\mu}^{gross}(h)-\widehat{C}(A,h).
\]

The empirical capacity frontier is the largest AUM for which net return and the chosen risk criterion remain acceptable.

Do not interpret this curve commercially until the impact model has been calibrated on actual executions.

## 12. Breadth and concentration

The script calculates a participation-ratio effective rank from standardised residual innovations:

\[
N_{eff}
=\frac{\left(\sum_k\lambda_k\right)^2}
{\sum_k\lambda_k^2}.
\]

It also reports the share of innovation variance explained by the first five components and the frequency with which each issuer is selected.

This is a diagnostic only. The next research step should repeat the rank analysis on:

- residuals neutralised to liquidity, age, dollar price, downgrade recency, sector, rating, and maturity;
- realised package-alpha returns;
- crisis and normal regimes separately.

A portfolio with 200 bonds but an effective rank of five should be treated as approximately five common factor bets, not 200 independent trades.

## 13. Outputs

The script writes the following files to `--output-dir`:

| File | Content |
|---|---|
| `run_metadata.json` | Full configuration, audit, and rank diagnostic. |
| `eligibility_funnel.csv` | Rows, bonds, and issuers surviving every universe rule. |
| `edge_surface_<h>d.csv` | Mean net individual-package return by residual and liquidity quantile. |
| `edge_surface_counts_<h>d.csv` | Observation counts for the surface. |
| `alpha_tradability_profile.csv` | Gross return, cost, net return, and liquidity by residual quantile. |
| `package_observations.csv` | Every sparse package/horizon event observation. |
| `package_constituents.csv` | Point-in-time selected bonds and weights. |
| `package_summary_overlapping.csv` | Overlapping event-study means. |
| `package_summary_non_overlapping.csv` | Approximate independent-sample statistics. |
| `package_observations_non_overlapping.csv` | Sample used for those statistics. |
| `capacity_analysis.csv` | Net-return sensitivity to AUM. |
| `issuer_selection_concentration.csv` | Issuer selection frequency and share. |
| `*.png` | Headline heatmap, tradability profile, cumulative return, and capacity charts. |

## 14. Running the script

### 14.1 Databricks Delta tables

Run it as a Databricks Python-script task on a cluster with access to the tables:

```bash
python credit_rv_sparse_basket_vs_etf.py \
  --input-mode delta-table \
  --bond-source research.credit_rv_bond_daily \
  --market-source research.credit_rv_market_daily \
  --output-dir dbfs:/FileStore/credit_rv/hyg_kill_test_001 \
  --etf-prefix hyg \
  --start-date 2021-01-01 \
  --end-date 2025-12-31 \
  --horizons 5,10,20 \
  --top-k 5 \
  --base-aum-millions 10 \
  --aum-grid-millions 1,5,10,25,50,100
```

For a Delta path, use `--input-mode delta-path` and pass the path as the source.

### 14.2 Parquet files

```bash
python credit_rv_sparse_basket_vs_etf.py \
  --input-mode parquet \
  --bond-source /data/credit_rv_bond_daily.parquet \
  --market-source /data/credit_rv_market_daily.parquet \
  --output-dir /data/results/hyg_kill_test_001 \
  --etf-prefix hyg
```

### 14.3 JNK

Use a market dataset containing the required `jnk_*` fields and change only:

```bash
--etf-prefix jnk
```

Run HYG and JNK as pre-specified alternatives. Do not retain whichever produces the best full-sample result without a separate holdout.

## 15. Minimum interpretation standard

The residual strategy passes the first gate only if all of the following are visible in real data:

1. High residuals predict positive gross package returns.
2. The edge remains positive in the most liquid buckets.
3. Net return is positive after entry and exit costs.
4. Results survive the one-day execution lag.
5. Results are not driven by one issuer, one sector, or a handful of dates.
6. Net return remains positive at commercially relevant AUM under a calibrated impact model.
7. Effective breadth is meaningfully greater than the number of obvious common cheapness factors.

Failure is informative. In particular, if gross alpha exists only in stale or expensive bonds, the correct conclusion is that the curve residual is a useful valuation diagnostic but not an executable statistical-arbitrage signal in that universe.

## 16. Next implementation only after the kill test passes

The next script should be a persistent-position simulator that:

- keeps trades open until a defined exit;
- allows staggered entries and overlapping holdings;
- calculates actual turnover and capital usage;
- models RFQ acceptance and partial fills;
- applies issuer CS01 and jump-to-default limits;
- attributes cash-bond, ETF, rates, basis, carry, and cost P&L separately.

Only after that simulator survives should dynamic fair value, Kalman betas, cointegration, news gates, or callable-bond models be evaluated as incremental enhancements.
