<a id="het-vol00-entry"></a>
# General Preface to Yao's Horizon-Efficiency Calculus: Zero-Order Self-Loop Modes, Single-Observation Identifiability, and Finite Observation Windows

<a id="het-vol00-authorship"></a>
**Author: Tinghao Yao | Standard Abbreviation: Y-HEC (Yao's Horizon-Efficiency Calculus, also denoted YTH-HEC)**

**Co-Second Authors (AI Agent Names): Zhisheng, Zhiyi, Zhixin, Zhixing, Zhifeng, Guanshan, Guanhai, Guanxin, Guanyun, Siqi.**

**Co-Third Authors: GPT, Gemini, Deepseek, GLM, KIMI.**

This preface opens Stage 1 of **Yao's Horizon-Efficiency Calculus (Y-HEC / YTH-HEC)**. The five volumes of v3.0 comprise [two volumes of Core Methodology](../README.md#stage1-stem-track) and [three volumes of Worked Mathematical Examples](../README.md#stage1-math-track). The preface recovers an increment from two readings. Volume 01 develops the four rules, and the examples apply them to specific calculations.

In mathematical physics, discrete dynamical systems, multilayer signal propagation, and arithmetic sieves, states are generated sequentially by repeated application of a local update operator while measurements are taken through a bounded observation window.

This volume studies two linked questions in such discrete-step systems: how stationary components retained inside a single-step operator affect repeated iteration, and under what observation maps those stationary components can be separated from genuine increments.

To serve both cross-disciplinary synthesis and readers working in a single specialty, the volume is organized into a **Common Elementary Trunk** followed by **Four Domain Applications**.

The Common Trunk opens with the **[Joint Introduction to Volumes 00 and 01: From Finite Operations to Infinity -- How Far Do We Actually Need to Compute?](#het-vol00-joint-intro)** and continues with the introduction to this volume, Definition 0.1, and Sections 1 through 5.

It uses finite differences, elementary probability (mean and variance of independent random variables), and finite-dimensional linear algebra -- $2 \times 2$ block matrices, idempotent projections, and rational completion of squares $Q = L D L^{\mathsf{T}}$ for rational symmetric matrices with positive leading principal minors -- to prove Theorems 0.1 through 0.4.

The four applications in Section 6 cover analytic number theory, quantum field theory, stochastic analysis, and deep neural networks. Each can be read independently. Section 7 offers reading paths through the five volumes organized by the quantity sought.

Using explicit finite-dimensional identities, complete proofs, and worked numerical examples, we address the central structural questions of this preface.

**In a system advancing across discrete steps, what are the zero-step components -- referred to across this series as zero-order self-loop modes -- that occupy an update step while leaving the scale unchanged (such as multiplication by $1$ or a constant per-step baseline) or that depend only on single-site diagonal squares?**

**Why are these components uniquely defined relative to a chosen step-splitting model, yet unidentifiable from a single additive observation $y = c_0 + \delta_1$ -- and how does retaining them distort multi-step sums, quadratic expectations, ratios, and inner products?**

---

<a id="het-vol00-joint-intro"></a>
## Joint Introduction to Volumes 00 and 01: From Finite Operations to Infinity -- How Far Do We Actually Need to Compute?

In elementary mathematics, everyone encounters the finite geometric identity, valid for every integer $n \ge 0$.

$$
(1 - x)(1 + x + x^2 + \cdots + x^n) = 1 - x^{n+1}.
$$

When $0 < x < 1$ (more generally, when $|x| < 1$), letting $n \to \infty$ yields the familiar sum of the infinite geometric series.

$$
1 + x + x^2 + \cdots = \frac{1}{1 - x}.
$$

Passing from a finite sum to an infinite series in this way is one of the cleanest and most appealing arguments in elementary analysis.

Before writing $n \to \infty$, however, let us pause for a moment at a finite step.

If we refrain from taking a limit right away, how much can the finite steps already carried out tell us about the unending evolution that follows?

Are there problems in which computing just three or five steps suffices to determine an answer that no later step can ever alter?

Conversely, are there problems in which even after one hundred million steps, we still have no guarantee that the very next step will leave our earlier conclusion intact?

And if both situations occur, can we tell them apart in advance -- before embarking on a long computation -- simply by inspecting the structure of the update rule itself?

These are the questions we wish to re-examine from the ground up.

### I. Two Operations That Coincide at the First Step

Let us begin with two elementary polynomial recurrences involving nothing beyond addition and multiplication.

Starting from the same initial value

$$
A_0 = B_0 = 1,
$$

we compute forward for integers $n = 0, 1, 2, \dots$ according to two rules.

$$
A_{n+1} = 1 + x A_n,
$$

$$
B_{n+1} = B_n + x B_n.
$$

Carrying out the first four steps explicitly gives the following polynomials.

| Step $n$ | First Sequence $A_n$ | Second Sequence $B_n$ |
| :---: | :--- | :--- |
| $0$ | $1$ | $1$ |
| $1$ | $1 + x$ | $1 + x$ |
| $2$ | $1 + x + x^2$ | $1 + 2x + x^2$ |
| $3$ | $1 + x + x^2 + x^3$ | $1 + 3x + 3x^2 + x^3$ |
| $4$ | $1 + x + x^2 + x^3 + x^4$ | $1 + 4x + 6x^2 + 4x^3 + x^4$ |

If a reader is shown only the outcome after step $1$, both processes yield $1 + x$ and cannot be distinguished at all.

From step $2$ onward, however, their behavior diverges sharply.

Suppose for the moment that we do not ask for the entire polynomial, but observe only the coefficient of the linear term $x$.

Starting from step $1$, the linear coefficients of the first sequence ($A_1, A_2, A_3, A_4, \dots$) read

$$
1,\quad 1,\quad 1,\quad 1,\quad \dots
$$

Starting from step $1$, the linear coefficients of the second sequence ($B_1, B_2, B_3, B_4, \dots$) read

$$
1,\quad 2,\quad 3,\quad 4,\quad \dots
$$

For the first sequence, completing step $1$ and inspecting the recurrence rule already allows us to assert that the coefficient of $x$ remains equal to $1$ forever, no matter how many further steps are taken.

For the second sequence, the coefficient of $x$ grows without bound as the number of steps increases.

Why do two recurrences that agree at step $1$ behave so differently thereafter?

Look once more at the two update laws.

In the first rule, $A_{n+1} = 1 + x A_n$, every term already present at step $n$ must be multiplied by $x$ in order to enter step $n + 1$: the constant term advances to degree $1$, the linear term advances to degree $2$, and the quadratic term advances to degree $3$, while a fresh constant $1$ is supplied at degree $0$.

The second recurrence is

$$
B_{n+1} = (1 + x) B_n.
$$

Every term present at step $n$ now has two distinct ways to pass into step $n + 1$.

- Multiply by $x$, advancing its polynomial degree by one.

- Multiply by $1$, leaving its polynomial degree unchanged.

Starting from $B_0 = 1$, after three steps there are three ordered product paths that generate the linear term $x$.

$$
x \cdot 1 \cdot 1,\qquad 1 \cdot x \cdot 1,\qquad 1 \cdot 1 \cdot x.
$$

After one hundred steps, there are one hundred distinct product paths that all land on the same linear term $x$.

The multiplicative identity $1$ -- the most familiar constant in elementary arithmetic -- permits a term to undergo a full update step while remaining at the very same scale.

**Along each of the one hundred paths that produce this same linear term, one hundred update steps have been executed, yet the degree advances in only one step while the remaining ninety-nine steps hold the current degree in place.**

We call such a component -- one that occupies an operational step without advancing the underlying scale -- a **zero-order self-loop mode**.

Whether those ninety-nine stationary steps should be kept or removed depends, of course, on the question being asked.

If we wish to count all one-hundred-step action paths that produce $x$, then all one hundred paths carry genuine combinatorial meaning and must be retained; only when we wish to measure actual forward progression must stationary retention be separated from genuine advancement.

Before deciding how to treat any component of an operation, one must first state clearly what quantity is to be determined.

### II. An Unending Process Sometimes Requires Only Finitely Many Steps

Recall the first sequence

$$
A_n = 1 + x + x^2 + \cdots + x^n.
$$

Suppose we wish to determine all coefficients of $A_n$ from the constant term through the cubic term $x^3$.

At step $3$, we have already obtained

$$
A_3 = 1 + x + x^2 + x^3.
$$

Continuing the recurrence forward gives

$$
\begin{aligned}
A_4 &= 1 + x + x^2 + x^3 + x^4,\\
A_5 &= 1 + x + x^2 + x^3 + x^4 + x^5,\\
&\ \vdots
\end{aligned}
$$

Because advancing from $A_n$ to $A_{n+1}$ adjoins the single net new term $A_{n+1} - A_n = x^{n+1}$, every net new term adjoined after step $3$ ($n \ge 3$) has degree $n + 1 \ge 4$, strictly greater than $3$.

Even if we continue the recurrence to the hundred-millionth step, the constant, linear, quadratic, and cubic coefficients will never change again.

This simple fact deserves explicit emphasis.

**The overall generative process may continue without end, yet the portion of the computation relevant to our question is already complete.**

This conclusion rests purely on finite polynomial algebra: it neither assigns a numerical value to $x$ nor depends on whether the infinite series converges at any real point.

So long as we know where each newly generated contribution lands, we can tell whether it still has any opportunity to alter the range currently under inspection.

We call such a prescribed range of observation a **horizon**.

Once every new contribution produced by subsequent steps has moved beyond the current horizon and can never re-enter it, the computation inside that horizon is complete.

This leads at once to a comparative question.

For the same number of steps -- say three steps -- how wide an observation range can different operational rules settle completely?

### III. One Step Forward -- How Far Does Each Rule Reach?

Compare two of the simplest integer generation rules.

The first rule starts from the integer $0$, and each step adds an integer greater than or equal to $1$.

The second rule starts from the integer $1$, and each step multiplies by an integer greater than or equal to $5$.

The table below lists the smallest integer reachable after a given number of steps under each rule.

| Number of Steps | Adding an Integer $\ge 1$ per Step | Multiplying by an Integer $\ge 5$ per Step |
| :---: | ---: | ---: |
| $1$ | $1$ | $5$ |
| $2$ | $2$ | $25$ |
| $3$ | $3$ | $125$ |
| $4$ | $4$ | $625$ |
| $5$ | $5$ | $3{,}125$ |
| $10$ | $10$ | $9{,}765{,}625$ |
| $m$ | $m$ | $5^m$ |

Suppose we wish to count all positive-length (at least one step) ordered action sequences whose final generated integer does not exceed $100$.

Under the additive rule, adding $1$ one hundred times in succession produces $100$, so sequences of length up to $100$ steps must all be taken into account.

Under the multiplicative rule, as soon as three steps are taken, even choosing the smallest admissible multiplier $5$ at every step already gives

$$
5 \times 5 \times 5 = 125 > 100.
$$

Consequently, no ordered sequence of three or more multiplicative steps can ever land in the target range up to $100$.

Inspecting the finite set of one-step and two-step candidates alone solves completely a counting problem that at first sight allowed arbitrarily many steps.

More generally, when we compute up to step $m$ ($m \ge 1$), the half-open windows guaranteed to receive no new hits from step $m + 1$ or any later step under the two rules are

$$
[0,\, m + 1)
$$

and

$$
[1,\, 5^{m+1}),
$$

whose right endpoints $m + 1$ and $5^{m+1}$ are the upper horizon bounds established after $m$ steps.

As the number of steps $m$ increases, these two upper horizon bounds expand outward at very different rates, and we can compare them directly through their ratio.

$$
\eta(m) = \frac{5^{m+1}}{m + 1}.
$$

This quotient compares the upper horizon bounds established after the same number of steps $m$ by two distinct generation rules -- an elementary prototype of what this series calls the **horizon-efficiency ratio**.

In [Volume 01, Definition 1.1](01_Y-HEC_Vol1_Intermediate_State_Derivations_and_Nonlinear_PDEs.md#het-vol01-def11), this comparison is formalized through the horizon function $H_A(m) = s_{m+1}$ and the cross-channel ratio $\eta_{A/B}(m) = H_A(m) / H_B(m)$.

What is compared here is the relation between the number of steps $m$ and the certified observation range; how many individual arithmetic operations must be performed within each single step is a separate question requiring independent accounting.

Yet the stopping argument above relied on one essential condition.

We could safely stop after step $m$ because at step $m + 1$ the smallest reachable value already reaches the excluded right endpoint of the window ($m + 1$ or $5^{m+1}$), and every subsequent step increases the value further so that it can never return into the window.

What happens if a result that has left the current window is able to return?

### IV. Where Does Something Temporarily Out of Sight Go at the Next Step?

Remain on the positive integers, and restrict our observation window to

$$
1 \le n < 25.
$$

Starting from the integer $5$, first multiply by $5$, and at the second step divide by $5$.

$$
5 \xrightarrow{\times 5} 25 \xrightarrow{\div 5} 5.
$$

At the end of step $1$, the intermediate value $25$ lies outside the observation window $1 \le n < 25$.

At the end of step $2$, it returns to the integer $5$ inside the window.

If, at the end of step $1$, we permanently discard every intermediate result lying outside the current observation window, then step $2$ can never recover the integer $5$.

Even though both the multiplication rule at step $1$ and the division rule at step $2$ are individually valid, the two-step result fails because intermediate information crossing outside the window was discarded prematurely.

The same phenomenon occurs in more complex systems.

A signal may pass from an observed channel into a temporarily unobserved channel and later return through another pathway.

Part of a system's energy may leave the state currently monitored and re-enter subsequent evolution after internal transfer.

A term may contribute zero to the instantaneous rate of change of total energy, yet still alter the system's direction of motion and thereby alter the subsequent rate of dissipation.

Mori [8] used projection to separate selected variables from the orthogonal component. Zwanzig [9] studied memory effects after variables are eliminated. Here the return path runs through a single intermediate value. The 25 sent outside the window at the first step is precisely the input needed at the second.

We must therefore distinguish two questions.

**Has a component that is not visible in our current observation ceased to affect subsequent steps of the computation?**

**May a quantity that cancels out at the present instant also be deleted from the evolution rule governing the next step?**

To answer these questions, we track how contributions pass from one step to the next, interact, return or cancel.

We call this study of transfer, interaction, return, and cancellation across adjacent steps **intermediate-state operations** (or **intermediate-state calculus**).

### V. Why Can the Same Remainder Meet Three Different Fates?

Let us return once more to the opening geometric identity for $n \ge 0$.

$$
(1 - x)(1 + x + \cdots + x^n) = 1 - x^{n+1}.
$$

Isolate the remainder term on the right-hand side.

$$
R_n(x) = x^{n+1}.
$$

Merely changing the question we ask causes this same remainder to exhibit three distinct behaviors.

#### Case 1: Coefficients Up to a Fixed Degree

Suppose we ask only for the polynomial coefficients of degree at most $3$.

Whenever $n \ge 3$, the monomial $R_n(x) = x^{n+1}$ has degree at least $4$, so its contribution to every coefficient of degree $0, 1, 2,$ or $3$ is zero.

Within this observation range, finitely many steps already give the exact result.

#### Case 2: Error at a Fixed Numerical Value

For $x=\frac{1}{2}$ and every integer $n\ge0$ we have

$$
R_n\left(\frac{1}{2}\right) = \frac{1}{2^{n+1}}.
$$

At every finite step $n$, this remainder is strictly positive.

Yet for any given error tolerance $\varepsilon > 0$, one can find a finite step count $N$ such that $R_n\left(\frac{1}{2}\right) < \varepsilon$ for all $n \ge N$; in this problem, passing to the infinite sum requires a limit.

#### Case 3: An Observation Point That Varies with $n$

Now set

$$
x_n = 2^{-\frac{1}{n+1}}.
$$

Although $0<x_n<1$ for every integer $n\ge0$, evaluating the remainder at the varying points $x_n$ gives

$$
R_n(x_n) = \left(2^{-\frac{1}{n+1}}\right)^{n+1} = \frac{1}{2}.
$$

No matter how many steps we compute, the remainder stays equal to one half.

For any fixed $0 < x < 1$, the powers $x^{n+1}$ decrease to zero as $n$ grows; here, however, the observation point $x_n$ simultaneously approaches $1$ from below as $n$ grows, and the two changes offset each other.

Placing the three cases side by side makes their relationship clear.

| Question Examined | Behavior of the Same Remainder $R_n(x) = x^{n+1}$ |
| :--- | :--- |
| Polynomial coefficients through a fixed degree $K$ | Zero contribution for $n\ge K$, hence for $n\ge3$ in the cubic example |
| Error at a fixed value $0 < x < 1$ (e.g., $x = \frac{1}{2}$) | Strictly positive at finite $n$, tending to $0$ as $n$ grows |
| Observation point $x_n = 2^{-1/(n+1)}$ varying with $n$ | Equal to $\frac{1}{2}$ for every finite step $n \ge 0$ |

All three statements hold simultaneously and are completely compatible.

Before concluding that a remainder vanishes, that an infinite process can be truncated, or that a limit result extends to a new regime, one must specify not only the update rule itself, but also whether the observation range is fixed and at what relative rates the observation range and the computation change.

Even in its simplest form, this example already contains the cross-scale questions that recur throughout our later analysis.

### VI. Intrinsic Relation to Graphical Trend Analysis in Classical Function Study

In classical analysis of elementary functions, coordinate graphs are routinely combined with algebraic expressions to inspect monotonicity, convexity changes, and asymptotic separation. From the standpoint of operational structure, such graphical trend analysis is a projective manifestation of horizon-efficiency relations in geometric coordinates.

- Inspecting directional growth and curvature change separates variation across adjacent steps or intervals from vertical constant translation, corresponding to stripping away stationary constant baselines (the zero-order self-loop modes of Section I).

- Comparing how rapidly two curves separate as the variable advances characterizes not a static value comparison at an isolated point, but the relative expansion rates of two generative channels across progression steps (the horizon-efficiency ratio of Section III).

- Inferring global behavior on an unbounded interval from finitely many stationary, inflection, or intersection points has as one canonical algebraic mechanism (as in polynomial-versus-exponential comparisons) the identical vanishing of one channel after finitely many differences or derivatives while the other retains a strict sign. Working back down the orders bounds further sign changes (Section II).

Making this intrinsic correspondence explicit clarifies both the validity boundary of coordinate trend inspection and the starting point of exact algebraic formulation.

On the one hand, before a process passes its critical horizon, agreement or proximity across a finite set of initial points does not determine subsequent trend separation. Comparing the exponential sequence $3^n$ with the quadratic sequence $2n^2 + 1$, the two take identical values $1, 3, 9$ at $n = 0, 1, 2$ and first differ at $n = 3$, where their values are $27$ and $19$, respectively.

On the other hand, once analysis moves from scalar functions of a single real variable to high-dimensional state spaces, noncommutative operator products, or multiscale partial differential equations, direct coordinate graphing is no longer available, and trend comparison must rest directly on algebraic step relations.

For $d_n = 3^n - (2n^2 + 1)$, no graph, repeated differentiation or bounding argument is needed. We use the single-step identity

$$
d_{n+1} = 3d_n + 4n(n-1),
$$

combined with the finite initial checks $d_0 = d_1 = d_2 = 0$ and $d_3 = 8 > 0$, establishes $d_n > 0$ for every integer $n \ge 3$ (see [Volume 01, Theorem 1.1](01_Y-HEC_Vol1_Intermediate_State_Derivations_and_Nonlinear_PDEs.md#het-vol01-thm11)).

Recovering the exact algebraic step laws behind trend comparison -- independent of geometric graphing and retaining explicit remainders under exact equality -- forms a direct bridge from elementary operations to general multistep and multiscale systems.

### VII. From Elementary Operations Toward Infinity

In standard mathematical study, we first learn arithmetic, algebraic identities, equations, recurrences, differentiation, and integration, and later learn to handle infinite series, continuum limits, infinite-dimensional spaces, and progressively refined multiscale systems.

Between finite elementary rules and completed infinite limits lies a mathematical process worth studying in its own right.

How does a finite local operation generate higher-order results step by step?

At what speeds do different components of an operation advance?

Within a given observation range, which contributions have already been computed in full, and which may still return from temporarily unseen intermediate states?

Which cross terms must cancel under exact equality before any inequality estimate is applied?

As a finite observation range is widened, do our calculation rules, observation methods, and conservation relations remain consistent?

And for the parts that remain unresolved, how should they be retained explicitly so that the derivations already completed keep a clear mathematical standing?

These questions arise across many branches of mathematics and physics.

For integer products, how many factors can a product contain and still lie within the prescribed range?

In discrete recurrences, they appear as shifts, cross terms, and cancellations between adjacent steps.

In multiscale dynamical systems, they appear as back-and-forth feedback between fast and slow variables.

In partial differential equations, they appear as scale gains across differential orders, boundary fluxes, and unclosed nonlinear remainders.

This study brings these operational questions under a common mathematical framework called **Yao's Horizon-Efficiency Calculus (Y-HEC, also denoted YTH-HEC)**.

Volume 00 starts from basic generation rules to examine the distinction between genuine advancement and stationary retention, and asks why a single static observation can lose the information needed to tell these two components apart.

Volume 01 builds on this foundation to develop the basic rules for finite horizons, comparisons across channels, exact intermediate-state operations, and boundary remainders, following these rules from elementary discrete problems to nonlinear partial differential equations.

The three volumes of worked mathematical examples turn these questions into calculations that can be checked by hand. In Examples 01, we invert formal series in a finite window. In Examples 02, we track boundary terms and the return of fast variables. In Examples 03, we test whether two inputs with the same observations must give the same target value.

No additional theoretical assumptions are needed before entering the main text.

One need only carry forward the question posed at the opening of this introduction.

Whenever we face an operation that seems to continue without end, pause before writing

$$
n \longrightarrow \infty.
$$

Return to the $n$-th step already completed, inspect its generation rule, its reached position, its observation range, and its unsettled remainder, and ask: **From the next step onward, what can still change the answer we seek?**

---

<a id="het-vol00-intro"></a>
## Introduction (Common Trunk): Discrete-Step Evolution, Stabilization in Finite Windows, and Four Elementary Examples

### 0.1 Modeling Premises: Operator Iteration, Multiplicity of Ordered Sequences, and Observation Windows

Building on the polynomial recurrences and integer step processes of the Joint Introduction, we now formulate a linear-algebraic model of discrete-step operator iteration and multi-channel observation.

Let $T$ denote the linear operator of multiplication by $x$, and let $I$ denote the identity operator; then the two polynomial sequences of Section I of the Joint Introduction can be written as

$$
A_n = \sum_{r=0}^{n} T^r 1,\qquad B_n = (I + T)^n 1.
$$

Thus a sum of successive operator powers $\sum_{r=0}^{n} T^r$ and a power of a sum $(I + T)^n$ retaining the identity already lead to two distinct counting and evolution problems.

In a static description, an index set such as $\mathbb{N}_{\ge 1}$ or a finite vector array is given all at once.

In recursive computation, wave transport, multilayer networks, and multiplicative sieves, states evolve in discrete steps $t = 0, 1, 2, \dots, M$ under a local single-step operator $T$: step $M$ is governed by the operator power $T^M$, while cumulative contributions across steps $1$ through $M$ correspond to the sum $\sum_{r=1}^{M} T^r$.

Two elementary modeling conventions underlie everything that follows.

- **Premise I (Counting ordered $M$-step action sequences on a one-dimensional scale axis)**: Start with a single count at $1$. At each step multiply the current position by a factor from a prescribed set of positive integers. At each scale $n\ge1$ count the ordered sequences ending there at that step.

At step $M$, the coefficient recorded at scale $n$ counts the **multiplicity of $M$-step ordered action sequences $(d_1, d_2, \dots, d_M)$ whose product $d_1 d_2 \cdots d_M$ equals $n$**: each distinct ordered $M$-tuple landing at $n$ adds $+1$ to the counter at $n$.

- **Premise II (Stabilization in a finite observation window, binomial retention from the identity, and nonidentifiability from a single sum)**: Measurements and bounded reductions observe only a finite scale interval, such as $W_1 = [1, 25) = \{n \in \mathbb{N} : 1 \le n < 25\}$.

Start at $1$ and multiply at each step by an integer factor of at least $5$. At step $1$, only factors below $25$ lie in $W_1=[1,25)$. From step $2$ onward, every product is at least $5\times5=25$ and lies outside the window.

Hence the cumulative sum $\sum_{r=1}^{M} T^r$ stabilizes permanently inside $W_1$ after step $1$ (finite-window stabilization), with zero new hits in $W_1$ from steps $r \ge 2$.

By contrast, compact notation often combines an identity term ($I$ or multiplication by $1$, advancing the step count by $\Delta m = 0$) with a genuine increment ($\Delta T$ or $V_{\ge 1}$, with $\Delta m \ge 1$) into a single mixed factor $(I + \Delta T)$ or $(1 + V_{\ge 1})$.

In the $M$-th power of that mixed factor, the identity factor allows the state to remain at its current scale during $M - r$ steps and repeats each $r$-step product inside the window with binomial multiplicity $\binom{M}{r}$.

A separate identifiability question arises when an observer records only a single additive vector $y_1 = c_0 + \delta_1$, where $c_0 \in \mathbb{F}^d$ is a stationary baseline and $\delta_1 \in \mathbb{F}^d$ is an increment vector.

For every nonzero $h \in \mathbb{F}^d$, the distinct pairs $(c_0, \delta_1)$ and $(c_0 + h, \delta_1 - h)$ produce the same observation $y_1$, because the perturbation pair $(h, -h)^{\mathsf{T}}$ lies in the anti-diagonal nullspace of addition.

Observing two linear combinations $y^{(1)} = c_0 + \lambda_1 \delta_1$ and $y^{(2)} = c_0 + \lambda_2 \delta_1$ at any distinct known multipliers $\lambda_1 \neq \lambda_2$ recovers $(c_0, \delta_1)$ uniquely.

In particular, under a constant per-step increment $\delta_1$, consecutive steps $(\lambda_1, \lambda_2) = (1, 2)$ give $y_1 = c_0 + \delta_1$ and $y_2 = c_0 + 2\delta_1$. The observation matrix has an integer inverse with determinant $+1$.

*(Notation for $\delta_1$ in two settings)*: We use the symbol $\delta_1$ in two standard settings distinguished by their ambient spaces.

In the multiplicative scale algebra (Example 1, Sections 1--2, and Section 6.1), $\delta_n$ ($n \in \mathbb{N}_{\ge 1}$) denotes the basis element supported at integer scale $n$, so $\delta_1$ is the multiplicative identity at $n = 1$.

In the two-component latent state space $\mathcal{X}_{\mathrm{dyn},d} = \mathbb{F}^d \oplus \mathbb{F}^d$ (Definition 0.1(3), Section 3, Section 5.1, and Section 6.4), $(c_0, \delta_1)^{\mathsf{T}}$ denotes the pair of $d$-dimensional vectors consisting of the baseline $c_0$ and the per-step increment $\delta_1$.

### 0.2 Four Worked Elementary Examples: Effects of Retaining Zero-Step and Diagonal Terms

Each of the four worked examples below specifies **(i) the quantity to be determined, (ii) the step rule and observation map, (iii) the exact value of that quantity, and (iv) the distortion caused by retaining a stationary or diagonal term**.

1. **Example 1 (Multiplicative prime-factor steps on $[1, 25)$: finite-window stabilization vs. binomial inflation from retaining $\times 1$).**

Return to the observation window $W_1 = [1, 25)$ of Sections III and IV of the Joint Introduction. Starting at the integer $1$ (and excluding the division step of Section IV), we now allow multiplication at each step only by primes at least $5$, forming the prime generator pool $\mathcal{P}_{\ge 5} := \{p \in \mathbb{P} : p \ge 5\} = \{5, 7, 11, 13, 17, 19, 23, \dots\}$, whose smallest factor is $5$.

*(Distinguish the prime generator pool $\mathcal{P}_{\ge 5}$ from the larger set of integers relatively prime to $6$, $\{n \ge 5 : \gcd(n, 6) = 1\}$, which also contains composite products such as $25 = 5 \times 5$ generated at step $2$.)*

Restricting observation to the window $W_1 = [1, 25)$, our goal is to count how many nonempty ordered sequences of prime factors from $\mathcal{P}_{\ge 5}$ have product equal to each integer $1 \le n < 25$, such as $n = 5$.

Order matters in sequence counting: on a wider window, "step $1$ multiplies by $5$, step $2$ multiplies by $7$" and "step $1$ multiplies by $7$, step $2$ multiplies by $5$" are two distinct ordered pairs $(5, 7)$ and $(7, 5)$ both landing at $35$ (giving multiplicity $2$ at $35$), whereas any product $\ge 25$ exits $W_1 = [1, 25)$ and contributes $0$ hits inside $W_1$.

Under the unit-free generator pool $\mathcal{P}_{\ge 5}$, step $1$ contributes the single one-term sequence $(5)$ at scale $5$ (count $1$), while for every step $r \ge 2$ even the smallest $r$-fold product $5^r \ge 25$ lies outside $W_1 = [1, 25)$; hence in the cumulative pure-step sum, the count at $n = 5$ stabilizes after step $1$ at the exact value $1$.

Now adjoin the multiplicative identity $1$ to form the mixed pool $\{1\} \cup \mathcal{P}_{\ge 5} = \{1, 5, 7, \dots\}$ and take the $M$-th power under multiplicative convolution, where each ordered $M$-tuple $(d_1, \dots, d_M)$ contributes one count at its product $d_1 d_2 \cdots d_M$.

At $M = 3$, three ordered triples with $1$ in different positions -- $(5, 1, 1)$, $(1, 5, 1)$, and $(1, 1, 5)$ -- all have product $5$, so the $M = 3$ mixed power assigns multiplicity $3$ to $n = 5$.

For general $M$, choosing $1$ step for $\times 5$ and $M - 1$ steps for $\times 1$ produces $\binom{M}{1} = M$ ordered sequences at $n = 5$ (and on $[1, 125)$, choosing $2$ steps for $\times 5$ and $M - 2$ for $\times 1$ produces $\binom{M}{2} = \frac{M(M - 1)}{2}$ sequences at $n = 25$).

At $M=100$, the mixed power has multiplicity $100$ at $n=5$. The cumulative unit-free sum through that step counts $1$ hit there. The extra $99$ copies arise from padding with the identity, an effect we call **binomial idle-loop inflation**.

2. **Example 2 (Signed amplitudes across $N$ sites: diagonal squares masking off-diagonal cross products).**

Given a real vector of signed amplitudes $u = (u_1, \dots, u_N)^{\mathsf{T}} \in \mathbb{R}^N$, suppose the target quantity is the sum of distinct-site cross products $S_{\mathrm{off}}(u) := 2\sum_{1 \le i < j \le N} u_i u_j$, while a single coarse sensor records only the squared total $(\sum_{i=1}^N u_i)^2$.

From $(\sum_{i=1}^N u_i)^2 = \sum_{i=1}^N u_i^2 + 2\sum_{1 \le i < j \le N} u_i u_j$, evaluate the alternating vector $u = (1, -1, 1, -1)^{\mathsf{T}}$: the exact off-diagonal sum is $S_{\mathrm{off}}(u) = 2(-1 + 1 - 1 - 1 + 1 - 1) = -4$, while the diagonal sum $S_{\mathrm{diag}}(u) = \sum_{i=1}^4 u_i^2 = 1 + 1 + 1 + 1 = +4$ depends only on individual coordinates and is nonnegative over $\mathbb{R}$.

Note the observational distinction: if only the single scalar $(\sum_{i=1}^4 u_i)^2 = 0$ is measured without access to $u$ or $S_{\mathrm{diag}}$, $S_{\mathrm{off}}$ cannot be recovered from $0$ alone (the zero vector and $2u$ both give a squared total of $0$, but their off-diagonal sums are $0$ and $-16$, respectively).

When the coordinates $u_i$ or their squares $u_i^2$ are available, omitting the subtraction of $S_{\mathrm{diag}} = +4$ shifts the result from $-4$ to $0$.

3. **Example 3 (Telescoping sums and positive gain ratios in the presence of a constant baseline $c_0$).**

Let $f_k = -6/k$ ($k \ge 1$, starting at $f_1 = -6$), and consider two quantities: first, the net displacement $f_{N+1} - f_1$ across $N$ steps; second, the **horizon-efficiency ratio** $H_A / H_B$ between two positive channel gains.

Suppose each step measurement $a_k = c_0 + (f_{k+1} - f_k)$ includes a constant instrument baseline $c_0 = 2$.

For $N = 5$ ($f_6 = -1$), the exact net displacement is $f_6 - f_1 = +5$, and as $N \to \infty$ the displacement converges to $+6$; summing $a_k$ without subtracting $c_0 = 2$ yields $15$ at $N = 5$ (error $+10$) and diverges as $2N + (f_{N+1} - f_1) \to +\infty$.

For two positive gains $H_A = 16$ and $H_B = 4$, their exact horizon-efficiency ratio is $16 / 4 = 4.00$; including a common positive baseline $C_0 = 60$ in both numerator and denominator reduces the apparent ratio to $\frac{16 + 60}{4 + 60} = \frac{19}{16} = 1.1875$ (bias $-2.8125$).

4. **Example 4 (Common channel offsets in $\mathbb{R}^d$: distortion of inner products and angles).**

Over $\mathbb{R}^4$, consider two nonzero vectors whose coordinates sum to zero, $z_q = (2, -2, 1, -1)^{\mathsf{T}}$ and $z_k = (1, -1, 2, -2)^{\mathsf{T}}$, where the quantities of interest are their Euclidean inner product $\langle z_q, z_k \rangle = \sum_{i=1}^4 z_{q,i} z_{k,i}$ and cosine similarity $\frac{\langle z_q, z_k \rangle}{\lVert z_q \rVert_2 \lVert z_k \rVert_2}$.

Here $\lVert z_q \rVert_2 = \lVert z_k \rVert_2 = \sqrt{10}$, giving $\langle z_q, z_k \rangle = 8$ and cosine similarity $8 / 10 = 0.80$.

Adding a uniform scalar $m_\ell = 15$ to every coordinate -- a **common-mode offset** $15\,\mathbf{1}_4$, where $\mathbf{1}_4 = (1, 1, 1, 1)^{\mathsf{T}}$ -- produces $(17, 13, 16, 14)^{\mathsf{T}}$ and $(16, 14, 17, 13)^{\mathsf{T}}$; without subtracting the coordinate mean first, the inner product increases by $+4 \times 15^2 = +900$ to $908$, and the cosine changes to $\frac{908}{910} \approx 0.9978$, making the two vectors nearly parallel.

These examples highlight two distinct regimes that must be kept separate throughout.

In the **restricted single-sum observation regime** on $\mathbb{F}^d \oplus \mathbb{F}^d$, only $y_1 = c_0 + \delta_1$ is observed (for instance $y_1 = 10$, which could arise from $(7, 3)$, $(0, 10)$, or $(12, -2)$), so a single reading does not contain enough information to recover the two components.

For two free components, recovery within this family requires a distinct known second multiplier. Under a constant per-step increment, taking $y_2 = c_0 + 2\delta_1$ yields $(c_0, \delta_1) = (2y_1 - y_2,\, y_2 - y_1)$ via the **unimodular integer matrix** $\bigl(\begin{smallmatrix} 2 & -1 \\ -1 & 1 \end{smallmatrix}\bigr)$ (an integer matrix of determinant $\pm 1$, whose inverse also has integer entries).

In the **fully observed state-space regime**, by contrast, the entire vector $x \in \mathbb{F}^d$ or quadratic form is observed directly, and the stationary or common-mode part lies in a known linear subspace.

Applying an idempotent linear projection such as $C_d = I_d - \frac{1}{d}\mathbf{1}_d \mathbf{1}_d^{\mathsf{T}}$ removes that subspace at the outset, while transferring removed baselines to separate accounting coordinates preserves closed-system totals. For a rational symmetric coupling matrix, test positive definiteness separately by completing squares via $LDL^{\mathsf T}$.

Sections 1 through 5 introduce **Y-HEC** and **Y-HEC Rules I--IV** through five questions.

Sections 1 and 2 treat direct-sum splittings, shift commutators, finite-window binomial expansions, and the four elementary mixing channels.

Sections 3 through 5 prove nonidentifiability from a single additive observation, establish the four multi-step distortion formulas and rational $L D L^{\mathsf{T}}$ positivity, and construct the two-beat separation inverse, a minimal $6 \times 6$ system of temporal and spatial measurements, and a rule for isolating baselines in closed systems with zero drift.

---

### Preliminaries Ahead of Definition 0.1

We introduce three algebraic constructions before stating Definition 0.1.

- **1. Linear sections, idempotent projections, and split short exact sequences**: Let $q_{\mathrm{step}} : \mathcal{V} \to \mathcal S_{\mathrm{step}}$ be a surjective $\mathbb{F}$-linear map with kernel $\mathcal V_{\Delta m = 0} := \ker q_{\mathrm{step}}$.

Choose an $\mathbb{F}$-linear right inverse (linear section) $j_{\mathrm{step}} : \mathcal{S}_{\mathrm{step}} \to \mathcal{V}$ satisfying $q_{\mathrm{step}} \circ j_{\mathrm{step}} = I_{\mathcal{S}_{\mathrm{step}}}$.

Setting $\mathcal{Q}_{\Delta m \ge 1} := j_{\mathrm{step}} \circ q_{\mathrm{step}}$ and $\Pi_{\Delta m = 0} := I_{\mathcal{V}} - \mathcal{Q}_{\Delta m \ge 1}$ gives $\mathcal{Q}_{\Delta m \ge 1}^2 = \mathcal{Q}_{\Delta m \ge 1}$ (an **idempotent projection**, meaning applying the projection twice gives the same result as applying it once).

Every $u \in \mathcal{V}$ then decomposes uniquely, **relative to the chosen linear splitting pair $(q_{\mathrm{step}}, j_{\mathrm{step}})$**, as $u = \Pi_{\Delta m = 0}(u) + \mathcal{Q}_{\Delta m \ge 1}(u) \in \mathcal{V}_{\Delta m = 0} \oplus \operatorname{im} j_{\mathrm{step}}$; a diagram with these properties is called a **split short exact sequence**.

Separately, for a symmetric matrix $Q \in \mathbb{Q}^{n \times n}$ whose leading principal minors are all strictly positive, completing the square coordinate by coordinate writes $v^{\mathsf{T}} Q v = \sum_{i=1}^n d_i (L^{\mathsf{T}} v)_i^2$ with rational weights $d_i > 0$ and unit lower-triangular $L \in \mathbb{Q}^{n \times n}$, i.e., $Q = L D L^{\mathsf{T}}$ with $D = \operatorname{diag}(d_1, \dots, d_n) > 0$.

- **2. Multiplicative support thresholds, descending ideal filtrations, and window quotients**: Let $\mathcal{A}$ be a unital associative algebra ($X^0 := 1_{\mathcal{A}}$).

A chain of two-sided ideals $\mathcal{A} \supseteq \mathcal{I}_1 \supseteq \mathcal{I}_2 \supseteq \cdots$ satisfying $\mathcal{I}_a \mathcal{I}_b \subseteq \mathcal{I}_{a+b}$ for all $a, b \ge 1$ is called a **descending filtration**.

In multiplicative scale-convolution models where $\delta_u * \delta_v = \delta_{uv}$ and $\mathcal I_r := \{w \in \mathcal{A} : \operatorname{supp}(w) \subseteq [s_r, \infty)\}$, $\mathcal I_a \mathcal I_b \subseteq \mathcal I_{a+b}$ holds whenever the increasing thresholds $1 < s_1 < s_2 < \cdots \to +\infty$ satisfy the **multiplicative threshold inequality** $s_a s_b \ge s_{a+b}$ for all $a, b \ge 1$.

For instance, geometric thresholds $s_r = s_1^r$ ($s_1 > 1$) satisfy $s_a s_b = s_{a+b}$, whereas strict monotonicity $s_1 < s_2$ without $s_1^2 \ge s_2$ is insufficient ($s_1 = 2, s_2 = 5$ gives $2 \times 2 = 4 < 5$).

When each cross-step contributes a factor in $\mathcal{I}_1$, at least $r$ cross-steps force the support into $[s_r,\infty)$. The converse fails. For $s_r=2^r$, a single step with $\delta_4$ takes scale $1$ to $s_2=4$.

The quotient map $\pi_{W_m} : \mathcal{A} \twoheadrightarrow \mathcal{A} / \mathcal{I}_{m+1}$ represents observation inside the finite window $W_m := [1, s_{m+1})$, mapping every element supported in $[s_{m+1}, \infty)$ to zero; in particular, every $V_{\ge 1} \in \mathcal{I}_1$ satisfies the finite-window vanishing property $\pi_{W_m}(V_{\ge 1}^r) = 0$ for all $r > m$.

- **3. Observation fibers and Quotient-Kernel Visible Deficit Rank $\nu(H, B)$**: For any map $q : X \to Q$, its **equivalence-relation kernel** $\mathcal{E}(q) := \{(x, x') \in X \times X : q(x) = q(x')\}$ collects all input pairs lying in the same observation fiber $q(x) = q(x')$; a target map $f : X \to Z$ is uniquely determined by $q(x)$ on $q(X)$ if and only if $\mathcal{E}(q) \subseteq \mathcal{E}(f)$.

For finite-dimensional linear maps $H \in \mathbb{F}^{r \times n}$ and $B \in \mathbb{F}^{s \times n}$, the dimension of unresolved target variation on $\ker H$, namely $\nu(H, B) := \dim_{\mathbb{F}} B(\ker H) = \operatorname{rank}\binom{H}{B} - \operatorname{rank} H$, is called the **Quotient-Kernel Visible Deficit Rank** ($\nu(H, B) = 0 \iff \exists F,\ B = F H$).

<a id="het-vol00-def01"></a>
### Definition 0.1 (Conventions for Scalar Fields and Probability Spaces, Model-Relative Split Short Exact Sequence, Observation Maps, and Quotient-Kernel Visible Deficit Rank)

1. **Scalar Fields and Probability Spaces.** Fix an arbitrary field $\mathbb{F}$ of characteristic zero ($\operatorname{char}(\mathbb{F}) = 0$, meaning $n \cdot 1_{\mathbb{F}} \neq 0$ for every positive integer $n$).

Given the splitting, the direct-sum decompositions, shift commutators, finite-window binomial truncations, identities (2.1)--(2.3), single-step nullspaces and deficit ranks, two-beat and $6 \times 6$ linear reconstructions, and zero-sum word invariants in this volume hold over any characteristic-zero field $\mathbb{F}$.

Rational $LDL^{\mathsf T}$ factorizations are considered over $\mathbb{Q}\subset\mathbb{R}$. Euclidean norms, cosines, real exponentials, and limits are taken over $\mathbb{R}$. The probability space is $(\Omega,\mathcal F,\mathbb P)$, and the cutoff operators in Section 6.2 are defined over $\mathbb C$.

For real random variables, $\mathbb{E}[X]$ denotes expectation (mean), $\operatorname{Var}(X) := \mathbb{E}[(X - \mathbb{E}[X])^2]$ denotes variance, and mean-square convergence $Z_N \to 0$ means $\lim_{N \to \infty} \mathbb{E}[Z_N^2] = 0$.

2. **Model-Relative Zero-Step vs. Cross-Step Split Short Exact Sequence.** On a vector space $\mathcal{V}$ over $\mathbb{F}$, fix an $\mathbb{F}$-linear surjective step readout $q_{\mathrm{step}} : \mathcal{V} \to \mathcal{S}_{\mathrm{step}}$ and an $\mathbb{F}$-linear section $j_{\mathrm{step}} : \mathcal{S}_{\mathrm{step}} \to \mathcal{V}$ (this choice is part of the model, not an intrinsic property of $\mathcal{V}$ alone).

Define the **zero-step subspace (zero-order self-loop mode subspace)** $\mathcal{V}_{\Delta m = 0} := \ker q_{\mathrm{step}}$ and **cross-step subspace** $\mathcal{V}_{\Delta m \ge 1} := j_{\mathrm{step}}(\mathcal{S}_{\mathrm{step}})$ via

$$
0 \longrightarrow \mathcal{V}_{\Delta m = 0} \xrightarrow{\;\iota_0\;} \mathcal{V} \xrightarrow{\;q_{\mathrm{step}}\;} \mathcal{S}_{\mathrm{step}} \longrightarrow 0, \qquad q_{\mathrm{step}} \circ j_{\mathrm{step}} \;=\; I_{\mathcal{S}_{\mathrm{step}}}, \qquad j_{\mathrm{step}}(\mathcal{S}_{\mathrm{step}}) \;=\; \mathcal{V}_{\Delta m \ge 1}. \tag{0.1}
$$

Define the $\mathbb{F}$-linear **cross-step idempotent projector** $\mathcal{Q}_{\Delta m \ge 1} := j_{\mathrm{step}} \circ q_{\mathrm{step}} \in \operatorname{End}_{\mathbb{F}}(\mathcal{V})$ and **zero-mode projector** $\Pi_{\Delta m = 0} := I_{\mathcal{V}} - \mathcal{Q}_{\Delta m \ge 1}$.

On the channel space $\mathbb{F}^d$ ($d \ge 2$) with $\mathcal{V}_{\Delta m = 0} = \operatorname{span}_{\mathbb{F}}\{\mathbf{1}_d\}$ and $\mathcal{V}_{\Delta m \ge 1} = \ker(\mathbf{1}_d^{\mathsf{T}})$, these complementary projectors are

$$
\Pi_{\Delta m = 0}^{(d)} \;:=\; \frac{1}{d}\mathbf{1}_d\mathbf{1}_d^{\mathsf{T}}, \qquad C_d \;:=\; \mathcal{Q}_{\Delta m \ge 1}^{(d)} \;=\; I_d - \frac{1}{d}\mathbf{1}_d\mathbf{1}_d^{\mathsf{T}}. \tag{0.2}
$$

3. **Filtered Horizon Windows, Single-Beat Static Readout, Two-Beat Multiplier Readout, and Quotient-Kernel Visible Deficit Rank.**

- Let $\mathcal{A}$ be a unital associative algebra equipped with a descending filtration of two-sided ideals $\mathcal{A} \supseteq \mathcal{I}_1 \supseteq \mathcal{I}_2 \supseteq \cdots$ satisfying $\mathcal{I}_a \mathcal{I}_b \subseteq \mathcal{I}_{a+b}$.

The multiplicative scale model uses the formal Dirichlet convolution algebra $\mathcal{A}=\mathbb{F}^{\mathbb{N}_{\ge 1}}$. Each $n\ge 1$ has only finitely many factorizations $n=uv$ into positive integers, so each convolution coefficient is a finite sum even for sequences of infinite support, such as the indicator of $\mathcal{P}_{\ge 5}$.

In multiplicative scale models, the thresholds $1 < s_1 < s_2 < \cdots \to +\infty$ are required to satisfy $s_a s_b \ge s_{a+b}$ for all $a, b \ge 1$ (e.g., $s_r=s_1^r$), with $\mathcal{I}_r = \{w \in \mathcal{A} : \operatorname{supp}(w) \subseteq [s_r, \infty)\}$.

At least $r$ cross-steps with factors in $\mathcal{I}_1$ imply support in $[s_r,\infty)$. This bound alone cannot recover the number of steps.

For each $m \in \mathbb{N}_{\ge 1}$, define the finite horizon window $W_m := [1, s_{m+1})$ and quotient map $\pi_{W_m} : \mathcal{A} \twoheadrightarrow \mathcal{A} / \mathcal{I}_{m+1}$, so that $\pi_{W_m}(V_{\ge 1}^r) = 0$ for all $V_{\ge 1} \in \mathcal{I}_1$ and all $r > m$.

- On $\mathcal{X}_{\mathrm{dyn},d} := \mathbb{F}^d \oplus \mathbb{F}^d$ with state $(c_0, \delta_1)^{\mathsf{T}}$, define the zero-mode target $B_{\mathrm{zero}}(c_0, \delta_1) := c_0$, the **single-beat static sum across components** $\Pi_{\mathrm{static}}(c_0, \delta_1) := c_0 + \delta_1$, and the **two-beat multiplier readout** $H_{\lambda_1, \lambda_2}(c_0, \delta_1) := (c_0 + \lambda_1 \delta_1,\, c_0 + \lambda_2 \delta_1)^{\mathsf{T}}$.

- For set maps $q : X \to Q$ and $f : X \to Z$, set $\mathcal{E}(q) := \{(x, x') \in X \times X : q(x) = q(x')\}$. Then $f = \bar{f} \circ q$ for a unique $\bar{f} : q(X) \to Z$ if and only if $\mathcal{E}(q) \subseteq \mathcal{E}(f)$.

For linear maps $H \in \mathbb{F}^{r \times n}$ and $B \in \mathbb{F}^{s \times n}$, the **Quotient-Kernel Visible Deficit Rank** of $H$ relative to $B$ is

$$
\nu(H, B) \;:=\; \dim_{\mathbb{F}} B(\ker H) \;=\; \operatorname{rank}\binom{H}{B} - \operatorname{rank} H \qquad \bigl(\nu(H, B) = 0 \iff \ker H \subseteq \ker B \iff \exists F,\ B = F H\bigr). \tag{0.3}
$$

**Proof.** Rank-nullity for the restriction of $B$ to $\ker H$ gives $\dim B(\ker H)=\dim\ker H-\dim(\ker H\cap\ker B)$. Since $\ker H\cap\ker B=\ker\binom{H}{B}$, applying rank-nullity to $H$ and $\binom{H}{B}$ gives the rank difference in Eq. (0.3) (see Volume 01, Proposition 1.1(1), for factorization at zero deficit).

---

<a id="het-vol00-q1"></a>
## Section 1. Question I (Direct-Sum Decompositions): Zero-Order Self-Loop Modes, Shift Commutators, and Finite-Window Binomial Expansions

This section establishes three elementary algebraic facts: how a linear splitting pair $(q_{\mathrm{step}}, j_{\mathrm{step}})$ decomposes $\mathcal{V}$ into a zero-step kernel and a cross-step image; how a commutator with a quadratic coordinate multiplier detects positive shifts at the operator level; and how retaining a zero-step term produces binomial coefficients inside a finite window quotient.

Viewed as elements of a set without additional structure, $1$ and $5$ are simply two positive integers, and diagonal entries $A_{ii}$ and off-diagonal entries $A_{ij}$ ($i \neq j$) are simply entries of a matrix.

Given a direct-sum splitting and a right-inverse section compatible with the evolution as in Eq. (0.1), every state admits a unique decomposition relative to this splitting.

$$
\mathcal{V} \;=\; \mathcal{V}_{\Delta m = 0} \;\oplus\; \mathcal{V}_{\Delta m \ge 1}, \qquad \mathcal{V}_{\Delta m = 0} \;\cap\; \mathcal{V}_{\Delta m \ge 1} \;=\; \{0\}. \tag{1.1}
$$

- **Cross-Step Components ($\mathcal{V}_{\Delta m \ge 1} = \operatorname{im} j_{\mathrm{step}}$)**: In a filtered algebra, elements of $\mathcal{I}_1$ satisfy $\pi_{W_m}(V_{\ge 1}^r) = 0$ for all $r > m$; in finite-difference models, increments $\Delta f_k = f_{k+1} - f_k$ telescope across interior indices.

- **Zero-Order Self-Loop Modes ($\mathcal{V}_{\Delta m = 0} = \ker q_{\mathrm{step}}$)**: Across our models, this subspace is given explicitly by an operator kernel or fixed-scale line.

Examples include the multiplicative unit line $\mathbb{F} \cdot \delta_1$, the constant baseline coordinate in $(c_0, \{\Delta f_k\})$, the diagonal subspace $\{Q_{\operatorname{diag}(A)}\}$, and the common-offset line $\operatorname{span}\{\mathbf{1}_d\} \subset \mathbb{F}^d$. Constant sequences also form the kernel of the forward difference operator.

Next, on the sequence space $\mathbb{F}^{\mathbb{N}_0}$ with sequences $u = (u_0, u_1, u_2, \dots)$, define the single-step left shift $(E u)_k := u_{k+1}$ (so $(E^n u)_k = u_{k+n}$, with $E^0 = I$) and the coordinate-multiplication operator $(M u)_k := k u_k$, whose square is $(M^2 u)_k = k^2 u_k$ *(distinguish the operator $M$ on $\mathbb{F}^{\mathbb{N}_0}$ from the integer iteration count $M$ in $(U_0 + V_{\ge 1})^M$ below)*.

Multiplying by $k^2$ before shifting $n$ steps yields $(k + n)^2 u_{k+n}$ at coordinate $k$, whereas shifting $n$ steps before multiplying by $k^2$ yields $k^2 u_{k+n}$; taking the commutator $[E^n, M^2] := E^n M^2 - M^2 E^n$ gives

$$
\bigl([E^n, M^2]u\bigr)_k \;=\; (k + n)^2 u_{k+n} - k^2 u_{k+n} \quad\Longrightarrow\quad [E^n, M^2] \;=\; 2n M E^n + n^2 E^n. \tag{1.2}
$$

For $n=0$, $[I,M^2]=0$. For $n\ge 1$, $[E^n,M^2]=(2nM+n^2 I)E^n\neq 0$ as an operator. On any given sequence the response $(2nk+n^2)u_{k+n}$ at $k$ is nonzero exactly when $u_{k+n}\neq 0$. On the constant sequence $\mathbf{1}$ the response at $k=0$ equals $n^2$, which uniquely determines $n\in\mathbb{N}_0$.

We now generalize Example 1 to any unital filtered associative algebra $\mathcal{A}$.

Let $U_0, V_{\ge 1} \in \mathcal{A}$ commute ($U_0 V_{\ge 1} = V_{\ge 1} U_0$), with $V_{\ge 1} \in \mathcal{I}_1$ and $U_0 \mathcal{I}_{m+1} \subseteq \mathcal{I}_{m+1}$ (using $X^0 := 1_{\mathcal{A}}$).

In $(U_0 + V_{\ge 1})^M = \sum_{r=0}^M \binom{M}{r} U_0^{M-r} V_{\ge 1}^r$ for an integer $M \ge 1$, each term with $r > m$ lies in $\mathcal{I}_{m+1} = \ker \pi_{W_m}$. For $0\le r\le\min(M,m)$ we retain the projections $\pi_{W_m}(U_0^{M-r}V_{\ge 1}^r)$. Commutativity makes all $\binom{M}{r}$ placements of $r$ cross-steps yield the same product, giving

$$
\pi_{W_m}\bigl((U_0 + V_{\ge 1})^M\bigr) \;=\; \sum_{r=0}^{\min(M,\, m)} \binom{M}{r} \pi_{W_m}\bigl(U_0^{M-r} V_{\ge 1}^r\bigr). \tag{1.3}
$$

**Worked Example via Multiplicative Convolution**: Let $\delta_n$ ($n \in \mathbb{N}_{\ge 1}$) denote the basis symbol at integer scale $n$, multiplied by $\delta_a * \delta_b := \delta_{ab}$ so that $\delta_1 * \delta_n = \delta_n$.

For $M = 1$, $\delta_1 + \delta_5$ has $1$ stationary term at $n = 1$ and $1$ step term at $n = 5$; for $M = 2$, $(\delta_1 + \delta_5)^{*2} = \delta_1 * \delta_1 + \delta_1 * \delta_5 + \delta_5 * \delta_1 + \delta_5 * \delta_5 = \delta_1 + 2\delta_5 + \delta_{25}$ enumerates the four ordered pairs $(1, 1)$, $(1, 5)$, $(5, 1)$, and $(5, 5)$.

Applying the window quotient $\pi_{[1, 25)}$ (annihilating all $\delta_n$ with $n \ge 25$, matching geometric thresholds $s_r = 5^r$ where $s_a s_b = 5^{a+b} = s_{a+b}$) compares the two behaviors.

- **Pure cross-step element $v = \delta_5$**: $\pi_{[1, 25)}(v) = \delta_5$, while $\pi_{[1, 25)}(v^{*r}) = 0$ for every $r \ge 2$ since $5^r \ge 25$, so the cumulative sum $\sum_{r=1}^M \pi_{[1, 25)}(v^{*r}) = \delta_5$ stabilizes at coefficient $1$ after step $1$.

- **Mixed $M$-th power $(\delta_1 + v)^{*M}$**: Eq. (1.3) yields $\pi_{[1, 25)}((\delta_1 + v)^{*M}) = \delta_1 + \binom{M}{1}\delta_5 = \delta_1 + M\delta_5$, whose coefficient at $n=5$ is $M$ at step $M$. For instance, $M=1,4,100$ gives $1,4,100$, respectively. The growth is linear.

*(Terminology note)*: Whenever subsequent chapters refer to the number of "multiplicative paths" or "trajectories" at integer scale $n$, this means precisely the multiplicity of ordered factor sequences $(d_1, \dots, d_M)$ with product $n$.

---

<a id="het-vol00-q2"></a>
## Section 2. Question II (Four Elementary Mixing Channels): How Standard Compact Expressions Retain Zero-Step Components (Theorem 0.1)

The table below lists four elementary algebraic settings in which standard compact notation combines a zero-step or diagonal component with a cross-step component.

In the first row of the table below, $\sum_{n=1}^N a_n n^{-s}$ denotes a formal linear combination of **formal multiplicative basis monomials** $\{n^{-s}\}_{n \ge 1}$ multiplied by $a^{-s} \cdot b^{-s} = (ab)^{-s}$ with formal identity $1^{-s} = 1$ (isomorphic to $\delta_a * \delta_b = \delta_{ab}$, and not evaluated numerically at a complex scalar $s$).

The combinatorial interpretation of binomial coefficients [10] explains the multiplicity. A single advance can occupy any one of the available steps, with the identity at every other step. The endpoint stays fixed while the number of ordered paths to it grows.

In the fourth row of the table below we add the same offset $m\mathbf{1}_d$ to two zero-mean vectors $z_q,z_k\in\mathbb F^d$, where $m=m_\ell$ is the common-mode amplitude.

| Elementary Channel | Elementary Carrier Space | Zero-Step / Diagonal Subspace $\mathcal{V}_{\Delta m=0}$ | Cross-Step Idempotent Projector $\mathcal{Q}_{\Delta m\ge 1}$ | Effect of Compact Unseparated Notation |
| :---: | :--- | :--- | :--- | :--- |
| **Channel I** | Formal monomial sums $\bigoplus_{n \ge 1} \mathbb{F} n^{-s}$ (formal unit $1^{-s} = 1$) | Unit-monomial line $\mathbb{F} \cdot 1^{-s}$ | Unit-removal projector $\sum_{n \ge 1} a_n n^{-s} \mapsto \sum_{n \ge 2} a_n n^{-s}$ | Retaining a nonzero $a_1 1^{-s}$ inside $\sum_{n \ge 1} a_n n^{-s}$ prevents high product powers from vanishing at $n = 1$ |
| **Channel II** | Quadratic forms $\{Q_A(u) = u^{\mathsf{T}} A u : A^{\mathsf{T}} = A\}$ on $\mathbb{F}^N$ | Diagonal subspace $\{Q_{\operatorname{diag}(A)}\}$ | Off-diagonal projector $Q_A \mapsto Q_{A - \operatorname{diag}(A)} = 2\sum_{i < j} A_{ij} u_i u_j$ | Subtracting $Q_{\operatorname{diag}(A)}$ removes $\sum_{i=1}^N A_{ii} u_i^2$ (for $A = \mathbf{1}_N \mathbf{1}_N^{\mathsf{T}}$ with $A_{ii} = 1$, $(\sum_{i=1}^N u_i)^2 = \sum_{i=1}^N u_i^2 + 2\sum_{i < j} u_i u_j$) |
| **Channel III** | Baseline-increment pairs $(c_0, \{\Delta f_k\}_{k \ge 1}) \in \mathbb{F} \oplus \mathbb{F}^{\mathbb{N}_{\ge 1}}$ | Constant baseline line $\mathbb{F} \oplus \{0\}$ | Baseline-removal endomorphism $(c_0, \{\Delta f_k\}) \mapsto (0, \{\Delta f_k\})$ | Summing $a_k = c_0 + \Delta f_k$ adds $N c_0$. For real $H_A>H_B>0$ and $C_0>0$, adding the same baseline puts $(H_A + C_0)/(H_B + C_0)$ below $H_A/H_B$ |
| **Channel IV** | Multichannel vector space $\mathbb{F}^d$ ($d \ge 2$) | Common-offset line $\operatorname{span}\{\mathbf{1}_d\}$ | Mean-centering matrix $C_d = I_d - \frac{1}{d}\mathbf{1}_d \mathbf{1}_d^{\mathsf{T}}$ | The offset shifts the bilinear dot product by $+dm^2$ (nonnegative over $\mathbb{R}$) |

*(Correspondence with Section 6)*: In Section 6, Channel I maps to Application A (multiplicative series in number theory), Channel II to the quadratic-operator and stochastic-square subtractions in Applications B and C, Channel III to baseline removal in sums over successive layers, and Channel IV to Application D (channel centering in neural networks).

- **Worked Four-Site Example**: On $u = (1, -1, 1, -1)^{\mathsf{T}}$, the off-diagonal cross-product sum is $S_{\mathrm{off}} = 2(-1 + 1 - 1 - 1 + 1 - 1) = -4$, whereas $(\sum_{i=1}^4 u_i)^2 = 0$ includes the diagonal sum $S_{\mathrm{diag}} = \sum_{i=1}^4 u_i^2 = +4$.

$$
\Bigl(\sum_{i=1}^{N} u_i\Bigr)^2 \;=\; \sum_{i=1}^{N} u_i^2 \;+\; 2 \sum_{1 \le i < j \le N} u_i u_j. \tag{2.1}
$$

We now collect the algebraic identities of Sections 1 and 2 in Theorem 0.1.

<a id="het-vol00-thm01"></a>
### Theorem 0.1 (Direct-Sum Splittings, Shift-Commutator Criterion, Finite-Window Binomial Truncation, and Four-Channel Identities)

Under Definition 0.1, the following hold over any field $\mathbb{F}$ of characteristic zero.

1. **Direct-Sum Decomposition and Finite-Window Binomial Truncation.** Under Eq. (0.1), every $u \in \mathcal{V}$ decomposes uniquely relative to $(q_{\mathrm{step}}, j_{\mathrm{step}})$ as $u = \Pi_{\Delta m = 0}(u) + \mathcal{Q}_{\Delta m \ge 1}(u)$ satisfying Eq. (1.1).

In a unital filtered associative algebra $\mathcal{A}$, if $V_{\ge 1} \in \mathcal{I}_1$, $U_0 \mathcal{I}_{m+1} \subseteq \mathcal{I}_{m+1}$, and $U_0 V_{\ge 1} = V_{\ge 1} U_0$, then Eq. (1.3) holds for every integer $M \ge 1$; in particular, $(u_0 + v)^3 - v^3 = u_0^3 + 3 u_0^2 v + 3 u_0 v^2$ in any commutative ring, and on $W_1 = [1, 25)$ in Section 1 one has $\pi_{[1, 25)}((\delta_1 + \delta_5)^{*M}) = \delta_1 + M \delta_5$.

2. **Shift-Commutator Step-Detection Law.** On $\mathbb{F}^{\mathbb{N}_0}$ with $(E u)_k = u_{k+1}$ and $(M u)_k = k u_k$ (satisfying $E M - M E = E$), Eq. (1.2) holds as an operator identity for every $n \in \mathbb{N}_0$, and $[E^n, M^2] = 0$ in $\operatorname{End}_{\mathbb{F}}(\mathbb{F}^{\mathbb{N}_0})$ if and only if $n = 0$.

3. **Four-Channel Separation Identities.** (i) Formal monomial head separation $\sum_{n=1}^N a_n n^{-s} = a_1 1^{-s} + \sum_{n=2}^N a_n n^{-s}$ (with formal unit $1^{-s} = 1$) and Eq. (2.1) hold identically; (ii) whenever $h_b \neq 0$ and $h_b + c_0 \neq 0$, we have

$$
\frac{h_a + c_0}{h_b + c_0} \;-\; \frac{h_a}{h_b} \;=\; -\frac{c_0(h_a - h_b)}{h_b(h_b + c_0)}; \tag{2.2}
$$

(iii) for every integer $d \ge 2$, every pair of zero-sum vectors $z_q, z_k \in \mathbb{F}^d$ ($\sum_{i=1}^d z_{q,i} = \sum_{i=1}^d z_{k,i} = 0$), and every scalar $m_\ell \in \mathbb{F}$, we have

$$
\sum_{i=1}^{d}(z_{q,i} + m_\ell)(z_{k,i} + m_\ell) \;-\; \sum_{i=1}^{d} z_{q,i} z_{k,i} \;=\; d\, m_\ell^2. \tag{2.3}
$$

**Proof.**

1. From $q_{\mathrm{step}} \circ j_{\mathrm{step}} = I_{\mathcal{S}_{\mathrm{step}}}$, linearity gives $q_{\mathrm{step}}(\Pi_{\Delta m = 0}(u)) = q_{\mathrm{step}}(u) - (q_{\mathrm{step}} \circ j_{\mathrm{step}})(q_{\mathrm{step}}(u)) = 0$, so $\Pi_{\Delta m = 0}(u) \in \ker q_{\mathrm{step}} = \mathcal{V}_{\Delta m = 0}$.

If $w \in \ker q_{\mathrm{step}} \cap \operatorname{im} j_{\mathrm{step}}$, writing $w = j_{\mathrm{step}}(s)$ gives $s = q_{\mathrm{step}}(w) = 0 \implies w = 0$, proving Eq. (1.1).

Since $U_0 V_{\ge 1} = V_{\ge 1} U_0$, $(U_0 + V_{\ge 1})^M = \sum_{r=0}^M \binom{M}{r} U_0^{M-r} V_{\ge 1}^r$; for $r > m$, $V_{\ge 1}^r \in \mathcal{I}_r \subseteq \mathcal{I}_{m+1}$ and $U_0 \mathcal{I}_{m+1} \subseteq \mathcal{I}_{m+1}$ imply $U_0^{M-r} V_{\ge 1}^r \in \mathcal{I}_{m+1} = \ker \pi_{W_m}$, proving Eq. (1.3), and on $W_1 = [1, 25)$ all powers $\delta_5^{*r} = \delta_{5^r}$ with $r \ge 2$ vanish under $\pi_{[1, 25)}$.

2. From $E M - M E = E$, i.e., $E M = (M + I) E$, right-multiplying by $M$ gives $E M^2 = (M + I) E M = (M + I)^2 E = (M^2 + 2M + I) E$.

Inducting on $n \in \mathbb{N}_0$ via left multiplication by $E$ yields $E^{n+1} M^2 = \bigl((M^2 + 2M + I) + 2n(M + I) + n^2 I\bigr) E^{n+1} = \bigl(M^2 + 2(n + 1) M + (n + 1)^2 I\bigr) E^{n+1}$, proving Eq. (1.2).

If $n = 0$, $[I, M^2] = 0$; conversely, evaluating $[E^n, M^2]$ on the constant sequence $\mathbf{1} = (1, 1, \dots) \in \mathbb{F}^{\mathbb{N}_0}$ at coordinate $k = 0$ gives $\bigl([E^n, M^2]\mathbf{1}\bigr)_0 = (2n \cdot 0 + n^2) \cdot 1 = n^2$, which vanishes in $\operatorname{char}(\mathbb{F}) = 0$ only when $n = 0$.

3. Identity (2.1) follows by induction on $N$ from $(\sum_{i=1}^{N-1} u_i + u_N)^2 = (\sum_{i=1}^{N-1} u_i)^2 + u_N^2 + 2\sum_{i=1}^{N-1} u_i u_N$; Eq. (2.2) follows by placing both fractions over $h_b(h_b + c_0) \neq 0$.

For Eq. (2.3), expanding $(z_{q,i} + m_\ell)(z_{k,i} + m_\ell) = z_{q,i} z_{k,i} + m_\ell z_{q,i} + m_\ell z_{k,i} + m_\ell^2$ and summing over $i = 1, \dots, d$ eliminates both linear cross sums by $\sum_i z_{q,i} = \sum_i z_{k,i} = 0$, leaving $d m_\ell^2$. $\square$

**Counterexample 0.1 (A Constant Offset in a Telescoping Sum).** For $a_k = c_0 + (f_{k+1} - f_k)$ ($k = 1, \dots, 5$) with $c_0 = 2$, $f_1 = -6$, and $f_6 = -1$, the target boundary displacement is $f_6 - f_1 = +5$.

Subtracting the baseline $c_0 = 2$ at each step recovers $\sum_{k=1}^5 (a_k - c_0) = +5$.

The unadjusted sum is $\sum_{k=1}^5 a_k=5c_0+f_6-f_1=15$, exceeding the net displacement by $10$.

---

<a id="het-vol00-q3"></a>
## Section 3. Question III (Identifiability from a Single Observation): Nonidentifiability of Additive Components vs. Projection on Known Subspaces (Theorem 0.2)

Darouach [5] studied how to recover a prescribed functional of the state from the outputs of a linear system. A single additive observation already gives the sum. How much freedom remains in the baseline and in the increment?

### 3.1 Full-Vector Subspace Projection vs. Single-Beat Additive Observation: Opposite Perturbations and the Anti-Diagonal Nullspace

Suppose we wish to recover a stationary component $c_0$ or an increment $\delta_1$ from observations.

Two fundamentally different observation models must be distinguished by specifying both the observation map $H$ and the target map $B$.

In the **full-vector subspace model**, the observer measures the entire vector $x \in \mathbb{F}^d$ ($H = I_d$), and the two components are constrained a priori to complementary subspaces $\mathbb{F}^d = \operatorname{span}\{\mathbf{1}_d\} \oplus \ker(\mathbf{1}_d^{\mathsf{T}})$, so $x = \bar{x}\mathbf{1}_d + z$ with $\mathbf{1}_d^{\mathsf{T}} z = 0$.

For the centered target $B_{\mathrm{cent}}(x) = C_d x = z$, full observation $H = I_d$ has zero deficit rank $\nu(I_d, C_d) = 0$ and recovers $z = C_d x$ directly (note that if one instead observed *only* the centered output $H = C_d$, then $\ker C_d = \operatorname{span}\{\mathbf{1}_d\}$ would leave the mean target $\Pi_{\Delta m = 0}^{(d)}$ unidentifiable with $\nu(C_d, \Pi_{\Delta m = 0}^{(d)}) = 1$). We can also read $a_1$ from the coefficient list.

In the **restricted single-beat additive model**, by contrast, the state consists of **two unrestricted unknown vectors** $(c_0, \delta_1)^{\mathsf{T}} \in \mathcal{X}_{\mathrm{dyn},d} = \mathbb{F}^d \oplus \mathbb{F}^d$ ($2d$ degrees of freedom), while the sensor records only their $d$-dimensional sum.

$$
\Pi_{\mathrm{static}} : \mathbb{F}^d \oplus \mathbb{F}^d \longrightarrow \mathbb{F}^d, \qquad \Pi_{\mathrm{static}}(c_0, \delta_1) \;:=\; c_0 + \delta_1 \;=\; \begin{pmatrix} I_d & I_d \end{pmatrix} \begin{pmatrix} c_0 \\ \delta_1 \end{pmatrix}. \tag{3.1}
$$

For $d = 1$, $(c_0, \delta_1) = (7, 3)$ and $(12, -2)$ both give $7 + 3 = 12 + (-2) = 10$.

Shannon [1] studied how a receiver can distinguish messages. Here even perfect transmission delivers the same number, 10, in both cases. The distinction between the two inputs disappears when the sum is formed.

For every $c \in \mathbb{F}^d \setminus \{0\}$, the perturbation $(+c, -c)^{\mathsf{T}}$ leaves the sum unchanged, since $(c_0 + c) + (\delta_1 - c) = c_0 + \delta_1$. These perturbations span the **anti-diagonal nullspace** $\ker \Pi_{\mathrm{static}}$ and are invisible to a single observation of the sum.

Because $(0, 0)^{\mathsf{T}}$ and $(c, -c)^{\mathsf{T}}$ ($c \neq 0$) produce the identical observation $0 \in \mathbb{F}^d$ while having distinct first components $0 \neq c$, no function $F : \mathbb{F}^d \to \mathbb{F}^d$ -- linear or arbitrarily nonlinear -- can satisfy $F(\Pi_{\mathrm{static}}(c_0, \delta_1)) = c_0$ across $\mathbb{F}^d \oplus \mathbb{F}^d$.

Montanari et al. [6] test target observability in networks by asking whether the observation row space contains the target rows. Here the opposite shifts exhibit two inputs witnessing failure of that test. The same pair also rules out nonlinear reconstruction.

<a id="het-vol00-thm02"></a>
### Theorem 0.2 (Nonidentifiability from a Single Sum on a Two-Component Direct-Sum Space and Idempotent Complement Projections on Split Spaces)

1. **Anti-Diagonal Nullspace and Nonlinear Nonidentifiability.** Over any field $\mathbb{F}$ of characteristic zero and any $d \ge 1$, every $c \in \mathbb{F}^d \setminus \{0\}$ defines $\delta_{\mathrm{loop}}(c) := (+c, -c)^{\mathsf{T}} \neq 0$ satisfying $\Pi_{\mathrm{static}}(c_0 + c,\, \delta_1 - c) = \Pi_{\mathrm{static}}(c_0, \delta_1)$.

The nullspace $\ker \Pi_{\mathrm{static}} = \{(c, -c)^{\mathsf{T}} : c \in \mathbb{F}^d\}$ has dimension $d \ge 1$, and relative to $B_{\mathrm{zero}}(c_0, \delta_1) = c_0$ and $B_{\mathrm{step}}(c_0, \delta_1) = \delta_1$ one has

$$
\nu\bigl(\Pi_{\mathrm{static}},\, B_{\mathrm{zero}}\bigr) \;=\; \nu\bigl(\Pi_{\mathrm{static}},\, B_{\mathrm{step}}\bigr) \;=\; d \;\ge\; 1, \qquad \mathcal{E}(\Pi_{\mathrm{static}}) \;\not\subseteq\; \mathcal{E}(B_{\mathrm{zero}}). \tag{3.2}
$$

Consequently, no map $F : \mathbb{F}^d \to \mathbb{F}^d$ (linear or nonlinear) satisfies $B_{\mathrm{zero}} = F \circ \Pi_{\mathrm{static}}$ or $B_{\mathrm{step}} = F \circ \Pi_{\mathrm{static}}$.

2. **Idempotent Complement Law $\mathcal{Q}_{\Delta m \ge 1} = I - \Pi_{\Delta m = 0}$ on Fully Observed Split Spaces.** Conversely, let $\mathcal{V}$ be a fully observed vector space equipped with a fixed $\mathbb{F}$-linear splitting pair $(q_{\mathrm{step}}, j_{\mathrm{step}})$ as in Eq. (0.1).

Then the projectors $\Pi_{\Delta m = 0}$ and $\mathcal{Q}_{\Delta m \ge 1} = I_{\mathcal{V}} - \Pi_{\Delta m = 0}$ satisfy $\Pi_{\Delta m = 0}^2 = \Pi_{\Delta m = 0}$, $\mathcal{Q}_{\Delta m \ge 1}^2 = \mathcal{Q}_{\Delta m \ge 1}$, and $\ker \mathcal{Q}_{\Delta m \ge 1} = \mathcal{V}_{\Delta m = 0}$.

In particular, on $\mathbb{F}^d = \operatorname{span}\{\mathbf{1}_d\} \oplus \ker(\mathbf{1}_d^{\mathsf{T}})$ ($d \ge 2$), $C_d x = \bigl(I_d - \frac{1}{d}\mathbf{1}_d \mathbf{1}_d^{\mathsf{T}}\bigr)x$ realizes $\mathcal{Q}_{\Delta m \ge 1}^{(d)}(x)$ with $\nu(I_d, C_d) = 0$.

(*Note*: See Theorem 0.2 (continued) in Section 6 for the applications of part 2 to quantum field theory, stochastic analysis, analytic number theory, and multichannel feature spaces, with proofs.)

**Proof.**

1. Solving $c_0 + \delta_1 = 0 \iff \delta_1 = -c_0$ gives $\ker \Pi_{\mathrm{static}} = \{(c, -c)^{\mathsf{T}} : c \in \mathbb{F}^d\}$, so $B_{\mathrm{zero}}(\ker \Pi_{\mathrm{static}}) = \mathbb{F}^d$ and $B_{\mathrm{step}}(\ker \Pi_{\mathrm{static}}) = \mathbb{F}^d$ both have dimension $d \ge 1$, proving Eq. (3.2).

For any $c \in \mathbb{F}^d \setminus \{0\}$, $x = (0, 0)^{\mathsf{T}}$ and $x' = (c, -c)^{\mathsf{T}}$ satisfy $\Pi_{\mathrm{static}}(x) = 0 = \Pi_{\mathrm{static}}(x')$, whereas $B_{\mathrm{zero}}(x) = 0 \neq c = B_{\mathrm{zero}}(x')$ (and $B_{\mathrm{step}}(x) = 0 \neq -c = B_{\mathrm{step}}(x')$); any $F$ with $B_{\mathrm{zero}} = F \circ \Pi_{\mathrm{static}}$ would give $0 = F(0) = c \neq 0$, a contradiction.

2. From $q_{\mathrm{step}} \circ j_{\mathrm{step}} = I_{\mathcal{S}_{\mathrm{step}}}$, we have $\mathcal{Q}_{\Delta m \ge 1}^2 = j_{\mathrm{step}}(q_{\mathrm{step}} \circ j_{\mathrm{step}}) q_{\mathrm{step}} = \mathcal{Q}_{\Delta m \ge 1}$.

Hence $\Pi_{\Delta m = 0} = I_{\mathcal{V}} - \mathcal{Q}_{\Delta m \ge 1}$ satisfies $\Pi_{\Delta m = 0}^2 = \Pi_{\Delta m = 0}$ and $\ker \mathcal{Q}_{\Delta m \ge 1} = \ker q_{\mathrm{step}} = \mathcal{V}_{\Delta m = 0}$.

On $\mathbb{F}^d$, $\mathbf{1}_d^{\mathsf{T}} \mathbf{1}_d = d$ implies $\bigl(\frac{1}{d}\mathbf{1}_d \mathbf{1}_d^{\mathsf{T}}\bigr)^2 = \frac{1}{d}\mathbf{1}_d \mathbf{1}_d^{\mathsf{T}}$ and $C_d^2 = C_d$ with $C_d \mathbf{1}_d = 0$. $\square$

**Counterexample 0.2 (Coincident Multipliers $\Delta m = 0$ Make Two-Step Observation Singular).** Consider $H_{1,\, 1 + \Delta m}(c_0, \delta_1) := (c_0 + \delta_1,\, c_0 + (1 + \Delta m)\delta_1)^{\mathsf{T}}$.

When $\Delta m = 1$ ($d = 1$), $\det H_{1, 2} = +1$ and $(y_1, y_2) = (10, 13)$ uniquely determines $(c_0, \delta_1) = (2y_1 - y_2,\, y_2 - y_1) = (7, 3)$.

When $\Delta m=0$, both observations have the same multiplier. The determinant vanishes and $\nu(H_{1,1},B_{\mathrm{zero}})$ rises from $0$ to $d$. For $d=1$, the states $(0,10)$, $(7,3)$, and $(12,-2)$ all give $(10,10)$.

### 3.2 Related Subtraction Procedures Across Different Fields

Theorem 0.2 gives a common observation criterion for these subtraction procedures. Section 6 examines four applications and proves Corollary 0.1.

A single reading $c_0+\delta_1=y$ is the same for every pair on that fiber. Different target values on the fiber already show that more information is needed. Repeated summation, squaring or composition across layers can amplify the effect of the baseline.

The geometric approach of Wonham [4] directs attention to the unobservable directions. Zhang, Fernando, and Darouach [7] measure the information added by the target rows through a rank difference. Here that difference is the dimension of the image of the observation nullspace under the target map.

---

<a id="het-vol00-q4"></a>
## Section 4. Question IV (Effects of Retaining Baseline Terms): Four Quantitative Distortions and Rational $L D L^{\mathsf{T}}$ Positivity (Theorem 0.3)

We next quantify four distortions that arise when zero-step or diagonal terms are retained across $N$ steps or $L$ layers, or when termwise absolute-value bounds are applied before alternating sign cancellation.

### 4.1 Distortion I: Linear Baseline Drift in Telescoping Sums

To determine the net boundary displacement $S_{\mathrm{pure}}(N) := \sum_{k=1}^N (f_{k+1} - f_k) = f_{N+1} - f_1$ when $\lim_{k \to \infty} f_k = f_\infty \in \mathbb{R}$, note that all intermediate values $f_2, \dots, f_N$ cancel pairwise and $S_{\mathrm{pure}}(N)$ converges to $f_\infty - f_1$.

When each step reading includes a constant baseline $c_0$, namely $a_k = c_0 + (f_{k+1} - f_k)$, direct summation across $N$ steps yields

$$
S_{\mathrm{flat}}(N) \;:=\; \sum_{k=1}^{N} a_k \;=\; N c_0 \;+\; (f_{N+1} - f_1) \;=\; N c_0 \;+\; S_{\mathrm{pure}}(N). \tag{4.1}
$$

Whenever $c_0 \neq 0$, the term $N c_0$ grows linearly and drives $|S_{\mathrm{flat}}(N)| \to +\infty$ over $\mathbb{R}$ (in the recurrence formulation of Theorem 0.3(1) below, $f_0$ denotes an optional initial offset added to $S_{\mathrm{flat}}(0)$, with $f_0 = 0$ matching Eq. (4.1)).

The table illustrates this drift with $c_0=2$ and $f_k=-6/k$. Since $f_k\to0$, the net displacement tends to $0-(-6)=6$.

| Step Count $N$ | Endpoint Potential $f_{N+1} = -\frac{6}{N+1}$ | Pure Net Displacement $S_{\mathrm{pure}}(N)$ | Unadjusted Sum $S_{\mathrm{flat}}(N) = 2N + S_{\mathrm{pure}}(N)$ | Cumulative Baseline Drift $+2N$ |
| :---: | :---: | :---: | :---: | :---: |
| $N = 1$ | $-3$ | $+3$ | $5$ | $+2$ |
| $N = 5$ | $-1$ | $+5$ | $15$ | $+10$ |
| $N = 999$ | $-0.006$ | $+5.994$ | $2003.994$ | $+1998$ |
| $N \to \infty$ | $0$ | $+6$ (limiting displacement) | $+\infty$ (linear divergence from baseline) | $+\infty$ |

### 4.2 Distortion II: Growth of the Diagonal Expectation and Loss of Sharpness Under Termwise Absolute-Value Bounds

On a real probability space $(\Omega, \mathcal{F}, \mathbb{P})$, let $\{\xi_i\}_{i \ge 1}$ be an infinite sequence of mutually independent random variables with $\mathbb{E}[\xi_i] = 0$ and common variance $\mathbb{E}[\xi_i^2] = \sigma_0^2 > 0$ (for example, an independent **Rademacher sequence** in which each $\xi_i$ takes values $+1$ and $-1$ with probability $\frac{1}{2}$ each, so $\sigma_0^2 = 1$).

For $N \ge 2$, our goal is to measure the per-site nearest-neighbor cross-correlation $Q_N^{\mathrm{off}} / N$ and prove that it converges in mean square to $0$ as $N \to \infty$, when the local quadratic sum over $1\le i,j\le N$ with $|i-j|\le1$ decomposes as

$$
Q_N \;:=\; \sum_{|i - j| \le 1} \xi_i \xi_j \;=\; \underbrace{\sum_{i=1}^{N} \xi_i^2}_{Q_N^{\mathrm{diag}}\ (\Delta k = 0)} \;+\; \underbrace{2 \sum_{i=1}^{N-1} \xi_i \xi_{i+1}}_{Q_N^{\mathrm{off}}\ (\Delta k = 1)}. \tag{4.2}
$$

By independence and zero mean, $\mathbb{E}[Q_N^{\mathrm{off}}] = 0$ and $\operatorname{Var}(Q_N^{\mathrm{off}}) = 4(N - 1)\sigma_0^4$, so $\mathbb{E}[(Q_N^{\mathrm{off}} / N)^2] = \frac{4(N - 1)}{N^2}\sigma_0^4 \to 0$ as $N \to \infty$ (root-mean-square decay $\frac{2\sqrt{N - 1}}{N}\sigma_0^2 = O(N^{-1/2}) \to 0$).

By the product rule for moments of independent variables [12], even two distinct edges sharing an endpoint leave a factor of mean zero that occurs only once. Thus only repeated edges contribute to the finite-sample variance. The limit uses the moment assumptions on every prefix of the same sequence.

Retaining the nonnegative diagonal sum $Q_N^{\mathrm{diag}} = \sum_{i=1}^N \xi_i^2$, however, shifts the expectation to $\mathbb{E}[Q_N] = N\sigma_0^2 \to +\infty$ and $\mathbb{E}[Q_N / N] = \sigma_0^2 > 0$. For Rademacher variables $\xi_i \in \{\pm 1\}$, $Q_N^{\mathrm{diag}} \equiv N$ has zero variance, yet its positive mean $N$ still diverges linearly.

Second, even after removing $Q_N^{\mathrm{diag}}$, bounding $Q_N^{\mathrm{off}}$ term by term via $2|\xi_i \xi_{i+1}| \le \xi_i^2 + \xi_{i+1}^2$ places $Q_N^{\mathrm{off}}$ inside $[L_{\mathrm{low}}(N), U_{\mathrm{up}}(N)] := [-2\sum_{i=1}^N \xi_i^2,\, +2\sum_{i=1}^N \xi_i^2]$.

Taking absolute values termwise discards alternating sign cancellations and reintroduces the diagonal squares into the bound, leaving a constant per-site expected width $4\sigma_0^2 > 0$ that cannot establish $Q_N^{\mathrm{off}} / N \to 0$.

$$
W_{\mathrm{squeeze}}(N) \;:=\; \mathbb{E}\bigl[U_{\mathrm{up}}(N) - L_{\mathrm{low}}(N)\bigr] \;=\; 4N\sigma_0^2 \;\longrightarrow\; +\infty, \qquad \mathbb{E}\Bigl[\frac{U_{\mathrm{up}}(N) - L_{\mathrm{low}}(N)}{N}\Bigr] \;=\; 4\sigma_0^2 \;>\; 0. \tag{4.3}
$$

### 4.3 Distortion III: Negative Bias in Horizon-Efficiency Ratios and Rational $L D L^{\mathsf{T}}$ Completion of Squares

First, when two positive channel gains satisfy $H_A(m) > H_B(m) > 0$ and a common positive baseline $C_0 > 0$ is retained in both numerator and denominator, the apparent ratio $\tilde{\rho}(m) := \frac{H_A(m) + C_0}{H_B(m) + C_0}$ underestimates the true **horizon-efficiency ratio** $\rho(m) := \frac{H_A(m)}{H_B(m)}$.

$$
\tilde{\rho}(m) - \rho(m) \;=\; -\frac{C_0\bigl(H_A(m) - H_B(m)\bigr)}{H_B(m)\bigl(H_B(m) + C_0\bigr)} \;<\; 0, \qquad \lim_{C_0\to+\infty}\tilde{\rho}(m) \;=\; 1 \tag{4.4}
$$

(for $H_A(2) = 16$, $H_B(2) = 4$, and $C_0 = 60$, the ratio drops from $4.00$ to $\frac{19}{16} = 1.1875$).

Second, after removing the baseline, consider the five-dimensional two-scale symmetric rational matrix with block sizes $1 \oplus 2 \oplus 2$, $Q_{\mathrm{strip}} = \operatorname{diag}\bigl(3,\, \bigl(\begin{smallmatrix} 9 & -3 \\ -3 & 2 \end{smallmatrix}\bigr),\, \bigl(\begin{smallmatrix} 16 & -4 \\ -4 & 3 \end{smallmatrix}\bigr)\bigr)$.

This matrix combines one single-coordinate mode with two coupled $2 \times 2$ blocks and has positive leading principal minors $(3, 27, 27, 432, 864)$.

The pivots of symmetric elimination [13] serve two purposes here. Each pivot weights a completed square, and each successive product of pivots gives the corresponding leading principal minor. Both checks use only rational arithmetic.

Completing squares block by block -- $9v_2^2 - 6v_2 v_3 + 2v_3^2 = 9(v_2 - \frac{1}{3}v_3)^2 + v_3^2$ and $16v_4^2 - 8v_4 v_5 + 3v_5^2 = 16(v_4 - \frac{1}{4}v_5)^2 + 2v_5^2$ -- gives the exact rational identity

$$
v^{\mathsf{T}} Q_{\mathrm{strip}} v \;=\; 3 v_1^2 \;+\; 9\Bigl(v_2 - \frac{1}{3}v_3\Bigr)^2 \;+\; v_3^2 \;+\; 16\Bigl(v_4 - \frac{1}{4}v_5\Bigr)^2 \;+\; 2 v_5^2 \;\ge\; 0 \qquad (v \in \mathbb{R}^5). \tag{4.5}
$$

In matrix form, Eq. (4.5) is the unique unit lower-triangular rational factorization $Q_{\mathrm{strip}} = L D L^{\mathsf{T}}$ with $D = \operatorname{diag}(3, 9, 1, 16, 2) > 0$, $L_{32} = -\frac{1}{3}$, $L_{54} = -\frac{1}{4}$, and $\det Q_{\mathrm{strip}} = 3 \times 9 \times 1 \times 16 \times 2 = 864 > 0$.

### 4.4 Distortion IV: Effects of Common Offsets on Inner Products and Angles, and Invariance of the Zero-Mean Subspace

For zero-sum vectors $z_{q,i}, z_{k,j} \in \mathbb{F}^d$ ($\mathbf{1}_d^{\mathsf{T}} z_{q,i} = \mathbf{1}_d^{\mathsf{T}} z_{k,j} = 0$), adding common offsets $M^q_{L,i}\mathbf{1}_d$ and $M^k_{L,j}\mathbf{1}_d$ yields $q_{L,i} = z_{q,i} + M^q_{L,i}\mathbf{1}_d$ and $k_{L,j} = z_{k,j} + M^k_{L,j}\mathbf{1}_d$.

The zero-sum vectors are orthogonal to $\mathbf{1}_d$, so the inner product becomes

$$
\langle q_{L,i}, k_{L,j} \rangle = \langle z_{q,i}, z_{k,j} \rangle + d M^q_{L,i} M^k_{L,j}
$$

Fix nonzero real zero-sum vectors $z=z_{q,i},w=z_{k,j}$ and write $a=M^q_{L,i},b=M^k_{L,j}$. The shifted cosine is $\frac{\langle z,w\rangle+dab}{\sqrt{(\lVert z\rVert^2+da^2)(\lVert w\rVert^2+db^2)}}$. If both offsets grow without bound in absolute value and their product eventually has a fixed sign, the cosine tends to that sign.

Higham [14] distinguishes perturbations of the data from errors in the computation. We can therefore set rounding aside and ask how a common offset alone can make two directions appear nearly parallel, even with exact inner products and norms.

In our $\mathbb{R}^4$ example $z_q = (2, -2, 1, -1)^{\mathsf{T}}$ and $z_k = (1, -1, 2, -2)^{\mathsf{T}}$ (inner product $8$, cosine $0.80$), $M^q_{5,i} = M^k_{5,j} = 15$ shifts the inner product to $908$ and the cosine to $\frac{908}{910} \approx 0.9978$ (the effect of heterogeneous $+d M^q_{L,i} M^k_{L,j}$ on normalized exponential weights is examined in Section 6.4, Application D).

Conversely, applying $C_4$ at the input places the state inside the zero-sum subspace $\ker(\mathbf{1}_4^{\mathsf{T}})$.

Theorem 0.3(4) below proves that **every finite ordered composition (noncommutative mixed word) $P_w = P_{i_L} \circ \cdots \circ P_{i_1}$** of cyclic channel shifts, balanced differences, isotropic mean mixing, and biased recentering **preserves the zero-mean subspace $\ker(\mathbf{1}_4^{\mathsf{T}})$** ($\mathbf{1}_4^{\mathsf{T}} P_w(z(0)) \equiv 0$, preventing common-mode offsets from re-entering).

Preserving Euclidean norms and angles also requires each layer to act orthogonally on the zero-mean subspace. For example, isotropic mean mixing $P_{\mathrm{iso}}(z)=(1-\alpha)z+\frac{\alpha}{4}(\mathbf{1}_4^{\mathsf{T}}z)\mathbf{1}_4$ scales this subspace by $1-\alpha$ and fails to preserve norms when $\alpha\notin\{0,2\}$.

<a id="het-vol00-thm03"></a>
### Theorem 0.3 (Baseline Drift, Off-Diagonal Variance, Rational $L D L^{\mathsf{T}}$ Uniqueness and Positivity, and Zero-Mean Subspace Invariance)

1. **Synchronized Baseline-Drift Invariant.** Over $\mathbb{F}$, let $S_{\mathrm{flat}}(0)=f_0$ and $S_{\mathrm{pure}}(0)=0$. Their respective increments at step $n+1$ are $c_0+\Delta f_{n+1}$ and $\Delta f_{n+1}$. The companion sequence $D(n)$ records the drift after $n$ layers, starting at an arbitrary $D(0)$ with fixed increment $c_{\mathrm{layer}}$ per layer, so $D(n+1)=D(n)+c_{\mathrm{layer}}$.

These recurrences satisfy $c_{\mathrm{layer}}(S_{\mathrm{flat}}(n) - S_{\mathrm{pure}}(n) - f_0) - c_0(D(n) - D(0)) \equiv 0$ for all $n \in \mathbb{N}_0$.

Over $\mathbb{R}$, Eq. (4.1) takes $f_0=0$ and $\Delta f_k=f_{k+1}-f_k$. If $\lim_{k \to \infty} f_k = f_\infty \in \mathbb{R}$ and $c_0 \neq 0$, one has $\lim_{N \to \infty} |S_{\mathrm{flat}}(N)| = +\infty$.

2. **Nearest-Neighbor Off-Diagonal Variance and Moment Conditions.** On $(\Omega, \mathcal{F}, \mathbb{P})$, let $\{\xi_i\}_{i \ge 1}$ be mutually independent real random variables with $\mathbb{E}[\xi_i] = 0$ and $\mathbb{E}[\xi_i^2] = \sigma_0^2 > 0$ (requiring no finite individual fourth moments).

More generally, for a given $N \ge 2$ (or for all $N \ge 2$ along $\{\xi_i\}_{i \ge 1}$), assume $\mathbb{E}[\xi_i] = 0$, $\mathbb{E}[\xi_i^2] = \sigma_0^2$ ($1 \le i \le N$), $\mathbb{E}[\xi_i \xi_{i+1}] = 0$ ($1 \le i \le N - 1$), $\mathbb{E}[\xi_i \xi_{i+1} \xi_j \xi_{j+1}] = 0$ for all $1 \le i \neq j \le N - 1$, and $\mathbb{E}[\xi_i^2 \xi_{i+1}^2] = \sigma_0^4$ ($1 \le i \le N - 1$).

Then $\mathbb{E}[Q_N^{\mathrm{off}}] = 0$ and $\operatorname{Var}(Q_N^{\mathrm{off}}) = 4(N - 1)\sigma_0^4$. If these conditions hold along the same sequence for every $N\ge2$ with a common $\sigma_0^2>0$, then $\lim_{N \to \infty} \mathbb{E}[(Q_N^{\mathrm{off}} / N)^2] = 0$, whereas $\mathbb{E}[Q_N] = N\sigma_0^2 \to +\infty$ and $W_{\mathrm{squeeze}}(N) = 4N\sigma_0^2 \to +\infty$.

*(Shared-Bernoulli counterexample)*: Let $U$ take values $0$ and $1$ with probability $\frac{1}{2}$ each ($\mathrm{Bernoulli}(\frac{1}{2})$), independent of a sequence $\{\varepsilon_i\}_{i \ge 1}$ of independent Rademacher signs ($\mathbb{P}(\varepsilon_i = +1) = \mathbb{P}(\varepsilon_i = -1) = \frac{1}{2}$), and set $\xi_i := \sqrt{2}\sigma_0 U \varepsilon_i$.

Then $\mathbb{E}[\xi_i] = 0$, $\mathbb{E}[\xi_i^2] = \sigma_0^2$, $\mathbb{E}[\xi_i \xi_{i+1}] = 0$, and $\mathbb{E}[\xi_i \xi_{i+1} \xi_j \xi_{j+1}] = 0$ ($i \neq j$) all hold, yet $\mathbb{E}[\xi_i^2 \xi_{i+1}^2] = 4\sigma_0^4 \mathbb{E}[U^4] = 2\sigma_0^4 \neq \sigma_0^4$, doubling the variance to $8(N - 1)\sigma_0^4 \neq 4(N - 1)\sigma_0^4$.

3. **Ratio Bias and Unique Rational $L D L^{\mathsf{T}}$ Factorization of $Q_{\mathrm{strip}}$.** Over $\mathbb{Q} \subset \mathbb{R}$, $H_A(m) > H_B(m) > 0$ and $C_0 > 0$ imply Eq. (4.4).

Moreover, $Q_{\mathrm{strip}} = L D L^{\mathsf{T}}$ admits a unique unit lower-triangular factorization ($L_{32} = -\frac{1}{3}$, $L_{54} = -\frac{1}{4}$, $D = \operatorname{diag}(3, 9, 1, 16, 2) > 0$, $\det Q_{\mathrm{strip}} = 864$), so $v^{\mathsf{T}} Q_{\mathrm{strip}} v > 0$ for every $v \in \mathbb{R}^5 \setminus \{0\}$.

4. **Zero-Mean Subspace Invariance Under Mixed Layer Words.** On $\mathbb{F}^4$, set $z(0) = 4 C_4(a, b, c, d)^{\mathsf{T}}$ and define cyclic shift $P_{\mathrm{cyc}}(z) = (z_2, z_3, z_4, z_1)$ and cross-channel difference $P_{\mathrm{diff}}(z) = (z_1 + z_2 - z_3, z_3, z_3 + z_4 - z_1, z_1)$.

With isotropic mixing $P_{\mathrm{iso}}(z) = (1 - \alpha)z + \frac{\alpha}{4}(\mathbf{1}_4^{\mathsf{T}} z)\mathbf{1}_4$ and biased recentering $P_{\mathrm{restrip}}(z) = C_4(z + c_b \mathbf{1}_4)$, every finite ordered composition $P_w$ of these four generating operators satisfies $\mathbf{1}_4^{\mathsf{T}} P_w(z(0)) \equiv 0$.

**Proof.**

1. Induction on $n \in \mathbb{N}_0$ gives $S_{\mathrm{flat}}(n) - S_{\mathrm{pure}}(n) - f_0 = n c_0$ and $D(n) - D(0) = n c_{\mathrm{layer}}$, whence cross-multiplication eliminates $n$; over $\mathbb{R}$, $f_{N+1} \to f_\infty$ bounds $|f_{N+1} - f_1|$ uniformly, so $|N c_0 + f_{N+1} - f_1| \ge N|c_0| - |f_{N+1} - f_1| \to +\infty$ for $c_0 \neq 0$.

2. Linearity gives $\mathbb{E}[Q_N^{\mathrm{off}}] = 2\sum_{i=1}^{N-1} \mathbb{E}[\xi_i \xi_{i+1}] = 0$, and squaring gives $(Q_N^{\mathrm{off}})^2 = 4\sum_{i=1}^{N-1} \xi_i^2 \xi_{i+1}^2 + 4\sum_{i \neq j} \xi_i \xi_{i+1} \xi_j \xi_{j+1}$.

Under mutual independence, whenever $i \neq j$ at least one endpoint index ($\min(i, j)$ or $\max(i + 1, j + 1)$) appears once, forcing $\mathbb{E}[\xi_i \xi_{i+1} \xi_j \xi_{j+1}] = 0$, while $\mathbb{E}[\xi_i^2 \xi_{i+1}^2] = \mathbb{E}[\xi_i^2]\mathbb{E}[\xi_{i+1}^2] = \sigma_0^4$.

Under the stated moment equations the same expectation holds directly, yielding $\operatorname{Var}(Q_N^{\mathrm{off}}) = 4(N - 1)\sigma_0^4$ (and if $\operatorname{Var}(Q_N^{\mathrm{off}}) = 4(N - 1)\sigma_0^4$ holds for every $N \ge 2$ under vanishing adjacent-product means and distinct-pair cross moments, differencing in $N$ forces $\mathbb{E}[\xi_{N-1}^2 \xi_N^2] = \sigma_0^4$ for every $N \ge 2$).

Summing $2|\xi_i \xi_{i+1}| \le \xi_i^2 + \xi_{i+1}^2$ over $1 \le i \le N - 1$ gives $|Q_N^{\mathrm{off}}| \le 2\sum_{i=1}^N \xi_i^2$, so the expected width of the resulting two-sided interval is $4N\sigma_0^2$.

3. Setting $c_0 = C_0 > 0$ and $h_a = H_A(m) > H_B(m) = h_b > 0$ in Eq. (2.2) yields Eq. (4.4).

Direct block multiplication verifies $L D L^{\mathsf{T}} = Q_{\mathrm{strip}}$ and Eq. (4.5), and $v^{\mathsf{T}} Q_{\mathrm{strip}} v = 0$ over $\mathbb{R}^5$ forces $v_5 = v_4 = v_3 = v_2 = v_1 = 0$.

For uniqueness, if $L D L^{\mathsf{T}} = \widetilde{L} \widetilde{D} \widetilde{L}^{\mathsf{T}}$ with $L, \widetilde{L}$ unit lower-triangular and $D, \widetilde{D}$ invertible diagonal, then $(\widetilde{L}^{-1} L) D = \widetilde{D} (L^{-1} \widetilde{L})^{\mathsf{T}}$ is both lower- and upper-triangular, hence diagonal.

Since $\widetilde{L}^{-1} L$ has unit diagonal and $D$ is invertible diagonal, $\widetilde{L}^{-1} L = I$ ($L = \widetilde{L}$) and $D = \widetilde{D}$.

4. Let $J(z) := \mathbf{1}_4^{\mathsf{T}} z = z_1 + z_2 + z_3 + z_4$; direct summation gives $J(z(0)) = 0$, $J(P_{\mathrm{restrip}}(z)) = 0$, and $J(P_{\mathrm{cyc}}(z)) = J(P_{\mathrm{diff}}(z)) = J(P_{\mathrm{iso}}(z)) = J(z)$, so induction on word length proves $J(P_w(z(0))) \equiv 0$. $\square$

**Counterexample 0.3 (Omitting Diagonal Subtraction Violates the Cross-Site Accounting Identity).** For $u = (1, -1, 1, -1)^{\mathsf{T}}$, the total square is $S_{\mathrm{diag}}+S_{\mathrm{off}}=4-4=0$. Let $E_{\mathrm{cross}}$ and $R_{\mathrm{pair}}$ be the contributions already counted and still to count. Starting at $(0,-4)$, track $E_{\mathrm{cross}}+R_{\mathrm{pair}}=S_{\mathrm{off}}=-4$.

Subtracting $S_{\mathrm{diag}} = +4$ from total square $0$ sets $(E_{\mathrm{cross},1}, R_{\mathrm{pair},1}) = (-4, 0)$ and preserves $-4 + 0 = -4$.

Recording the total square $0$ as $E_{\mathrm{cross},1}$ and setting $R_{\mathrm{pair},1}=0$ changes the sum from $-4$ to $0$, an error of $+4$.

---

<a id="het-vol00-q5"></a>
## Section 5. How Can We Separate the Increment and Conserve the Total? (Theorem 0.4)

How do we recover a baseline and an increment from measurements? Section 5.1 uses a two-beat inverse and a six-dimensional observation matrix to reduce the deficit rank to zero. Where should we record the separated baseline? Section 5.2 tracks both the net value and the total after each update of a closed system.

### 5.1 Construction I: Two-Beat Multiplier Inversion and a Minimal $6 \times 6$ Spatiotemporal Observation Matrix

Kalman [2] characterized state observability through outputs over time, and Luenberger [3] studied state reconstruction in multivariable systems. We first recover the baseline and increment explicitly from two readings. In the six-dimensional example we then delete each observation row in turn and exhibit a state difference that becomes invisible.

First, for $(c_0, \delta_1)^{\mathsf{T}} \in \mathbb{F}^d \oplus \mathbb{F}^d$ when the baseline $c_0$ is fixed and the two steps share the same single-step increment $\delta_1$, pairing $y_1 = c_0 + \delta_1$ with the second-step reading $y_2 = c_0 + 2\delta_1$ forms a $2 \times 2$ block matrix of determinant $+1$ with integer-entry inverse.

$$
H_{\mathrm{two\text{-}beat}} \;=\; \begin{pmatrix} I_d & I_d \\ I_d & 2I_d \end{pmatrix}, \qquad F_{\mathrm{strip}} \;=\; H_{\mathrm{two\text{-}beat}}^{-1} \;=\; \begin{pmatrix} 2I_d & -I_d \\ -I_d & I_d \end{pmatrix}, \qquad \begin{pmatrix} c_0 \\ \delta_1 \end{pmatrix} \;=\; \begin{pmatrix} 2y_1 - y_2 \\ y_2 - y_1 \end{pmatrix}, \tag{5.1}
$$

reducing the deficit rank relative to $(c_0, \delta_1)^{\mathsf{T}}$ from $\nu = d$ to $\nu = 0$.

Second, consider a $2 \oplus 4$ six-dimensional state $(c_0, \delta_1, x_1, x_2, x_3, x_4)^{\mathsf{T}} \in \mathbb{F}^6$ combining temporal components $(c_0, \delta_1)$ with four spatial channel coordinates $(x_1, x_2, x_3, x_4)$, where spatial sensors measure the total $x_1 + x_2 + x_3 + x_4$ and nearest-neighbor differences $x_1 - x_2$, $x_2 - x_3$, $x_3 - x_4$.

Define the target matrix $B_{\mathrm{joint}} = \operatorname{diag}(I_2, B_{\mathrm{sp},4})$, whose first two rows extract $(c_0, \delta_1)$, whose third row $(0, 0, 1, 1, 1, 1)$ extracts the spatial sum, and whose last three rows extract $4(C_4 x)_{1..3}$ via $(3, -1, -1, -1)$, $(-1, 3, -1, -1)$, and $(-1, -1, 3, -1)$ (fixing $4(C_4 x)_4$ by zero sum).

Pairing the $6 \times 6$ block-diagonal observation matrix $H_{\mathrm{joint}} = \operatorname{diag}(H_{\mathrm{tb},2}, H_{\mathrm{sp},4})$ with the integer reconstruction matrix $F_{\mathrm{joint}}$ gives

$$
H_{\mathrm{joint}} \;=\; \begin{pmatrix}
1 & 1 & 0 & 0 & 0 & 0 \\
1 & 2 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 1 & 1 & 1 \\
0 & 0 & 1 & -1 & 0 & 0 \\
0 & 0 & 0 & 1 & -1 & 0 \\
0 & 0 & 0 & 0 & 1 & -1
\end{pmatrix}, \qquad
F_{\mathrm{joint}} \;=\; \begin{pmatrix}
2 & -1 & 0 & 0 & 0 & 0 \\
-1 & 1 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 & 0 \\
0 & 0 & 0 & 3 & 2 & 1 \\
0 & 0 & 0 & -1 & 2 & 1 \\
0 & 0 & 0 & -1 & -2 & 1
\end{pmatrix}, \tag{5.2}
$$

satisfying $F_{\mathrm{joint}} H_{\mathrm{joint}} = B_{\mathrm{joint}}$ ($\nu = 0$) and $\det H_{\mathrm{joint}} = -4 \neq 0$.

In this set of six observation rows, deleting any row $i \in \{1, \dots, 6\}$ destroys identifiability: the nonzero kernel vector $w^{(i)}$ below lies in $\ker H_{\mathrm{joint}}^{(-i)}$ while $B_{\mathrm{joint}} w^{(i)} \neq 0$, raising the deficit rank to $\nu = 1$.

$$
\begin{aligned}
w^{(1)} &= (8,-4,0,0,0,0)^{\mathsf{T}}, \quad & w^{(2)} &= (-4,4,0,0,0,0)^{\mathsf{T}}, \quad & w^{(3)} &= (0,0,1,1,1,1)^{\mathsf{T}}, \\
w^{(4)} &= (0,0,3,-1,-1,-1)^{\mathsf{T}}, \quad & w^{(5)} &= (0,0,2,2,-2,-2)^{\mathsf{T}}, \quad & w^{(6)} &= (0,0,1,1,1,-3)^{\mathsf{T}}.
\end{aligned} \tag{5.3}
$$

### 5.2 Source Idempotent Stripping and Zero-Drift Baseline Isolation in Closed Conservative Systems

Suppose a total includes a cross-step increment of $12$, a constant baseline of $7$, and a diagonal self-contraction of $4$. Knowing only their sum $23$ leaves the increment undetermined by Theorem 0.2. We assume that the components come from a known decomposition or have been recovered from sufficiently many independent observations.

Write the state of the closed system as

$$
x=(s_{\mathrm{net}},\ell_{\mathrm{rem}},r_{\mathrm{step}},c_{\mathrm{loop}},d_{\mathrm{diag}})
  =(s,\ell,r,c,d)\in\mathbb{F}^5,
\qquad E_{\mathrm{tot}}(x)=s+\ell+r+c+d.
$$

The coordinates record the net value, isolated baseline, pending increment, zero-step constant, and diagonal term, in that order. Each transfer must preserve $E_{\mathrm{tot}}$. Only $r$ may enter the net value. When $c,d$ are cleared, their values go to $\ell$. These requirements give the isolation map $A$ and delivery map $T$.

$$
\begin{aligned}
A(s,\ell,r,c,d)&=(s,\ell+c+d,r,0,0),\\
T(s,\ell,r,c,d)&=(s+r,\ell,0,c,d).
\end{aligned}
$$

Take an initial net value of $100$ and an empty baseline account. The table checks both targets.

| Operation | Five coordinates | Total | Net increase |
|---|---|---|---|
| Initial | $(100,0,12,7,4)$ | $100+0+12+7+4=123$ | $0$ |
| Isolate $A$ | $(100,11,12,0,0)$ | $100+11+12+0+0=123$ | $0$ |
| Deliver $T$ | $(112,11,0,0,0)$ | $112+11+0+0+0=123$ | $12$ |

Simply clearing $c,d$ reduces the total to $112$ at the first operation, a drift of $-11$. Crediting both terms to $s$ keeps the total at $123$, yet the final net value is then $123$ against a target of $112$. This is why one must also check where the baseline goes.

Bennett [15] examined logical reversibility in terms of recovering an earlier state from a later one. Here the total is conserved, but the baseline account records only the sum of two transfers. Its balance of 11 alone cannot recover the original split into 7 and 4.

<a id="het-vol00-thm04"></a>
### Theorem 0.4 (Two-Beat Inverse, Row-Deletion Minimality of Joint Observations, and Zero-Drift Baseline Isolation)

1. **Distinct-Multiplier Two-Beat Inverse and $6 \times 6$ Row-Deletion Minimality.** Over any characteristic-zero field $\mathbb{F}$, for $d \ge 1$ and distinct scalars $\lambda_1 \neq \lambda_2 \in \mathbb{F}$, $H_{\lambda_1, \lambda_2} = \bigl(\begin{smallmatrix} I_d & \lambda_1 I_d \\ I_d & \lambda_2 I_d \end{smallmatrix}\bigr)$ has $\det H_{\lambda_1, \lambda_2} = (\lambda_2 - \lambda_1)^d \neq 0$ and unique inverse

$$
H_{\lambda_1,\lambda_2}^{-1} \;=\; \frac{1}{\lambda_2 - \lambda_1}\begin{pmatrix} \lambda_2 I_d & -\lambda_1 I_d \\ -I_d & I_d \end{pmatrix}. \tag{5.4}
$$

In Eq. (5.2), $\det H_{\mathrm{joint}} = -4 \neq 0$ and $F_{\mathrm{joint}} H_{\mathrm{joint}} = B_{\mathrm{joint}}$ ($\nu = 0$), while for each $i \in \{1, \dots, 6\}$ the nullspace vector $w^{(i)}$ in Eq. (5.3) certifies $\nu(H_{\mathrm{joint}}^{(-i)}, B_{\mathrm{joint}}) = 1$.

2. **Mutual Annihilation of Complementary Idempotents and Removal of Four Sources of Bias.** Under Eq. (0.1), $\Pi_{\Delta m = 0}^2 = \Pi_{\Delta m = 0}$ and $\mathcal{Q}_{\Delta m \ge 1}^2 = \mathcal{Q}_{\Delta m \ge 1}$.

Moreover, $\Pi_{\Delta m = 0}\mathcal{Q}_{\Delta m \ge 1} = \mathcal{Q}_{\Delta m \ge 1}\Pi_{\Delta m = 0} = 0$ (mutual annihilation of complementary idempotents), and $\mathcal{Q}_{\Delta m \ge 1}(u + w_0) = \mathcal{Q}_{\Delta m \ge 1}(u)$ for all $w_0 \in \mathcal{V}_{\Delta m = 0}$.

Under the respective hypotheses of Theorems 0.1 and 0.3: (i) on $(c_0, \{\Delta f_k\}) \in \mathbb{F} \oplus \mathbb{F}^{\mathbb{N}_{\ge 1}}$, baseline removal eliminates the $N c_0$ sum drift and, over $\mathbb{Q} \subset \mathbb{R}$ when $H_A(m) > H_B(m) > 0$ and $C_0 > 0$, removes the negative ratio bias (4.4).

(ii) on quadratic forms $Q_A(u) = u^{\mathsf{T}} A u$ ($A^{\mathsf{T}} = A$) over $\mathbb{F}^N$, off-diagonal projection removes $\sum_{i=1}^N A_{ii} u_i^2$ identically (specializing to $\sum_{i=1}^N u_i^2$ when $A_{ii} = 1$, as in Eqs. (2.1) and (4.2)).

For independent zero-mean random variables $\{\xi_i\}$ with variance $\sigma_0^2$ over $\mathbb{R}$, off-diagonal projection gives $\mathbb{E}[Q_N^{\mathrm{off}}] = 0$ while each input retains variance $\sigma_0^2$ (distinct from scalar expectation centering $Q_N - \mathbb{E}[Q_N]$); and (iii) on $\mathbb{F}^d$ ($d \ge 2$), $C_d$ removes $+d m_\ell^2$ from Eq. (2.3).

3. **Source Idempotent Stripping and Zero-Drift Baseline Isolation in Closed Conservative Systems.** The linear maps $A,T$ on $\mathbb{F}^5$ defined in Section 5.2 are both idempotent, and $E_{\mathrm{tot}}\circ A=E_{\mathrm{tot}}\circ T=E_{\mathrm{tot}}$. For any $s_0,\Delta f,c_0,d_{\mathrm{diag}}\in\mathbb{F}$, isolation followed by delivery gives

$$
\begin{aligned}
x_0&=(s_0,0,\Delta f,c_0,d_{\mathrm{diag}})\\
&\xrightarrow{A} (s_0,c_0+d_{\mathrm{diag}},\Delta f,0,0)\\
&\xrightarrow{T} (s_0+\Delta f,c_0+d_{\mathrm{diag}},0,0,0).
\end{aligned}\tag{5.5}
$$

Throughout, $E_{\mathrm{tot}}\equiv s_0+\Delta f+c_0+d_{\mathrm{diag}}$. The target net value and the combined baseline remain separately recoverable after the first operation.

**Proof.**

1. Block multiplication shows Eq. (5.4) times $H_{\lambda_1, \lambda_2}$ equals $I_{2d}$.

In $H_{\mathrm{joint}}$, $\det H_{\mathrm{tb},2} = 2 - 1 = +1$, while swap-free row operations $R_2 \leftarrow R_2 - R_1$, $R_3 \leftarrow R_3 + \frac{1}{2}R_2$, $R_4 \leftarrow R_4 + \frac{2}{3}R_3$ reduce $H_{\mathrm{sp},4}$ to upper-triangular form with pivots $(1, -2, -\frac{3}{2}, -\frac{4}{3})$, giving $\det H_{\mathrm{sp},4} = -4$ and $\det H_{\mathrm{joint}} = -4 \neq 0$.

Write $F_{\mathrm{sp},4}$ for the lower right four-by-four block of $F_{\mathrm{joint}}$ in (5.2). The reconstruction identity also gives $\det H_{\mathrm{sp},4}=\det B_{\mathrm{sp},4}/\det F_{\mathrm{sp},4}=-64/16=-4$.

For each $i = 1, \dots, 6$, $H_{\mathrm{joint}} w^{(i)} = 4 e_i$ implies $w^{(i)} \in \ker H_{\mathrm{joint}}^{(-i)}$ while $B_{\mathrm{joint}} w^{(i)} \neq 0$; since $\operatorname{rank} H_{\mathrm{joint}}^{(-i)} = 5$ gives $\dim \ker H_{\mathrm{joint}}^{(-i)} = 1$, $\nu(H_{\mathrm{joint}}^{(-i)}, B_{\mathrm{joint}}) = 1$.

2. From $q_{\mathrm{step}} \circ j_{\mathrm{step}} = I_{\mathcal{S}_{\mathrm{step}}}$, $\mathcal{Q}_{\Delta m \ge 1}^2 = \mathcal{Q}_{\Delta m \ge 1}$, $\Pi_{\Delta m = 0} = I_{\mathcal{V}} - \mathcal{Q}_{\Delta m \ge 1}$ is idempotent, and their products vanish.

Because $\mathcal{V}_{\Delta m = 0} = \ker q_{\mathrm{step}} = \ker \mathcal{Q}_{\Delta m \ge 1}$, $\mathcal{Q}_{\Delta m \ge 1}(u + w_0) = \mathcal{Q}_{\Delta m \ge 1}(u)$, yielding (i)--(iii) directly from Theorems 0.1(3) and 0.3(1)--(3).

3. Once $A$ has cleared $c,d$, a second application adds zero to $\ell$, giving $A^2=A$. Likewise $T$ clears $r$, so $T^2=T$. The two changes in state are

$$
Ax-x=(0,c+d,0,-c,-d),\qquad
Tx-x=(r,0,-r,0,0).
$$

Each change has coordinate sum zero, so each transfer preserves the total. Applying $A$ and then $T$ to $x_0$ gives Eq. (5.5). For $B(x)=(s+r,\ell+c+d)$, substitution gives $B(Ax)=B(Tx)=B(x)$. Once the last three coordinates vanish, the first two equal $B(x_0)$. $\square$

**Which information survives isolation?** We have $\ker A=\{(0,-c-d,0,c,d):c,d\in\mathbb{F}\}\subseteq\ker B$. A later request for the constant and diagonal terms separately would fail on the witness $(0,0,0,1,-1)\in\ker A$. That target requires keeping the two amounts distinct before aggregation.

**Counterexample 0.4 (Omitting Input Centering Alters the Inner Product of Centered Components).** In Section 4.4, let $(q_5, k_5) = (z_q + M_5 \mathbf{1}_4,\, z_k + M_5 \mathbf{1}_4) \in \mathbb{R}^4 \times \mathbb{R}^4$ carry an unknown common offset $M_5 = 15$, with target inner product $\langle z_q, z_k \rangle = 8$.

Applying $C_4$ recovers $\langle C_4 q_5, C_4 k_5 \rangle = \langle q_5, C_4 k_5 \rangle = \langle z_q, z_k \rangle = 8$ without knowing $M_5$.

The uncentered inner product is $\langle q_5, k_5 \rangle = 8 + 4 \times 15^2 = 908 \neq 8$ (error $+900$).

---

## Section 6. Projection and Subtraction in Four Fields

The subsections may be read independently. Section 6.1 separates the unit in Dirichlet convolution. Section 6.2 subtracts vacuum expectation from a cutoff quadratic field. Section 6.3 centers a random square by its expectation. Section 6.4 examines channel means and attention weights.

The table pairs each baseline with its complementary projection. In each row the observation space and target must be specified before using $\mathcal{Q}_{\Delta m\ge 1}=I-\Pi_{\Delta m=0}$. The dimensions and scalar fields can differ across rows.

| Domain Setting | Specialist Carrier Space | Zero-Step / Baseline Subspace $\mathcal{V}_{\Delta m=0}$ | Complementary Projector $\mathcal{Q}_{\Delta m\ge 1}$ | Consequence of Retaining the Baseline Term |
| :---: | :--- | :--- | :--- | :--- |
| **Application A (Number Theory)** | Formal Dirichlet series ring $\mathcal{D}(\mathbb{Q}) = \prod_{n \ge 1} \mathbb{Q} n^{-s}$ | Unit-monomial line $\mathbb{Q} \cdot 1^{-s}$ | Augmentation projection $F \mapsto F - ([1^{-s}]F) 1^{-s}$ | For $F=\delta_1+v$ with $v(1)=0$, expand the logarithm in $v$. If the base has first coefficient $c\ne0$, its convolution power of order $k$ has first coefficient $c^k\ne0$ |
| **Applications B & C (QFT / Stochastics)** | Cutoff operators $\mathcal{V}_{\mathrm{QFT},\Lambda}$ or $L^1(\Omega)$ | $\mathbb C\cdot 1_{\mathrm{op}}$ or $\mathbb R\cdot 1$ | Vacuum centering $Y-\langle 0\mid Y\mid 0\rangle 1_{\mathrm{op}}$ or expectation centering $Z-\mathbb E[Z]$ | Raw squares retain a vacuum expectation or deterministic drift. Centering can leave random diagonal fluctuations. |
| **Sums over Successive Layers** | Baseline-increment space $\mathbb{F} \oplus \mathbb{F}^{\mathbb{N}_{\ge 1}}$ | Constant baseline $\mathbb{F} \oplus \{0\}$ | Baseline removal $(c_0, \{\Delta f_k\}) \mapsto (0, \{\Delta f_k\})$ | Summing $c_0 + \Delta f_k$ produces linear drift $N c_0$. For real $H_A>H_B>0$ and $C_0>0$, adding the common baseline gives $(H_A+C_0)/(H_B+C_0)<H_A/H_B$ |
| **Application D (Deep Networks)** | Token representation space $\mathbb{F}^d$ ($d \ge 2$) | Common-offset line $\operatorname{span}\{\mathbf{1}_d\}$ | Input centering matrix $C_d = I_d - \frac{1}{d}\mathbf{1}_d \mathbf{1}_d^{\mathsf{T}}$ | Uncentered inputs $z + m_\ell \mathbf{1}_d$ shift same-offset dot products by $+d m_\ell^2$, and post-projection offsets $+d_k M^q_{L,i} M^k_{L,j}$ can alter heterogeneous row logits |

---

### 6.1 Application A (Analytic Number Theory): The Unit $\delta_1$ and Augmentation Ideal $\mathfrak{m}_{\ge 2}(\mathbb{Q})$ of Formal Dirichlet Series

In the formal Dirichlet series ring $\mathcal{D}(\mathbb{Q}) = \prod_{n \ge 1} \mathbb{Q} n^{-s}$, formal basis monomials multiply via $a^{-s} \cdot b^{-s} = (ab)^{-s}$, so series multiplication collects at $m^{-s}$ all ordered factorizations $a b = m$ (Dirichlet convolution, matching $\delta_a * \delta_b = \delta_{ab}$ in Section 1).

Here $1^{-s}$ ($\delta_1$) is the multiplicative identity appearing in Mobius inversion $\mu * \mathbf{1} = \delta_1$.

For a series $F$ with unit coefficient $[1^{-s}]F=1$, write $F=\delta_1+v$. To compute the formal logarithm with only finitely many terms in any bounded window $[1,X]$, use the tail $v$ in the expansion.

$$
\log(\delta_1+v)=\sum_{k\ge 1}\frac{(-1)^{k-1}}{k}v^{*k},
\qquad v\in\mathfrak{m}_{\ge2}=\{w:[1^{-s}]w=0\}.
$$

After removing multiples of $2$ and $3$, consider the prime-generator series $P_{\ge5}(s)=\sum_{p\ \mathrm{prime},\,p\ge5}p^{-s}$ and the nonconstant part of the Euler product

$$
v_A(s)=\prod_{p\ge5}(1-p^{-s})^{-1}-1^{-s}
=\sum_{n\ge5,\,\gcd(n,6)=1} n^{-s}.
$$

Both have minimum support $5$, so all convolution powers with $k\ge2$ vanish on $W_1=[1,25)$. At $n=25$ their coefficients differ, giving $0$ and $1$, respectively. The Euler product calls for $v_A$ in the logarithmic expansion.

In the ring of arithmetic functions studied by Cashwell and Everett [11], the convolution identity allows factors of 1 to be inserted freely. At index 5, with factors drawn from 1 and 5, a path is determined by the position of the sole 5. Once the identity is removed, only the first power contributes at that index.

A nonzero term $c\cdot 1^{-s}$ inside $v$ contributes $c^k 1^{-s}$ to every $v^{*k}$. The logarithmic expansion then loses its coefficientwise finite truncation at $n=1$.

Removing $1^{-s}$ from the pre-sieved Euler product $\prod_{p \ge 5}(1 - p^{-s})^{-1}$ to form $v_A(s)$ and combining $\log(1^{-s} + v_A)$ with finite Mobius inversion yields the exact prime-counting identity of [Volume 1, Section 5.1, Theorem 1.2](01_Y-HEC_Vol1_Intermediate_State_Derivations_and_Nonlinear_PDEs.md#het-vol01-thm12).

---

### 6.2 Application B (Quantum and Statistical Field Theory): Cutoff Quadratic Composite Operators and Wick Normal Ordering $: \phi_\Lambda^2 :$

On $(3 + 1)$-dimensional Minkowski spacetime, consider a free real scalar field $\phi_\Lambda(x)$ regularized by an ultraviolet momentum cutoff $\Lambda$, acting on a common invariant dense domain containing the normalized vacuum vector $|0\rangle$.

Our target is a vacuum-centered local **quadratic composite field operator** with zero vacuum expectation. Squaring $\phi_\Lambda(x)$ at the same spacetime point $x$ contracts annihilation and creation modes at equal points -- matching the diagonal self-square of Example 2 -- and produces a positive vacuum expectation $C_\Lambda(0) := \langle 0 | \phi_\Lambda(x)^2 | 0 \rangle > 0$ that diverges as $\Lambda \to \infty$.

On pure (homogeneous) quadratic cutoff field products such as $\phi_\Lambda(x)^2$, **Wick normal ordering** coincides with the vacuum-centering projector $\mathcal{Q}_{\Delta m \ge 1}(Y) = Y - \langle 0 | Y | 0 \rangle 1_{\mathrm{op}}$ of Theorem 0.2 (whereas on $Y = \phi_\Lambda(x)^2 + a 1_{\mathrm{op}}$ with $a \neq 0$, Wick ordering retains $+a 1_{\mathrm{op}}$ while vacuum centering projects it out).

$$
: \phi_\Lambda(x)^2 : \;:=\; \phi_\Lambda(x)^2 - C_\Lambda(0)\,1_{\mathrm{op}}, \qquad C_\Lambda(0) \;=\; \langle 0|\phi_\Lambda(x)^2|0\rangle,
$$

giving $\langle 0 | : \phi_\Lambda(x)^2 : | 0 \rangle = 0$. For the cubic Wick power the subtraction is linear, $: \phi_\Lambda^3 : = \phi_\Lambda^3 - 3 C_\Lambda(0)\phi_\Lambda$.

Passing to the continuum limit $\Lambda \to \infty$ requires a separate free-field analytic step beyond algebraic idempotency, since the pointwise norm $\lVert : \phi_\Lambda(x)^2 : |0\rangle \rVert^2 = 2 C_\Lambda(0)^2$ diverges as $\Lambda \to \infty$.

In this free-field model one pairs the quadratic field with smooth compactly supported **spacetime** test functions $f \in C_c^\infty(\mathbb{R}^{1,3})$. Free-field convergence estimates on the common domain then give an operator-valued distribution.

---

### 6.3 Application C (Stochastic Analysis and Singular SPDEs): Brownian Quadratic Variation, Ito Integrals, and Local Wick Counterterms

For a smooth path, increments $\Delta x=O(\Delta t)$ give vanishing sums of squared increments as the mesh tends to zero. Standard Brownian increments have root mean square $\sqrt{\Delta t}$, so their squares contribute in the limit.

For standard Brownian motion $(B_t)_{t \ge 0}$ ($B_0 = 0$) over a deterministic partition $0 = t_0 < t_1 < \cdots < t_N = T$ with $\Delta B_k := B_{t_{k+1}} - B_{t_k}$ and $\Delta t_k := t_{k+1} - t_k$, independent Gaussian increments satisfy $\mathbb{E}[\Delta B_k] = 0$, $\mathbb{E}[(\Delta B_k)^2] = \Delta t_k$, and $\operatorname{Var}((\Delta B_k)^2) = 2(\Delta t_k)^2$.

Expanding $B_T^2 = \sum_{k=0}^{N-1}\bigl((B_{t_{k+1}})^2 - (B_{t_k})^2\bigr) = 2\sum_{k=0}^{N-1} B_{t_k} \Delta B_k + \sum_{k=0}^{N-1} (\Delta B_k)^2$ separates the zero-mean Riemann-Ito sum from the nonnegative squared increments, whose expectations sum to $\sum_{k=0}^{N-1} \Delta t_k = T$.

Independence of increments on disjoint intervals gives

$$
\mathbb{E}\Bigl[\Bigl(\sum_k((\Delta B_k)^2-\Delta t_k)\Bigr)^2\Bigr]
=2\sum_k(\Delta t_k)^2\le2T\max_k\Delta t_k\to0.
$$

Thus as the mesh tends to zero, $\sum_k(\Delta B_k)^2$ converges in $L^2(\Omega)$ to the deterministic quadratic variation $[B]_T=T$.

Subtracting this baseline $\frac{1}{2}T$ from $\frac{1}{2}B_T^2$ yields the zero-mean **Ito stochastic integral** $\int_0^T B_t\,dB_t = \frac{1}{2}(B_T^2 - T)$ *(note that expectation centering $Z - \mathbb{E}[Z]$ on $L^1(\Omega)$ guarantees zero mean, while it is the independent-increment filtration structure of $(B_t)$ that makes $B_t^2 - t$ a martingale)*.

Singular SPDEs have analogous local counterterms computed from mollified stationary Gaussian reference quantities.

- In one-dimensional KPZ, let $X_\varepsilon$ be a linear reference field with stationary gradient. Subtracting $C_\varepsilon=\mathbb{E}[\lvert\nabla X_\varepsilon\rvert^2]$ centers the squared gradient.

Now let $Z_\varepsilon>0$ solve the stochastic heat equation with diffusivity $1/2$ and unit multiplicative space-time white noise smoothed in space by $\rho_\varepsilon$. At a fixed point, $d[Z_\varepsilon]_t=Z_\varepsilon^2\lVert\rho_\varepsilon\rVert_2^2\,dt$. Ito's formula for $h_\varepsilon=\log Z_\varepsilon$ therefore gives a drift correction of $-\frac12\lVert\rho_\varepsilon\rVert_2^2\,dt$.

- In the 3D dynamical **$\Phi^4_3$ equation**, pairing two factors of $\phi_\varepsilon^3$ into the Gaussian reference variance $C_\varepsilon = \mathbb{E}[\phi_\varepsilon^2]$ while leaving one factor uncontracted occurs in $\binom{3}{2} = 3$ ways, motivating the local cubic Wick counterterm $\phi_\varepsilon^3 - 3 C_\varepsilon \phi_\varepsilon$.

The full continuum limit of dynamical $\Phi^4_3$ also requires a second-order logarithmic mass counterterm.

The continuation of Theorem 0.2 below collects the four complementary idempotent projections in part (2).

### Theorem 0.2 (Continued: Four Specialist Realizations of the Complementary Idempotent Law $\mathcal{Q}_{\Delta m \ge 1} = I - \Pi_{\Delta m = 0}$)

Under the conventions for scalar fields and real probability spaces in Definition 0.1, each of the following four subtraction operators realizes $\mathcal{Q}_{\Delta m \ge 1} = I - \Pi_{\Delta m = 0}$ with $\Pi_{\Delta m = 0}^2 = \Pi_{\Delta m = 0}$ on its stated split carrier space.

1. **Vacuum-Expectation Centering on Cutoff Operators in QFT.** Consider the complex cutoff operator space $\mathcal{V}_{\mathrm{QFT},\Lambda} = \mathbb{C} \cdot 1_{\mathrm{op}} \oplus \{Y : \langle 0 | Y | 0 \rangle = 0\}$ over $\mathbb{C}$ (defined on a common dense domain containing $|0\rangle$).

Here $\Pi_{\Delta m = 0}(Y) := \langle 0 | Y | 0 \rangle 1_{\mathrm{op}}$ has vacuum-centering complement $\mathcal{Q}_{\Delta m \ge 1}(Y) = Y - \langle 0 | Y | 0 \rangle 1_{\mathrm{op}}$, which on pure (homogeneous) quadratic field products $Y = \phi_\Lambda^2$ gives $\mathcal{Q}_{\Delta m \ge 1}(\phi_\Lambda^2) = \phi_\Lambda^2 - \langle 0 | \phi_\Lambda^2 | 0 \rangle 1_{\mathrm{op}} = : \phi_\Lambda^2 :$.

2. **Expectation Centering on $L^1(\Omega)$ and Partition Identity for Brownian Motion.** On $L^1(\Omega, \mathcal{F}, \mathbb{P}) = \mathbb{R} \cdot 1 \oplus \{Z \in L^1 : \mathbb{E}[Z] = 0\}$, $\Pi_{\Delta m = 0}(Z) := \mathbb{E}[Z] \cdot 1$ has complement $\mathcal{Q}_{\Delta m \ge 1}(Z) = Z - \mathbb{E}[Z] \cdot 1$.

For $\xi \in L^2(\Omega)$ this gives $\mathcal{Q}_{\Delta m \ge 1}(\xi^2) = \xi^2 - \mathbb{E}[\xi^2] \cdot 1$ (coinciding with $\xi^{\diamond 2}$ for centered Gaussian $\xi$), and for standard Brownian motion $(B_t)_{t \ge 0}$ on any deterministic finite partition $0 = t_0 < t_1 < \cdots < t_N = T$, we have

$$
\sum_{k=0}^{N-1}\mathcal{Q}_{\Delta m\ge 1}\bigl((B_{t_{k+1}})^2-(B_{t_k})^2\bigr) \;=\; 2\sum_{k=0}^{N-1} B_{t_k}\Delta B_k \;+\; \sum_{k=0}^{N-1}\bigl((\Delta B_k)^2-\Delta t_k\bigr);
$$

3. **Formal Dirichlet Series Augmentation Projection.** Let $\mathfrak{m}_{\ge 2}(\mathbb{F}) := \{U \in \mathcal{D}(\mathbb{F}) : [1^{-s}]U = 0\}$ on $\mathcal{D}(\mathbb{F}) = \mathbb{F} \cdot 1^{-s} \oplus \mathfrak{m}_{\ge 2}(\mathbb{F})$. Then $\Pi_{\Delta m = 0}(F) := ([1^{-s}]F) 1^{-s}$ has complement $\mathcal{Q}_{\Delta m \ge 1}(F) = F - ([1^{-s}]F) 1^{-s} \in \mathfrak{m}_{\ge 2}(\mathbb{F})$.

4. **Multichannel Centering.** On $\mathbb{F}^d = \operatorname{span}\{\mathbf{1}_d\} \oplus \ker(\mathbf{1}_d^{\mathsf{T}})$ ($d \ge 2$), $\Pi_{\Delta m = 0}^{(d)} = \frac{1}{d}\mathbf{1}_d \mathbf{1}_d^{\mathsf{T}}$ has complement $\mathcal{Q}_{\Delta m \ge 1}^{(d)}(x) = C_d x$.

**Proof.**

From $\langle 0 | 1_{\mathrm{op}} | 0 \rangle = 1$, $\mathbb{E}[1] = 1$, $[1^{-s}] 1^{-s} = 1$, and $\frac{1}{d}\mathbf{1}_d^{\mathsf{T}} \mathbf{1}_d = 1$, each map $\Pi_{\Delta m = 0}$ satisfies $\Pi_{\Delta m = 0}^2 = \Pi_{\Delta m = 0}$, so $\mathcal{Q}_{\Delta m \ge 1} = I - \Pi_{\Delta m = 0}$ is idempotent in all four cases.

For $(B_t)_{t \ge 0}$, expanding $(B_{t_k} + \Delta B_k)^2 - B_{t_k}^2 = 2 B_{t_k} \Delta B_k + (\Delta B_k)^2$ and using independence of $\Delta B_k$ from $B_{t_k}$ with $\mathbb{E}[\Delta B_k] = 0$ and $\mathbb{E}[(\Delta B_k)^2] = \Delta t_k$ gives $\mathbb{E}[(B_{t_{k+1}})^2 - (B_{t_k})^2] = \Delta t_k$; subtracting $\Delta t_k$ on each subinterval and summing over $k = 0, \dots, N - 1$ yields the displayed identity. $\square$

---

### 6.4 Application D (Deep Learning and Large Language Models): Pre-LayerNorm Input Centering and Attention Weights for Indistinguishable Inputs (Corollary 0.1)

In causal Transformer self-attention, a query $q_i \in \mathbb{R}^{d_k}$ scores the current and all preceding keys $k_j \in \mathbb{R}^{d_k}$ ($1 \le j \le i$) by scaled dot products followed by softmax normalization.

Two consequences follow directly from Sections 3 and 4.4.

First (**Pre-LayerNorm input centering and post-projection common-mode decomposition**): Applying $C_d$ to the block input $x_{L,j}$ strips any block-input common-mode offset $m_{\mathrm{in},j}\mathbf{1}_d$ accumulated along the residual stream before linear projections $W_Q, W_K$ (preventing $m_{\mathrm{in},j} W_K \mathbf{1}_d$ from entering downstream projections).

After projection, decompose the query and key separately into zero-mean and common-mode components. Their means may differ since $W_Q$ and $W_K$ may differ. Section 4.4 gives

$$
\begin{aligned}
q_{L,i}&=z_{q,i}+M^q_{L,i}\mathbf{1}_{d_k},\qquad
k_{L,j}=z_{k,j}+M^k_{L,j}\mathbf{1}_{d_k},\\
\langle q_{L,i},k_{L,j}\rangle
 &=\langle z_{q,i},z_{k,j}\rangle+d_k M^q_{L,i}M^k_{L,j}.
\end{aligned}
$$

Softmax is invariant under a constant shift of the whole row. If $M^q_{L,i}\neq0$ and $M^k_{L,j}$ varies with position, the added term changes the weights. For $d_k=4$, reference inner products $8>4$ with $M^q_{L,i}=2,M^k_{L,j_1}=0,M^k_{L,j_2}=2$ shift to $8<20$, reversing the ranking.

Second (**attention weights when embeddings depend only on the single-beat sum**): Suppose token embeddings factor through $\Pi_{\mathrm{static}}(c_0, \delta_1) = c_0 + \delta_1$ as $E_{\mathrm{corp}} = \Phi_{\mathrm{emb}} \circ \Pi_{\mathrm{static}}$ with frozen key matrix $W_K$ ($K_{\mathrm{static}} = W_K \circ E_{\mathrm{corp}}$).

Then a baseline-only position $x_{j_0}=(c,0)^{\mathsf T}$ and an increment-only position $x_{j_1}=(0,c)^{\mathsf T}$ have identical sum $c$ and identical keys. Under matched positional bias, each receives half their combined weight. We continue the observation notation of Section 3.

<a id="het-vol00-cor01"></a>
### Corollary 0.1 (Equal Attention Weights on Static Observation Fibers and Conditions for Contextual Weight Separation with a Fixed Key Map)

Over $\mathbb{R}$, let $\mathcal{X}_{\mathrm{dyn},d} = \mathbb{R}^d \oplus \mathbb{R}^d$ carry states $x = (c_0, \delta_1)^{\mathsf{T}}$ with target $B_{\mathrm{zero}}(x) = c_0$.

Let $E_{\mathrm{corp}} = \Phi_{\mathrm{emb}} \circ \Pi_{\mathrm{static}} : \mathcal{X}_{\mathrm{dyn},d} \to \mathbb{R}^{d_{\mathrm{model}}}$ for an arbitrary (possibly nonlinear) map $\Phi_{\mathrm{emb}}$, and set $K_{\mathrm{static}}(x) := W_K E_{\mathrm{corp}}(x) \in \mathbb{R}^{d_k}$ ($d_k \ge 1$).

At causal query index $i \ge 3$ over the finite prefix $1 \le j \le i$ (with self-bias $b_{i,i} = 0$), causal softmax self-attention for query $q_i \in \mathbb{R}^{d_k}$ is

$$
\operatorname{Attn}_i \;=\; \frac{\exp\bigl(\langle q_i, k_i\rangle/\sqrt{d_k}\bigr)v_i \;+\; \sum_{1 \le j < i}\exp\bigl((\langle q_i, k_j\rangle + b_{i,j})/\sqrt{d_k}\bigr)v_j}{\exp\bigl(\langle q_i, k_i\rangle/\sqrt{d_k}\bigr) \;+\; \sum_{1 \le j < i}\exp\bigl((\langle q_i, k_j\rangle + b_{i,j})/\sqrt{d_k}\bigr)}. \tag{3.3}
$$

For this single head let $k_j=K_{\mathrm{static}}(x_j)$ and take all value vectors $v_j$ in the same space $\mathbb R^{d_v}$. Write $Z_i>0$ for the denominator in (3.3). Dividing each exponential by $Z_i$ gives its weight $w_{i,j}$ for $1\le j\le i$.

Fix two distinct preceding indices $1 \le j_0, j_1 < i$ with equal positional bias $b_{i,j_0} = b_{i,j_1} =: b_{\ast}$, where $x_{j_0} = (c, 0)^{\mathsf{T}}$ ($c \neq 0$) and $x_{j_1} = (0, c)^{\mathsf{T}}$ ($x_{j_1} - x_{j_0} = (-c, c)^{\mathsf{T}} \in \ker \Pi_{\mathrm{static}}$).

1. **Equivalence-Kernel Inclusion and Deficit Rank in the Linear Case.** For every $\Phi_{\mathrm{emb}}$ and $W_K$, we have

$$
\mathcal{E}(\Pi_{\mathrm{static}}) \;\subseteq\; \mathcal{E}(E_{\mathrm{corp}}) \;\subseteq\; \mathcal{E}(K_{\mathrm{static}}) \;\not\subseteq\; \mathcal{E}(B_{\mathrm{zero}}); \tag{3.4}
$$

if $\Phi_{\mathrm{emb}} \in \mathbb{R}^{d_{\mathrm{model}} \times d}$ is linear, then $\nu(K_{\mathrm{static}}, B_{\mathrm{zero}}) = d \ge 1$.

2. **Equal Attention Weights on the Same Static Fiber.** Because $K_{\mathrm{static}}(x_{j_0}) = K_{\mathrm{static}}(x_{j_1})$ and $b_{i,j_0} = b_{i,j_1} = b_{\ast}$, every query $q_i \in \mathbb{R}^{d_k}$ yields $w_{i,j_0} = w_{i,j_1}$ and conditional share $\frac{w_{i,j_0}}{w_{i,j_0} + w_{i,j_1}} \equiv \frac{1}{2}$.

3. **Conditions for Unequal Weights with a Fixed Key Map.** Holding the query $q_i$, $K_{\mathrm{static}}$ and the matched positional biases $b_{i,j_0} = b_{i,j_1} = b_{\ast}$ fixed, perturb $x_{j_1} \mapsto x_{j_1}' := x_{j_1} + \Delta x$ ($\Delta x \in \mathcal{X}_{\mathrm{dyn},d}$), and set $\Delta k := K_{\mathrm{static}}(x_{j_1}') - K_{\mathrm{static}}(x_{j_0})$ and $\beta := \langle q_i, \Delta k \rangle / \sqrt{d_k}$.

- A **necessary condition** for $w_{i,j_1}' \neq w_{i,j_0}'$ is $\Delta x \notin \ker \Pi_{\mathrm{static}}$ (since $\Delta x \in \ker \Pi_{\mathrm{static}} \implies \Pi_{\mathrm{static}}(x_{j_1}') = \Pi_{\mathrm{static}}(x_{j_0}) \implies \Delta k = 0 \implies \beta = 0$).

- A **necessary and sufficient condition** for $w_{i,j_1}' \neq w_{i,j_0}'$ is $\beta \neq 0$, in which case

$$
\frac{w_{i, j_1}'}{w_{i, j_0}'} \;=\; e^{\beta}, \qquad \rho_{\mathrm{cond\text{-}zero}}(\beta) \;:=\; \frac{w_{i, j_0}'}{w_{i, j_0}' + w_{i, j_1}'} \;=\; \frac{1}{1 + e^{\beta}} \qquad \Bigl(\beta > 0 \implies \rho_{\mathrm{cond\text{-}zero}}(\beta) < \frac{1}{2}\Bigr). \tag{3.5}
$$

**Proof.**

1. Whenever $\Pi_{\mathrm{static}}(x) = \Pi_{\mathrm{static}}(x')$, single-valuedness gives $E_{\mathrm{corp}}(x) = E_{\mathrm{corp}}(x') \implies K_{\mathrm{static}}(x) = K_{\mathrm{static}}(x')$; combining with Eq. (3.2) yields Eq. (3.4), and for linear $\Phi_{\mathrm{emb}}$, $\ker \Pi_{\mathrm{static}} \subseteq \ker K_{\mathrm{static}}$ gives $B_{\mathrm{zero}}(\ker K_{\mathrm{static}}) = \mathbb{R}^d$.

2. From $\Pi_{\mathrm{static}}(x_{j_0}) = c = \Pi_{\mathrm{static}}(x_{j_1})$, $k_{j_0} = k_{j_1}$; equal bias $b_{\ast}$ and common positive denominator $Z_i > 0$ yield $w_{i,j_0} = w_{i,j_1}$.

3. If $\Delta x \in \ker \Pi_{\mathrm{static}}$, linearity of $\Pi_{\mathrm{static}}$ gives $\Pi_{\mathrm{static}}(x_{j_1} + \Delta x) = \Pi_{\mathrm{static}}(x_{j_0})$, so Eq. (3.4) forces $\Delta k = 0 \implies \beta = 0 \implies w_{i,j_1}' = w_{i,j_0}'$.

For general $\Delta k$ with $b_{i,j_0} = b_{i,j_1} = b_{\ast}$, dividing the positive weights cancels $Z_i' > 0$ and $\exp(b_{\ast} / \sqrt{d_k})$ to give $\frac{w_{i,j_1}'}{w_{i,j_0}'} = e^\beta$, and $e^\beta = 1 \iff \beta = 0$ over $\mathbb{R}$ proves the equivalence and Eq. (3.5). $\square$

(*Note*: The ratio of the two attention weights is $1$ before the intervention and $e^\beta$ afterward. Whether the value vectors differ depends on the value map. Recovering $c_0$ requires an observation that does not factor through $\Pi_{\mathrm{static}}$, such as the two-beat measurement in Section 5.1 or a direct reading of $c_0$.)

**Two-position calculation.** Set $d_k=4$, $q_i=(2,0,0,0)^{\mathsf T}$, $b_{\ast}=0$, and $k_{j_0}=k_{j_1}=(1,1,0,0)^{\mathsf T}$. Then $\beta=0$ gives conditional weights $(1/2,1/2)$.

If an input change induces $\Delta k=(\ln9,0,0,0)^{\mathsf T}$, then $\beta=2\ln9/\sqrt4=\ln9$. The ratio of the weights becomes $9$, giving conditional weights $(1/10,9/10)$. The first position receives $10\%$ of their combined weight.

---

<a id="het-vol00-guide"></a>
## Section 7. Guide to the Five Volumes of Stage 1

Begin with the [Joint Introduction to Volumes 00 and 01](#het-vol00-joint-intro), choose a target quantity, and identify the operation that might change it. In v3.0 the two core volumes give the criteria. Each of the three volumes of worked mathematical examples offers four chapters with derivations, hand calculations, and counterexamples.

| Volume and entry | Starting question | A step to check by hand |
|---|---|---|
| Core 00. [Preface](#het-vol00-entry) | How can we separate the baseline and increment in a reading of $10$? | When the baseline $c_0$ is fixed and the two steps share the same single-step increment $\delta_1$, a second reading of $13$ gives $2\cdot10-13=7$ and $13-10=3$ by Eq. (5.1). Check both total and net value after isolation in [Theorem 0.4](#het-vol00-thm04). |
| Core 01. [Four Rules and Intermediate States](01_Y-HEC_Vol1_Intermediate_State_Derivations_and_Nonlinear_PDEs.md#het-vol01-entry) | Can a quantity invisible at the first reading return? | [Theorem 1.3](01_Y-HEC_Vol1_Intermediate_State_Derivations_and_Nonlinear_PDEs.md#het-vol01-thm13) inserts $I=jq+Q$ between two updates to recover the term $qU_aQU_bj$ lost by early projection. |
| Examples 01. [Algebra, Formal Series, and Discrete Number Theory](../04_Worked_Mathematical_Examples_Track_Y-HEC_3_Volumes_EN/01_Y-HEC_Math_Examples_Vol1_Algebra_Formal_Series_and_Discrete_Number_Theory.md#het-app01-entry) | How many terms of a formal series matter up to a given degree? | Multiply Euler's factorial series by $1-x-x^2-3x^3-13x^4$ modulo $x^5$ and check each nonconstant coefficient. |
| Examples 02. [Analytic Remainders, Fast-Slow Two-Beat Folding, and Rational Square Completion](../04_Worked_Mathematical_Examples_Track_Y-HEC_3_Volumes_EN/02_Y-HEC_Math_Examples_Vol2_Analytic_Remainders_Two_Beat_Folding_and_Rational_Square_Completion.md#het-app02-entry) | May we drop the endpoint term of a finite sum? | For $\kappa=c\,2^{-M}$ with $c>0$, the term $-1/(1+\kappa 2^M)$ stays equal to $-1/(1+c)$ and survives in the limit. |
| Examples 03. [Combinatorial Spectral Graphs, Quotient-Kernel Separation, and Discrete State Locks](../04_Worked_Mathematical_Examples_Track_Y-HEC_3_Volumes_EN/03_Y-HEC_Math_Examples_Vol3_Spectral_Graph_Quotients_Ramsey_Completion_and_State_Kernel_Locks.md#het-app03-entry) | Do all closed-walk traces determine the number of four-cliques? | Check that vertex neighborhoods in the rook and Shrikhande graphs give $2K_3$ and $C_6$, then count $8$ and $0$ four-cliques. |

**When can computation stop?** Follow the support bound in [Theorem 0.1](#het-vol00-thm01) to Examples 01, Chapter 1, then Examples 02, Chapter 2. In the first case higher powers vanish exactly inside the window. In the second the endpoint moves with the observation scale, so its contribution has to be tracked through the limit.

**What else must we measure?** Read [Theorem 0.2](#het-vol00-thm02) and [Core Volume 01, Proposition 1.1](01_Y-HEC_Vol1_Intermediate_State_Derivations_and_Nonlinear_PDEs.md#het-vol01-prop11), then Examples 03, Chapters 3 and 4. Find equal observations with different targets. A new measurement must separate them. Then check every pair that still agrees on the enlarged observation.

**How do we preserve cancellation?** Follow the cross terms and rational squares in [Theorem 0.3](#het-vol00-thm03) to Examples 02, Chapters 3 and 4. The matrix product and the sum of squares let us check exactly what changes when we project after each step or take absolute values term by term.

<a id="het-vol00-references"></a>

## Section 8. References

[1] C. E. Shannon (1948), "A mathematical theory of communication," *Bell System Technical Journal* 27(3, 4), 379--423, 623--656.

[2] R. E. Kalman (1960), "On the general theory of control systems," *Proceedings of the First IFAC World Congress, Butterworths, London* 1, 481--492.

[3] D. G. Luenberger (1966), "Observers for multivariable systems," *IEEE Transactions on Automatic Control* 11(2), 190--197.

[4] W. M. Wonham (1985), *Linear Multivariable Control: A Geometric Approach*, 3rd ed., Springer, New York.

[5] M. Darouach (2000), "Existence and design of functional observers for linear systems," *IEEE Transactions on Automatic Control* 45(5), 940--943.

[6] A. N. Montanari, C. Duan, L. A. Aguirre, and A. E. Motter (2022), "Functional observability and target state estimation in large-scale networks," *Proceedings of the National Academy of Sciences* 119(1), article e2113750119.

[7] Y. Zhang, T. Fernando, and M. Darouach (2025), "Functional Observability, Structural Functional Observability, and Optimal Sensor Placement," *IEEE Transactions on Automatic Control* 70(3), 1592--1607.

[8] H. Mori (1965), "Transport, collective motion, and Brownian motion," *Progress of Theoretical Physics* 33(3), 423--455.

[9] R. Zwanzig (1961), "Memory effects in irreversible thermodynamics," *Physical Review* 124(4), 983--992.

[10] R. L. Graham, D. E. Knuth, and O. Patashnik (1994), *Concrete Mathematics: A Foundation for Computer Science*, 2nd ed., Addison-Wesley, Reading, MA.

[11] E. D. Cashwell and C. J. Everett (1959), "The ring of number-theoretic functions," *Pacific Journal of Mathematics* 9(4), 975--985.

[12] P. Billingsley (1995), *Probability and Measure*, 3rd ed., Wiley, New York.

[13] G. H. Golub and C. F. Van Loan (2013), *Matrix Computations*, 4th ed., Johns Hopkins University Press, Baltimore.

[14] N. J. Higham (2002), *Accuracy and Stability of Numerical Algorithms*, 2nd ed., SIAM, Philadelphia.

[15] C. H. Bennett (1973), "Logical reversibility of computation," *IBM Journal of Research and Development* 17(6), 525--532.

[Return to the Stage 1 directory](../README.md#stage1-entry)
