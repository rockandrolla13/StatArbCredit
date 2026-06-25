---
title: "Dynamic Equilibrium Estimation for Credit Spread Statistical Arbitrage"
subtitle: "Flexible Least Squares, Kalman Filtering, Liquidity-Aware Innovations, Cointegration, and Mean-Reversion Control"
author: ""
date: "25 June 2026"
toc: true
geometry: margin=0.85in
fontsize: 10pt
colorlinks: true
linkcolor: NavyBlue
urlcolor: NavyBlue
header-includes:
  - |
    \usepackage{booktabs,longtable,array,mathtools,bm,amsthm}
  - |
    \usepackage[most]{tcolorbox}
  - |
    \newtcolorbox{keybox}{colback=blue!3!white,colframe=blue!45!black,boxrule=0.5pt,arc=2pt,left=6pt,right=6pt,top=5pt,bottom=5pt}
  - |
    \newtcolorbox{warningbox}{colback=orange!4!white,colframe=orange!55!black,boxrule=0.5pt,arc=2pt,left=6pt,right=6pt,top=5pt,bottom=5pt}
---

# Executive verdict

The flexible-least-squares paper adds a useful **dynamic-estimation layer** to the spread-curve framework. It does not add a complete statistical-arbitrage strategy, and its historical trading experiment should not be treated as evidence that credit residuals converge.

Its genuinely useful contribution is the controlled relaxation of a static hedge-ratio assumption. A regression relation can evolve gradually:

$$
y_t = x_t^\top \beta_t + \varepsilon_t,
$$

while the coefficient path is regularized:

$$
\min_{\beta_{1:T}}
\sum_{t=1}^{T}\left(y_t-x_t^\top\beta_t\right)^2
+\mu\sum_{t=2}^{T}\left\|\beta_t-\beta_{t-1}\right\|_2^2.
$$

This optimization has a state-space interpretation. In the simplest form,

$$
\beta_t=\beta_{t-1}+u_t,
\qquad
u_t=y_t-x_t^\top\beta_t,
$$

with process variance for $u_t$ inversely related to the FLS smoothness penalty. The Kalman representation makes online updating, forecast uncertainty, missing observations, and bond-specific measurement noise natural.

For credit, the method belongs **after economic curve construction and before convergence forecasting**:

```text
bond prices
  -> survival-curve valuation and par-adjusted spread
  -> leave-one-out issuer / sector fair-value variables
  -> dynamic equilibrium estimator (FLS / Kalman)
  -> latent residual and innovation uncertainty
  -> cointegration / AR / OU convergence model
  -> RPV01 P&L forecast, costs, hedge construction, and portfolio constraints
```

The recommended production model is not a free-running dynamic regression. It is a **two-timescale state-space model**:

$$
\begin{aligned}
s^{PA}_{i,t} &= x_{i,t}^\top\beta_{i,t}+z_{i,t}+\nu_{i,t},\\
\beta_{i,t} &= \bar\beta_i+\Phi_{\beta,i}(\beta_{i,t-1}-\bar\beta_i)+u_{i,t},\\
z_{i,t} &= \mu_{z,i}+\phi_{i,t}(z_{i,t-1}-\mu_{z,i})+\eta_{i,t},\\
\nu_{i,t} &\sim (0,R_{i,t}).
\end{aligned}
$$

The equilibrium coefficients $\beta$ must move slowly. The residual $z$ is the faster candidate convergence state. The bond-date observation variance $R_{i,t}$ must rise when a mark is stale, dispersed, or otherwise unreliable.

> **Bottom line.** Retain the paper as a reference for dynamic hedge ratios, online state estimation, and uncertainty-aware innovations. Do not use its sign-reversal rule or gross backtest as validation of credit convergence alpha.

# 1. Scope and relationship to the existing spread-curve implementation

## 1.1 Economic valuation remains the first layer

The credit implementation already has an economically coherent valuation layer:

1. risky cash flows are priced using risk-free discount factors, survival probabilities, and recovery;
2. survival curves are fitted rather than smoothing raw Z-spreads;
3. par-adjusted spread removes the premium/discount-bond distortion;
4. a leave-one-out fitted curve gives a bond-specific fair-value reference;
5. RPV01 maps a spread dislocation into approximate price P&L;
6. carry, rolldown, and relative-value convergence are separated to avoid double counting.

For bond $i$ on date $t$, write

$$
e^{\text{curve}}_{i,t}
=
s^{PA}_{i,t}-\widehat{s}_{-i,t}(T_{i,t}),
$$

where $\widehat{s}_{-i,t}$ is fitted without bond $i$. The first-order price value of a spread dislocation is

$$
\Delta P_{i,t}\approx -100\,\Pi_{i,t}\,\Delta s_{i,t},
$$

where $\Pi_{i,t}$ is the bond's risky PV01 per unit notional under the implementation's spread convention.

FLS and Kalman filtering do **not** replace this layer. They answer a later question: how should the relation between the observed bond spread and its fair-value drivers evolve through time?

## 1.2 Why a second equilibrium layer may be useful

A raw curve residual assumes that the fitted curve enters with coefficient one and zero intercept:

$$
s^{PA}_{i,t}=\widehat{s}_{-i,t}(T_{i,t})+e_{i,t}.
$$

That restriction is attractive and often should be retained. It can nevertheless be too rigid when:

- a bond has a persistent issue-specific premium;
- the issuer's bonds have changing sensitivity to sector or market spreads;
- a sovereign or cross-currency component changes gradually;
- a bond's liquidity status changes through issuance, index entry, ageing, or declining outstanding amount;
- a pair or basket hedge ratio drifts through time.

A dynamic equilibrium layer lets these persistent relations move without forcing every deviation into the tradable residual.

## 1.3 The three quantities that must not be conflated

The implementation should distinguish:

| Quantity | Economic meaning | Where it belongs |
|---|---|---|
| Persistent liquidity premium | Compensation for holding a structurally less liquid bond | Fair-value regressors or a slow latent state |
| Measurement noise | Uncertainty in the current observed spread because the mark is stale or dispersed | Observation variance $R_{i,t}$ |
| Execution cost | Bid-offer, market impact, borrow, financing, and hedge slippage | Expected-return hurdle and optimizer |

Using one generic "liquidity score" for all three creates identification errors. A stale quote should be downweighted, not automatically classified as a cheap bond. A structurally illiquid bond can be fairly priced after allowing for its premium, but still expensive to trade.

# 2. Flexible least squares in detail

## 2.1 Static regression and its limitation

For a static linear model,

$$
y_t=x_t^\top\beta+\varepsilon_t,
$$

ordinary least squares minimizes

$$
C_{OLS}(\beta)=\sum_{t=1}^{T}(y_t-x_t^\top\beta)^2.
$$

The static coefficient assumption is often stronger than the economic hypothesis. A relationship can be persistent without being constant.

## 2.2 The FLS objective

Flexible least squares estimates a full coefficient path. In the scalar-penalty version used by the paper,

$$
C_{FLS}(\beta_{1:T};\mu)
=
\sum_{t=1}^{T}(y_t-x_t^\top\beta_t)^2
+
\mu\sum_{t=2}^{T}(\beta_t-\beta_{t-1})^\top(\beta_t-\beta_{t-1}),
$$

where $\mu\ge 0$ controls smoothness.

- $\mu\rightarrow\infty$: coefficient changes are extremely costly and the solution approaches static OLS.
- $\mu\rightarrow 0$: coefficients can move nearly freely and may absorb noise or the very dislocation intended for trading.

The paper also uses the parameterization

$$
\mu=\frac{1-\delta}{\delta},
\qquad 0<\delta<1,
$$

under which larger $\delta$ corresponds to faster coefficient adaptation.

## 2.3 General weighted FLS

The production version should allow heteroskedastic observations and structured coefficient evolution:

$$
\begin{aligned}
C(\beta_{1:T})
={}&
\sum_{t=1}^{T}
(y_t-x_t^\top\beta_t)^\top R_t^{-1}(y_t-x_t^\top\beta_t)\\
&+
\sum_{t=2}^{T}
(\beta_t-G_t\beta_{t-1}-c_t)^\top
Q_t^{-1}
(\beta_t-G_t\beta_{t-1}-c_t).
\end{aligned}
$$

This form permits:

- a different observation variance for every bond and date;
- different process variances for intercept, issuer beta, sector beta, and liquidity beta;
- mean-reverting coefficients rather than random walks;
- parameter restrictions through $G_t$, $c_t$, and $Q_t$.

For example, a beta anchored near one can use

$$
\beta_t-1=\rho_\beta(\beta_{t-1}-1)+u_t,
\qquad |\rho_\beta|<1.
$$

## 2.4 Offline normal equations and the block-tridiagonal system

For the simple scalar-penalty model, differentiating with respect to an interior coefficient vector $\beta_t$ gives

$$
(x_tx_t^\top+2\mu I)\beta_t
-
\mu\beta_{t-1}
-
\mu\beta_{t+1}
=
x_ty_t,
\qquad 1<t<T.
$$

The boundaries are

$$
(x_1x_1^\top+\mu I)\beta_1-\mu\beta_2=x_1y_1,
$$

$$
(x_Tx_T^\top+\mu I)\beta_T-\mu\beta_{T-1}=x_Ty_T.
$$

Stacking all coefficients produces a block-tridiagonal linear system. This is useful for:

- retrospective research and smoothing;
- diagnosing whether online estimates lag the final full-sample path;
- efficient sparse numerical solution;
- simulation tests where the true coefficient path is known.

## 2.5 MAP interpretation

Suppose

$$
\begin{aligned}
\beta_t &= G_t\beta_{t-1}+c_t+u_t,
&u_t&\sim N(0,Q_t),\\
y_t &= x_t^\top\beta_t+\nu_t,
&\nu_t&\sim N(0,R_t).
\end{aligned}
$$

Ignoring constants, the negative log posterior of the complete state path is the weighted FLS objective above. Because the posterior is Gaussian, its mode and mean coincide.

A useful nuance is:

- minimizing over the **whole path conditional on all observations** corresponds to a Kalman smoother / Gaussian MAP path;
- the **online** recursion corresponds to the Kalman filter and uses only information available through date $t$.

For a live strategy, every signal must use the filtered or predicted state, never the smoothed state that contains future observations.

# 3. Kalman-filter representation

## 3.1 Prediction, innovation, and update

For the random-walk coefficient model,

$$
\beta_t=\beta_{t-1}+u_t,
\qquad
u_t=y_t-x_t^\top\beta_t,
$$

with $u_t\sim N(0,Q_t)$ and $\nu_t\sim N(0,R_t)$, the filter is:

**State prediction**

$$
\widehat\beta_{t|t-1}=\widehat\beta_{t-1|t-1},
$$

$$
P_{t|t-1}=P_{t-1|t-1}+Q_t.
$$

**One-step-ahead innovation**

$$
v_t=y_t-x_t^\top\widehat\beta_{t|t-1},
$$

$$
F_t=x_t^\top P_{t|t-1}x_t+R_t.
$$

**Kalman gain**

$$
K_t=P_{t|t-1}x_tF_t^{-1}.
$$

**State update**

$$
\widehat\beta_{t|t}
=
\widehat\beta_{t|t-1}+K_tv_t,
$$

$$
P_{t|t}
=
P_{t|t-1}-K_tF_tK_t^\top.
$$

For numerical robustness, the Joseph covariance update is preferable:

$$
P_{t|t}
=(I-K_tx_t^\top)P_{t|t-1}(I-K_tx_t^\top)^\top
+K_tR_tK_t^\top.
$$

## 3.2 Mapping the FLS penalty to process noise

In the normalization used by the paper, $R=1$ and

$$
Q=\mu^{-1}I.
$$

More generally, if $Q=qI$ and $R=r$, the path objective contains the relative penalty

$$
\mu=\frac{r}{q}.
$$

Only the ratio determines the smoothness of the conditional mean in this simple scalar setting. In a richer credit model, the absolute scales also matter for forecast variance, likelihood, and uncertainty-adjusted signal strength.

## 3.3 What the Kalman representation adds

The representation is accretive because it gives:

1. **online updating:** no arbitrary refit of a rolling regression is required;
2. **uncertainty:** $P_{t|t-1}$ and $F_t$ quantify uncertainty in equilibrium and the next observation;
3. **heteroskedastic observations:** $R_{i,t}$ can vary by bond and date;
4. **missing data:** the update can be skipped when no valid observation exists;
5. **likelihood-based tuning:** $Q$, $R$, and transition parameters can be selected from the innovation likelihood;
6. **diagnostics:** standardized innovations should be approximately centered, serially uncorrelated, and correctly scaled if the model is adequate.

## 3.4 Innovation likelihood

Under Gaussian errors, the log likelihood is

$$
\ell(\theta)
=-\frac{1}{2}\sum_{t=1}^{T}
\left[
\log(2\pi)+\log|F_t|+v_t^\top F_t^{-1}v_t
\right],
$$

where $\theta$ contains process variances, observation-variance parameters, and state-transition parameters.

This likelihood is a natural tuning objective, but maximizing it without economic restrictions can allocate too much variation to coefficient drift. Economic priors, hierarchical shrinkage, and out-of-sample convergence P&L must constrain the solution.

## 3.5 Filtering versus smoothing

A Rauch-Tung-Striebel smoother uses all observations through $T$ to estimate past states. Starting from the final filtered state, it works backward:

$$
J_t=P_{t|t}G_{t+1}^\top P_{t+1|t}^{-1},
$$

$$
\widehat a_{t|T}
=
\widehat a_{t|t}
+J_t(\widehat a_{t+1|T}-\widehat a_{t+1|t}),
$$

$$
P_{t|T}
=
P_{t|t}
+J_t(P_{t+1|T}-P_{t+1|t})J_t^\top.
$$

Smoothed states are useful for model diagnosis and historical decomposition. They are not admissible live trading signals.

# 4. Credit-specific state-space architecture

## 4.1 Choice of observation

The target should be economically comparable across bonds:

$$
y_{i,t}=s^{PA}_{i,t}.
$$

Raw Z-spread is a poor target because coupon and dollar-price effects can be mistaken for relative value. A return residual is also a different object: it describes contemporaneous unexplained P&L, not a level misalignment against a spread curve.

## 4.2 Candidate fair-value drivers

A practical feature vector is

$$
x_{i,t}
=
\begin{bmatrix}
1\\
\widehat s^{\text{issuer}}_{-i,t}(T_{i,t})\\
s^{\text{sector/rating}}_t(T_{i,t})\\
s^{\text{market}}_t\\
s^{\text{sovereign}}_t\\
L^{\text{premium}}_{i,t}
\end{bmatrix}.
$$

The vector need not include every variable for every strategy. Economic parsimony is preferable to explaining as much in-sample variance as possible.

The most important variable is normally the leave-one-out issuer curve. Sector, rating, sovereign, and market variables should enter only when they correspond to an exposure that will be hedged or intentionally retained.

## 4.3 Slow dynamic equilibrium plus fast residual

Define the augmented state

$$
a_{i,t}
=
\begin{bmatrix}
\beta_{i,t}\\
z_{i,t}
\end{bmatrix}.
$$

For fixed residual persistence $\phi_i$, a linear Gaussian specification is

$$
y_{i,t}=H_{i,t}a_{i,t}+\nu_{i,t},
\qquad
H_{i,t}=\begin{bmatrix}x_{i,t}^\top&1\end{bmatrix},
$$

$$
a_{i,t}=c_i+G_i a_{i,t-1}+w_{i,t},
$$

where

$$
G_i=
\begin{bmatrix}
\Phi_{\beta,i}&0\\
0&\phi_i
\end{bmatrix},
\qquad
c_i=
\begin{bmatrix}
(I-\Phi_{\beta,i})\bar\beta_i\\
(1-\phi_i)\mu_{z,i}
\end{bmatrix},
$$

and

$$
w_{i,t}\sim N(0,Q_{a,i,t}),
\qquad
\nu_{i,t}\sim N(0,R_{i,t}).
$$

This model separates:

- slow changes in equilibrium loadings $\beta$;
- a faster latent dislocation $z$;
- observation error $\nu$.

## 4.4 Structured process covariance

Do not use an unrestricted common $qI$ by default. A more defensible matrix is

$$
Q_{a,i,t}
=
\operatorname{diag}
\left(
q_{\alpha,i},
q_{\text{issuer},i},
q_{\text{sector},i},
q_{\text{market},i},
q_{\text{sovereign},i},
q_{\text{liq-premium},i},
q_{z,i}
\right).
$$

Typical restrictions are:

- $q_{\text{issuer}}$ very small, often with prior mean one;
- $q_{\text{sector}}$ and $q_{\text{market}}$ small to moderate;
- $q_{\text{liquidity premium}}$ slow but able to respond to structural issue changes;
- $q_z$ materially larger than slow-beta process variances, so a temporary dislocation is not immediately absorbed into fair value.

## 4.5 Hierarchical estimation

Many bonds have short histories. Bond-by-bond unconstrained estimation of all state parameters is unstable. Use partial pooling:

$$
\log q_{z,i}
=
\gamma_0
+
\gamma_{\text{rating}(i)}
+
\gamma_{\text{sector}(i)}
+
\gamma_{\text{maturity bucket}(i)}
+b_i,
$$

with $b_i$ shrunk toward zero. The same principle applies to $R_{i,t}$ coefficients, long-run residual mean, and persistence.

# 5. Liquidity on a per-bond basis

## 5.1 The answer

Liquidity is primarily a **bond-by-date** quantity. It also has issuer, sector, rating, currency, venue, and market-wide components, but those common components do not remove the need for issue-level measurement.

## 5.2 Observation variance

Set

$$
R_{i,t}=R_{\min}+\exp(\theta^\top h_{i,t}),
$$

where $h_{i,t}$ can contain standardized versions of:

- bid-offer spread;
- time since last executable quote or trade;
- number of trades or RFQs;
- quote-source dispersion;
- dealer count;
- TRACE or venue volume;
- price-revision frequency;
- days since issuance and residual amount outstanding;
- index membership and benchmark status;
- whether the observation is dealer composite, evaluated price, or transaction.

A large $R_{i,t}$ lowers the Kalman gain. The state then moves less in response to an unreliable observation.

## 5.3 Estimating the observation-noise model

Possible calibration targets include:

1. variance of transaction price minus contemporaneous composite mid;
2. next-valid-trade revision from the current mark;
3. cross-dealer dispersion;
4. variance of same-day quote updates after controlling for common curve moves;
5. realized filter innovations in a highly liquid reference set.

A practical model is

$$
\log \widehat{\operatorname{Var}}(\epsilon^{\text{mark}}_{i,t})
=
\theta_0+\theta^\top h_{i,t}+u_{i,t}^{(R)},
$$

estimated hierarchically and capped to prevent extreme gains or complete filter shutdown.

## 5.4 Persistent liquidity premium

Measurement uncertainty is not the same as a fair-value liquidity premium. A separate term can be modeled as

$$
\ell^{\star}_{i,t}
=
\gamma^\top g_{i,t}+b_{i,t},
$$

where $g_{i,t}$ contains structural liquidity characteristics and $b_{i,t}$ is a slow state. Then

$$
y_{i,t}=x_{i,t}^\top\beta_{i,t}+\ell^{\star}_{i,t}+z_{i,t}+\nu_{i,t}.
$$

A positive residual after this adjustment is closer to issue-specific cheapness rather than generic illiquidity compensation.

## 5.5 Missing and stale observations

Do not mechanically carry a stale spread forward as a fresh observation. Options are:

- mark the observation missing and perform only the prediction step;
- use the stale value but increase $R_{i,t}$ sharply with quote age;
- use interval or censored filtering when only bid and offer bounds are known;
- update with an executable side rather than a non-executable composite if the strategy will cross that side.

## 5.6 Robust filtering

Credit observations can contain bad prints and discontinuous repricing. Robust alternatives include:

- Student-$t$ observation errors;
- Huberized innovation updates;
- innovation clipping with an explicit data-quality flag;
- mixture models for normal observations and outliers;
- change-point states that temporarily increase $Q$ rather than treating every jump as noise.

Robustification should not suppress true credit events. Event flags, CDS moves, equity gaps, and cross-bond confirmation help distinguish a bad mark from genuine information.

# 6. The dislocation signal

## 6.1 Use the pre-update innovation

The one-step innovation is

$$
v_{i,t}
=
s^{PA}_{i,t}-H_{i,t}\widehat a_{i,t|t-1}.
$$

Its variance is

$$
F_{i,t}
=
H_{i,t}P_{i,t|t-1}H_{i,t}^\top+R_{i,t}.
$$

The standardized innovation is

$$
Z^{\text{innov}}_{i,t}
=
\frac{v_{i,t}}{\sqrt{F_{i,t}}}.
$$

This should be the primary surprise statistic because it is computed **before** the observation changes the fitted equilibrium.

## 6.2 Why the post-update residual is weaker

After updating,

$$
\widehat a_{i,t|t}
=
\widehat a_{i,t|t-1}+K_{i,t}v_{i,t}.
$$

The post-update fitting error is mechanically shrunk. If $Q_\beta$ is too large, the filter can almost erase the residual by moving the equilibrium coefficients. A strategy based on the post-update error can therefore understate the most interesting dislocations.

## 6.3 Innovation versus latent residual

The innovation contains both latent dislocation and observation noise. The filtered posterior of $z_{i,t}$ provides a second signal:

$$
Z^{z}_{i,t}
=
\frac{\widehat z_{i,t|t}-\mu_{z,i}}
{\sqrt{\operatorname{Var}(z_{i,t}|\mathcal F_t)}}.
$$

Recommended use:

- $Z^{\text{innov}}$: entry surprise and data-quality-aware dislocation;
- $Z^z$: persistent latent mispricing estimate;
- expected convergence P&L: final ranking and sizing metric.

## 6.4 Economic conversion

If the expected fraction of residual closure over horizon $h$ is $q_i(h)$, the approximate relative-value P&L for a long cheap bond is

$$
\mathbb E[\mathrm{RV\ P\&L}_{i,t\rightarrow t+h}]
\approx
100\,\Pi_{i,t+h}\,q_i(h)\,[\widehat z_{i,t}-\mu_{z,i}].
$$

The net score is

$$
\mu^{\text{net}}_{i,t}(h)
=
\mathrm{Carry}_{i,t}(h)
+
\mathrm{Rolldown}_{i,t}(h)
+
\mathrm{RV}_{i,t}(h)
-
TC_{i,t}(h)
-
FC_{i,t}(h)
-
EL_{i,t}(h).
$$

A statistically large innovation is not sufficient if the expected spread closure does not exceed transaction cost, financing, borrow, and event-risk hurdles.

# 7. Cointegration: what it is and where it belongs

## 7.1 Returns regression is not cointegration

A regression of contemporaneous daily returns,

$$
r^{\text{target}}_t=r_t^\top\beta_t+s_t,
$$

can produce an unexplained return $s_t$. It does not establish that a combination of spread or price **levels** is stationary. Cointegration is a statement about non-stationary levels sharing one or more common stochastic trends.

The relevant credit hypothesis is closer to

$$
s^{PA}_{i,t}
=
\alpha_i+\beta_i f_{i,t}+z_{i,t},
$$

where $f_{i,t}$ is a fair-value level and $z_{i,t}$ is stationary.

## 7.2 Static Engle-Granger workflow

For a candidate pair or bond-versus-curve relation:

1. establish that the spread levels are persistent and plausibly $I(1)$ over the test sample;
2. estimate the long-run relation using only training data;
3. test the residual for stationarity with finite-sample or bootstrap critical values;
4. test stability across subperiods and around known credit events;
5. estimate an error-correction model;
6. validate convergence and P&L out of sample.

The first-stage relation is

$$
y_t=\alpha+\beta x_t+z_t.
$$

A simple error-correction model is

$$
\Delta y_t
=
\lambda z_{t-1}
+
\gamma\Delta x_t
+\varepsilon_t,
\qquad \lambda<0.
$$

The expected tendency to close a positive equilibrium error is carried by $\lambda<0$.

## 7.3 Johansen and basket relations

For $m$ spread levels collected in $Y_t$, a VECM is

$$
\Delta Y_t
=
\Pi Y_{t-1}
+
\sum_{k=1}^{p-1}\Gamma_k\Delta Y_{t-k}
+\varepsilon_t,
$$

with

$$
\Pi=\alpha\beta^\top.
$$

The columns of $\beta$ define stationary combinations; $\alpha$ describes which instruments adjust to disequilibrium. This is useful for:

- three-bond issuer butterflies;
- bond/CDS baskets;
- issuer-versus-peer baskets;
- multiple maturity nodes on a constant-maturity curve.

The statistical cointegrating vector is not automatically an executable hedge. It must be converted into notionals and then projected onto rates DV01, spread DV01, curve, issuer, sector, and jump-to-default constraints.

## 7.4 Dynamic cointegration

A slowly varying equilibrium can be written

$$
q_{t-1}
=
y_{t-1}-\alpha_{t-1}-\beta_{t-1}x_{t-1},
$$

$$
\Delta y_t
=
\lambda_t q_{t-1}
+
\Gamma_t^\top\Delta x_t
+\varepsilon_t,
\qquad \lambda_t<0,
$$

with state equations for $\alpha_t$, $\beta_t$, and possibly $\lambda_t$.

This is more faithful to a changing credit relationship than a return-only FLS regression. It also creates a difficult identification problem: if $\beta_t$ can move quickly, almost any disequilibrium can be explained away by changing the equilibrium.

## 7.5 Testing caveat with dynamic betas

Standard Engle-Granger residual critical values assume a fixed first-stage cointegrating vector estimated under a particular asymptotic scheme. They do not retain their usual interpretation after freely fitting a rapidly varying $\beta_t$.

A defensible process is:

1. establish a static or tightly regularized long-run relation;
2. allow only slow beta drift;
3. use bootstrap or simulation under the complete state-space model;
4. monitor out-of-sample residual decay rather than relying only on in-sample unit-root p-values;
5. suspend trading when posterior convergence probability weakens.

## 7.6 When cointegration adds value

Cointegration is most useful when the traded relation is directly observable and hedgeable:

| Strategy | Cointegration value |
|---|---|
| Same-issuer bond pair | High, provided legal entity, seniority, currency, and optionality are aligned |
| Three-bond butterfly | High, especially with a stable one-dimensional stationary combination |
| Bond versus own issuer curve | Medium-high; the curve is estimated rather than directly traded, so hedge construction matters |
| Issuer versus peer basket | Medium; fundamentals and regime changes can create persistent breaks |
| Rating compression/decompression | Lower as a pure cointegration problem; better treated as a factor and regime model |
| Cash-CDS basis | Medium-high, but deliverability, funding, recovery, and liquidity create structural basis components |

# 8. Measuring mean reversion

## 8.1 Stationarity is not enough

A stationary residual may revert too slowly to cover costs, may have unstable parameters, or may jump during credit events. The strategy requires a horizon-specific estimate of expected closure and uncertainty.

## 8.2 AR(1) model

For a centered residual,

$$
z_t-\mu
=
\phi(z_{t-1}-\mu)+\eta_t,
\qquad \eta_t\sim N(0,\sigma_\eta^2),
$$

mean reversion requires

$$
|\phi|<1.
$$

The conditional expectation is

$$
\mathbb E_t[z_{t+h}]
=
\mu+\phi^h(z_t-\mu).
$$

The expected residual closure is

$$
\mathbb E_t[z_t-z_{t+h}]
=
(1-\phi^h)(z_t-\mu).
$$

Define

$$
q(h)=1-\phi^h.
$$

This is the natural convergence fraction for expected-return calculations.

The forecast variance is

$$
\operatorname{Var}_t(z_{t+h})
=
\sigma_\eta^2\sum_{j=0}^{h-1}\phi^{2j}
=
\sigma_\eta^2\frac{1-\phi^{2h}}{1-\phi^2}.
$$

## 8.3 Half-life

For $0<\phi<1$, the discrete half-life is

$$
h_{1/2}
=
\frac{\log(1/2)}{\log\phi}.
$$

When sampling interval is $\Delta$, the equivalent OU speed is

$$
\kappa=-\frac{\log\phi}{\Delta},
$$

so

$$
t_{1/2}=\frac{\log 2}{\kappa}.
$$

Negative $\phi$ implies oscillatory reversion and makes the simple half-life interpretation less useful. Near-unit-root estimates require bias correction, bootstrap intervals, or Bayesian shrinkage.

## 8.4 Ornstein-Uhlenbeck model

In continuous time,

$$
dz_t=\kappa(\mu-z_t)dt+\sigma dW_t.
$$

Over interval $\Delta$,

$$
z_{t+\Delta}
=
\mu+e^{-\kappa\Delta}(z_t-\mu)+\epsilon_{t+\Delta},
$$

with

$$
\epsilon_{t+\Delta}
\sim
N\left(
0,
\frac{\sigma^2}{2\kappa}(1-e^{-2\kappa\Delta})
\right).
$$

The OU model is convenient for irregular observation intervals, but a corporate-bond mark process also contains asynchronous and heteroskedastic measurement error. A state-space OU model is preferable to fitting OU directly to stale observed residuals.

## 8.5 Error-correction speed

For the scalar ECM

$$
\Delta z_t=\lambda z_{t-1}+\varepsilon_t,
$$

we have

$$
z_t=(1+\lambda)z_{t-1}+\varepsilon_t.
$$

Thus

$$
\phi=1+\lambda,
$$

and mean reversion requires

$$
-2<\lambda<0.
$$

In a multivariate VECM, the adjustment vector $\alpha$ reveals which legs respond to disequilibrium. This matters for execution: a theoretically stationary package may converge mainly because the supposedly hedging leg moves, not because the target bond corrects.

## 8.6 Direct horizon regressions

A model-free alternative estimates closure directly:

$$
z_{t+h}-z_t
=
a_h+b_h z_t+\epsilon_{t+h}.
$$

Mean reversion implies $b_h<0$. The expected convergence fraction can be estimated as approximately $-b_h$ after appropriate centering.

Because horizons overlap, standard errors should use block bootstrap, Newey-West corrections, or non-overlapping samples. Direct horizon regressions are especially useful for validating whether an AR/OU model produces realistic multi-week closure forecasts.

## 8.7 First-passage and holding-period measures

Trading relevance is better described by:

- probability of crossing the exit band before a maximum holding period;
- expected days to cross;
- probability of stop-out before convergence;
- distribution of maximum adverse excursion;
- expected net P&L conditional on entry score;
- fraction of residual closed after 5, 10, 20, and 60 business days.

For discrete AR models with costs, bands, and jumps, Monte Carlo simulation or empirical event studies are generally more reliable than forcing a closed-form first-passage approximation.

## 8.8 Time-varying AR model from the follow-up paper

The follow-up paper models the observed spread as

$$
y_t=A_t+B_t y_{t-1}+\epsilon_t,
$$

with dynamic parameters

$$
A_t=\varphi_1 A_{t-1}+\nu_{1,t},
\qquad
B_t=\varphi_2 B_{t-1}+\nu_{2,t}.
$$

Let

$$
\theta_t=\begin{bmatrix}A_t\\B_t\end{bmatrix},
\qquad
F_t=\begin{bmatrix}1\\y_{t-1}\end{bmatrix},
\qquad
\Phi=\operatorname{diag}(\varphi_1,\varphi_2).
$$

Then

$$
y_t=F_t^\top\theta_t+\epsilon_t,
$$

$$
\theta_t=\Phi\theta_{t-1}+\nu_t.
$$

Local mean reversion is monitored through

$$
|B_t|<1.
$$

A stronger production rule is posterior rather than point-estimate based:

$$
\Pr(|B_t|<1\mid\mathcal F_t)>p_{\min}.
$$

The paper's component-discounting approach inflates prior state variance using separate discount factors for $A_t$ and $B_t$. If $P_{t-1}=\operatorname{diag}(p_{11,t-1},p_{22,t-1})$, one convenient form is

$$
V_t=
\begin{bmatrix}
\delta_1^{-1}(1-\delta_1)\varphi_1^2p_{11,t-1}&0\\
0&\delta_2^{-1}(1-\delta_2)\varphi_2^2p_{22,t-1}
\end{bmatrix}.
$$

Then the prior variances are inflated by $1/\delta_1$ and $1/\delta_2$. Smaller $\delta$ means faster adaptation and greater parameter uncertainty.

## 8.9 Recommended mean-reversion dashboard

For every relationship and horizon, retain:

| Metric | Purpose |
|---|---|
| AR/OU persistence and confidence interval | Basic decay estimate |
| Half-life | Intuitive horizon summary |
| $q(h)=1-\phi^h$ | Expected closure used in P&L |
| Posterior $\Pr(|B_t|<1)$ | Current mean-reversion eligibility |
| Direct horizon slope $b_h$ | Model-free validation |
| First-passage probability | Exit feasibility |
| Parameter break score | Structural-change control |
| Net convergence P&L by entry decile | Actual economic validation |
| Innovation whiteness | State-space model adequacy |
| Stale-mark exposure | Guard against artificial low volatility |

# 9. The central identification problem: dynamic beta can absorb alpha

## 9.1 The problem

Suppose the target bond suddenly widens 25 bp. A flexible model can explain the move as:

1. a temporary residual that should converge; or
2. a permanent change in intercept or factor beta.

Both explanations can fit the observation. Without restrictions, the decomposition is not identified well enough for trading.

## 9.2 Two-timescale restrictions

The main defense is

$$
\operatorname{Var}(u_{\beta,t})
\ll
\operatorname{Var}(\eta_t),
$$

combined with persistent beta anchors. Practical restrictions include:

- issuer-curve beta prior mean close to one;
- sector and market beta drift slower than the target residual half-life;
- intercept drift slower than issue-specific convergence;
- liquidity-premium state updated from structural variables, not from every spread move;
- residual state allowed to react faster than equilibrium coefficients.

## 9.3 Staged versus joint estimation

Three designs should be compared.

### Staged model

1. estimate slow equilibrium betas on a long historical window or hierarchical panel;
2. freeze or slowly update those betas;
3. estimate residual mean reversion separately.

This is easier to audit and less prone to alpha absorption.

### Joint linear state-space model

Estimate $\beta$ and $z$ simultaneously using the augmented state. This is efficient if $Q$ is well identified and economically constrained.

### Regime-switching model

Allow a discrete state such as normal convergence, liquidity dislocation, and fundamental break. This is more realistic but requires substantially more data and careful prior control.

## 9.4 Diagnostics for variance allocation

Monitor:

- fraction of a new observation allocated to beta drift versus residual update;
- posterior correlation between beta states and residual state;
- sensitivity of signals to multiplying $Q_\beta$ and $Q_z$ by factors such as 0.5, 1, and 2;
- stability of entry ranking across neighboring hyperparameters;
- smoothed decomposition around known credit events;
- out-of-sample P&L attribution to coefficient drift and residual convergence.

A model that generates attractive backtests only when $Q_\beta$ is tuned to a narrow value is not robust.

## 9.5 Event-aware process noise

A confirmed structural event can justify temporarily increasing process noise:

$$
Q_{\beta,t}
=
Q_{\beta,0}\,[1+c\,I_t^{\text{break}}].
$$

The break indicator can use:

- rating action;
- earnings or guidance shock;
- M&A or liability-management event;
- large equity gap;
- broad simultaneous movement across the issuer's bonds;
- CDS repricing;
- covenant or legal development.

The increase should follow evidence of a break, not be triggered solely by the same residual that the strategy is considering trading.

# 10. Trade construction

## 10.1 Statistical coefficients are not face-notional weights

Suppose the target spread relation is

$$
s_i\approx\alpha+\sum_{j=1}^{m}\beta_j s_j.
$$

A first-order spread-risk hedge in face notionals $N_j$ satisfies approximately

$$
N_i\Pi_i\,ds_i
+
\sum_{j=1}^{m}N_j\Pi_j\,ds_j
\approx 0.
$$

If $ds_i\approx\sum_j\beta_j ds_j$, one starting point is

$$
N_j
=
-\frac{N_i\Pi_i\beta_j}{\Pi_j}.
$$

These weights then need adjustment for rates DV01, curve slope, recovery, currency, issuer, and jump-to-default exposures.

## 10.2 Constrained hedge optimization

Let $w$ contain target and hedge notionals. A practical hedge solves

$$
\min_w
\left\|A^\top w-b\right\|_W^2
+\lambda_{TC}\,\widehat{TC}(w)
+\lambda_L\,w^\top\Omega_Lw,
$$

subject to gross, concentration, borrow, and inventory limits.

Columns of $A$ can include:

- rates DV01 by key-rate bucket;
- issuer spread level;
- issuer curve slope and curvature;
- sector/rating factor CS01;
- sovereign or country beta;
- currency and cross-currency basis;
- jump-to-default and recovery exposure.

## 10.3 Strategy mapping

### Bond versus own issuer curve

**Usefulness of dynamic estimation:** high when the issuer curve beta or issue-specific premium drifts slowly.

**Signal:** pre-update innovation and filtered residual relative to a leave-one-out issuer curve.

**Hedge:** adjacent issuer bonds or issuer CDS plus rates hedges.

**Primary risk:** the allegedly cheap bond is leading a real issuer repricing.

### Same-issuer bond pair

**Usefulness:** very high. The dynamic beta is directly interpretable as a changing spread hedge ratio.

**Cointegration:** natural if legal entity, seniority, currency, and optionality match.

**Primary risk:** different covenants, recovery priority, calls, or liquidity regimes create a structural spread.

### Three-bond butterfly

**Usefulness:** high. A state-space model can update wing weights and isolate a latent belly residual.

**Cointegration:** Johansen or a constrained stationary combination can be useful.

**Primary risk:** sparse quotes make curvature appear stationary when marks are stale.

### Issuer versus sector or peer basket

**Usefulness:** medium-high. Dynamic issuer/sector beta is economically plausible.

**Cointegration:** weaker than same-issuer relations because fundamentals can permanently diverge.

**Primary risk:** model treats deteriorating fundamentals as temporary idiosyncratic widening.

### Rating compression/decompression

**Usefulness:** mainly as a dynamic factor and regime estimator, not a bond-level FLS residual.

**Primary risk:** rating buckets are endogenous to migration and composition.

### Cash-CDS basis

**Usefulness:** medium-high for a dynamic mapping between cash par-adjusted spread and CDS curve.

**Primary risk:** funding, deliverability, cheapest-to-deliver, recovery, and maturity mismatch are structural, not observation noise.

# 11. Critical evaluation of the FLS paper

## 11.1 What it genuinely contributes

The paper contributes:

- a parsimonious dynamic-regression objective;
- an online recursive implementation;
- an algebraic connection to Kalman filtering;
- coefficient and forecast uncertainty;
- a way to combine dimensionality reduction with dynamic regression.

Those ideas are directly useful as estimation machinery.

## 11.2 What it does not establish

It does not establish:

- a survival-based credit valuation framework;
- par-adjusted spread or RPV01 economics;
- cointegration of non-stationary spread levels;
- an estimated residual half-life;
- a cost-aware entry threshold;
- a self-financing market-neutral package;
- robustness in a point-in-time corporate-bond universe.

## 11.3 Its empirical spread is not a cointegrating error

The paper's trading spread is an unexplained contemporaneous return:

$$
s_t=a_t-r_t^\top\beta_t.
$$

That quantity can be useful for a directional forecast. It is not a tested stationary level relation. Calling it fair value or statistical arbitrage requires additional economic and econometric evidence.

## 11.4 Mean reversion is assumed by the sign rule

The trading decision is essentially

$$
\operatorname{position}_t=-\operatorname{sign}(s_t).
$$

An arbitrarily small residual receives the same direction as a large residual. There is no estimated $\phi$, $\kappa$, half-life, convergence probability, or cost hurdle.

## 11.5 Backtest weaknesses

The main weaknesses are:

1. the explanatory universe uses the S&P 500 constituent list observed in March 2007, then selects 432 stocks with complete 1997-2005 histories, creating survivorship and ex-post-universe bias;
2. results are gross and transaction costs are assumed negligible despite potentially frequent full reversals;
3. the smoothness parameter is explored over a grid without a fully nested walk-forward holdout;
4. only the S&P futures contract is traded, not the explanatory stock basket, so the experiment is not a demonstrated neutral arbitrage;
5. incremental PCA maximizes predictor variance, not fair-value relevance, convergence, or tradability;
6. the system can use a high-dimensional return relation that has no direct economic hedge mapping.

## 11.6 Correct interpretation

The backtest should be viewed as an algorithm demonstration. The paper supports the claim that FLS can update a dynamic regression efficiently. It does not support the stronger claim that the estimated residual is a durable, implementable convergence premium.

# 12. Estimation, tuning, and numerical implementation

## 12.1 Hyperparameters

The core hyperparameters are:

- state-transition coefficients $\Phi_\beta$ and $\phi_z$;
- process covariance $Q_\beta$ and $q_z$;
- observation-variance model $R_{i,t}$;
- long-run coefficient means $\bar\beta$;
- residual mean $\mu_z$;
- robust-observation parameters or change-point probabilities.

## 12.2 Selection methods

Candidate methods include:

1. maximum innovation likelihood;
2. EM for linear Gaussian state-space models;
3. Bayesian priors with MCMC or variational inference;
4. discount-factor parameterization;
5. nested walk-forward selection on net convergence P&L;
6. hierarchical empirical Bayes across bonds.

No single objective is sufficient. Likelihood selects a data model, while the trading strategy needs stable net economic forecasts.

## 12.3 Q/R confounding

A volatile observed series can be explained by large process noise $Q$ or large observation noise $R$. Bond liquidity features help identify $R$. Economic timescale restrictions help identify $Q_\beta$ versus $q_z$.

Recommended controls:

- estimate the $R$ feature model on quote/trade revision data where possible;
- set floors and caps for $R$;
- constrain beta process noise hierarchically;
- use simulation recovery tests;
- compare filtered and smoothed decompositions;
- evaluate innovation variance by liquidity decile.

## 12.4 State constraints

Useful transformations include:

$$
\phi=\tanh(\psi)
$$

to enforce $|\phi|<1$, and

$$
Q=LL^\top
$$

to enforce positive semidefiniteness.

If the issuer beta should remain positive and close to one, model

$$
\log\beta_t
$$

or a bounded transformed state, rather than unconstrained Gaussian beta, when the added nonlinearity is justified.

## 12.5 Initialization

Possible initialization:

- estimate static coefficients on a minimum warm-up window;
- set $\widehat\beta_{0|0}$ to economically motivated priors such as issuer beta one;
- use diffuse but finite covariance $P_0$;
- initialize residual mean and persistence from a pooled panel;
- do not trade until posterior uncertainty and innovation diagnostics pass minimum thresholds.

## 12.6 Asynchronous observations

Issuer bonds do not update simultaneously. A daily panel can falsely create lead-lag and mean reversion. Better options include:

- event-time updates whenever a valid quote or trade arrives;
- daily snapshots with quote-age-dependent $R$;
- nowcasting common factors from liquid CDS, index, rates, and equity variables;
- filtering each bond separately against synchronized factor states;
- excluding pairs with systematically mismatched mark timing.

## 12.7 Numerical stability

For production:

- use Cholesky or square-root filters when state dimension is material;
- symmetrize covariance matrices after updates;
- apply eigenvalue floors only with logging and diagnostics;
- use Joseph updates;
- avoid direct matrix inversion where linear solves suffice;
- test missing data, duplicate timestamps, and extreme $R$ explicitly;
- persist both predicted and filtered states for auditability.

# 13. Online algorithm

## 13.1 Daily or event-time filter

```python
for observation in ordered_observations:
    i, t = observation.bond_id, observation.timestamp

    # 1. Build economically valid target and predictors.
    y = par_adjusted_spread(observation)
    x = build_leave_one_out_features(i, t)

    # 2. Predict state.
    a_pred = c[i] + G[i] @ a_filt[i]
    P_pred = G[i] @ P_filt[i] @ G[i].T + Q[i, t]

    # 3. Build bond-date measurement variance.
    R = liquidity_measurement_variance(i, t, observation)

    # 4. Pre-update innovation and standardized surprise.
    H = concatenate([x, [1.0]])
    v = y - H @ a_pred
    F = H @ P_pred @ H.T + R
    z_innov = v / sqrt(F)

    # 5. Record signal before using the observation to update equilibrium.
    store_predicted_state(i, t, a_pred, P_pred, v, F, z_innov)

    # 6. Robust data-quality and event checks.
    if observation.invalid:
        a_filt[i], P_filt[i] = a_pred, P_pred
        continue

    # 7. Update.
    K = (P_pred @ H.T) / F
    a_filt[i] = a_pred + K * v
    I = identity(P_pred.shape[0])
    P_filt[i] = ((I - outer(K, H)) @ P_pred @
                 (I - outer(K, H)).T + outer(K, K) * R)

    # 8. Compute posterior residual, convergence probability, and net P&L.
    residual = extract_residual_state(a_filt[i])
    q_h = expected_convergence_fraction(i, t, horizon)
    rv_pnl = rpv01(i, t) * q_h * residual
    net_alpha = carry_roll(i, t, horizon) + rv_pnl - all_in_cost(i, t)

    # 9. Pass eligible signals to hedge and portfolio construction.
    if eligible(i, t, z_innov, residual, net_alpha):
        submit_candidate(i, t, net_alpha)
```

## 13.2 Mean-reversion monitor

For the time-varying AR state, calculate

$$
p^{MR}_{i,t}=\Pr(|B_{i,t}|<1\mid\mathcal F_t).
$$

Suggested controls:

- full eligibility when $p^{MR}_{i,t}\ge 0.95$;
- reduced sizing in an intermediate band;
- no new trades when the posterior interval overlaps or exceeds the unit circle materially;
- forced review when $B_t$ jumps or the innovation likelihood collapses.

## 13.3 Signal-to-trade gate

A candidate trade should pass all of:

1. valid par-adjusted spread and leave-one-out curve;
2. adequate quote/trade quality;
3. sufficiently large pre-update standardized innovation;
4. latent residual consistent with the innovation direction;
5. posterior mean-reversion probability above threshold;
6. expected convergence P&L above all-in cost and risk buffer;
7. executable hedge with acceptable residual factor exposures;
8. no structural-event veto;
9. position and liquidity limits.

# 14. Research and validation design

## 14.1 Model comparison ladder

At minimum compare:

1. static beta plus rolling residual z-score;
2. static beta plus AR/OU residual;
3. rolling OLS beta plus AR/OU residual;
4. FLS/Kalman dynamic beta without explicit residual state;
5. dynamic beta plus explicit AR residual state;
6. dynamic beta, residual state, and bond-date $R_{i,t}$;
7. robust or change-point extension.

The more complex model should survive an economic ablation test. It should improve net out-of-sample performance, calibration, and stability, not merely in-sample fit.

## 14.2 Point-in-time requirements

The historical system must preserve:

- bond universe and terms available on each date;
- ratings and sector classifications as then known;
- amount outstanding and index membership;
- calls, tenders, exchanges, defaults, and recoveries;
- issuer curve constituents;
- quote and trade timestamps;
- executable bid and offer sides;
- CDS contract terms and deliverability;
- financing and borrow availability.

## 14.3 Nested walk-forward design

For every test date:

1. fit curve parameters using only past information;
2. tune state-space hyperparameters inside the training window;
3. estimate mean-reversion parameters without future data;
4. generate the pre-update signal;
5. apply realistic execution lag and costs;
6. keep a final untouched holdout for model selection discipline.

## 14.4 Statistical diagnostics

The standardized innovations should be tested for:

- zero mean;
- unit variance by liquidity bucket;
- residual serial correlation;
- residual correlation with omitted factors;
- tail behavior and outlier frequency;
- stability across market regimes;
- calibration of predictive intervals.

## 14.5 Trading diagnostics

Report:

- gross and net convergence P&L;
- carry, rolldown, RV, transaction-cost, funding, and hedge attribution;
- hit rate and average payoff by signal decile;
- holding period and first-passage distribution;
- maximum adverse excursion;
- turnover and capacity;
- performance by liquidity, rating, sector, maturity, and strategy type;
- performance around rating actions, earnings, new issues, and market stress;
- residual rates, issuer, sector, and jump-to-default exposure.

## 14.6 Simulation recovery tests

Generate data with known:

- beta drift speed;
- residual half-life;
- liquidity-dependent $R$;
- missing observations;
- structural breaks;
- event jumps.

Then test whether the estimator recovers:

- the slow beta path;
- the latent residual;
- correct innovation variance;
- correct mean-reversion eligibility;
- stable expected-convergence forecasts.

A model that cannot separate beta drift from residual mean reversion in controlled simulation should not be trusted on noisy bond data.

# 15. Incremental integration sequence

## Stage 1: innovation-only overlay

Keep the existing leave-one-out curve residual. Add bond-date measurement variance and compute a liquidity-adjusted standardized surprise. Do not yet introduce dynamic betas.

**Deliverables**

- $R_{i,t}$ model;
- pre-update-equivalent standardized residual using fixed fair value;
- calibration by liquidity bucket;
- after-cost event study.

## Stage 2: slow dynamic intercept and issuer beta

Add only two dynamic states:

$$
\alpha_{i,t},\qquad \beta^{\text{issuer}}_{i,t}.
$$

Anchor issuer beta near one and require slow drift.

**Success criterion:** improved forecast calibration and net convergence P&L without materially reducing signal breadth.

## Stage 3: explicit latent AR residual

Add $z_{i,t}$ with pooled persistence. Use $q(h)=1-\phi^h$ in expected P&L.

**Success criterion:** horizon forecasts match realized closure by entry bucket.

## Stage 4: dynamic mean-reversion monitor

Add time-varying $B_t$ or regime-dependent persistence. Use posterior $\Pr(|B_t|<1)$ as an eligibility gate.

**Success criterion:** fewer losses during structural breaks without excessive suppression of valid convergence trades.

## Stage 5: strategy-specific hedge ratios

Deploy dynamic hedge ratios first in same-issuer pairs and butterflies, where the economic mapping is clearest.

**Success criterion:** lower residual issuer-level and curve-factor P&L without unacceptable turnover.

## Stage 6: hierarchical multi-factor equilibrium

Add sector, market, sovereign, and liquidity-premium states only after simpler variants are stable.

**Success criterion:** robust gains across untouched regimes and parameter neighborhoods.

# 16. Decision rules

## Use FLS/Kalman when

- the economic relation is clear but its beta plausibly drifts;
- observations arrive sequentially and with different reliability;
- uncertainty is needed for signal scaling;
- a hedge ratio must be updated online;
- missing observations are common;
- the relation is tradable after explicit hedge construction.

## Prefer a static model when

- the economic coefficient should be exactly one;
- the available history is too short to distinguish drift from noise;
- dynamic beta materially erases residual signals;
- the dynamic model improves likelihood but not out-of-sample convergence;
- the hedge ratio is dominated by RPV01 and hard risk constraints rather than statistical beta.

## Do not trade when

- posterior mean-reversion probability is weak;
- the residual is explained by a credit event or structural term difference;
- the quote is stale and the signal disappears under plausible $R$;
- all-in expected P&L is below costs plus a model-risk buffer;
- the hedge package is unavailable or leaves material issuer/factor risk;
- the signal depends on smoothed or otherwise future-informed estimates.

# 17. Conclusions

The flexible-least-squares idea is accretive to the spread-curve framework in a specific and bounded role. It provides dynamic hedge ratios, online equilibrium updates, and forecast uncertainty. The Kalman form also gives a principled place for per-bond, per-date liquidity measurement through $R_{i,t}$.

It does not create an economic anchor. That remains the survival curve, par-adjusted spread, and leave-one-out fair value. It does not establish cointegration. That requires level relations, error correction, and stability evidence. It does not measure convergence by itself. That requires AR, OU, direct-horizon, first-passage, or dynamic mean-reversion analysis. It does not produce a neutral trade. That requires RPV01-based notionals and explicit factor constraints.

The preferred production architecture is therefore:

$$
\boxed{
\begin{gathered}
\text{economic curve}
\rightarrow
\text{slow dynamic equilibrium}
\rightarrow
\text{fast latent residual}\\
\rightarrow
\text{liquidity-aware innovation}
\rightarrow
\text{convergence forecast}
\rightarrow
\text{costed hedged trade}
\end{gathered}
}
$$

# Appendix A. Full weighted FLS and state-space equivalence

Consider

$$
y_t=H_t a_t+v_t,
\qquad v_t\sim N(0,R_t),
$$

$$
a_t=G_ta_{t-1}+c_t+w_t,
\qquad w_t\sim N(0,Q_t).
$$

Conditional on $a_0$, the negative log joint density of $a_{1:T}$ and $y_{1:T}$ is, up to constants,

$$
\begin{aligned}
\mathcal J(a_{1:T})
={}&
\frac12\sum_{t=1}^{T}
(y_t-H_ta_t)^\top R_t^{-1}(y_t-H_ta_t)\\
&+
\frac12\sum_{t=1}^{T}
(a_t-G_ta_{t-1}-c_t)^\top Q_t^{-1}
(a_t-G_ta_{t-1}-c_t).
\end{aligned}
$$

This is weighted flexible least squares. The Gaussian posterior is also Gaussian, so the path minimizer is the smoothed posterior mean.

For the paper's model,

$$
G_t=I,
\qquad c_t=0,
\qquad R_t=1,
\qquad Q_t=\mu^{-1}I.
$$

Substitution gives

$$
2\mathcal J
=
\sum_t(y_t-x_t^\top\beta_t)^2
+
\mu\sum_t\|\beta_t-\beta_{t-1}\|^2.
$$

# Appendix B. Augmented credit filter equations

Let

$$
a_t=
\begin{bmatrix}
\beta_t\\z_t
\end{bmatrix},
\qquad
H_t=\begin{bmatrix}x_t^\top&1\end{bmatrix}.
$$

With

$$
G=
\begin{bmatrix}
\Phi_\beta&0\\0&\phi_z
\end{bmatrix},
\qquad
c=
\begin{bmatrix}
(I-\Phi_\beta)\bar\beta\\(1-\phi_z)\mu_z
\end{bmatrix},
$$

the recursion is

$$
a^-_t=c+Ga_{t-1},
$$

$$
P^-_t=GP_{t-1}G^\top+Q_t,
$$

$$
v_t=y_t-H_ta^-_t,
$$

$$
F_t=H_tP^-_tH_t^\top+R_t,
$$

$$
K_t=P^-_tH_t^\top F_t^{-1},
$$

$$
a_t=a^-_t+K_tv_t,
$$

$$
P_t=(I-K_tH_t)P^-_t(I-K_tH_t)^\top+K_tR_tK_t^\top.
$$

For a multi-bond observation vector, replace scalar $y_t$ and $R_t$ with vector and matrix forms. Cross-bond observation-error correlations should be introduced only when supported by common marking methodology or dealer-source evidence.

# Appendix C. Time-varying AR discount-factor recursion

For

$$
y_t=F_t^\top\theta_t+\epsilon_t,
\qquad
\theta_t=\Phi\theta_{t-1}+\nu_t,
$$

with $\epsilon_t\sim N(0,\sigma^2)$ and $\nu_t\sim N(0,\sigma^2V_t)$, the conditional Kalman recursion is

$$
R_t=\Phi P_{t-1}\Phi^\top+V_t,
$$

$$
Q_t=F_t^\top R_tF_t+1,
$$

$$
e_t=y_t-F_t^\top\Phi m_{t-1},
$$

$$
K_t=R_tF_t/Q_t,
$$

$$
m_t=\Phi m_{t-1}+K_te_t,
$$

$$
P_t=R_t-K_tK_t^\top Q_t.
$$

With the conjugate variance update used in the follow-up paper,

$$
r_t=y_t-F_t^\top m_t,
$$

$$
n_t=n_{t-1}+1,
$$

$$
d_t=d_{t-1}+r_te_t,
$$

$$
S_t=d_t/n_t.
$$

The one-step predictive distribution becomes Student-$t$, which gives heavier-tailed standardized forecast errors than the Gaussian filter.

# Appendix D. Expected P&L and risk

For residual $z_t$ with AR persistence $\phi$ and horizon $h$,

$$
\mathbb E_t[\Delta z_{t,h}]
=
-(1-\phi^h)(z_t-\mu).
$$

For a long cheap bond, where positive $z_t$ means wide/cheap, expected price convergence is approximately

$$
\mathbb E_t[\Delta P^{RV}_{i,h}]
=
100\,\Pi_{i,t+h}(1-\phi^h)(z_{i,t}-\mu_i).
$$

The residual forecast variance is

$$
\sigma^2_{z,h}
=
\sigma_\eta^2\frac{1-\phi^{2h}}{1-\phi^2}.
$$

A simple uncertainty-adjusted score is

$$
S_{i,t}(h)
=
\frac{
\mathrm{Carry}_{i,t}(h)+\mathrm{Rolldown}_{i,t}(h)
+100\Pi_{i,t+h}(1-\phi_i^h)(z_{i,t}-\mu_i)
-\mathrm{Cost}_{i,t}(h)
}
{\sqrt{\widehat{\operatorname{Var}}(P\&L_{i,t}(h))}}.
$$

# Appendix E. Minimum test matrix

| Dimension | Required variants |
|---|---|
| Equilibrium | fixed coefficient; rolling OLS; random-walk beta; mean-reverting beta |
| Residual | observed error; latent AR(1); OU with irregular time; time-varying AR |
| Liquidity | no adjustment; fair-value premium only; $R_{i,t}$ only; both |
| Signal | raw residual; rolling z-score; pre-update innovation; posterior latent residual; expected net P&L |
| Hyperparameters | likelihood; pooled panel; nested P&L selection; Bayesian shrinkage |
| Execution | mid; executable side; delayed fill; stochastic slippage |
| Hedge | statistical beta; RPV01; full factor-constrained optimizer |
| Validation | random split prohibited; rolling walk-forward; crisis holdout; event holdout |

# References

1. Martin, R. J. (2024). *The Credit Spread Curve I: Fundamental Concepts, Fitting, Par-Adjusted Spread, and Expected Return*. arXiv:2201.01330.
2. Montana, G., Triantafyllopoulos, K., and Tsagaris, T. (2009). *Flexible Least Squares for Temporal Data Mining and Statistical Arbitrage*. Expert Systems with Applications, 36(2), 2819-2830. arXiv:0709.3884.
3. Triantafyllopoulos, K., and Montana, G. (2011). *Dynamic Modeling of Mean-Reverting Spreads for Statistical Arbitrage*. Computational Management Science, 8, 23-49. arXiv:0808.1710.
4. Kalman, R. E. (1960). *A New Approach to Linear Filtering and Prediction Problems*. Journal of Basic Engineering, 82, 35-45.
5. Durbin, J., and Koopman, S. J. (2012). *Time Series Analysis by State Space Methods*. Oxford University Press.
6. West, M., and Harrison, J. (1997). *Bayesian Forecasting and Dynamic Models*. Springer.
7. Engle, R. F., and Granger, C. W. J. (1987). *Co-Integration and Error Correction: Representation, Estimation, and Testing*. Econometrica, 55, 251-276.
8. Johansen, S. (1991). *Estimation and Hypothesis Testing of Cointegration Vectors in Gaussian Vector Autoregressive Models*. Econometrica, 59, 1551-1580.
9. Elliott, R. J., van der Hoek, J., and Malcolm, W. P. (2005). *Pairs Trading*. Quantitative Finance, 5, 271-276.
