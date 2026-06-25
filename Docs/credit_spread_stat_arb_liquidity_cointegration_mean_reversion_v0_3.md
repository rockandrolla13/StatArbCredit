---
title: "Statistical Arbitrage on Credit Spread Curves"
subtitle: "Liquidity, Cointegration, Dynamic Equilibria, Mean Reversion, Structural Fair Value, Momentum, Market Impact, and Execution"
date: "Draft v0.5 - 25 June 2026"
status: "Expanded strategy, technical review, and implementation architecture"
toc: true
toc-depth: 3
papersize: a4
fontsize: 10pt
geometry: margin=0.72in
colorlinks: true
linkcolor: blue
urlcolor: blue
header-includes:
  - \usepackage{microtype}
  - \usepackage{longtable,booktabs,array}
  - \renewcommand{\arraystretch}{1.12}
  - \setlength{\emergencystretch}{3em}
  - \setlength{\parskip}{0.32em}
---

# Statistical Arbitrage on Credit Spread Curves

## Purpose

This document turns a survival-curve and par-adjusted-spread framework into a research and trading architecture for credit relative value. The core questions are:

1. Is liquidity a bond-level variable?
2. Where does cointegration belong in a spread-curve framework?
3. How should mean reversion be measured?
4. How do these pieces become an executable statistical-arbitrage strategy?
5. Which ideas from adjacent curve, reversal, sentiment, momentum, fair-value, liquidity, and portfolio-construction research are genuinely accretive, and to which strategy?
6. How should these ideas be sequenced into an implementable research and execution architecture?

The central principle is that **curve residuals are not automatically alpha**. A residual can represent temporary mispricing, persistent issue-specific liquidity, a structural bond feature, a stale mark, or genuine deterioration in the issuer. The strategy must separate these explanations before assigning a convergence forecast.


## v0.5 executive update

The additional J.P. Morgan papers strengthen the architecture in five places:

1. **Equilibrium and shock separation:** maintain a slow structural fair-value state and model fast changes through error correction or a state-space layer rather than forcing every large residual to revert.
2. **Sparse-issuer estimation:** use hierarchical panel cointegration and partial pooling when standalone issuer histories are too short or sparse.
3. **Horizon-specific economics:** estimate the fraction of a residual expected to close at the intended holding horizon and require the resulting RPV01-weighted P&L to exceed carry, financing, borrow, complete package execution cost, and a model-risk buffer.
4. **Turning-point protection:** use CDS, equity, issuer breadth, news, residual continuation, and liquidity as confirmation or veto variables so the strategy does not fade a genuine repricing.
5. **Execution realism:** separate signal lookback, holding horizon, and rebalance frequency; stage positions through vintages; and model market impact as size-, side-, bond-, and state-dependent.

The first implementable strategy remains a narrow **own-issuer bond-versus-curve relative-value sleeve**. Panel systems, rating compression, curve momentum, and alternative-data overlays should be promoted only after the baseline is reproducible, point-in-time, fully costed, and stable in shadow trading. The accompanying implementation plan turns that sequence into work packages, acceptance gates, and a first-sprint backlog.

---

# 1. Starting point: the curve residual

For bond \(i\) at date \(t\), define:

\[
e_{i,t}=s^{PA}_{i,t}-\widehat{s}_{-i,t}(T_{i,t}),
\]

where:

- \(s^{PA}_{i,t}\) is the bond's par-adjusted spread;
- \(\widehat{s}_{-i,t}(T_{i,t})\) is the fitted spread at the bond's remaining maturity;
- the subscript \(-i\) means the curve is fitted without using bond \(i\).

A positive residual means the bond is wide, or cheap, relative to the curve. A negative residual means it is tight, or rich.

The approximate price-equivalent residual is:

\[
x_{i,t}=e_{i,t}\Pi_{i,t},
\]

where \(\Pi_{i,t}\) is RPV01. This equation assumes spreads are expressed as decimals. If \(e\) is expressed in basis points, use:

\[
x_{i,t}=e_{i,t}\times 10^{-4}\times \Pi_{i,t}.
\]

The price-equivalent residual is useful because a 20 bp deviation in a two-year bond is not economically equivalent to a 20 bp deviation in a fifteen-year bond.

## Why leave-one-out fitting matters

A bond should not help define the curve against which it is judged. Otherwise its own observation pulls the fitted curve toward itself and mechanically compresses its residual. For research and signal generation, use a leave-one-out curve or a cross-fitted curve.

---

# 2. Is liquidity measured per bond?

## 2.1 The practical answer

**Yes: liquidity should be measured at the individual bond or issue level and allowed to vary over time.**

However, liquidity is not exclusively bond-specific. A useful decomposition is:

\[
L_{i,t}
=
L_i^{\text{structural}}
+L_{\text{issuer},t}
+L_{\text{sector},t}
+L_{\text{market},t}
+\eta_{i,t}.
\]

This captures five different effects:

- persistent issue characteristics, such as issue size and age;
- issuer-specific trading activity;
- sector liquidity;
- market-wide stress or dealer balance-sheet conditions;
- short-lived issue-specific noise.

The **execution cost** and the **liquidity premium** are related but not identical:

- execution cost is the expected cost of entering and exiting now;
- liquidity premium is the extra spread investors may require to own a difficult bond, and it can persist for months or years.

A bond can therefore be statistically cheap to a fundamental curve but fairly priced after accounting for its persistent liquidity premium.

## 2.2 Bond-level liquidity variables

A production model should use the best available combination of the following:

| Category | Bond-level variables |
|---|---|
| Quoted cost | bid-offer in price, bid-offer in spread, quote dispersion |
| Trading activity | trade count, traded volume, turnover, number of active days |
| Staleness | time since last trade, quote age, unchanged-price streak |
| Issue characteristics | amount outstanding, age since issuance, benchmark status, index membership |
| Market depth | number of quoting dealers, displayed size, dealer inventory proxies |
| Financing | borrow availability, repo specialness, shorting fee |
| Price structure | dollar price, denomination, lot size, settlement convention |

Where transaction-level data are unavailable, issue size, age, quote age, number of contributors, and bid-offer are still useful. Amount outstanding is a liquidity proxy, but it should not be treated as a complete liquidity model.

## 2.3 Five places liquidity should enter the strategy

### 1. Curve fitting

Liquid bonds should generally have more influence on the fitted curve than stale or highly uncertain observations. A generic fitting weight is:

\[
w^{\text{fit}}_{i,t}
=
\frac{N_i^{\alpha}}
{\widehat{\sigma}^{2}_{\text{measurement},i,t}+\varepsilon},
\]

where \(N_i\) is amount outstanding and \(\widehat{\sigma}_{\text{measurement}}\) reflects quote or price uncertainty.

Use robust loss functions so that one stale or erroneous bond cannot distort the curve.

### 2. Fair-value adjustment

Estimate the part of the residual associated with liquidity:

\[
e_{i,t}
=
\alpha_i
+f(L_{i,t})
+u_{\text{issuer},t}
+z_{i,t}.
\]

Here:

- \(\alpha_i\) is a persistent issue-specific effect;
- \(f(L_{i,t})\) is the time-varying liquidity premium;
- \(u_{\text{issuer},t}\) is issuer-wide repricing;
- \(z_{i,t}\) is the candidate mean-reverting mispricing.

The trading residual becomes:

\[
z_{i,t}=e_{i,t}-\widehat{\alpha}_i-\widehat{f}(L_{i,t})-\widehat{u}_{\text{issuer},t}.
\]

This is more defensible than assuming the raw curve residual should revert to zero.

### 3. Transaction-cost hurdle

Convert expected round-trip price cost into spread units:

\[
TC^{\text{bp}}_{i,t}
=
\frac{TC^{\text{price}}_{i,t}/100}{\Pi_{i,t}}\times 10^4.
\]

A trade should not be entered merely because its z-score is large. Expected convergence should exceed transaction costs, financing costs, and a model-risk buffer.

### 4. Position sizing

A simple liquidity-aware limit is:

\[
|w_{i,t}|
\leq
\min\left(
\text{risk limit},
\text{fraction of recent volume},
\text{fraction of issue outstanding},
\text{borrow limit}
\right).
\]

The portfolio optimizer can also penalize illiquid holdings and turnover.

### 5. Exit design

Illiquid bonds need wider entry thresholds, longer intended holding periods, and more conservative stop logic. A strategy that expects a five-day half-life cannot be implemented in a bond that trades once every two weeks.

## 2.4 A key diagnostic: issuer versus issue cheapness

Decompose residuals within each issuer:

\[
e_{i,t}=\bar e_{\text{issuer},t}+\widetilde e_{i,t}.
\]

- If all of an issuer's bonds widen together, the move is primarily issuer-level and may reflect new fundamental information.
- If one bond widens while the issuer's other bonds remain stable, the move is more likely to be issue-specific, technical, or liquidity-related.

For pure bond-switch strategies, trade the issue-specific component \(\widetilde e_{i,t}\), not the common issuer component.

---

# 3. Where cointegration belongs

## 3.1 Cointegration is not the same as mean reversion

Cointegration is appropriate when two or more level series are individually non-stationary but a linear combination is stationary.

Suppose \(s_{A,t}\) and \(s_{B,t}\) are both integrated of order one. They are cointegrated if:

\[
z_t=s_{A,t}-\alpha-\beta s_{B,t}
\]

is stationary.

The stationary error \(z_t\) is the equilibrium deviation. Its magnitude can become a trading signal, while its dynamics determine expected convergence.

If the curve residual \(e_{i,t}\) is already stationary, forcing a cointegration model onto it is unnecessary. In that case, model the residual directly with an AR, OU, state-space, or multivariate stationary model.

## 3.2 Three natural cointegration applications

### A. Bond versus reference curve

This is the most direct extension of the existing framework:

\[
s^{PA}_{i,t}
=
\alpha_i
+\beta_i\widehat{s}_{-i,t}(T_{i,t})
+\gamma^\top L_{i,t}
+z_{i,t}.
\]

If the bond spread and its reference curve are non-stationary but \(z_{i,t}\) is stationary, the bond is cointegrated with the curve.

A useful restriction is \(\beta_i=1\), but it should be tested rather than assumed. A beta below or above one can reflect different sensitivity to market spread moves.

The associated error-correction model is:

\[
\Delta s^{PA}_{i,t}
=
\lambda_i z_{i,t-1}
+\theta_i\Delta \widehat{s}_{-i,t}(T_{i,t})
+\psi^\top\Delta L_{i,t}
+\varepsilon_{i,t}.
\]

For a stable equilibrium, the adjustment coefficient should pull the bond back toward equilibrium. With this sign convention, \(\lambda_i<0\) indicates correction by the bond spread.

### B. Same-issuer bond pair

For two same-seniority, same-currency bonds:

\[
s^{PA}_{A,t}
=
\alpha+\beta s^{PA}_{B,t}
+g(T_{A,t},T_{B,t})
+\gamma^\top(L_{A,t}-L_{B,t})
+z_t.
\]

The function \(g(\cdot)\) controls for their different positions on the issuer curve. It can be represented by fitted curve spreads, constant-maturity nodes, or rolldown-adjusted differences.

Do not cointegrate raw bond spreads without handling maturity ageing. A bond's remaining maturity changes every day, so a deterministic curve effect can be mistaken for a changing equilibrium.

### C. Issuer curve versus peer or sector curve

Use constant-maturity spread nodes or fitted curve parameters:

\[
s^{\text{issuer}}_t(5y)
=
\alpha+\beta s^{\text{sector}}_t(5y)+z_t,
\]

or

\[
\theta^{\text{issuer}}_t
=A+B\theta^{\text{sector}}_t+z_t,
\]

where \(\theta\) could contain short-end, long-end, and curvature parameters. This supports issuer-versus-peer, sector-spread, and rating-compression strategies.

## 3.3 Engle-Granger workflow for a pair

For a candidate pair:

1. Verify that both level series behave like non-stationary series over the research sample.
2. Estimate the long-run equilibrium:

   \[
   y_t=\alpha+\beta x_t+\gamma^\top C_t+z_t,
   \]

   where \(C_t\) contains maturity, liquidity, or common-factor controls.
3. Test whether \(z_t\) is stationary using a residual-based unit-root test.
4. Estimate an error-correction model for short-run dynamics.
5. Validate the relationship on an expanding or rolling out-of-sample basis.
6. Reject relationships with unstable beta, excessive structural breaks, or poor execution economics.

The unit-root and cointegration tests are screening tools, not proof that a relationship will remain stable.

## 3.4 Johansen and VECM for baskets

For three or more related bonds or curve nodes, define:

\[
y_t=
\begin{bmatrix}
 s_{1,t} & s_{2,t} & \cdots & s_{n,t}
\end{bmatrix}^{\top}.
\]

A vector error-correction model is:

\[
\Delta y_t
=\Pi y_{t-1}
+\sum_{k=1}^{p-1}\Gamma_k\Delta y_{t-k}
+\varepsilon_t,
\]

with:

\[
\Pi=\mathcal{A}\mathcal{B}^{\top}.
\]

The columns of \(\mathcal{B}\) are cointegrating vectors and \(\mathcal{A}\) contains adjustment speeds.

This is useful for:

- three-bond butterflies;
- issuer curves with several liquid bonds;
- rating compression baskets;
- issuer-versus-sector curve portfolios.

## 3.5 Statistical hedge ratios versus tradable hedge ratios

A cointegrating coefficient is expressed in spread-series units. It is not automatically the correct bond notional.

If:

\[
z_t=s_{A,t}-\alpha-\beta s_{B,t},
\]

then a first-order spread-risk hedge uses:

\[
N_B=N_A\,\beta\frac{\Pi_A}{\Pi_B},
\]

where \(N_A,N_B\) are face notionals. Interest-rate DV01 should be hedged separately with Treasuries, futures, or swaps.

The final package should be checked for:

- rates DV01;
- parallel credit CS01;
- curve slope and curvature exposure;
- issuer and sector concentration;
- jump-to-default and recovery exposure;
- borrow and financing risk.

## 3.6 A decision rule for using cointegration

Use the following hierarchy:

| Data behavior | Preferred model |
|---|---|
| Raw spread levels are non-stationary; combination is stationary | Cointegration plus error correction |
| Curve residual is already stationary | AR/OU or stationary state-space model |
| Several stationary residuals interact | VAR, dynamic factor, or mean-reverting portfolio model |
| Relationship changes gradually over time | Rolling or state-space equilibrium model |
| Relationship changes abruptly | Regime-switching or change-point model; suspend trading after breaks |

---

# 4. Measuring mean reversion

## 4.1 Stationarity is necessary but not sufficient

A statistically stationary residual may still be a poor trade because:

- its half-life is too long;
- transaction costs exceed expected convergence;
- it has large adverse excursions;
- the equilibrium is unstable;
- convergence occurs only in calm regimes;
- a stale-price process creates misleading test results.

Mean reversion should therefore be measured statistically and economically.

## 4.2 AR(1) measurement

For a stationary residual \(z_t\), estimate:

\[
z_t-\mu=\phi(z_{t-1}-\mu)+\varepsilon_t.
\]

A conventional mean-reverting process has:

\[
0<\phi<1.
\]

The expected residual after \(h\) observation intervals is:

\[
\mathbb{E}[z_{t+h}\mid z_t]
=
\mu+\phi^h(z_t-\mu).
\]

The expected convergence fraction is:

\[
q(h)=1-\phi^h.
\]

The half-life is:

\[
h_{1/2}=\frac{\ln(0.5)}{\ln(\phi)}.
\]

If observations are spaced by \(\Delta t\), multiply by \(\Delta t\). If \(\phi\geq1\), there is no estimated mean reversion. If \(\phi\leq0\), the process oscillates and the usual half-life interpretation is unreliable at that sampling frequency.

## 4.3 Continuous-time OU measurement

For irregular bond observations, a continuous-time Ornstein-Uhlenbeck model is often more natural:

\[
dz_t=\kappa(\mu-z_t)dt+\sigma dW_t.
\]

The discrete transition over interval \(\Delta t\) is:

\[
z_{t+\Delta t}
=
\mu+e^{-\kappa\Delta t}(z_t-\mu)+\eta_{t+\Delta t}.
\]

The half-life is:

\[
h_{1/2}=\frac{\ln 2}{\kappa}.
\]

This model handles uneven gaps between trades better than filling every missing day with an unchanged price.

## 4.4 Mean reversion in a VECM

In a two-series error-correction model:

\[
\Delta y_{1,t}=a_1z_{t-1}+\cdots+\varepsilon_{1,t},
\]

\[
\Delta y_{2,t}=a_2z_{t-1}+\cdots+\varepsilon_{2,t},
\]

where \(z_{t-1}=y_{1,t-1}-\alpha-\beta y_{2,t-1}\).

The adjustment coefficients show which instrument closes the gap. For example:

- if only \(a_1\) is significant, bond 1 does most of the adjustment;
- if both are significant, both legs participate;
- if the rich bond tends to become richer while the cheap bond remains unchanged, the apparent equilibrium is not economically useful.

For multivariate systems, derive half-life from the fitted transition dynamics or impulse response of the cointegration residual rather than from one coefficient in isolation.

## 4.5 Direct horizon regressions

A practical alternative is to estimate convergence directly over the intended holding period:

\[
z_{t+h}-z_t=a_h+b_hz_t+\varepsilon_{t+h}.
\]

Mean reversion implies \(b_h<0\). This regression answers the economically relevant question: how much of today's deviation tends to close over the next \(h\) days?

For each horizon, report:

- estimated convergence fraction;
- confidence interval;
- out-of-sample \(R^2\);
- directional hit rate;
- realized price P&L after costs;
- probability of breaching a stop before convergence.

## 4.6 First-passage and holding-period metrics

Half-life is an average decay statistic. Traders also need path-dependent measures:

- median time to cross zero;
- median time to reach the exit band;
- probability of convergence within 20, 40, or 60 trading days;
- maximum adverse excursion before convergence;
- probability of a 2-sigma move becoming a 3-sigma move;
- fraction of signals that never converge before the maximum holding period.

These can be estimated empirically from historical signal episodes or by simulation from the fitted model.

## 4.7 Robust z-scores

A trading z-score can be defined as:

\[
Z_{i,t}
=
\frac{z_{i,t}-\widehat{\mu}_{i,t}}
{1.4826\times \operatorname{MAD}_{i,t}},
\]

where MAD is the rolling median absolute deviation. Robust scaling is less sensitive than a rolling standard deviation to credit accidents and bad marks.

The z-score should not be the only entry rule. It must be combined with the expected convergence, RPV01, and cost hurdle.

## 4.8 Measurement error and stale prices

Observed residuals can be written as:

\[
z^{\text{obs}}_{i,t}=z^*_{i,t}+\nu_{i,t},
\]

where \(z^*\) is latent fair-value deviation and \(\nu\) is quote or mark noise.

A state-space OU model can separate latent mean reversion from measurement error. This is especially valuable when some bonds trade frequently and others are marked infrequently.

Without a measurement-error model, stale prices can create either:

- artificially slow apparent mean reversion, because marks remain unchanged;
- artificial jumps, when an old mark catches up all at once.

---

# 5. From residual to expected return

The curve framework separates carry, rolldown, and relative-value convergence. A horizon-specific expected return can be written as:

\[
\mathbb{E}[R_i(h)]
=
\operatorname{Carry}_i(h)
+
\operatorname{Rolldown}_i(h)
+
q_i(h)\,z_{i,t}\,\Pi_i(T_i-h)
-
TC_i
-
FC_i
-
JL_i.
\]

Here:

- \(q_i(h)\) is the expected convergence fraction;
- \(TC_i\) is transaction cost;
- \(FC_i\) is funding and borrow cost;
- \(JL_i\) is expected jump, migration, or default loss not captured by the mean-reversion model.

The formula assumes spreads are in decimals. When \(z\) is in basis points, multiply by \(10^{-4}\).

A useful signal-to-risk score is:

\[
\operatorname{Score}_{i,t}
=
\frac{\mathbb{E}[R_i(h)]}
{\sqrt{\widehat{\operatorname{Var}}(R_i(h))}}
\times
\operatorname{Confidence}_{i,t},
\]

where the confidence term falls when the quote is stale, the equilibrium beta is unstable, or the historical relationship has frequent breaks.

---

# 6. Strategy designs

## 6.1 Bond versus own issuer curve

**Signal:** liquidity-adjusted leave-one-out residual.

\[
z_{i,t}
=
s^{PA}_{i,t}
-
\widehat{s}^{\text{issuer}}_{-i,t}(T_{i,t})
-
\widehat{\ell}_{i,t}
-
\widehat{\alpha}_i.
\]

**Trade:** buy a cheap bond and hedge with adjacent issuer bonds or issuer CDS.

**Best use case:** an issuer with several liquid, same-seniority, non-callable bonds.

**Main risk:** the cheap bond is leading an issuer repricing rather than temporarily deviating.

## 6.2 Same-issuer cointegrated pair

**Signal:** cointegration error after maturity and liquidity controls.

\[
z_t=s_{A,t}-\alpha-\beta s_{B,t}-g(T_A,T_B)-\gamma^\top\Delta L_t.
\]

**Trade:** long the cheap leg, short the rich leg, with RPV01-adjusted notionals.

**Main risk:** bond-specific legal, covenant, recovery, or technical differences create a permanent basis.

## 6.3 Three-bond butterfly

Use three bonds from the same issuer and estimate a stationary combination:

\[
z_t=w_1s_{1,t}+w_2s_{2,t}+w_3s_{3,t}.
\]

Choose weights to neutralize parallel spread and preferably slope, leaving curvature exposure. A Johansen model or constrained mean-reverting portfolio method can generate candidate weights.

## 6.4 Issuer versus peer curve

Estimate an issuer-level deviation from a peer or sector curve:

\[
z_t=s^{\text{issuer}}_t(T)-\alpha-\beta s^{\text{peer}}_t(T).
\]

Trade an issuer basket against a matched peer basket. This is less issue-specific and should use fundamental and regime filters.

## 6.5 Rating compression and decompression

Construct a relative-rating series at a constant tenor, for example:

\[
z_t=\log s^{BB}_t(5y)-\beta\log s^{A}_t(5y).
\]

Trade deviations from the long-run rating relationship. Use sector-specific curves and control for market stress because rating gaps can trend for long periods.


## 6.6 Curve-factor momentum

The fitted spread curve can also support a **continuation** strategy rather than a convergence strategy. For issuer, sector, or rating group \(g\), evaluate the fitted par-adjusted spread on a fixed maturity grid:

\[
y_{g,t}
=
\begin{bmatrix}
\widehat s_{g,t}(2y)&
\widehat s_{g,t}(3y)&
\widehat s_{g,t}(5y)&
\widehat s_{g,t}(7y)&
\widehat s_{g,t}(10y)
\end{bmatrix}^{\top}.
\]

Run a rolling, point-in-time factor model on changes in these **constant-maturity nodes**, not on raw spreads of ageing bonds:

\[
\Delta y_{g,t}=L_{g,t}f_{g,t}+\epsilon_{g,t}.
\]

The first factors will often resemble level, slope, and curvature, but their interpretation must be verified from the estimated loadings. Define factor momentum over lookback \(L\) as

\[
M^{(k)}_{g,t}(L)=\sum_{j=1}^{L}\omega_j f^{(k)}_{g,t-j}.
\]

A slope-momentum trade takes a steepener or flattener position whose exposure to the level factor, rates DV01, and unwanted curve factors is neutralized. A curvature-momentum trade uses a butterfly package. This strategy is a separate alpha sleeve from residual convergence: a large residual should not automatically be faded when the corresponding curve factor is exhibiting statistically stable continuation.

## 6.7 Slope-to-level spillover

A change in curve shape may lead an eventual repricing of the entire issuer or sector. Test the predictive regression

\[
\Delta f^{(1)}_{g,t+h}
=
\alpha_h+\beta_h M^{(2)}_{g,t}(L)+u_{g,t+h},
\]

where factor 1 is the level factor and factor 2 is the slope factor after sign alignment. If \(\beta_h\) is stable out of sample, the signal can be traded through a duration- and rates-hedged issuer basket, or used as a veto on a bond-level convergence trade. It is most relevant for issuer-versus-peer and rating compression strategies, where a persistent curve-shape move may be early evidence of a broad credit repricing.

## 6.8 Sentiment-conditioned residual convergence

Issuer news and sentiment should not normally be added linearly to a spread residual. Their stronger role is to estimate whether the observed deviation is a technical dislocation or an information-driven change in equilibrium.

For a prospective trade, define directionally aligned sentiment as

\[
A_{i,t}=\operatorname{sign}(z_{i,t})S_{\operatorname{issuer}(i),t},
\]

so positive \(A\) supports the proposed convergence direction. Combine this with excess news volume, issuer-wide spread breadth, CDS moves, equity gaps, and liquidity deterioration to estimate

\[
p^{\mathrm{conv}}_{i,t}
=
\Pr(M_t=\mathrm{normal\ convergence}\mid\mathcal F_t).
\]

Then shrink the convergence forecast rather than shifting fair value mechanically:

\[
q^*_{i,t}(h)=p^{\mathrm{conv}}_{i,t}\,q_{i,t}(h),
\qquad
\mu^{RV,*}_{i,t}(h)=p^{\mathrm{conv}}_{i,t}\,\mu^{RV}_{i,t}(h).
\]

This extension is most valuable for bond-versus-issuer-curve, same-issuer pair, and issuer-versus-peer trades. A high volume of novel negative credit news should suppress a long-cheap convergence trade even when its historical z-score is extreme.

## 6.9 Calendar and technical execution overlay

Calendar effects should first be treated as a source of measurement and execution bias, and only later as independent alpha. Relevant credit events include:

- month-end and index rebalancing;
- quarter-end dealer balance-sheet constraints;
- new-issue pricing and settlement;
- coupon and ex-coupon dates;
- benchmark-roll and CDS-roll dates;
- predictable time-of-day variation in RFQ depth and bid-offer.

Estimate calendar effects on residuals, quote dispersion, fill probability, and implementation shortfall. De-seasonalize the residual when the effect is persistent, and schedule execution when expected cost is lower. This overlay applies to every strategy, but it is likely to be most useful for new-issue concession, cash-CDS basis, and liquid index/CDS implementations.

---

# 7. Entry, sizing, and exit rules

## 7.1 Entry

Enter only when all of the following hold:

1. the equilibrium relationship passes stability checks;
2. the residual is large relative to its robust history;
3. expected convergence P&L exceeds round-trip costs and financing;
4. the expected half-life is shorter than the maximum holding period;
5. the bond is tradable at the intended size;
6. no structural-break or issuer-deterioration flag is active;
7. the relationship ranks sufficiently highly on a current mean-reversion-propensity screen;
8. curve-factor momentum and news-state filters do not indicate that the deviation is more likely to continue than converge.

A cost-aware condition is:

\[
q_i(h)|z_{i,t}|\Pi_i(T_i-h)
>
TC_i+FC_i+\text{risk buffer}.
\]

## 7.2 Position sizing

Size on forecast risk, not z-score alone:

\[
w_i
\propto
\frac{\mathbb{E}[R_i(h)]}
{\widehat{\operatorname{Var}}(R_i(h))}
\times
\operatorname{LiquidityMultiplier}_i.
\]

Impose hard limits on issuer, sector, rating, country, maturity, jump-to-default, gross exposure, and turnover.

## 7.3 Exit

Possible exits include:

- residual reaches its estimated mean;
- residual enters a neutral band;
- target fraction of convergence is achieved;
- maximum holding period is reached;
- equilibrium beta or mean-reversion speed breaks;
- liquidity deteriorates materially;
- issuer-level residuals widen across the entire capital structure;
- borrow is recalled or financing becomes uneconomic.

Use hysteresis: the entry threshold should be wider than the exit threshold to avoid excessive turnover.

## 7.4 Stop logic

A fixed z-score stop is not enough. Stops should distinguish between:

- a larger but still technical dislocation;
- a structural change in issuer value;
- a bad or stale observation;
- a financing or borrow problem.

A practical rule is to suspend convergence assumptions when several independent indicators agree that the equilibrium has shifted.

---

# 8. Structural-break and regime controls

Issuer relative value often mean-reverts in normal conditions but can exhibit momentum when new credit information arrives. The model should therefore allow at least two states:

\[
\text{normal convergence regime}
\quad\text{and}\quad
\text{fundamental repricing regime}.
\]

Useful break indicators include:

- several bonds of the same issuer widening together;
- issuer CDS and equity confirming the move;
- a sudden change in fitted issuer-curve parameters;
- a jump in residual volatility;
- a change-point or CUSUM alarm;
- a collapse in liquidity or quote depth;
- a rating, outlook, covenant, or capital-structure event.

During a break regime:

- set expected convergence \(q(h)\) close to zero;
- reduce or close positions;
- do not repeatedly buy a bond merely because its residual keeps becoming more positive.


A practical implementation should use two information speeds. A fast state responds to spread volatility, cross-bond breadth, quote dispersion, equity and CDS gaps, and market liquidity. A slower state uses macro and media sentiment to identify persistent themes. Let \(p_t(m)\) be the filtered probability of regime \(m\). The portfolio covariance and convergence forecast can then be blended as

\[
\Sigma_t=\sum_m p_t(m)\Sigma^{(m)}_t,
\qquad
q_i^*(h)=q_i(h)\,p_t(\mathrm{normal}).
\]

This is preferable to using a single hard risk-on/risk-off label because the transition itself is economically important and uncertain.

---

# 9. Backtest design

## 9.1 Point-in-time requirements

The historical test must use information available at each date:

- historical ratings and outlooks;
- historical amount outstanding;
- issue eligibility and call status;
- historical index membership;
- executable or realistically marked bid and offer;
- historical borrow and financing assumptions;
- curve constituents available on that date.

Avoid survivorship bias by retaining matured, called, defaulted, and downgraded bonds in the historical universe.

## 9.2 Avoiding look-ahead bias

At each date:

1. fit the curve using data known on that date;
2. estimate liquidity models using only the past;
3. estimate cointegration beta on an expanding or rolling window ending before the signal date;
4. estimate mean-reversion speed without future observations;
5. trade at the next realistically executable price.

## 9.3 Overlapping observations

Horizon-return regressions create overlapping outcomes. Use appropriate uncertainty estimates and separate model selection from final performance evaluation.

## 9.4 Multiple testing

Testing thousands of bond pairs will produce false discoveries. Control this by:

- requiring economic similarity before statistical testing;
- reserving a true holdout period;
- using false-discovery controls;
- penalizing unstable relationships;
- preferring repeated evidence across regimes to one very low in-sample p-value.


For models selected from a parameter grid, also report combinatorially symmetric cross-validation probability of backtest overfitting, a probabilistic or deflated Sharpe statistic, and performance across neighboring parameter values. The preferred model should occupy a broad region of acceptable net performance rather than be the isolated best cell in a search grid. Use stationary or block bootstrap methods when observations are serially dependent, and monitor live performance against pre-specified out-of-sample projection bands.

## 9.5 Essential performance attribution

Report P&L separately for:

- carry;
- rolldown;
- RV convergence;
- curve and beta hedges;
- transaction costs;
- financing and borrow;
- defaults and migration;
- stale-price corrections.

A strategy that appears profitable only because of carry is not necessarily a successful convergence strategy.

---

# 10. Recommended first implementation

The most defensible first production version is:

## Universe

- same issuer;
- same currency;
- same seniority and security class;
- non-callable or option-adjusted instruments;
- minimum issue size and trading activity;
- at least three useful curve observations for hedging.

## Signal construction

1. Compute par-adjusted spreads and RPV01.
2. Fit a leave-one-out issuer curve.
3. Calculate raw residual \(e_{i,t}\).
4. Remove persistent bond effect and estimated liquidity premium.
5. Remove common issuer residual to isolate issue-specific value.
6. Test the resulting residual for stationarity.
7. If already stationary, estimate AR/OU convergence.
8. If spread levels are non-stationary, estimate bond-versus-curve or pair cointegration and use the cointegration error.

## Forecast

Estimate:

\[
q_i(h)=1-e^{-\widehat{\kappa}_ih}
\]

and calculate expected convergence P&L using future RPV01.

## Portfolio

- long cheap issues;
- short rich issues or hedge with adjacent bonds/CDS;
- neutralize rates DV01 and major credit factors;
- size by expected return over forecast variance;
- impose liquidity and jump-to-default limits.

## Entry standard

Require both statistical and economic significance:

- robust residual threshold;
- stable convergence estimate;
- expected net return above a cost and model-risk hurdle.


## Phase-two extensions

Once the first implementation is stable, add the adjacent-research ideas in this order:

1. a cross-sectional mean-reversion-propensity screen and robust lookback-horizon maps;
2. rolling factors on constant-maturity fitted curve nodes, with explicit loading alignment;
3. issuer news volume and sentiment as a convergence-probability gate;
4. regime-dependent factor covariance at the underlying bond and hedge-instrument level;
5. calendar and execution-cost overlays.

This sequence adds the least data-intensive and most directly testable controls first. It avoids making the initial production system dependent on proprietary news data or a high-dimensional latent-state model.

---

# 11. Research pseudocode

```text
for each date t:
    universe_t = point_in_time_eligible_bonds(t)

    liquidity_features_t = build_bond_level_liquidity_features(universe_t)
    liquidity_weights_t = measurement_quality_weights(liquidity_features_t)

    for each issuer or sector group:
        curve_t = fit_survival_curve(
            bonds=group,
            weights=liquidity_weights_t,
            robust_loss=True
        )

        for each bond i in group:
            curve_loo_t = fit_curve_without_bond_i(group, i)
            spread_residual[i,t] = par_adjusted_spread[i,t] \
                                   - curve_loo_t(remaining_maturity[i,t])

    liquidity_premium_t = liquidity_model.predict(liquidity_features_t)
    issue_effect_t = historical_shrunk_issue_effects(t)
    issuer_common_t = cross_sectional_issuer_component(spread_residual[:,t])

    trading_residual[:,t] = spread_residual[:,t] \
                            - liquidity_premium_t \
                            - issue_effect_t \
                            - issuer_common_t

periodically:
    for each economically valid candidate:
        diagnose_integration_order(candidate_series)

        if residual_is_stationary:
            fit_AR_or_OU_model()
        elif levels_are_I1_and_combination_is_stationary:
            fit_cointegration_and_error_correction_model()
        else:
            reject_candidate()

        estimate_parameter_stability()
        estimate_convergence_by_horizon()
        estimate_transaction_cost_and_borrow()

for each signal date:
    expected_return = carry + rolldown + expected_RV_convergence \
                      - transaction_cost - financing - jump_loss

    optimize_portfolio(
        expected_return,
        covariance,
        DV01_constraints,
        CS01_constraints,
        issuer_limits,
        liquidity_limits,
        turnover_penalty
    )
```

---

# 12. Minimum validation dashboard

For every live signal, display:

| Item | What to show |
|---|---|
| Raw relative value | par-adjusted spread residual and price-equivalent residual |
| Liquidity | bid-offer, quote age, volume, issue size, borrow status |
| Equilibrium | cointegration beta or reference-curve beta |
| Mean reversion | AR coefficient, OU kappa, half-life, convergence fraction |
| Stability | rolling beta, rolling half-life, break probability |
| Economics | carry, rolldown, expected convergence, costs, net expected return |
| Risk | rates DV01, CS01, jump-to-default, sector and issuer exposure |
| Trade path | entry, target, stop, maximum holding period |

---

# 13. Interpretation guide

## A positive residual is most attractive when:

- only one issue is cheap, rather than the whole issuer;
- the bond is liquid enough to enter and exit;
- the residual is above its own persistent liquidity-adjusted baseline;
- a stable equilibrium relationship exists;
- half-life is short relative to the holding horizon;
- expected convergence exceeds all costs;
- there is no evidence of a structural issuer break.

## A positive residual should be treated cautiously when:

- every bond of the issuer is widening;
- the bond is stale or scarcely traded;
- the residual has a persistent bond fixed effect;
- the estimated beta or mean is unstable;
- the half-life is longer than the practical holding period;
- the short hedge is unavailable;
- the apparent cheapness is explained by legal, recovery, or structural differences.

---

# 14. Bottom line

Liquidity is primarily a **bond-level, time-varying input**, but it should be estimated hierarchically and used in curve fitting, fair-value adjustment, cost estimation, sizing, and execution.

Cointegration belongs at the **equilibrium layer**. The cleanest implementations are bond-versus-reference-curve, same-issuer pair, and issuer-versus-peer-curve models. It should be used only when the underlying level series are non-stationary and their combination is stationary. Stationary curve residuals should instead be modeled directly.

Mean reversion should be measured with more than a unit-root p-value. The main production statistics are:

- convergence fraction over the intended holding horizon;
- AR or OU half-life;
- VECM adjustment dynamics;
- first-passage and adverse-excursion behavior;
- parameter stability;
- realized out-of-sample P&L after liquidity and financing costs.

The strategy becomes credible only when a statistically estimated convergence forecast is converted into an expected price return through RPV01 and then compared with executable costs and credit-event risk.

---

# Reference framework

Richard J. Martin, *The Credit Spread Curve I: Fundamental Concepts, Fitting, Par-Adjusted Spread, and Expected Return*, April 2024. The framework motivates survival-curve fitting, par-adjusted spread, RPV01-based relative value, and the separation of carry, rolldown, and RV.

---

# 15. Critical review: flexible least squares for statistical arbitrage

## 15.1 Paper and verdict

This section evaluates:

> Giovanni Montana, Kostas Triantafyllopoulos, and Theodoros Tsagaris, *Flexible Least Squares for Temporal Data Mining and Statistical Arbitrage*, arXiv:0709.3884; subsequently published in *Expert Systems with Applications* 36(2), 2819–2830 (2009).

**Verdict:** the paper adds a useful **online dynamic-regression layer**, but it does not establish cointegration, does not measure mean reversion rigorously, and does not provide sufficiently clean empirical evidence to validate a production strategy. It should be incorporated as a method for **time-varying equilibrium betas, hedge ratios, and model uncertainty**, not as proof that curve residuals will converge.

| Question | Assessment |
|---|---|
| Does it improve credit valuation or curve construction? | No. It contains no survival pricing, recovery treatment, RPV01, or par-adjusted spread. |
| Does it help estimate time-varying relationships? | Yes. This is its strongest contribution. |
| Does it add cointegration methodology? | Very little. Cointegration is motivational rather than implemented. |
| Does it measure mean reversion? | No. Its trading rule assumes reversal from the sign of a residual. |
| Does it help with bond-level liquidity? | Indirectly. A generalized state-space version can encode liquidity as observation uncertainty. |
| Is its trading backtest persuasive for credit? | No. It is an equity-index-futures experiment with material design limitations. |
| Should it be used? | Yes, as a component inside the framework, with substantial modifications. |

## 15.2 What the paper actually contributes

The paper considers a time-varying regression:

\[
y_t=x_t^{\top}\beta_t+\varepsilon_t,
\]

where the coefficient path is allowed to move gradually. Flexible least squares estimates the full path by solving:

\[
\min_{\beta_{1:T}}
\sum_{t=1}^{T}(y_t-x_t^{\top}\beta_t)^2
+
\mu\sum_{t=1}^{T-1}\|\beta_{t+1}-\beta_t\|^2.
\]

The first term rewards fit and the second penalizes rapid coefficient movement. A large \(\mu\) produces nearly static coefficients; a small \(\mu\) allows faster adaptation.

The main methodological observation is that this recursion is algebraically equivalent to a Kalman-filter model of the form:

\[
\beta_{t+1}=\beta_t+\omega_t,
\qquad
 y_t=x_t^{\top}\beta_t+\varepsilon_t,
\]

with coefficient-process covariance proportional to \(\mu^{-1}I\), after normalizing the observation variance. This brings three useful features:

1. real-time updating without repeatedly refitting a rolling OLS model;
2. a natural interpretation of the smoothness parameter as coefficient process noise;
3. an estimated covariance matrix for the dynamic coefficients and forecast errors.

The paper also applies incremental principal-components analysis to compress hundreds of explanatory return streams before running the dynamic regression.

## 15.3 The part that genuinely adds to the spread-curve framework

### Dynamic spread betas

The existing curve framework gives an economically meaningful fair-value anchor. Flexible least squares can make the relationship between a bond and that anchor time-varying:

\[
s^{PA}_{i,t}
=
\alpha_{i,t}
+
\beta^{\text{issuer}}_{i,t}\widehat{s}^{\text{issuer}}_{-i,t}(T_{i,t})
+
\beta^{\text{sector}}_{i,t}s^{\text{sector}}_t(T_{i,t})
+
\gamma_{i,t}^{\top}L_{i,t}
+
z_{i,t}.
\]

A static restriction \(\beta=1\) is often economically attractive, but it may be too rigid. A bond can have a changing sensitivity to issuer, sector, rating, sovereign, or market-wide spread moves. A slow state-space beta is a disciplined way to allow that change without using arbitrary rolling windows.

### Dynamic hedge ratios

For same-issuer pairs, issuer-versus-sector trades, and multi-bond baskets, the hedge ratio need not be constant. The method can update a statistical spread hedge online. The statistical coefficient still needs to be converted into a tradable face-notional hedge through RPV01 and then adjusted for rates DV01, curve exposure, and jump-to-default.

### Uncertainty-aware signals

The most useful Kalman-filter output is not merely a fitted beta. It is the **one-step-ahead innovation**:

\[
v_{i,t}
=
 y_{i,t}-x_{i,t}^{\top}\widehat{\beta}_{i,t|t-1},
\]

with forecast variance:

\[
F_{i,t}
=
 x_{i,t}^{\top}P_{i,t|t-1}x_{i,t}+R_{i,t}.
\]

The uncertainty-adjusted signal is:

\[
Z^{\text{innovation}}_{i,t}
=
\frac{v_{i,t}}{\sqrt{F_{i,t}}}.
\]

This is preferable to a raw rolling z-score because it accounts for uncertainty in both the equilibrium coefficients and the observation.

### A natural role for per-bond liquidity

For bonds, the observation variance should vary by bond and date:

\[
R_{i,t}
=
g(\text{bid-offer}_{i,t},
\text{quote age}_{i,t},
\text{trade count}_{i,t},
\text{quote dispersion}_{i,t},
\text{dealer count}_{i,t}).
\]

A stale or illiquid bond receives a large \(R_{i,t}\). The Kalman gain then falls, so the model reacts less to a noisy mark. A liquid bond receives a smaller \(R_{i,t}\), so new information receives more weight. This provides a rigorous implementation of the earlier conclusion that liquidity is measured primarily on a bond-by-date basis.

## 15.4 What the paper does not add

### It does not implement cointegration

The paper discusses pairs trading and mentions cointegration, but its empirical model is fitted to **daily returns**, not non-stationary spread or price levels. The residual:

\[
s_t=a_t-r_t^{\top}\beta_t
\]

is therefore a contemporaneous unexplained return, not a demonstrated cointegrating error. No Engle–Granger, Johansen, or error-correction model is estimated.

Consequently, flexible least squares should not replace the cointegration workflow. A dynamic beta can be used inside a dynamic equilibrium model, but cointegration still requires evidence that the equilibrium error is stable and economically meaningful.

### It does not estimate mean reversion

The trading rule is essentially:

\[
\text{position}_{t}=-\operatorname{sign}(s_t).
\]

This assumes that a positive residual will be followed by a negative target return and vice versa. The paper does not estimate an AR coefficient, OU speed, half-life, expected convergence fraction, first-passage time, or probability of convergence. The authors explicitly note that formal mean-reversion tests and more realistic trading rules are left for future work.

For the credit framework, the residual dynamics must remain explicit:

\[
z_{i,t}
=
\mu_i+\phi_{i,t}(z_{i,t-1}-\mu_i)+\eta_{i,t},
\qquad |\phi_{i,t}|<1,
\]

or in continuous time:

\[
dz_{i,t}=\kappa_{i,t}(\mu_{i,t}-z_{i,t})dt+\sigma_{i,t}dW_t.
\]

The follow-up paper by Triantafyllopoulos and Montana, *Dynamic Modeling of Mean-Reverting Spreads for Statistical Arbitrage* (arXiv:0808.1710), is more directly relevant here because it models a time-varying AR process and monitors whether the local autoregressive coefficient remains inside the unit circle. Even that paper does not solve credit valuation, bond liquidity, or trade execution.

### It does not construct a tradable neutral package

The paper uses the constituent returns to estimate an artificial S&P 500 futures return, but the backtest trades only the futures contract. It does not buy or sell the explanatory basket. Thus the implementation is a directional residual-reversal strategy, not a demonstrated self-financing market-neutral arbitrage.

For credit, this distinction is critical. A cheap-bond signal must be paired with an actual hedge—adjacent issuer bonds, CDS, a peer basket, or explicit factor hedges—or the portfolio remains exposed to issuer and market repricing.

## 15.5 Critical assessment of the empirical evidence

The backtest is useful as an illustration of the algorithm, but it is not strong strategy evidence.

### Ex-post universe and survivorship bias

The paper takes the S&P 500 constituent list as of March 2007 and chooses the 432 stocks with complete historical data over 1997–2005. This uses future membership and survival information to construct the historical predictor set. Firms removed from the index, merged, failed, or lacking a complete history are excluded. The resulting feature universe is not point-in-time.

A credit implementation must instead retain defaulted, called, downgraded, matured, and delisted bonds and use only instruments available on each historical date.

### Parameter selection is not cleanly nested out of sample

The paper examines a grid of smoothness values and highlights the value that performs best over the reported experiment. Principal components receive a training period, but the strategy and tuning choice are not evaluated through a fully nested walk-forward process with a final untouched holdout.

For production research, the coefficient process variance, residual dynamics, entry threshold, and holding horizon should all be selected inside the training loop and evaluated on a later untouched period.

### Gross returns and omitted costs

The reported results are gross and assume negligible transaction costs. The position is always approximately full long or full short; when the residual sign changes, the system can reverse from one extreme to the other. Even if futures are inexpensive, this assumption is unsuitable for corporate bonds, where bid-offer, market impact, borrow, financing, and delayed execution dominate many apparent residuals.

### The sign rule ignores signal strength

An arbitrarily small positive residual receives the same full short position as a very large positive residual. Forecast uncertainty and expected economic convergence do not affect sizing. A production rule should trade only when expected RPV01-weighted convergence exceeds all costs:

\[
(1-\widehat{\phi}_{i,t}^{h})
|z_{i,t}|\Pi_i(T_i-h)
>
TC_{i,t}+FC_{i,t}+\text{model-risk buffer}.
\]

### Contemporaneous returns are not a long-run equilibrium

The model explains the current futures return using current constituent returns. Its residual may contain short-horizon timing, settlement, roll, or data-synchronization effects. The paper does not document a detailed synchronization test between the Bloomberg futures series and Yahoo equity closes. This does not invalidate the algorithmic illustration, but it weakens any interpretation as a general long-run statistical-arbitrage relation.

### Incremental PCA is not necessarily the right factor model

Principal components maximize predictor variance; they do not necessarily maximize fair-value relevance, mean reversion, tradability, or P&L. For credit, economically defined factors—issuer level, curve slope, curve curvature, sector, rating, country, liquidity, and market spread—should be the primary regressors. Online PCA can be useful as a secondary residual-risk model or to discover omitted common factors.

## 15.6 The principal modeling danger: adaptive beta can absorb the alpha

A flexible model can react to a temporary dislocation in two ways:

1. label it a residual that should mean-revert; or
2. move the equilibrium beta or intercept so the dislocation becomes the new fair value.

If coefficient process noise is too large, the model adapts immediately and erases the trading signal. If it is too small, the model treats genuine regime change as temporary mispricing. This is an identification problem, not merely a tuning problem.

The remedy is to impose two timescales:

- **slow equilibrium state:** issuer/sector betas and persistent liquidity premium;
- **faster residual state:** temporary issue-specific dislocation.

A suitable model is:

\[
\begin{aligned}
s^{PA}_{i,t}
&=x_{i,t}^{\top}\beta_{i,t}+z_{i,t}+\nu_{i,t},\\
\beta_{i,t}
&=\beta_{i,t-1}+u_{i,t},
\qquad u_{i,t}\sim(0,Q_{\beta,i,t}),\\
z_{i,t}
&=\mu_{i,t}+\phi_{i,t}(z_{i,t-1}-\mu_{i,t})+\eta_{i,t},\\
\nu_{i,t}
&\sim(0,R_{i,t}).
\end{aligned}
\]

Require \(Q_{\beta}\) to be small relative to the residual innovation variance, and validate the separation through simulation and out-of-sample attribution.

## 15.7 How to combine it with cointegration

Flexible least squares alone is not a cointegration model. A defensible dynamic error-correction specification is:

\[
q_{t-1}
=
 y_{t-1}-\alpha_{t-1}-\beta_{t-1}x_{t-1},
\]

\[
\Delta y_t
=
\lambda_t q_{t-1}
+
\Gamma_t^{\top}\Delta x_t
+
\varepsilon_t,
\qquad \lambda_t<0,
\]

with slow state equations for \(\alpha_t\), \(\beta_t\), and possibly \(\lambda_t\).

The workflow should be:

1. select relationships on economic grounds;
2. establish static or slowly varying cointegration in a training sample;
3. estimate the dynamic error-correction model recursively;
4. monitor beta drift, adjustment speed, residual variance, and break probability;
5. suspend trading when the posterior evidence for \(\lambda_t<0\) or \(|\phi_t|<1\) weakens.

Standard residual-based cointegration p-values do not retain their usual interpretation after freely estimating a rapidly changing beta. Dynamic beta must therefore be tightly regularized and validated with bootstrap or out-of-sample convergence diagnostics.

## 15.8 Recommended production adaptation

Use the paper's idea in the following restricted form:

### Fair-value state

\[
y_{i,t}=s^{PA}_{i,t},
\]

\[
x_{i,t}
=
\begin{bmatrix}
1,
\widehat{s}^{\text{issuer}}_{-i,t}(T_i),
s^{\text{sector/rating}}_t(T_i),
s^{\text{market}}_t,
L_{i,t}
\end{bmatrix}^{\top}.
\]

### State evolution

- allow the intercept and major spread betas to evolve slowly;
- use structured process covariance, not \(qI\);
- allow issuer, sector, and liquidity coefficients to have different speeds;
- increase process noise only after confirmed change-point evidence.

### Observation uncertainty

Set bond-date measurement variance from liquidity and staleness. Do not carry stale marks forward as if they were fresh observations.

### Signal

Use the pre-update standardized innovation or the filtered latent residual, not the post-update fitted error:

\[
Z_{i,t}=\frac{v_{i,t}}{\sqrt{F_{i,t}}}.
\]

### Mean-reversion forecast

Estimate \(\phi_{i,t}\) or \(\kappa_{i,t}\) separately and convert the forecast into price P&L using RPV01.

### Trade construction

Trade the target bond together with an executable hedge package. Constrain rates DV01, credit level, curve slope, issuer, sector, and jump-to-default exposure.

### Validation

Compare at least four models:

1. static beta plus stationary residual;
2. rolling OLS beta;
3. FLS/Kalman dynamic beta;
4. dynamic beta plus explicit AR/OU residual state.

The fourth model is theoretically most complete, but it should be used only if it improves net out-of-sample convergence P&L and parameter stability.

## 15.9 Final assessment

The paper is worth adding to the research document because it fills a real gap: **how to update relative-value relationships online when hedge ratios drift**. Its most useful translation to credit is a liquidity-aware Kalman filter with slow time-varying spread betas and innovation uncertainty.

It should not change the core strategy hierarchy. The survival curve and par-adjusted spread remain the valuation layer; cointegration or stationary residual modeling remains the equilibrium layer; AR/OU or error-correction dynamics remain the mean-reversion layer; and RPV01, costs, financing, and jump risk remain the portfolio layer.

The paper's empirical trading result should be treated as an algorithm demonstration rather than evidence that the proposed signal is a durable arbitrage. The method adds **estimation machinery**, not an economic reason for convergence.

## Additional references for this section

- Montana, G., Triantafyllopoulos, K., and Tsagaris, T. (2009), *Flexible Least Squares for Temporal Data Mining and Statistical Arbitrage*, *Expert Systems with Applications*, 36(2), 2819–2830; arXiv:0709.3884.
- Triantafyllopoulos, K. and Montana, G. (2011), *Dynamic Modeling of Mean-Reverting Spreads for Statistical Arbitrage*, *Computational Management Science*, 8, 23–49; arXiv:0808.1710.

---


# 16. Critical review of the adjacent strategy papers

## 16.1 Executive verdict

The seven Deutsche Bank papers add useful ideas, but not as a single package and not with equal relevance to cash-credit spread curves. Their most valuable contribution is **not** evidence that corporate-bond residuals should be traded intraday. The accretive ideas are:

1. decompose fitted constant-maturity curves into dynamic level, slope, and curvature factors;
2. allow curve-factor continuation and cross-factor spillover to coexist with residual convergence;
3. rotate capital toward relationships that are currently demonstrably mean-reverting;
4. use issuer news and sentiment as a structural-break and convergence-confidence filter, not as standalone alpha;
5. strengthen model-selection, cost, and live-divergence tests;
6. estimate risk at the underlying bond and hedge-instrument level with factor shrinkage and liquidity-aware constraints.

The direct transferability ranking is:

| Rank | Paper or theme | Net contribution to this framework |
|---:|---|---|
| 1 | *Speeding Into the Curve* | High: dynamic curve factors, factor-neutral trade design, momentum, and slope-to-level spillover |
| 2 | *Gearing into Reverse* | High: cross-sectional rotation toward current mean-reverters and separate eligibility from entry timing |
| 3 | *News-based Alphas for Cash Equity Portfolios* | High as a conditional filter: news volume and sentiment improve reversion more plausibly than standalone news alpha |
| 4 | *Trading the Clock* | Medium-high: probability of overfitting, Sharpe significance, cost/turnover control, and live divergence monitoring |
| 5 | *Catching the Sentiment Waves* | Medium-high: fast/slow regimes, transient risk factors, and regime-dependent covariance |
| 6 | *Catching the Beat* | Medium: non-parametric lookback-horizon maps, FDR control, robust parameter regions, and abstention |
| 7 | *Protect, Diversify or Track Your Core* | Medium: optimize underlying asset exposures directly; incremental because the existing optimizer already does much of this |

The papers should therefore lead to **new filters, factor sleeves, and validation controls**, not a replacement of the survival-curve, par-adjusted-spread, RPV01, liquidity, and expected-return architecture.

## 16.2 Adoption matrix

| Paper | Adopt | Adapt for credit | Do not import literally | Most accretive strategy |
|---|---|---|---|---|
| *Speeding Into the Curve* | Rolling curve factors; factor-neutral weights; momentum and spillover tests; tranching | Run on fitted constant-maturity par-spread nodes; align factor signs and rotations; include measurement uncertainty | Commodity storage rationale; PCA on raw ageing bonds; use of full-sample descriptive loadings in production | Curve-factor momentum, butterfly, issuer-versus-peer, rating compression |
| *Gearing into Reverse* | Variance-ratio diagnostics; cross-sectional rotation; separate selection and timing | Penalize stale marks and credit-event risk; use daily/weekly rather than five-minute cash-bond data | Low volatility as unconditional evidence of reversion; symmetric stops; drawdown targeting as the core risk engine | Bond-versus-curve, same-issuer pair, butterfly |
| *News-based Alphas* | Excess news volume; directionally aligned sentiment; dynamic out-of-sample weighting | Use issuer-level, credit-specific topics and novelty filters; gate convergence probability | Standalone high-turnover news alpha; direct linear mixing of sentiment with spreads | All convergence strategies, especially issuer-specific RV |
| *Catching the Sentiment Waves* | Slow sentiment regime; transient themes; regime covariance; factor risk contribution | Orthogonalize to credit, rates, equity, CDS, and liquidity factors; blend regime probabilities | Treating sentiment factors as independent by assumption; relying on illustrative themes as proof of alpha | Portfolio risk, issuer-versus-peer, rating compression |
| *Catching the Beat* | Rank-based lag/horizon maps; multiple-testing control; broad robust regions | Apply to residual and factor changes at daily/weekly frequency; require after-cost persistence | Intraday cash-bond application; permissive significance thresholds; isolated best-Sharpe selection | Mean-reversion horizon selection and liquid CDS/index overlays |
| *Trading the Clock* | PBO/CSCV; Sharpe p-values; cost surfaces; divergence bands | Add purging/embargo for overlapping credit horizons; model RFQ and calendar costs | Treating seasonality as generic cash-bond alpha; CPPI/HRP as automatic portfolio defaults | Research validation and execution across all strategies |
| *Protect, Diversify or Track Your Core* | Position-level covariance and exposure constraints | Use factor covariance plus idiosyncratic and measurement-error variance | Raw sample covariance of stale bond returns; unconstrained minimum-correlation portfolios | Aggregate portfolio and protection overlay |

## 16.3 Accretive idea 1: dynamic factors on fitted constant-maturity curves

### Why it adds something

The existing framework prices and residualizes individual bonds well, but its principal dynamic model is attached to a bond, pair, or residual. The curve-momentum paper adds a complementary representation: model the movement of the **entire fitted curve** through a small number of factors, then trade continuation or spillover in those factors.

The correct credit implementation begins with the curve already produced by the survival model. For group \(g\), build a point-in-time node vector

\[
y_{g,t}
=\left[
\widehat s^{PA}_{g,t}(\tau_1),\ldots,
\widehat s^{PA}_{g,t}(\tau_J)
\right]^{\top},
\]

where the maturities \(\tau_j\) are fixed. Standardize changes by a diagonal volatility or measurement-error matrix \(D_{g,t}\):

\[
\widetilde{\Delta y}_{g,t}=D_{g,t}^{-1/2}\left(\Delta y_{g,t}-\widehat m_{g,t}\right).
\]

Estimate, using only the rolling historical window,

\[
\widetilde{\Delta y}_{g,t}=L_{g,t}f_{g,t}+\epsilon_{g,t}.
\]

In credit, factor stability is not automatic. Sparse curve observations, rating migration, changing bond eligibility, and curve-model error can rotate the estimated loadings. Align consecutive loading matrices by solving an orthogonal Procrustes problem:

\[
R_t^*=\arg\min_{R^{\top}R=I}\|L_{g,t}R-L_{g,t-1}\|_F,
\qquad
L^{aligned}_{g,t}=L_{g,t}R_t^*.
\]

Then impose economic sign conventions, such as positive average loading for the level factor. Without this step, apparent factor momentum can be an artifact of sign flips or factor swapping.

### How it changes the strategies

- **Three-bond butterfly:** use PC3 or a constrained curvature factor to define weights and neutralize PC1 and PC2, instead of relying only on an ad hoc three-bond spread.
- **Issuer-versus-peer:** compare issuer and peer factor scores, or hedge issuer level and slope exposures explicitly.
- **Rating compression:** trade factorized rating-curve gaps at fixed tenors while neutralizing common market level.
- **New curve-factor momentum sleeve:** trade continuation in slope or curvature using packages with explicit PC1, rates-DV01, and liquidity constraints.
- **Bond-versus-curve convergence:** use factor momentum as a veto. A bond that appears cheap while its issuer's slope and level factors are continuing to deteriorate is less likely to be a clean convergence trade.

### Critical limitations

The paper's economic narrative is based on commodity inventory and storage. Credit has different mechanisms: funding pressure, refinancing risk, dealer balance sheets, migration expectations, and investor segmentation. Only the **statistical architecture** transfers. Also, the paper reports very high variance concentration for commodity curves and notes similarity to rates and credit; the number of useful credit factors must be re-estimated on the actual fitted curves rather than assumed to be three.

## 16.4 Accretive idea 2: rotate toward current mean-reverters

### Why it adds something

The current framework estimates stationarity, half-life, and direct-horizon convergence for each candidate. The reversal paper contributes an additional portfolio decision: **do not allocate equally to every historically stationary relationship**. Rank relationships by how convincingly they are reverting now, and only then apply an entry rule.

For residual \(z_t\), the variance ratio at horizon \(q\) is

\[
VR(q)=
\frac{\operatorname{Var}(z_t-z_{t-q})}
{q\operatorname{Var}(z_t-z_{t-1})}.
\]

A value below one is consistent with negative serial dependence, although inference must be heteroskedasticity- and overlap-robust. Combine it with existing diagnostics in a mean-reversion propensity score:

\[
\begin{aligned}
MRP_{i,t}={}&
\omega_1\bigl(1-\widetilde{VR}_{i,t}\bigr)
+\omega_2\widetilde{Stationarity}_{i,t}
+\omega_3\widetilde{ParameterStability}_{i,t}\\
&-\omega_4\widetilde{TrendStrength}_{i,t}
-\omega_5\widetilde{BreakRisk}_{i,t}
-\omega_6\widetilde{Staleness}_{i,t}.
\end{aligned}
\]

Use this score as an **eligibility rank**, not as the trade direction. Direction still comes from the economically defined residual; entry still requires an extreme, cost-covering dislocation.

A second useful extension is a non-parametric lookback-horizon map:

\[
C_{\ell,h}
=
\rho_S\left(z_t-z_{t-\ell},\;z_{t+h}-z_t\right).
\]

Negative \(C_{\ell,h}\) indicates reversal and positive values continuation. Correct the grid for multiple testing and prefer broad, connected regions of after-cost predictability. Define a local robustness area

\[
RA_{\ell,h}
=
\frac{1}{|\mathcal N_{\ell,h}|}
\sum_{(a,b)\in\mathcal N_{\ell,h}}
\mathbf 1\{q_{a,b}<\alpha,\ \widehat{NetEdge}_{a,b}>0\}.
\]

This is more informative than selecting the single half-life or horizon with the highest in-sample Sharpe.

### How it changes the strategies

- **Bond-versus-issuer curve:** trade only the top-ranked current mean-reverters, reducing repeated purchases of bonds in persistent repricing.
- **Same-issuer pair:** select among economically similar pairs using MRP, then time entry from the cointegration error.
- **Butterfly:** distinguish short-horizon curvature reversal from medium-horizon curvature continuation.
- **Issuer-versus-peer and rating compression:** the map can reveal that the same relationship reverts at long horizons but trends at short horizons, which should change both entry and holding period.

### Critical limitations

The original reversal paper associates lower volatility with stronger reversion. In cash credit, low observed volatility can be a stale-price artifact. The score must therefore penalize quote age, unchanged-price runs, and low trading frequency. Technical measures such as ADX and Mann-Kendall are at best supplementary cross-sectional screens; they should not replace the AR/OU, VECM, structural-break, and economic-cost models already in this document. Symmetric stop-loss and take-profit distances are also inappropriate for credit because downside jump risk is asymmetric.

## 16.5 Accretive idea 3: news and sentiment as a convergence gate

### Why it adds something

The news-alpha paper's strongest finding is negative for standalone implementation but constructive for reversion: rapidly changing news signals suffer high turnover and latency decay, whereas news sentiment and news volume can improve a slower reversion signal. This maps naturally to the central credit problem: distinguishing a technical rich/cheap observation from a new fundamental equilibrium.

Construct issuer-level features with credit-specific event filters. A generic novelty- and relevance-weighted sentiment score is

\[
S_{j,t}
=
\frac{\sum_{n\in\mathcal W_t}
r_n\nu_n b_n s_n}
{\sum_{n\in\mathcal W_t}r_n\nu_n b_n},
\]

where \(r_n\) is entity relevance, \(\nu_n\) novelty, \(b_n\) a buzz or volume weight, and \(s_n\) sentiment. Define excess news intensity as

\[
V_{j,t}
=
\log\left(1+N^{short}_{j,t}\right)
-
\log\left(1+\overline N^{long}_{j,t}\right).
\]

Credit-specific categories should include rating actions, refinancing, covenant changes, liability management, M&A, litigation, regulation, capital raising, asset sales, earnings, and default or restructuring language.

Estimate a normal-convergence probability using only lagged, point-in-time features:

\[
p^{conv}_{i,t}
=
\sigma\left(
\theta_0
+\theta_1 A_{i,t}
-\theta_2 V_{j,t}
-\theta_3 \Delta CDS_{j,t}
-\theta_4 EquityGap_{j,t}
-\theta_5 IssuerBreadth_{j,t}
-\theta_6 LiquidityShock_{i,t}
\right).
\]

Here \(A_{i,t}=\operatorname{sign}(z_{i,t})S_{j,t}\) is aligned with the proposed trade direction. Use this probability to shrink expected convergence or raise the entry hurdle. Do not add sentiment basis points directly to fair value unless an independently validated structural model supports that mapping.

### How it changes the strategies

- **Bond-versus-curve and same-issuer pair:** strongest benefit. Novel adverse news and broad issuer confirmation should turn a cheap residual into a no-trade.
- **Issuer-versus-peer:** transient sector or issuer themes help separate idiosyncratic cheapness from a persistent relative fundamental move.
- **Rating compression:** macro and credit sentiment can identify regimes in which lower-quality spreads are likely to keep decompression momentum.
- **Cash-CDS basis:** news does not create the basis, but it can flag jump risk and deliverability stress that make apparent convergence unattractive.
- **New-issue concession:** news and event taxonomy can help distinguish a technical concession from issuance motivated by deteriorating funding needs.

### Critical limitations

Equity-oriented vendor sentiment is not automatically a credit signal. Entity mapping, timestamp integrity, revisions to vendor histories, language coverage, and sparse issuer news can dominate results. Use issuer-level rather than issue-level sentiment and validate it as a **state classifier** before treating it as expected return. The separate sentiment-risk paper reports incremental explanatory power, not a complete explanation of market-neutral portfolio risk; this argues for modest gating effects and conservative priors.

## 16.6 Accretive idea 4: regime-dependent, position-level risk

### Why it adds something

The portfolio-construction and sentiment papers jointly support two refinements. First, forecast risk at the level of the actual bonds, CDS, Treasuries, and hedges rather than only at the strategy-return level. Second, allow factor volatility and correlation to depend on a probabilistic regime.

Let \(B_t\) contain position-level exposures to rates, credit level, curve slope, curvature, sector, country, rating, liquidity, equity, CDS, and transient sentiment factors. A measurement-aware factor covariance is

\[
\Sigma^{asset}_t
=
\sum_m p_t(m)
\left(
B_t\Sigma^{F,(m)}_tB_t^{\top}
+D^{(m)}_t
\right)
+R_t,
\]

where \(D_t\) is specific economic risk and \(R_t\) is quote or mark measurement variance. This matrix feeds the existing cost-aware optimizer. Strategy sleeves contribute expected returns and conviction, but the optimizer controls the final underlying positions.

A useful risk-contribution diagnostic for factor \(k\) is

\[
RC_k
=
\frac{(B_t^{\top}w)_k\,\sigma_k\,\rho(f_k,R_p)}{\sigma_p},
\]

or the corresponding Euler allocation from the full covariance matrix. Report it for market, curve, liquidity, sentiment, and transient-theme factors.

### How it changes the strategies

This is primarily an **aggregation** improvement. It prevents two apparently diversified strategies from building the same hidden issuer, sector, curve-slope, or liquidity exposure. It is especially important when combining residual convergence with curve momentum, because those sleeves can take opposite stated labels while retaining correlated factor exposures.

### Critical limitations

The asset-covariance paper's comparison between a small number of strategies and a much larger asset universe is not fully like-for-like, which the paper acknowledges. More importantly, raw sample covariance of corporate-bond returns is unreliable because marks are asynchronous and stale. Factor shrinkage, robust estimation, and explicit measurement variance are essential. A minimum-correlation objective can also produce unstable concentration; the existing expected-return, risk, cost, and constraint optimizer should remain the core engine.

## 16.7 Accretive idea 5: stronger validation and execution design

The two intraday papers contribute more to the **research protocol** than to direct cash-bond alpha.

### Model-selection additions

For each strategy family and parameter grid:

1. apply economic pre-screening before statistical search;
2. correct lag/horizon or pair-selection tests for false discovery;
3. calculate probability of backtest overfitting with CSCV or a time-respecting analogue;
4. report probabilistic and deflated Sharpe measures that account for non-normality and the number of trials;
5. use purging and embargo when target returns overlap;
6. use stationary or block bootstrap for serially dependent P&L;
7. require neighboring parameters to deliver similar net results;
8. reserve a final untouched historical period;
9. predefine live projection bands and a divergence escalation process.

A research candidate should be rejected when its value is concentrated in one lag, one holding period, one issuer, or one cost assumption.

### Turnover and execution additions

Build a feasibility surface over signal skill, rebalance frequency, and complete package cost. Let \(IC_f\) denote forecast correlation at frequency \(f\), \(B_f\) effective independent breadth, and \(C_f\) expected cost. The heuristic gross information ratio relation

\[
IR_f\approx IC_f\sqrt{B_f}
\]

is useful only after recognizing that breadth falls when trades and issuers are correlated. Select frequency from expected **net** value, not gross breadth. Add a turnover budget to the optimizer and abstain when expected edge is below the marginal cost of changing the portfolio.

The most transferable seasonality application is execution: estimate bid-offer, quote depth, and fill probability around month-end, quarter-end, index events, coupon dates, and new-issue windows. For cash bonds, this is more credible than assuming a stable hourly return anomaly.

## 16.8 Strategy-by-strategy implementation map

| Existing or proposed strategy | Highest-value additions | Role of the addition |
|---|---|---|
| Bond versus own issuer curve | MRP rotation; news-volume/sentiment gate; issuer-factor momentum veto; robust lag-horizon map | Select technical dislocations and avoid catching fundamental repricing |
| Same-issuer cointegrated pair | MRP rank; factor-neutral hedge check; news gate; PBO/parameter-neighborhood tests | Improve pair selection, timing, and hedge stability |
| Three-bond butterfly | Rolling curvature factor; PC1/PC2-neutral weights; short/medium-horizon reversal-versus-momentum map | Replace arbitrary butterfly weights and decide whether to fade or follow curvature |
| Issuer versus peer curve | Slope-to-level spillover; transient sentiment themes; regime covariance | Detect persistent issuer repricing and control shared sector/macro exposure |
| Rating compression/decompression | Rating-curve factors; momentum and spillover; slow sentiment regime | Avoid unconditional mean reversion in credit-quality gaps |
| Curve-factor momentum | Constant-maturity rolling factors; aligned loadings; factor-neutral packages; tranching | New standalone continuation sleeve, distinct from residual convergence |
| Cash-CDS basis | Break/news gate; position-level covariance; calendar and roll controls | Improve risk filtering rather than define the basis signal |
| New-issue concession | Calendar/execution overlay; issuer news classifier; turnover/capacity limits | Separate technical concession from fundamental funding stress |
| Aggregate portfolio | Regime factor covariance; position-level optimization; PBO/deflated-Sharpe governance | Prevent hidden factor concentration and selection bias |

## 16.9 Recommended implementation order

### Priority 1: low-complexity, high-value controls

- Add variance-ratio and robust lag-horizon diagnostics to the existing AR/OU dashboard.
- Rank candidates by mean-reversion propensity before entry.
- Extend validation with PBO/CSCV, deflated or probabilistic Sharpe, block bootstrap, and parameter-neighborhood stability.
- Add calendar and RFQ cost diagnostics without yet treating them as alpha.

### Priority 2: curve-dynamics sleeve

- Persist daily constant-maturity fitted nodes for every issuer, sector, and rating group.
- Estimate rolling aligned level, slope, and curvature factors.
- Backtest slope and curvature momentum, slope-to-level spillover, and factor momentum as a convergence veto.
- Construct every trade from actual bond/CDS/Treasury positions with explicit factor neutrality.

### Priority 3: alternative-data state classifier

- Build issuer-level, credit-specific news features with strict point-in-time timestamps, relevance, novelty, and coverage controls.
- Validate news first as a classifier of convergence failure and structural breaks.
- Add it to \(p^{conv}\) only after demonstrating incremental out-of-sample calibration over CDS, equity, breadth, and liquidity variables.

### Priority 4: regime and aggregate risk

- Add fast and slow state probabilities.
- Estimate regime-dependent factor covariance with shrinkage.
- Move all strategy sleeves into a single position-level optimizer and risk-contribution dashboard.

## 16.10 Ideas that are not accretive without major evidence

The following should not be copied into the production framework merely because they worked in the source papers:

- intraday signals on stale or asynchronously marked cash bonds;
- standalone news-sentiment alpha with high turnover;
- commodity inventory and storage explanations for credit-curve momentum;
- PCA on raw spreads of ageing bonds or on a full-sample loading matrix;
- the assumption that low observed volatility means genuine mean reversion;
- equal-distance stop-loss and take-profit rules in instruments with asymmetric jump-to-default risk;
- CPPI, drawdown targeting, or hierarchical risk parity as automatic replacements for the existing constrained optimizer;
- unshrunk asset covariance or minimum-correlation portfolios without strong liquidity and concentration constraints;
- selection of an isolated best-Sharpe parameter cell, even after a simple significance test.

The common principle is that an idea is accretive only when it improves **point-in-time net forecast calibration, trade selection, or risk control** after the survival-curve and liquidity framework has already defined economically coherent residuals.

---

# 17. Critical review of the additional J.P. Morgan papers

## 17.1 Executive verdict

The additional papers are most useful when treated as **design patterns**, not as direct evidence that the same numerical rules will work in cash corporate bonds. They improve the existing implementation in six places:

1. a slow structural fair-value layer based on panel cointegration and permanent/transitory decomposition;
2. a separate medium-horizon curve-momentum layer that can confirm or veto residual convergence;
3. direct, horizon-specific estimation of how much of a misalignment is expected to close;
4. a nonlinear, per-bond and per-date market-impact model rather than a bid-offer-only cost assumption;
5. staggered rebalancing and leg-specific execution scheduling;
6. stronger point-in-time research discipline, including release lags, sequential re-estimation, and complete carry-and-cost hurdles.

None of the papers changes the valuation foundation. Survival probabilities, recovery, par-adjusted spreads, RPV01, leave-one-out curves, and exact trade-package economics remain the correct starting point. The papers are accretive mainly to the **equilibrium, dynamics, execution, and validation layers**.

The most directly useful papers are the 2009 fair-value trading study, the 2008 panel fair-value model, the 2017 price-impact study, and the 2015 momentum study. The 2000 emerging-market FX model provides a strong conceptual template for separating long-run equilibrium from short-run adjustment. The 2009 FX alpha note contributes a simple but important confirmation principle. The 2016 Treasury-futures liquidity paper is principally an execution reference. The three uploaded copies of the 2017 price-impact paper are duplicates and should be treated as one source, not as independent corroboration.

| Priority | Paper | Incremental contribution | Primary credit use |
|---:|---|---|---|
| 1 | *Trading and Hedging Long-Term FX Fundamentals with J.P. Morgan's Fair-Value Model* | Sequential vintage estimation, direct horizon regressions, carry-adjusted entry thresholds | All convergence strategies |
| 2 | *A New Fair-Value Model for G10 Currencies* | Panel cointegration, partial pooling, permanent/transitory decomposition, cross-sectional consistency | Issuer-versus-peer, rating, sector, country RV |
| 3 | *Drivers of Price Impact and the Role of Hidden Liquidity* | Resiliency-based liquidity and nonlinear size-dependent impact | Every cash-bond strategy |
| 4 | *Momentum Strategies Across Asset Classes* | Multi-horizon signals, staggered cohorts, risk adjustment, gradual position changes, trend/reversion coexistence | Curve-factor momentum and convergence veto |
| 5 | *An Introduction to J.P. Morgan's Emerging Markets Real Exchange Rate Model* | Theory-guided error correction and separation of permanent from temporary drivers | Slow structural anchor, especially EM credit |
| 6 | *FX Alpha Strategies in 2010* | A forward or fundamental confirmation overlay for price momentum | Momentum confirmation and deterioration veto |
| 7 | *24 Hour Party People Redux* | Depth-aware and session-aware execution; separate cash and hedge-leg scheduling | Execution module and hedge implementation |

## 17.2 Adopt, adapt, or reject

| Source idea | Decision | Credit implementation | Strategies affected |
|---|---|---|---|
| Sequentially re-estimate fair value using only information available at the time | **Adopt** | Vintage every input, respect publication lags, and refit at each historical date | All |
| Forecast future changes directly from current misalignment | **Adopt** | Estimate horizon-specific convergence fractions with overlap-robust inference | All convergence strategies |
| Enter only when fair-value gap exceeds carry and a threshold | **Adopt and extend** | Require carry + rolldown + expected convergence to exceed bid-offer, impact, funding, borrow, jump-risk, and model uncertainty | All |
| Panel cointegration with common slopes | **Adapt** | Use hierarchical partial pooling across sector, rating, country, and maturity rather than exact equality | Issuer-versus-peer, rating, sector, country |
| Permanent/transitory decomposition | **Adapt** | Update the slow anchor from permanent shocks; trade only the calibrated transitory state | Slow RV sleeves |
| Dynamic multi-horizon momentum | **Adopt cautiously** | Apply to fitted constant-maturity curve factors and liquid CDS indices; regularize signal weights | Curve-factor momentum, compression/decompression |
| Forward momentum confirmation | **Adapt** | Confirm spread trend using CDS, equity, option, refinancing, rating, commodity, and sovereign indicators | Momentum and convergence veto |
| Square-root impact with exponent one-half | **Do not fix ex ante** | Estimate a hierarchical concave impact exponent by product, venue, regime, and size | Cash bonds and basis trades |
| Treasury session effects | **Do not import numerically** | Re-estimate timing and depth effects on the actual bond, RFQ, CDS, and futures data | Execution only |
| FX-specific structural variables and reported half-lives | **Reject as direct parameters** | Use credit-specific fundamentals and estimate all speeds locally | Structural fair value |
| Stop-loss and fixed 0.25x exposure steps | **Use as design inspiration** | Apply event-driven block-outs, conviction ramps, and re-entry cooldowns rather than literal levels | Momentum and live risk |

## 17.3 A revised state decomposition

The papers jointly suggest that the observed par-adjusted spread should not be represented by a single curve plus one residual. A more useful decomposition is

\[
s^{PA}_{i,t}
=
S^{perm}_{g(i),t}(T_i)
+B_i^{\top}F^{cyc}_t
+\ell_{i,t}
+z_{i,t}
+\nu_{i,t},
\]

where:

- \(S^{perm}_{g(i),t}\) is the slow, structural fair-value curve for the relevant issuer or peer group;
- \(F^{cyc}_t\) contains market, rating, sector, country, level, slope, and curvature factors;
- \(B_i\) contains the bond's factor exposures;
- \(\ell_{i,t}\) is the issue-specific liquidity and technical premium;
- \(z_{i,t}\) is the candidate transitory relative-value deviation;
- \(\nu_{i,t}\) is measurement noise from quotes, marks, and asynchronous observations.

This representation changes the interpretation of a large residual. It can be:

- a permanent change in structural credit quality;
- a cyclical factor move that has not yet propagated through the curve;
- compensation for issue liquidity;
- a genuine transitory dislocation;
- or a noisy observation.

The trading problem is therefore to estimate

\[
p^{conv}_{i,t}(h)
=
\Pr\left(z_{i,t+h}\text{ converges sufficiently to cover complete package cost}\mid\mathcal F_t\right),
\]

not merely to calculate a historical z-score.

## 17.4 Structural fair value: panel cointegration and partial pooling

### 17.4.1 What transfers from the FX fair-value models

The 2000 and 2008 papers make a distinction that is directly relevant to credit: a price series need not mean-revert to a fixed historical average, yet it can remain tied to a moving equilibrium determined by persistent fundamentals. In credit, this means an issuer or rating curve can be non-stationary while deviations from a slow structural anchor are stationary.

For group \(g\), maturity node \(\tau\), and structural variables \(X_{g,t}\), write

\[
c_{g,t}(\tau)
=
\alpha_{g,\tau}
+\beta_{\tau}^{\top}X_{g,t}
+u_{g,t}(\tau).
\]

Possible credit-specific structural variables include:

- leverage, interest coverage, free-cash-flow margin, profitability, and asset volatility;
- debt maturity wall and refinancing need;
- sovereign spread, terms-of-trade exposure, and commodity sensitivity for EM issuers;
- sector default and migration expectations;
- rating and outlook, treated point in time;
- secured versus unsecured recovery structure;
- market-implied default probabilities from CDS and equity options;
- persistent liquidity characteristics.

The exact-equality restriction \(\beta_{g,\tau}=\beta_\tau\) is usually too strong. A hierarchical version is preferable:

\[
\beta_{g,\tau}=\bar\beta_{k(g),\tau}+b_{g,\tau},
\qquad
b_{g,\tau}\sim\mathcal N(0,\Omega_{k(g),\tau}),
\]

where \(k(g)\) is a sector, rating, or country pool. This preserves the small-sample benefit of a panel while allowing economically meaningful heterogeneity.

### 17.4.2 Error correction

If \(u_{g,t}(\tau)\) is stationary, a credit error-correction equation can be written as

\[
\Delta c_{g,t}(\tau)
=
\alpha_{g,\tau}^{EC}u_{g,t-1}(\tau)
+\sum_{j=1}^{p-1}\Gamma_{j,\tau}\Delta c_{g,t-j}(\tau)
+\Psi_{\tau}^{\top}\Delta X_{g,t}
+\varepsilon_{g,t}(\tau).
\]

A negative \(\alpha^{EC}\) means the curve node tends to correct prior overvaluation. The model must not include an error-correction term and a second collection of state variables that are merely alternative proxies for the same accumulated disequilibrium. That would double-count the adjustment mechanism and make attribution unstable.

### 17.4.3 Permanent and transitory components

The 2008 paper's permanent/transitory decomposition is useful conceptually. Let a VECM state be \(Y_t=[c_t,X_t^{\top}]^{\top}\). Under a cointegration rank restriction, write

\[
Y_t=Y_t^{perm}+Y_t^{trans}.
\]

The production interpretation should be:

- \(Y^{perm}\) updates the structural fair-value anchor;
- \(Y^{trans}\) is eligible to contribute to a convergence trade;
- the uncertainty of the decomposition enters the entry hurdle and position limit.

The decomposition is identification-dependent and is not unique. Therefore, it should be compared with simpler alternatives: a common-trends state-space model, a Bayesian local-level model, and a slow-moving hierarchical regression. Adopt it only if it improves out-of-sample convergence calibration and forecast stability.

### 17.4.4 Cross-sectional consistency

Independent pairwise fair values can create contradictions: A may be cheap to B, B cheap to C, and C cheap to A. The multi-currency consistency idea transfers to credit as a joint latent-value model. Estimate latent issuer or group values \(v_{g,t}(\tau)\) and derive all pairwise gaps as

\[
FV_{g,h,t}(\tau)=v_{g,t}(\tau)-v_{h,t}(\tau).
\]

This imposes transitivity automatically. It is most valuable for issuer-versus-peer, rating compression, country dispersion, and index-versus-constituent applications.

### 17.4.5 Where this is accretive

This layer is highly accretive for:

- issuer-versus-peer curve trades;
- rating compression and decompression;
- sector and country dispersion;
- EM corporate-versus-sovereign relative value;
- market-implied rating and migration strategies.

It is less urgent for a same-issuer leave-one-out bond switch, where the issuer curve itself is already the most relevant local anchor and fundamental data may add little at the intended horizon.

## 17.5 Misalignment duration is risk information

The EM FX paper emphasizes that the magnitude and persistence of a misalignment can signal event risk. This is important because a naive relative-value model often increases its position as the residual becomes larger and older.

Define a duration-weighted stress score

\[
D_{i,t}
=
\sum_{j=0}^{J} \lambda^j
\mathbf 1\{|Z_{i,t-j}|>z_{stress}\}
|Z_{i,t-j}|.
\]

A large \(D_{i,t}\) should not automatically increase expected convergence. It should feed a competing-risk model:

\[
\Pr(\text{next state})
\in
\{\text{convergence},\text{persistence},\text{fundamental break},\text{default/migration}\}.
\]

Useful predictors include CDS, equity and option moves, earnings revisions, rating actions, news novelty and volume, financing announcements, sovereign spread, cross-bond breadth, and dealer-liquidity stress. The output can shrink the base convergence fraction:

\[
q^{eff}_{i,t}(h)=q^{base}_{i,t}(h)
\times p^{transitory}_{i,t}
\times (1-p^{event}_{i,t}).
\]

This is accretive to every convergence strategy and is especially important for subordinated debt, EM issuers, and bonds around refinancing or rating events.

## 17.6 Momentum and mean reversion should coexist by state and horizon

### 17.6.1 Do not apply momentum to the raw ageing bond spread

The momentum paper supports trend signals, but the correct credit object is a fitted constant-maturity factor or a hedged package return. Let \(f_{k,t}\) be an aligned level, slope, curvature, rating-gap, or issuer-gap factor. Define a volatility- and uncertainty-adjusted horizon signal

\[
m^{(h)}_{k,t}
=
\frac{f_{k,t}-f_{k,t-h}}
{\sqrt{h}\,\sigma^{eff}_{k,t}},
\qquad
(\sigma^{eff}_{k,t})^2
=\sigma^2_{latent,k,t}+\sigma^2_{measurement,k,t}.
\]

The measurement term prevents stale curves from appearing artificially stable and receiving excessive trend conviction.

Combine horizons conservatively:

\[
m_{k,t}=\sum_{h\in\mathcal H}\omega_{k,h,t}m^{(h)}_{k,t},
\qquad
\omega_{k,h,t}\ge 0,
\qquad
\sum_h\omega_{k,h,t}=1.
\]

Weights can be fixed, shrinkage-estimated, or updated from a regularized panel forecast. They should not be selected from the best isolated in-sample Sharpe cell.

### 17.6.2 Dynamic signal selection

A regularized version of the momentum paper's dynamic signal regression is

\[
r^{pkg}_{g,t+1}
=
\alpha_t+
\sum_{h\in\mathcal H}\beta_{h,t}m^{(h)}_{g,t}
+\epsilon_{g,t+1},
\]

with

\[
\widehat\beta_t
=
\arg\min_\beta
\sum_{s=t-W}^{t-1}w_{t-s}
(r^{pkg}_{g,s+1}-\alpha-\beta^{\top}m_{g,s})^2
+\lambda_1\|\beta\|_1
+\lambda_2\|\beta-\beta_{t-1}\|_2^2.
\]

The first penalty controls model breadth; the second prevents unstable month-to-month signal rotation. A simpler fixed ensemble is the benchmark and should remain preferred unless dynamic weights add robust net value in nested walk-forward tests.

### 17.6.3 Confirmed momentum

The FX forward-momentum overlay suggests using a second, economically distinct signal to confirm price trend. A credit confirmation score can be

\[
\begin{aligned}
C_{g,t}={}&
\theta_1\Delta CDS_{g,t}
+\theta_2\Delta EDF_{g,t}
+\theta_3\Delta EquityDownside_{g,t}\\
&+\theta_4\Delta FundamentalDrift_{g,t}
+\theta_5\Delta FundingStress_{g,t}
+\theta_6\Delta SovereignOrCommodity_{g,t}.
\end{aligned}
\]

Use it in two ways:

1. **Momentum sleeve:** trade only when spread-factor momentum and \(C_{g,t}\) have the same economic sign, or scale conviction continuously.
2. **Convergence sleeve:** reduce or veto a cheap-bond trade when widening momentum is confirmed by forward-looking deterioration.

This is more defensible than asking one residual model to decide both whether a move is temporary and whether a fundamental trend is developing.

### 17.6.4 Staggered cohorts and gradual exposure changes

Separate the signal lookback, signal-refresh frequency, and holding horizon. If a target holding horizon is \(H\) business days, maintain \(H\) or a smaller number of staggered cohorts:

\[
w_t=\frac{1}{K}\sum_{k=1}^{K}w^{(k)}_t.
\]

Each cohort is initiated on a different date and held according to the same rule. This reduces date concentration, allows daily information updates, and spreads market impact without mechanically increasing full notional turnover.

The credit-index paper's 0.25x steps are a useful illustration of **conviction ramping**, not a universal rule. In production, the optimal change should be determined from expected marginal alpha versus marginal impact:

\[
\Delta w_t^*
=
\arg\max_{\Delta w}
\left[
\Delta w^{\top}\mu_t
-\lambda\Delta Risk_t
-Cost(\Delta w)
\right].
\]

### 17.6.5 Strategy implications

- **Curve-factor momentum:** direct new strategy sleeve.
- **Rating compression:** follow widening or compression when factor and confirmation signals agree.
- **Bond-versus-curve:** use factor momentum as a veto or size modifier.
- **Butterflies:** decide whether curvature is in a continuation or reversal state before fading it.
- **Portfolio risk:** momentum exposure must be measured jointly with convergence positions because a convergence portfolio can unintentionally be short a strong credit trend.

## 17.7 Measure convergence directly at the intended horizon

The 2009 fair-value trading paper offers a particularly useful research protocol: estimate fair value sequentially, lag unavailable data, and regress future movement directly on current misalignment.

For residual \(z_{i,t}\), estimate

\[
z_{i,t+h}-z_{i,t}
=a_h-q_hz_{i,t}+\gamma_h^{\top}W_{i,t}+\epsilon_{i,t+h},
\]

where \(q_h\) is the expected fraction of the residual closed by horizon \(h\). Use Newey-West, block bootstrap, or panel-clustered inference because horizons overlap and bonds share common shocks.

A conditional version is

\[
\begin{aligned}
q_{i,t}(h)=\operatorname{logit}^{-1}\big(&
\eta_{0,h}+\eta_{1,h}MRP_{i,t}+\eta_{2,h}Liquidity_{i,t}\\
&+\eta_{3,h}Confirmation_{i,t}+\eta_{4,h}BreakRisk_{i,t}
+\eta_{5,h}Regime_t\big).
\end{aligned}
\]

The direct-horizon forecast should be the main economic input to the trade. AR/OU half-life remains a useful diagnostic, but a strategy held for 20 business days needs a calibrated 20-day convergence forecast, not only an asymptotic half-life.

### 17.7.1 Complete entry hurdle

For a long-cheap position or package \(p\), define

\[
\begin{aligned}
\mathbb E[R^{net}_{p,t}(h)]
={}&Carry_{p,t}(h)+Rolldown_{p,t}(h)\\
&+q_{p,t}(h)\,RV_{p,t}^{price}\\
&-BidOffer_{p,t}-Impact_{p,t}(q)\\
&-Funding_{p,t}(h)-Borrow_{p,t}(h)\\
&-ExpectedJumpLoss_{p,t}(h)-UncertaintyBuffer_{p,t}.
\end{aligned}
\]

Enter only if

\[
\mathbb E[R^{net}_{p,t}(h)]
>
Hurdle_{p,t},
\]

where the hurdle can include a required return on risk capital. This generalizes the FX paper's fair-value-minus-carry threshold to the full economics of a credit package.

### 17.7.2 What not to import

The reported FX convergence speeds, thresholds, and sample profitability are not credit parameters. The source study uses a short out-of-sample period that includes the global financial crisis, and its forecast equations have substantial uncertainty. The value is the **sequential research design**, not the numerical coefficient.

## 17.8 Liquidity should include resiliency and nonlinear price impact

### 17.8.1 From quoted liquidity to executable liquidity

The price-impact paper defines liquidity as the ability to absorb an imbalanced flow without a large price change. This complements the current per-bond bid-offer, staleness, volume, and dealer-count features. A bond can display a narrow indicative spread yet be unable to absorb the desired size.

For intended notional \(q\), use a concave impact function

\[
Impact_{i,t}(q)
=
\eta_{i,t}\,\sigma^{eff}_{i,t}
\left(
\frac{|q|}{V^{eff}_{i,t}}
\right)^{\delta_{i,t}},
\qquad 0<\delta_{i,t}\le 1.
\]

Here:

- \(\eta_{i,t}\) is a liquidity and venue scale parameter;
- \(\sigma^{eff}\) includes latent economic volatility and measurement uncertainty;
- \(V^{eff}\) is an effective capacity measure, not necessarily raw ADV;
- \(\delta\) is estimated rather than fixed at one-half.

For sparse corporate-bond data, estimate hierarchically:

\[
\log \eta_{i,t}
=x_{i,t}^{\top}\gamma
+u_{issuer(i)}+u_{sector(i)}+u_{venue(i)}+u_t,
\]

and shrink \(\delta_i\) toward a product- or venue-level prior.

### 17.8.2 Effective volume in OTC credit

Raw ADV can be misleading because trading is episodic. A robust effective-capacity measure can combine:

\[
\begin{aligned}
V^{eff}_{i,t}=g(&
\text{median daily volume},\text{ trade count},
\text{ active-day fraction},\\
&\text{amount outstanding},\text{ RFQ dealer count},
\text{ quote size},\\
&\text{fill rate},\text{ recent inquiry size}).
\end{aligned}
\]

Use down-weighted or winsorized observations around new issues, tender offers, index events, and distress episodes so that one exceptional day does not create a false capacity estimate.

### 17.8.3 Hidden liquidity proxies

Corporate bonds do not expose iceberg orders in the same way as a central limit order book. The analogous latent-depth indicators are:

- number of responding dealers and response-time distribution;
- quote dispersion conditional on requested size;
- repeated prints at similar prices;
- fill ratio and partial-fill behavior;
- dealer axes and inventory indications;
- inquiry-to-trade conversion;
- post-trade price reversion after an RFQ;
- historical ability to execute above displayed or initially quoted size.

These features are useful for forecasting both cost and the probability that a residual is a flow-induced temporary dislocation.

### 17.8.4 Package costs and cross-impact

For a multi-leg trade,

\[
TC_p(q)
=\sum_{j\in p}TC_j(q_j)
+\sum_{j\ne k}\chi_{jk,t}\sqrt{|q_jq_k|},
\]

where \(\chi\) captures correlated execution pressure, such as simultaneously buying several bonds from one issuer or trading cash and CDS in the same direction. Even when explicit cross-impact is too hard to estimate, concentration penalties and conservative package-level stress costs should be applied.

### 17.8.5 Strategy implications

- **Same-issuer switches:** per-leg impact can reverse the apparent attractiveness of a residual.
- **New-issue concession:** expected absorption cost and dealer balance-sheet capacity are part of the signal economics.
- **Cash-CDS basis:** model cash impact, CDS bid-offer, repo, and bond borrow separately.
- **Portfolio construction:** use nonlinear turnover cost and capacity limits, not only linear bps penalties.

## 17.9 Execution is a separate model from alpha

The Treasury-futures paper reinforces a production principle: the best signal timestamp need not be the best execution timestamp. The strategy engine should output a target position and urgency; the execution engine should choose venue, timing, slicing, and hedge sequence.

For leg \(j\), define expected execution loss

\[
EC_{j,t}(u,q)
=
SpreadCost_{j,t}(u)
+Impact_{j,t}(u,q)
+TimingRisk_{j,t}(u)
+HedgeSlippage_{j,t}(u),
\]

where \(u\) is a candidate execution window. Choose

\[
u^*_{j,t}=\arg\min_u EC_{j,t}(u,q)
\]

subject to signal decay and risk limits.

This leads to several practical rules:

- execute Treasury-futures and CDS-index hedges according to their own depth and event calendar;
- avoid assuming the cash-bond leg and hedge leg should be crossed simultaneously;
- increase urgency when alpha decay is fast, but reduce size when the market is one-sided;
- maintain event calendars for central-bank announcements, macro releases, index rolls, month-end, quarter-end, coupon dates, primary issuance, and known calls or tenders;
- estimate execution performance by requested size, market state, dealer count, and time of day;
- record arrival price, first quote, best quote, executed price, fill fraction, and post-trade mark consistently.

The source paper's exact Tokyo, London, and New York conclusions are Treasury-specific and dated. The transferable lesson is to estimate **depth and lopsidedness**, not to assume that top-of-book or an indicative bid-offer is sufficient.

## 17.10 Unified signal architecture

A practical combined signal can be written as

\[
Score_{i,t}
=
\frac{
CarryRoll_{i,t}(h)
+q^{eff}_{i,t}(h)RV^{price}_{i,t}
-TC_{i,t}(q,h)
-Uncertainty_{i,t}
}{
RiskCapital_{i,t}(h)
}
\times G_{i,t},
\]

where

\[
G_{i,t}
=
G^{liquidity}_{i,t}
G^{break}_{i,t}
G^{trend}_{i,t}
G^{borrow}_{i,t}
G^{data}_{i,t}
\in[0,1].
\]

A trend gate can be asymmetric:

\[
G^{trend}_{i,t}
=
\begin{cases}
1, & \text{trend is neutral or supports convergence},\\
\gamma, & \text{unconfirmed adverse trend},\\
0, & \text{adverse trend confirmed by independent indicators},
\end{cases}
\]

with \(0<\gamma<1\).

A separate factor-momentum sleeve has expected return

\[
\mu^{mom}_{k,t}
=\kappa_k m_{k,t}p^{trend}_{k,t}
-TC^{mom}_{k,t},
\]

and enters the same position-level optimizer as the convergence sleeves. Keeping the sleeves separate preserves attribution and prevents a momentum model from silently changing the definition of fair value.

## 17.11 Strategy-by-strategy accretion map

| Strategy | Additional ideas that add value | Practical change |
|---|---|---|
| Bond versus own issuer curve | Direct horizon regression; trend confirmation veto; nonlinear per-bond impact; staggered cohorts | Trade fewer but more economically positive residuals and reduce false convergence during issuer deterioration |
| Same-issuer cointegrated pair | Vintage cointegration; complete package cost; persistent-misalignment event score | Reject pairs whose stationarity depends on stale marks or whose borrow and impact consume the edge |
| Three-bond butterfly | Multi-horizon curvature momentum; confirmed reversal state; leg-specific impact | Decide whether to fade or follow curvature and construct a truly executable neutral package |
| Issuer versus peer curve | Hierarchical panel fair value; permanent/transitory decomposition; cross-sectional consistency | Separate structural issuer rerating from temporary peer divergence |
| Rating compression/decompression | Panel rating curves; curve-factor momentum; macro and liquidity confirmation | Replace unconditional compression bets with state-dependent continuation or reversal |
| Sector/country dispersion | Credit-specific structural drivers; sovereign and commodity confirmation; partial pooling | Build a slow relative-value sleeve with explicit country and sector anchors |
| Curve-factor momentum | Multi-horizon ensemble; risk adjustment; staggered execution; confirmation overlay | Add a distinct continuation strategy on fitted level, slope, and curvature factors |
| Cash-CDS basis | Nonlinear cash impact; funding and borrow; leg-specific execution windows | Convert quoted basis into realistically executable net basis |
| New-issue concession | Resiliency/capacity model; issuance-event classifier; staged entry | Distinguish absorption premium from structural deterioration and avoid over-sizing at launch |
| Aggregate portfolio | Position-level factor covariance; common optimizer; nonlinear turnover | Prevent hidden concentration across convergence and momentum sleeves |

## 17.12 Critical limitations of the additional evidence

The source material is useful, but several limitations matter for production decisions:

1. **Asset-class transfer:** results from FX, futures, or Treasury central-limit-order books do not validate cash-credit alpha.
2. **Historical context:** several papers were written around the global financial crisis or older market structures. Their mechanisms need current-data re-estimation.
3. **Model selection:** many signal horizons, thresholds, and portfolio rules are explored. The selected configuration may benefit from in-sample choice.
4. **Short validation windows:** some fair-value and live-index evidence covers only a few years.
5. **Measurement mismatch:** liquid futures prices are synchronous; corporate-bond marks are not. Volatility scaling and autocorrelation measures require a latent-price model or a measurement-error floor.
6. **Capacity mismatch:** tight Treasury or CDS-index execution does not imply capacity in off-the-run cash bonds.
7. **Identification:** permanent/transitory decompositions and panel restrictions are model-dependent.
8. **Fundamental latency:** accounting variables are slow, revised, and sometimes unavailable point in time.
9. **Jump risk:** linear error-correction dynamics do not adequately describe default, restructuring, or abrupt rating migration.
10. **Publication bias:** attractive strategy summaries should be treated as hypotheses requiring internal replication.

For these reasons, every addition should enter through a controlled benchmark comparison: existing model versus one incremental change, with fixed data, fixed universe, complete costs, and untouched test periods.

## 17.13 Revised implementation priorities

### Priority 1: upgrade net economics before adding new alpha

- Build a per-bond and per-date cost, capacity, and measurement-uncertainty model.
- Estimate direct horizon convergence and complete package expected return.
- Add vintage data and sequential refitting.
- Separate target generation from execution scheduling.

### Priority 2: add simple momentum and deterioration controls

- Persist fitted constant-maturity factors.
- Build fixed multi-horizon momentum benchmarks.
- Add CDS, equity, and fundamental confirmation as a convergence veto.
- Use staggered cohorts and gradual target changes.

### Priority 3: build slow structural fair value

- Start with one or two peer groups where fundamentals and curve coverage are strongest.
- Compare hierarchical panel cointegration, state-space common trends, and slow regression anchors.
- Validate permanent/transitory classification out of sample.

### Priority 4: expand the strategy set

- Add issuer-versus-peer and rating dispersion only after the structural anchor passes validation.
- Add cash-CDS basis only after funding, borrow, and leg-specific impact are production quality.
- Add EM country and sovereign-adjusted sleeves last because fundamental and jump-risk modeling are most demanding.

The separate implementation-plan document converts these priorities into work packages, dependencies, acceptance criteria, and live launch gates.

## 17.14 Final assessment

The additional papers do add material value, but their strongest contribution is architectural rather than a collection of ready-made trading rules. The most accretive production design is:

1. **survival-based local valuation** to define comparable spreads and curve residuals;
2. **hierarchical structural fair value** to distinguish permanent repricing from transitory misalignment;
3. **explicit residual dynamics** to estimate convergence at the intended horizon;
4. **independent momentum and deterioration indicators** to identify continuation states and veto false convergence;
5. **per-bond nonlinear liquidity and impact** to translate paper alpha into executable net return;
6. **leg-specific execution and common position-level optimization** to control actual portfolio risk.

The main practical change is not to trade more signals. It is to make every residual pass a stricter sequence of questions: Is the anchor stable? Is the deviation transitory? Is convergence expected within the holding horizon? Is the adverse trend independently confirmed? Can the complete package be executed at the assumed size? Does the net expected return survive uncertainty and jump-risk buffers?

---

---

# Appendix A. Survival-based valuation and the par-adjusted spread

## A.1 Exact pricing convention

Let:

- \(B_t(u)\) be the risk-free discount factor at valuation date \(t\) for payment at horizon \(u\);
- \(Q_t(u)=\Pr_t(\tau>u)\) be the risk-neutral survival probability;
- \(\mathcal R_i\) be the fractional recovery of par for bond \(i\);
- \(c_i\) be the annual coupon rate;
- \(u_{ik}\) and \(\alpha_{ik}\) be coupon dates and accrual fractions;
- \(T_i\) be maturity.

Ignoring accrued coupon paid upon default, the dirty price per unit of par is

\[
\frac{P^{\mathrm{dirty}}_{i,t}}{100}
=
\sum_{k=1}^{m_i} c_i\alpha_{ik}B_t(u_{ik})Q_t(u_{ik})
+B_t(T_i)Q_t(T_i)
+\mathcal R_i\Xi_{i,t}(T_i),
\]

where

\[
\Xi_{i,t}(T)
=-\int_0^T B_t(u)\,dQ_t(u)
\]

is the present value of one unit paid at the default time. The exact implementation should use contractual dates, day-count fractions, settlement, accrued interest, ex-coupon rules, and instrument-specific recovery claims. The continuous-coupon approximation used in the curve framework is

\[
\frac{\widehat P_{i,t}}{100}
=c_i\Pi_{i,t}(T_i)+B_t(T_i)Q_t(T_i)+\mathcal R_i\Xi_{i,t}(T_i),
\]

with risky PV01

\[
\Pi_{i,t}(T)=\int_0^T B_t(u)Q_t(u)\,du.
\]

For a spread perturbation \(ds\), the first-order price response is

\[
d\!\left(\frac{P}{100}\right)\approx-\Pi(T)\,ds.
\]

Thus the dollar credit-spread PV01 of face notional \(N\) is approximately

\[
\operatorname{CS01}=N\Pi(T)10^{-4}.
\]

## A.2 Par-adjusted spread

Define the risky funding or par-rate term

\[
r_b(T)
=\frac{1-B(T)Q(T)-\Xi(T)}{\Pi(T)}.
\]

The parity identity

\[
B(T)Q(T)+\Xi(T)+r_b(T)\Pi(T)=1
\]

implies

\[
\frac{P}{100}-1
=\bigl(c-r_b(T)-s^{PA}\bigr)\Pi(T).
\]

Therefore the observed par-adjusted spread is

\[
s^{PA}
=c-r_b(T)-\frac{P/100-1}{\Pi(T)}.
\]

This spread removes much of the coupon and dollar-price distortion that contaminates yield and Z-spread comparisons. If \(\widehat s_t(T)\) is the fitted par spread, define the leave-one-out relative-value residual

\[
e_{i,t}=s^{PA}_{i,t}-\widehat s_{-i,t}(T_{i,t}).
\]

The corresponding model-minus-market price deviation is

\[
\frac{\Delta P_{i,t}}{100}
=e_{i,t}\Pi_{i,t}.
\]

Positive \(e_{i,t}\) therefore means that the bond is cheap to the fitted curve under the assumed recovery and discounting conventions.

## A.3 Carry, rolldown, and convergence

Let \(h\) be the holding period, \(T_h=T-h\), and define \(c'=c-r_b\) for a cash bond and \(c'=c\) for CDS. Conditional on an unchanged reference curve, the framework's decomposition is

\[
\operatorname{Carry}(h)
=c'h+(s-c')\bigl[\Pi(T)-\Pi(T_h)\bigr],
\]

\[
\operatorname{Rolldown}(h)
=\bigl[\widehat s(T)-\widehat s(T_h)\bigr]\Pi(T_h),
\]

\[
\operatorname{RV}_{\mathrm{full}}(h)
=\bigl[s-\widehat s(T)\bigr]\Pi(T_h).
\]

Their sum is

\[
\operatorname{TR}_{\mathrm{full}}(h)
=c'h+(s-c')\Pi(T)-\bigl[\widehat s(T_h)-c'\bigr]\Pi(T_h).
\]

For partial convergence, it is safer to forecast the future spread directly. If

\[
\mathbb E_t[z_{t+h}]=(1-q(h))z_t,
\]

then the first-order expected convergence P\&L is

\[
\mathbb E_t[\operatorname{RV}(h)]
\approx q(h)z_t\Pi(T_h).
\]

This approximation should be recomputed from full prices for large spread moves, distressed credits, or material changes in recovery assumptions.

## A.4 Parametric survival curve used by the reference framework

A parsimonious single-name specification is

\[
Q(T)
=(1+\gamma T)^{2(b-c)/\gamma}
\exp\left[-\frac{(a+b-2c)T}{1+\gamma T}-bT\right],
\]

whose instantaneous forward hazard rate is

\[
h(T)=-\frac{Q'(T)}{Q(T)}
=\frac{a+2c\gamma T+b(\gamma T)^2}{(1+\gamma T)^2}.
\]

The parameters \(a\), \(b\), and \(c\) control the short end, long end, and middle of the hazard curve; \(\gamma\) controls the transition scale. Positivity and shape constraints should be imposed during calibration. In multi-rating fits, the parameters may be interpolated logarithmically across ratings and constrained so adjacent rating curves do not cross.

## A.5 Robust, liquidity-aware curve calibration

At date \(t\), estimate curve parameters \(\theta_t\) by

\[
\widehat\theta_t
=\arg\min_{\theta\in\Theta}
\sum_{i\in\mathcal U_t}
\omega_{i,t}\,
\rho\!\left(
\frac{P_{i,t}-\widehat P_i(\theta)}{\tau_{i,t}}
\right)
+\lambda_\theta\mathcal P(\theta),
\]

where:

- \(\rho\) is a robust loss such as Huber or pseudo-Huber;
- \(\tau_{i,t}\) is a price-noise scale;
- \(\mathcal P\) enforces smoothness or economically admissible shapes;
- \(\Theta\) contains positivity and non-crossing constraints.

A practical weight is

\[
\omega_{i,t}
=\frac{N_i^{\alpha}}
{\widehat\sigma^2_{\mathrm{meas},i,t}+\epsilon},
\]

where \(N_i\) is amount outstanding. The signal for bond \(i\) must use a curve fitted without that bond, or a cross-fitted curve that excludes its validation fold.

---

# Appendix B. Liquidity as cost, premium, and measurement uncertainty

## B.1 Three distinct liquidity objects

The implementation should not collapse all liquidity effects into one number.

1. **Execution cost** is the expected cost of entering, hedging, financing, and exiting the position.
2. **Liquidity premium** is a persistent or time-varying component of fair spread demanded by investors.
3. **Measurement uncertainty** describes how noisy or stale the observed price is.

A hierarchical liquidity-premium model is

\[
\ell_{i,t}
=\alpha_i
+u_{\mathrm{issuer}(i),t}
+v_{\mathrm{sector}(i),t}
+m_t
+f(L_{i,t}),
\]

where \(L_{i,t}\) contains bond-date characteristics. Partial pooling is preferable to unconstrained issue fixed effects because many bonds have short histories.

The raw relative-value residual can be decomposed as

\[
e_{i,t}
=\ell_{i,t}+g_{\mathrm{issuer}(i),t}+z_{i,t}+\varepsilon_{i,t},
\]

where \(z_{i,t}\) is the candidate temporary dislocation. The trading residual is

\[
\widehat z_{i,t}
=e_{i,t}-\widehat\ell_{i,t}-\widehat g_{\mathrm{issuer}(i),t}.
\]

## B.2 Observation variance

To ensure positivity, model bond-date measurement variance as

\[
\log R_{i,t}
=\rho_0+\rho^\top L_{i,t}.
\]

Useful inputs include bid-offer, quote age, time since trade, trade count, volume, quote dispersion, dealer count, amount outstanding, benchmark status, and unchanged-price streak. Large \(R_{i,t}\) causes the state-space filter to place less weight on the observation.

## B.3 Cost conversion

If expected round-trip execution cost is \(TC^{\mathrm{price}}\) price points per 100 of par, its spread-equivalent value is

\[
TC^{\mathrm{bp}}
=\frac{TC^{\mathrm{price}}/100}{\Pi(T)}10^4.
\]

For a two-leg trade, include the target bond, hedge bonds or CDS, rates hedge, market impact, financing, short borrow, and expected unwind cost. The entry condition should compare forecast convergence with the cost of the complete package rather than with the target bond's bid-offer alone.

---

# Appendix C. Cointegration and error correction

## C.1 Definitions

A scalar series \(x_t\) is integrated of order one, written \(I(1)\), when \(\Delta x_t\) is stationary but \(x_t\) is not. A vector \(y_t\in\mathbb R^n\) is cointegrated with rank \(r\) when there exists an \(n\times r\) matrix \(\mathcal B\) such that

\[
\mathcal B^\top y_t\sim I(0),
\]

although the components of \(y_t\) are individually \(I(1)\). Cointegration is a property of levels and a long-run equilibrium; it is not established by correlation of returns or by an apparently stable in-sample spread.

## C.2 Engle-Granger and dynamic OLS

For a bond and reference curve, estimate

\[
y_t
=\alpha+\beta x_t+\gamma^\top C_t+z_t,
\]

where \(y_t=s^{PA}_{i,t}\), \(x_t=\widehat s_{-i,t}(T_{i,t})\), and \(C_t\) contains deterministic maturity or stationary liquidity controls. Test \(z_t\) with residual-based cointegration critical values.

To reduce endogeneity and serial-correlation bias, dynamic OLS may be used:

\[
y_t
=\alpha+\beta x_t+\gamma^\top C_t
+\sum_{j=-q}^{q}\delta_j\Delta x_{t-j}
+u_t.
\]

The long-run coefficient \(\beta\) remains the equilibrium hedge coefficient; leads and lags of \(\Delta x\) absorb short-run correlation.

The associated error-correction equation is

\[
\Delta y_t
=\lambda z_{t-1}
+\sum_{j=1}^{p}\psi_j\Delta y_{t-j}
+\sum_{j=0}^{q}\theta_j\Delta x_{t-j}
+\chi^\top\Delta C_t
+\varepsilon_t.
\]

With \(z_t=y_t-\alpha-\beta x_t-\gamma^\top C_t\), correction by \(y_t\) requires \(\lambda<0\).

## C.3 Johansen vector error-correction model

For \(y_t\in\mathbb R^n\), a VAR of order \(p\) can be written

\[
\Delta y_t
=\Pi y_{t-1}
+\sum_{j=1}^{p-1}\Gamma_j\Delta y_{t-j}
+d_t+\varepsilon_t,
\]

where

\[
\Pi=\mathcal A\mathcal B^\top.
\]

The columns of \(\mathcal B\) span the cointegration space and the columns of \(\mathcal A\) determine how each instrument adjusts to equilibrium errors. Trace and maximum-eigenvalue tests estimate the rank, but their finite-sample results are sensitive to deterministic terms, lag length, structural breaks, and non-Gaussian errors.

For a rank-one VECM with no short-run lags,

\[
\Delta y_t=\mathcal A z_{t-1}+\varepsilon_t,
\qquad z_t=\mathcal B^\top y_t,
\]

so

\[
z_t=(1+\mathcal B^\top\mathcal A)z_{t-1}
+\mathcal B^\top\varepsilon_t.
\]

The implied residual AR coefficient is

\[
\phi_z=1+\mathcal B^\top\mathcal A.
\]

With lagged differences, convergence should be calculated from the companion matrix or from the impulse response of \(z_t\).

## C.4 Maturity ageing and constant-maturity representations

A cash bond moves down the curve as time passes. Cointegrating two raw bond-spread levels can therefore confound stochastic equilibrium with deterministic ageing. Acceptable approaches include:

- using constant-maturity nodes from fitted issuer curves;
- subtracting each bond's model curve value before testing;
- including a nonlinear maturity adjustment estimated only from prior data;
- using short windows over which maturity drift is economically negligible, followed by explicit robustness checks.

For same-issuer bonds \(A\) and \(B\), a controlled equilibrium is

\[
s^{PA}_{A,t}
=\alpha+\beta s^{PA}_{B,t}
+g(T_{A,t},T_{B,t})
+\gamma^\top(L_{A,t}-L_{B,t})+z_t.
\]

## C.5 Statistical beta versus executable hedge

Suppose

\[
z_t=s_{A,t}-\alpha-\beta s_{B,t}.
\]

For face notionals \(N_A\) and \(N_B\), a first-order spread-risk hedge is

\[
N_B=N_A\beta\frac{\Pi_A}{\Pi_B}.
\]

This maps spread units into dollar CS01. Rates DV01, curve slope, recovery, and jump-to-default exposures must be hedged or constrained separately. A statistically stationary residual is not a self-financing arbitrage unless the hedge package is executable.

## C.6 Dynamic cointegration cautions

Allowing \(\beta_t\) to move freely can manufacture an apparently stationary residual for almost any pair. Dynamic beta is credible only when:

- its process variance is tightly regularized;
- beta drift is slow relative to residual reversion;
- the relation is selected on economic grounds;
- out-of-sample innovations remain stable;
- break detection can suspend the strategy.

Conventional cointegration p-values do not apply unchanged after unrestricted time-varying parameter estimation. Use parametric bootstrap, simulation under the fitted null, and walk-forward convergence performance.

---

# Appendix D. Measuring mean reversion

## D.1 AR(1) model

Let

\[
z_t=a+\phi z_{t-1}+\varepsilon_t,
\qquad \varepsilon_t\sim(0,\sigma_\varepsilon^2).
\]

For \(|\phi|<1\), the unconditional mean and variance are

\[
\mu=\frac{a}{1-\phi},
\qquad
\operatorname{Var}(z_t)=\frac{\sigma_\varepsilon^2}{1-\phi^2}.
\]

The conditional forecast is

\[
\mathbb E_t[z_{t+h}]
=\mu+\phi^h(z_t-\mu),
\]

and the convergence fraction is

\[
q(h)=1-\phi^h.
\]

For \(0<\phi<1\), the half-life in observation intervals is

\[
h_{1/2}=\frac{\log(1/2)}{\log\phi}.
\]

The forecast variance is

\[
\operatorname{Var}_t(z_{t+h})
=\sigma_\varepsilon^2\frac{1-\phi^{2h}}{1-\phi^2}.
\]

Near the unit root, OLS estimates of \(\phi\) have material finite-sample bias and half-life is highly nonlinear. Use block bootstrap or median-unbiased confidence intervals, and report a distribution of half-life rather than only a point estimate.

## D.2 AR(p) and impulse-response half-life

For

\[
z_t=a+\sum_{j=1}^{p}\phi_jz_{t-j}+\varepsilon_t,
\]

stationarity requires all roots of the autoregressive polynomial to lie outside the unit circle. Construct the companion matrix \(F\); the expected response at horizon \(h\) is obtained from \(F^h\). Define the half-life as the first horizon at which the absolute impulse response or expected deviation falls below one half of its initial value. Oscillatory models may cross the mean before their envelope has halved, so both crossing time and envelope half-life should be reported.

## D.3 Exact OU likelihood for irregular observations

For

\[
dz_t=\kappa(\mu-z_t)dt+\sigma dW_t,
\qquad \kappa>0,
\]

and observations separated by \(\Delta_j=t_j-t_{j-1}\),

\[
z_{t_j}\mid z_{t_{j-1}}
\sim
\mathcal N(m_j,V_j),
\]

where

\[
m_j
=\mu+e^{-\kappa\Delta_j}(z_{t_{j-1}}-\mu),
\]

\[
V_j
=\frac{\sigma^2}{2\kappa}
\left(1-e^{-2\kappa\Delta_j}\right).
\]

The conditional log-likelihood is

\[
\ell(\mu,\kappa,\sigma)
=-\frac12\sum_{j=2}^{n}
\left[
\log(2\pi V_j)
+\frac{(z_{t_j}-m_j)^2}{V_j}
\right].
\]

The continuous-time half-life is

\[
h_{1/2}=\frac{\log 2}{\kappa}.
\]

This exact transition is preferable to forward-filling stale bond marks and fitting a daily AR model.

## D.4 Latent OU with measurement error

Observed residuals satisfy

\[
z^{obs}_{i,t}=z^*_{i,t}+\nu_{i,t},
\qquad \nu_{i,t}\sim(0,R_{i,t}),
\]

while the latent state follows the OU transition. This is a linear Gaussian state-space model when the observation times and parameters are fixed. It separates true economic reversion from quote noise and produces posterior uncertainty for the latent residual.

## D.5 Direct horizon regressions

For a trading horizon \(h\), estimate

\[
z_{t+h}-z_t=a_h+b_hz_t+\varepsilon_{t+h}.
\]

Mean reversion implies \(b_h<0\), and the estimated convergence fraction is approximately \(-b_h\) when the equilibrium mean is zero. Because outcomes overlap, use heteroskedasticity-and-autocorrelation-consistent inference or block bootstrap. Report economic metrics in addition to p-values:

- realized spread and price convergence;
- hit rate;
- median time to exit;
- maximum adverse excursion;
- stop-before-target probability;
- net P\&L after all legs and costs.

## D.6 Robust standardization

A robust residual score is

\[
Z_{i,t}
=\frac{z_{i,t}-\operatorname{median}(z_{i,t-W:t-1})}
{1.4826\operatorname{MAD}(z_{i,t-W:t-1})}.
\]

A state-space innovation score is often superior:

\[
Z^{innov}_{i,t}=\frac{v_{i,t}}{\sqrt{F_{i,t}}},
\]

because it includes parameter and measurement uncertainty.

---

# Appendix E. Flexible least squares, Kalman filtering, and dynamic equilibrium

## E.1 Flexible least-squares objective

For response \(y_t\), predictors \(x_t\), and time-varying coefficients \(\beta_t\), flexible least squares solves

\[
\min_{\beta_{1:T}}
\sum_{t=1}^{T}(y_t-x_t^\top\beta_t)^2
+\mu\sum_{t=1}^{T-1}
\|\beta_{t+1}-\beta_t\|_2^2.
\]

The first term measures fit; the second penalizes coefficient movement. With the paper's parameterization

\[
\mu=\frac{1-\delta}{\delta},
\qquad 0<\delta<1,
\]

small \(\delta\) approximates static OLS and larger \(\delta\) permits faster coefficient drift.

The covariance-weighted generalization is

\[
J
=\sum_t
(y_t-H_t\beta_t)^\top R_t^{-1}(y_t-H_t\beta_t)
+\sum_t
(\beta_t-G_t\beta_{t-1})^\top Q_t^{-1}
(\beta_t-G_t\beta_{t-1}).
\]

For \(G_t=I\), scalar \(R_t=1\), and \(Q_t=\mu^{-1}I\), this reduces to FLS.

## E.2 Kalman-filter representation

Use

\[
\beta_t=G_t\beta_{t-1}+u_t,
\qquad u_t\sim(0,Q_t),
\]

\[
y_t=H_t\beta_t+\nu_t,
\qquad \nu_t\sim(0,R_t).
\]

Prediction:

\[
\widehat\beta_{t|t-1}=G_t\widehat\beta_{t-1|t-1},
\]

\[
P_{t|t-1}=G_tP_{t-1|t-1}G_t^\top+Q_t.
\]

Innovation and innovation variance:

\[
v_t=y_t-H_t\widehat\beta_{t|t-1},
\]

\[
F_t=H_tP_{t|t-1}H_t^\top+R_t.
\]

Update:

\[
K_t=P_{t|t-1}H_t^\top F_t^{-1},
\]

\[
\widehat\beta_{t|t}
=\widehat\beta_{t|t-1}+K_tv_t,
\]

\[
P_{t|t}
=(I-K_tH_t)P_{t|t-1}(I-K_tH_t)^\top
+K_tR_tK_t^\top.
\]

The final covariance expression is the Joseph form and is numerically safer than a one-sided update. Square-root filtering is recommended for large systems.

## E.3 Innovation likelihood and parameter estimation

For Gaussian quasi-likelihood, estimate hyperparameters in \(Q_t\), \(R_t\), and the state dynamics by maximizing

\[
\ell
=-\frac12\sum_t
\left[
\log|F_t|+v_t^\top F_t^{-1}v_t+m_t\log(2\pi)
\right].
\]

Alternatives include EM, Bayesian estimation, or nested walk-forward tuning. Hyperparameters must be selected without using future trading outcomes. Filtering is admissible for live signals; smoothing uses future observations and is restricted to historical diagnosis or parameter research.

## E.4 Two-timescale model for credit relative value

A production specification should distinguish slow fair-value drift from faster mispricing:

\[
s^{PA}_{i,t}
=x_{i,t}^\top\beta_{i,t}+z_{i,t}+\nu_{i,t},
\]

\[
\beta_{i,t}=\beta_{i,t-1}+u_{i,t},
\]

\[
z_{i,t}
=\mu_i+\phi_i(z_{i,t-1}-\mu_i)+\eta_{i,t}.
\]

Define the augmented state

\[
a_{i,t}
=\begin{bmatrix}\beta_{i,t}\\z_{i,t}\end{bmatrix}.
\]

Then

\[
a_{i,t}
=\begin{bmatrix}I&0\\0&\phi_i\end{bmatrix}a_{i,t-1}
+\begin{bmatrix}0\\(1-\phi_i)\mu_i\end{bmatrix}
+\begin{bmatrix}u_{i,t}\\\eta_{i,t}\end{bmatrix},
\]

\[
s^{PA}_{i,t}
=\begin{bmatrix}x_{i,t}^\top&1\end{bmatrix}a_{i,t}+\nu_{i,t}.
\]

For irregular observations, set \(\phi_{i,t}=e^{-\kappa_i\Delta t}\) and use the OU transition variance. Set \(R_{i,t}\) from bond-level liquidity. The process covariance of \(\beta_t\) should be small relative to residual-state variance so that temporary alpha is not immediately absorbed into a moving equilibrium.

## E.5 Identification safeguards

Dynamic equilibrium and mean-reverting residual are not automatically identifiable. Apply:

- different prior or process timescales for \(\beta_t\) and \(z_t\);
- economic restrictions such as \(\beta\) near one for own-curve relationships;
- hierarchical shrinkage across bonds;
- holdout tests of innovation calibration;
- synthetic-data recovery experiments;
- comparison against static beta, rolling OLS, and no-residual-state baselines.

A model that improves in-sample fit by moving \(\beta_t\) but destroys net convergence P\&L is not an improvement.

## E.6 Critical interpretation of Montana, Triantafyllopoulos, and Tsagaris

The paper's substantive contribution is the FLS/Kalman equivalence and an efficient online dynamic-regression mechanism. Its empirical application regresses daily S\&P 500 futures returns on contemporaneous constituent-return factors and trades the futures from the sign of the unexplained return. It does not establish a cointegrating relation in levels, does not estimate residual half-life, and does not form a demonstrated self-financing hedge package.

The backtest is best viewed as an algorithm illustration because it uses a March 2007 constituent list to construct a 1997--2005 historical predictor universe, retains only 432 stocks with complete histories, fills missing observations with previous values, reports gross performance, and assumes transaction costs are negligible. For credit, the paper therefore adds estimation machinery rather than evidence that a residual is economically compelled to converge.

---

# Appendix F. Signal economics, trade construction, and optimization

## F.1 Expected convergence and risk

For an AR(1) residual centered at zero,

\[
\mathbb E_t[z_{t+h}]=\phi^hz_t,
\]

so expected normalized price convergence is

\[
\mu^{RV}_{i,t}(h)
=(1-\phi_i^h)z_{i,t}\Pi_i(T_i-h).
\]

The approximate forecast variance of convergence P\&L is

\[
\left[\Pi_i(T_i-h)\right]^2
\sigma_{\varepsilon,i}^2
\frac{1-\phi_i^{2h}}{1-\phi_i^2}.
\]

A horizon expected-return forecast is

\[
\mu_i(h)
=\operatorname{Carry}_i(h)
+\operatorname{Rolldown}_i(h)
+\mu^{RV}_{i,t}(h)
-TC_i-FC_i-JL_i,
\]

where \(JL_i\) represents expected migration, default, recovery, or gap loss not captured by the Gaussian residual model.

## F.2 Entry hurdle

A minimum economic condition is

\[
q_i(h)|z_{i,t}|\Pi_i(T_i-h)
>
TC_i+FC_i+\operatorname{Buffer}_i.
\]

A stronger condition requires a sufficiently high probability of positive net P\&L:

\[
\Pr_t\bigl(\operatorname{PnL}_i(h)>0\bigr)>p_{min}.
\]

The probability should be calculated from the full forecast distribution or bootstrap, not from a normal approximation when residuals are heavy-tailed.

## F.3 Pair and basket construction

For target spread vector \(s_t\) and statistical spread \(z_t=w^\top s_t\), convert statistical weights into face notionals by accounting for RPV01. If \(w_i\) is expressed in spread units, a proportional notional vector is

\[
N_i\propto\frac{w_i}{\Pi_i}.
\]

Then scale and adjust the package to satisfy explicit risk constraints. Let \(H\) contain rates DV01, parallel CS01, curve slope, curvature, sector, country, and other exposures. A neutral package satisfies

\[
H^\top N=0
\]

for the selected hedge factors. Exact neutrality may be infeasible; residual exposures should be bounded and priced into the forecast risk.

## F.4 Portfolio optimization

Let \(w\) be portfolio positions, \(\mu\) expected net returns, \(\Sigma\) forecast covariance, and \(\Delta w=w-w_{old}\). A practical objective is

\[
\max_w
\left
\{
 w^\top\mu
-\frac{\lambda}{2}w^\top\Sigma w
-\sum_i c_i|\Delta w_i|
-\frac12\sum_i d_i(\Delta w_i)^2
\right\}.
\]

Subject to:

\[
A^\top w=b,
\]

\[
\underline w_i\le w_i\le\overline w_i,
\]

and limits on gross exposure, issuer, sector, rating, country, maturity, jump-to-default, liquidity, borrow, and turnover. The linear cost term approximates bid-offer; the quadratic term approximates market impact.

## F.5 Strategy families supported by the framework

The same architecture supports:

- leave-one-out own-issuer bond switches;
- same-issuer cointegrated pairs;
- three-bond curve butterflies;
- issuer-versus-peer or issuer-versus-sector baskets;
- rating compression and decompression;
- cash-CDS basis with explicit funding and deliverability controls;
- new-issue concession normalization;
- constant-maturity curve-factor momentum;
- slope-to-level spillover;
- sentiment-conditioned convergence and regime overlays.

Each strategy should be represented as an executable package with a common expected-return and risk model rather than as a standalone z-score.

---

# Appendix G. Structural breaks, validation, and implementation

## G.1 Break detection

Residual mean reversion should be suspended when evidence favors a new equilibrium. Useful diagnostics include:

- CUSUM or generalized likelihood ratio statistics on standardized innovations;
- rolling parameter and likelihood stability;
- Bai-Perron or other offline multiple-break analysis for research;
- cross-bond confirmation that the whole issuer is repricing;
- CDS, equity, and fundamental-event confirmation;
- abrupt deterioration in liquidity or borrow.

A two-regime residual model is

\[
z_t=\mu_{M_t}+\phi_{M_t}(z_{t-1}-\mu_{M_t})+\eta_t,
\]

where \(M_t\) is a latent Markov state. A normal state has \(|\phi_N|<1\); a repricing state may have \(\phi_B\) near or above one and a much larger innovation variance. Position size can be multiplied by the posterior probability of the normal state.

## G.2 Walk-forward research protocol

For each signal date:

1. build the point-in-time eligible universe;
2. construct prices, liquidity variables, ratings, and instrument terms known at that time;
3. fit curves and liquidity models using only historical observations;
4. estimate cointegration and mean-reversion parameters on a rolling or expanding training window;
5. choose hyperparameters inside a nested validation window;
6. generate the signal after the final available observation;
7. execute at the next realistically available bid or offer;
8. mark every leg consistently and include financing and borrow;
9. retain defaults, calls, maturities, downgrades, and removed securities.

## G.3 Statistical validation

For every candidate relationship, report:

- integration-order diagnostics and residual stationarity tests;
- rolling beta and equilibrium mean;
- AR/OU parameter confidence intervals;
- half-life distribution;
- innovation calibration and autocorrelation;
- structural-break frequency;
- direct-horizon convergence estimates;
- first-passage and adverse-excursion statistics;
- net out-of-sample P\&L and attribution;
- variance-ratio and lag-horizon robustness maps;
- PBO/CSCV, probabilistic or deflated Sharpe, and block-bootstrap uncertainty;
- sensitivity to execution delay, bid-offer, financing, and turnover assumptions;
- live divergence relative to pre-specified projection bands.

Testing many pairs creates data-mining bias. Restrict candidates economically, use a true holdout period, apply false-discovery controls, and report performance after all selection steps. A selected model should remain acceptable over a neighborhood of parameters and should not owe most of its P\&L to one issuer, period, or execution assumption.

## G.4 Live-monitoring state vector

A live signal record should contain at least:

\[
\begin{aligned}
\mathcal S_{i,t}=\{&
 e_{i,t},\widehat\ell_{i,t},\widehat z_{i,t},
 Z^{innov}_{i,t},\widehat\beta_{i,t},
 \widehat\phi_{i,t},\widehat h_{1/2,i},\\
& q_i(h),q_i^*(h),\Pi_i,TC_i,FC_i,
 MRP_{i,t},RA_{i,t},p^{conv}_{i,t},\\
& f^{level}_{t},f^{slope}_{t},f^{curvature}_{t},
 \Pr(M_t=\mathrm{normal}),\\
& \text{news and calendar state},
 \text{risk exposures}\}.
\end{aligned}
\]

This makes the trade auditable: the system can explain whether a position exists because of carry, rolldown, liquidity-adjusted cheapness, estimated convergence, or a portfolio hedge.

---

# Appendix H. Technical extensions from the additional papers

## H.1 Hierarchical panel error-correction model

Let \(c_{g,t}\in\mathbb R^J\) contain constant-maturity par-spread nodes for group \(g\), and let \(x_{g,t}\in\mathbb R^K\) contain structural drivers. A hierarchical cointegrating relationship is

\[
c_{g,t}=a_g+B_gx_{g,t}+u_{g,t},
\qquad
\operatorname{vec}(B_g)\sim
\mathcal N(\operatorname{vec}(\bar B_{k(g)}),\Omega_{k(g)}).
\]

The VECM is

\[
\Delta y_{g,t}
=\alpha_g\beta_g^{\top}y_{g,t-1}
+\sum_{j=1}^{p-1}\Gamma_{g,j}\Delta y_{g,t-j}
+d_g+\epsilon_{g,t},
\]

where \(y_{g,t}=[c_{g,t}^{\top},x_{g,t}^{\top}]^{\top}\). The cointegration rank, lag length, deterministic terms, and pooling level must be selected only within the training sample.

Useful production outputs are:

- the equilibrium curve \(\widehat c^{eq}_{g,t}=\widehat a_g+\widehat B_gx_{g,t}\);
- the error-correction residual \(\widehat u_{g,t}\);
- the loading matrix \(\widehat\alpha_g\), which identifies which nodes adjust;
- uncertainty in \(\widehat c^{eq}\) and \(\widehat u\);
- stability diagnostics for \(\beta_g\), rank, and adjustment speeds.

## H.2 Common-trend decomposition

For a VECM with \(n\) variables and cointegration rank \(r\), there are \(n-r\) common stochastic trends. Let \(\beta_\perp\) and \(\alpha_\perp\) span the orthogonal complements of the cointegration and loading spaces. One long-run impact representation is

\[
C=\beta_\perp
\left(
\alpha_\perp^{\top}
\Gamma
\beta_\perp
\right)^{-1}
\alpha_\perp^{\top},
\]

with \(\Gamma=I-\sum_j\Gamma_j\) under the chosen VECM convention. The permanent innovation is related to \(C\epsilon_t\); the remaining component is transitory.

In production, do not rely on a single identification. Compare:

- Gonzalo-Granger component shares;
- Beveridge-Nelson or common-trend representations;
- a Bayesian structural time-series decomposition;
- a slow local-level fair-value state.

A decomposition is useful only when its transitory component predicts convergence more reliably than the simpler leave-one-out residual.

## H.3 Direct-horizon convergence estimation

For horizon \(h\), estimate

\[
\Delta_hz_{i,t}
=z_{i,t+h}-z_{i,t}
=a_h-q_hz_{i,t}+\gamma_h^{\top}W_{i,t}+\epsilon_{i,t+h}.
\]

The predicted price convergence is

\[
\widehat{PL}^{conv}_{i,t}(h)
=
\widehat q_{i,t}(h)
\,z_{i,t}
\,10^{-4}
\,\Pi_{i,t+h}^{forecast}
\,N_i,
\]

when spreads are in basis points and \(N_i\) is notional. For packages, aggregate by leg with signed notionals and horizon RPV01.

Because targets overlap, use one or more of:

- Newey-West bandwidth at least \(h-1\);
- issuer and date two-way clustered standard errors;
- circular or stationary block bootstrap;
- non-overlapping robustness samples;
- purged walk-forward folds.

Report calibration by predicted-convergence decile, liquidity bucket, spread regime, and event state rather than only a pooled \(R^2\).

## H.4 Competing-risk convergence model

Let \(T_C\) be time to convergence and \(T_B\) time to a structural break or credit event. Estimate cause-specific hazards

\[
\lambda_C(t|X)=\lambda_{C,0}(t)\exp(X^{\top}\beta_C),
\qquad
\lambda_B(t|X)=\lambda_{B,0}(t)\exp(X^{\top}\beta_B).
\]

The cumulative incidence of convergence before horizon \(h\) is

\[
F_C(h|X)
=
\int_0^h
S(u|X)\lambda_C(u|X)\,du,
\]

where

\[
S(u|X)=
\exp\left[-\int_0^u(\lambda_C(v|X)+\lambda_B(v|X))dv\right].
\]

This framework is preferable to labeling every non-convergence as the same failure. It distinguishes slow persistence from an adverse fundamental break.

## H.5 Hierarchical market-impact model

A flexible trade-level specification is

\[
\frac{|\Delta P_{n}|}{\sigma^{eff}_{i,t}}
=
\eta_{i,t}
\left(
\frac{|q_n|}{V^{eff}_{i,t}}
\right)^{\delta_{k,t}}
\exp(Z_n^{\top}\rho)
+\epsilon_n,
\]

where \(Z_n\) contains direction, RFQ dealer count, quote dispersion, time of day, event flags, and market stress. Use a robust likelihood or quantile model because impact distributions are heavy-tailed.

For instruments with many zero or unchanged marks, use a hurdle model:

\[
\Pr(|\Delta P_n|>0)=\operatorname{logit}^{-1}(X_n^{\top}\theta),
\]

followed by a conditional impact model for non-zero moves. This mirrors the price-impact paper's recognition that discrete short-interval price changes are probabilistic rather than deterministic.

## H.6 Optimal target change with concave costs

Given current position \(w_{t-1}\) and desired alpha \(\mu_t\), solve

\[
\max_w
\left[
\mu_t^{\top}w
-\frac{\lambda}{2}w^{\top}\Sigma_tw
-\sum_i c_{1,i}|w_i-w_{i,t-1}|
-\sum_i c_{2,i}|w_i-w_{i,t-1}|^{1+\delta_i}
\right]
\]

subject to exposure, liquidity, borrow, jump-to-default, and concentration constraints. The nonlinear term naturally creates a no-trade region and gradual exposure changes without imposing arbitrary 0.25x steps.

## H.7 Momentum-confirmation state model

Let \(M_t\) be spread-factor momentum and \(C_t\) the independent confirmation vector. A two-state hidden Markov model can be written as

\[
S_t\in\{\text{continuation},\text{reversal}\},
\]

\[
\begin{bmatrix}M_t\\C_t\end{bmatrix}
\mid S_t=s
\sim\mathcal D(\mu_s,\Sigma_s),
\qquad
\Pr(S_t=s'|S_{t-1}=s)=P_{ss'}.
\]

The continuation probability

\[
p_t^{trend}=\Pr(S_t=\text{continuation}|\mathcal F_t)
\]

scales the momentum sleeve and reduces convergence sizing when continuation is adverse. A regularized logistic classifier is a simpler benchmark and should be preferred unless the state model adds stable calibration.

## H.8 Execution-window optimization

For candidate execution window \(u\), define

\[
L(u,q)
=\widehat{BidOffer}(u,q)
+\widehat{Impact}(u,q)
+\widehat{TimingVariance}(u,q)
+\widehat{HedgeBasisRisk}(u,q)
+\widehat{AlphaDecay}(u).
\]

Choose the schedule that minimizes total expected loss, not simply quoted spread. For multi-leg packages, solve jointly or sequence legs according to liquidity and jump risk. The execution record should allow ex-post decomposition into:

- decision-to-arrival loss;
- arrival-to-execution slippage;
- spread capture or payment;
- market impact;
- hedge slippage;
- residual basis during execution;
- post-trade mark movement.

## H.9 Technical acceptance standard

An extension from these papers should enter production only if it satisfies all of the following:

1. the benchmark and enhanced models use identical point-in-time data and universe rules;
2. all publication, rating, and vendor-history lags are represented;
3. the forecast improves net direct-horizon calibration, not only in-sample fit;
4. parameter neighborhoods are stable;
5. the result survives realistic nonlinear cost and capacity assumptions;
6. performance is not concentrated in a single crisis or issuer;
7. live inputs have freshness and coverage monitors;
8. the extension has a documented fallback to the simpler model;
9. position and risk attribution remain auditable;
10. a pre-specified live divergence rule can disable the feature without disabling the full platform.

---

# Consolidated technical conclusion

The production architecture has six separate layers:

1. **Valuation:** survival curves, recovery, par-adjusted spread, RPV01, and leave-one-out fair value.
2. **Structural equilibrium:** hierarchical fundamentals, joint curve anchors, panel cointegration, and permanent/transitory classification.
3. **Local equilibrium:** liquidity adjustment, static or slowly varying cointegration, dynamic factor betas, and measurement uncertainty.
4. **Dynamics:** direct-horizon convergence, AR/OU or error correction, competing structural-break risk, and independent factor momentum.
5. **Trade economics and portfolio:** executable hedges, carry, rolldown, nonlinear cost, capacity, factor covariance, and constrained optimization.
6. **Execution and governance:** leg-specific scheduling, staggered cohorts, point-in-time validation, shadow trading, monitoring, and kill switches.

Flexible least squares belongs in the local-equilibrium layer as a disciplined mechanism for slowly changing hedge ratios. Panel fair value belongs in the slow structural layer. Momentum belongs in a distinct continuation sleeve and as a convergence gate. None should be allowed to absorb every large residual or to redefine fair value without attribution. A spread becomes a trade only after its expected RPV01-weighted convergence and carry exceed complete package costs and survive jump-risk, liquidity, trend, structural-break, capacity, and model-uncertainty checks.

---

# Bibliography

- de Kock, G. (2008). *A New Fair-Value Model for G10 Currencies*. J.P. Morgan Global FX Strategy, 6 September 2008.
- de Kock, G. (2009). *Trading and Hedging Long-Term FX Fundamentals with J.P. Morgan's Fair-Value Model*. J.P. Morgan Investment Strategies No. 55, 29 April 2009.
- Giacomelli, D. (2000). *An Introduction to J.P. Morgan's Emerging Markets Real Exchange Rate Model: Theory and Econometrics*. J.P. Morgan Emerging Markets Research, 3 April 2000.
- Gonzalo, J., and Granger, C. W. J. (1995). *Estimation of Common Long-Memory Components in Cointegrated Systems*. Journal of Business & Economic Statistics, 13(1), 27-35.
- Kolanovic, M., and Wei, Z. (2015). *Momentum Strategies Across Asset Classes: Risk Factor Approach to Trend Following*. J.P. Morgan Quantitative and Derivatives Strategy, 15 April 2015.
- Normand, J., and Franklin-Lyons, M. (2009). *FX Alpha Strategies in 2010*. J.P. Morgan Global FX Strategy, 24 November 2009.
- Younger, J., Iglesias, A., and Sarkar, D. (2016). *24 Hour Party People Redux: Global Liquidity in U.S. Treasury Futures*. J.P. Morgan North America Fixed Income Strategy, 27 January 2016.
- Younger, J., Sarkar, D., and Salem, M. (2017). *Drivers of Price Impact and the Role of Hidden Liquidity*. J.P. Morgan North America Fixed Income Strategy, 13 January 2017.
- Anand, V., Natividade, C., Capra, J., Mesomeris, S., Moniz, A., Osiol, J., Tentes, A., and Ward, P. (2017). *Protect, Diversify or Track Your Core*. Deutsche Bank Quantcraft, 17 August 2017.
- Gonzalez, J. (2021). *Speeding Into the Curve*. Deutsche Bank Quantcraft, 20 October 2021.
- Natividade, C. (2013). *Gearing into Reverse*. Deutsche Bank Quantcraft, 2 October 2013.
- Tomasi, G., Gillespie, C., Natividade, C., Zhang, G., and Zlicar, B. (2022). *News-based Alphas for Cash Equity Portfolios*. Deutsche Bank Quantcraft, 21 October 2022.
- Zhang, G., Anand, V., Gillespie, C., Natividade, C., Tomasi, G., and Zlicar, B. (2022). *Catching the Sentiment Waves*. Deutsche Bank Quantcraft, 22 November 2022.
- Zlicar, B. (2020a). *The Intraday Lab: Trading the Clock*. Deutsche Bank Quantcraft, 8 June 2020.
- Zlicar, B. (2020b). *The Intraday Lab: Catching the Beat*. Deutsche Bank Quantcraft, 2 December 2020.
- Bai, J., and Perron, P. (1998). *Estimating and Testing Linear Models with Multiple Structural Changes*. Econometrica, 66(1), 47-78.
- Engle, R. F., and Granger, C. W. J. (1987). *Co-Integration and Error Correction: Representation, Estimation, and Testing*. Econometrica, 55(2), 251-276.
- Gatev, E., Goetzmann, W. N., and Rouwenhorst, K. G. (2006). *Pairs Trading: Performance of a Relative-Value Arbitrage Rule*. Review of Financial Studies, 19(3), 797-827.
- Johansen, S. (1991). *Estimation and Hypothesis Testing of Cointegration Vectors in Gaussian Vector Autoregressive Models*. Econometrica, 59(6), 1551-1580.
- Kalman, R. E. (1960). *A New Approach to Linear Filtering and Prediction Problems*. Journal of Basic Engineering, 82(1), 35-45.
- Martin, R. J. (2024). *The Credit Spread Curve I: Fundamental Concepts, Fitting, Par-Adjusted Spread, and Expected Return*. arXiv:2201.01330v3.
- Montana, G., Triantafyllopoulos, K., and Tsagaris, T. (2009). *Flexible Least Squares for Temporal Data Mining and Statistical Arbitrage*. Expert Systems with Applications, 36(2), 2819-2830. DOI: 10.1016/j.eswa.2008.01.062.
- Newey, W. K., and West, K. D. (1987). *A Simple, Positive Semi-Definite, Heteroskedasticity and Autocorrelation Consistent Covariance Matrix*. Econometrica, 55(3), 703-708.
- Phillips, P. C. B., and Ouliaris, S. (1990). *Asymptotic Properties of Residual Based Tests for Cointegration*. Econometrica, 58(1), 165-193.
- Stock, J. H., and Watson, M. W. (1993). *A Simple Estimator of Cointegrating Vectors in Higher Order Integrated Systems*. Econometrica, 61(4), 783-820.
- Tesfatsion, L., and Kalaba, R. (1989). *Time-Varying Linear Regression via Flexible Least Squares*. Computers & Mathematics with Applications, 17(8-9), 1215-1245.
- Triantafyllopoulos, K., and Montana, G. (2011). *Dynamic Modeling of Mean-Reverting Spreads for Statistical Arbitrage*. Computational Management Science, 8, 23-49. DOI: 10.1007/s10287-009-0105-8.
