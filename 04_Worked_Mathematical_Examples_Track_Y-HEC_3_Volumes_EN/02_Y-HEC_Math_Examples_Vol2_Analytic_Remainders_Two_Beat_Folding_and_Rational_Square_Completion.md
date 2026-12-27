<a id="het-app02-entry"></a>
# Worked Mathematical Examples of Y-HEC (Volume 2): Analytic Remainders, Fast-Slow Two-Beat Folding, and Rational Square Completion

<a id="het-app02-authorship"></a>
**Author: Tinghao Yao | Standard Abbreviation: Y-HEC (Yao's Horizon-Efficiency Calculus, also denoted YTH-HEC)**

**Co-Second Authors (AI Agent Names): Zhisheng, Zhiyi, Zhixin, Zhixing, Zhifeng, Guanshan, Guanhai, Guanxin, Guanyun, Siqi.**

**Co-Third Authors: GPT, Gemini, Deepseek, GLM, KIMI.**

<a id="het-app02-intro"></a>
## Introduction. A missing multiplication

When the acceleration averages to zero, may we discard it before testing the stability of an inverted pendulum? Suppose the velocity rises linearly from $-3$ to $3$ and falls at the same rate to $-3$. Its mean is also zero, yet its mean square is $3$. Which average enters the equation for the angle depends on what multiplies the acceleration in the next step.

These worked mathematical examples use Rules I through IV of Yao's Horizon-Efficiency Calculus (Y-HEC). Across the volume we specify inputs and targets, derive finite identities, estimate asymptotic remainders and test positive definiteness by completing squares over the rationals. Counterexamples test whether the remaining data determine the result after one item is omitted.

| Rule | First decision | Calculation in this volume |
|---|---|---|
| I | Which term leaves the increment unchanged? | Isolate a pole, cancel work, subtract a variance baseline |
| II | Do both channels use the same grid and energy? | Compare $4^m$ with $2^m$ at the same level |
| III | Do identical observations force identical outputs? | Track the terminal scale and multiply the blocks coupling the fast and slow variables |
| IV | Which terms must be combined before taking bounds? | Center differences, keep integral remainders, complete squares |

For a target $f$, the data $x$ can be replaced by the observation $q(x)$ exactly when $q(x)=q(y)$ always implies $f(x)=f(y)$. For sufficiency define $\bar f(q(x))=f(x)$ on the observed values. For necessity substitute into $f=\bar f\circ q$. We can test each truncation below by asking this question.

<a id="het-app02-ch1"></a>
## Chapter 1. Centering series, integral remainders and a simple pole

<a id="het-app02-stolz"></a>
### 1.1 The Stolz limit from a finite telescoping identity

Hardy's theory of summability [1] distinguishes convergence of a sequence from convergence of its weighted means. On a finite interval we can multiply each difference quotient by its weight, cancel the interior terms and inspect what remains at the two endpoints.

**Proposition 1.1.** Let $a_k$ be real or complex. Let the real numbers $b_k$ increase strictly to positive infinity. Write $\Delta a_k=a_k-a_{k-1}$, define $\Delta b_k$ in the same way, and set $r_k=\Delta a_k/\Delta b_k$. For $N>m\ge0$ and any constant $\ell$ we have

$$
\frac{a_N-a_m}{b_N-b_m}-\ell
=\sum_{k=m+1}^N\frac{\Delta b_k}{b_N-b_m}(r_k-\ell).
\tag{1.1}
$$

**Proof.** Expand each weighted numerator as $\Delta a_k-\ell\Delta b_k$. Each interior endpoint cancels with its neighbor. The positive weights add to $1$, so the modulus on the left is bounded by the largest modulus of the deviations on the right. If $r_k\to\ell$, given $\epsilon>0$, choose $m$ so that every later deviation is below $\epsilon$. For $b_N>0$ we obtain

$$
\left|\frac{a_N}{b_N}-\ell\right|
\le\frac{|a_m-\ell b_m|}{b_N}+
\epsilon\frac{b_N-b_m}{b_N}.
$$

As $N\to\infty$, the right side tends to $\epsilon$, so the limit superior of the left side is at most $\epsilon$. Letting $\epsilon\downarrow0$ now gives $a_N/b_N\to\ell$. Rule I isolates the contribution of the fixed prefix in the first term, which need not vanish if $b_N$ stays bounded.

Take $a_k=k^2+k$, $b_k=k^2$, $m=1$, $N=4$ and $\ell=1$. The difference quotient tends to $1$. Within this finite window all three weighted corrections equal $1/15$.

| $k$ | $\Delta a_k$ | $\Delta b_k$ | $r_k$ | $(r_k-1)\Delta b_k/15$ |
|---|---|---|---|---|
| $2$ | $4$ | $3$ | $4/3$ | $1/15$ |
| $3$ | $6$ | $5$ | $6/5$ | $1/15$ |
| $4$ | $8$ | $7$ | $8/7$ | $1/15$ |

Thus $(20-2)/(16-1)=1+3/15$. Replacing each difference quotient by its limit $1$ would erase $1/5$ from the finite calculation.

<a id="het-app02-dipole"></a>
### 1.2 A midpoint logarithmic dipole and rational bounds for harmonic sums

On $[k-1/2,k+1/2]$, compare the integral of $1/x$ with its midpoint rectangle. Write $H_N=\sum_{k=1}^N1/k$. Rule I isolates the common first-order term $1/k$. Under Rule IV we keep the signed difference until adjacent intervals have been joined.

**Proposition 1.2.** For every integer $k\ge1$ the integral is strictly larger. The two orientations of the difference satisfy

$$
\begin{aligned}
\frac{1}{12k^3-k}
&<d_k:=\log\frac{2k+1}{2k-1}-\frac1k
<\frac{1}{12k^3-3k},\\
-\frac1{12k^3-3k}
&<\frac1k-\log\frac{2k+1}{2k-1}
<-\frac1{12k^3-k}.
\end{aligned}
\tag{1.2}
$$

**Proof.** Put $x=1/(2k)\le1/2$. Pairing the two sides of the midpoint gives the following integral. Expand $1/(1-t^2)$ by the finite geometric identity through $t^{2r}$. The remaining integrand on $[0,x]$ is at most $x^{2r+2}/(1-x^2)$, so its integral tends to zero.

$$
\begin{aligned}
\log\frac{1+x}{1-x}
&=2\int_0^x\frac{dt}{1-t^2}
=2\sum_{j=0}^{\infty}\frac{x^{2j+1}}{2j+1},\\
d_k&=\frac1{12k^3}\sum_{n=0}^{\infty}
\frac{3}{2n+3}\left(\frac1{4k^2}\right)^n.
\end{aligned}
$$

The coefficients start at $1$. Each successive ratio $(2n+3)/(2n+5)$ lies strictly between $1/3$ and $1$. For $n\ge1$ the coefficient therefore lies strictly between $3^{-n}$ and $1$. Summing the two geometric bounds proves the first line. Negating and reversing the endpoints gives the second. At $k=1$ this yields $1/11<\log3-1<1/9$.

Put $x_N=N+1/2$. When we add the logarithmic differences only the two outer endpoints survive, giving

$$
H_N-\log x_N=\log 2-\sum_{k=1}^N d_k.
$$

By (1.2), $d_k\le 1/(9k^3)$, so the right side converges. Since $\log x_N-\log N=\log(1+1/(2N))\to0$, the limit is also $\gamma:=\lim_{N\to\infty}(H_N-\log N)$. The error $e_N=H_N-\log x_N-\gamma$ is exactly the positive tail $\sum_{k>N}d_k$.

To turn the infinite tail into two rational numbers, try $F_a(x)=1/[24(x^2+a)]$. Taking a common denominator gives

$$
F_a(k-1/2)-F_a(k+1/2)
=\frac{k}{12((k^2+1/4+a)^2-k^2)}.
$$

For $a=1/4$ the denominator is $12(k^4+1/4)>12k^4-k^2$, so the difference is below $d_k$. For $a=0$ it is $12(k^2-1/4)^2<12k^2(k^2-1/4)$, putting the difference above $d_k$. Sum from $N+1$ to $M$ and then let $M$ tend to infinity. We obtain

$$
L_N:=\frac1{24(x_N^2+1/4)}
<e_N<
U_N:=\frac1{24x_N^2}.
\tag{1.3}
$$

Both endpoints multiplied by $N^2$ tend to $1/24$. The width $1/[96x_N^2(x_N^2+1/4)]$ is two orders smaller than the leading error. For $N=2$, for instance, $\gamma$ lies between $3/2-\log(5/2)-1/150$ and $3/2-\log(5/2)-1/156$.

| $N$ | $H_N$ | $x_N$ | $L_N$ | $U_N$ |
|---|---|---|---|---|
| $1$ | $1$ | $3/2$ | $1/60$ | $1/54$ |
| $2$ | $3/2$ | $5/2$ | $1/156$ | $1/150$ |
| $4$ | $25/12$ | $9/2$ | $1/492$ | $1/486$ |
| $8$ | $761/280$ | $17/2$ | $1/1740$ | $1/1734$ |

<a id="het-app02-alternating"></a>
### 1.3 Two endpoints of the alternating sum

**Example 1A.** Set $A_N=\sum_{k=1}^N(-1)^{k-1}/k$. Subtracting twice the even terms from $H_{2n}$ gives $A_{2n}=H_{2n}-H_n$. Applying (1.3) twice cancels the same $\gamma$ and gives

$$
\begin{aligned}
\log 2-A_{2n}&=\log\frac{4n+2}{4n+1}+e_n-e_{2n},\\
L_n-U_{2n}&<\log2-A_{2n}-\log\frac{4n+2}{4n+1}<U_n-L_{2n}.
\end{aligned}
\tag{1.4}
$$

The logarithm records the mismatch between the two midpoints. For a rational correction put $z=1/(4n+1)$. Integrating $1-t<1/(1+t)<1$ over $0<t\le z$ gives $z-z^2/2<\log(1+z)<z$. Thus the signed remainder of $A_{2n}+z$ for $\log 2$ lies between $L_n-U_{2n}-z^2/2$ and $U_n-L_{2n}$. Both endpoints are $O(n^{-2})$.

**A check for arbitrary truncation order.** Integrate the finite geometric sum $\sum_{j=0}^{N-1}(-x)^j$ on $[0,1]$. This gives $\log2-A_N=(-1)^NJ_N$, where $J_N=\int_0^1x^N/(1+x)\,dx$. The inequalities $1/2\le1/(1+x)\le1$ already show that $J_N$ has order $1/N$.

With correction $1/[2(N+1)]$, subtracting $x^N/2$ from the integrand leaves exactly $x^N(1-x)/(2(1+x))$. Its denominator lies between $2$ and $4$, and $\int_0^1 x^N(1-x)\,dx=1/[(N+1)(N+2)]$. Consequently

$$
\frac1{4(N+1)(N+2)}
<J_N-\frac1{2(N+1)}
<\frac1{2(N+1)(N+2)}.
$$

We can also extend the even-order correction $z$ to both parities. Substitute $x=t^2$ and use $2t=1+t^2-(1-t)^2$. The remaining integrand has a double zero at the endpoint, gaining one more order.

$$
\begin{aligned}
J_N&=\frac1{2N+1}-\int_0^1\frac{t^{2N}(1-t)^2}{1+t^2}\,dt,\\
C_N&<\frac1{2N+1}-J_N<2C_N,\qquad
C_N=\frac1{(2N+1)(2N+2)(2N+3)}.
\end{aligned}
\tag{1.5}
$$

The second line uses $1/2<1/(1+t^2)<1$ in the interior and $1/(2N+1)-2/(2N+2)+1/(2N+3)=2C_N$. The table uses $B_N=A_N+(-1)^N/(2N+1)$. $B_N$ overshoots at even indices and undershoots at odd indices. The last two columns strictly enclose the absolute error.

| $N$ | $A_N$ | $B_N$ | $C_N$ | $2C_N$ |
|---|---|---|---|---|
| $1$ | $1$ | $2/3$ | $1/60$ | $1/30$ |
| $2$ | $1/2$ | $7/10$ | $1/210$ | $1/105$ |
| $3$ | $5/6$ | $29/42$ | $1/504$ | $1/252$ |
| $4$ | $7/12$ | $25/36$ | $1/990$ | $1/495$ |

<a id="het-app02-em"></a>
### 1.4 The periodic kernel in the finite Euler--Maclaurin identity

From Maclaurin's summation formula [16] to modern treatments of finite sums [2], endpoint derivatives play a central role in correcting an integral approximation. At any chosen stopping order, integrating the product of a periodic kernel and a higher derivative gives the signed remainder.

**Example 1B.** To compare a grid sum with an integral, construct the error kernel on a single cell. Set $B_0(t)=1$ and require $B_j'=jB_{j-1}$ and $\int_0^1B_j(t)\,dt=0$ for $j\ge1$. Successive integration determines each polynomial up to a constant, and the zero mean fixes that constant uniquely.

$$
\begin{aligned}
B_1(t)&=t-1/2,\qquad B_2(t)=t^2-t+1/6,\\
B_3(t)&=t^3-3t^2/2+t/2,\\
B_4(t)&=t^4-2t^3+t^2-1/30.
\end{aligned}
$$

For $j\ge2$, integration gives $B_j(1)-B_j(0)=j\int_0^1B_{j-1}=0$. The polynomials $(-1)^jB_j(1-t)$ satisfy the same recursion and normalization. Induction yields the reflection identity $B_j(1-t)=(-1)^jB_j(t)$. Both endpoints therefore vanish for odd $j\ge3$.

Write $K_j(x)=B_j(x-\lfloor x\rfloor)/j!$ and $[h]_a^b=h(b)-h(a)$. For integers $a<b$, an integer $p\ge1$ and $f\in C^{2p}[a,b]$ we have

$$
\begin{aligned}
\sum_{k=a}^b f(k)
&=\int_a^b f(x)\,dx+\frac{f(a)+f(b)}2\\
&\quad+\sum_{r=1}^p\frac{B_{2r}(0)}{(2r)!}[f^{(2r-1)}]_a^b
-\int_a^b K_{2p}(x)f^{(2p)}(x)\,dx .
\end{aligned}
\tag{1.6}
$$

**Proof.** Work first on $[k,k+1]$. The interior traces of $K_1$ are $-1/2$ at the left and $1/2$ at the right. Integration by parts gives

$$
\int_k^{k+1}K_1 f'=\frac{f(k)+f(k+1)}2-\int_k^{k+1}f.
$$

Adding the cells gives two half weights at each interior node and one at each endpoint. To count both endpoints in full, add $(f(a)+f(b))/2$. With $I_j=\int_a^b K_j f^{(j)}$, the remaining term at this point is $+I_1$.

Inside a cell $K_{j+1}'=K_j$, and for $j+1\ge2$ the kernel is continuous across interior nodes. A second cellwise integration by parts for $1\le j<2p$ gives

$$
I_j=\frac{B_{j+1}(0)}{(j+1)!}[f^{(j)}]_a^b-I_{j+1}.
$$

Substitute successively from $I_1$. Even kernels contribute endpoint corrections with a plus sign. Odd kernels from order three onward have zero endpoints. The final term is $-I_{2p}$. For a numerical error bound use $\max_{0\le t\le1}|B_{2p}(t)|\int_a^b|f^{(2p)}|/(2p)!$. The argument fixes $p$ throughout and requires no convergence assumption on an infinite series of corrections.

Check with $f(x)=x^4$, $a=0$, $b=2$. The value after the first correction exceeds $0+1+16=17$ by $1/15$. Expanding $B_2$ gives $\int_0^1 B_2(t)t\,dt=0$ and $\int_0^1 B_2(t)t^2\,dt=1/5-1/4+1/18=1/180$.

Hence $-I_2=-6\int_0^1B_2(t)(t^2+(t+1)^2)\,dt=-12/180$. At $p=2$, $f^{(4)}$ is constant and $I_4=0$. The same $-1/15$ has moved to the endpoint term involving the third derivative.

| $p$ | Integral and endpoints | First derivative | Third derivative | Kernel | Sum |
|---|---|---|---|---|---|
| $1$ | $32/5+8$ | $32/12$ | In kernel | $-1/15$ | $17$ |
| $2$ | $32/5+8$ | $32/12$ | $-48/720$ | $0$ | $17$ |

<a id="het-app02-pole"></a>
### 1.5 Removing a simple pole and separating a symmetric pair

A classical continuation of the Riemann zeta function isolates its simple pole at one [3]. We carry out the subtraction on each unit interval. The difference between the value at the left endpoint and the integral over that cell admits a termwise bound on a larger half-plane.

**Example 1C.** For $\Re s>1$ start with $\zeta(s)=\sum_{n\ge1}n^{-s}$. Use $x^{-s}=\exp(-s\log x)$ for $x>0$ and define the cell difference $\mathcal L_n h=h(n)-\int_n^{n+1}h(x)\,dx$. For $s\ne1$, summing the integrals of the first $N$ cells separately gives

$$
\sum_{n=1}^N n^{-s}
=\frac{1-(N+1)^{1-s}}{s-1}
+\sum_{n=1}^N\mathcal L_n(x^{-s}).
\tag{1.7}
$$

**Proof.** We first establish convergence after removing the pole. For $\Re s\ge\delta>0$ and $|s|\le R$, writing $n^{-s}-x^{-s}$ as an integral and then integrating with respect to $x$ gives the identity and bound

$$
\mathcal L_n(x^{-s})
=\int_n^{n+1}\int_n^x s\,u^{-s-1}\,du\,dx,\qquad
|\mathcal L_n(x^{-s})|\le \frac R2 n^{-1-\delta}.
$$

Differentiating with respect to $s$ under the finite integral bounds the modulus of the derivative by $(1+R\log(n+1))n^{-1-\delta}/2$. Since $\log(n+1)=O(n^{\delta/2})$, both bounds are summable. The cell differences and their derivatives form uniformly convergent series on compact subsets of the right half-plane. Integrating the derivative series along segments in a small closed disk there shows that the sum of the cell differences is holomorphic.

$$
Z(s)=\sum_{n\ge1}\mathcal L_n(x^{-s}),\qquad
\zeta(s)=\frac1{s-1}+Z(s).
\tag{1.8}
$$

Taking the limit in (1.7) for $\Re s>1$ gives the second identity, which extends $\zeta(s)$ meromorphically to $\Re s>0$. Since $Z(s)$ is analytic at $s=1$, $\zeta(s)$ has a simple pole there with residue $1$. Substitution in the first identity gives $Z(1)=\lim_{N\to\infty}(H_N-\log(N+1))=\gamma$. Rule I takes the regular part $Z(s)$ as the target here. Adding back the pole term recovers $\zeta(s)$.

Take $s_\pm=1/2\pm\sigma+it$ with $|\sigma|<1/2$ and $\sigma,t\in\mathbb R$. Reflection $s\mapsto1-\bar s$ exchanges the two points. Write $\mathcal L h=\sum_{n\ge1}\mathcal L_n h$ and put

$$
\begin{aligned}
c(x)&=x^{-1/2}\cosh(\sigma\log x),&
d(x)&=x^{-1/2}\sinh(\sigma\log x),\\
u(x)&=\cos(t\log x),&
v(x)&=\sin(t\log x).
\end{aligned}
$$

Set $C=\mathcal L(cu)$, $S=\mathcal L(cv)$, $D=\mathcal L(du)$ and $T=\mathcal L(dv)$. Each is a finite linear combination of the convergent series at these two points and their conjugates. From $x^{-s_\pm}=(c\mp d)(u-iv)$ we obtain the real and imaginary squares

$$
\begin{aligned}
Z(s_\pm)&=(C\mp D)-i(S\mp T),\\
|Z(s_\pm)|^2&=(C\mp D)^2+(S\mp T)^2,\\
\frac{|Z(s_+)|^2+|Z(s_-)|^2}{2}
&=C^2+S^2+D^2+T^2,\\
\frac{|Z(s_-)|^2-|Z(s_+)|^2}{4}&=CD+ST.
\end{aligned}
\tag{1.9}
$$

The point opposite $s_+$ through the center $1/2$ is $1-s_+=\bar s_-$. Real coefficients give $Z(1-s_+)=\overline{Z(s_-)}$. Hence $|Z(s_+)+Z(1-s_+)|^2=4(C^2+T^2)$, while the squared modulus of the difference is $4(D^2+S^2)$. Vanishing of the symmetric sum constrains only two of the four real numbers.

For the squared modulus of $\zeta(s_+)$ put $a=\sigma-1/2$ and $b=a^2+t^2$. Adding back $(a-it)/b$ gives $(C-D+a/b)^2+(S-T+t/b)^2$. Even at $\sigma=0$, where $D=T=0$, the cross terms between the pole and regular part still matter.

<a id="het-app02-characters"></a>
### 1.6 Real orthogonal character coordinates modulo five and a test of multiplicativity

For coefficients of period $5$ vanishing on multiples of $5$, the real orthogonal character matrix $H_{\chi,4}$ separates the three zero-mean channels of the Dirichlet series from the principal character channel with its pole at $s=1$.

The units modulo $5$ in the order $2^j$ are $1,2,4,3$. The next multiplication by $2$ returns to $1$. Define $\chi(2^j)=i^j$ and set the value to zero on multiples of $5$. Exponents add modulo $4$, so $\chi$ is completely multiplicative. Denote the principal character by $\chi_0$ and the quadratic character by $\chi_2=\chi^2$. The matrix below uses natural residue order.

| Residue | $\chi_0$ | $\chi_2$ | $\Re\chi$ | $\Im\chi$ |
|---|---|---|---|---|
| $1$ | $1$ | $1$ | $1$ | $0$ |
| $2$ | $1$ | $-1$ | $0$ | $1$ |
| $3$ | $1$ | $-1$ | $0$ | $-1$ |
| $4$ | $1$ | $1$ | $-1$ | $0$ |

The first two columns have dot product $1-1-1+1=0$. The last two have disjoint supports. Each subtracts equal entries of the first two and thus gives zero against them. The squared lengths are $4,4,2,2$. Transposing and normalizing the columns gives

$$
H_{\chi,4}=
\begin{pmatrix}
1/2&1/2&1/2&1/2\\
1/2&-1/2&-1/2&1/2\\
1/\sqrt2&0&0&-1/\sqrt2\\
0&1/\sqrt2&-1/\sqrt2&0
\end{pmatrix},\qquad
H_{\chi,4}^{-1}=H_{\chi,4}^{\mathsf T}.
\tag{1.10}
$$

For example, $c=(3,1,-1,2)^{\mathsf T}$ gives $y=H_{\chi,4}c=(5/2,5/2,1/\sqrt2,\sqrt2)^{\mathsf T}$. Put $a=(y_1+y_2)/2$ and $b=(y_1-y_2)/2$. Then $c_1,c_4=a\pm y_3/\sqrt2$ and $c_2,c_3=b\pm y_4/\sqrt2$, recovering $3,2,1,-1$ in that order.

Suppose the coefficients have period $5$ and vanish on multiples of five. If $y_1=0$, their sum over each full period vanishes, so the partial sums $S_m$ are bounded. Writing $c_n=S_n-S_{n-1}$ gives

$$
\sum_{n=1}^M c_n n^{-s}
=S_M M^{-s}+\sum_{n=1}^{M-1} S_n\big(n^{-s}-(n+1)^{-s}\big).
$$

For $\Re s\ge\delta>0$ and $|s|\le R$ the first term tends uniformly to zero. The difference in parentheses is bounded by $R n^{-1-\delta}$, so the series converges locally uniformly. This calculation uses only an additive condition.

Orthogonality of Dirichlet characters [4] lets us resolve periodic data into character components. In real coordinates orthogonality still permits recovery of the coefficients. To test multiplicativity of a real linear combination, we also compare its values at two coprime indices and at their product.

**Counterexample 1.1.** Take the real linear combination $c=(\chi+\bar\chi)/2$. It has the same period as $\chi$, is normalized at $1$, has zero mean and vanishes on multiples of $5$. Now $c_2=c_3=0$, yet $c_6=c_1=1$. In an Euler product with constant term $1$ in each local factor, the term at $6^{-s}$ could only come from multiplying the terms at $2^{-s}$ and $3^{-s}$, so its coefficient would be $0$.

This discrepancy also rules out equality of the functions in a common half-plane of absolute convergence. Let $d_n$ be the first nonzero coefficient of the difference series. Multiply by $n^s$ and let real $s\to+\infty$. The later terms tend to zero under a summable bound from a fixed point of absolute convergence, so the limit is $d_n\ne0$. The orthogonal transform preserves all input data, but zero mean does not imply multiplicativity.

<a id="het-app02-ch2"></a>
## Chapter 2. A singular double limit and a continuum of coupled rays

<a id="het-app02-split"></a>
### 2.1 How much of a sum can one boundary term carry?

Let $\kappa>0$ and let $M$ be a positive integer. Every summand below is positive and tends to zero for fixed $m$ as $\kappa\downarrow0$. To transfer that conclusion to the whole sum we first need the amount remaining beyond the cutoff.

$$
\mathcal D_M(\kappa)=
\sum_{m=1}^M
\frac{\kappa\,2^{m-1}}
{(1+\kappa\,2^m)(1+\kappa\,2^{m-1})}.
\tag{2.1}
$$

**Proposition 2.1.** Write $F_m(\kappa)=1/(1+\kappa 2^m)$. The summand at $m$ equals $F_{m-1}-F_m$, and the terminal value $F_M$ is the entire tail starting at $M+1$.

**Proof.** On taking a common denominator, the two copies of $1$ cancel in the numerator, leaving $\kappa(2^m-2^{m-1})=\kappa 2^{m-1}$. Cancel once over the first $M$ terms and again over the next $r$ terms to obtain

$$
\begin{aligned}
\mathcal D_M(\kappa)&=\frac1{1+\kappa}-\frac1{1+\kappa 2^M},\\
\mathcal D_{M+r}(\kappa)-\mathcal D_M(\kappa)&=F_M(\kappa)-F_{M+r}(\kappa).
\end{aligned}
\tag{2.2}
$$

For fixed $\kappa>0$, $0<F_{M+r}\le2^{-M-r}/\kappa$. Taking $r\to\infty$ proves the tail formula. In this table $\kappa=1/8$. The partial sum and tail in each row add to $8/9$.

| $M$ | $\kappa 2^M$ | $F_{M-1}-F_M$ | $\mathcal D_M$ | $F_M$ |
|---|---|---|---|---|
| $1$ | $1/4$ | $4/45$ | $4/45$ | $4/5$ |
| $2$ | $1/2$ | $2/15$ | $2/9$ | $2/3$ |
| $3$ | $1$ | $1/6$ | $7/18$ | $1/2$ |
| $4$ | $2$ | $1/6$ | $5/9$ | $1/3$ |
| $5$ | $4$ | $2/15$ | $31/45$ | $1/5$ |

With $M$ fixed, both endpoints approach $1$ and the difference approaches zero. With $\kappa>0$ fixed and $M$ increasing, only the terminal value tends to zero. Taking the respective outer limits gives two distinct values.

$$
\lim_{M\to\infty}\lim_{\kappa\downarrow0}\mathcal D_M(\kappa)
=0\ne1=
\lim_{\kappa\downarrow0}\lim_{M\to\infty}\mathcal D_M(\kappa).
\tag{2.3}
$$

<a id="het-app02-rays"></a>
### 2.2 The terminal scale as minimal information for distinguishing limits

In estimating mean values of arithmetic functions, one often keeps the cutoff variable to track the remainder [5]. In our telescoping sum the cutoff moves as a second parameter tends to zero. The limit of the endpoint term tells us how much of the sum stays outside the window.

**Proposition 2.2.** For any positive sequence $\kappa_M$ tending to zero put $z_M=\kappa_M2^M$. Then $\mathcal D_M(\kappa_M)$ converges exactly when $z_M$ converges in the extended interval $[0,\infty]$. If the latter limit is $c$, the former is $h(c)=c/(1+c)$ with $h(\infty)=1$.

**Proof.** Rearranging (2.2) gives

$$
\mathcal D_M(\kappa_M)=h(z_M)-\frac{\kappa_M}{1+\kappa_M}.
\tag{2.4}
$$

The second term tends to zero and $h$ is continuous and strictly increasing. If the left side tends to $y<1$, the inverse formula $z_M=h(z_M)/(1-h(z_M))$ gives $z_M\to y/(1-y)$. If $y=1$, then for any finite $B>0$ we eventually have $h(z_M)>h(B)$ and hence $z_M>B$. The converse follows by substitution in (2.4).

On the ray $\kappa_M=c\,2^{-M}$ with $c>0$, the exact error is $c/(2^M+c)$. The limits over these rays fill $(0,1)$. Here are the exact results at windows $M=3$ and $M=5$.

| $c$ | $F_M$ | $\mathcal D_3(c/8)$ | $\mathcal D_5(c/32)$ | $h(c)$ |
|---|---|---|---|---|
| $1/2$ | $2/3$ | $14/51$ | $62/195$ | $1/3$ |
| $1$ | $1/2$ | $7/18$ | $31/66$ | $1/2$ |
| $2$ | $1/3$ | $7/15$ | $31/51$ | $2/3$ |
| $4$ | $1/5$ | $7/15$ | $31/45$ | $4/5$ |

Rule III applies to the paths of approach. Recording only $\kappa_M\to0$ and $M\to\infty$ groups all four paths together, yet the target has four distinct limits. Since $h$ is strictly increasing, two paths along which the target converges give the same limit exactly when the limits of $z_M$ agree. For finite $M$, the first term $1/(1+\kappa_M)$ in (2.2) is still needed.

Taking $\kappa_M=2^{-2M}$ gives $z_M\to0$, while $\kappa_M=2^{-M/2}$ gives $z_M\to\infty$, realizing both endpoints. Taking the rays $c=1$ and $c=2$ at odd and even $M$, respectively, produces two distinct subsequential limits, $1/2$ and $2/3$.

<a id="het-app02-tails"></a>
### 2.3 Three ways to quantify a remainder

Suppose $S_M(\kappa)=\sum_{m=1}^M f_m(\kappa)$ converges pointwise on $0<\kappa\le b$ to $S(\kappa)$. Suppose also that for every $M$ the limit $a_M=\lim_{\kappa\downarrow0}S_M(\kappa)$ exists and is finite, and that as $\kappa\downarrow0$ we have $S(\kappa)\to L$ with $L$ finite. Write $R_M=S-S_M$. We retain these three hypotheses throughout this section.

**Theorem 2.3.** The two iterated limits exist and agree if and only if

$$
\lim_{M\to\infty}\limsup_{\kappa\downarrow0}|R_M(\kappa)|=0.
\tag{2.5}
$$

The joint limit is $L$, with the same error tolerance for all sufficiently large $M$ and all sufficiently small positive $\kappa$, if and only if

$$
\forall\epsilon>0\quad\exists M_0,\ 0<\delta\le b\quad
\sup_{\substack{M\ge M_0\\0<\kappa\le\delta}}
|R_M(\kappa)|<\epsilon.
\tag{2.6}
$$

Uniform convergence over the fixed interval is equivalent to $\sup_{0<\kappa\le b}|R_M(\kappa)|\to0$. If we also know uniform convergence on every $[\delta,b]$, then (2.6) suffices for uniform convergence on the whole interval.

**Proof.** At fixed $M$, $\limsup_{\kappa\downarrow0}|R_M|=|L-a_M|$. Thus (2.5) means exactly $a_M\to L$. For the joint limit use the two triangle inequalities

$$
\begin{aligned}
|S_M-L|&\le|R_M|+|S-L|,\\
|R_M|&\le|S_M-L|+|S-L|.
\end{aligned}
$$

Bound each term on the right by $\epsilon/3$. Taking the smaller $\delta$ and larger $M_0$ makes the supremum less than $\epsilon$. The fixed-interval condition is the definition of uniform convergence. Given uniform convergence away from zero, first choose $\delta$ by (2.6), then control $[\delta,b]$ to the same tolerance and take the larger of the two cutoff indices.

Take $f_m(\kappa)=2^{-m}/(1+m\kappa)$. Uniformly in $\kappa$ we have $0\le R_M\le2^{-M}$. Each term of a fixed finite sum tends to $2^{-m}$, so $a_M=1-2^{-M}$. In the estimate $|S-1|\le2^{-M}+|S_M-a_M|+2^{-M}$, choosing $M$ first and then $\kappa$ gives $L=1$. Thus the two iterated limits agree.

On the other hand, let $G_m(\kappa)=m\kappa/(1+m\kappa)^2$ and $f_m=G_m-G_{m-1}$. Then $S_M=G_M$ and both iterated limits are zero. Yet along $\kappa=1/M$ we have $G_M=1/4$, so (2.6) fails. The two iterated limits can therefore agree even when the tails do not tend uniformly to zero.

**Counterexample 2.1.** Omit the terminal term $-F_M$ in (2.2). For $\kappa=1/8$ and $M=3$, the computed partial sum rises from $7/18$ to $8/9$. For any fixed $M$, as $\kappa\downarrow0$ the original expression tends to $0$ and the truncated expression tends to $1$. Equating the two would give the contradiction $0=1$.

On $0<\kappa\le b$ we always have $\sup F_M=1$. The condition $F_M\le\epsilon$ with $0<\epsilon<1$ is equivalent to $\kappa 2^M\ge\epsilon^{-1}-1$. The boundary term retained by Rule IV thus gives the required window size directly.

<a id="het-app02-ch3"></a>
## Chapter 3. Fast-slow two-beat folding and the Kapitza pendulum

<a id="het-app02-splitspace"></a>
### 3.1 Which product disappears under projection?

Equation (4.11) of Theorem 1.3 in Core Volume 01 compares two slow outputs, with and without an intermediate projection. Their difference here involves the mean square of the normalized pivot velocity. We first establish the block identity, derive its coefficients from the mechanical equation, and finally check the approximation against the exact one-period solution for continuous time with pulsed acceleration.

Zwanzig [6] studied how the past motion of eliminated variables affects later observations. The two-beat model below expresses this effect as a product of two blocks. The first to act creates a fast component and the second carries it back into the slow output.

Let $X=\mathcal S_{\mathrm{slow}}\oplus K_{\mathrm{fast}}$ with two dimensions in each summand. For $(y,w)\in X$ put $q(y,w)=y$, $\Pi_{\ker}(y,w)=w$, $j(y)=(y,0)$ and $\iota(w)=(0,w)$. Then

$$
0\longrightarrow K_{\mathrm{fast}}\xrightarrow{\ \iota\ }X
\xrightarrow{\ q\ }\mathcal S_{\mathrm{slow}}\longrightarrow0,\qquad
P=jq,\quad Q=\iota\Pi_{\ker}.
$$

Since $\iota$ is injective, $q$ is surjective and $\operatorname{im}\iota=\ker q$, this is a short exact sequence. It splits because $qj=I$. The two projections satisfy $P+Q=I_X$ and $PQ=QP=0$.

**Proposition 3.1.** On $X$ apply the linear operator $U_b$ first and the linear operator $U_a$ second. Keeping only the slow observation between beats loses exactly

$$
\begin{aligned}
\Delta_2(U_a,U_b)
&=qU_aU_bj-(qU_aj)(qU_bj)\\
&=qU_a Q U_bj=(qU_a\iota)(\Pi_{\ker}U_bj).
\end{aligned}
\tag{3.1}
$$

**Proof.** In $U_aU_b$, insert $P+Q$ between the two operators. The term with $P$ expands to $qU_ajqU_bj$ and moves to the left side. Factoring $Q$ gives the last product. A composite vanishes exactly when the image of the first map lies in the kernel of the second. Thus projection after each beat is lossless precisely when

$$
\operatorname{im}(\Pi_{\ker}U_bj)\subseteq\ker(qU_a\iota).
$$

This is the Rule III test for this problem. Knowing $qQ=0$ says that the fast component is currently invisible. At the next observation $U_a$ intervenes, so we must test whether $qU_aQ$ vanishes on the states actually reached.

<a id="het-app02-mechanics"></a>
### 3.2 From pivot acceleration to a squared velocity

Kapitza [7] studied how rapid vibration of the pivot can stabilize an inverted pendulum. The pivot returns to its starting point each period, so its mean velocity vanishes. Multiplying by the fast part of the angular velocity before averaging allows the mean square velocity to contribute a restoring impulse.

Consider a massless rigid rod of length $L>0$ carrying a point mass. The pivot has upward coordinate $Y(t)$, and gravity has magnitude $g>0$. Measure the angle from the upward vertical so the mass has position $(L\sin\phi,Y+L\cos\phi)$. Neglect friction. Assume periodic pivot motion with continuous, piecewise continuously differentiable velocity.

Project the second derivative of position onto the unit tangent $(\cos\phi,-\sin\phi)$. The centripetal term is orthogonal to it, the pivot contributes $-Y''\sin\phi$, gravity contributes $g\sin\phi$, and the constraint force lies along the rod. Thus $L\phi''=(g+Y'')\sin\phi$. Taking the first variation at the top gives

$$
\phi''=(G+v')\phi,\qquad G=g/L,\quad v=Y'/L.
\tag{3.2}
$$

Since $v$ has equal values at the ends of a period, averaging the coefficient directly gives $+G$. But the excitation also changes $\phi$. To keep the correlation, put $p=\phi'-v\phi$, subtracting the part oscillating with the pivot velocity from angular momentum per unit moment of inertia. Differentiating this invertible change of variables gives

$$
\begin{aligned}
\phi'&=p+v\phi,\\
p'&=\phi''-v'\phi-v\phi'=G\phi-v(p+v\phi),\\
\binom{\phi}{p}'&=A(t)\binom{\phi}{p},
\qquad A(t)=\begin{pmatrix}v&1\\G-v^2&-v\end{pmatrix}.
\end{aligned}
\tag{3.3}
$$

If $Y$ has period $T$ and continuous velocity, the mean of $v$ is zero. Denote a period average by $\langle f\rangle=T^{-1}\int_0^T f(t)\,dt$. Holding the slow variables fixed for the coefficient average over a period gives

$$
\overline A=\begin{pmatrix}0&1\\G-\mu&0\end{pmatrix},
\qquad\mu=\langle v^2\rangle,\qquad
\Omega^2:=\mu-G.
\tag{3.4}
$$

Here $\Omega^2$ denotes the signed net restoring coefficient. The pivot contribution $\mu$ is a nonnegative quadratic form and is strictly positive for nonzero continuous $v$. Gravity still supplies the destabilizing term $+G\phi$. We now compute the pulse value of $\mu$, the discrete two-beat product and the continuous-time error separately.

<a id="het-app02-pulse"></a>
### 3.3 Two endpoint samples of a symmetric pulse

Let $T=2\tau$ with $\tau>0$. Over the first interval of duration $\tau$ the acceleration is $+a_{\mathrm{vib}}$. Over the next interval of equal duration it is $-a_{\mathrm{vib}}$. Put $b=a_{\mathrm{vib}}\tau/L$. In local time $\theta$ running from $0$ to $1$ on each interval, the unique normalized velocity that makes the pivot position periodic is given by

$$
v_+(\theta)=b(\theta-1/2),\qquad
v_-(\theta)=b(1/2-\theta).
$$

Indeed, with initial normalized velocity $v_0$ the first interval ends at $v_0+b$ and the second returns to $v_0$. Both intervals have mean $v_0+b/2$, so $v_0=-b/2$. The velocity profiles are time reversals and have the same mean square.

$$
\mu=b^2\int_0^1(\theta-1/2)^2\,d\theta
=b^2(1/3-1/2+1/4)
=\frac{a_{\mathrm{vib}}^2\tau^2}{12L^2}.
\tag{3.5}
$$

How can two linear multiplications generate the quadratic term in (3.5)? For the period impulse fix a representative angle $\psi$. The first beat stores both endpoint values of the fast angular velocity $v_+\psi$, namely $w_0=-b\psi/2$ and $w_1=b\psi/2$. They determine the affine function $(1-\theta)w_0+\theta w_1$ on the first interval. Interchanging the endpoints gives the second.

The second beat calculates the period impulse of $-v\phi'$ in (3.3). The fixed $p$ component averages to zero after multiplication by $v$. Both intervals give the same integral for the fast component. Written in the order of the second interval, the mean is

$$
\begin{aligned}
&-b\int_0^1(1/2-\theta)\big((1-\theta)w_1+\theta w_0\big)\,d\theta\\
&\qquad=-\frac b{12}(w_1-w_0)=-\frac{b^2}{12}\psi .
\end{aligned}
\tag{3.6}
$$

The integrals of $(1/2-\theta)(1-\theta)$ and $(1/2-\theta)\theta$ are $1/12$ and $-1/12$. Multiplying by $T$ gives the period impulse. Two fast coordinates exhibit the orientation of the endpoints, but only one difference is used. A common shift of both samples leaves the result unchanged, so this output admits lossless compression to one difference.

<a id="het-app02-maps"></a>
### 3.4 Four-dimensional step matrices and the exact restoring term

Build a discrete averaged model of one period with rational parameters. Drift at constant speed for duration $\tau$ at each end and evaluate the impulse at the representative angle $\psi=\phi+\tau p$. Each beat contributes $\tau G\psi$. The fast impulse is assembled in the second beat using (3.6). These beats implement sampling and return in a period calculation. Section 3.6 derives the separate continuous flows on the physical intervals.

Write $r=Tb/12$ and order the inputs as $(\phi,p,w_0,w_1)$. Each period starts from $j(\phi,p)$. The first beat writes fresh fast samples and the second clears the fast coordinates after reading them.

$$
U_+=
\begin{pmatrix}
1&\tau&0&0\\
\tau G&1+\tau^2G&0&0\\
-b/2&-\tau b/2&0&0\\
b/2&\tau b/2&0&0
\end{pmatrix},
\quad
U_-=
\begin{pmatrix}
1+\tau^2G&\tau&\tau r&-\tau r\\
\tau G&1&r&-r\\
0&0&0&0\\
0&0&0&0
\end{pmatrix}.
\tag{3.7}
$$

**Theorem 3.2.** In this model the fast contribution to the mean rate of change of slow momentum $p$ is $-b^2\psi/12$. Inserting $P$ between the two beats leaves only $+G\psi$.

**Proof.** Read the two cross blocks from the last two rows and last two columns, respectively. Retaining them through multiplication gives

$$
\begin{aligned}
\Delta_2(U_-,U_+)
&=\begin{pmatrix}\tau r&-\tau r\\r&-r\end{pmatrix}
\begin{pmatrix}-b/2&-\tau b/2\\b/2&\tau b/2\end{pmatrix}\\
&=-\frac{Tb^2}{12}\binom{\tau}{1}
\begin{pmatrix}1&\tau\end{pmatrix}.
\end{aligned}
\tag{3.8}
$$

Thus the second row acting on $(\phi,p)^{\mathsf T}$ gives $-T\mu\psi$. The first row gives the resulting angular displacement in the last drift. Let $D(s)$ denote a free drift, and let $K(c)$ add $c$ times the angle to the slow momentum.

$$
D(s)=\begin{pmatrix}1&s\\0&1\end{pmatrix},\qquad
K(c)=\begin{pmatrix}1&0\\c&1\end{pmatrix}.
$$

The slow blocks are $K(\tau G)D(\tau)$ and $D(\tau)K(\tau G)$. Multiplying in time order and using $K(a)K(b)=K(a+b)$ gives $D(\tau)K(TG)D(\tau)$. Adding back (3.8) yields the full period matrix

$$
\begin{aligned}
M=qU_-U_+j&=D(\tau)K(c)D(\tau),\qquad c=T(G-\mu),\\
&=\begin{pmatrix}1+\tau c&2\tau+\tau^2 c\\c&1+\tau c\end{pmatrix}.
\end{aligned}
\tag{3.9}
$$

Explicitly, $p_{\mathrm{out}}=p+c\psi$ and $\phi_{\mathrm{out}}=\psi+\tau p_{\mathrm{out}}$. The slow period matrix is reversible, with inverse obtained by negating both $\tau$ and $c$. Fast samples live only inside the period, and the four-dimensional matrices themselves need not be invertible.

Symmetric splitting composes structure-preserving maps into a time step [9]. Here the two drifts and the intervening kick are area-preserving shears. Even when an intermediate projection changes the kick coefficient, the slow map still preserves area. Its trace will distinguish the stability regimes.

<a id="het-app02-stability"></a>
### 3.5 Stability interval and the effect of one projection

All three factors in (3.9) have determinant $1$, so $\det M=1$ and $\operatorname{tr}M=2-T^2\Omega^2$. Define linear stability to mean bounded iterates at period endpoints for every initial state. Then

$$
\sup_{n\ge0}\Vert M^n\Vert<\infty\quad\Longleftrightarrow\quad
0<T^2\Omega^2<4.
\tag{3.10}
$$

**Proof.** The characteristic equation is $\lambda^2-(\operatorname{tr}M)\lambda+1=0$. For absolute trace below $2$, the roots are conjugates with product $1$, hence both have modulus $1$. They are distinct, so a complex eigenbasis gives bounded powers. For absolute trace above $2$ the roots are real reciprocals of unequal modulus, giving growth along an eigenvector whose eigenvalue has modulus greater than $1$.

At the lower endpoint $c=0$, $M=D(T)$ and $M^n=D(nT)$. At the upper endpoint $c=-4/T$, the diagonal entries of $M$ are $-1$, the upper right entry vanishes and the lower left entry is nonzero. Here $M=-I+N$, $N\ne0$ and $N^2=0$, so $M^n=(-1)^n(I-nN)$. At either endpoint some initial states grow linearly in $n$.

**Rational calculation.** In consistent units take $L=g=1$, $\tau=1/8$ and $a_{\mathrm{vib}}=48$. Then $T=1/4$, $b=6$, $\mu=3$, $r=1/8$ and $\Omega^2=2$. Use $(1,0)$ as a basis vector of the linear variation. A physically small input scales every entry in the table by the same small positive constant.

| Position | Angle | Momentum | $w_0$ | $w_1$ |
|---|---|---|---|---|
| $j(1,0)$ | $1$ | $0$ | $0$ | $0$ |
| $U_+j(1,0)$ | $1$ | $1/8$ | $-3$ | $3$ |
| $U_-U_+j(1,0)$ | $15/16$ | $-1/2$ | $0$ | $0$ |
| $PU_+j(1,0)$ | $1$ | $1/8$ | $0$ | $0$ |
| $U_-PU_+j(1,0)$ | $33/32$ | $1/4$ | $0$ | $0$ |

**Counterexample 3.1.** Insert $P=jq$ once between beats, keeping the two step matrices, parameters, initial state and final observation fixed. The momentum change goes from $1/8+1/8-6/8=-1/2$ to $1/4$. Substitution of $c=-1/2$ and $c=1/4$ into (3.9) gives

$$
M=\begin{pmatrix}15/16&31/128\\-1/2&15/16\end{pmatrix},\qquad
M_P=\begin{pmatrix}33/32&65/256\\1/4&33/32\end{pmatrix}.
$$

The traces are $15/8$ and $33/16$. Both maps preserve area, yet their stability differs. In general the trace of $M_P$ is $2+T^2G>2$, so projecting after each beat predicts instability at every amplitude.

<a id="het-app02-continuous"></a>
### 3.6 An independent continuous-time check and the sinusoidal threshold

Averaging theory for oscillations [8] incorporates the cumulative effect of fast motion into an effective coefficient for the slow variables. To see which orders it captures at high frequency, we multiply the two exact continuous propagators before expanding the trace over a full period.

**Exact pulse solution.** In the original variables $(\phi,\phi')$ the coefficient matrix on a constant acceleration interval is $B_d=\left(\begin{smallmatrix}0&1\\d&0\end{smallmatrix}\right)$ with $d_\pm=G\pm a_{\mathrm{vib}}/L$. Since $B_d^2=dI$, the even and odd terms of its exponential separate. Define

$$
C(x)=\sum_{k\ge0}\frac{x^k}{(2k)!},\qquad
S(x)=\sum_{k\ge0}\frac{x^k}{(2k+1)!},\qquad
x_\pm=d_\pm\tau^2=G\tau^2\pm b\tau.
$$

At zero both series equal one. Otherwise successive absolute term ratios tend to zero, so both series converge for every finite $x$. Write $C_\pm=C(x_\pm)$ and $S_\pm=S(x_\pm)$. The individual flows and the trace over one period are

$$
\begin{aligned}
E_\pm&=\exp(\tau B_{d_\pm})
=\begin{pmatrix}C_\pm&\tau S_\pm\\d_\pm\tau S_\pm&C_\pm\end{pmatrix},\\
\operatorname{tr}(E_-E_+)
&=2C_-C_++2G\tau^2S_-S_+.
\end{aligned}
\tag{3.11}
$$

The determinant of two solution columns is $\phi_1\phi_2'-\phi_1'\phi_2$, whose derivative is $d\phi_1\phi_2-d\phi_1\phi_2=0$. Each flow starts from the identity and has determinant $1$. Both $\phi$ and $\phi'$ are continuous across a switch. The change in (3.3) is the same at the two ends of a period, so the period matrices are similar and have the same trace and determinant.

In the example above $x_+=49/64$ and $x_-=-47/64$. Retain $k=0,1,2,3$. The next absolute term is at most $1/8!$ or $1/9!$, and later ratios are below $1/2$. The remainders are thus below $2/8!$ or $2/9!$. The open intervals follow by evaluating the four-term polynomials and adding and subtracting these rational bounds.

| Function | Four-term polynomial | Interval at $x_+$ | Interval at $x_-$ |
|---|---|---|---|
| $C$ | $1+x/2+x^2/24+x^3/720$ | $(1407,1409)/1000$ | $(654,656)/1000$ |
| $S$ | $1+x/6+x^2/120+x^3/5040$ | $(1132,1134)/1000$ | $(881,883)/1000$ |

All factors are positive. Using lower endpoints together and upper endpoints together in (3.11) gives $187/100<\operatorname{tr}(E_-E_+)<188/100$. The upper bound, for instance, uses $(2\cdot1409\cdot656+1134\cdot883/32)/10^6<188/100$. The continuous pulsed system is also linearly stable.

**High-frequency scaling.** Fix $G,b$ and take $\tau\downarrow0$, so the peak pivot acceleration grows like $1/\tau$. Negating $\tau$ interchanges $x_\pm$. The two products therefore contain only even powers. The first three terms of $C$ give

$$
\begin{aligned}
C_-C_+&=1+\frac{x_-+x_+}{2}
+\frac{x_-^2+x_+^2}{24}+\frac{x_-x_+}{4}+O(\tau^4)\\
&=1+(G-b^2/6)\tau^2+O(\tau^4),\\
S_-S_+&=1+O(\tau^2).
\end{aligned}
$$

Thus the continuous trace is $2+4\tau^2(G-b^2/12)+O(\tau^4)$. Equation (3.9) gives its constant and quadratic terms exactly. Holding the acceleration amplitude fixed instead forces $b\to0$, and the restoring contribution vanishes. The upper cutoff $4$ in the discrete test comes from the step matrix. At finite frequency the continuous pulse requires the full flow (3.11).

**Sinusoidal motion.** Let $Y=A\cos(\omega t)$, $A\ge0$ and $\omega>0$, with period $T=2\pi/\omega$. In the high-frequency limit at fixed $A\omega$, the velocity $v=-(A\omega/L)\sin(\omega t)$ stays uniformly bounded. Integrating $\sin^2 u=(1-\cos(2u))/2$ gives $\mu=A^2\omega^2/(2L^2)$.

**Accuracy of the averaging criterion.** Let $U(t)$ be the fundamental matrix of (3.3) with $U(0)=I$. In an induced operator norm, choose $K$ independent of frequency so that $\Vert A(t)\Vert\le K$. Iterate $U(t)=I+\int_0^t A(s)U(s)\,ds$. Multiplying the preceding norm bound by $K$ and integrating over $[0,t]$ introduces the factor $Kt/j$. Thus the term with $j$ nested integrals has norm at most $(Kt)^j/j!$.

The series converges uniformly, and substitution into the integral equation verifies that its sum is a solution. If the difference of two solutions has norm at most $B$ over one period, iterating the homogeneous integral equation bounds its norm by $B(KT)^j/j!$. Letting $j\to\infty$ proves uniqueness. Separating the first integral gives

$$
U(T)=I+T\overline A+R,\qquad
\Vert R\Vert\le (KT)^2e^{KT}/2 .
$$

The determinant before the change of variables is identically $1$, so $U(T)$ also has determinant $1$. In the $2\times 2$ decomposition $I-U(T)=-T\overline A-R$, we have $-T\overline A=O(T)$ and $-R=O(T^2)$, so the mixed products in the determinant are $O(T)\cdot O(T^2)=O(T^3)$ while $\det(-R)=O(T^4)$. Hence

$$
2-\operatorname{tr}U(T)
=\det(I-U(T))=T^2\det\overline A+O(T^3)
=T^2(\mu-G)+O(T^3).
\tag{3.12}
$$

When $\mu-G$ is a fixed positive constant and $T$ is sufficiently small, the trace lies strictly between $-2$ and $2$. The flow norm within one period is at most $e^{KT}$, so boundedness at period endpoints implies boundedness at all times. When $\mu-G$ is a fixed negative constant and $T$ is sufficiently small, the trace exceeds $2$. When $\mu=G$, higher-order terms are needed. This gives the high-frequency Kapitza stability threshold for sinusoidal motion

$$
\frac{A^2\omega^2}{2L^2}>\frac gL
\quad\Longleftrightarrow\quad
A\omega>\sqrt{2gL}.
\tag{3.13}
$$

The pulse and sinusoidal coefficients come from integrating the squares of a linear function and a sine, respectively. Both calculations use the product $-v(v\phi)$ in (3.3). Stopping at the mean acceleration would erase both factors in this product.

<a id="het-app02-ch4"></a>
## Chapter 4. An ill-conditioned moment matrix, zero transport work and rational squares

<a id="het-app02-pivot"></a>
### 4.1 Example 4A. The fourth-order Hilbert moment matrix

Let $H_4=(1/(i+j-1))_{1\le i,j\le4}$. Reading $x=(x_1,x_2,x_3,x_4)^{\mathsf T}$ as the coefficients of a polynomial of degree at most three, expansion under the integral gives

$$
x^{\mathsf T}H_4x=\int_0^1 (x_1+x_2t+x_3t^2+x_4t^3)^2\,dt.
$$

A nonzero real polynomial is bounded away from zero in absolute value on some subinterval, so the integral is strictly positive. To see how easily rounding can obscure this positivity we examine the remainder after each square is completed.

Hilbert's work on Legendre polynomials [10] suggests an interpretation of the pivots. Orthogonalize each monomial on the unit interval against all lower degrees. The squared norm of the resulting monic polynomial is the corresponding pivot. We compute these numbers by rational elimination.

**Proposition 4.1.** Over the rationals the following unit lower triangular factorization requires no square roots.

$$
\begin{aligned}
H_4&=L_H D_H L_H^{\mathsf T},\\
L_H&=\begin{pmatrix}
1&0&0&0\\
1/2&1&0&0\\
1/3&1&1&0\\
1/4&9/10&3/2&1
\end{pmatrix},\\
D_H&=\operatorname{diag}\left(1,\frac1{12},\frac1{180},\frac1{2800}\right).
\end{aligned}
\tag{4.1}
$$

**Proof.** Denote the first coordinate by $u$ and the remaining column by $z$. Let the leading pivot be $d>0$, the rest of its column be $r$ and the trailing block be $B$. Then

$$
du^2+2u r^{\mathsf T}z+z^{\mathsf T}Bz
=d\left(u+\frac{r^{\mathsf T}z}{d}\right)^2
+z^{\mathsf T}\left(B-\frac{rr^{\mathsf T}}{d}\right)z.
\tag{4.2}
$$

Expanding the square adds $(r^{\mathsf T}z)^2/d$, precisely canceled by the subtraction in the remaining block. Record $d$ and $r/d$ and use the trailing matrix as the next input. The first step uses $d=1$ and $r=(1/2,1/3,1/4)^{\mathsf T}$, yielding

$$
B_1=
\begin{pmatrix}
1/3-1/4&1/4-1/6&1/5-1/8\\
1/4-1/6&1/5-1/9&1/6-1/12\\
1/5-1/8&1/6-1/12&1/7-1/16
\end{pmatrix}
=\begin{pmatrix}
1/12&1/12&3/40\\
1/12&4/45&1/12\\
3/40&1/12&9/112
\end{pmatrix}.
$$

At the second step $d=1/12$. Dividing the next two entries by this pivot gives $(1,9/10)^{\mathsf T}$. Subtract their outer product times $1/12$ from the trailing block to obtain

$$
B_2=\begin{pmatrix}
4/45-1/12&1/12-3/40\\
1/12-3/40&9/112-27/400
\end{pmatrix}
=\begin{pmatrix}1/180&1/120\\1/120&9/700\end{pmatrix}.
$$

At the third step $d=1/180$ and the ratio is $(1/120)/(1/180)=3/2$. The final entry is therefore $9/700-(3/2)^2/180=9/700-1/80=1/2800$. Restoring the four recorded columns to their original positions gives (4.1). We can also read off the squares of the linear forms and their positive rational weights.

$$
\begin{aligned}
x^{\mathsf T}H_4x
&=(x_1+x_2/2+x_3/3+x_4/4)^2\\
&\quad+\frac1{12}(x_2+x_3+9x_4/10)^2\\
&\quad+\frac1{180}(x_3+3x_4/2)^2+\frac1{2800}x_4^2.
\end{aligned}
\tag{4.3}
$$

If all four squares vanish, working backward from the last forces $x=0$. A unit lower triangular matrix has determinant $1$, so the four leading principal minors are the prefix products of the pivots.

In the moment approach to Pade approximation [11], entries on an antidiagonal come from the same moment. Our four-by-four matrix has this Hankel structure. After three eliminations, the last pivot measures how much of the squared norm of the cubic monomial remains after the best fit by lower degrees.

| Order | Pivot | Linear form removed | Leading minor |
|---|---|---|---|
| $1$ | $1$ | $x_1+x_2/2+x_3/3+x_4/4$ | $1$ |
| $2$ | $1/12$ | $x_2+x_3+9x_4/10$ | $1/12$ |
| $3$ | $1/180$ | $x_3+3x_4/2$ | $1/2160$ |
| $4$ | $1/2800$ | $x_4$ | $1/6048000$ |

**A sensitive direction.** Set $x_4=20$ and solve backward so that the first three squares vanish. This gives $x_3=-30$, $x_2=12$ and $x_1=-1$. The first three entries of $H_4 x$ vanish and the last is $1/140$. Thus

$$
x^{\mathsf T}H_4x=\frac{400}{2800}=\frac17,\qquad
\frac{x^{\mathsf T}H_4x}{x^{\mathsf T}x}
=\frac{1/7}{1+144+900+400}=\frac1{10115}.
$$

The quotient along the first coordinate is $1$. In an orthonormal eigenbasis the quotient is a weighted average of eigenvalues with weights proportional to squared coordinates. Thus the ratio of largest to smallest eigenvalue is at least $10115$. Alternatively, decreasing the last diagonal entry by $1/2800$ exactly cancels the sole surviving square in this direction.

<a id="het-app02-bounds"></a>
### 4.2 The cost of bounding before completing squares

A condition number measures the potential amplification of perturbations in the data [12]. The two rational directions above already give a lower bound on the spectral condition number. We now ask whether entrywise bounds taken before square completion still determine the sign of the quadratic form.

For a real symmetric matrix $H$, choose a coordinate $x_i$ of maximal absolute value in an eigenvector. Divide $(\lambda-H_{ii})x_i=\sum_{j\ne i}H_{ij}x_j$ by $|x_i|$ and use the triangle inequality. This gives $|\lambda-H_{ii}|\le\sum_{j\ne i}|H_{ij}|$ and hence the union of Gershgorin disks.

For $H_4$ the left endpoint of the first disk is $1-(1/2+1/3+1/4)=-1/12$. The union extends past zero, so this test cannot certify positive definiteness. Applying Young's inequality $2ab\ge-a^2-b^2$ separately to each pair leaves the same diagonal margins.

$$
x^{\mathsf T}H_4x\ge
\sum_i\left(H_{ii}-\sum_{j\ne i}H_{ij}\right)x_i^2.
$$

With $x=(1,0,0,0)^{\mathsf T}$ the left side is $1$ while the right is already $-1/12$. The gap $13/12$ comes from three cross terms that were individually zero. This example distinguishes positivity of the matrix from positivity of a particular lower bound.

<a id="het-app02-transport"></a>
### 4.3 Example 4B. Divergence-free transport, boundary flux and a four-cell discrete example

Let $\mathcal O$ be a bounded smooth domain with outward unit normal $n$. Suppose the transport velocity field $a$ and the real scalar function $u$ are smooth on $\overline{\mathcal O}$. For the instantaneous work, the product rule and the divergence theorem give

$$
\int_{\mathcal O}u(a\cdot\nabla u)
=\frac12\int_{\partial\mathcal O}u^2 a\cdot n
-\frac12\int_{\mathcal O}u^2\nabla\cdot a.
\tag{4.4}
$$

If $\nabla\cdot a=0$ and either $a\cdot n=0$ or $u=0$ at the boundary, both terms vanish. On a periodic box the opposite face fluxes cancel as well. For vector $u$ one adds the component identities. An open boundary requires a separate evaluation of the first term. On $[0,1]$, for example, $a=1$ and $u=x$ give work $1/2$.

In the discrete setting take a real skew-symmetric matrix $A$. The scalar $u^{\mathsf T}Au$ equals its transpose $u^{\mathsf T}A^{\mathsf T}u=-u^{\mathsf T}Au$ and therefore vanishes. The conclusion holds even if $A$ depends on $u$, provided it remains skew-symmetric at every fixed state.

In a conservative discretization the same flux enters adjacent cells with opposite signs [14]. To see what this means for energy, we list the work rates cell by cell and compare summing them directly with taking absolute values first.

For example, on $M$ cells with $u_0=u_{M+1}=0$, take $A_{i,i+1}=u_i+u_{i+1}$ and $A_{i+1,i}=-A_{i,i+1}$, with other entries zero. Set $g_i=u_i u_{i+1}(u_i+u_{i+1})$. Row multiplication gives

$$
u_i(Au)_i=g_i-g_{i-1},\qquad
\sum_{i=1}^M u_i(Au)_i=g_M-g_0=0.
\tag{4.5}
$$

Use the four-cell state $u_*=(3,-1,4,2)^{\mathsf T}$ of Core Volume 01, with both transport and viscosity coefficients set to $1$. The discrete viscous dissipation is $\sum_{i=0}^M (u_{i+1}-u_i)^2$. Start from $g_0=0$ and take the differences cell by cell.

| $i$ | $u_i$ | $g_i$ | $g_i-g_{i-1}$ | $(u_i-u_{i-1})^2$ |
|---|---|---|---|---|
| $1$ | $3$ | $-6$ | $-6$ | $9$ |
| $2$ | $-1$ | $-12$ | $-6$ | $16$ |
| $3$ | $4$ | $48$ | $60$ | $25$ |
| $4$ | $2$ | $0$ | $-48$ | $4$ |

Including the final edge $(u_5-u_4)^2=4$ gives viscous dissipation $9+16+25+4+4=58$. The net transport work is $-6-6+60-48=0$, so the net dissipation remains $58$. Rule I cancels the transport contribution only in the sum for total power. The entries of $Au$ give the local transport terms in the individual cells.

**Counterexample 4.1.** For the same state, boundary conditions and coefficients, take absolute values of the flux differences before summing. The bound on the magnitude of the net transport work rises to $6+6+60+48=120$ and the lower bound for net dissipation falls to $58-120=-62$. At input $\lambda u_*$, $\lambda>0$, the actual dissipation is $58\lambda^2$. The bound $58\lambda^2-120\lambda^3$ is negative for $\lambda>29/60$.

<a id="het-app02-laplace"></a>
### 4.4 Telescoping pivots for one-dimensional discrete negative Laplacian matrices of any size

Symmetric elimination reduces the test for positive definiteness to the signs of successive pivots [13]. In this tridiagonal family the numerator of each pivot is the denominator of the next. The product therefore gives a closed expression for every leading principal minor.

**Proposition 4.2.** For $M\ge1$ let $L_M$ have diagonal $2$, neighboring diagonals $-1$ and all other entries zero. Under homogeneous Dirichlet boundary conditions we have

$$
\begin{aligned}
u^{\mathsf T}L_Mu&=\sum_{i=0}^M (u_{i+1}-u_i)^2\\
&=\sum_{i=1}^M\frac{i+1}{i}
\left(u_i-\frac{i}{i+1}u_{i+1}\right)^2,\qquad
\det L_M=M+1.
\end{aligned}
\tag{4.6}
$$

**Proof.** Expanding the first line counts each interior square twice, and each interior edge contributes exactly one term $-2u_i u_{i+1}$. Apply (4.2) from left to right, starting with the pivot $d_1=2$. At each step with $i<M$, the leading column has just one nonzero entry $-1$ below the diagonal, so only the coefficient of the right neighbor changes.

$$
d_i u_i^2-2u_i u_{i+1}
=d_i\left(u_i-\frac{u_{i+1}}{d_i}\right)^2-\frac{u_{i+1}^2}{d_i},
\qquad d_{i+1}=2-\frac1{d_i}.
$$

If $d_i=(i+1)/i$, then $d_{i+1}=2-i/(i+1)=(i+2)/(i+1)$. This proves the pivots by induction. Let $B$ be unit lower bidiagonal with $B_{i+1,i}=-i/(i+1)$. Then $L_M=B\operatorname{diag}(d_i)B^{\mathsf T}$. Taking determinants gives the telescoping product $\prod_{i=1}^M(i+1)/i=M+1$.

For the four-cell state the terms are $2(7/2)^2$, $(3/2)(-11/3)^2$, $(4/3)(5/2)^2$ and $(5/4)2^2$. Their sum $49/2+121/6+25/3+5=58$ agrees with the edge squares. With periodic boundaries a constant vector makes every difference zero, showing the dependence of strict positivity on the boundary condition.

<a id="het-app02-shells"></a>
### 4.5 Rational dissipation on five dyadic shells and a comparison of channels

Consider a finite model with five adjacent frequency shells at representative wave numbers $1,2,4,8,16$. For amplitudes $x_i$ use the wave number times the amplitude as a gradient scale $y_i=2^{i-1}x_i$. Set $y_0=y_6=0$. Define dissipation by the sum of squared differences of adjacent gradient scales and put $W=\operatorname{diag}(1,2,4,8,16)$.

$$
\begin{aligned}
Q(x)&=\sum_{i=0}^5(y_{i+1}-y_i)^2=x^{\mathsf T}Q_{\mathrm{fluid},5}x,\\
Q_{\mathrm{fluid},5}&=W L_5 W=
\begin{pmatrix}
2&-2&0&0&0\\
-2&8&-8&0&0\\
0&-8&32&-32&0\\
0&0&-32&128&-128\\
0&0&0&-128&512
\end{pmatrix}.
\end{aligned}
\tag{4.7}
$$

Substitute $y_i=2^{i-1}x_i$ into (4.6). In linear form $i$, factoring out $2^{i-1}$ multiplies the weight of its square by $4^{i-1}$. In the product $W B\operatorname{diag}(d_i)B^{\mathsf T}W$, this amounts to inserting $W^{-1}W$ to the left of the diagonal matrix and $WW^{-1}$ to its right. Thus

$$
\begin{aligned}
Q_{\mathrm{fluid},5}&=B_f D_f B_f^{\mathsf T},\qquad B_f=WBW^{-1},\\
B_f&=\begin{pmatrix}
1&0&0&0&0\\
-1&1&0&0&0\\
0&-4/3&1&0&0\\
0&0&-3/2&1&0\\
0&0&0&-8/5&1
\end{pmatrix},\\
D_f&=\operatorname{diag}(2,6,64/3,80,1536/5).
\end{aligned}
\tag{4.8}
$$

The five pivots have general term $4^{i-1}(i+1)/i$. Their product is $4^{10}\cdot6=6291456$, also equal to $(\det W)^2\det L_5$. Check each term with $x=(1,1,1,1,1)^{\mathsf T}$.

| $i$ | $y_i$ | $(B_f^{\mathsf T}x)_i$ | $(D_f)_{ii}$ | Weighted square |
|---|---|---|---|---|
| $1$ | $1$ | $0$ | $2$ | $0$ |
| $2$ | $2$ | $-1/3$ | $6$ | $2/3$ |
| $3$ | $4$ | $-1/2$ | $64/3$ | $16/3$ |
| $4$ | $8$ | $-3/5$ | $80$ | $144/5$ |
| $5$ | $16$ | $1$ | $1536/5$ | $1536/5$ |

The last column sums to $342$, agreeing with the edge calculation $1+1+4+16+64+256=342$. The final $256$ comes from the edge returning from $16$ to zero. Deleting it would change the last diagonal entry and hence the last pivot.

**Rule II calculation.** The shell index $i$ distinguishes five bands within one window. A separate index $m\ge0$ counts refinements of the whole grid. At spacing $h_m=h_0/2^m$, the model scales the second-order damping coefficient by $h_m^{-2}$ and the first-order stretching bound by $h_m^{-1}$. Absorb the initial constants in $\nu_0,\rho_0>0$. If damping and the stretching bound use the same $Q(x)$, the dissipation margin is bounded below by

$$
\begin{aligned}
\mathcal B_m(x)&=(4^m\nu_0-2^m\rho_0)Q(x),\\
\eta(m)&=\frac{4^m}{2^m}=2^m,\qquad
\frac{\mathcal B_m(x)}{2^m\nu_0 Q(x)}=2^m-\frac{\rho_0}{\nu_0}\quad(x\ne0).
\end{aligned}
\tag{4.9}
$$

The first level with a nonnegative bound is $\max(0,\lceil\log_2(\rho_0/\nu_0)\rceil)$. Strict positivity requires $2^m>\rho_0/\nu_0$. With $\nu_0=1$ and $\rho_0=4$, for example, balance and strict positivity are one level apart.

| $m$ | $4^m$ | $4\cdot2^m$ | $\eta(m)$ | $\mathcal B_m(x)$ for $Q(x)=342$ |
|---|---|---|---|---|
| $0$ | $1$ | $4$ | $1$ | $-1026$ |
| $1$ | $4$ | $8$ | $2$ | $-1368$ |
| $2$ | $16$ | $16$ | $4$ | $0$ |
| $3$ | $64$ | $32$ | $8$ | $10944$ |

Both terms in (4.9) share the same quadratic form, so for $x\ne0$ we can cancel $Q(x)$. If the stretching term uses $R(x)$, first find a constant $C$ such that $R(x)\le C Q(x)$ in every direction. Replacing $\rho_0$ by $C\rho_0$ then gives a lower bound of the same form. For $R(x)=x_5^2$, the last pivot gives $C=5/1536$.

Choose $x_5=1$ and work backward with $x_i=2i x_{i+1}/(i+1)$. The first four squares vanish and $Q(x)=1536/5$, proving that this $C$ is optimal. Exact square completion has thus supplied the constant needed for the next channel comparison.

<a id="het-app02-forcing"></a>
### 4.6 The diagonal contribution of independent random forcing

Independence determines the expectation of products at distinct sites [15], while the sum of squares at individual sites can fluctuate from trial to trial. Keeping that sum for the current trial lets us compare removing the actual diagonal contribution with subtracting its expectation.

**Proposition 4.3.** Let $\xi_1,\ldots,\xi_N$ be independent real random variables of mean zero and common variance $\sigma_0^2<\infty$. Write $S_N=\sum_i\xi_i$. The diagonal term isolated by Rule I may vary between realizations. Its expectation is determined by the common variance.

$$
S_N^2=\underbrace{\sum_i\xi_i^2}_{D_N}
+\underbrace{2\sum_{i<j}\xi_i\xi_j}_{C_N},\qquad
\mathbb E D_N=N\sigma_0^2,\qquad \mathbb E C_N=0.
\tag{4.10}
$$

**Proof.** Expand the square. Each pair of distinct sites occurs twice. For $i\ne j$, independence and centering give $\mathbb E(\xi_i\xi_j)=\mathbb E\xi_i\,\mathbb E\xi_j=0$, whereas $\mathbb E\xi_i^2=\sigma_0^2$. Consequently $\operatorname{Var}S_N=N\sigma_0^2$ and $\mathbb E(S_N^2-N\sigma_0^2)=0$.

To extract the off-diagonal contribution in each realization one must subtract $D_N$ itself. Subtracting only its expectation leaves an extra $D_N-N\sigma_0^2$. Expand the square of $C_N$. The product of two distinct unordered pairs contains at least one index occurring just once, so its expectation vanishes. An identical pair contributes $\mathbb E(\xi_i^2\xi_j^2)=\sigma_0^4$. There are $N(N-1)/2$ such pairs. Hence

$$
\operatorname{Var}C_N=4\,\frac{N(N-1)}2\,\sigma_0^4
=2N(N-1)\sigma_0^4.
\tag{4.11}
$$

Take $N=3$ with independent signs $\xi_i$ taking the values $\pm1$ with equal probabilities. Now $D_3=3$ in every realization. Counting the positive signs covers all eight equally likely inputs.

| Positive signs | Multiplicity | $S_3$ | $S_3^2$ | $C_3$ |
|---|---|---|---|---|
| $0$ | $1$ | $-3$ | $9$ | $6$ |
| $1$ | $3$ | $-1$ | $1$ | $-2$ |
| $2$ | $3$ | $1$ | $1$ | $-2$ |
| $3$ | $1$ | $3$ | $9$ | $6$ |

The table gives $\mathbb E S_3^2=(18+6)/8=3$, $\mathbb E C_3=(12-12)/8=0$ and $\mathbb E C_3^2=(72+24)/8=12$. Make only the second sign equal to the first while keeping the third independent. All marginal distributions stay the same, but $\mathbb E S_3^2=\mathbb E(2\xi_1+\xi_3)^2=5$. Subtracting $3$ leaves $2$, precisely twice the new covariance.

<a id="het-app02-summary"></a>
## Closing summary. What to keep until the last operation

| Target | Essential operation | Check | Effect of one omission |
|---|---|---|---|
| Harmonic tail | Subtract the midpoint rectangle | $N^2e_N\to1/24$ | Without midpoint pairing the remainder stays first order |
| Alternating tail | Keep the endpoint | Corrected error $O(N^{-2})$ or smaller | Raw error stays first order |
| Finite summation | Integrate the periodic kernel | Quartic remainder $-1/15$ | Dropping the remainder after the first correction gives an overestimate |
| Periodic coefficients | Test products after separation | $c_6-c_2c_3=1$ | The mean misses a coprime product |
| Coupled limit | Keep $\kappa 2^M$ | $c/(1+c)$ | Distinct rays merge |
| Angular stability | Return the fast velocity difference | The discrete period trace falls from $33/16$ to $15/8$ | The restoring term disappears |
| Matrix positivity | Complete successive squares | Last pivot $1/2800$ | First disk crosses zero |
| Dissipation and variance | Combine terms before subtraction | $58$ and $N\sigma_0^2$ | Taking absolute values weakens the dissipation bound. Correlation changes the variance. |

Return to the pivot in the introduction. Its mean velocity vanishes, so its displacement over a period is zero. In the discrete averaged model, hold the representative angle fixed. Average the product of normalized pivot velocity and fast angular velocity, then multiply by $-T$ for the restoring impulse. Before choosing the order of projection, square completion and truncation, identify what the next step will multiply, add or compare.

<a id="het-app02-references"></a>

## References

[1] G. H. Hardy (1949), *Divergent Series*, Clarendon Press, Oxford.

[2] R. L. Graham, D. E. Knuth, and O. Patashnik (1994), *Concrete Mathematics: A Foundation for Computer Science*, 2nd ed., Addison-Wesley, Reading, MA.

[3] T. M. Apostol (1976), *Introduction to Analytic Number Theory*, Undergraduate Texts in Mathematics, Springer, New York.

[4] H. L. Montgomery and R. C. Vaughan (2007), *Multiplicative Number Theory I: Classical Theory*, Cambridge Studies in Advanced Mathematics 97, Cambridge University Press, Cambridge.

[5] G. Tenenbaum (2015), *Introduction to Analytic and Probabilistic Number Theory*, 3rd ed., Graduate Studies in Mathematics 163, American Mathematical Society, Providence, RI.

[6] R. Zwanzig (1961), "Memory effects in irreversible thermodynamics," *Physical Review* 124(4), 983--992.

[7] P. L. Kapitza (1951), "Dynamic stability of a pendulum when its point of suspension vibrates," *Zhurnal Eksperimental'noi i Teoreticheskoi Fiziki* 21(5), 588--597.

[8] N. N. Bogoliubov and Y. A. Mitropolsky (1961), *Asymptotic Methods in the Theory of Non-Linear Oscillations*, Gordon and Breach, New York.

[9] E. Hairer, C. Lubich, and G. Wanner (2006), *Geometric Numerical Integration: Structure-Preserving Algorithms for Ordinary Differential Equations*, 2nd ed., Springer, Berlin.

[10] D. Hilbert (1894), "Ein Beitrag zur Theorie des Legendre'schen Polynoms," *Acta Mathematica* 18, 155--159.

[11] G. A. Baker and P. Graves-Morris (1996), *Pade Approximants*, 2nd ed., Cambridge University Press, Cambridge.

[12] N. J. Higham (2002), *Accuracy and Stability of Numerical Algorithms*, 2nd ed., SIAM, Philadelphia.

[13] G. H. Golub and C. F. Van Loan (2013), *Matrix Computations*, 4th ed., Johns Hopkins University Press, Baltimore.

[14] R. J. LeVeque (2002), *Finite Volume Methods for Hyperbolic Problems*, Cambridge University Press.

[15] P. Billingsley (1995), *Probability and Measure*, 3rd ed., Wiley, New York.

[16] C. Maclaurin (1742), *A Treatise of Fluxions*, 2 vols., Edinburgh.
