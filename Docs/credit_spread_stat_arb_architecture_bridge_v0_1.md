---
title: "How the Later Ideas Fit the Original Credit-Spread Strategy Framework"
subtitle: "A bridge from survival-curve valuation to signals, trades, execution, and portfolio construction"
author: "Technical integration note"
date: "June 2026"
toc: true
numbersections: true
geometry: margin=0.78in
fontsize: 10pt
colorlinks: true
header-includes:
  - |
    \usepackage{booktabs}
    \usepackage{longtable}
    \usepackage{array}
    \usepackage{xcolor}
    \usepackage{microtype}
    \setlength{\LTpre}{4pt}
    \setlength{\LTpost}{4pt}
    \renewcommand{\arraystretch}{1.15}
---

# Executive answer

The missing connection is simple but important:

> **The original spread-curve framework is the economic valuation and residual-generation layer. Most of the later ideas are not new strategies. They are optional modules that improve how the original residual is estimated, forecast, filtered, converted into a trade, and executed.**

The original framework supplies four core objects:

1. a survival-based fair-value curve;
2. a par-adjusted spread for each bond;
3. a leave-one-out rich/cheap residual;
4. carry, rolldown, and RPV01 for translating that residual into expected return.

The original statistical-arbitrage ideas then use those objects in different packages: own-issuer switches, same-issuer pairs, butterflies, issuer-versus-peer trades, rating compression, cash-CDS basis, new-issue concession, and carry-rolldown-relative-value portfolios.

The later research fits around those strategies as follows:

- **FLS/Kalman filtering** optionally makes the fair-value relation and hedge ratio dynamic.
- **Cointegration** tests whether a level relation is sufficiently stable to support a convergence trade.
- **AR, OU, VECM, and direct-horizon models** estimate how much of the residual is likely to close and how quickly.
- **Bond-level liquidity** controls observation reliability, persistent liquidity premium, transaction cost, and capacity.
- **Momentum, news, and sentiment** decide whether a residual should be faded now, reduced, or vetoed because the bond may be leading a genuine repricing.
- **PCA and curve factors** improve hedge construction and create a separate curve-momentum sleeve.
- **Price-impact and execution research** determines whether the signal is tradable after size, timing, and package costs.
- **Position-level covariance models** combine the resulting trades into a portfolio.

None of these additions changes the economic definition of par-adjusted spread or replaces the survival curve.

# 1. The complete architecture in one diagram

```text
RAW BOND / CDS DATA
        |
        v
[1] ECONOMIC VALUATION
    Survival curves, recovery, risk-free discounting,
    par-adjusted spread, RPV01, carry and rolldown
        |
        v
[2] BASELINE FAIR VALUE
    Leave-one-out issuer curve, rating curve, peer curve,
    CDS curve, or new-issue reference
        |
        v
[3] BASELINE DISLOCATION
    e_curve = observed par-adjusted spread - fitted fair spread
        |
        +------------------------------+
        |                              |
        v                              v
[4A] OPTIONAL DYNAMIC EQUILIBRIUM   [4B] STATIC BASELINE RETAINED
     FLS / Kalman / hierarchical       when coefficient 1 and zero
     beta / slow liquidity premium     intercept are economically right
        |                              |
        +---------------+--------------+
                        v
[5] CONVERGENCE OR CONTINUATION FORECAST
    AR / OU / VECM / direct-horizon regression / competing risks
    OR a separate curve-factor momentum model
                        |
                        v
[6] CONFIRMATION AND REGIME GATES
    issuer deterioration, spread momentum, CDS/equity confirmation,
    news/sentiment, structural breaks, data quality
                        |
                        v
[7] TRADE PACKAGE
    DV01-, CS01-, curve-factor-, sector-, and jump-risk-aware weights
                        |
                        v
[8] NET ECONOMICS AND EXECUTION
    bid-offer, borrow, funding, nonlinear impact, timing, fill risk
                        |
                        v
[9] PORTFOLIO
    position-level covariance, concentration, liquidity and risk limits
```

The key distinction is between **the object being valued** and **the statistical model used to forecast its correction**. The survival curve creates an economically meaningful dislocation. The subsequent modules estimate whether, when, and how that dislocation can be monetized.

# 2. What the original implementation already does

For bond $i$ on date $t$, the original framework produces a par-adjusted spread

$$
s^{PA}_{i,t},
$$

and a leave-one-out fitted spread at the bond's remaining maturity,

$$
\widehat{s}_{-i,t}(T_{i,t}).
$$

The baseline rich/cheap residual is

$$
e^{curve}_{i,t}
=
s^{PA}_{i,t}-\widehat{s}_{-i,t}(T_{i,t}).
$$

A positive residual means that the bond is wide, or cheap, relative to the chosen curve. Its approximate full-convergence price value is

$$
RV^{price}_{i,t}
\approx
e^{curve}_{i,t}\Pi_{i,t},
$$

with units handled consistently, where $\Pi_{i,t}$ is RPV01 or spread duration under the implementation convention.

This is already enough to define a baseline strategy:

$$
E[PNL_i(h)]
=
Carry_i(h)+Rolldown_i(h)
+q_i(h)RV^{price}_{i,t}
-Cost_i(h),
$$

where $q_i(h)$ is the expected fraction of the dislocation that closes over horizon $h$.

The original framework therefore already answers:

- what is fair value today;
- how cheap or rich the bond is;
- how much full convergence is worth;
- how much carry and rolldown are earned while waiting.

It does **not** by itself determine $q_i(h)$, distinguish temporary cheapness from structural repricing, or estimate executable cost. That is where the later ideas enter.

# 3. The original strategy families

The original ideas should be organized into four families because the later modules apply differently to each.

## 3.1 Issue-level convergence

These trades assume that a particular issue or local point on a curve is temporarily displaced:

- bond versus own issuer curve;
- same-issuer bond pair;
- three-bond butterfly;
- new-issue concession.

## 3.2 Cross-sectional convergence

These trades compare an issuer or group against a broader benchmark:

- issuer versus peer or sector curve;
- rating compression and decompression;
- sector or country dispersion;
- market-implied rating versus fundamental or public rating.

## 3.3 Instrument-basis convergence

These exploit inconsistent pricing of economically related instruments:

- cash bond versus CDS;
- cross-currency issuer basis;
- index versus constituents.

## 3.4 Continuation strategies

These are distinct from convergence and were added later:

- curve-factor momentum;
- slope-to-level spillover;
- potentially sector or rating momentum.

A continuation strategy does not say that a residual should close. It says that a fitted curve factor is likely to keep moving. It should therefore remain a separate sleeve with separate attribution.

# 4. Where each later idea belongs

## 4.1 Flexible least squares and Kalman filtering

FLS/Kalman is **not a new strategy**. It is an optional replacement for a static regression inside the fair-value or hedge-ratio step.

The static own-curve relation is

$$
s^{PA}_{i,t}
=
\widehat{s}_{-i,t}(T_{i,t})+e_{i,t}.
$$

This imposes an intercept of zero and a curve beta of one. That is economically attractive for many own-issuer trades and should be the default.

A dynamic relation is

$$
s^{PA}_{i,t}
=
a_{i,t}
+\beta_{i,t}\widehat{s}_{-i,t}(T_{i,t})
+\gamma_{i,t}^{\top}x_{i,t}
+z_{i,t}
+\nu_{i,t},
$$

with slowly evolving coefficients such as

$$
\beta_{i,t}=\beta_{i,t-1}+u_{i,t}.
$$

Here:

- $a_{i,t}$ can capture a slow issue-specific premium;
- $\beta_{i,t}$ can capture a changing hedge ratio;
- $x_{i,t}$ can include sector, sovereign, currency, or liquidity variables;
- $z_{i,t}$ is the faster candidate convergence residual;
- $\nu_{i,t}$ is measurement noise.

### When it is useful

FLS/Kalman is most useful when the economically appropriate relation genuinely drifts:

- same-issuer pair hedge ratios;
- issuer-versus-sector beta;
- cross-currency or sovereign sensitivity;
- cash-CDS mapping;
- changing issue-specific liquidity premium.

### When it is not useful

It is not automatically helpful for every bond-versus-own-curve trade. A highly adaptive beta can redefine away the very cheapness the strategy intends to trade. For that strategy, the static leave-one-out residual should remain the benchmark, and dynamic adjustments should be tightly constrained.

## 4.2 Cointegration

Cointegration is an **eligibility and model-validation tool for level relationships**. It does not generate fair value by itself, and it is not required for every strategy.

For a same-issuer pair,

$$
z_t=s^{PA}_{A,t}-\alpha-\beta s^{PA}_{B,t}.
$$

Cointegration asks whether $z_t$ is stationary even if the two spread levels are individually persistent or nonstationary.

### Strongest applications

- same-issuer pairs;
- constrained three-bond baskets;
- issuer versus peer basket when structural similarity is high;
- cash-CDS relations after contractual and maturity adjustments.

### Weaker applications

- rating compression and sector dispersion, where permanent structural divergence is plausible;
- new-issue concessions, which are event trades rather than long-run equilibrium relations;
- a bond's direct leave-one-out curve residual, which is already constructed as a cross-sectional deviation and may be modeled directly.

Cointegration therefore sits **between candidate selection and mean-reversion estimation**. It answers: "Is there evidence of a stable long-run relation worth modeling?" It does not answer: "How fast will the current deviation close?"

## 4.3 Mean-reversion measurement

AR, OU, VECM, and direct-horizon regressions estimate the missing $q_i(h)$ in the original expected-return equation.

For an AR(1) residual,

$$
z_{t+1}-\mu=\phi(z_t-\mu)+\varepsilon_{t+1},
$$

so the expected fraction closed over $h$ periods is

$$
q(h)=1-\phi^h.
$$

The half-life is

$$
h_{1/2}=\frac{\log(1/2)}{\log|\phi|}.
$$

For trading, direct-horizon estimation is often more useful:

$$
z_{t+h}-z_t=\alpha_h+\beta_h z_t+\varepsilon_{t+h}.
$$

Then $-\beta_h$ is an empirical estimate of the fraction of the starting residual that closes over horizon $h$, subject to model details.

Mean-reversion measurement applies to all convergence strategies. It does not apply to a dedicated curve-momentum sleeve, whose forecast has the opposite sign logic.

## 4.4 Per-bond liquidity

Liquidity enters the original strategies in **three separate ways** and must not be compressed into one score.

### Measurement reliability

The observation variance should be bond- and date-specific:

$$
R_{i,t}=g(\text{quote age},\text{bid-offer},\text{dealer count},
\text{quote dispersion},\text{trade recency},\text{volume}).
$$

A stale or dispersed mark receives less statistical weight and produces a smaller standardized innovation.

### Persistent liquidity premium

An off-the-run, small, hard-to-finance issue may rationally trade wider. That premium belongs in slow fair value, not in immediate trading cost.

### Execution and capacity

Bid-offer, market impact, borrow, funding, and hedge slippage belong in the net-return hurdle. A signal can be statistically strong and economically untradeable.

This separation is directly accretive to every original cash-bond strategy.

## 4.5 Momentum, news, and sentiment

These variables are primarily **state classifiers and confirmation gates for the original convergence trades**.

Suppose the own-curve residual says a bond is cheap. There are two interpretations:

1. temporary issue-specific dislocation, which should be bought;
2. the bond is the first instrument to price genuine issuer deterioration, in which case the rest of the curve may widen toward it.

A confirmation state uses independent information such as:

- issuer CDS and equity moves;
- broad spread momentum;
- synchronized widening across the issuer's bonds;
- rating or fundamental news;
- issuer-specific news sentiment and news volume;
- sector or sovereign deterioration.

The gate can be written

$$
q^{eff}_{i,t}(h)=q_{i,t}(h)G_{i,t},
\qquad 0\leq G_{i,t}\leq 1.
$$

The crucial point is that news and momentum do not replace the curve residual. They change confidence in convergence.

A separate curve-factor momentum strategy is different: it directly trades continuation in fitted level, slope, or curvature factors and should not be mixed into the definition of fair value.

## 4.6 PCA and curve factors

PCA belongs in two places.

First, it improves hedge construction. Fitted constant-maturity curve nodes can be decomposed into approximate level, slope, and curvature factors. A butterfly can then be neutralized to level and slope while retaining curvature exposure.

Second, it creates a separate strategy family. If slope or curvature changes show continuation, one can trade curve-factor momentum rather than fade every shape movement.

PCA should be applied to fitted constant-maturity curves or synchronized factor returns, not naively to raw spreads of bonds whose maturities age and whose marks are asynchronous.

## 4.7 Structural fair value and panel cointegration

The FX fair-value papers motivate a **slow structural anchor**, but this is mainly relevant to broader cross-sectional strategies rather than local own-issuer residuals.

A hierarchical specification might be

$$
s^{PA}_{i,t}
=
\underbrace{F^{market}_{t}+F^{rating}_{r(i),t}+F^{sector}_{g(i),t}}
_{\text{common structural fair value}}
+
\underbrace{u_{issuer(i),t}}
_{\text{issuer component}}
+
\underbrace{v_{i,t}}
_{\text{issue component}}.
$$

This helps:

- issuer-versus-peer trades;
- rating compression/decompression;
- sector and country dispersion;
- market-implied rating.

It is less necessary when an issuer has enough comparable bonds to support a direct leave-one-out issuer curve.

## 4.8 Price impact and execution models

Execution research sits after the signal and package are defined. It answers whether the strategy's expected edge survives implementation.

A simple nonlinear impact model is

$$
Impact_i(q)
=
\eta_i\sigma_i\left(\frac{|q|}{ADV_i^{eff}}\right)^{\delta_i},
$$

where effective volume may be inferred from RFQs, dealer responses, historical fill rates, and similar bonds rather than exchange volume.

For a package, costs must be estimated jointly:

$$
TC_{package}
\neq
\sum_j TC_j
$$

when legs are correlated, one-sided, or executed at different times. This is especially important for butterflies, cash-CDS basis, and new-issue trades.

## 4.9 Position-level covariance and portfolio construction

The original strategies ultimately produce positions in bonds, CDS, rates hedges, indices, and possibly FX hedges. Portfolio risk should therefore be estimated on the positions and their economic factors, not only on historical strategy return series.

This is an aggregation layer. It does not change which bond is cheap. It controls hidden concentration across strategies that may all be exposed to the same issuer, sector, rating, liquidity, or market-spread shock.

# 5. Strategy-by-strategy integration map

| Original strategy | Original signal | Most accretive later additions | Role of FLS/Kalman | Role of cointegration |
|---|---|---|---|---|
| Bond versus own issuer curve | Leave-one-out par-adjusted residual | Bond-level observation variance, slow liquidity premium, direct-horizon convergence, deterioration gate, package cost | Optional and tightly constrained; usually dynamic intercept or slow premium rather than free beta | Usually unnecessary as a first step |
| Same-issuer bond pair | Relative spread or two curve residuals | Dynamic hedge ratio, stationarity tests, VECM/OU speed, borrow and cost | High value | High value when legal and structural terms match |
| Three-bond butterfly | Belly residual versus wings | PCA level/slope/curvature hedging, dynamic wing weights, curvature trend-versus-reversion state, cross-impact | Useful for wing weights | Useful but not mandatory; constrained stationarity can help |
| Issuer versus peer curve | Issuer residual to sector/rating peers | Hierarchical fair value, partial pooling, dynamic issuer beta, sentiment and fundamental gate | Medium-high value | Useful only for genuinely comparable peers |
| Rating compression/decompression | Difference or ratio between fitted rating curves | Factor momentum, macro/liquidity regime, composition controls | Mainly at factor level | Generally weak as a strict requirement |
| Sector/country dispersion | Sector/country residual after common factors | Structural drivers, sovereign/commodity beta, panel model | Medium value | Conditional and fragile |
| Cash-CDS basis | Cash par-adjusted spread minus matched CDS spread | Contractual adjustments, funding/borrow, nonlinear cash impact, leg-specific execution | Useful for slow mapping drift | Potentially useful after matching terms |
| New-issue concession | New bond spread minus issuer fair curve | Event classifier, absorption capacity, staged entry, rapid decay estimate | Low value | Not relevant |
| Carry-rolldown-RV portfolio | Net expected return across bonds | Direct-horizon $q(h)$, full cost, uncertainty, position covariance | Depends on constituent strategy | Depends on constituent strategy |
| Curve-factor momentum | Momentum of fitted level/slope/curvature | PCA alignment, multi-horizon ensemble, risk adjustment, execution | Optional factor smoothing | Not relevant; this is continuation, not convergence |

# 6. Three worked examples

## 6.1 Own-issuer bond switch

Assume a bond has:

- observed par-adjusted spread: 185 bp;
- leave-one-out issuer fair spread: 160 bp;
- baseline residual: $+25$ bp;
- spread duration/RPV01 equivalent: approximately 4.2;
- full-convergence value: approximately 1.05 price points.

The original framework identifies the opportunity and its maximum economic value.

The later modules refine the decision:

1. A slow issue-liquidity premium is estimated at 6 bp. The faster candidate residual becomes 19 bp.
2. The 30-day direct-horizon model estimates 35% closure, so expected convergence is about 6.7 bp rather than 19 bp.
3. Carry and rolldown add 0.12 price points.
4. Bid-offer, hedge slippage, and expected impact cost 0.10 points.
5. CDS, equity, and news all confirm issuer deterioration, so the convergence gate falls to 0.4.

The original signal remains the starting point, but the final expected edge becomes too small. The correct decision may be **no trade**, not because the bond is no longer cheap to the curve, but because the probability of monetizing that cheapness is low.

## 6.2 Same-issuer pair

Suppose bonds A and B have matched seniority and currency but different maturities.

The original curve framework says A is 18 bp cheap and B is 5 bp rich. That suggests long A and short B.

The later modules answer the missing implementation questions:

1. Cointegration tests whether their level relation is historically stable.
2. FLS/Kalman estimates a slowly varying spread hedge ratio $\beta_t$.
3. AR/OU or VECM estimates how quickly the pair residual corrects.
4. The tradable weights are then adjusted for rates DV01, spread duration, curve slope, face notional, and borrow.
5. Package cost determines the minimum entry threshold.

This is the strategy where dynamic beta and cointegration fit most naturally.

## 6.3 Issuer versus peer basket

Suppose all bonds of issuer X are 30 bp wide to the BBB industrial curve.

The original framework identifies issuer-wide cheapness.

The later modules determine whether that cheapness is temporary:

1. A hierarchical model estimates X's normal beta to market, rating, sector, and sovereign factors.
2. A permanent/transitory or error-correction model separates slow structural rerating from temporary divergence.
3. Equity, CDS, news, and fundamental changes form a deterioration gate.
4. The peer basket is optimized to neutralize duration, rating, sector, and market-spread exposure.

Here the slow structural fair-value work is much more useful than in a local same-issuer curve switch.

# 7. What is mandatory, optional, and separate

## 7.1 Mandatory for the first production strategy

For the own-issuer relative-value MVP, the minimum coherent stack is:

1. survival-based curve fitting and par-adjusted spreads;
2. leave-one-out residuals;
3. bond-level data-quality and liquidity state;
4. direct-horizon expected convergence;
5. complete carry, rolldown, cost, financing, and borrow economics;
6. executable hedge package;
7. structural-break and deterioration vetoes;
8. point-in-time walk-forward validation.

## 7.2 Optional enhancements

Add only if they improve untouched out-of-sample performance and diagnostics:

- dynamic intercept or hedge ratio;
- cointegration for pairs and baskets;
- latent OU residual with measurement error;
- news/sentiment gate;
- hierarchical peer model;
- nonlinear impact model;
- factor covariance optimizer.

## 7.3 Separate strategies, not enhancements to the same signal

Keep these as separate sleeves:

- curve-factor momentum;
- slope-to-level spillover;
- rating or sector momentum;
- intraday seasonal or reversal strategies.

They can share valuation, risk, and execution infrastructure, but they should not redefine the meaning of the convergence residual.

# 8. The most important modeling rule

Do not let every model explain the same movement.

A practical decomposition is

$$
s^{PA}_{i,t}
=
\underbrace{s^{curve}_{i,t}}
_{\text{economic issuer/peer fair value}}
+
\underbrace{\ell^{slow}_{i,t}}
_{\text{persistent issue/liquidity premium}}
+
\underbrace{z^{fast}_{i,t}}
_{\text{candidate convergence residual}}
+
\underbrace{\nu_{i,t}}
_{\text{measurement noise}}.
$$

Each component has one job:

- the survival curve explains maturity, coupon, recovery, and credit quality;
- the slow state explains persistent structural differences;
- the fast residual is the alpha candidate;
- observation noise reflects stale or uncertain prices;
- transaction cost is kept outside the fair-value equation.

If the dynamic beta is too flexible, it absorbs $z^{fast}$. If liquidity is represented only as a regression factor, stale marks may look like alpha. If cost is embedded in fair value, economic attribution becomes impossible.

# 9. Recommended reading and implementation order

The documents should be read in this order:

1. **This bridge note:** understand the system architecture and which modules apply to which strategy.
2. **Main strategy document v0.5:** detailed strategy definitions, liquidity, cointegration, mean reversion, research reviews, and technical appendices.
3. **Dynamic equilibrium/FLS/Kalman companion:** use only when implementing dynamic fair value, hedge ratios, or observation uncertainty.
4. **Incremental implementation plan:** convert the selected MVP into data, research, validation, execution, and production work packages.

The corresponding build order should be:

1. own-issuer static leave-one-out residual;
2. liquidity, cost, and direct-horizon convergence;
3. executable package and deterioration gate;
4. dynamic intercept or pair beta where clearly justified;
5. cointegrated pair and butterfly extensions;
6. hierarchical peer and rating strategies;
7. separate curve-momentum sleeve;
8. aggregate portfolio optimizer.

# 10. Final synthesis

The original spread-curve implementation remains the center of the system. It defines **what is cheap or rich and what convergence is worth**.

The later ideas answer different downstream questions:

- **FLS/Kalman:** should fair value or the hedge ratio drift?
- **Cointegration:** is the level relationship credible enough to trade?
- **Mean-reversion models:** how much should close over the holding horizon?
- **Liquidity model:** is the observation reliable, is some spread structural, and what will it cost to trade?
- **Momentum/news/sentiment:** is the residual likely to converge, or is it leading a real repricing?
- **PCA:** which curve factor is being traded and how should it be hedged?
- **Execution model:** can the expected edge be captured at the intended size?
- **Portfolio model:** how do several approved trades interact?

The practical hierarchy is therefore:

> **Value correctly first, forecast convergence second, gate for deterioration third, construct and cost the package fourth, and only then allocate capital.**

# References

- Martin, R. J. (2024), *The Credit Spread Curve I: Fundamental Concepts, Fitting, Par-Adjusted Spread, and Expected Return*.
- Montana, G., Triantafyllopoulos, K., and Tsagaris, T. (2007), flexible least squares and adaptive statistical-arbitrage framework.
- J.P. Morgan and Deutsche Bank research notes reviewed in the main strategy document, covering fair value, momentum, sentiment, liquidity, price impact, and portfolio construction.
