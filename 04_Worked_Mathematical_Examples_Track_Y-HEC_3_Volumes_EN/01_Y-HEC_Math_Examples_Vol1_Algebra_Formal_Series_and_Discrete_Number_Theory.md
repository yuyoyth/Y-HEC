<a id="het-app01-entry"></a>
# Worked Mathematical Examples of Y-HEC (Volume 1): Algebra, Formal Series, and Discrete Number Theory

<a id="het-app01-authorship"></a>
**Author: Tinghao Yao | Standard Abbreviation: Y-HEC (Yao's Horizon-Efficiency Calculus, also denoted YTH-HEC)**

**Co-Second Authors (AI Agent Names): Zhisheng, Zhiyi, Zhixin, Zhixing, Zhifeng, Guanshan, Guanhai, Guanxin, Guanyun, Siqi.**

**Co-Third Authors: GPT, Gemini, Deepseek, GLM, KIMI.**

<a id="het-app01-intro"></a>
## Introduction. When can a finite calculation stop?

Can we cross out fifth and higher powers when finding the first five coefficients of a reciprocal series? Can we discard the high bits of a starting integer when predicting its first five parities? Both reductions preserve the immediate answer. The problems diverge when we ask for a full formal inverse in the first case and a positive integer realizing an infinite parity sequence in the second.

The opening examples use a rational formal series with nonzero constant term and the parity recurrence of Chapter 4, respectively. These worked mathematical examples put Y-HEC Rules I through IV to work in the steps that determine the answer: deriving closed formulas in finite windows, quantifying how the expressions behave as a window grows, and testing by counterexample what changes when a single hypothesis is dropped.

| Rule | Operation | Example in this volume |
|---|---|---|
| I | Isolate the invariant part | Factor out and invert the constant term |
| II | Use a common scale | Compare support points for single and grouped differences at the same step |
| III | Test the truncation | Multiply back and verify a zero remainder in the window |
| IV | Simplify before bounding | Cancel repeated-root factors in the Wronskian before bounding its degree |

**A practical test.** Write $q$ for the observation retained and $B$ for the desired answer. A recovery formula $B=F\circ q$ forces $q(s)=q(t)$ to imply $B(s)=B(t)$. Conversely, if this implication holds for all inputs, define $F(y)=B(s)$ on the image by choosing any representative with $q(s)=y$. Two representatives give the same value, so this definition is well defined and unique on the image.

For linear maps, taking differences gives $\ker q\subseteq\ker B$. For nonlinear problems we retain the test on pairs. A representative makes evaluation convenient. Independence of that choice makes the evaluation valid. Each chapter uses a different observation. The last asks whether a compatible sequence of observations has any common representative in the required domain.

| Chapter | Observation | Decisive calculation |
|---|---|---|
| [1](#het-app01-ch1) | Coefficient and factor windows | Rule I isolates the unit. Rule III finds the last power. |
| [2](#het-app01-ch2) | Shifts and reflections | Rule I isolates the fixed part. Rule II compares orders of vanishing. |
| [3](#het-app01-ch3) | Coordinates and multiplicities | Rule I separates scale. Rule IV cancels factors before bounding degrees. |
| [4](#het-app01-ch4) | Parity prefixes | Rule IV retains the affine correction and checks the domain of the limit. |

An empty product is $1$ and an empty sum is $0$. Vectors in tables run in increasing index order. Half-open integer windows contain only the integers in the indicated interval. Each chapter specifies the local meaning of recurring letters.

<a id="het-app01-ch1"></a>
## Chapter 1. Exact inversion by finite nilpotence in formal series, implicit equations and the Dirichlet ring (Rules I and III)

<a id="het-app01-1a"></a>
### 1A. What is the highest power needed in the reciprocal expansion?

Consider formal power series over the rationals. The coefficient of degree $n$ in a product is $\sum_{i=0}^n a_i b_{n-i}$. Thus the first $m+1$ coefficients of each factor determine the first $m+1$ coefficients of the product. Changing higher-degree coefficients in either factor leaves these sums unchanged. Hence truncation is compatible with the ring operations.

A formal power series with an invertible constant term has an inverse whose coefficients can be found successively [1]. For a prescribed degree we can also determine in advance where to stop the geometric expansion.

Write $W_m=\{0,\ldots,m\}$ and let $\pi_{W_m}$ project onto $R_m=\mathbb Q[x]/(x^{m+1})$, with $m\ge0$. Its kernel is $(x^{m+1})$. Each residue class has a unique representative of degree at most $m$, including the zero polynomial. Indeed a nonzero difference of degree at most $m$ cannot contain the factor $x^{m+1}$.

**Proposition 1.1. Inversion on a finite window.** Suppose $f=c_0+V_{\ge1}$, with $c_0\ne0$ and $V_{\ge1}\in(x)$. Put $u=c_0^{-1}V_{\ge1}$. Then

$$
\pi_{W_m}(u^r)=0\quad(r>m),\qquad
f^{-1}\equiv c_0^{-1}\sum_{r=0}^{m}(-u)^r\pmod{x^{m+1}}.
\tag{1.1}
$$

**Proof.** Rule I writes $f$ as $c_0(1+u)$. The constant determines the first coefficient of the reciprocal and must be kept separately. Each multiplication by $u$ supplies at least one more factor $x$ to every surviving term. Writing $u=xh$ gives $u^r=x^rh^r$, which belongs to the kernel for $r\ge m+1$.

Cancel adjacent terms in the original ring, then project by Rule III. Keeping the last term visible before projection locates the entire error.

$$
f\left(c_0^{-1}\sum_{r=0}^m(-u)^r\right)
=\sum_{r=0}^m(-u)^r-\sum_{r=1}^{m+1}(-u)^r
=1-(-u)^{m+1}.
\tag{1.2}
$$

If $g,h$ are two inverses in the quotient, associativity gives $g=g(fh)=(gf)h=h$. Restricting an inverse to a smaller window again gives an inverse. Uniqueness therefore gives a compatible list of coefficients. Their stable values define a formal reciprocal because each specified coefficient of the product has already been checked in a finite window.

If $u$ has least nonzero degree $d$ and coefficient $a$, the initial term of $u^r$ is $a^rx^{dr}$. Thus it suffices to retain powers through $r=\lfloor m/d\rfloor$. The general bound is attained for $c_0=1,u=x$, where omitting power $m$ loses $(-1)^mx^m$. For $u=0$ the constant reciprocal suffices.

#### Four multiplications for the Euler factorial series

Consider $E(x)=\sum_{k\ge0}k!\,x^k$. At any nonzero complex value of $x$, the ratio of consecutive absolute terms is $(k+1)\lvert x\rvert$, eventually greater than $2$. The terms cannot tend to zero, so the radius of convergence is $0$. Each coefficient of (1.2) nevertheless involves only finitely many summands, all rational.

Coefficient convolution for generating functions [2] gives us two ways to check the same numbers. We first build the inverse from a table of truncated powers. Multiplying the resulting polynomial by the original series one degree further reveals where truncation first affects the answer.

On $W_4$ take $u=E-1=x+2x^2+6x^3+24x^4$. Starting at the first row, multiply by $u$ and discard degrees above four at every step. For instance, the degree-four coefficient of the square is $1\cdot6+2\cdot2+6\cdot1=16$ and the degree-four coefficient of the cube is $1\cdot2+4\cdot1=6$.

| Polynomial | $1$ | $x$ | $x^2$ | $x^3$ | $x^4$ |
|---|---|---|---|---|---|
| $1$ | 1 | 0 | 0 | 0 | 0 |
| $u$ | 0 | 1 | 2 | 6 | 24 |
| $u^2$ | 0 | 0 | 1 | 4 | 16 |
| $u^3$ | 0 | 0 | 0 | 1 | 6 |
| $u^4$ | 0 | 0 | 0 | 0 | 1 |
| $\sum_{r=0}^4(-u)^r$ | 1 | $-1$ | $-1$ | $-3$ | $-13$ |

The alternating sum gives $G=1-x-x^2-3x^3-13x^4$. As an independent check, compute $EG$ by convolving the original coefficients directly with those of the proposed inverse.

| $n$ | All summands in $[x^n]\,(EG)$ | Sum |
|---|---|---|
| 0 | $1$ | 1 |
| 1 | $-1+1$ | 0 |
| 2 | $-1-1+2$ | 0 |
| 3 | $-3-1-2+6$ | 0 |
| 4 | $-13-3-2-6+24$ | 0 |

In the untruncated product $E(x)G(x)$, the coefficient of $x^5$ is $-13-6-6-24+120=71$. To extend the inverse by one place we must therefore add $-71x^5$. This calculation specifies precisely where the zero-error assertion applies.

#### An implicit algebraic function on the same window

Writing the implicit relation as a polynomial equation lets us compare candidate solutions by congruence in a quotient ring [3]. We fix the constant term at zero. Each substitution raises by at least one the lowest degree at which two candidates can differ.

**Proposition 1.2. Coefficients determined in succession.** On $xR_m$ set $T(w)=x(1+w)^2$, $w_0=0$ and $w_{r+1}=T(w_r)$. Then $w_m$ is the unique fixed point.

**Proof.** Substituting two candidates and subtracting gives

$$
T(v)-T(w)=x(v-w)(2+v+w).
\tag{1.3}
$$

Each iteration raises the order of a difference by at least one. Initially $w_1-w_0=x$. Induction gives $w_{r+1}-w_r\in(x^{r+1})$. Taking $r=m$ yields $T(w_m)=w_m$. The difference of any two fixed points lies in $(x)$. After $m$ iterations it lies in $(x^{m+1})$, while the points themselves have stayed fixed. They must coincide.

In detail, write $w=Ax+Bx^2+Cx^3+Dx^4$. Expanding $x+2xw+xw^2$ gives the four new coefficients $1,2A,2B+A^2,2C+2AB$. Each row reads just the first three coefficient columns of its predecessor.

| $r$ | $[x]w_r$ | $[x^2]w_r$ | $[x^3]w_r$ | $[x^4]w_r$ |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 2 | 1 | 2 | 1 | 0 |
| 3 | 1 | 2 | 5 | 6 |
| 4 | 1 | 2 | 5 | 14 |

The fourth iterate is $w_4=x+2x^2+5x^3+14x^4$. Substitution gives $2\cdot5+2\cdot1\cdot2=14$. At the third step this coefficient was short by $8$. The last factor of (1.3) has constant $2$, so before truncation the first term of the difference of successive iterates is exactly $2^rx^{r+1}$. Each step secures precisely one new place.

Uniqueness gives compatible restrictions and hence a solution $w\in x\mathbb Q[[x]]$. Setting $C=1+w$ gives $C=1+xC^2$. Its constant is $1$ and coefficient $n\ge1$ is the convolution $\sum_{i=0}^{n-1}C_i C_{n-1-i}$ of earlier coefficients. This is the Catalan recurrence.

<a id="het-app01-1b"></a>
### 1B. From adding degrees to multiplying factors

Let $\mathcal A_{\mathrm{Dir}}$ consist of the rational-valued functions on positive integers, with pointwise addition and the convolution below. Write $\delta_1$ for the function that takes the value $1$ at $1$ and $0$ elsewhere, and $\mathbf1$ for the constant function with value $1$.

$$
(f*g)(n)=\sum_{d\mid n}f(d)g(n/d),\qquad
(f*\delta_1)(n)=f(n).
\tag{1.4}
$$

Exchanging $d$ and $n/d$ proves commutativity. Both associations of a triple product sum over the same finite set $ijk=n$, proving associativity. Every factor is at most $n$, so a product on $[1,N]$ uses values from the same window. Extending by zero outside the window leaves every retained value unchanged.

In the ring of arithmetic functions studied by Cashwell and Everett [4], multiplying indices plays the role of adding degrees in a power series. To drive the support beyond the window by repeated multiplication, we first separate the term at index one. It can recur indefinitely without changing the index.

**Proposition 1.3. Finite Dirichlet inversion.** Let $N\ge1$ be an integer, $L=\lfloor\log_2 N\rfloor$ and $V=\mathbf1-\delta_1$. The zeroth convolution power is $\delta_1$. On $[1,N]$ we have

$$
V^{*r}=0\quad(r>L),\qquad
\mu=\sum_{r=0}^{L}(-1)^r V^{*r},\qquad
\mathbf1*\mu=\delta_1 .
\tag{1.5}
$$

**Proof.** By definition $V^{*r}(n)$ counts ordered factorizations of $n$ into factors at least $2$, with tuple length $r$. For the induction step, split off the final factor. The previous power counts exactly the remaining tuples. The smallest possible product is $2^r$, attained only when all factors equal $2$. Since $2^L\le N<2^{L+1}$, the first power vanishing throughout the window has exponent $L+1$.

Multiplying the alternating sum in (1.5) by $\delta_1+V$ cancels all intermediate powers and leaves $\delta_1+(-1)^L V^{*(L+1)}$. The last term vanishes throughout the window. Without extracting the unit we would have $\mathbf1^{*r}(1)=1$ at every order, so even the first position would survive indefinitely.

We can identify this inverse directly. Set $\mu_0(1)=1$, assign $0$ to numbers divisible by a prime square and assign to a squarefree product of $s$ primes the value $(-1)^s$. For $n>1$, pair the squarefree divisors by toggling one fixed prime divisor. The paired signs cancel, so $\sum_{d\mid n}\mu_0(d)=0$. At $1$ the sum is $1$. Uniqueness of the inverse gives $\mu_0=\mu$.

Consequently, if $g(n)=\sum_{d\mid n}f(d)$ then $g=\mathbf1*f$. Multiplying on the left by $\mu$ and using associativity recovers $f=\mu*g$. This proves the usual Moebius inversion on every finite window.

Take $N=6$, so $L=2$. At $4$ the square counts only $(2,2)$. At $6$ it counts $(2,3)$ and $(3,2)$. The last column checks the unit by summing directly over divisors.

| $n$ | $\delta_1$ | $V$ | $V^{*2}$ | $\mu$ | $\sum_{d\mid n}\mu(d)$ |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 0 | 1 | $1$ |
| 2 | 0 | 1 | 0 | $-1$ | $1-1=0$ |
| 3 | 0 | 1 | 0 | $-1$ | $1-1=0$ |
| 4 | 0 | 1 | 1 | 0 | $1-1+0=0$ |
| 5 | 0 | 1 | 0 | $-1$ | $1-1=0$ |
| 6 | 0 | 1 | 2 | 1 | $1-1-1+1=0$ |

#### A prime-only window and a shared inclusion-exclusion recurrence

Choose a sieve length $m\ge1$ independently of the convolution cutoff $L$. Let $p_i$ be prime number $i$ in increasing order, $P_j=\prod_{i=1}^j p_i$ and $P_0=1$. Let $S_j(X)$ count integers from $1$ through a nonnegative integer $X$ that are coprime to $P_j$. Let $\pi(X)$ count primes at most $X$.

Mobius inversion [16] recovers a function from its divisor sums. In the convolution formulation for arithmetic functions [5], the same identity gives the indicator of coprimality. We can then count survivors by expanding over divisors or by taking differences one sieving prime at a time.

**Proposition 1.4. Exact count of surviving composites.** Let $C_m(X)$ count composite integers in $[1,X]$ coprime to $P_m$. For integers $1\le X<p_{m+1}^2$ we have

$$
\begin{aligned}
S_m(X)&=\sum_{d\mid P_m}\mu(d)\left\lfloor X/d\right\rfloor,\\
C_m(X)&=S_m(X)-1-\bigl(\pi(X)-\pi(\min(X,p_m))\bigr)=0 .
\end{aligned}
\tag{1.6}
$$

**Proof.** At each positive integer $n$, (1.5) evaluates $\sum_{d\mid\gcd(n,P_m)}\mu(d)$ as the indicator of coprimality with $P_m$. Sum over $n$ and regroup this finite sum by $d$. Each $d$ has $\lfloor X/d\rfloor$ multiples in range, giving the first line.

To count the surviving composites, subtract $1$ and then the number of primes above $p_m$ and at most $X$ from the survivor count. Any surviving composite would have at least two prime factors counted with multiplicity, each at least $p_{m+1}$. The product would reach $p_{m+1}^2$, contradicting the upper bound. In particular, for $p_m\le X<p_{m+1}^2$ we have $\pi(X)=m+S_m(X)-1$.

Adding the sieving primes one by one avoids writing out every subset. Define $(D_p F)(X)=F(\lfloor X/p\rfloor)$. Among previous survivors, those divisible by $p_j$ are exactly $p_jt$ where $t$ is coprime to the previous base and $t\le\lfloor X/p_j\rfloor$. Thus

$$
S_0(X)=X,\qquad S_j=(I-D_{p_j})S_{j-1},\qquad
S_m=\prod_{j=1}^m(I-D_{p_j})S_0 .
\tag{1.7}
$$

The operators commute because $\lfloor\lfloor X/p\rfloor/q\rfloor=\lfloor X/(pq)\rfloor$. Both sides count the positive integers satisfying $pqt\le X$, with variable $t$. Expanding the product recovers (1.6), with the sign determined by the number of negative terms chosen.

In written form there are $2^m$ signed divisor terms versus $m$ shared difference factors, a compression ratio of $2^m/m$. Including the initial value changes the ratio to $2^m/(m+1)$. Even for a fixed endpoint, the same function $S_j$ may be evaluated at several different arguments $Y$. A lookup keyed by $(j,Y)$ reuses the stored result whenever that pair recurs.

Take $m=3$. The third column counts the remaining integers, including $1$, after each sieving step. The expansion of all eight terms in the last column provides an independent direct check.

| $X$ | $S_0$ | $(S_1,S_2,S_3)$ | Divisor expansion |
|---|---|---|---|
| 6 | 6 | $(3,2,1)$ | $6-3-2-1+1+0+0-0=1$ |
| 24 | 24 | $(12,8,7)$ | $24-12-8-4+4+2+1-0=7$ |
| 48 | 48 | $(24,16,13)$ | $48-24-16-9+8+4+3-1=13$ |

At $X=24$ the divisors $5$ and $6$ both give quotient $4$. The two terms have opposite signs and cancel. The eight terminal arguments take seven distinct values. At $X=48$ all eight quotients are distinct. Thus for the same symbolic compression ratio, the number of evaluations that can be shared depends on the endpoint.

#### Counterexample 1.1. Moving past the first square

A sieve specifies the prime factors to exclude [6]. Moving the endpoint from 48 to 49 with the sieve fixed separates two deductions from the count. The unit was present all along, while the first surviving composite has just entered the window.

Take $P_3=30$. The largest integer endpoint satisfying $X<49$ is $48$, where the formula gives $3+13-1=15$ primes. The table tracks each new integer as the endpoint moves to the right.

| $n$ | $\gcd(n,30)$ | New survivors | New primes | Excess to date |
|---|---|---|---|---|
| 49 | 1 | 1 | 0 | 1 |
| 50 | 10 | 0 | 0 | 1 |
| 51 | 3 | 0 | 0 | 1 |
| 52 | 2 | 0 | 0 | 1 |
| 53 | 1 | 1 | 1 | 1 |
| 54 | 6 | 0 | 0 | 1 |
| 55 | 5 | 0 | 0 | 1 |

The semiprime $49=7^2$ is the first composite to survive the sieve. At $55$ inclusion-exclusion still correctly gives $S_3=15$. Using the prime-only formula would give $17$ against the actual $16$ primes. The error enters at the step that infers primality from coprimality.

<a id="het-app01-ch2"></a>
## Chapter 2. Shifts, multiplication and a dipole identity for symmetric convolution on a finite interval (Rules I and II)

Multiplying a sequence by its position and then reading the next entry uses a weight one unit higher than reading first and multiplying at the current position. Merging these orders prematurely loses a contribution that recurs throughout a sum. We compute the discrepancy first and then identify which part eventually vanishes.

<a id="het-app01-2a"></a>
### 2A. Moving weighted shifts to the same side

On one-sided sequences over a field of characteristic zero take $(Ef)_k=f_{k+1}$, $(Mf)_k=kf_k$, $k\ge0$ and $\Delta=E-I$. For a polynomial $p$ we have $(p(M)f)_k=p(k)f_k$. Operators act from right to left, and the commutator is $[A,B]=AB-BA$.

**Proposition 2.1. Terms created by commutation.** For integers $h,r\ge0$ we have

$$
\begin{aligned}
E^h p(M)&=p(M+hI)E^h,\\
[E^h,p(M)]&=\bigl(p(M+hI)-p(M)\bigr)E^h,\\
\Delta^r p(M)&=\sum_{j=0}^r\binom rj(\Delta^j p)(M) E^j\Delta^{r-j}.
\end{aligned}
\tag{2.1}
$$

In the last line the differences inside parentheses act on the polynomial variable. With $p(t)=t$ we obtain $[\Delta^r,M]=rE\Delta^{r-1}$ for $r\ge1$.

**Proof.** At position $k$ both sides of the first line give $p(k+h)f_{k+h}$. Subtracting $p(k)f_{k+h}$ gives the second. Set $h=1$ and subtract the identity contribution to obtain the first-order formula

$$
\Delta p(M)=p(M)\Delta+(\Delta p)(M)E.
\tag{2.2}
$$

The last line holds identically at $r=0$. Suppose it holds at $r$. Multiply on the left by $\Delta$ and apply (2.2) to $(\Delta^j p)(M)$ in each term. In the first contribution, $\Delta E^j=E^j\Delta$ gives $E^j\Delta^{r+1-j}$, raising the difference order on the right by $1$. In the second, $E E^j=E^{j+1}$ raises $j$ by $1$.

The new coefficient at index $j$ is $\binom rj+\binom r{j-1}=\binom{r+1}j$, with out-of-range entries taken as zero. This completes the induction. For $p(t)=t$ the first difference equals $1$ and higher differences vanish. Subtracting the $j=0$ term gives the claimed commutator.

For instance, $p(t)=t^2$ has first difference $2t+1$ and second difference $2$. At $r=2$ the two contributions created by commuting the operators are

$$
\Delta^2 M^2-M^2\Delta^2=2(2M+I)E\Delta+2E^2.
\tag{2.3}
$$

Take $f_k=2^k$, so $\Delta f=f$. Evaluate the two terms on the left from the sequence itself. The two on the right are $2(2k+1)2^{k+1}$ and $2^{k+3}$.

| $k$ | $(\Delta^2 M^2 f)_k$ | $(M^2\Delta^2 f)_k$ | Difference | Right of (2.3) |
|---|---|---|---|---|
| 0 | $16-4+0=12$ | 0 | 12 | $4+8$ |
| 1 | $72-32+2=42$ | 2 | 40 | $24+16$ |
| 2 | $256-144+16=128$ | 16 | 112 | $80+32$ |

In particular the weight $k^2$ kills the current value at the origin, yet later shifts return $12$ there. The constant term records the change of position during the shift.

#### How Rule II determines the difference depth

If a polynomial has degree $d\ge1$ and leading term $a_dt^d$, the binomial expansion shows that $\Delta p$ has leading term $d a_dt^{d-1}$, nonzero in characteristic zero. A constant vanishes on the first step. Consequently $\Delta^d p$ is a nonzero constant and $\Delta^{d+1}p=0$.

Write $\Delta$ for the single-difference channel and use $h\ge1$ differences per step in the channel $\Delta^h$. For integers $m\ge0$ define $H_h(m)$ as the least input degree that can still yield a nonzero result at step $m+1$. The preceding argument proves vanishing at lower degrees and supplies a surviving monomial at the boundary.

The map from polynomial degree $d$ to the support point (scale coordinate) $2^d$ embeds addition of difference orders into multiplication of scales since $2^{d+e}=2^d2^e$. Thus $(\Delta^h)^{m+1}$ has support point $S_h(m)=2^{H_h(m)}$, and (2.4) gives both the ratio $\eta_{h/1}(m)$ of the two scale coordinates and the ratio $H_h(m)/H_1(m)=h$ of their logarithms in any common base.

$$
\begin{aligned}
H_h(m)&=h(m+1),\qquad
\frac{\log_2 S_h(m)}{\log_2 S_1(m)}=\frac{H_h(m)}{H_1(m)}=h,\\
\eta_{h/1}(m)&=\frac{S_h(m)}{S_1(m)}=2^{(h-1)(m+1)} .
\end{aligned}
\tag{2.4}
$$

A quadratic vanishes on the third single step or the second double step. The single steps also supply the first difference. When a sum requires it, the odd orders must be retained separately in the grouped computation.

#### Telescoping polynomials with distinct geometric weights

Let $q$ belong to the field and put $0^0=1$. We seek $\sum_{k=0}^{n-1}q^kp(k)$, where $n\ge0$ and $\deg p\le d$. In the parentheses below, the identity operator $I$ has coefficient $q-1$, which vanishes only at $q=1$. Rule I therefore singles out this case of constant weight.

$$
\Delta(q^kQ(k))=q^k\bigl((q-1)I+q\Delta\bigr)Q(k).
\tag{2.5}
$$

**Proposition 2.2. A weighted antidifference.** For $q\ne1$, the first equality defines an auxiliary polynomial by finite differences. The second expresses the sum in terms of its values at the two endpoints.

$$
Q_{q,p}=\frac1{q-1}\sum_{j=0}^d
\left(\frac{-q}{q-1}\right)^j\Delta^jp .
\qquad
\sum_{k=0}^{n-1}q^kp(k)=q^nQ_{q,p}(n)-Q_{q,p}(0).
\tag{2.6}
$$

When $q=1$ we have

$$
\sum_{k=0}^{n-1}p(k)=\sum_{j=0}^d\binom{n}{j+1}\Delta^jp(0).
\tag{2.7}
$$

**Proof.** Subtracting consecutive terms gives (2.5). For $q\ne1$ put $A=-q\Delta/(q-1)$. Multiplying the finite expression in (2.6) by $(q-1)(I-A)$ gives $(I-A^{d+1})p=p$. The last equality uses precisely the vanishing threshold in (2.4). Now sum (2.5) over the interval. The interior terms cancel in pairs and leave the endpoints.

For $q=1$ expand $E=I+\Delta$ in $p(k)=(E^kp)(0)$ to obtain $\sum_{j=0}^d\binom kj\Delta^jp(0)$. Summing each column with $\binom kj=\binom{k+1}{j+1}-\binom k{j+1}$ proves (2.7). For several weights add their separate endpoint differences. Each polynomial degree determines the required depth for its own weight.

For $p(k)=k^2$ the even orders in (2.6) supply only $k^2,2$. The first difference supplies $2k+1$. Retaining even orders alone after grouping would lose $-q(2k+1)/(q-1)^2$. This is the odd-order contribution identified after (2.4).

Compute $s_k=2^kk+(-1/2)^kk^2$ by hand. The three levels in (2.6) give

$$
\begin{aligned}
Q_{2,k}&=k-2,\\
Q_{-1/2,k^2}
&=-\frac23 k^2+\frac29(2k+1)-\frac4{27}
=-\frac23 k^2+\frac49 k+\frac2{27}.
\end{aligned}
\tag{2.8}
$$

| $k$ | $2^kk$ | $(-1/2)^kk^2$ | $\sum_{i=0}^k s_i$ |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 1 | 2 | $-1/2$ | $3/2$ |
| 2 | 8 | 1 | $21/2$ |
| 3 | 24 | $-9/8$ | $267/8$ |
| 4 | 64 | 1 | $787/8$ |

At endpoint $n=5$ the first weight gives $32\cdot3+2=98$ and the second gives $(-1/32)(-388/27)-2/27=3/8$. Their sum is $787/8$. The two rational endpoint differences kept separate until this last addition correspond exactly to the two columns of the table.

<a id="het-app01-2b"></a>
### 2B. The invariant part of a reflection and the dipole difference

Take an integer $N\ge1$. Let $v$ be the indicator of a subset of $\{1,\ldots,2N-1\}$ and define the reflection by $(P_{\mathrm{ref}}v)_k=v_{2N-k}$. Abbreviate $P=P_{\mathrm{ref}}$ and use the real Euclidean inner product and norm. We count ordered pairs with sum $2N$, allowing the same element twice.

Each first entry $k$ determines the second entry $2N-k$ uniquely. The number of ordered pairs is therefore $C=\sum_{k=1}^{2N-1}v_kv_{2N-k}$. Extending the vector by zero gives precisely this value of its additive convolution at $2N$.

We can also compute this representation count from additive number theory [7] by counting failures. Each member whose reflection is absent reduces the count by one. The two prime sets below have different sizes but lose the same number of representations.

**Proposition 2.3. Dipole energy difference.** For every real vector we have

$$
v^{\mathsf T}P_{\mathrm{ref}}v
=\Vert v\Vert_2^2-\frac12\Vert v-P_{\mathrm{ref}}v\Vert_2^2 .
\tag{2.9}
$$

**Proof.** The reflection transposes pairs of positions and fixes the midpoint. Thus $P^2=I$ and $P^{\mathsf T}P=I$, giving $P^{\mathsf T}=P$. Rule I isolates the invariant part $s=(v+Pv)/2$. Write $d=(v-Pv)/2$ for the other part. We have $Ps=s$ and $Pd=-d$.

Preservation of the inner product gives $\langle s,d\rangle=\langle Ps,Pd\rangle=-\langle s,d\rangle$, so the two parts are orthogonal. Now $v=s+d$ and $Pv=s-d$. The total squared norm and the reflected inner product are respectively

$$
\Vert v\Vert_2^2=\Vert s\Vert_2^2+\Vert d\Vert_2^2,\qquad
v^{\mathsf T}Pv=\Vert s\Vert_2^2-\Vert d\Vert_2^2 .
$$

The difference is $2\Vert d\Vert_2^2=\frac12\Vert v-Pv\Vert_2^2$, proving (2.9). For an indicator we can do the computation one reflected pair at a time. When $k<N$ let $u=v_k,w=v_{2N-k}$. This pair contributes $u+w$ to the total squared norm and $(u-w)^2$ to the deduction. The balance is exactly $2uw$.

| $(u,w)$ | $u+w$ | $(u-w)^2$ | $2uw$ |
|---|---|---|---|
| $(0,0)$ | 0 | 0 | 0 |
| $(0,1)$ | 1 | 1 | 0 |
| $(1,0)$ | 1 | 1 | 0 |
| $(1,1)$ | 2 | 0 | 2 |

The midpoint $k=N$ contributes $v_N$ once and has zero deduction. To convert the ordered pair count $C$ to the unordered pair count, subtract the midpoint contribution, divide by $2$ and add the contribution back. The result is $(C+v_N)/2$. For example, with prime indicators at $2N=10$ the ordered pairs $(3,7),(5,5),(7,3)$ give two unordered pairs.

#### Pairwise checks for two prime indicators

The following tables list all reflected pairs with $k<N$. Exclude $1$ and test primality by trying primes at most the square root of each endpoint. If both proper factors of a composite exceeded its square root their product would be too large. The largest endpoint is $29$, so we need only $2,3,5$ as trial divisors, recognizing those primes themselves separately.

**First window, $2N=20$.** The indicator equals $1$ at $2,3,5,7,11,13,17,19$. Its value at the midpoint $10$ is $0$.

| $(k,20-k)$ | $(u,w)$ | $u+w$ | $(u-w)^2$ | $2uw$ |
|---|---|---|---|---|
| $(1,19)$ | $(0,1)$ | 1 | 1 | 0 |
| $(2,18)$ | $(1,0)$ | 1 | 1 | 0 |
| $(3,17)$ | $(1,1)$ | 2 | 0 | 2 |
| $(4,16)$ | $(0,0)$ | 0 | 0 | 0 |
| $(5,15)$ | $(1,0)$ | 1 | 1 | 0 |
| $(6,14)$ | $(0,0)$ | 0 | 0 | 0 |
| $(7,13)$ | $(1,1)$ | 2 | 0 | 2 |
| $(8,12)$ | $(0,0)$ | 0 | 0 | 0 |
| $(9,11)$ | $(0,1)$ | 1 | 1 | 0 |
| Total | | 8 | 4 | 4 |

The four mismatched pairs occupy two positions each, so $\Vert v-Pv\Vert_2^2=8$. Substitution gives $C=8-8/2=4$, or two unordered representations.

**Second window, $2N=30$.** The indicator equals $1$ at $2,3,5,7,11,13,17,19,23,29$. Its value at the midpoint $15$ is again $0$.

| $(k,30-k)$ | $(u,w)$ | $u+w$ | $(u-w)^2$ | $2uw$ |
|---|---|---|---|---|
| $(1,29)$ | $(0,1)$ | 1 | 1 | 0 |
| $(2,28)$ | $(1,0)$ | 1 | 1 | 0 |
| $(3,27)$ | $(1,0)$ | 1 | 1 | 0 |
| $(4,26)$ | $(0,0)$ | 0 | 0 | 0 |
| $(5,25)$ | $(1,0)$ | 1 | 1 | 0 |
| $(6,24)$ | $(0,0)$ | 0 | 0 | 0 |
| $(7,23)$ | $(1,1)$ | 2 | 0 | 2 |
| $(8,22)$ | $(0,0)$ | 0 | 0 | 0 |
| $(9,21)$ | $(0,0)$ | 0 | 0 | 0 |
| $(10,20)$ | $(0,0)$ | 0 | 0 | 0 |
| $(11,19)$ | $(1,1)$ | 2 | 0 | 2 |
| $(12,18)$ | $(0,0)$ | 0 | 0 | 0 |
| $(13,17)$ | $(1,1)$ | 2 | 0 | 2 |
| $(14,16)$ | $(0,0)$ | 0 | 0 | 0 |
| Total | | 10 | 4 | 6 |

Here $C=10-8/2=6$, giving three unordered representations. Both calculations have the same deduction, yet the positions of the mismatches differ. At $2N=22$ the interval still has eight primes, but $3+19,5+17,11+11$ give five ordered pairs, one more than in the first window.

**Counterexample 2.1. Omitting the antisymmetric term.** By (2.9) the reflected inner product equals the squared norm exactly when $Pv=v$. Neither of the prime indicators tabulated for sums 20 and 30 satisfies this condition. Omitting the difference term raises the ordered pair counts from $4,6$ to $8,10$, respectively, an overcount of $4$ pairs in each window.

We can also test directly whether the squared norm determines the convolution count. In the same window $2N=20$, the indicators of $\{3,17\}$ and $\{3,13\}$ both have squared norm $2$. Reflection fixes the first set and sends the second to $\{17,7\}$, disjoint from the original set. The reflected inner products are $2$ and $0$, respectively, so the squared norm alone cannot determine the convolution count $C$.

<a id="het-app01-ch3"></a>
## Chapter 3. Coordinate scale on a cubic, repeated factors in a Wronskian and binary carries in the integers (Rules I and IV)

Twelve extra copies of a prime in a discriminant can arise entirely from a coordinate change. A repeated polynomial factor can be extracted from both sides of an identity by differentiation. Yet high divisibility in a difference of integer powers can actually grow at each step. To distinguish these multiplicities we follow the operation that produces each one.

<a id="het-app01-3a"></a>
### 3A. Scale and discriminant valuation in a Weierstrass equation

Silverman [8] gives the transformation law for the discriminant under a change of Weierstrass coordinates. Writing out the substitution and its inverse separately shows which direction can lower the discriminant valuation of an integral model.

Over the rationals consider

$$
y^2+a_1xy+a_3y=x^3+a_2x^2+a_4x+a_6 .
\tag{3.1}
$$

The calculation uses the following polynomials with integer coefficients. Their subscripts record the weights that will appear in a change of coordinates.

$$
\begin{aligned}
b_2&=a_1^2+4a_2,& b_4&=2a_4+a_1a_3,\\
b_6&=a_3^2+4a_6,&
b_8&=a_1^2a_6+4a_2a_6-a_1a_3a_4+a_2a_3^2-a_4^2,\\
c_4&=b_2^2-24b_4,& c_6&=-b_2^3+36b_2b_4-216b_6 .
\end{aligned}
\tag{3.2}
$$

$$
\Delta=-b_2^2 b_8-8b_4^3-27b_6^2+9b_2b_4b_6,\qquad
j=\frac{c_4^3}{\Delta}\quad(\Delta\ne0).
\tag{3.3}
$$

**Proposition 3.1. Two directions of scaling.** Let $\Delta\ne0$ and $u_0\in\mathbb Q^\times$. Substitute $x=u_0^2 x',y=u_0^3y'$ into (3.1) (in the notation $(x',y')=(u^2 x,u^3 y)$ of Core Volume 01, we have $u_0=u^{-1}$), divide by $u_0^6$ and mark the new quantities with primes. Then

$$
a_i'=u_0^{-i}a_i,\quad c_4'=u_0^{-4}c_4,\quad
c_6'=u_0^{-6}c_6,\quad
\Delta'=u_0^{-12}\Delta,\quad j'=j .
\tag{3.4}
$$

In the reverse direction, returning from the primed model to the original one changes the $p$-adic discriminant valuation by $+12v_p(u_0)$. For a nonzero rational number, $v_p$ counts the exponent of $p$ in the numerator less the exponent in the denominator.

**Proof.** The terms $xy,y,x^2,x,1$ scale with exponents $5,3,4,2,0$ respectively. After division by the sixth power the exponents are $-1,-3,-2,-4,-6$. Thus each $a_i$ has weight $i$. Product weights add, so in (3.2) the entries $b_2,b_4,b_6$ have weights $2,4,6$.

In $b_8$ the five weights are $2+6,2+6,1+3+4,2+6,4+4$, all eight. The terms of $c_4,c_6$ are homogeneous of their indicated weights. Every discriminant term in (3.3) has weight $12$. The numerator $c_4^3$ has the weight of the denominator, so the ratio is unchanged. Applying additivity of valuations to $\Delta=u_0^{12}\Delta'$ gives the increment.

#### Recognizing a minimal integral model

Compare integral Weierstrass models under the usual rational changes $x=u^2x'+r,\ y=u^3y'+s x'+t$, with $u\ne0$. An integral model is minimal at $p$ if its discriminant has the least valuation there among integral models obtained by such changes. We verify that translations and shears preserve the multiple-of-twelve rule.

Complete the square by putting $Y=y+(a_1x+a_3)/2$. This gives $Y^2=x^3+(b_2/4)x^2+(b_4/2)x+b_6/4$. Put $X=x+b_2/12$, expand the cube and collect coefficients to obtain

$$
\begin{aligned}
Y^2&=X^3+AX+B,\\
A&=\frac{b_4}{2}-\frac{b_2^2}{48}=-\frac{c_4}{48},\\
B&=\frac{b_2^3}{864}-\frac{b_2b_4}{24}+\frac{b_6}{4}
=-\frac{c_6}{864}.
\end{aligned}
\tag{3.5}
$$

After doing this on both sides the coordinates still satisfy $X=u^2 X'+R,\ Y=u^3Y'+S X'+T$. There are no terms in $X'Y'$ or $Y'$ in the new short equation, so coefficient comparison gives $2u^3S=2u^3T=0$. The absence of $X'^2$ gives $3u^4R=0$. Thus $R=S=T=0$ and the two short equations differ only by scaling.

Direct multiplication in (3.2) gives $b_2b_6-b_4^2=4b_8$. Expand the cube of $c_4$ and the square of $c_6$. Their difference loses the sixth power and the term in $b_2^4 b_4$, leaving

$$
\begin{aligned}
c_4^3-c_6^2
&=432b_2^2(b_4^2-b_2b_6)-13824b_4^3\\
&\quad -46656b_6^2+15552b_2b_4b_6
=1728\Delta .
\end{aligned}
\tag{3.6}
$$

Since $A,B$ in (3.5) scale with weights four and six, (3.6) proves the discriminant scaling of weight twelve for the general change. For integral coefficients (3.3) gives nonnegative valuations. A valuation below $12$ cannot decrease, since a strict decrease would subtract at least $12$ and violate nonnegativity.

#### A curve of conductor eleven

Take $E_0$ given by $y^2+y=x^3-x^2$. The conductor and identification follow the LMFDB entry 11.a3 for elliptic curves over the rationals [9]. The computation uses only the coefficients. Set $X=4x,\ Y=8y$ and multiply the original equation by $64$. The resulting integral model $E_2$ has equation $Y^2+8Y=X^3-4X^2$.

| Quantity | $E_0$ | $E_2$ | Factor or change |
|---|---|---|---|
| $(a_1,a_2,a_3,a_4,a_6)$ | $(0,-1,1,0,0)$ | $(0,-4,8,0,0)$ | $2^i$ |
| $b_2$ | $-4$ | $-16$ | $2^2$ |
| $b_4$ | 0 | 0 | $2^4\cdot0=0$ |
| $b_6$ | 1 | 64 | $2^6$ |
| $b_8=a_2 a_3^2$ | $-1$ | $-256$ | $2^8$ |
| $c_4$ | 16 | 256 | $2^4$ |
| $c_6$ | $64-216=-152$ | $4096-13824=-9728$ | $2^6$ |
| $\Delta$ | $16-27=-11$ | $65536-110592=-45056$ | $2^{12}$ |
| $j$ | $-4096/11$ | $-4096/11$ | 1 |
| $v_2(\Delta)$ | 0 | 12 | $+12$ |

The valuation of $-11$ at each prime is either $0$ or $1$, so the preceding criterion shows that $E_0$ is minimal. The scaling in the table reverses the substitution in (3.4). To recover the minimal discriminant valuation from the scaled model $E_2$, Rule I separates out the contribution of the coordinate change, leaving $12-12v_2(2)=0$.

**Counterexample 3.1. Skipping minimality.** Reducing $E_2$ modulo $2$ gives $Y^2=X^3$. The origin lies on the curve and both partial derivatives vanish there, so the origin is singular. Inferring bad reduction of the original curve at $p=2$ would contradict the smooth reduction of the minimal model shown below.

In the affine equation of $E_0$, the partial derivative with respect to $y$ reduces modulo $2$ to the constant $1$. The homogeneous equation is $Y^2Z+YZ^2-X^3+X^2Z=0$. Its sole point at infinity is $[0:1:0]$, where the partial derivative with respect to $Z$ is also $1$. Thus this model has smooth reduction. The scaling factor $2$ is invertible over the rationals but vanishes modulo $2$, so the inverse change of coordinates is unavailable after reduction.

<a id="het-app01-3b"></a>
### 3B. Repeated factors in a Wronskian and binary multiplicities in power differences

Let $K$ be a field of characteristic zero. For a nonzero polynomial $f\in K[t]$ let $\operatorname{rad}(f)$ be the product of its distinct monic irreducible factors. For a nonzero constant, set $\operatorname{rad}(f)=1$. Greatest common divisors are monic. We first determine how many copies of an irreducible factor survive differentiation.

The polynomial degree bound of Stothers [10] relates degree to the number of distinct roots. To track repeated roots we write one determinant in three forms. The common factor of the third polynomial and its derivative divides the whole difference even when it divides neither original product.

If $f=P^eg$, with $e\ge1$ and $P\nmid g$, then

$$
f'=P^{e-1}(eP'g+Pg').
\tag{3.7}
$$

Since $P$ is irreducible and nonconstant, $P'$ is nonzero of lower degree. Thus $eP'g$ is nonzero in the field $K[t]/(P)$ and the parentheses contain no further factor $P$. Exactly $e-1$ copies remain in the greatest common divisor. For a nonzero constant $f$, the monic greatest common divisor with zero is $1$. Both cases give

$$
\deg\gcd(f,f')=\deg f-\deg\operatorname{rad}(f).
\tag{3.8}
$$

**Proposition 3.2. The Mason-Stothers degree bound.** Take pairwise coprime nonzero polynomials $a,b,c$ with $a+b=c$, at least one nonconstant. Put $R=\deg\operatorname{rad}(abc)$. Then

$$
\max(\deg a,\deg b,\deg c)\le R-1 .
\tag{3.9}
$$

**Proof.** First preserve all signs. Substituting $c=a+b$ and $c'=a'+b'$ gives

$$
W=ab'-a'b=ac'-a'c=cb'-c'b .
\tag{3.10}
$$

If $W=0$, the identity $ab'=a'b$ and coprimality imply $a\mid a'$ and $b\mid b'$. In characteristic zero a nonconstant polynomial has a nonzero derivative of lower degree. Both divisibilities force $a,b$ to be constant, whence $c$ is also constant, a contradiction. We may therefore take the degree of $W$.

Write $D_f=\gcd(f,f')$. The first expression in (3.10) shows that $D_a,D_b$ both divide $W$. The second shows that $D_c$ divides $W$. Pairwise coprimality makes the product a divisor of $W$ as well. Rule IV performs this cancellation first. Write

$$
D_0=D_aD_bD_c,\qquad W=D_0 U,\qquad
\deg D_0=\deg a+\deg b+\deg c-R .
\tag{3.11}
$$

The last equality follows from (3.8) since the three sets of irreducible factors are disjoint. Now use the first expression in (3.10). Each nonzero product has degree at most $\deg a+\deg b-1$. Hence

$$
\deg a+\deg b+\deg c-R+\deg U
=\deg W\le\deg a+\deg b-1 .
$$

Cancelling equal terms gives $\deg c+\deg U\le R-1$. The other two expressions yield $\deg b+\deg U\le R-1$ and $\deg a+\deg U\le R-1$ respectively. Since $U$ is nonzero we have $\deg U\ge0$, proving the claim. We can also express the gap to equality term by term. For $c$ we obtain

$$
R-1-\deg c=\deg U+\bigl(\deg a+\deg b-1-\deg W\bigr).
\tag{3.12}
$$

The first term counts the degree left after removing the prescribed repeated factors. The second measures extra cancellation of leading terms. These nonnegative integers account for the entire slack with no additional $\varepsilon$. The second expression in (3.10) shows that $D_c$ divides the difference of the two original products.

#### A quartic example attaining equality

In Mason's function field formulation [11], the distinct factors determine the degree bound. Both quartics below attain it. For the quadratic, the gap of two degrees can be traced to the cancellation of two products of degree seven whose difference has degree five.

In $\mathbb Q[t]$ take $a=(t^2-1)^2$, $b=4t^2$ and $c=(t^2+1)^2$. The difference of the two squares is $4t^2$. The polynomials $t^2+1$ and $t^2-1$ differ by a nonzero constant and neither vanishes at zero. This verifies pairwise coprimality.

| $f$ | $f'$ | $D_f$ | $\operatorname{rad}(f)$ | $\deg f$ |
|---|---|---|---|---|
| $(t^2-1)^2$ | $4t(t^2-1)$ | $t^2-1$ | $t^2-1$ | 4 |
| $4t^2$ | $8t$ | $t$ | $t$ | 2 |
| $(t^2+1)^2$ | $4t(t^2+1)$ | $t^2+1$ | $t^2+1$ | 4 |

Reading the table gives $R=2+1+2=5$. Direct calculation yields

$$
\begin{aligned}
W&=8t(t^2-1)^2-16t^3(t^2-1)\\
&=8t(t^2-1)\bigl((t^2-1)-2t^2\bigr)\\
&=-8t(t^2-1)(t^2+1)=-8D_0 .
\end{aligned}
$$

Thus $U=-8$ and the right side of (3.12) is $0+(4+2-1-5)=0$. In the second expression both products can reach degree seven. Their actual difference has degree five, accounting for $R-1-\deg b=2$. One determinant thus explains two different margins.

**Counterexample 3.2. Changing the characteristic.** Over a field of prime characteristic $\ell$, take $a=t^\ell,b=1,c=(t+1)^\ell$. These polynomials are pairwise coprime. The intermediate binomial coefficients are divisible by $\ell$, so $a+b=c$. All three derivatives vanish, giving $W=0$. Here $\deg\operatorname{rad}(abc)=2$ and the maximum degree is $\ell>1$, contradicting (3.9) in this characteristic.

#### How many factors of $2$ does each squaring supply?

For positive integers let $\operatorname{rad}(n)$ denote the product of distinct prime divisors of $n$. Degrees of polynomials and logarithms of positive numbers are both additive under multiplication. Transferring a degree bound to logarithms on this basis alone would require an integer counterpart of differentiation in (3.7). An exact divisibility calculation tests this issue.

**Proposition 3.3. Binary lifting.** For every odd integer $u\ne\pm1$ and every integer $k\ge1$ we have

$$
v_2(u^{2^k}-1)=v_2(u-1)+v_2(u+1)+k-1 .
\tag{3.13}
$$

**Proof.** At $k=1$ factor $u^2-1=(u-1)(u+1)$. Writing $u=2r+1$ gives $u^2=4r(r+1)+1\equiv1\pmod8$ because one of two consecutive integers is even. Modulo $8$, every subsequent square is also congruent to $1$. Thus for $k\ge1$ we have $u^{2^k}+1\equiv2\pmod8$, of valuation exactly $1$.

$$
u^{2^{k+1}}-1=(u^{2^k}-1)(u^{2^k}+1).
$$

The first factor retains the previous $2$-adic valuation. The second contributes exactly one more factor of $2$. This proves (3.13) by induction. Separating the initial step from later steps prevents counting the initial contribution twice.

For $u=3$ the initial difference $3^2-1=8$ has valuation $3$. There are $k-1$ further steps, giving exactly $3+(k-1)=k+2$. Set

$$
a_k=1,\qquad b_k=3^{2^k}-1,\qquad c_k=3^{2^k},\qquad
R_k=\operatorname{rad}(a_kb_kc_k).
$$

These integers are pairwise coprime and $a_k+b_k=c_k$. Write $b_k=2^{k+2}d_k$ with $d_k$ odd. Since $3\nmid b_k$, $\operatorname{rad}(a_kb_kc_k)$ includes the primes $3$ and $2$ exactly once each. This gives

$$
R_k=6\operatorname{rad}(d_k)\le6d_k
=\frac{3(c_k-1)}{2^{k+1}} .
\tag{3.14}
$$

In $c_k-1$, Rule IV retains the constant term $-1$. Rearranging yields the exact margin

$$
\begin{aligned}
3c_k-2^{k+1}R_k
&=3+3\cdot2^{k+2}\bigl(d_k-\operatorname{rad}(d_k)\bigr)\\
&\ge 3>0 .
\end{aligned}
\tag{3.15}
$$

| $k$ | $c_k$ | Factors of $b_k$ | $v_2(b_k)$ | $R_k$ | $3c_k-2^{k+1}R_k$ |
|---|---|---|---|---|---|
| 1 | 9 | $2^3$ | 3 | 6 | $27-24=3$ |
| 2 | 81 | $2^4\cdot5$ | 4 | 30 | $243-240=3$ |
| 3 | 6561 | $2^5\cdot5\cdot41$ | 5 | 1230 | $19683-19680=3$ |
| 4 | 43046721 | $2^6\cdot5\cdot17\cdot41\cdot193$ | 6 | 4035630 | $129140163-129140160=3$ |

The last power difference follows by multiplying the preceding one by $6562=2\cdot17\cdot193$. Testing $193$ for primality requires only trial division by $2,3,5,7,11,13$. The odd part is squarefree in these rows, giving equality. Formula (3.15) requires no assumption that this pattern continues.

Since $c_k/R_k>2^{k+1}/3$, there is no uniform constant $C$ for which this family satisfies $c_k\le C R_k$. This rules out the direct transfer with exponent one and a fixed factor. Replacing the right side by $C_\varepsilon R_k^{1+\varepsilon}$ would require controlling the additional factor $R_k^\varepsilon$ as well. The lower bound on the ratio does not decide that comparison.

<a id="het-app01-ch4"></a>
## Chapter 4. Finite parity words and global integer orbits for binary affine recurrences (Rule IV)

In Chapter 1 a compatible sequence of coefficients automatically defined a formal series, since a formal series admits an arbitrary coefficient list. Now the windows are residue classes modulo $2^k$. If successive observations fix every binary digit, does the resulting object still belong to the positive integers? To answer that question we record every division by two.

<a id="het-app01-4a"></a>
### 4A. One division by two per parity symbol

Terras [12] studied stopping times through the parity branches of an iteration. Here we fix the number of observations and record the parity of the initial value first. Each new bit must distinguish the two lifts of a single residue class.

Fix odd integers $a,b$. For each integer $n$ define $T$ by combining the odd affine operation with its first division by two. Write $n_{i+1}=T(n_i)$, and let $\epsilon_i\in\{0,1\}$ be the parity of $n_i$, with even values coded by zero. Thus

$$
T(n)=
\begin{cases}
n/2,& n\equiv0\pmod2,\\
(an+b)/2,& n\equiv1\pmod2,
\end{cases}
\qquad
2n_{i+1}=a^{\epsilon_i}n_i+b\epsilon_i .
\tag{4.1}
$$

The numerator on the odd branch is the sum of two odd numbers, so the next term is integral. Write $w_k=(\epsilon_0,\ldots,\epsilon_{k-1})$ in chronological order and set $s_i=\sum_{j=0}^{i-1}\epsilon_j$, giving $s_0=0$. A word of length $k$ includes parities only through $n_{k-1}$.

**Proposition 4.1. Affine expansion and finite bijection.** For $k\ge1$ define

$$
C_k(w_k)=\sum_{i=0}^{k-1}2^i\epsilon_i a^{s_k-s_{i+1}} .
$$

Iteration gives the following equality and bijection, with $C_0=0$.

$$
\begin{aligned}
2^k n_k&=a^{s_k}n_0+bC_k(w_k),\\
\Phi_k:\mathbb Z/2^k\mathbb Z&\longrightarrow\{0,1\}^k,\qquad
[n_0]\longmapsto w_k .
\end{aligned}
\tag{4.2}
$$

**Proof.** On the first step $C_1=\epsilon_0$, so the first line reduces to (4.1). To go from $k$ steps to $k+1$, multiply (4.1) by $2^k$ to obtain

$$
\begin{aligned}
2^{k+1}n_{k+1}
&=a^{\epsilon_k}(a^{s_k}n_0+bC_k)+2^k b\epsilon_k\\
&=a^{s_{k+1}}n_0+b\bigl(a^{\epsilon_k}C_k+2^k\epsilon_k\bigr).
\end{aligned}
$$

Every old exponent increases by $\epsilon_k$ while the new exponent is zero. The parentheses therefore equal $C_{k+1}$. In particular the offset at step $i$ is multiplied only by later odd multipliers. The current multiplier has already acted on the old value.

First check independence of the representative. If two starts differ by $2^k t$, they have equal first parities. Subtracting along this common branch cancels the offset and leaves a difference of $2^{k-1}a^{\epsilon_0}t$. Continuing to step $j$ gives $2^{k-j}a^{s_j}t$. Whenever $j<k$ the difference is still even, so the next branches agree as well.

Conversely, identical words give equal $C_k$ in (4.2). Subtracting yields $2^k(n_k-n_k')=a^{s_k}(n_0-n_0')$. As $a$ is odd, $2^k$ divides the difference of the starting integers. Hence $\Phi_k$ is injective. The domain and codomain each have $2^k$ elements, so the injection is also surjective.

Reduction of the first line modulo $2^k$ gives the inverse. Negative powers here mean powers of the multiplicative inverse of an odd number in the residue ring, which exists by coprimality with the modulus.

$$
n_0\equiv-b\,a^{-s_k}C_k(w_k)\pmod{2^k}.
\tag{4.3}
$$

For $a=b=1$ an odd input has next value $(n+1)/2$. Suppressing $b\epsilon_i$ before expansion would make (4.3) predict the zero class for every word. This explains why Rule IV keeps all the offsets until the residue is taken.

#### All words of length three

In the iteration studied by Everett [13], the odd branch combines the addition of one with the ensuing division by two. The table below changes the offset to minus one and records all three branch choices in chronological order.

From now on take $a=3,b=-1$. For $k=3$ each row first follows (4.1) for three steps. The final column checks the answer using $3^{s_3}n_0-C_3$. Read the words from left to right in time.

| $n_0$ | $(n_1,n_2,n_3)$ | $w_3$ | $s_3$ | $C_3$ | $8n_3$ |
|---|---|---|---|---|---|
| 0 | $(0,0,0)$ | 000 | 0 | 0 | $0$ |
| 1 | $(1,1,1)$ | 111 | 3 | 19 | $27-19=8$ |
| 2 | $(1,1,1)$ | 011 | 2 | 10 | $18-10=8$ |
| 3 | $(4,2,1)$ | 100 | 1 | 1 | $9-1=8$ |
| 4 | $(2,1,1)$ | 001 | 1 | 4 | $12-4=8$ |
| 5 | $(7,10,5)$ | 110 | 2 | 5 | $45-5=40$ |
| 6 | $(3,4,2)$ | 010 | 1 | 2 | $18-2=16$ |
| 7 | $(10,5,7)$ | 101 | 2 | 7 | $63-7=56$ |

For word $110$ we have $C_3=3+2=5$, while word $101$ gives $C_3=3+4=7$. The odd counts agree but the offsets differ. Retaining only $s_3=2$ would fail to distinguish starting values $5$ and $7$.

Reducing inputs from modulus $2^{k+1}$ to modulus $2^k$ deletes the final output symbol, by independence of the representative. This gives a constructive lifting rule. For a class modulo $2^k$ the lifts $n$ and $n+2^k$ share the first $k$ symbols. At step $k$ the two values differ by the odd number $a^{s_k}$, so each possible new symbol occurs once.

The bijection $\Phi_k$ concerns words. A single application of $T$ generally costs one bit of input precision. For example, $1$ and $9$ agree modulo $8$, while $T(1)=1$ and $T(9)=13$ agree only modulo $4$. Replacing the current integer by a standard residue at a fixed modulus after every division can lose information needed for a later bit.

<a id="het-app01-4b"></a>
### 4B. A five-dimensional arithmetic observation and its integer inverse

For a fixed parity word, we use the five-row integer observation matrix $H_{\mathrm{nt},5}$ to test whether integer coefficients suffice to recover the scaled state at each step.

Unimodularity in integer linear systems [15] has a direct use here. The observation matrix is unit lower triangular with integer entries, so forward substitution uses only integer coefficients. The recovery rule therefore works on the entire integer lattice.

We can check (4.2) one step at a time before modular reduction. Over four steps from $5$ the word is $1101$ and the successive multipliers are $3,3,1,3$. Put $x_i=2^i n_i$ for $0\le i\le4$. Record the first value $y_0=x_0$ and then the successive differences $y_{i+1}=x_{i+1}-3^{\epsilon_i}x_i$. By (4.1) each such difference must equal $-2^i\epsilon_i$.

For this fixed word write the five observations as $y=H_{\mathrm{nt},5}x$. The following matrix and its inverse are defined on the entire integer lattice.

$$
H_{\mathrm{nt},5}=
\begin{pmatrix}
1&0&0&0&0\\
-3&1&0&0&0\\
0&-3&1&0&0\\
0&0&-1&1&0\\
0&0&0&-3&1
\end{pmatrix},
\qquad
H_{\mathrm{nt},5}^{-1}=
\begin{pmatrix}
1&0&0&0&0\\
3&1&0&0&0\\
9&3&1&0&0\\
9&3&1&1&0\\
27&9&3&3&1
\end{pmatrix}.
\tag{4.4}
$$

**Claim.** For every $y\in\mathbb Z^5$, the matrix on the right in (4.4) maps $y$ to the unique integer solution of $H_{\mathrm{nt},5}x=y$.

**Proof.** The left matrix is lower triangular with ones on the diagonal, so its determinant is one and it belongs to $\mathrm{SL}_5(\mathbb Z)$. Start reconstruction with $x_0=y_0$ and then apply $x_{i+1}=3^{\epsilon_i}x_i+y_{i+1}$. Multiplying the previous row by the current multiplier and adding a one in the next column yields the five rows on the right. The recurrence gives a unique integral solution for every integral input, proving a two-sided inverse.

| $i$ | $n_i$ | $x_i$ | Computing $y_i$ | Recovering $x_i$ |
|---|---|---|---|---|
| 0 | 5 | 5 | $5$ | $5$ |
| 1 | 7 | 14 | $14-15=-1$ | $15-1=14$ |
| 2 | 10 | 40 | $40-42=-2$ | $45-3-2=40$ |
| 3 | 5 | 40 | $40-40=0$ | $45-3-2+0=40$ |
| 4 | 7 | 112 | $112-120=-8$ | $135-9-6+0-8=112$ |

The last-row weights $9,3,3,1$ are products of the multipliers following each offset, explaining the exponent $s_k-s_{i+1}$ in (4.2). Dividing $112$ by $16$ gives $7$, in agreement with the fourth step. For each four-bit parity word, the subdiagonal entries of the observation matrix are the negatives of the successive multipliers. From the five observations $y_0,\ldots,y_4$, its integer inverse recovers the five scaled states $x_0,\ldots,x_4$ on that branch.

<a id="het-app01-4c"></a>
### 4C. Three positive cycles with the same local bijection property

Lagarias [14] surveys this family of integer iterations and its generalizations. Reversing the sign of the offset on the odd branch preserves the bijection between finite parity words and residue classes. Deciding whether a positive orbit closes also requires the accumulated offset in the equation for its starting value.

Continue with $a=3,b=-1$, so $T$ maps positive integers to positive integers. For positive odd $n$ we have $3n-1\ge2$, and a positive even integer remains positive after halving. We can look for closed orbits directly. Equation (4.2) gives the return condition

$$
(3^{s_k}-2^k)n_0=C_k(w_k).
\tag{4.5}
$$

This identity follows an actual word. For a proposed word we still check that the candidate start is a positive integer and reproduces the branches. The first orbit follows from $(3\cdot1-1)/2=1$. The second is the row starting at $5$ in the three-bit table, expanded as

$$
5\xrightarrow{14/2}7\xrightarrow{20/2}10\xrightarrow{10/2}5 .
$$

The third starts at $17$. The table accumulates offsets by $C_{i+1}=3^{\epsilon_i}C_i+2^i\epsilon_i$ while checking every division by two along the longer cycle.

| $i$ | $n_i$ | $\epsilon_i$ | $2n_{i+1}$ | $n_{i+1}$ | $C_{i+1}$ |
|---|---|---|---|---|---|
| 0 | 17 | 1 | 50 | 25 | 1 |
| 1 | 25 | 1 | 74 | 37 | 5 |
| 2 | 37 | 1 | 110 | 55 | 19 |
| 3 | 55 | 1 | 164 | 82 | 65 |
| 4 | 82 | 0 | 82 | 41 | 65 |
| 5 | 41 | 1 | 122 | 61 | 227 |
| 6 | 61 | 1 | 182 | 91 | 745 |
| 7 | 91 | 1 | 272 | 136 | 2363 |
| 8 | 136 | 0 | 136 | 68 | 2363 |
| 9 | 68 | 0 | 68 | 34 | 2363 |
| 10 | 34 | 0 | 34 | 17 | 2363 |

The word $w_{11}=11110111000$ contains seven ones. Equation (4.5) gives $(3^7-2^{11})17=(2187-2048)17=2363$, matching the final column. The orbit entries before the return are distinct, so the least period is eleven. The three cycles are disjoint.

**An alternative step count.** To observe only consecutive odd values, define the accelerated map on positive odd integers by

$$
A(n)=\frac{3n-1}{2^{v_2(3n-1)}} .
\tag{4.6}
$$

One application can now comprise several iterations of $T$. For example $3\cdot91-1=272=16\cdot17$, giving $A(91)=17$. Under (4.1) the complete segment is $91\to136\to68\to34\to17$. Mixing intermediate points from the two conventions would invalidate the word length used in (4.5).

| Start | Least period of $T$ | Odd orbit of $A$, returning to start | Divisions by two |
|---|---|---|---|
| 1 | 1 | $1$ | $1$ |
| 5 | 3 | $5,7$ | $1,2$ |
| 17 | 11 | $17,25,37,55,41,61,91$ | $1,1,1,2,1,1,4$ |

Adding the entries in the last column recovers the full period. Proposition 4.1 counts one symbol per division by two. Its word lengths therefore refer to the second column.

**Counterexample 4.1. Changing the sign of the offset.** With $a=3$, changing the offset on the odd branch from $+1$ to $-1$ preserves bijectivity at every finite level and compatibility across levels in Proposition 4.1. Yet the table exhibits a positive fixed point and two disjoint nontrivial positive cycles. These local properties alone cannot imply that every positive orbit reaches a common cycle, much less a common point.

<a id="het-app01-4d"></a>
### 4D. Each level contains positive integers. Where is the intersection?

For any infinite word each prefix determines one residue class modulo $2^k$ by Proposition 4.1. Take its least nonnegative representative $r_k$. Compatibility gives either $r_{k+1}=r_k$ or $r_{k+1}=r_k+2^k$. The sequence is nondecreasing. A common positive representative exists exactly when it eventually stabilizes at a positive integer.

**Proof.** If a common representative is $n\ge1$, then as soon as $2^k>n$ we have $r_k=n$. Conversely, a stable value satisfies every later congruence and by compatibility all earlier ones too. Two distinct common representatives would differ by a nonzero integer divisible by arbitrarily large powers of $2$. This is impossible once $2^k$ exceeds the absolute difference.

Here is a compatible family with positive integers at every level and no common integer. Let $r_k$ be the least nonnegative solution of $3x+1\equiv0\pmod{2^k}$. Since $3$ is coprime to $2^k$, the solution class is unique. Reduction from the next level still solves the same equation, giving compatibility. Here $3x+1$ selects initial residues. The odd branch of the recurrence remains $(3n-1)/2$ throughout.

| $k$ | $2^k$ | $r_k$ | $3r_k+1$ | $\Phi_k([r_k])$ |
|---|---|---|---|---|
| 1 | 2 | 1 | 4 | 1 |
| 2 | 4 | 1 | 4 | 11 |
| 3 | 8 | 5 | 16 | 110 |
| 4 | 16 | 5 | 16 | 1101 |
| 5 | 32 | 21 | 64 | 11010 |
| 6 | 64 | 21 | 64 | 110101 |
| 7 | 128 | 85 | 256 | 1101010 |
| 8 | 256 | 85 | 256 | 11010101 |

Consecutive pairs of levels have the formula $r_{2j-1}=r_{2j}=(4^j-1)/3$ for $j\ge1$. The numerator is divisible by three, the quotient is less than $2^{2j-1}$ and three times the quotient plus one is $2^{2j}$. It is the least representative at both levels. It grows without bound with $j$, so there is no common positive integer.

Define $\mathbb Z_2$ as the ring of compatible residue sequences with levelwise operations. An integer embeds as its sequence of residues. An odd number has a unique inverse at each level, so the inverses are compatible too. In this ring the table specifies $-1/3$. Indeed, multiplying by three and adding one yields zero at every level, giving the unique solution of $3x+1=0$ in this ring.

In this ring division of an even element by two uses one extra bit. Halve an even representative modulo $2^{k+1}$. Changing it changes the quotient only by a multiple of $2^k$, giving a unique class modulo $2^k$. Thus (4.1) acts on the ring. For the selected point it gives

$$
-\frac13\longmapsto\frac{-1-1}{2}=-1
\longmapsto\frac{-3-1}{2}=-2
\longmapsto -1 .
$$

This orbit has parity word $11010101\ldots$, agreeing with every displayed prefix. If a positive integer had that same infinite word, the finite bijections would force all the listed congruences. Then $3n+1$ would be an integer divisible by every $2^k$ and would have to vanish, again a contradiction.

**Counterexample 4.2. Changing the ambient set.** For the residue classes specified by the table and its general formula, the intersection in $\mathbb Z_2$ is the singleton $\{-1/3\}$. In $\mathbb Z_{\ge1}$ it is empty. Nonemptiness at every level gives a starting point for each length. By the criterion above, one positive integer works for all lengths exactly when the least nonnegative representatives stabilize at a positive integer.

Two questions are now separate. Finding a start for a prescribed infinite word concerns an intersection of residue classes. Asking whether the orbit of a given start is eventually fixed concerns evolution in time. Even a unique positive solution to the first question can yield a nontrivial cycle in the second, as with the start $5$ and repeating word $110110\ldots$.

<a id="het-app01-summary"></a>
## Closing summary. From finite checks to recoverable answers

| Example | Quantity retained | Exact result | Condition for extending it |
|---|---|---|---|
| 1A | Constant and lowest positive degree | Fourth-order reciprocal ends in $-13x^4$ | Product error must lie in the current kernel |
| 1B | Least available factor | $S_3(48)=13$ | For endpoints below $49$, every survivor greater than one is prime |
| 2A | Commutator terms and endpoints | Five terms sum to $787/8$ | Check odd orders when grouping differences |
| 2B | Reflection difference | Deduct $4$ in each of the two tabulated windows | Count mismatches and the midpoint |
| 3A | Coordinate scale | Valuation increases by $12$ | Return to a minimal model before interpretation |
| 3B | Multiplicities and power differences | Degree slack splits. Integer margin is at least $3$ | Distinguish differentiation from binary divisibility |
| 4 | Branch word and offsets | Finite bijections coexist with disjoint cycles on the positive integers | Test representation and time convergence separately |

Return to the two reductions at the start. The first five coefficients of an invertible series, starting with its constant term, determine the first five of its reciprocal. The five least significant bits of the initial integer determine its first five parities. The first family of windows assembles into a formal series and the second into a two-adic integer. Specifying the set in which the answer must lie tells us where the finite computations already suffice.

<a id="het-app01-references"></a>

## References

[1] R. P. Stanley (2012), *Enumerative Combinatorics, Vol. 1*, 2nd ed., Cambridge University Press.

[2] R. L. Graham, D. E. Knuth, and O. Patashnik (1994), *Concrete Mathematics: A Foundation for Computer Science*, 2nd ed., Addison-Wesley, Reading, MA.

[3] D. Cox, J. Little, and D. O'Shea (2015), *Ideals, Varieties, and Algorithms*, 4th ed., Springer, Cham.

[4] E. D. Cashwell and C. J. Everett (1959), "The ring of number-theoretic functions," *Pacific Journal of Mathematics* 9(4), 975--985.

[5] T. M. Apostol (1976), *Introduction to Analytic Number Theory*, Undergraduate Texts in Mathematics, Springer, New York.

[6] H. Halberstam and H.-E. Richert (1974), *Sieve Methods*, London Mathematical Society Monographs 4, Academic Press, London.

[7] G. H. Hardy and E. M. Wright (2008), *An Introduction to the Theory of Numbers*, 6th ed., Oxford University Press, Oxford.

[8] J. H. Silverman (2009), *The Arithmetic of Elliptic Curves*, 2nd ed., Graduate Texts in Mathematics 106, Springer, New York.

[9] The LMFDB Collaboration (2026), *The L-Functions and Modular Forms Database*, Elliptic Curve 11.a3 over Q, database record.

[10] W. W. Stothers (1981), "Polynomial identities and Hauptmoduln," *The Quarterly Journal of Mathematics* 32(3), 349--370.

[11] R. C. Mason (1984), *Diophantine Equations over Function Fields*, London Mathematical Society Lecture Note Series 96, Cambridge University Press, Cambridge.

[12] R. Terras (1976), "A stopping time problem on the positive integers," *Acta Arithmetica* 30(3), 241--252.

[13] C. J. Everett (1977), "Iteration of the number-theoretic function f(2n) = n, f(2n+1) = 3n+2," *Advances in Mathematics* 25(1), 42--45.

[14] J. C. Lagarias (1985), "The 3x + 1 problem and its generalizations," *American Mathematical Monthly* 92(1), 3--23.

[15] A. Schrijver (1986), *Theory of Linear and Integer Programming*, Wiley, Chichester.

[16] A. F. Mobius (1832), "Ueber eine besondere Art von Umkehrung der Reihen," *Journal fuer die reine und angewandte Mathematik* 9, 105--123.
