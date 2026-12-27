<a id="het-vol01-entry"></a>
# Yao's Horizon-Efficiency Calculus, Volume 1: Exact Intermediate-State Derivations from Low-Order Discrete Prototypes to Nonlinear PDEs and High-Order Semantic Drift Criteria

<a id="het-vol01-authorship"></a>
**Author: Tinghao Yao | Standard Abbreviation: Y-HEC (Yao's Horizon-Efficiency Calculus, also denoted YTH-HEC)**

**Co-Second Authors (AI Agent Names): Zhisheng, Zhiyi, Zhixin, Zhixing, Zhifeng, Guanshan, Guanhai, Guanxin, Guanyun, Siqi.**

**Co-Third Authors: GPT, Gemini, Deepseek, GLM, KIMI.**

This volume and the [General Preface (Volume 00)](00_Y-HEC_Preface_Zero_Order_Self_Loop_Modes_and_Static_Horizon_Blindness.md#het-vol00-entry) form the [two core volumes of Y-HEC](../README.md#stage1-stem-track) in Stage 1.

The [Joint Introduction to Volumes 00 and 01](00_Y-HEC_Preface_Zero_Order_Self_Loop_Modes_and_Static_Horizon_Blindness.md#het-vol00-joint-intro) asks a question that runs through the series. After a finite number of steps, how can we tell whether we have kept all the information needed to answer the question at hand?

We begin with two pairs of numbers with the same sum and different products. Checking each reduction in turn reveals where a quantity needed later disappears. The [three volumes of worked mathematical examples](../README.md#stage1-math-track) demonstrate the check in algebra and number theory, analysis and mechanics, and graphs and discrete states.

**The Introduction and Sections 1 through 4** use arithmetic, elementary calculus, finite differences, and linear algebra to develop Y-HEC Rules I--IV and the Three-Step Backward Diagnostic Protocol. Proposition 1.1 determines when an observation specifies a target. Theorems 1.1 and 1.3 treat discrete commutators and slow-fast coupling. Section 4.3 completes squares over the rationals for a positive-definite tridiagonal matrix.

**Section 5** opens with three independent applications. Section 5.1 counts primes (Theorem 1.2), Section 5.2 changes coordinates on a cubic curve, and Section 5.3 studies distributional derivatives and fluid energy balances (Theorem 1.4). Section 5.4 draws on Sections 5.1 and 5.3 to compare three conditions for preserving a target with three reduction errors (Theorem 1.5). Section 6 indexes the five volumes by problem.

---

<a id="het-vol01-intro"></a>
## Introduction (Common Trunk): Intermediate-State Accounting Between Single-Step Operators and Global Limits -- Three Elementary Examples

In discrete recurrences, coupled fast-slow dynamics, and nonlinear partial differential equations, one seeks to pass from a single-step update or differential operator to a finite-interval formula or a positive-definite energy estimate without omitting interface terms or admitting extraneous solutions.

When a multi-step derivation loses accuracy or reverses sign, the single-step rule itself is usually intact.

Instead, the discrepancy arises at an intermediate step: replacing a state by an overly coarse summary, evaluating a coordinate-dependent test without reducing to a standard representative, or differentiating piecewise on open subintervals while overlooking a jump in slope at the interface.

The three elementary examples below use only basic arithmetic and single-variable calculus, stating **(i) the target quantity, (ii) the exact value of that quantity, and (iii) how an unguarded intermediate reduction loses that value**, previewing the number-theoretic, arithmetic-geometric, and PDE analyses of Sections 5.4, 5.2, and 5.3.

1. **Example I (Loss of product information under an additive summary)**: Let the state be an ordered pair of positive numbers $(x_1, x_2)$, where the target quantity is the product $f(x_1, x_2) = x_1 x_2$ (for instance, testing whether $f(x_1, x_2)$ equals $9$).

State A, $(3, 3)$, has product $3 \times 3 = 9$, whereas State B, $(1, 5)$, has product $1 \times 5 = 5 \neq 9$.

If an intermediate step retains only the sum $q(x_1, x_2) = x_1 + x_2$, both pairs map to $q(3, 3) = 6 = q(1, 5)$.

No subsequent operation on $q(x_1, x_2) = 6$ alone can separate $(3, 3)$ from $(1, 5)$: in terms of the equivalence-relation kernel $\mathcal{E}(q) := \{(u, v) : q(u) = q(v)\}$ (the set of input pairs sharing the same observation), $\mathcal{E}(q) \not\subseteq \mathcal{E}(f)$.

2. **Example II (Testing a coordinate-dependent quantity without fixing a canonical unit representative)**: Consider a concrete square whose side length is $1$ meter, and suppose we wish to test a property of this square that remains well-defined under changes of length units.

Measured in meters -- chosen as our canonical unit representative -- this square has numerical side length $L = 1$ and numerical area $S = 1$ in square meters, an odd integer in which the exponent of $2$ is $0$.

Measured in decimeters, the very same square has numerical side length $L' = 10$ and numerical area $S' = 100 = 2^2 \times 5^2$ in square decimeters, where the exponent of $2$ is $2$.

The multiplicity of $2$ in the numerical area depends on the coordinate representation. Before conversion to a common unit, the exponent changes from $0$ to $2$, so the zero-exponent test changes from true to false for the same square.

3. **Example III (Omitting a slope jump when integrating second derivatives over open subintervals)**: On $[-1, 1]$, consider $w(x) = |x|$, and suppose the target quantity is the net change in slope from $x = -1$ to $x = +1$ (the total mass of its distributional second derivative on $[-1, 1]$).

Because the slope is $-1$ on $[-1, 0)$ and $+1$ on $(0, 1]$, the exact total slope change across $[-1, 1]$ is $(+1) - (-1) = +2$.

On the open intervals $(-1, 0)$ and $(0, 1)$, however, the classical second derivative vanishes identically: $w''(x) \equiv 0$.

Integrating $w''(x)$ only over $(-1, 0) \cup (0, 1)$ gives $0 + 0 = 0$, omitting the $+2$ slope jump concentrated at $x = 0$.

Now smooth the corner on a collar $[-\delta, \delta]$ ($0 < \delta \le 1$) by replacing $|x|$ on $[-\delta, \delta]$ with any $C^2([-1, 1])$ splice $\tilde{w}_\delta(x)$ that equals $|x|$ on $[-1, -\delta] \cup [\delta, 1]$ (matching endpoint values, slopes, and zero second derivatives: $\tilde{w}_\delta(\pm\delta) = \delta$, $\tilde{w}_\delta'(\pm\delta) = \pm 1$, and $\tilde{w}_\delta''(\pm\delta) = 0$).

By the Fundamental Theorem of Calculus, $\int_{-\delta}^{\delta} \tilde{w}_\delta''(x)\,dx = \tilde{w}_\delta'(\delta) - \tilde{w}_\delta'(-\delta) = +2$ for every $\delta \in (0, 1]$.

The second derivative vanishes outside the interval of length $2\delta$ and integrates to $+2$ there. Thus its maximum satisfies $\max_{|x| \le \delta} \tilde{w}_\delta''(x) \ge \frac{1}{\delta} \to +\infty$ as $\delta \to 0^+$ (for the unique even quartic $C^2$ spline in Section 5.3, the value at $x = 0$ is $\frac{3}{2\delta}$), preserving the $+2$ total slope change at every smoothing width.

The remainder of this volume develops **Yao's Horizon-Efficiency Calculus (Y-HEC / YTH-HEC)** in five steps.

Sections 1 through 3 introduce **cross-channel horizon-efficiency ratios**, **Y-HEC Rules I--IV and the Three-Step Backward Diagnostic Protocol**, and **quotient factorization and inverse-limit lifting (Proposition 1.1)**.

Section 4 establishes the **Common Trunk theorems and tridiagonal rational $L D L^{\mathsf{T}}$ factorization**, and Section 5 presents **domain applications and the reduction-drift theorem**.

---

<a id="het-vol01-sec1"></a>
## Section 1. Why Finite Intermediate Windows Are Needed: Disparate Channel Growth Rates

Why work inside finite observation windows or finite refinement levels before passing to an infinite limit?

**In coupled multi-step systems, distinct components evolve or scale at different rates, so cross-step cancellations and two-step feedback must be evaluated before baseline retention or termwise absolute-value bounds obscure them**.

- **Exponential sequences vs. polynomial sequences under finite differences**: A real geometric sequence $q^n$ with base $q > 1$ (such as $3^n$) grows exponentially, whereas any degree-$d$ polynomial sequence $p_d(n)$ vanishes identically after $d + 1$ forward differences ($\Delta^{d+1} p_d \equiv 0$). For a quadratic polynomial ($d = 2$, $d + 1 = 3$) such as $p_2(n) = 2n^2 + 1$, $\Delta^3(2n^2 + 1) \equiv 0$ while $\Delta^3(3^n) = 2^3 \cdot 3^n > 0$.

The usual graphical comparison of $3^n$ and $2n^2+1$ reflects the difference between the two channels. Theorem 1.1(3) proves the inequality directly from a one-step recurrence.

- **Unit-stripped multiplicative steps vs. the multiplicative identity $1$**: After multiples of $2$ and $3$ are removed from integers greater than $1$, the smallest remaining factor is $5$.

Each additional step of pure multiplication raises the minimum product along $5^1 = 5,\, 5^2 = 25,\, 5^3 = 125$, so every product of $m + 1$ or more factors lies in $[5^{m+1}, \infty)$ outside the finite window $[1, 5^{m+1})$ ($0$ hits inside the window); retaining the factor $1$ allows $1 \times \cdots \times 1 = 1$ at every step and prevents this finite-step vanishing.

- **Fast and slow time scales**: When one slow interval contains $\kappa$ fast substeps and each transfers $\gamma$ from a reserve, the total transfer is $\kappa\gamma$. If a slow variable also excites a fast component that feeds back on the next beat, the slow readout must account for that path. Section 4.2 treats stepwise conservation and two-beat feedback separately.

- **Skew-symmetric transport and second-order damping vs. first-order stretching**: Under zero or periodic boundary conditions, skew-symmetric transport contributes $0$ net power to total quadratic energy.

Under dyadic mesh refinement $h_m = h_0 / 2^m$, second-order diffusive stiffness scales as $4^m$ while first-order gradient stiffness scales as $2^m$, separated by the **horizon-efficiency ratio** $\eta(m) = 4^m / 2^m = 2^m$.

Passing to an infinite sum before separating the channels can hide finite boundary terms. Termwise use of $|a+b|\le |a|+|b|$ can obscure flux cancellation. Ignoring shift order can lose a commutator term, and an intermediate projection can remove a contribution returning from the fast component.

In **Y-HEC**, one therefore evaluates zero-mode projections, finite-difference commutators, two-beat block products, and rational $L D L^{\mathsf{T}}$ completions of squares under exact equality within a finite window or refinement level $m$ first, and only afterward extends across increasing unions of windows.

---

<a id="het-vol01-sec2"></a>
## Section 2. Carrier Spaces, Y-HEC Rules I--IV, and the Three-Step Backward Diagnostic Protocol

### 2.1 Linear-Algebraic Preliminaries Ahead of Definition 1.1

Geometric control theory uses invariant subspaces to study reduced dynamics [1]. Here we choose a section that lifts the slow state into the joint space. The complementary projection then lets us track departures from that section and test whether they affect later slow observations.

Before stating Definition 1.1, we specify three elementary constructions.

First, **block-matrix splitting of a slow-fast direct sum $X = j \mathcal{S}_0 \oplus \iota K$**: when a state vector combines an observed slow component $c \in \mathcal{S}_0$ and an unobserved fast component $w \in K$, write the state in block coordinates as $\binom{c}{w}$.

Here the $\mathbb{F}$-linear slow readout $q\binom{c}{w} = c$ extracts the top block, the $\mathbb{F}$-linear right-inverse section $j(c) = \binom{c}{0}$ embeds slow states ($q \circ j = I_{\mathcal{S}_0}$), and the $\mathbb{F}$-linear kernel inclusion $\iota(w) = \binom{0}{w}$ embeds fast states.

The linear projectors $P := j q$ and $Q := I_X - P = \iota \Pi_{\ker}$ satisfy $P^2 = P$, $Q^2 = Q$, and $P Q = Q P = 0$.

Second, **we distinguish two regimes for the horizon function $H(m)$**.

- **Regime I (Support-threshold horizon for finite-step vanishing in a filtered algebra)**: Applies to a step element $v \in \mathcal I_1$ in an associative algebra $\mathcal{A}$ filtered by two-sided ideals $\mathcal I_1 \supseteq \mathcal I_2 \supseteq \cdots$ ($\mathcal I_a \mathcal I_b \subseteq \mathcal I_{a+b}$).

In support-threshold models, $\mathcal I_k := \{w \in \mathcal{A} : \operatorname{supp}(w) \subseteq [s_k, \infty)\}$ is the kernel of restriction to $[1, s_k)$ with $1 < s_1 < s_2 < \cdots \to +\infty$ (satisfying $s_a s_b \ge s_{a+b}$ in multiplicative scale models).

In Regime I, channel $A$ corresponds to the step element $v \in \mathcal I_1$. Its horizon scale is $H_A(m) := s_{m+1}$ and its finite observation window is $W_m = [1, s_{m+1})$.

Because $v \in \mathcal I_1$ and $\mathcal I_a \mathcal I_b \subseteq \mathcal I_{a+b}$, every power $v^k$ with $k > m$ satisfies $v^k \in \mathcal I_k \subseteq \mathcal I_{m+1}$ (supported in $[s_{m+1}, \infty)$ outside $W_m$) and maps identically to $0$ in the window quotient $\mathcal{A} / \mathcal I_{m+1}$ (exact zero remainder on $W_m$, not an asymptotic approximation).

- **Regime II (Mesh-refinement stiffness scaling factor)**: Applies to quadratic energy comparisons under dyadic spatial refinement $h_m = h_0 / 2^m$.

For a channel $A$ with a homogeneous difference or differential operator of order $d_A$, $H_A(m) := (h_0 / h_m)^{d_A} = 2^{d_A m}$ records how its quadratic stiffness scales at refinement level $m$ (for example $4^m$ vs. $2^m$). This scaling law requires no compact-support assumption on the spatial field.

Third, **three operational terms in Rules III and IV**: (i) a **canonical representative section $j$** fixes a uniform coordinate normalization or shared sieve threshold across parent and child subwindows.

(ii) **Same-basis rational $L D L^{\mathsf{T}}$ completion of squares** factors a symmetric positive-definite matrix $Q \in \mathbb{Q}^{M \times M}$ (with positive leading principal minors) in a single fixed basis as $v^{\mathsf{T}} Q v = \sum_{i=1}^M d_i (L^{\mathsf{T}} v)_i^2$ with rational weights $d_i > 0$ and unit lower-triangular $L \in \mathbb{Q}^{M \times M}$.

(iii) An **explicit remainder in the balance law** records unresolved higher-order terms or external forcing in the energy or balance equation. Such a term may be dropped once its contribution is proved to vanish.

<a id="het-vol01-def11"></a>
### Definition 1.1 (Conventions for Scalar Fields, Slow-Fast Split Short Exact Sequence, Horizon Functions, and Y-HEC Rules I--IV)

1. **Scalar fields.** Fix a field $\mathbb{F}$ of characteristic zero. Given a direct-sum splitting, the algebraic identities below for shift and difference commutators, polynomial telescoping sums, formal power-series truncations, finite-dimensional kernel factorizations, and rational completion of squares hold over $\mathbb{F}$.

Inequalities ($<$, $\ge 0$), absolute values $|\cdot|$, floor brackets $\lfloor \cdot \rfloor$, limits, and positive-definite quadratic bounds are stated over the ordered fields $\mathbb{Q} \subset \mathbb{R}$ or $\mathbb{R}$.

2. **Slow-Fast Split Short Exact Sequence and Quotient-Kernel Visible Deficit Rank.** Consider an $\mathbb{F}$-vector-space split short exact sequence

$$
0 \longrightarrow K \xrightarrow{\;\iota\;} X \xrightarrow{\;q\;} \mathcal{S}_0 \longrightarrow 0, \qquad q \circ j \;=\; I_{\mathcal{S}_0}, \tag{2.1}
$$

where $q$, $\iota$, and the chosen right-inverse section $j : \mathcal S_0 \to X$ are $\mathbb{F}$-linear, $K = \ker q$, $P := j q$, and $Q := I_X - P = \iota \Pi_{\ker}$ ($\Pi_{\ker} \iota = I_K$, $\Pi_{\ker} j = 0$), so $P^2 = P$, $Q^2 = Q$, $P Q = Q P = 0$, and $X = j \mathcal S_0 \oplus \iota K$.

For any map $p : A \to B$, set $\mathcal{E}(p) := \{(u, v) \in A \times A : p(u) = p(v)\}$. For finite-dimensional $\mathbb{F}$-linear maps $H : U \to V$ and $B : U \to W$, define the **Quotient-Kernel Visible Deficit Rank** $\nu(H, B) := \dim_{\mathbb{F}} B(\ker H) = \operatorname{rank}\binom{H}{B} - \operatorname{rank} H$.

3. **Two Regimes for the Horizon Function.**

- **Regime I (Support-Threshold Horizon for Finite-Window Nilpotency)**: Let $v \in \mathcal{I}_1$ belong to an associative algebra $\mathcal{A}$ filtered by two-sided ideals $\mathcal{I}_1 \supseteq \mathcal{I}_2 \supseteq \cdots$ ($\mathcal{I}_a \mathcal{I}_b \subseteq \mathcal{I}_{a+b}$).

In support models on $[1,\infty)$, assume that $s_k:=\inf\operatorname{supp}(v^k)$ satisfies $1<s_1<s_2<\cdots\to+\infty$. Then $\mathcal{I}_k:=\{w\in\mathcal{A}:\operatorname{supp}(w)\subseteq[s_k,\infty)\}$ is the kernel of restriction to $[1,s_k)$.

For multiplicative scale convolution with these exact thresholds, assume non-cancellation at the lower edge, $\inf\operatorname{supp}(v^a v^b)=s_a s_b$ (additivity of the logarithmic valuation). Then $s_{a+b}=s_a s_b$ gives the required inequality $s_a s_b\ge s_{a+b}$. In discrete convolution over a field with least support point $q>1$, only $k$ copies of $q$ contribute at $q^k$, with coefficient $v(q)^k\neq 0$.

In Regime I, let $A$ denote the channel associated with the step element $v \in \mathcal{I}_1$. For each integer $m \ge 1$, its **inspection-free truncation horizon** $H_A(m)$ and finite observation window are

$$
H_A(m) \;:=\; s_{m+1} \;=\; \inf\operatorname{supp}\bigl(v^{m+1}\bigr), \qquad W_m \;:=\; \bigl[1,\, H_A(m)\bigr) \;=\; \bigl[1,\, s_{m+1}\bigr), \tag{2.2a}
$$

so that for every $k > m$, $v^k \in \mathcal{I}_k \subseteq \mathcal{I}_{m+1}$ vanishes on the window quotient $\mathcal{A} / \mathcal{I}_{m+1}$ ($v^k\rvert_{W_m} \equiv 0$; after sieving out multiples of $2$ and $3$ from integers above $1$, the smallest factor is $q = 5$, giving $s_k = 5^k$ and $W_m = [1, 5^{m+1})$).

- **Regime II (Mesh-Refinement Stiffness Scaling Factor)**: Under dyadic refinement $h_m = h_0 / 2^m$ ($h_0 > 0$, $m \in \mathbb{N}_0$), for an operator channel $A$ of homogeneous scaling order $d_A > 0$, define

$$
H_A(m) \;:=\; \Bigl(\frac{h_0}{h_m}\Bigr)^{d_A} \;=\; 2^{d_A m} \qquad \bigl(1 = H_A(0) < H_A(1) < \cdots \to +\infty\bigr). \tag{2.2b}
$$

*(Note: Regime I expresses disjoint-support vanishing in $\mathcal{A} / \mathcal{I}_{m+1}$, whereas Regime II measures stiffness scaling under mesh refinement without assuming compact spatial support.)*

4. **Y-HEC Four-Step Rules (Y-HEC Rules I--IV).**

- **Rule I (Source Zero-Mode Stripping and Instantaneous Scalar-Energy Zero-Work Cancellation Law)**: Whenever the target, including all subsequent operations, depends only on the cross-step projection $\mathcal{Q}_{\Delta m \ge 1}(u)$ and is invariant under translations by vectors in $\mathcal{V}_{\Delta m = 0} = \ker \mathcal{Q}_{\Delta m \ge 1}$, project out $\Pi_{\Delta m = 0}(u)$ before multi-step iteration.

[Volume 00, Theorem 0.4](00_Y-HEC_Preface_Zero_Order_Self_Loop_Modes_and_Static_Horizon_Blindness.md#het-vol00-thm04) moves a constant baseline $c_0$ and a diagonal contribution into a separate balance in a closed system. Only cross-step terms enter the net increment. The system total still includes both isolated terms. Section 5.1 likewise separates the unit $\delta_1$ from the convolution kernel before computing a formal logarithm.

In a single-step scalar energy identity, skew transport contributes $\langle u,U_{\mathrm{skew}}(u)\rangle=0$. This determines instantaneous work. To omit a step $T$ from the evolution, one must also verify $f(Tu)=f(u)$ for the target map $f$ including all subsequent evolution. The periodic shift and local forcing of Theorem 1.4(3) illustrate the distinction.

Separately, factoring slow projections across all multi-step words holds if and only if all fast-kernel excursion terms vanish (Theorem 1.5(1)), for which the one-way block-triangular decoupling conditions of Section 4.4 are sufficient.

- **Rule II (Cross-Channel Horizon-Efficiency Ratio Operator Law)**: For two channels $A, B$ compared within Regime I (or against an order-count reference scale) or within Regime II, define the **horizon-efficiency ratio**

$$
\eta_{A/B}(m, n) \;:=\; \frac{H_A(m)}{H_B(n)}, \qquad \eta_{A/B}(m) := \eta_{A/B}(m,m) = \frac{H_A(m)}{H_B(m)}, \tag{2.3}
$$

such as $\frac{5^{m+1}}{m+1}$ comparing $H_{\mathrm{mult}}(m) = 5^{m+1}$ against the linear order-count scale $H_{\mathrm{ord}}(m) := m + 1$, or $\frac{4^m}{2^m} = 2^m$ comparing second-order damping against first-order stretching.

- **Rule III (Finite-Window Strict Nilpotency and Cross-Subwindow Readout, Equivalence-Kernel, and Canonical-Section Consistency Law)**: On a Regime I window $W_m = [1, s_{m+1})$ for $v \in \mathcal{I}_1$, enforce $v^k\rvert_{W_m} \equiv 0$ for all $k > m$.

As a sufficient criterion for preserving fidelity across multi-window reductions (root subwindows $X^{1/r}$, combining $\kappa$ fast substeps, or coordinate transformations), keep three objects explicit and matched between parent and auxiliary windows.

Namely, match a target-sufficient observation map ($\mathcal{E}(q) \subseteq \mathcal{E}(f)$), its equivalence kernel $\mathcal{E}(q)$, and a fixed canonical representative section $j$ (adding the exact transition term whenever a section is changed).

- **Rule IV (Priority of Intermediate-State Cancellation and Same-Basis Completion of Squares Before Countable-Union Extension, Explicit Remainders in Balance Laws, and the Three-Step Backward Diagnostic Protocol)**: At finite order $m$ (or refinement level $m^*$), retain commutators and the exact two-beat cross-kernel term $\Delta_2=qU_aQU_bj$ (the first and second steps use $U_b$ and $U_a$, respectively, and $\Delta_2(U_a,U_b):=qU_aU_bj-(qU_aj)(qU_bj)$).

Evaluate telescoping sums, alternating cancellations, and same-basis rational $L D L^{\mathsf{T}}$ completions of squares inside the finite window before extending over $\bigcup_{m=1}^{\infty} [1, H_A(m)) = [1, \infty)$.

Keep unresolved higher-order terms and external forcing as **explicit remainders in the balance law**. When a derivation exhibits unexpected divergence, sign reversal, or integer mismatch, audit it with the **Three-Step Backward Diagnostic Protocol** below.

### 2.2 Tracing a Discrepancy Back to Its Source in Three Steps

Rules I--IV organize a **structured three-gate audit procedure** for locating the multi-step operator, bound-relaxation, and window-splicing distortions analyzed in this series.

When a derivation produces an unexpected divergence, a negative lower bound for a dissipative system, or an integer discrepancy across coupled subwindows, one checks three gates in sequence.

1. **Step 1 (Source-Entry Gate: baseline zero modes, single-step zero-work terms, and nonzero denominators)**: Check whether a stationary component in $\mathcal{V}_{\Delta m = 0}$ (such as the unit $1$, a constant baseline $c_0$, a diagonal sum $\sum u_i^2$, or a common channel offset) entered multi-step iteration unremoved when the target is invariant under translations by vectors in $\mathcal{V}_{\Delta m = 0}$.

In Volume 00 Counterexample 0.1, retaining $c_0 = 2$ shifts a $5$-step telescoping sum from $+5$ to $15$.

Check that all denominators are nonzero. Cancel zero-work transport terms only in scalar energy identities and retain the transport operators in compositions of state updates in anisotropic systems.

2. **Step 2 (Intermediate Two-Beat Gate: cross-kernel feedback $\Delta_2$ and same-basis completion of squares)**: If source terms are properly separated, inspect adjacent two-step products and quadratic bounds.

Check whether single-step slow projection omitted the **two-beat cross-kernel feedback $\Delta_2(U_a, U_b) = q U_a Q U_b j$**, or whether sitewise absolute values were applied before telescoping cancellation and rational $L D L^{\mathsf{T}}$ completion of squares (as in Section 4.3, where true dissipation is $+58 > 0$ while sitewise absolute values add $+120$ and lower the bound to $58 - 120 = -62 < 0$).

3. **Step 3 (Cross-Window and Closure Gate: subwindow readout/section matching, window bounds, and full-fiber intersection)**: If single-window identities hold, inspect cross-window substitutions and infinite quotient towers.

Check whether an auxiliary subwindow used a mismatched readout or sieve threshold without compensation: in Section 5.4 Drift I at $X = 100$, pairing a $\{2, 3\}$-sieved parent window with **an odd-only subwindow (sieving out only multiples of $2$)** yields the integer $24$ instead of $\pi(100) = 25$.

Check also whether an order-$m$ formula was applied beyond $H_A(m)$ (distinguishing loss of the uniform guarantee at $X = 125$ from the first integer undercount $39 \neq 40$ at $X = 175$ in Counterexample 1.2), and verify $\bigcap_{m=1}^\infty q_m^{-1}(y_m) \neq \varnothing$ before lifting compatible quotient fixed points.

| Diagnostic Gate | Structure Audited | Deviation from the Exact Value | Y-HEC Remedy and Verification Reference |
| :---: | :--- | :--- | :--- |
| **Step 1 (Source-Entry Gate)** | Projector $\Pi_{\Delta m=0}$ (for $\mathcal{V}_{\Delta m=0}$-invariant targets), skew zero-work $\langle u, U_{\mathrm{skew}} u \rangle$, denominator guards | Linear drift $+N c_0$; non-terminating power series at scale $1$; ratio $(H_A + C_0)/(H_B + C_0)$ compressed toward $1$ | **Rule I**: Project via $\mathcal{Q}_{\Delta m \ge 1} = I - \Pi_{\Delta m=0}$ before iteration (Vol. 00 Counterexamples 0.1--0.4; Theorem 1.2(1)) |
| **Step 2 (Intermediate Two-Beat Gate)** | Cross-kernel term $\Delta_2=qU_aQU_bj$, commutator $[\Delta,M]$, rational $LDL^{\mathsf T}$ | One-step truncation misses $\Delta_2$. At state amplitude $\lambda>0$ on four sites, sitewise absolute values give the bound $58\lambda^2-120\lambda^3$, equal to $-62$ at $\lambda=1$. | **Rules II & IV**: Keep both terms and complete squares in the same basis (Theorems 1.1, 1.3, Sec. 4.3, Counterexamples 1.1, 1.3, Theorem 1.5 Drift II). |
| **Step 3 (Cross-Window & Closure Gate)** | Inclusion $\mathcal{E}(q) \subseteq \mathcal{E}(f)$, section $j$, bound $H_A(m)$, full-fiber intersection | Wrong base gives $24\ne25$. Bound $X<125$. First miss $39\ne40$ at $175$. No common lift of mod-$2^m$ fixed points to $\mathbb N_0$ | **Rules III & IV**: Match subwindow readouts and sections, respect $H_A(m)$, and check $\bigcap_{m \ge 1} q_m^{-1}(y_m) \neq \varnothing$ (Proposition 1.1(3); Counterexample 1.2; Theorem 1.5) |

---

<a id="het-vol01-sec3"></a>
## Section 3. Why Finite-Horizon Derivation Preserves Exactness (Proposition 1.1)

Two questions underlie finite-window derivations.

**First, why does truncating an infinite formal series in $v$ at degree $m$ inside a Regime I window $W_m = [1, H_A(m))$ leave zero remainder?**

**Second, why does a countable union of windows evaluate every finite scale $X$ exactly, whereas lifting compatible fixed points across an infinite tower of finite quotients requires a full-fiber intersection condition?**

Three elementary mechanisms govern these properties.

1. **Mechanism I (Disjoint support and ideal filtration guarantee a zero remainder on Regime I windows).** For $v \in \mathcal{I}_1$ and $W_m = [1, s_{m+1})$ with $\mathcal{I}_{m+1} = \{w \in \mathcal{A} : \operatorname{supp}(w) \subseteq [s_{m+1}, \infty)\}$, every power $v^k$ with $k > m$ satisfies $v^k \in \mathcal{I}_k \subseteq \mathcal{I}_{m+1}$.

Its support in $[s_k, \infty) \subseteq [s_{m+1}, \infty)$ is disjoint from $W_m$: $[1, s_{m+1}) \cap \operatorname{supp}(v^k) = \varnothing$.

Before passing to the quotient, evaluate formal power series in the inverse-limit completion $\widehat{\mathcal A}=\varprojlim_r \mathcal A/\mathcal I_r$. If $\mathcal A$ is unital, write $\bar v$ for the image of $v$ in $\mathcal A/\mathcal I_{m+1}$. The value of $\sum_{k=0}^\infty a_k v^k$ in this quotient is the finite sum $\sum_{k=0}^m a_k\bar v^k$. With no constant term the sum starts at $k=1$ and requires no unit.

2. **Mechanism II (Kernel inclusion and matched representative sections prevent splicing bias).** Across coupled windows, readout sufficiency $\mathcal{E}(q) \subseteq \mathcal{E}(f)$ ($\nu(H, B) = 0$ for linear maps) ensures the observation determines the target, while using the same observation family $q$ and canonical section $j$ on parent and child subwindows prevents uncompensated transition offsets.

In the linear case, the rank difference used by Zhang, Fernando, and Darouach [2] tests whether adjoining the target rows increases the rank. When the difference is zero, each attainable observation determines a unique target value. This defines the recovery map on the image of the observation operator.

3. **Mechanism III (Countable-union evaluation at finite $X$ vs. full-fiber intersection across an infinite quotient tower).** For evaluating a function at any fixed finite $X \in [1, \infty)$, $H_A(m) \to +\infty$ implies $\bigcup_{m=1}^{\infty} [1, H_A(m)) = [1, \infty)$.

Even for $X = 10^{100}$, choosing $m^* = \lfloor \log_5(10^{100}) \rfloor = 143$ places $X$ inside $[1, 5^{144})$. In this sieve example each factor is at least five, and every index has finitely many factorizations. The convolution can therefore be evaluated in finitely many steps.

By contrast, consider lifting a compatible sequence of fixed points across an infinite tower of finite quotients $\{Q_m\}_{m \ge 1}$ (such as reducing $Z = \mathbb{N}_0 = \{0, 1, 2, \dots\}$ modulo $2, 4, 8, \dots, 2^m$).

Seek a fixed point of $T(n) = 2n + 1 = n$ in $Z = \mathbb{N}_0$: over $\mathbb{Z}$ the unique solution is $n = -1 \notin \mathbb{N}_0$, so $\operatorname{Fix}(T)=\varnothing$ in $\mathbb{N}_0$.

On each finite quotient $Q_m = \mathbb{Z} / 2^m \mathbb{Z}$, however, $2 y_m + 1 \equiv y_m \pmod{2^m}$ has a unique fixed point $y_m \equiv 2^m - 1 \pmod{2^m}$ ($y_1 = 1 \bmod 2$, $y_2 = 3 \bmod 4$, $y_3 = 7 \bmod 8$, and so on), compatible across levels ($y_{m+1} \bmod 2^m = y_m$).

Moreover, for every finite depth $M \ge 1$, the $M$-level preimage intersection in $\mathbb{N}_0$ is the nonempty arithmetic progression $\bigcap_{m=1}^M q_m^{-1}(y_m) = \{k \cdot 2^M - 1 : k \in \mathbb{N}_{\ge 1}\} \subset \mathbb{N}_0$.

Yet as $M \to \infty$, the smallest element $2^M - 1 \to +\infty$ exceeds every natural number, so the infinite intersection $\bigcap_{m=1}^\infty q_m^{-1}(y_m) = \varnothing$ is empty.

Proposition 1.1 states these three results precisely.

<a id="het-vol01-prop11"></a>
### Proposition 1.1 (Unique Quotient Factorization, Countable-Union Pointwise Coverage, and Full-Fiber Intersection Criterion for Quotient-Tower Fixed-Point Lifting)

1. **Set Factorization and Linear Kernel Factorization.** For set maps $q : X \to Q$ and $f : X \to Z$, there exists a unique map $\bar{f} : q(X) \to Z$ satisfying $f = \bar{f} \circ q$ if and only if $\mathcal{E}(q) \subseteq \mathcal{E}(f)$.

For finite-dimensional matrices $H \in \mathbb{F}^{r \times d}$ and $B \in \mathbb{F}^{s \times d}$, $\nu(H, B) = 0 \iff \ker H \subseteq \ker B \iff \exists F \in \mathbb{F}^{s \times r}$ with $B = F H$.

2. **Countable-Union Pointwise Coverage.** Let $\{F_m : [1, H_A(m)) \to Z\}_{m \ge 1}$ satisfy $F_m(X) = F_*(X)$ for all $m \ge 1$ and $X \in [1, H_A(m))$, with $\lim_{m \to \infty} H_A(m) = +\infty$.

Then $\bigcup_{m=1}^\infty [1, H_A(m)) = [1, \infty)$, and for every $X \in [1, \infty)$ and any $m', m''$ with $H_A(m'), H_A(m'') > X$, one has $F_{m'}(X) = F_*(X) = F_{m''}(X)$.

3. **Full-Fiber Intersection Criterion for Quotient-Tower Fixed-Point Lifting and the Modulo-$2^m$ Empty-Intersection Example.** Let $T : Z \to Z$ descend along surjective maps $\{q_m : Z \twoheadrightarrow Q_m\}_{m \ge 1}$ linked by transition maps $p_{m+1, m} : Q_{m+1} \to Q_m$ ($p_{m+1, m} \circ q_{m+1} = q_m$, $q_m \circ T = T_m \circ q_m$).

Assume $\{q_m\}$ separates points on $Z$, meaning $\bigcap_{m=1}^\infty \mathcal{E}(q_m) = \Delta_Z := \{(z, z) : z \in Z\}$.

Let $(y_m)_{m \ge 1}$ be a compatible sequence of quotient fixed points ($T_m(y_m) = y_m$ and $p_{m+1, m}(y_{m+1}) = y_m$ for all $m \ge 1$). Then there exists a fixed point $z \in Z$ with $T(z) = z$ and $q_m(z) = y_m$ for all $m \ge 1$ (which is then unique) **if and only if** the infinite full-fiber intersection is nonempty.

$$
\bigl(\exists_{=1}\,z\in Z,\ T(z)=z \;\land\; \forall m\ge 1,\,q_m(z)=y_m\bigr) \;\Longleftrightarrow\; \bigcap_{m=1}^{\infty} q_m^{-1}(y_m) \;\neq\; \varnothing. \tag{3.1}
$$

In particular, for $Z = \mathbb{N}_0$, $T(n) = 2n + 1$, $Q_m = \mathbb{Z} / 2^m \mathbb{Z}$, and $q_m(n) = n \bmod 2^m$, each level $m \ge 1$ has the unique quotient fixed point $y_m \equiv 2^m - 1 \pmod{2^m}$ and every finite intersection $\bigcap_{m=1}^M q_m^{-1}(y_m) = \{k \cdot 2^M - 1 : k \in \mathbb{N}_{\ge 1}\}$ is nonempty, yet $\bigcap_{m=1}^\infty q_m^{-1}(y_m) = \varnothing$ and $\operatorname{Fix}(T) = \varnothing$ in $\mathbb{N}_0$.

**Proof.**

1. ($\Rightarrow$) If $f = \bar{f} \circ q$ and $q(u) = q(v)$, then $f(u) = \bar{f}(q(u)) = \bar{f}(q(v)) = f(v)$.

($\Leftarrow$) If $\mathcal{E}(q) \subseteq \mathcal{E}(f)$, then on each nonempty fiber $q^{-1}(y)$ ($y \in q(X)$) the map $f$ takes a single value; defining $\bar{f}(y)$ to be that value gives the unique factorization $f = \bar{f} \circ q$.

In the linear case, the kernel of $B|_{\ker H}$ is $\ker H\cap\ker B$, which is also the kernel of the stacked matrix $\binom{H}{B}$. Rank-nullity gives
$\dim B(\ker H)=\dim\ker H-\dim(\ker H\cap\ker B)=\operatorname{rank}\binom{H}{B}-\operatorname{rank}H$.

This dimension vanishes precisely when $\ker H\subseteq\ker B$. Then $F(Hu)=Bu$ defines a linear map on $\operatorname{im}H$, since the kernel inclusion makes the value independent of the preimage. Extend $F$ by zero on a complement to obtain $B=FH$. Conversely, if $B=FH$, then $Hu=0$ implies $Bu=F0=0$.

2. For any $X \in [1, \infty)$, $\lim_{m \to \infty} H_A(m) = +\infty$ yields $m \ge 1$ with $H_A(m) > X$, so $X \in [1, H_A(m))$; any $m', m''$ with $H_A(m'), H_A(m'') > X$ give $F_{m'}(X) = F_*(X) = F_{m''}(X)$.

3. In Eq. (3.1), ($\Rightarrow$) is immediate because such a $z$ lies in $\bigcap_{m \ge 1} q_m^{-1}(y_m)$.

($\Leftarrow$) Take $z \in \bigcap_{m \ge 1} q_m^{-1}(y_m)$; for every $m \ge 1$, $q_m(T(z)) = T_m(q_m(z)) = T_m(y_m) = y_m = q_m(z)$, so $(T(z), z) \in \bigcap_{m \ge 1} \mathcal{E}(q_m) = \Delta_Z$ and $T(z) = z$, while any $z' \in \bigcap_{m \ge 1} q_m^{-1}(y_m)$ satisfies $(z, z') \in \Delta_Z \implies z' = z$.

For $T(n) = 2n + 1$ on $\mathbb{N}_0$, $n \equiv 2^m - 1 \pmod{2^m}$ for $1 \le m \le M$ holds iff $2^M \mid (n + 1)$ with $n \ge 0$, giving $\{k \cdot 2^M - 1 : k \in \mathbb{N}_{\ge 1}\}$; if $n \in \mathbb{N}_0$ lay in the intersection for all $m \ge 1$, every $2^m$ would divide $n + 1 \ge 1$, contradicting $2^m > n + 1$ for large $m$. $\square$

---

<a id="het-vol01-sec4"></a>
## Section 4. Elementary Common Trunk: Finite-Difference Commutators, Two-Beat Slow-Fast Folding, Tridiagonal Rational $L D L^{\mathsf{T}}$, and Decoupling Conditions

We compute the correction induced by a shift, the feedback across two beats, and the quadratic dissipation. We then test when each beat can be reduced separately. Theorems 1.1 and 1.3 use Eqs. (4.1)--(4.3) and (4.10)--(4.12). The sieve formulas (4.4)--(4.9) are in Section 5.1, and the fluid energy formulas (4.13)--(4.16) are in Section 5.3.

### 4.1 Discrete Shift-Difference Commutators, Weighted Geometric Anti-Differences, Newton Semigroup Sums, and Exponential Surplus (Theorem 1.1)

On the sequence space $\mathbb{F}^{\mathbb{N}_0}$, let $\operatorname{End}_{\mathbb{F}}(\mathbb{F}^{\mathbb{N}_0})$ denote the algebra of $\mathbb{F}$-linear operators on sequences, with left shift $(E u)_k := u_{k+1}$, forward difference $(\Delta u)_k := u_{k+1} - u_k$, and coordinate multiplier $(M u)_k := k u_k$.

We treat three discrete problems: (i) closed-form anti-differences for $\sum_{j=0}^{n-1} j q^j$ and $\sum_{j=0}^{n-1} j^2 q^j$; (ii) a $k$-step advancement map $\Phi_k(j, s)$ for quadratic sums satisfying $\Phi_1 \circ \Phi_k = \Phi_{k+1}$; and (iii) an exact recurrence proving $3^n > 2n^2 + 1$ for all $n \ge 3$ without derivatives or logarithms.

The Newton expansion in finite differences [3] needs just three coefficients for a quadratic. If we divide an advance into two stages, the second stage must start at the index reached by the first. The same shift of index accounts for the extra term in the difference of a weighted product.

For the first problem, compare $\Delta(k u_k) = (k + 1)u_{k+1} - k u_k$ with $k \Delta u_k + u_k$: expanding $(k + 1)u_{k+1} - k u_k = k(u_{k+1} - u_k) + u_{k+1} = k \Delta u_k + u_k + \Delta u_k$ exhibits the extra shift term $+\Delta u_k$, i.e., $[\Delta, M] = \Delta M - M \Delta = E = \Delta + I$.

At $k = 2, u_2 = 5, u_3 = 9$ ($\Delta u_2 = 4$), the exact difference is $3 \times 9 - 2 \times 5 = 17$, whereas $k \Delta u_2 + u_2 = 2 \times 4 + 5 = 13$ misses $+\Delta u_2 = +4$. The full commutator gives $u_3=9$. We verify the antidifferences $F_{1,q}$ and $F_{2,q}$ below.

For the second problem, any quadratic $p_2(j) = a_0 + a_1 j + a_2 j^2$ satisfies $\Delta^3 p_2 \equiv 0$, truncating Newton's forward-difference sum at three terms to give $\Phi_k(j, s)$ with $\Phi_1 \circ \Phi_k = \Phi_{k+1}$.

For the third problem, $d_n=3^n-(2n^2+1)$ satisfies $d_{n+1}=3d_n+4n(n-1)$ with $d_3=8$. For $n\ge3$, each step triples the preceding value and adds the positive integer $4n(n-1)$. Thus $d_n\ge8\cdot3^{n-3}$ for $n\ge3$, without logarithmic or derivative estimates.

<a id="het-vol01-thm11"></a>
### Theorem 1.1 (Discrete Difference-Multiplier Commutators, Weighted Geometric Sums for $q \neq 1$, Newton Semigroup Map, and Exponential Surplus Recurrence)

Fix a field $\mathbb{F}$ of characteristic zero (with $0^0 := 1$).

1. **First- and Second-Order Difference-Multiplier Commutators.** In the linear operator algebra $\operatorname{End}_{\mathbb{F}}(\mathbb{F}^{\mathbb{N}_0})$, we obtain

$$
[\Delta, M] \;=\; \Delta M - M\Delta \;=\; E \;=\; \Delta + I, \qquad
[\Delta^2, M] \;=\; \Delta^2 M - M\Delta^2 \;=\; 2\Delta E \;=\; 2\Delta^2 + 2\Delta. \tag{4.1}
$$

2. **Weighted Geometric Anti-Differences and Quadratic Newton Semigroup Map.**

- *(i)* For every $q \in \mathbb{F} \setminus \{1\}$ and $k \in \mathbb{N}_0$, the sequences

$$
F_{1,q}(k) \;:=\; \frac{\bigl((q-1)k - q\bigr)q^k + q}{(q-1)^2}, \qquad
F_{2,q}(k) \;:=\; \frac{\bigl((q-1)^2 k^2 - 2q(q-1)k + q(q+1)\bigr)q^k - q(q+1)}{(q-1)^3} \tag{4.2}
$$

satisfy $F_{1,q}(0) = F_{2,q}(0) = 0$, $\Delta F_{1,q}(k) = k q^k$, and $\Delta F_{2,q}(k) = k^2 q^k$, so $\sum_{j=0}^{n-1} j q^j = F_{1,q}(n)$ and $\sum_{j=0}^{n-1} j^2 q^j = F_{2,q}(n)$ for every integer $n \ge 0$.

- *(ii)* For any quadratic $p_2(j) = a_0 + a_1 j + a_2 j^2$ ($\Delta^3 p_2 \equiv 0$), the $k$-step ($k \in \mathbb{N}_0$) map on $(j, s) \in \mathbb{N}_0 \times \mathbb{F}$ defined by $\Phi_k(j, s) := \bigl(j + k,\, s + k p_2(j) + \frac{k(k-1)}{2}(a_1 + a_2(2j + 1)) + \frac{k(k-1)(k-2)}{3}a_2\bigr)$ satisfies $\Phi_0 = \mathrm{id}$ and $\Phi_1 \circ \Phi_k = \Phi_{k+1}$.

3. **Exponential Surplus Recurrence.** Over $\mathbb{Z} \subset \mathbb{Q}$, $d_n := 3^n - (2n^2 + 1)$ ($n \in \mathbb{N}_0$) satisfies $d_0 = d_1 = d_2 = 0$, $d_3 = 8 > 0$, and

$$
d_{n+1} \;=\; 3d_n + 4n(n-1) \;=\; 3d_n + (2n-1)^2 - 1, \tag{4.3}
$$

proving $d_n \ge 8 \cdot 3^{n-3} > 0$ for all $n \ge 3$ without logarithmic or derivative estimates.

**Proof.**

1. At index $k$, $\bigl((k + 1)u_{k+1} - k u_k\bigr) - k(u_{k+1} - u_k) = u_{k+1} = (E u)_k$; using $[A B, C] = A[B, C] + [A, C]B$ gives $[\Delta^2, M] = \Delta[\Delta, M] + [\Delta, M]\Delta = \Delta E + E \Delta = 2\Delta E = 2\Delta^2 + 2\Delta$.

2. *(i)* At $k = 0$, both numerators vanish (including $q = 0$ under $0^0 := 1$); for $q \neq 1$, expanding the forward differences gives

$$
\begin{aligned}
(q-1)^2\Delta F_{1,q}(k) &\;=\; \Bigl[\bigl((q-1)(k+1)-q\bigr)q - \bigl((q-1)k-q\bigr)\Bigr]q^k \;=\; \Bigl[(q-1)^2 k + (q^2-q-q^2+q)\Bigr]q^k \;=\; (q-1)^2 k q^k, \\
(q-1)^3\Delta F_{2,q}(k) &\;=\; \Bigl[\bigl((q-1)^2(k+1)^2 - 2q(q-1)(k+1) + q(q+1)\bigr)q - \bigl((q-1)^2 k^2 - 2q(q-1)k + q(q+1)\bigr)\Bigr]q^k \\
&\;=\; \Bigl[(q-1)^3 k^2 + 2q(q-1)\bigl((q-1)-q+1\bigr)k + q\bigl((q-1)^2 - 2q(q-1) + (q-1)(q+1)\bigr)\Bigr]q^k \;=\; (q-1)^3 k^2 q^k,
\end{aligned}
$$

and dividing by $(q - 1)^2 \neq 0$, $(q - 1)^3 \neq 0$ and telescoping over $j = 0, \dots, n - 1$ proves *(i)*.

*(ii)* From $\frac{(k+1)k}{2} - \frac{k(k-1)}{2} = k$ and $\frac{(k+1)k(k-1)}{3} - \frac{k(k-1)(k-2)}{3} = k(k - 1)$, $\Phi_{k+1}(j, s)_2 - \Phi_k(j, s)_2 = p_2(j) + k\bigl(a_1 + a_2(2j + 1)\bigr) + k(k - 1)a_2 = a_0 + a_1(j + k) + a_2(j + k)^2 = p_2(j + k) = \Phi_1(\Phi_k(j, s))_2 - \Phi_k(j, s)_2$.

3. Expanding $d_{n+1} - 3 d_n = \bigl(3^{n+1} - 2(n + 1)^2 - 1\bigr) - 3\bigl(3^n - 2n^2 - 1\bigr) = 4n^2 - 4n = 4n(n - 1)$ with $d_3 = 8$ and $4n(n - 1) > 0$ ($n \ge 3$) gives $d_n \ge 8 \cdot 3^{n-3}$ by induction. $\square$

- **Worked Check**: At $q = 2, n = 4$, $\sum_{j=0}^3 j^2 2^j = 0 + 2 + 16 + 72 = 90 = F_{2,2}(4)$; Eq. (4.3) gives $d_4 = 3 \times 8 + 4 \times 3 \times 2 = 24 + 24 = 48 = 81 - 33$.

**Counterexample 1.1 (Omitting the Shift-Commutator Term in Discrete Product Differences).** In $\Delta(M u)_k = (k + 1)u_{k+1} - k u_k = k \Delta u_k + u_k + c_{\mathrm{shift}}\Delta u_k$ ($\Delta u_k := u_{k+1} - u_k$), the coefficient $c_{\mathrm{shift}} = 1$ gives $3 \times 9 - 2 \times 5 = 17 = 2 \times 4 + 5 + 4$ at $k = 2, u_2 = 5, u_3 = 9$.

Setting $c_{\mathrm{shift}} = 0$ reduces the right-hand side to $13 \neq 17$, missing $+\Delta u_2 = +4$.

---

### 4.2 Discrete Shifts, Two-Beat Slow-Fast Folding, and Conservative Transfer over Multiple Substeps

One term in the product difference of Section 4.1 comes from a change of index. A shift through $n$ places moves the evaluation point from $k$ to $k+n$. With a quadratic index weight, weighting before shifting yields $(k+n)^2u_{k+n}$. Shifting before weighting yields $k^2u_{k+n}$. Their difference can be computed term by term.

Order also matters in slow-fast coupling. Write the slow and fast coordinates as a column $\binom{c}{w}$. Let $U_b$ act first and $U_a$ second. The block subscripts name the output and input, in that order, with $s$ for slow and $f$ for fast. The two operators have block matrices

$$
U_b=\begin{pmatrix}B_{ss}&B_{sf}\\ B_{fs}&B_{ff}\end{pmatrix},
\qquad
U_a=\begin{pmatrix}A_{ss}&A_{sf}\\ A_{fs}&A_{ff}\end{pmatrix}.
$$

Starting from $w=0$, the first beat generates the slow component $B_{ss}c$ and the fast component $B_{fs}c$. The second slow output receives contributions along two paths, $A_{ss}B_{ss}c$ and $A_{sf}B_{fs}c$. Keeping only the slow component between beats can lose the second contribution. Equation (4.11) measures this loss.

Mori [4] used orthogonal dynamics to track components outside the projection. In this discrete example the second path involves two matrix blocks. The first determines what enters the fast space and the second determines what returns to the slow output.

Now suppose that one slow interval contains $\kappa$ fast substeps. Each substep moves $\gamma$ from the fast reserve $r$ to the slow account $c$. To check any intermediate state, we track both the amount held in the two accounts and the sum of the remaining and completed substeps. Equation (4.12) separates these two checks.

<a id="het-vol01-thm13"></a>
### Theorem 1.3 (Discrete Shift Commutators, Two-Beat Cross-Kernel Folding, and the $\kappa$-Substep Multi-Rate Cross-Channel Conservative Transfer Ledger)

Fix the characteristic-zero field $\mathbb F$ of Definition 1.1 and the split short exact sequence (2.1), with $P=jq$ and $Q=I_X-P=\iota\Pi_{\ker}$.

1. **Discrete shifts and index weights.** On $\mathbb F^{\mathbb N_0}$ let $(Eu)_k=u_{k+1}$ and $(Mu)_k=ku_k$. For every integer $n\ge 0$, we obtain

$$
[E^n,M]=nE^n,\qquad
[E^n,M^2]=E^nM^2-M^2E^n=(2nM+n^2I)E^n. \tag{4.10}
$$

For $n\ge 1$ the second commutator is nonzero as an operator. On a given sequence its entry at $k$ is nonzero exactly when $u_{k+n}\neq 0$.

2. **Two-beat slow-fast cross-horizon folding.** For any $U_a,U_b\in\operatorname{End}_{\mathbb F}(X)$, the difference between the true two-beat slow readout and the product of single-beat slow readouts is the following linear operator on the slow space $\mathcal S_0$.

$$
\begin{aligned}
\Delta_2(U_a,U_b)&:=qU_aU_bj-(qU_aj)(qU_bj)\\
&=qU_a Q U_b j=(qU_a\iota)(\Pi_{\ker}U_bj).
\end{aligned} \tag{4.11}
$$

In four dimensions write $c=(c_1,c_2)^{\mathsf T}$ and $w=(w_1,w_2)^{\mathsf T}$. Take $q(c,w)=c$ and $j(c)=(c,0)$. For $a_i,b_i,h_i\in\mathbb F$ with $i=1,2$, define

$$
\begin{aligned}
U_b(c,w)&=\bigl((1+h_1)c_1,(1+h_2)c_2,-w_1+a_1c_1,-w_2+a_2c_2\bigr)^{\mathsf T},\\
U_a(c,w)&=\bigl(c_1+b_1w_1,c_2+b_2w_2,-w_1,-w_2\bigr)^{\mathsf T}.
\end{aligned}
$$

Then $\Delta_2(U_a,U_b)c=(a_1b_1c_1,a_2b_2c_2)^{\mathsf T}$.

3. **$\kappa$-Substep Multi-Rate Cross-Channel Conservative Transfer Ledger.** Let $\kappa\ge 1$ be an integer and $c_0,r_0,\gamma\in\mathbb F$. In the state $(c,r,b_{\mathrm{rem}},b_{\mathrm{paid}})\in\mathbb F^4$, restrict the last two coordinates to the nonnegative integers embedded in $\mathbb F$. Comparisons of step counts use the usual order on integers. Define one substep by

$$
\begin{aligned}
T_\gamma(c,r,b_{\mathrm{rem}},b_{\mathrm{paid}})
&:=(c+\gamma,\ r-\gamma,\ b_{\mathrm{rem}}-1,\ b_{\mathrm{paid}}+1),\\
&\hspace{18mm} b_{\mathrm{rem}}\ge 1.
\end{aligned} \tag{4.12}
$$

Starting at $(c_0,r_0,\kappa,0)$, the state and its two conserved quantities satisfy the following identities for every integer prefix length $0\le t\le\kappa$.

$$
\begin{aligned}
T_\gamma^t(c_0,r_0,\kappa,0)&=(c_0+t\gamma,r_0-t\gamma,\kappa-t,t),\\
c_t+r_t&=c_0+r_0,\\
b_{\mathrm{rem},t}+b_{\mathrm{paid},t}&=\kappa.
\end{aligned}
$$

The final state is $(c_0+\kappa\gamma,r_0-\kappa\gamma,0,\kappa)$. If a nonnegative reserve is also required, then over $\mathbb Q$ or $\mathbb R$ with $\gamma\ge 0$, the necessary and sufficient initial condition is $r_0\ge\kappa\gamma$.

**Proof.**

1. At entry $k$, $(E^nMu)_k=(k+n)u_{k+n}$ and $(ME^nu)_k=ku_{k+n}$. Subtraction gives the first identity. With the squared weight the difference is $((k+n)^2-k^2)u_{k+n}=(2nk+n^2)u_{k+n}$, giving Eq. (4.10). In characteristic zero, $n\ge 1$ and $k\ge 0$ ensure $n(2k+n)\ne 0$. The constant sequence $u_k=1$ witnesses a nonzero operator.

2. Inserting $I_X=jq+\iota\Pi_{\ker}$ between the two beats gives $qU_aU_bj=(qU_aj)(qU_bj)+(qU_a\iota)(\Pi_{\ker}U_bj)$. Subtract the first term to obtain Eq. (4.11). In four dimensions, $\Pi_{\ker}U_bj(c)=(a_1c_1,a_2c_2)^{\mathsf T}$ and $qU_a\iota(w)=(b_1w_1,b_2w_2)^{\mathsf T}$. Their composition multiplies each coordinate first by $a_i$ and then by $b_i$, giving the stated drift.

3. At $t=0$ the prefix formula gives the initial state. If the formula holds at $t<\kappa$, then $b_{\mathrm{rem},t}=\kappa-t\ge 1$, so the next step is defined. Adding $\gamma,-\gamma,-1,1$ to the four coordinates replaces $t$ by $t+1$ in the formula. The first two changes sum to zero, as do the last two. Both quantities are therefore conserved at every prefix.

At $t=\kappa$ no steps remain. If $\gamma\ge 0$, then the reserve $r_0-t\gamma$ takes its minimum at the endpoint. Thus the reserve stays nonnegative exactly when its final value is nonnegative. $\square$

**Worked check.** Take $c_0=7$, $r_0=13$, $\kappa=4$, and $\gamma=5/4$. The slow account gains $5$ as the fast reserve loses $5$. Each row gives the same two totals, $20$ and $4$.

| $t$ | $c_t$ | $r_t$ | $c_t+r_t$ | $b_{\mathrm{rem},t}$ | $b_{\mathrm{paid},t}$ | $b_{\mathrm{rem},t}+b_{\mathrm{paid},t}$ |
|---:|---:|---:|---:|---:|---:|---:|
| $0$ | $7$ | $13$ | $20$ | $4$ | $0$ | $4$ |
| $1$ | $33/4$ | $47/4$ | $20$ | $3$ | $1$ | $4$ |
| $2$ | $19/2$ | $21/2$ | $20$ | $2$ | $2$ | $4$ |
| $3$ | $43/4$ | $37/4$ | $20$ | $1$ | $3$ | $4$ |
| $4$ | $12$ | $8$ | $20$ | $0$ | $4$ | $4$ |

**Counterexample 1.3 (Omitting the Reserve Debit Breaks Conservation on the First Step).** Fix $\gamma\ne 0$. Introduce a coefficient $c_{\mathrm{comp}}$ only in the reserve debit and keep the counter updates of Eq. (4.12). With $(c',r')$ denoting the updated first two coordinates, we obtain

$$
(c,r)\longmapsto(c+\gamma,\ r-c_{\mathrm{comp}}\gamma),
\qquad
(c'+r')-(c+r)=(1-c_{\mathrm{comp}})\gamma.
$$

At $c_{\mathrm{comp}}=1$ the amount is conserved. Changing only this coefficient to $c_{\mathrm{comp}}=0$ changes the total by $\gamma\ne0$ on the first step. The first update in the table becomes $(33/4,13,3,1)$, raising the total from $20$ to $85/4$. The step counts still add to $4$, so checking them alone misses the error.

---

### 4.3 Skew-Symmetric Zero-Work Telescoping, Tridiagonal Rational $L D L^{\mathsf{T}}$ Completion of Squares, and the $4^m / 2^m$ Stiffness Threshold

For a state $u\in\mathbb Q^M$ on a lattice of $M$ sites, three channels contribute to the quadratic energy balance. Skew transport moves energy between sites with zero net power. Second-order diffusion reduces nearest-neighbor differences, and a first-order stretching perturbation can amplify local gradients.

We derive the positivity criterion for net dissipation by rational linear algebra, retaining cancellation in the sum. Theorem 1.4 in Section 5.3 gives the corresponding result for the three-dimensional fluid equations.

Geometric integration asks which identities of a continuous system survive discretization [8]. Here the first check concerns transport on the spatial grid. Adjacent cells assign opposite signs to their shared flux. Adding the two contributions before estimating the energy change preserves that cancellation.

1. **Skew-Symmetric Zero Work and Discrete Flux Telescoping.** For any skew-symmetric matrix $A_{\mathrm{conv}}^{\mathsf{T}} = -A_{\mathrm{conv}}$ on $\mathbb{F}^M$, transposition gives $u^{\mathsf{T}} A_{\mathrm{conv}} u = -u^{\mathsf{T}} A_{\mathrm{conv}} u \implies u^{\mathsf{T}} A_{\mathrm{conv}} u = 0$.

Nonlinear conservative lattice transport telescopes identically: setting $g_i := u_i u_{i+1}(u_i + u_{i+1})$ writes the nodal product $u_i\bigl[(u_i + u_{i+1})u_{i+1} - (u_{i-1} + u_i)u_{i-1}\bigr] = g_i - g_{i-1}$, so under either zero boundaries ($u_0 = u_{M+1} = 0 \implies g_0 = g_M = 0$) or periodic boundaries ($g_M = g_0$), $\sum_{i=1}^M (g_i - g_{i-1}) = g_M - g_0 \equiv 0$.

- **Four-Site Example**: On $u_{\ast} = (3, -1, 4, 2)^{\mathsf{T}}$ with $u_0 = u_5 = 0$, the fluxes $g_0 = 0$, $g_1 = 3(-1)(2) = -6$, $g_2 = (-1)(4)(3) = -12$, $g_3 = 4(2)(6) = 48$, and $g_4 = 0$ telescope to $(-6) + (-6) + 60 + (-48) = 0$; taking $|g_i - g_{i-1}|$ sitewise before summing replaces the exact value $0$ by the upper bound $6 + 6 + 60 + 48 = +120$.

2. **Rational Completion of Squares ($L D L^{\mathsf{T}}$) for the Tridiagonal Matrix $L_M$.** Let $L_M \in \mathbb{Q}^{M \times M}$ have diagonal entries $2$, super- and sub-diagonal entries $-1$, and all other entries $0$ ($u_0 = u_{M+1} = 0$).

Its quadratic form is $Q_{\mathrm{visc}}(u)=u^{\mathsf T}L_Mu=u_1^2+\sum_{i=1}^{M-1}(u_{i+1}-u_i)^2+u_M^2=2\sum_{i=1}^M u_i^2-2\sum_{i=1}^{M-1}u_i u_{i+1}$.

Completing squares sequentially from $i = 1$ to $M$ -- $2u_1^2 - 2u_1 u_2 = 2(u_1 - \frac{1}{2}u_2)^2 - \frac{1}{2}u_2^2$, leaving $\frac{3}{2}u_2^2$; then $\frac{3}{2}u_2^2 - 2u_2 u_3 = \frac{3}{2}(u_2 - \frac{2}{3}u_3)^2 - \frac{2}{3}u_3^2$, leaving $\frac{4}{3}u_3^2$ -- yields pivot $\frac{i+1}{i}$ at site $i$ and the rational sum of squares

$$
Q_{\mathrm{visc}}(u) \;=\; \sum_{i=1}^{M}\frac{i+1}{i}\Bigl(u_i - \frac{i}{i+1}u_{i+1}\Bigr)^2 \qquad (u_{M+1}:=0).
$$

Equivalently, $L_M = L D L^{\mathsf{T}}$ where $L$ is unit lower bidiagonal with $L_{i+1,i}=-i/(i+1)$ for $1\le i<M$ and $D = \operatorname{diag}(\frac{2}{1}, \frac{3}{2}, \dots, \frac{M+1}{M}) > 0$, giving $\det L_M = \prod_{i=1}^M \frac{i+1}{i} = M + 1$.

Take $6h=1$ and unit viscosity weight $\nu_0=1$. The normalized transport power at site $i$ is $u_i C_i(u)=\frac{1}{6h}(g_i-g_{i-1})=g_i-g_{i-1}$. Section 5.3, Eq. (4.13), gives the convective term $C_i(u)$ for general grid spacing $h$.

On $u_{\ast} = (3, -1, 4, 2)^{\mathsf{T}}$, $\frac{49}{2} + \frac{121}{6} + \frac{25}{3} + 5 = 58 = 9 + 16 + 25 + 4 + 4 > 0$: true net dissipation is $+58$, whereas the coarse sitewise absolute-value lower bound drops to $58 - 120 = -62 < 0$.

In symmetric elimination as treated by Golub and Van Loan [7], each pivot comes from the preceding Schur complement. Here the rational pivots are positive, so zero energy forces every square to vanish. Back substitution from the zero right boundary then determines the vector one site at a time.

3. **Regime II stiffness threshold $m^*$.** Fix rational coefficients $\nu_0>0,\ \rho_0>0$. Assume both channels use the same positive-definite form $Q_{\mathrm{visc}}(u)>0\ (u\ne 0)$ from item 2. Under dyadic refinement $h_m=h_0/2^m$, the model assigns the factors $4^m$ to second-order damping and $2^m$ to the first-order stretching envelope. Their horizon-efficiency ratio is $\eta(m)=2^m$.

For $u\in\mathbb Q^M\setminus\{0\}$, divide $(4^m\nu_0-2^m\rho_0)Q_{\mathrm{visc}}(u)\ge 0$ by $2^m\nu_0 Q_{\mathrm{visc}}(u)>0$ to obtain $2^m\ge\rho_0/\nu_0$. The smallest admissible nonnegative level is $m^*=\max(0,\lceil\log_2(\rho_0/\nu_0)\rceil)$. The envelope is strictly positive exactly when $2^m>\rho_0/\nu_0$. Under the stated stretching bound this suffices for positive net dissipation.

For $\nu_0=1$, $\rho_0=3$, and $Q_{\mathrm{visc}}(u)=58$, the envelope gives $-116$ at both levels $m=0,1$. At $m^*=2$ it gives $(16-12)\times58=+232$.

---

### 4.4 When Can We Project After Each Beat?

**Sign under equal scaling.** Suppose $H_A(m)=s_m^d a_0$ and $H_B(m)=s_m^d b_0$ with $s_m>0$ and $b_0>0$. Then the ratio $\eta_{A/B}(m)=a_0/b_0$ is independent of the level. For $Q_0(u)>0$, the difference $s_m^d(a_0-b_0)Q_0(u)$ has the sign of $a_0-b_0$. One level suffices to determine the sign at every level.

Zwanzig [5] studied memory effects after eliminating degrees of freedom. Chorin, Hald, and Kupferman [6] used a projection representation in optimal prediction. Starting from the same state, we compare projection at every beat with a single final readout. The test is whether every reachable fast component lies in the kernel of the corresponding return map.

**Factorization of slow readouts.** For a family of linear maps $\{U_a\}\subseteq\operatorname{End}_{\mathbb F}(X)$, projection after each beat depends on whether a component that leaves the slow space can later affect the slow readout. Let $r\ge 1$ and $s\ge 0$. Consider the factorization and the fast-kernel excursion $E_s$ below. For $s=0$ the product of the parenthesized factors is the identity.

$$
\begin{aligned}
q U_{a_r}\cdots U_{a_1} j&=(q U_{a_r} j)\cdots(q U_{a_1} j),\\
E_s&:=qU_a(Q U_{i_s})\cdots(Q U_{i_1})Q U_bj.
\end{aligned}
$$

The first identity holds for all finite words if and only if $E_s=0$ for every $s\ge0$ and every choice of indices. In particular, if $QU_aj=0$ for every $a$, or if $qU_a\iota=0$ for every $a$, all excursions vanish. These two one-way block-triangular conditions require no inner product on $X$.

**Proof.** Insert $I_X=P+Q$ between each pair of adjacent operators. The choice $P=jq$ at every position gives the product of single-beat slow readouts. Splitting each other term at every occurrence of $P=jq$ writes it as a product of slow blocks and at least one excursion. If every $E_s=0$, all such terms vanish.

Conversely, suppose there is a nonzero excursion and choose one with $s$ minimal. In the corresponding word, every term mixing $P$ and $Q$ contains a shorter excursion and hence vanishes. The full slow readout therefore differs from the product of single-beat projections by exactly the nonzero all-$Q$ term $E_s$, contradicting the factorization. $\square$

Testing $E_0=\Delta_2$ alone cannot settle the question for all words. For example, on $\mathbb F^3$ take $U(c,x_1,x_2)=(c+x_2,c,x_1)$, with $q$ selecting the first coordinate and $j(c)=(c,0,0)$. Starting at $(1,0,0)$ gives $(1,1,0)$, $(1,1,1)$, then $(2,1,1)$. Thus $qUj=qU^2j=1$ while $qU^3j=2$.

**Counterexample 1.5 (Premature Single-Beat Slow Projection Annihilates Two-Beat Cross-Kernel Drift).** Use the four-dimensional operators of Theorem 1.3(2). Fix the parameters and input $j(c)$ with at least one $a_i b_i c_i\ne 0$. By Eq. (4.11), the first beat generates $\Pi_{\ker}U_bj(c)=(a_1c_1,a_2c_2)^{\mathsf T}$, and both beats together give

$$
\begin{aligned}
qU_aU_bj(c)
&=\begin{pmatrix}(1+h_1)c_1\\(1+h_2)c_2\end{pmatrix}
+\begin{pmatrix}a_1b_1c_1\\a_2b_2c_2\end{pmatrix},\\
\Delta_2(U_a,U_b)c&=qU_a Q U_bj(c)=(a_1b_1c_1,a_2b_2c_2)^{\mathsf T}.
\end{aligned}
$$

Now change only the intermediate step by inserting the slow projection $P=jq$ after the first beat. Since $QP=0$, the fast component changes from $QU_bj(c)$ to $QPU_bj(c)=0$, giving

$$
qU_a P U_bj(c)=(qU_aj)(qU_bj)c
=\bigl((1+h_1)c_1,(1+h_2)c_2\bigr)^{\mathsf T}.
$$

The difference is the entire nonzero drift $\Delta_2(U_a,U_b)c$. Projection removes the contribution through the fast kernel and preserves the direct slow path.

Take $a=(2,3)$, $b=(5,-1)$, $h=(1,2)$, and $c=(4,7)^{\mathsf T}$. The first beat yields $(8,21,8,21)^{\mathsf T}$. The full second beat gives the slow readout $(8+5\cdot 8,21-21)^{\mathsf T}=(48,0)^{\mathsf T}$. Projecting early gives $(8,21)^{\mathsf T}$, a loss of $(40,-21)^{\mathsf T}$.

---

<a id="het-vol01-sec5"></a>
## Section 5. Domain Applications (Selective Reading): Prime-Counting Sieves, Elliptic Curve Models, Interface Singularities in PDEs, and Reduction-Drift Criteria

> **Reading guide.** Sections 5.1, 5.2, and 5.3 each build directly on the first four sections. Section 5.4 uses the sieve of Section 5.1 and the energy estimates of Section 5.3 to explain when an intermediate reduction changes the target.

> For finite truncation and coordinate invariants, follow Sections 5.1 and 5.2 with Examples Volume 1. For slow-fast coupling and dissipation, follow Sections 4.2 and 5.3 with Examples Volume 2. For state summaries and information loss, follow Proposition 1.1 and Section 5.4 with Examples Volume 3. [Section 6](#het-vol01-sec6) links to each volume.

---

### 5.1 Branch A (Analytic and Elementary Number-Theoretic Sieves): Nilpotent Windows in the Formal Dirichlet Ring and Exact Prime-Counting Identities (Theorem 1.2)

**Context and Connection to the Common Trunk**: We seek an exact finite formula for $\pi(X)$ on any bounded interval $[1,X]$, without assumptions on analytic convergence or zeros of $\zeta(s)$. For $1\le X<p^{\ast}$ count only the sieved primes at most $X$. For $X\ge p^{\ast}$ choose $m\ge1$ with $X<q^{m+1}$ and apply (4.7).

Two steps realize **Regime I finite-window nilpotency**: first, remove the multiplicative identity $1$ ($\delta_1 = 1^{-s}$) per **Rule I**; second, pre-sieve out multiples of $2$ and $3$ ($p^* = 3$, primorial $P(3) = 6$).

Then the infinite coprime candidate set $A(\infty; 3) := \{n \in \mathbb{N} : n \ge 2,\ \gcd(n, 6) = 1\} = \{5, 7, 11, 13, 17, 19, 23, 25, 29, 31, 35, \dots\}$ and, for every $Y \ge 5$, its nonempty bounded window slice $A(Y; 3) := A(\infty; 3) \cap [1, Y]$ (empty when $1 \le Y < 5$) have minimum element $q = 5$.

Dirichlet convolution in the ring studied by Cashwell and Everett [9] collects terms by factorizations of the index. With five as the smallest allowed factor, each additional factor multiplies the minimum product by five. The right endpoint thus fixes the maximum word length needed.

Counting ordered factor sequences as in Volume 00, Section 1, let $\mathcal{N}_k(Y; 3)$ denote the number of ordered $k$-tuples $(d_1, \dots, d_k) \in A(Y; 3)^k$ with $d_1 \cdots d_k \le Y$: $\mathcal{N}_1(Y; 3)$ counts elements of $A(Y; 3)$, $\mathcal{N}_2(Y; 3)$ counts ordered pairs with $d_1 d_2 \le Y$ (minimum $25$), and $\mathcal{N}_3(Y; 3)$ counts ordered triples with $d_1 d_2 d_3 \le Y$ (minimum $125$).

On $X \in [3, 125)$, every $k$-tuple with $k \ge 3$ has product at least $5^3 = 125 > X$ and contributes $0$ ($\mathcal{N}_k(X; 3) \equiv 0$ for all $k \ge 3$).

At $X = 48$ ($\pi(48) = 15$, namely $2, 3$ plus $13$ primes in $[5, 47]$), $A(48; 3)$ has $\mathcal{N}_1(48; 3) = 15$ elements ($13$ primes plus $25 = 5^2$ and $35 = 5 \times 7$), while $\mathcal{N}_2(48; 3) = 3$ from $(5, 5), (5, 7), (7, 5)$.

In $\mathcal{N}_1(48; 3) - \frac{1}{2}\mathcal{N}_2(48; 3)$, $35$ cancels via $+1 - \frac{1}{2}(2) = 0$ and $25 = 5^2$ leaves $+1 - \frac{1}{2}(1) = +\frac{1}{2}$; using the **same sieve threshold** $p^{\ast}=3$ on $\lfloor \sqrt{48} \rfloor = 6$ gives $A(6; 3) = \{5\}$ ($\mathcal{N}_1(6; 3) = 1$), so subtracting $\frac{1}{2}\mathcal{N}_1(6; 3) = \frac{1}{2}$ and adding $\pi(3) = 2$ recovers $2 + (15 - \frac{3}{2}) - \frac{1}{2} = 15 = \pi(48)$.

Mobius inversion [10] separates primes from higher prime powers here. The half left at 25 in the main window pairs with the half subtracted at 5 in the square-root window. Both counts use the same sieve base.

Theorem 1.2(3) constructs the matrix $H_{\mathrm{sieve}}$ in Eq. (4.9) on a representative slice of five multiplicative orbit types $\{1,p,p_1p_2,p^2,p_1p_2p_3\}$, independent of the counting window $X<125$. On this slice the deficit rank is $\nu=0$ and rises to $1$ upon deletion of any row.

Formally, define the truncated convolution quotient algebra $\mathcal{A}_N(\mathbb{Q}) = \bigoplus_{n=1}^N \mathbb{Q}\delta_n$ ($N = \lfloor Y \rfloor$, $\delta_a * \delta_b = \delta_{ab}\mathbf{1}_{ab \le N}$). The product is truncated to $0$ when $ab>N$. Denote the **Mobius function** by $\mu(r)$ ($\mu(1) = 1$, $\mu(p_1 \cdots p_t) = (-1)^t$ for distinct primes, and $\mu(r) = 0$ if $p^2 \mid r$). These rules give $\sum_{r \mid \ell} \mu(r) = \mathbf{1}_{\ell = 1}$.

Fix a prime threshold $p^* \ge 2$, primorial $P(p^*) := \prod_{p \le p^*} p$, and next prime $q := p_{\pi(p^*) + 1} > p^*$. For real $Y \ge 1$, set

$$
A(Y; p^*) := \bigl\{ n\in\mathbb{N} : 2 \le n \le Y,\ \gcd(n, P(p^*)) = 1 \bigr\}, \qquad \pi_{>p^*}(Y) := \#\bigl\{ p\in\mathbb{P} : p^* < p \le Y \bigr\} = \max\bigl(0,\ \pi(\lfloor Y\rfloor) - \pi(p^*)\bigr), \tag{4.4}
$$

$$
\mathcal{N}_k(Y; p^*) \;:=\; \sum_{n=1}^{\lfloor Y\rfloor} v_A^{*k}(n) \;=\; \#\bigl\{ (d_1,\dots,d_k)\in A(Y; p^*)^k \;:\; d_1 d_2 \cdots d_k \le Y \bigr\} \qquad \Bigl(v_A:=\sum_{n\in A(Y;p^*)}\delta_n\Bigr). \tag{4.5}
$$

<a id="het-vol01-thm12"></a>
### Theorem 1.2 (Finite-Window Nilpotency, Formal Dirichlet Prime-Power Sum, Same-Base Mobius Inversion Identity, and Five-Orbit Calibration Matrix)

Fix a prime threshold $p^* \ge 2$ and next prime $q = p_{\pi(p^*) + 1} > p^*$.

1. **Finite-Window Nilpotency After Removing $\delta_1$.** Retaining $\delta_1$ gives $(\delta_1 + v_A)^{*k}(1) = 1 \neq 0$ for all $k \ge 1$; after removing $\delta_1$, the untruncated series $v_\infty := \sum_{n \in A(\infty; p^*)} \delta_n$ ($A(\infty; p^*) := \{n \ge 2 : \gcd(n, P(p^*)) = 1\}$) satisfies $\inf \operatorname{supp}(v_\infty^{*k}) = q^k$, setting $H_{\mathrm{mult}}(m) = q^{m+1}$ ($m \ge 1$).

Hence for every real $Y \in [1, q^{m+1})$ (including $1 \le Y < q$, where $v_A = 0$) and every $k > m$, $v_A^{*k} = 0$ in $\mathcal{A}_{\lfloor Y \rfloor}(\mathbb{Q})$ and $\mathcal{N}_k(Y; p^*) \equiv 0$.

2. **Formal Dirichlet Prime-Power Sum and Same-Base Mobius Inversion Formula.** Set $J_m(Y; p^*) := \sum_{k=1}^m \frac{(-1)^{k-1}}{k}\mathcal{N}_k(Y; p^*)$. For **every real $Y \in [1, q^{m+1})$**, we obtain

$$
J_m(Y; p^*) \;=\; \sum_{r=1}^{m}\frac{1}{r}\,\pi_{>p^*}\bigl(Y^{1/r}\bigr), \tag{4.6}
$$

Using the **same sieve threshold** $p^{\ast}$ in every root subwindow $X^{1/r}$, we obtain for every real $X \in [p^{\ast}, q^{m+1})$

$$
\pi(X) \;=\; \pi(p^*) \;+\; \sum_{r=1}^{m}\sum_{k=1}^{\lfloor m/r\rfloor}\frac{\mu(r)(-1)^{k-1}}{r k}\,\mathcal{N}_k\bigl(\lfloor X^{1/r}\rfloor; p^*\bigr). \tag{4.7}
$$

In particular, for $p^* = 3, q = 5, m = 2$, every $X \in [3, 125)$ satisfies

$$
\pi(X) \;=\; 2 + \Bigl(\mathcal{N}_1(X; 3) - \frac{1}{2}\mathcal{N}_2(X; 3)\Bigr) - \frac{1}{2}\mathcal{N}_1\bigl(\lfloor\sqrt{X}\rfloor; 3\bigr). \tag{4.8}
$$

3. **Kernel factorization and row-deletion minimality for five multiplicative orbit types.**

Use the five multiplicative orbit types $\{1,p,p_1p_2,p^2,p_1p_2p_3\}$ as a basis of $\mathbb Q^5$, with primes above $p^*$ and distinct subscripts denoting distinct primes. The five observation rows record the unit indicator, total count, ordered two-factor and three-factor counts, and the prime-square indicator. The two targets count primes and twice the weighted prime powers, respectively.

These five types exclude $p^3$ and $p_1^2p_2$. The reconstruction matrix below sends the column $(0,1,4,3,0)^{\mathsf T}$ for $p_1^2p_2$ to zero and the column $(0,1,2,1,0)^{\mathsf T}$ for $p^3$ to $(1/3,2/3)^{\mathsf T}$. Removing the pure-cube contribution from the first count requires the cube-root subwindow in Eq. (4.7). On the five stated orbit types, take

$$
H_{\mathrm{sieve}} = \begin{pmatrix} 1&0&0&0&0 \\ 1&1&1&1&1 \\ 0&0&2&1&6 \\ 0&0&0&0&6 \\ 0&0&0&1&0 \end{pmatrix}, \quad
B_{\mathrm{prime}} = \begin{pmatrix} 0&1&0&0&0 \\ 0&2&0&1&0 \end{pmatrix}, \quad
F_{\mathrm{sieve}} = \begin{pmatrix} -1 & 1 & -1/2 & 1/3 & -1/2 \\ -2 & 2 & -1 & 2/3 & 0 \end{pmatrix}. \tag{4.9}
$$

Then $\det H_{\mathrm{sieve}} = -12 \neq 0$ and $B_{\mathrm{prime}} = F_{\mathrm{sieve}} H_{\mathrm{sieve}}$ ($\nu = 0$).

Deleting row $i$ from the 5-row observation matrix leaves a nonzero kernel vector $w^{(i)}$. In order, these vectors are $w^{(1)} = (1, -1, 0, 0, 0)^{\mathsf{T}}$, $w^{(2)} = (0, 1, 0, 0, 0)^{\mathsf{T}}$, $w^{(3)} = (0, -1, 1, 0, 0)^{\mathsf{T}}$, $w^{(4)} = (0, 2, -3, 0, 1)^{\mathsf{T}}$, and $w^{(5)} = (0, -1, -1, 2, 0)^{\mathsf{T}}$. In each case $\nu=1$ relative to $e_2^{\mathsf T}$.

**Proof.**

1. At $1$ only the all-unit tuple contributes to a power containing the unit, so its coefficient is always $1$. After removing the unit, every factor is at least $q$. The untruncated convolution power of order $k$ has exactly one tuple $(q,\dots,q)$ at $q^k$, so its lower support bound is exactly $q^k$. If $Y<q^{m+1}$ and $k\ge m+1$, every product satisfies $d_1\cdots d_k\ge q^{m+1}>Y$ and vanishes in the window.

2. Work in the formal Dirichlet series ring $\mathcal{D}(\mathbb{Q}) := \prod_{n=1}^\infty \mathbb{Q} \cdot n^{-s}$. For $n = p_1^{\alpha_1} \cdots p_t^{\alpha_t} \ge 2$, let $\Omega(n) := \alpha_1 + \cdots + \alpha_t \ge 1$ denote total prime-factor multiplicity.

Because every term of $U := \sum_{n \in A(\infty; p^*)} n^{-s}$ has $n \ge q \ge 2$ ($\Omega(n) \ge 1$), the coefficient of $n^{-s}$ in $U^k$ vanishes for all $k > \Omega(n)$, so formal series manipulations require no analytic convergence.

Unique prime factorization gives $1^{-s} + U = \prod_{p \ge q}(1 - p^{-s})^{-1}$, and taking the formal logarithm $\log(1^{-s} + U) = \sum_{k=1}^\infty \frac{(-1)^{k-1}}{k} U^k$ yields coefficientwise

$$
\sum_{k=1}^{\infty}\frac{(-1)^{k-1}}{k}\Bigl(\sum_{n\in A(\infty;p^*)} n^{-s}\Bigr)^k \;=\; \sum_{p\in\mathbb{P},\,p\ge q}\sum_{r=1}^{\infty}\frac{1}{r}\,p^{-rs}.
$$

For a squarefree composite $n=p_1\cdots p_d\in A(\infty;p^*)$ with $d\ge 2$, let $S(d,k)$ denote the Stirling number of the second kind counting partitions of the $d$ distinct primes into $k$ nonempty unordered blocks. Ordering the blocks yields $k!\,S(d,k)$ ordered factorizations.

The coefficient of $n^{-s}$ on the right is zero, so comparison gives $\sum_{k=1}^d(-1)^{k-1}(k-1)!\,S(d,k)=0$. For a composite such as $p_1^2p_2$, the ordered factorization counts are $1,4,3$, again giving $1-4/2+3/3=0$. Only pure prime powers $p^r$ retain weight $1/r$.

Summing coefficients over $1 \le n \le \lfloor Y \rfloor$ for $Y \in [1, q^{m+1})$ truncates the left side to $J_m(Y; p^*)$ by Item 1, while $p \le \lfloor Y^{1/r} \rfloor \iff p^r \le Y \iff p^r \le \lfloor Y \rfloor$ ($p^r \in \mathbb{Z}$) gives Eq. (4.6) (since $\pi_{>p^*}(Y^{1/r}) = 0$ for $r > m$).

For $X \in [p^*, q^{m+1})$ and $1 \le r \le m$, $m' := \lfloor m / r \rfloor$ satisfies $m + 1 \le r(m' + 1) \implies X^{1/r} < q^{m'+1}$, so $J_m(X^{1/r}; p^*) = J_{m'}(\lfloor X^{1/r} \rfloor; p^*)$, and $\pi_{>p^*}(X^{1/(r\ell')}) = 0$ whenever $r \ell' > m$.

Interchanging the finite double sum via $\ell := r \ell' \le m$ gives $\sum_{r=1}^m \frac{\mu(r)}{r} J_m(X^{1/r}; p^*) = \sum_{r=1}^m \frac{\mu(r)}{r}\sum_{\ell' : r\ell' \le m}\frac{1}{\ell'}\pi_{>p^*}(X^{1/(r\ell')}) = \sum_{\ell=1}^m \frac{1}{\ell}\pi_{>p^*}(X^{1/\ell})\sum_{r \mid \ell}\mu(r) = \pi_{>p^*}(X)$. Since $X\ge p^{\ast}$, add $\pi(p^{\ast})$ for (4.7). Set $m=2,p^{\ast}=3$ for (4.8).

3. Cofactor expansion gives $\det H_{\mathrm{sieve}} = \det\bigl(\begin{smallmatrix} 2 & 1 & 6 \\ 0 & 0 & 6 \\ 0 & 1 & 0 \end{smallmatrix}\bigr) = -12 \neq 0$, matrix multiplication verifies $F_{\mathrm{sieve}} H_{\mathrm{sieve}} = B_{\mathrm{prime}}$, and $H_{\mathrm{sieve}}[w^{(1)} \cdots w^{(5)}] = \operatorname{diag}(1, 1, 2, 6, 2)$ with $e_2^{\mathsf{T}}[w^{(1)} \cdots w^{(5)}] = (-1, 1, -1, 2, -1)$ certifies $\nu = 1$ upon deleting any row.

$\square$

- **Four-Point Check of Eq. (4.8) ($X \in [3, 125)$)**: $X = 5 \Rightarrow 2 + 1 - 0 = 3$; $X = 25 \Rightarrow 2 + (8 - \frac{1}{2}) - \frac{1}{2} = 9$; $X = 48 \Rightarrow 2 + (15 - \frac{3}{2}) - \frac{1}{2} = 15$; $X = 100 \Rightarrow 2 + (32 - \frac{16}{2}) - \frac{2}{2} = 25$.

**Counterexample 1.2 (First Undercount at $X=175$).** The second-order identity (4.8) holds for $3\le X<5^3=125$. We now examine the terms beyond that bound.

At $X = 125 = 5^3$, omitting $(5, 5, 5)$ drops $+\frac{1}{3}\mathcal{N}_3(125; 3) = +\frac{1}{3}$, which happens to cancel the omitted cube-root term $-\frac{1}{3}\mathcal{N}_1(5; 3) = -\frac{1}{3}$ (outputting $30$).

The least product of a triple other than $(5,5,5)$ is $5^2\cdot7=175$. Throughout $125\le X<175$, the cube-root subwindow still contains only $5$, so these terms continue to cancel.

At $X = 175 = 5^2 \times 7$, $(\mathcal{N}_1, \mathcal{N}_2, \mathcal{N}_1(13; 3)) = (58, 38, 4)$, while four ordered triples in $A(175; 3)^3$ satisfy $d_1 d_2 d_3 \le 175$ -- $(5, 5, 5)$ (product $125$) together with $(5, 5, 7), (5, 7, 5), (7, 5, 5)$ (product $175$) -- giving $\mathcal{N}_3(175; 3) = 4$ against $\mathcal{N}_1(\lfloor 175^{1/3} \rfloor; 3) = \mathcal{N}_1(5; 3) = 1$.

Omitting the net $m = 3$ correction $+\frac{4}{3} - \frac{1}{3} = +1$ causes Eq. (4.8) to output $2 + (58 - 19) - 2 = 39 \neq 40 = \pi(175)$. At order three the guaranteed range extends to $X<5^4=625$, which includes $175$.

---

### 5.2 Branch B (Arithmetic Algebraic Geometry): Global Minimal Weierstrass Models and $2$-Adic Valuation Shifts Under Isomorphism

**Context and Connection to the Common Trunk**: Whether an elliptic curve over $\mathbb{Q}$ has good (smooth) or bad (singular) reduction modulo a prime such as $p = 2$ is an invariant of its $\mathbb{Q}$-isomorphism class.

An integral Weierstrass equation for this elliptic curve $y^2 + a_1 x y + a_3 y = x^3 + a_2 x^2 + a_4 x + a_6$ ($a_i \in \mathbb{Z}$) carries an integer discriminant $\Delta \neq 0$, whose **$2$-adic valuation** $v_2(\Delta)$ counts the multiplicity of $2$ dividing $\Delta$ ($v_2(\Delta) = 0$ iff $\Delta$ is odd).

For a nonzero rational number $a/b$ with nonzero integers $a,b$, define $v_2(a/b)=v_2(a)-v_2(b)$.

An elliptic curve over $\mathbb Q$ admits a global minimal integral model minimizing the discriminant valuation at every prime $p$ simultaneously. All such models have the same discriminant. Imposing $a_1,a_3\in\{0,1\}$ and $a_2\in\{-1,0,1\}$ also determines the equation uniquely.

Silverman [12] gives the transformation laws for the invariants of a Weierstrass equation. When we compare two integral models, the twelfth power in the discriminant transformation isolates the change in valuation due to the choice of coordinates.

For the curve $E$, let $c_4$ denote the standard Weierstrass polynomial invariant of weighted degree $4$, with $a_i$ of weight $i$. See Worked Examples, Volume 1, Chapter 3, Eq. (3.2), for the derivation.

Recall the change of units for the square in the Introduction. For $u\in\mathbb Q^\times$, under $(x',y')=(u^2x,u^3y)$, one has $\Delta'=u^{12}\Delta$ and $c_4'=u^4c_4$. Thus $j(E)=c_4^3/\Delta$ and $v_2(\Delta)\bmod 12$ are invariant under this change of coordinates. The outcome of testing $v_2(\Delta)=0$ on a given equation can change. Apply Rule III by testing a minimal model for good reduction at $2$.

**Explicit Coordinate Check on $E_{11}$**: Start from the normalized global minimal model of conductor $11$ $E_{11} : y^2 + y = x^3 - x^2 - 10x - 20$ ($c_4 = 496$, $\Delta_{\min} = -11^5 = -161051$, $v_2(\Delta_{\min}) = 0$).

Substituting $x = x' / 4$, $y = y' / 8$ under $(x', y') = (4x, 8y)$ and clearing denominators by $64$ gives the $\mathbb{Q}$-isomorphic integral model

$$
y'^2 + 8y' \;=\; x'^3 - 4x'^2 - 160x' - 1280,
$$

with discriminant $\Delta'=2^{12}\Delta_{\min}=-2^{12}\cdot 11^5$. Thus $v_2(\Delta')=12$, reversing the test on the displayed equation from true to false. The original minimal model has odd discriminant, so the curve still has good reduction at $2$.

Chapter 3 of [Examples Volume 1](../04_Worked_Mathematical_Examples_Track_Y-HEC_3_Volumes_EN/01_Y-HEC_Math_Examples_Vol1_Algebra_Formal_Series_and_Discrete_Number_Theory.md#het-app01-entry) derives the scaling formulas term by term and computes the same valuation change on a different curve of conductor $11$ with minimal discriminant $-11$.

The curve in Examples Volume 1 is LMFDB 11.a3 [13]. Its minimal discriminant has valuation one at the prime eleven. The curve studied here has valuation five at that prime. The same coordinate scaling increases the valuation at two by twelve in both examples.

---

### 5.3 Branch C (Interface Singularities in Nonlinear PDEs and 3D Fluid Envelopes): Codimension-1 Distributional Hessian Measures and 3D Enstrophy Balances (Theorem 1.4)

In the Introduction, $|x|$ has a slope jump of $+2$ at the origin. We now study a similar corner across the equatorial plane in three dimensions. We compute the surface measure in the distributional Hessian and ask how much curvature the trace integral over a thin collar retains after smoothing.

Starting from zero-work transport in Section 4.3, we then study the vorticity $\omega=\nabla\times\mathbf u$ and enstrophy $\tfrac12\|\omega\|_{L^2}^2$ of an unforced incompressible flow. On the three-dimensional torus the Biot--Savart operator recovers the zero-mean velocity from vorticity. The symmetric part $S[\omega]$ of its gradient determines stretching. This term vanishes in planar flow and must be retained in the three-dimensional balance.

#### Equatorial Plane $\Gamma = \{y_3 = 0\}$, Distributional Hessian Measure, and the Trace Integral over a Thin 3D Layer

On $\mathbb{R}^3 \setminus \{0\}$, let $W(y) = \phi(r)\,|\eta|$ with $r = |y| = \sqrt{y_1^2 + y_2^2 + y_3^2}$, $\eta = y_3 / r$, and $\phi \in C_c^\infty(0, \infty)$ ($\phi \ge 0$, $\phi \not\equiv 0$, $I_\phi := \int_0^\infty \phi(r)\,dr > 0$).

Inside $\Omega_\pm = \{\pm y_3 > 0\}$, $W$ is $C^\infty$-smooth and tangential derivatives match across $\Gamma = \{y_3 = 0\}$, while along $e_3 = (0, 0, 1)^{\mathsf{T}}$ the one-sided limits $\partial_{y_3} W(y', 0^\pm) = \pm\frac{\phi(|y'|)}{|y'|}$ ($y' = (y_1, y_2) \neq 0$) have normal jump $[\partial_{y_3} W]_\Gamma(y') := \frac{2\phi(|y'|)}{|y'|} > 0$ on $\{\phi(|y'|) > 0\}$.

The definition of weak derivatives [14] calls for integration by parts on the two sides against a common test field. Test fields compactly supported inside the separate open half-spaces have zero trace on the interface and cannot detect the normal jump just computed.

Take one smooth compactly supported matrix test field on the ambient domain. Integrate by parts twice on each of $\Omega_+$ and $\Omega_-$ using its restriction. The boundary contributions from the function and its tangential derivatives cancel. The normal derivative contributes its jump. Writing $H_{W,\mathrm{bulk}}$ for the classical Hessian on the open half-spaces gives

$$
D^2 W \;=\; H_{W,\mathrm{bulk}}\,dy \;+\; [\partial_{y_3} W]_\Gamma (e_3\otimes e_3)\,dS_{y_3=0}. \tag{4.12a}
$$

Omitting the surface term in Eq. (4.12a) drops $\int_\Gamma [\partial_{y_3} W]_\Gamma |u_3|^2\,dS > 0$ on every smooth divergence-free velocity field (or field with $L^2_{\mathrm{loc}}$ normal trace on $\Gamma$) whose normal component $u_3\rvert_\Gamma$ is nonzero on a subset of positive surface measure inside $\{\phi(|y'|) > 0\}$.

Take $0<\delta<1$. On $|\eta|\le\delta$ replace $|\eta|$ by an even quartic $s_\delta=A+B\eta^2+C\eta^4$. Match its value, first derivative, and second derivative at $\delta$ to $\delta,1,0$. Evenness ensures second-order matching at $-\delta$. Solving $2B+12C\delta^2=0$ and $2B\delta+4C\delta^3=1$ determines $B,C$. The value fixes $A$, giving the unique solution

$$
s_\delta(\eta)=\frac{3\delta}{8}+\frac{3}{4\delta}\eta^2-\frac{1}{8\delta^3}\eta^4,\qquad
s_\delta'(\eta)=\frac{3\eta}{2\delta}-\frac{\eta^3}{2\delta^3}.
$$

Since $s_\delta''(\eta)=\frac{3}{2\delta}(1-\eta^2/\delta^2)\ge 0$, the difference of endpoint slopes and the value at the center give

$$
\int_{-\delta}^\delta s_\delta''(\eta)\,d\eta=2,\qquad
\max_{|\eta|\le\delta}s_\delta''(\eta)=\frac{3}{2\delta}\longrightarrow+\infty\quad(\delta\to0^+).
$$

Set $W_\delta=\phi(r)s_\delta(\eta)$ inside the collar and keep $W$ outside. Using $\nabla r\cdot\nabla\eta=0$, $|\nabla\eta|^2=(1-\eta^2)/r^2$, and $\Delta\eta=-2\eta/r^2$, we find the trace of the three-dimensional Hessian.

$$
\Delta W_\delta=\left(\phi''(r)+\frac{2}{r}\phi'(r)\right)s_\delta(\eta)
+\frac{\phi(r)}{r^2}\left[(1-\eta^2)s_\delta''(\eta)-2\eta s_\delta'(\eta)\right].
$$

In spherical coordinates $dy=r^2\,dr\,d\eta\,d\varphi$, the radial term integrates to zero because $\int_0^\infty(r^2\phi'(r))'\,dr=0$. Since $\int_{-\delta}^\delta\eta^2s_\delta''(\eta)\,d\eta=2\delta^2/5$, the concentrating term containing $s_\delta''$ contributes $4\pi(1-\delta^2/5)I_\phi$.

The first-order angular term contributes $2\pi I_\phi\int_{-\delta}^\delta(-2\eta s_\delta'(\eta))\,d\eta=-16\pi\delta^2I_\phi/5$. Thus the complete smoothed trace integral over the collar is $4\pi(1-\delta^2)I_\phi$. The original bulk trace integral over the two parts of the collar with $0<|\eta|\le\delta$ is $2\pi I_\phi\int_{-\delta}^\delta(-2|\eta|)\,d\eta=-4\pi\delta^2 I_\phi$.

The weak formulation of conservation laws relates the fluxes on the two sides of a discontinuity [16]. The interface quantity here is the jump in the normal derivative. To isolate its contribution after smoothing, we evaluate both volume integrals over the same layer.

Subtracting the original bulk trace leaves exactly the total singular mass for every collar width. The last equality follows by polar integration on the plane $\Gamma$.

$$
\begin{aligned}
\int_{|\eta|\le\delta}\bigl(\Delta W_\delta-\operatorname{tr}H_{W,\mathrm{bulk}}\bigr)\,dy
&=4\pi(1-\delta^2)I_\phi+4\pi\delta^2 I_\phi\\
&=4\pi I_\phi=\int_\Gamma [\partial_{y_3} W]_\Gamma\,dS .
\end{aligned}
$$

As $\delta\to0^+$, the concentrating term and the full smoothed trace integral also converge separately to $4\pi I_\phi$.

On a grid, neighboring cells in a conservative scheme share a numerical flux [15]. The convective work below likewise cancels across interfaces. Replacing the two edges to zero boundary values by one periodic edge preserves zero total convective work but changes the edges used to compute viscous dissipation.

<a id="het-vol01-thm14"></a>
### Theorem 1.4 (Discrete Convective Telescoping, All-Order Rational $L D L^{\mathsf{T}}$ for $L_M$, Discrete Energy and Enstrophy Balances, and the Dissipation Threshold Criterion for Fixed Stretching Ratios)

1. **Vanishing of Discrete Convective Power Under Zero and Periodic Boundaries.** Over $\mathbb{F}$ ($\operatorname{char}(\mathbb{F}) = 0$), $A_{\mathrm{conv}}^{\mathsf{T}} = -A_{\mathrm{conv}} \implies u^{\mathsf{T}} A_{\mathrm{conv}} u = 0$. For the $M$-site ($M \ge 1$, $h \neq 0$) one-dimensional conservative Burgers convection operator

$$
C_i(u) \;:=\; \frac{1}{6h}\Bigl((u_i + u_{i+1})u_{i+1} - (u_{i-1} + u_i)u_{i-1}\Bigr) \qquad (i = 1,\dots,M), \tag{4.13}
$$

For equally spaced samples of a real $C^3$ function near an interior point, (4.13) factors into the centered difference quotient and the mean of the three samples. As $h\to0$, Taylor expansion gives $u_x+O(h^2)$ and $u+O(h^2)$, respectively, hence $uu_x+O(h^2)$ for the product. The power identity below holds under the original algebraic assumptions.

$g_i := u_i u_{i+1}(u_i + u_{i+1})$ satisfies $6h\,u_i C_i(u) = g_i - g_{i-1}$, so under **homogeneous Dirichlet boundaries** ($u_0 = u_{M+1} := 0 \implies g_0 = g_M = 0$) or **periodic boundaries** ($M \ge 3$, $u_0 := u_M, u_{M+1} := u_1 \implies g_M = g_0$), $\sum_{i=1}^M u_i C_i(u) = \frac{1}{6h}(g_M - g_0) \equiv 0$.

2. **All-Order Rational $L D L^{\mathsf{T}}$ Factorization of the Tridiagonal Matrix $L_M$.** For every $M \ge 1$, the $M \times M$ matrix $L_M$ with diagonal entries $2$, super- and sub-diagonal entries $-1$, and all other entries $0$ ($u_0 = u_{M+1} := 0$) satisfies over $\mathbb{F}$

$$
Q_{\mathrm{visc}}(u) \;:=\; u^{\mathsf{T}} L_M u \;=\; u_1^2 + \sum_{i=1}^{M-1}(u_{i+1}-u_i)^2 + u_M^2 \;=\; \sum_{i=1}^{M}\frac{i+1}{i}\Bigl(u_i - \frac{i}{i+1}u_{i+1}\Bigr)^2 \qquad (\det L_M = M+1), \tag{4.14}
$$

which is strictly positive definite over $\mathbb{Q} \subset \mathbb{R}$.

3. **Discrete energy balance for finite compositions and the 3D enstrophy identity.** On a periodic lattice with $M\ge3$ sites, let $u\in\mathbb Q^M$ and $E(u)=\sum_{i=1}^M u_i^2$. Start at $u^{(0)}$ with fixed $\mathcal E_0=E(u^{(0)})$. Set the cumulative dissipation $\mathcal D$ and net external work $\mathcal F$ initially to zero.

The three lines below define a cyclic shift, uniform damping, and forcing at the first site. Each forcing step may use any $f\in\mathbb Q$. Unlisted quantities stay unchanged. A full-site shift models one conservative transfer here. Equation (4.13) defines the convection term $C_i(u)$. Its product with $u_i$ gives the instantaneous power at that site.

$$
\begin{aligned}
u&\longmapsto (u_M,u_1,\ldots,u_{M-1})^{\mathsf T},\\
(u,\mathcal D)&\longmapsto \left(\tfrac12u,\mathcal D+\tfrac34 E(u)\right),\\
(u,\mathcal F)&\longmapsto \left(u+fe_1,\mathcal F+2u_1 f+f^2\right).
\end{aligned}
$$

Every finite prefix of these updates in any order satisfies $E(u)+\mathcal D-\mathcal F=\mathcal E_0$.

On $\mathbb{T}^3$, let $\mathbf{u}(\cdot, t)$ be a zero-mean smooth solution of **unforced 3D incompressible Navier--Stokes** $\partial_t \mathbf{u} + (\mathbf{u} \cdot \nabla)\mathbf{u} + \nabla p = \nu \Delta \mathbf{u}$ ($\nabla \cdot \mathbf{u} = 0$, $\nu > 0$), with $\omega = \nabla \times \mathbf{u}$ satisfying $\partial_t \omega + (\mathbf{u} \cdot \nabla)\omega = (\omega \cdot \nabla)\mathbf{u} + \nu \Delta \omega$.

Biot--Savart gives $\mathbf{u}=(-\Delta)^{-1}(\nabla\times\omega)$ and $S[\omega]=\operatorname{sym}\nabla(-\Delta)^{-1}(\nabla\times\omega)$. Pairing the unforced vorticity equation with $\omega$ and integrating over the torus gives

$$
\frac{1}{2}\frac{d}{dt}\|\omega\|_{L^2}^2 \;+\; \nu\|\nabla\omega\|_{L^2}^2 \;=\; \int_{\mathbb{T}^3}\omega\cdot S[\omega]\omega\,dx \;=:\; r_{\mathrm{vor}}. \tag{4.15}
$$

With smooth zero-mean forcing $\mathbf f$, the spatial mean of the velocity stays zero and the right side gains $\int_{\mathbb T^3}\omega\cdot(\nabla\times\mathbf f)\,dx$.

For planar incompressible flow, $r_{\mathrm{vor}}\equiv 0$.

4. **Threshold $m^*$ for Fixed Stretching-Ratio Envelopes and 3D Continuum Scope.** With the Regime II stiffness factors $H_{\mathrm{visc}}(m) = 4^m$ and $H_{\mathrm{str}}(m) = 2^m$ ($\eta(m) = 2^m$), for $\nu_0, \rho_0 \in \mathbb{Q}_{>0}$ and any $u \in \mathbb{Q}^M \setminus \{0\}$, $\mathcal{D}_{\mathrm{net}}^{(m)}(u) := (4^m \nu_0 - 2^m \rho_0) Q_{\mathrm{visc}}(u)$ satisfies

$$
\mathcal{D}_{\mathrm{net}}^{(m)}(u) \;\ge\; 0 \;\Longleftrightarrow\; 2^m \;\ge\; \frac{\rho_0}{\nu_0} \;\Longleftrightarrow\; m \;\ge\; m^* \;:=\; \max\Bigl(0,\ \bigl\lceil\log_2(\rho_0/\nu_0)\bigr\rceil\Bigr) \tag{4.16}
$$

Strict positivity of the envelope bound $\mathcal D_{\mathrm{net}}^{(m)}(u)$ is equivalent to $2^m>\rho_0/\nu_0$. If the actual local stretching term satisfies $R_{\mathrm{str}}^{(m)}(u)\le 2^m\rho_0 Q_{\mathrm{visc}}(u)$, then $m\ge m^*$ suffices to guarantee $4^m\nu_0 Q_{\mathrm{visc}}(u)-R_{\mathrm{str}}^{(m)}(u)\ge\mathcal D_{\mathrm{net}}^{(m)}(u)\ge0$.

**Proof.**

1. Summing $6h\,u_i C_i(u) = g_i - g_{i-1}$ over $i = 1, \dots, M$ gives $\frac{1}{6h}(g_M - g_0) = 0$ under both boundary conditions.

2. Inducting on $m = 1, \dots, M$ via $\frac{m+1}{m}u_m^2 - 2u_m u_{m+1} + 2u_{m+1}^2 = \frac{m+1}{m}(u_m - \frac{m}{m+1}u_{m+1})^2 + \frac{m+2}{m+1}u_{m+1}^2$ ($u_{M+1} = 0$) proves Eq. (4.14) and $\det L_M = \prod_{i=1}^M \frac{i+1}{i} = M + 1$. Over $\mathbb Q\subset\mathbb R$, a zero value forces each positive-weight square to vanish. The last gives $u_M=0$ since $u_{M+1}=0$. Back substitution gives $u=0$, proving positive definiteness.

3. A cyclic shift only permutes the sum in $E$. Damping reduces $E$ to one quarter of its previous value, adding the lost $3E(u)/4$ to $\mathcal D$. Forcing changes the energy by $(u_1+f)^2-u_1^2=2u_1f+f^2$, exactly the increment to $\mathcal F$. Each step preserves $E+\mathcal D-\mathcal F$, so induction from the initial state proves the balance at every prefix.

For example, start at $(2,0,0)^{\mathsf T}$. Shifting and then applying $f=1$ at the first site gives $(1,2,0)^{\mathsf T}$ with work $1$. Forcing and then shifting gives $(0,3,0)^{\mathsf T}$ with work $5$. After one damping step on each path, the balances are $5/4+15/4-1=4$ and $9/4+27/4-5=4$. Both paths conserve the balance, while the order of transport changes the work done.

On $\mathbb T^3$, the condition $\nabla\cdot\mathbf u=0$ gives $\nabla\times(\nabla\times\mathbf u)=-\Delta\mathbf u$. Inversion on zero-mean fields recovers the velocity. Pair the vorticity equation with $\omega$ in $L^2$. The convective integral $\tfrac12\int_{\mathbb T^3}\mathbf u\cdot\nabla|\omega|^2\,dx$ vanishes by incompressibility and periodicity.

Integration by parts in the diffusion term gives $-\nu\|\nabla\omega\|_{L^2}^2$. The skew part of the gradient contributes zero to the quadratic form, leaving only $S[\omega]$ in the stretching term and proving Eq. (4.15). In planar flow the vorticity points out of the plane, and velocity has zero derivative in that direction, so the stretching term vanishes.

4. Since $2^m Q_{\mathrm{visc}}(u) > 0$ for $u \neq 0$, dividing $(4^m \nu_0 - 2^m \rho_0) Q_{\mathrm{visc}}(u)$ by $2^m Q_{\mathrm{visc}}(u)$ yields Eq. (4.16), and $R_{\mathrm{str}}^{(m)}(u) \le 2^m \rho_0 Q_{\mathrm{visc}}(u)$ gives the lower bound. $\square$

**Remark.** Equation (4.16) assumes a prescribed bounded local envelope ratio $\rho_0/\nu_0$. In the continuous 3D Navier--Stokes equations, the strain $S[\omega]$ evolves with the unknown vorticity. Global regularity for general smooth initial data remains open.

Chapter 4 of [Examples Volume 2](../04_Worked_Mathematical_Examples_Track_Y-HEC_3_Volumes_EN/02_Y-HEC_Math_Examples_Vol2_Analytic_Remainders_Two_Beat_Folding_and_Rational_Square_Completion.md#het-app02-entry) works out rational completions of squares for discrete viscosity and multiscale dissipation.

- **Four-Site Check ($u = (3, -1, 4, 2)^{\mathsf{T}},\, u_0 = u_5 = 0,\, \nu_0 = 1,\, \rho_0 = 3$)**: Convective numerators $(-6) + (-6) + 60 + (-48) = 0$; $Q_{\mathrm{visc}}(u) = \frac{49}{2} + \frac{121}{6} + \frac{25}{3} + 5 = 58$; $\mathcal{D}_{\mathrm{net}}^{(m)}(u) = -116 < 0$ at $m = 0, 1$ and $+232 > 0$ at $m^* = 2$.

**Counterexample 1.4 (Omitting Time-Integrated 3D Vortex Stretching).** Set $R=\int_{t_0}^{t_1}r_{\mathrm{vor}}(t)\,dt$. Integrate Eq. (4.15) in time. With endpoint enstrophies $E_0,E_1$ and viscous dissipation $D_1$ over this interval, we obtain $E_1+D_1=E_0+R$.

Fix $E_0=100$ and $D_1=20$ in the integrated balance. The planar condition $R=0$ gives $E_1=80$. For an algebraic comparison, substitute $R=1$ in the identity with the same two inputs. Then $E_1=81$ and the total is $101$. The zero-source formula misses $1$.

---

### 5.4 Track D (Three Preservation Regimes and Three Reduction Drifts: Theorem 1.5)

Theorem 1.5 combines Section 4.4 with the sieve in Section 5.1 and the dissipation estimates in Section 5.3. It compares three regimes in which reduction preserves the target with three formulas for the errors that arise when Rules III or IV are violated. The second formula illustrates the role of cancellation in the classical energy method of Leray. Summing the convective flux differences first preserves this cancellation.

In sieve methods the primes used for exclusion determine the surviving set [11]. To measure the first error, we change the sieve base only in the square-root window. We can then list the extra integers and compute their effect on the final count.

- **Drift I (Mismatched subwindow sieve threshold, Backward Diagnostic Step 3).** In Eq. (4.8) at $X = 100$ ($\pi(100) = 25$), matching $p^* = 3$ on $\sqrt{100} = 10$ ($A(10; 3) = \{5, 7\}$, count $2$) gives $25$, whereas substituting the odd-only count $\mathcal{N}_1(10; 2) = 4$ ($A(10; 2) = \{3, 5, 7, 9\}$) gives an incorrect result that is still an integer, $24 \neq 25$.

- **Drift II (Sitewise absolute values before convective telescoping, Backward Diagnostic Step 2).** For $\lambda u_{\ast}$ with $u_{\ast}=(3,-1,4,2)^{\mathsf T}$ and $u_0=u_5=0$ ($\nu=1,6h=1$), **true net dissipation remains $+58\lambda^2 > 0$** for all $\lambda > 0$, whereas the **coarse sitewise absolute-value lower bound** subtracts $120\lambda^3$ and flips negative to $58 - 120 = -62 < 0$ at $\lambda = 1$.

- **Drift III (Additive periodic constraints omitting coprime multiplicativity, number-theoretic realization of Example I).** Consider the first six coordinates of mod-$5$ sequences around the even quadratic character $c^{(0)} = (1, -1, -1, 1, 0, 1)^{\mathsf{T}}$.

Compare the four-row additive zero-mean periodic map $q_{\mathrm{add}}^{\mathrm{norm}}$ with the **local coprime multiplicativity probe at $6 = 2 \times 3$**, $q_{\mathrm{mult}}(c) := (c_1 - 1,\, c_6 - c_2 c_3)^{\mathsf{T}}$ (target value $0$). Here the four constraints are $c_1=1$, $c_1+c_2+c_3+c_4=0$, $c_5=0$ and $c_6=c_1$. Their derivatives give the four additive rows.

The **real zero-mean perturbation family** $c_{\mathrm{real}}(\delta) = (1, -1 + \delta, -1 - \delta, 1, 0, 1)^{\mathsf{T}}$ satisfies $q_{\mathrm{add}}^{\mathrm{norm}}(c_{\mathrm{real}}(\delta)) = 0$, yet for every $\delta \neq 0$ it has multiplicative defect $c_6 - c_2 c_3 = \delta^2 \neq 0$ at $6 = 2 \times 3$ (note $c_2 \neq c_3$ when $\delta \neq 0$, so $c_{\mathrm{real}}(\delta)$ is zero-mean $5$-periodic without mod-$5$ even symmetry).

Adjoining the linearized multiplicative tangent row $b_{\mathrm{mult}} = (0, 1, 1, 0, 0, 1)$ at $c^{(0)}$ forms $H_{\mathrm{mult\_full}}$ and achieves $\nu = 0$ relative to the **first-order linearized tangent target** $B_{\mathrm{mult\_lock}}$.

Here row $1$ of $B_{\mathrm{mult\_lock}}$ is $b_{\mathrm{mult}}$, and row $2$ is $(1, -1, -1, 1, 1, -1) = h_1 + h_2 + h_3 + h_4 - 2 b_{\mathrm{mult}}$ (coupling all four additive-periodicity rows with $-2 b_{\mathrm{mult}}$ so all five rows of $H_{\mathrm{mult\_full}}$ are minimally required).

Along $\ker H_{\mathrm{mult\_full}} = \operatorname{span}\{(0, 1, -1, 0, 0, 0)^{\mathsf{T}}\}$, the probe $q_{\mathrm{mult}}(c_{\mathrm{real}}(\delta))$ carries the second-order residual $\delta^2$.

Moreover, at modulus $9$ and $10 = 2 \times 5$, the strictly even real zero-mean $9$-periodic family $c^{(9)}(a)$ has multiplicative defect $(a + \frac{1}{2})^2 + \frac{3}{4} \ge \frac{3}{4} > 0$ for all $a \in \mathbb{R}$ while its Dirichlet series $L(s, c) := \sum_{n=1}^\infty c_n n^{-s}$ ($s\in\mathbb C,\ \operatorname{Re}(s)>1$) vanishes at $s = 2$ for a unique $a_* \in \mathbb{R}$.

Independently, in $u = 16^{-s}$, $F_{\mathrm{even}}(u) = (1 - 8u)(1 - 2u)$ satisfies the same **even (+1-sign) self-reciprocal functional equation** as $F_{\mathrm{crit}}(u) = (1 - 4u)^2$ while vanishing at $s = 3/4 \neq 1/2$.

<a id="het-vol01-thm15"></a>
### Theorem 1.5 (Three Conservation Domains vs. Reduction Drifts from Subwindow Base Mismatch, Sitewise Absolute-Value Bounds, and Purely Additive Periodic Readouts)

The following six laws hold under the conventions for spaces and scalar fields in Definition 1.1.

1. **Part I: Three Conservation Domains.**

- **Domain I: Equal-Scaling Constant Horizon-Efficiency Ratio.** Work over the reals, including rational parameters. If $H_A(m)=s_m^d a_0$ and $H_B(m)=s_m^d b_0$ with $s_m>0$, $b_0>0$ and $Q_0(u)>0$, then $\eta_{A/B}(m)=a_0/b_0$ and $\operatorname{sgn}(s_m^d(a_0-b_0)Q_0(u))=\operatorname{sgn}(a_0-b_0)$ for every $m$.

- **Domain II: Slow-Fast One-Way Block-Triangular Decoupling and Multi-Step Projection Factorization.** In Eq. (4.11), $\Delta_2(U_a, U_b) = 0 \iff \operatorname{im}(\Pi_{\ker} U_b j) \subseteq \ker(q U_a \iota)$.

Across all finite words in an operator family $\{U_a\}$, $q U_{a_r} \cdots U_{a_1} j = (q U_{a_r} j) \cdots (q U_{a_1} j)$ holds **if and only if** every hidden-excursion return product vanishes, $q U_a Q U_{i_s} Q \cdots Q U_{i_1} Q U_b j = 0$ for all $s \ge 0$ and all indices; in particular, uniform $\forall a,\, q U_a \iota = 0$ or uniform $\forall a,\, Q U_a j = 0$ is **sufficient**.

- **Domain III: Leading-Order Asymptotic Quotient as $X \to \infty$.** For every real $X \ge 4$, the prime-power tail $R_{\ge 2}(X) := \sum_{r=2}^{\lfloor \log_2 X \rfloor} \frac{1}{r}\pi(X^{1/r})$ satisfies

$$
0 \;\le\; R_{\ge 2}(X) \;\le\; \frac{\lfloor\log_2 X\rfloor - 1}{2}\sqrt{X} \;<\; \frac{1}{2}\sqrt{X}\log_2 X, \qquad \lim_{X\to\infty}\frac{R_{\ge 2}(X)}{X/\ln X} \;=\; 0 \tag{5.1}
$$

*(by Chebyshev's classical two-sided estimate $\pi(t) \asymp t / \ln t$, the leading $r = 2$ term $\frac{1}{2}\pi(\sqrt{X}) \asymp \frac{\sqrt{X}}{\ln X} = o(X / \ln X)$ vanishes relative to $X / \ln X$ as $X \to \infty$, yet remains nonzero at every finite scale $X \ge 4$ and at the secondary scale $\Theta(\sqrt{X} / \ln X)$)*.

2. **Part II: Three Reduction-Drift Formulas.**

- **Drift I: Staircase Bias from Uncompensated Subwindow Sieve-Threshold Mismatch.** On $X \in [3, 125)$ in Theorem 1.2 ($p^* = 3$), replace threshold three by two only in the square-root subwindow of (4.8). The resulting count $\widetilde{\pi}_{\mathrm{slide}}(X) := 2 + \bigl(\mathcal{N}_1(X; 3) - \frac{1}{2}\mathcal{N}_2(X; 3)\bigr) - \frac{1}{2}\mathcal{N}_1(\lfloor \sqrt{X} \rfloor; 2)$ has bias

$$
\Delta_{\mathrm{slide}}(X) \;:=\; \widetilde{\pi}_{\mathrm{slide}}(X) - \pi(X) \;=\; -\frac{1}{2}\left\lfloor\frac{\lfloor\sqrt{X}\rfloor + 3}{6}\right\rfloor \;=\;
\begin{cases}
  0, & 3 \le X < 9, \\
  -\frac{1}{2}, & 9 \le X < 81, \\
  -1, & 81 \le X < 125,
\end{cases} \tag{5.2}
$$

yielding the incorrect integer $\widetilde{\pi}_{\mathrm{slide}}(100) = 24 \neq 25 = \pi(100)$ at $X = 100$.

- **Drift II: Negative Cubic Lower Bound from Premature Sitewise Absolute Values.** Consider the zero-boundary lattice of Theorem 1.4 ($h > 0, \nu > 0$).

Setting $\widetilde{P} _ {\mathrm{abs}}(u) := \frac{1}{6h}\sum_{i=1}^M |g_i - g_{i-1}|$ yields the coarse lower bound $\widetilde{\mathcal{D}} _ {\mathrm{abs}}(\lambda u_{\ast}) := \nu \lambda^2 Q_{\mathrm{visc}}(u_{\ast}) - \lambda^3 \widetilde{P} _ {\mathrm{abs}}(u_{\ast})$.

For any $u_{\ast}$ with $\widetilde{P} _ {\mathrm{abs}}(u_{\ast}) > 0$, true net dissipation equals $\nu \lambda^2 Q_{\mathrm{visc}}(u_{\ast}) > 0$ for all $\lambda > 0$, yet the coarse lower bound $\widetilde{\mathcal{D}} _ {\mathrm{abs}}(\lambda u_{\ast})$ becomes negative for all $\lambda > \frac{\nu Q_{\mathrm{visc}}(u_{\ast})}{\widetilde{P} _ {\mathrm{abs}}(u_{\ast})}$ and diverges as $-\lambda^3 \to -\infty$.

At $\lambda=\nu=6h=1$ and $u_{\ast}=(3,-1,4,2)^{\mathsf T}$, zero boundaries give dissipation $58$ and bound $58-120=-62$. For periodic boundaries put $u_5=u_1$. Then $\sum_{i=1}^4(u_{i+1}-u_i)^2=16+25+4+1=46$ and $g_0=g_4=30$. The absolute sum is $36+6+60+18=120$, giving $46-120=-74$.

- **Drift III: Additive Periodic Readouts vs. Local Coprime Multiplicativity and Self-Reciprocal Polynomials.**

(1) **Mod-$5$ six-coordinate slice and first-order tangent completion.** On $\mathbb{F}^6$, test mod-$5$ periodicity by $c_6=c_1$. Compare $q_{\mathrm{add}}^{\mathrm{norm}}(c) := (c_1 - 1,\, c_1 + c_2 + c_3 + c_4,\, c_5,\, c_6 - c_1)^{\mathsf{T}}$ with the local coprime multiplicativity probe at $6 = 2 \times 3$, $q_{\mathrm{mult}}(c) := (c_1 - 1,\, c_6 - c_2 c_3)^{\mathsf{T}}$.

The character $c^{(0)} = (1, -1, -1, 1, 0, 1)^{\mathsf{T}}$, the odd family $c(1, \kappa) = (1, \kappa, -\kappa, -1, 0, 1)^{\mathsf{T}}$, and the real zero-mean perturbation family $c_{\mathrm{real}}(\delta) = (1, -1 + \delta, -1 - \delta, 1, 0, 1)^{\mathsf{T}}$ all lie in $(q_{\mathrm{add}}^{\mathrm{norm}})^{-1}(0)$.

By contrast, $q_{\mathrm{mult}}$ evaluates on them to $(0, 0)^{\mathsf{T}}$, $(0, 1 + \kappa^2)^{\mathsf{T}}$, and $(0, \delta^2)^{\mathsf{T}}$ ($\neq (0, 0)^{\mathsf{T}}$ for $\delta \neq 0$), so $\delta=1$ proves $\mathcal{E}(q_{\mathrm{add}}^{\mathrm{norm}}) \not\subseteq \mathcal{E}(q_{\mathrm{mult}})$.

At $c^{(0)}$, the $4 \times 6$ Jacobian $H_{\mathrm{add}} = D q_{\mathrm{add}}^{\mathrm{norm}}\rvert_{c^{(0)}}$ and the $5 \times 6$ augmented matrix $H_{\mathrm{mult\_full}}$ adjoining $b_{\mathrm{mult}} = (0, 1, 1, 0, 0, 1)$ are

$$
H_{\mathrm{add}} = \begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 0 \\
1 & 1 & 1 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 & 1 & 0 \\
-1 & 0 & 0 & 0 & 0 & 1
\end{pmatrix}, \qquad
H_{\mathrm{mult\_full}} = \begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 0 \\
1 & 1 & 1 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 & 1 & 0 \\
-1 & 0 & 0 & 0 & 0 & 1 \\
0 & 1 & 1 & 0 & 0 & 1
\end{pmatrix}. \tag{5.3}
$$

Here $w_{\mathrm{ker}} = (0, 1, 0, -1, 0, 0)^{\mathsf{T}} \in \ker H_{\mathrm{add}}$ satisfies $b_{\mathrm{mult}} w_{\mathrm{ker}} = 1 \neq 0$ ($\nu(H_{\mathrm{add}}, b_{\mathrm{mult}}) = 1$).

Adjoining $b_{\mathrm{mult}}$ achieves $B_{\mathrm{mult\_lock}} = \bigl(\begin{smallmatrix} 0 & 1 & 1 & 0 & 0 & 1 \\ 1 & -1 & -1 & 1 & 1 & -1 \end{smallmatrix}\bigr) = F_{\mathrm{lock}} H_{\mathrm{mult\_full}}$ ($\nu = 0$) via $F_{\mathrm{lock}} = \bigl(\begin{smallmatrix} 0 & 0 & 0 & 0 & 1 \\ 1 & 1 & 1 & 1 & -2 \end{smallmatrix}\bigr)$.

Along $\ker H_{\mathrm{mult\_full}} = \operatorname{span}\{(0, 1, -1, 0, 0, 0)^{\mathsf{T}}\}$, the nonlinear probe $q_{\mathrm{mult}}(c_{\mathrm{real}}(\delta))$ equals $(0, \delta^2)^{\mathsf{T}}$.

The five dual columns $v^{(1)} = (1, -1, 0, 0, 0, 1)^{\mathsf{T}}$, $v^{(2)} = e_4$, $v^{(3)} = e_5$, $v^{(4)} = (0, -1, 0, 1, 0, 1)^{\mathsf{T}}$, and $v^{(5)} = w_{\mathrm{ker}}$ satisfy $H_{\mathrm{mult\_full}} V_{\mathrm{dual}} = I_5$ and $B_{\mathrm{mult\_lock}} v^{(i)} \neq 0$ ($i = 1, \dots, 5$), proving $\nu = 1$ upon deleting any row for the selected two-row target.

Let $V_{\mathrm{dual}}$ have these five columns and write $H=H_{\mathrm{mult\_full}}$, $B=B_{\mathrm{mult\_lock}}$. Since $HV_{\mathrm{dual}}=I_5$, any factorization $B=FH$ forces $F=BV_{\mathrm{dual}}$. Thus the reconstruction matrix is unique.

For $Dq_{\mathrm{mult}}|_{c^{(0)}}$ alone, the two rows are $e_1^{\mathsf T}$ and $b_{\mathrm{mult}}$. Observation rows one and five already suffice for that target.

(2) **Mod-$9$ strictly even real zero-mean periodic defect at $10 = 2 \times 5$ and real zero at $s = 2$.** For $q = 9$ and any $a \in \mathbb{R}$, define the $9$-periodic even zero-mean sequence $c^{(9)}(a)$ by $c_1 = c_8 = 1$, $c_2 = c_7 = a$, $c_4 = c_5 = -1 - a$, $c_3 = c_6 = c_9 = 0$, and $c_{10} = c_1 = 1$. Its multiplicative defect at $10 = 2 \times 5$ is uniformly positive.

$$
c_{10}^{(9)}(a) - c_2^{(9)}(a) c_5^{(9)}(a) \;=\; 1 - a(-1 - a) \;=\; a^2 + a + 1 \;=\; \Bigl(a + \frac{1}{2}\Bigr)^2 + \frac{3}{4} \;\ge\; \frac{3}{4} \;>\; 0 \qquad (\forall a \in \mathbb{R}); \tag{5.4}
$$

For its Dirichlet series $L(s, c^{(9)}(a)) := \sum_{n=1}^\infty c_n^{(9)}(a) n^{-s}$, take $s\in\mathbb C$ with $\operatorname{Re}s>1$. For each fixed real $a$, periodicity bounds the coefficients, so a constant multiple of $\sum_{n\ge1} n^{-\operatorname{Re}s}$ bounds the absolute sum.

At $s=2$ let $A, B, C$ sum $n^{-2}$ over residue pairs $\{1, 8\}, \{2, 7\}, \{4, 5\} \bmod 9$. Strict convexity of $x^{-2}$ gives $B - C = \sum_{k \ge 0}\bigl[((9k + 2)^{-2} - (9k + 4)^{-2}) - ((9k + 5)^{-2} - (9k + 7)^{-2})\bigr] > 0$, so $a_* := -(A - C) / (B - C) \in \mathbb{R}$ gives $L(2, c^{(9)}(a_*)) = A + a_* B - (1 + a_*)C = 0$.

(3) **Off-critical real zero in even self-reciprocal polynomials.** Put $u=16^{-s}$, $F_{\mathrm{crit}}(u)=(1-4u)^2$ and $F_{\mathrm{even}}(u)=(1-8u)(1-2u)$. Both satisfy $16u^2 F((16u)^{-1})=F(u)$, corresponding to $s\mapsto1-s$ with reference line $\operatorname{Re}s=1/2$. At $s=3/4$, $u=1/8$ gives $F_{\mathrm{even}}(1/8)=0$ and $F_{\mathrm{crit}}(1/8)=1/4$. The latter vanishes at $s=1/2$.

**Proof.**

1. **Domains I and II.** The positive factor $s_m^d Q_0(u)$ preserves the sign. Equation (4.11) writes $\Delta_2$ as a composition, which vanishes precisely when the image of the first map lies in the kernel of the second. For arbitrary words, Section 4.4 proved that after each $I_X$ is expanded as $P+Q$, a shortest nonzero excursion necessarily breaks factorization. Conversely, if every excursion vanishes, only the product of slow blocks remains.

**Domain III.** Since $\pi(t) < t$ for $t \ge 2$, each of the $\lfloor \log_2 X \rfloor - 1$ summands satisfies $\frac{1}{r}\pi(X^{1/r}) < \frac{1}{2}\sqrt{X}$; setting $w = \frac{1}{2}\ln X > 0$ and using $e^w > \frac{w^3}{6}$ yields $\frac{R_{\ge 2}(X)}{X / \ln X} < \frac{24}{\ln 2 \cdot \ln X} \to 0$.

2. **Drift I.** Because $A(\lfloor \sqrt{X} \rfloor; 2) \setminus A(\lfloor \sqrt{X} \rfloor; 3) = \{6j + 3 : j \in \mathbb{N}_0,\ 6j + 3 \le \lfloor \sqrt{X} \rfloor\}$ has cardinality $\lfloor (\lfloor \sqrt{X} \rfloor + 3) / 6 \rfloor$, multiplying by $-\frac{1}{2}$ proves Eq. (5.2).

**Drift II.** For $\lambda>0$, the viscous form scales by $\lambda^2$ and the absolute flux sum by $\lambda^3$. Factoring out $\lambda^2$ gives $\lambda^2(\nu Q_{\mathrm{visc}}(u_{\ast})-\lambda\widetilde P_{\mathrm{abs}}(u_{\ast}))$. For $\widetilde P_{\mathrm{abs}}(u_{\ast})>0$ this is negative when $\lambda>\nu Q_{\mathrm{visc}}(u_{\ast})/\widetilde P_{\mathrm{abs}}(u_{\ast})$.

**Drift III.** Substitution into $c_6-c_2c_3$ gives $0,1+\kappa^2,\delta^2$. Applying the five rows in Eq. (5.3) to the dual columns gives the identity. Taking the two combinations in $F_{\mathrm{lock}}$ gives $b_{\mathrm{mult}}$ and $(1,-1,-1,1,1,-1)$. After row $i$ is deleted, dual column $i$ lies in the kernel of the four remaining rows and has nonzero target. One deletion loses at most one dimension, so the deficit is exactly $1$.

Completing the square gives Eq. (5.4). Since $g(x)=x^{-2}$ satisfies $g''(x)=6x^{-4}>0$ for $x>0$, the earlier of two equal-length intervals in each period has the larger drop. Thus $B-C>0$ and the linear equation in $a$ has a unique real solution. Finally both polynomials have the form $1-du+16u^2$. The reciprocal transformation gives $16u^2-du+1$. Substituting $u=1/8$ gives the two stated values. $\square$

**Remark.** These examples show what each condition alone constrains. Additive periodicity allows nonmultiplicative coefficients. Functional-equation symmetry allows an off-axis real zero. The generalized Riemann hypothesis for primitive Dirichlet characters concerns the full arithmetic structure of those characters.

Chapter 1 of [Examples Volume 2](../04_Worked_Mathematical_Examples_Track_Y-HEC_3_Volumes_EN/02_Y-HEC_Math_Examples_Vol2_Analytic_Remainders_Two_Beat_Folding_and_Rational_Square_Completion.md#het-app02-entry) computes a real orthogonal decomposition modulo $5$ and tests how linear combinations affect multiplicativity.

---

<a id="het-vol01-sec6"></a>
## Section 6. Guide to the Results and the Five Volumes of Stage 1

### Checking Intermediate States

Choose a question in the first column, repeat the calculation on the right, and use the middle column to identify the terms to keep.

| Question and link | Identity or condition to check | Worked check |
|---|---|---|
| [Does the observation determine the target?](#het-vol01-prop11) | Require $\mathcal E(q)\subseteq\mathcal E(f)$ for sets or $\nu(H,B)=0$ for linear maps. Lifting through a tower also requires nonempty full-fiber intersection. | The compatible solutions $2^m-1$ of $2n+1=n$ modulo $2^m$ have no lift in $\mathbb N_0$. |
| [How does a shift change a weight?](#het-vol01-thm11) | $[\Delta,M]=E$ and $[\Delta^2,M]=2\Delta E$. Retain the commutator to get the antidifferences in Eq. (4.2). | For $k=2$, $u_2=5$, $u_3=9$, the difference is $17$. Omitting the correction gives $13$ in Counterexample 1.1. |
| [When does the fast channel matter?](#het-vol01-thm13) | $[E^n,M^2]=(2nM+n^2I)E^n$. Check $\Delta_2=qU_aQU_bj$ for two beats and all excursions in Section 4.4 for longer words. | In Counterexample 1.5, $(48,0)$ and $(8,21)$ differ by $(40,-21)$. |
| [Is transfer conservative?](#het-vol01-thm13) | Check $c_t+r_t=c_0+r_0$ and $b_{\mathrm{rem},t}+b_{\mathrm{paid},t}=\kappa$ at every prefix. | The missing first debit of $5/4$ in Counterexample 1.3 gives a total of $85/4$ while the step counts still sum to $4$. |
| [Sieves and coordinates](#het-vol01-thm12) | Remove $\delta_1$, require $X<q^{m+1}$, and keep the sieve threshold fixed. Test good reduction on a minimal model. | At $175$, Counterexample 1.2 gives $39$ against the true $40$. Scaling in Section 5.2 changes the valuation from $0$ to $12$. |
| [Energy balance and dissipation](#het-vol01-thm14) | Keep the equatorial measure in Eq. (4.12a). Sum flux differences in Eq. (4.13) before completing squares in Eq. (4.14). | Four sites give zero net transport power and dissipation $58$. Counterexample 1.4 loses an integrated source of $1$. |
| [Three reduction errors](#het-vol01-thm15) | Check the common sieve threshold in the parent and square-root windows, the order of absolute-value estimates, and the order of linearization. | A shifted base gives $24$ in place of $25$. Sitewise absolute values lower the bound from $58$ to $-62$. A residual $\delta^2$ survives in the first-order kernel modulo $5$. |

### Reading Paths through the Five Volumes of v3.0

The [two core volumes](../README.md#stage1-stem-track) give the joint introduction and the four rules. The [three volumes of worked mathematical examples](../README.md#stage1-math-track) follow computations from inputs to verifiable outputs. The table connects each volume to a question from this one.

| Volume | Direct link | Question to pursue |
|---|---|---|
| Core 00 | [General Preface and Joint Introduction](00_Y-HEC_Preface_Zero_Order_Self_Loop_Modes_and_Static_Horizon_Blindness.md#het-vol00-joint-intro) | How can a closed system preserve its total when constant and diagonal terms are separated? |
| Core 01 | [Four rules and intermediate states](#het-vol01-entry) | When may we truncate, change the order of operations, or retain only slow variables? |
| Examples 01 | [Algebra, Formal Series, and Discrete Number Theory](../04_Worked_Mathematical_Examples_Track_Y-HEC_3_Volumes_EN/01_Y-HEC_Math_Examples_Vol1_Algebra_Formal_Series_and_Discrete_Number_Theory.md#het-app01-entry) | How does Proposition 1.1 apply to finite-window inversion, sieves, cubic scaling, and parity recurrences? |
| Examples 02 | [Analytic Remainders, Two-Beat Folding, and Rational Square Completion](../04_Worked_Mathematical_Examples_Track_Y-HEC_3_Volumes_EN/02_Y-HEC_Math_Examples_Vol2_Analytic_Remainders_Two_Beat_Folding_and_Rational_Square_Completion.md#het-app02-entry) | When do two limits fail to commute? How does the feedback of Theorem 1.3 enter the restoring term of an inverted pendulum? |
| Examples 03 | [Spectral Graphs, Quotient Kernels, and Discrete States](../04_Worked_Mathematical_Examples_Track_Y-HEC_3_Volumes_EN/03_Y-HEC_Math_Examples_Vol3_Spectral_Graph_Quotients_Ramsey_Completion_and_State_Kernel_Locks.md#het-app03-entry) | How can cospectral graphs be distinguished? What can sampling, state summaries, and block reductions lose? |

<a id="het-vol01-references"></a>

## Section 7. References

[1] W. M. Wonham (1985), *Linear Multivariable Control: A Geometric Approach*, 3rd ed., Springer, New York.

[2] Y. Zhang, T. Fernando, and M. Darouach (2025), "Functional Observability, Structural Functional Observability, and Optimal Sensor Placement," *IEEE Transactions on Automatic Control* 70(3), 1592--1607.

[3] R. L. Graham, D. E. Knuth, and O. Patashnik (1994), *Concrete Mathematics: A Foundation for Computer Science*, 2nd ed., Addison-Wesley, Reading, MA.

[4] H. Mori (1965), "Transport, collective motion, and Brownian motion," *Progress of Theoretical Physics* 33(3), 423--455.

[5] R. Zwanzig (1961), "Memory effects in irreversible thermodynamics," *Physical Review* 124(4), 983--992.

[6] A. J. Chorin, O. H. Hald, and R. Kupferman (2000), "Optimal prediction and the Mori-Zwanzig representation of irreversible processes," *Proceedings of the National Academy of Sciences* 97(7), 2968--2973.

[7] G. H. Golub and C. F. Van Loan (2013), *Matrix Computations*, 4th ed., Johns Hopkins University Press, Baltimore.

[8] E. Hairer, C. Lubich, and G. Wanner (2006), *Geometric Numerical Integration: Structure-Preserving Algorithms for Ordinary Differential Equations*, 2nd ed., Springer, Berlin.

[9] E. D. Cashwell and C. J. Everett (1959), "The ring of number-theoretic functions," *Pacific Journal of Mathematics* 9(4), 975--985.

[10] T. M. Apostol (1976), *Introduction to Analytic Number Theory*, Undergraduate Texts in Mathematics, Springer, New York.

[11] H. Halberstam and H.-E. Richert (1974), *Sieve Methods*, London Mathematical Society Monographs 4, Academic Press, London.

[12] J. H. Silverman (2009), *The Arithmetic of Elliptic Curves*, 2nd ed., Graduate Texts in Mathematics 106, Springer, New York.

[13] The LMFDB Collaboration (2026), *The L-Functions and Modular Forms Database*, Elliptic Curve 11.a3 over Q, database record.

[14] L. C. Evans (2010), *Partial Differential Equations*, 2nd ed., Graduate Studies in Mathematics 19, American Mathematical Society.

[15] R. J. LeVeque (2002), *Finite Volume Methods for Hyperbolic Problems*, Cambridge University Press.

[16] P. D. Lax (1973), *Hyperbolic Systems of Conservation Laws and the Mathematical Theory of Shock Waves*, CBMS-NSF Regional Conference Series in Applied Mathematics 11, SIAM, Philadelphia.

[Return to the Stage 1 guide](../README.md#stage1-entry)
