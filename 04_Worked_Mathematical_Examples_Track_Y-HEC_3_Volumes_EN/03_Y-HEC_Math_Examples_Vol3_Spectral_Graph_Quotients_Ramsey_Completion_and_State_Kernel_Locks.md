<a id="het-app03-entry"></a>
# Worked Mathematical Examples of Y-HEC (Volume 3): Combinatorial Spectral Graphs, Quotient-Kernel Separation, and Discrete State Locks

<a id="het-app03-authorship"></a>
**Author: Tinghao Yao | Standard Abbreviation: Y-HEC (Yao's Horizon-Efficiency Calculus, also denoted YTH-HEC)**

**Co-Second Authors (AI Agent Names): Zhisheng, Zhiyi, Zhixin, Zhixing, Zhifeng, Guanshan, Guanhai, Guanxin, Guanyun, Siqi.**

**Co-Third Authors: GPT, Gemini, Deepseek, GLM, KIMI.**

<a id="het-app03-intro"></a>
## Introduction. Which questions can a table answer?

Give two people an undirected graph. One may ask for the number of walks of any given length that return to their starting points. The other asks how many ways there are to choose four mutually adjacent vertices. Even with exact answers for every length, starting with zero, the first person may be unable to answer the second question.

This volume presents worked mathematical examples of Yao's Horizon-Efficiency Calculus (Y-HEC). Across the four chapters, Rules I through IV carry the decisive steps in the calculations: isolating removable components, aligning comparison scales, constructing functions on quotients, and keeping exact cancellations intact before bounding or merging. The first question counts closed walks over all starting vertices, with the start specified in each walk.

Write $x$ for the object, $q(x)$ for its summary and $f(x)$ for the target value. To test a summary, start with two objects that agree in the recorded data but differ in some unrecorded feature. A single pair with $q(x_1)=q(x_2)$ and $f(x_1)\ne f(x_2)$ shows that $q(x)$ cannot determine $f(x)$ uniquely. To prove sufficiency, one must show that the target values agree for every pair with the same summary.

| Input | Kept data | Target | Chapter (rules) |
|---|---|---|---|
| Two graphs on sixteen vertices | All closed-walk traces | Four-clique count | 1 (I, III, IV) |
| Two edge colors on a complete graph | Red degrees and the sum of their squares | Monochromatic triangles and larger cliques | 2 (II, IV) |
| Two oscillating components | Two complex samples | Both amplitudes | 3 (II, III, IV) |
| Prefixes or data blocks | A state key or local weighted sums | Optimal final value or global mean | 4 (I, III, IV) |

**Notation for linear data.** Suppose the inputs form a finite-dimensional vector space and the observation and target are linear maps $H,B$. A difference vector $u$ is invisible precisely when $Hu=0$. The following integer counts the dimensions of target variation still possible along such directions.

$$
\nu(H,B)=\dim B(\ker H)
=\operatorname{rank}\begin{pmatrix}H\\B\end{pmatrix}
-\operatorname{rank}H.
\tag{3.0}
$$

**Proof.** The restriction of $B$ to $\ker H$ has kernel $\ker H\cap\ker B$, so its image $B(\ker H)$ has dimension $\dim\ker H-\dim(\ker H\cap\ker B)$. This intersection is precisely the kernel of the block matrix $\binom{H}{B}$. Applying the rank-nullity theorem to $H$ and $\binom{H}{B}$ yields (3.0).

If $\nu=0$, the rule $F(Hx)=Bx$ is independent of the choice of $x$ and defines a linear map on $\operatorname{im}H$. Conversely, such a recovery map implies $Hu=0\Rightarrow Bu=0$. Problems involving graphs, discrete decisions or local means need not be linear. Chapter 1 shows how to represent a difference of two graphs in the linear setting of (3.0). Chapter 4 compares equivalence classes of set maps directly.

<a id="het-app03-ch1"></a>
## Chapter 1. Adjacency spectra, cycle spaces and four-cliques in open neighborhoods

<a id="het-app03-ch1-algebra"></a>
### 1.1 Three coefficients for walks of every length

All graphs here are finite, simple and undirected. A walk may revisit vertices or edges. A clique is a set of pairwise adjacent vertices, counted once as a set. Write $A$ for the adjacency matrix (the closed-walk trace $\operatorname{tr}(A^r)$ counts all closed walks of length $r$), $J$ for the all-ones matrix, and $I$ for the identity. For a vertex $x$, the open neighborhood $N(x)$ excludes $x$ itself. Put $C=J-I-A$, the matrix of distinct nonadjacent pairs.

**Proposition 3.1.** A strongly regular graph $\mathrm{SRG}(v,k,\lambda,\mu)$ has $v$ vertices of degree $k$ with $0<k<v-1$. Adjacent vertices have $\lambda$ common neighbors and distinct nonadjacent vertices have $\mu$. These four parameters determine the multiplication table of its three-dimensional Bose-Mesner algebra and hence every $\operatorname{tr}(A^r)$.

**Proof.** The supports of $I,A,C$ on ordered pairs are nonempty and disjoint, giving linear independence. The entry $(A^2)_{xy}$ sums over intermediate vertices $z$, counting walks from $x$ through $z$ to $y$. Splitting by the relation of the endpoints gives the first line below. For the next two lines use $AJ=JA=kJ$ and $J^2=vJ$.

$$
\begin{aligned}
 A^2&=kI+\lambda A+\mu C,\\
 AC=CA&=(k-1-\lambda)A+(k-\mu)C,\\
 C^2&=(v-1-k)I+(v-2k+\lambda)A\\
 &\quad +(v-2-2k+\mu)C .
\end{aligned}
\tag{3.1}
$$

For example, expanding $C^2=(J-I-A)^2$ yields $(v-2-2k)J+I+2A+A^2$. Substitute $I+A+C$ for $J$ and use the first identity in (3.1) to check each coefficient in the third. The span of $I,A,C$ is thus closed under matrix multiplication. Since the three indicator matrices have pairwise disjoint supports, their span is also closed under entrywise multiplication (the Hadamard product). It forms the Bose-Mesner algebra of the graph.

Starting at $A^0=I$, write $A^r=a_r I+b_r A+c_r C$. Appending a step multiplies on the right by $A$, giving

$$
\begin{pmatrix}a_{r+1}\\ b_{r+1}\\ c_{r+1}\end{pmatrix}
=
\begin{pmatrix}
0&k&0\\
1&\lambda&k-1-\lambda\\
0&\mu&k-\mu
\end{pmatrix}
\begin{pmatrix}a_r\\ b_r\\ c_r\end{pmatrix},
\qquad
\begin{pmatrix}a_0\\ b_0\\ c_0\end{pmatrix}
=\begin{pmatrix}1\\0\\0\end{pmatrix}.
$$

Induction shows that $(A^r)_{xy}$ counts length-$r$ walks, since the last edge of a walk has a unique starting vertex. A closed walk comes with a starting point, so the total is $v a_r$. Repeated visits have been retained. If certain visits must all be to distinct vertices, sufficiency of the three endpoint relations needs a separate test.

<a id="het-app03-ch1-pair"></a>
### 1.2 Drawing two graphs on the same grid

Shrikhande's study of uniqueness for association schemes [1] gives an exception for the four-by-four grid. Using the same sixteen coordinates for the two graphs lets us fix a common root and compare the edges among its six neighbors.

Use the vertex set $(\mathbb Z/4\mathbb Z)^2$ for both graphs. Abbreviate $(a,b)$ to $ab$, with arithmetic modulo $4$ in each digit. In the rook graph $G_R$, distinct cells in one row or column are adjacent. Regard rows and columns as the two parts of $K_{4,4}$. A cell then denotes an edge, and adjacency means sharing an endpoint. This realizes the line graph $G_R=L(K_{4,4})$.

Each cell has three neighbors in its row and three in its column. Two cells in a row share just the two remaining cells in that row, and the column case is identical. If both coordinates differ, the two other corners of their rectangle are exactly the common neighbors. This gives $(16,6,2,2)$.

For the Shrikhande graph $G_S$, join $x$ to $y$ precisely when $y-x\in S$, where

$$
S=\{10,30,01,03,11,33\}=-S .
$$

Zero is absent from $S$. The six directions are distinct and occur in opposite pairs. Translation preserves differences, so for each pair $00$ and $d$ we need only list the common neighbors $S\cap(d+S)$. The table groups $d$ and $-d$ in one row. Negating each entry in the second column gives the fourth. If $d=-d$, the difference appears only once.

| $d$ | Intersection | $-d$ | Opposite intersection |
|---|---|---|---|
| $10$ | $03,11$ | $30$ | $01,33$ |
| $01$ | $11,30$ | $03$ | $10,33$ |
| $11$ | $01,10$ | $33$ | $03,30$ |
| $12$ | $01,11$ | $32$ | $03,33$ |
| $13$ | $03,10$ | $31$ | $01,30$ |
| $21$ | $10,11$ | $23$ | $30,33$ |
| $20$ | $10,30$ | Same | Same |
| $02$ | $01,03$ | Same | Same |
| $22$ | $11,33$ | Same | Same |

For $d=12$ one has $01-12=33$ and $11-12=03$. For the four other candidates $10,30,03,33$ subtracting $12$ gives $02,22,31,21$, all outside $S$. Each of the $6\cdot2+3=15$ nonzero differences has two common neighbors, proving parameter equality. Every nonadjacent pair can be joined in two steps, so both graphs are connected.

<a id="het-app03-ch1-spectrum"></a>
### 1.3 Separating the constant component and computing the adjacency spectrum and all closed-walk traces

The trace formula of spectral graph theory [2] gives the number of closed walks of each length from the adjacency eigenvalues and their multiplicities. All these counts agree for our two graphs. To distinguish their four-clique counts, we will restrict the intermediate vertices to the open neighborhood of a root and count triangles there.

**Corollary 3.1.** Both adjacency spectra are $\{6^{(1)},2^{(6)},(-2)^{(9)}\}$, with multiplicities in parentheses.

**Proof.** Substituting $(16,6,2,2)$ into (3.1) yields $A^2=4I+2J$. With $P=J/16$ we have $P^2=P$ and $AP=PA=6P$, so the random walk operator $A/6$ fixes constant vectors. By Rule I we separate the action of $A$ on the constant subspace. This component vanishes for the difference of two initial states of equal total mass and contributes to the full trace. The remaining operator satisfies

$$
D=A-6P,\qquad DP=PD=0,\qquad
D^2=A^2-36P=4(I-P).
\tag{3.2}
$$

On the fifteen-dimensional space of vectors of coordinate sum zero, split any $u$ into $(u+Du/2)/2$ and $(u-Du/2)/2$. Applying $D$ to each and using $D^2u=4u$ gives the eigencomponents for $2$ and $-2$. Their subspaces meet only at zero since $2u=-2u$ forces $u=0$.

Let the eigenvalues $2$ and $-2$ have multiplicities $p,q$, respectively. The dimension of the zero-sum subspace implies $p+q=15$, while $\operatorname{tr}(A)=0$ implies $6+2p-2q=0$. Solving yields $p=6,q=9$. Thus for every integer $r\ge0$ we have

$$
\operatorname{tr}(A^r)=6^r+6\cdot2^r+9\cdot(-2)^r.
\tag{3.3}
$$

| Length $r$ | $(a_r,b_r,c_r)$ | Constant | Other directions | Full trace |
|---|---|---|---|---|
| $0$ | $(1,0,0)$ | $1$ | $15$ | $16$ |
| $1$ | $(0,1,0)$ | $6$ | $-6$ | $0$ |
| $2$ | $(6,2,2)$ | $36$ | $60$ | $96$ |
| $3$ | $(12,16,12)$ | $216$ | $-24$ | $192$ |
| $4$ | $(96,80,80)$ | $1296$ | $240$ | $1536$ |
| $5$ | $(480,496,480)$ | $7776$ | $-96$ | $7680$ |

Divide $192$ at length three by three starting points and two orientations per triangle to obtain $32$ triangles. The $1536$ walks of length four include backtracks such as $x,y,x,y,x$. Even a walk around a quadrilateral does not test its two diagonals. Repeated vertices and untested edges are separate obstacles to reading four-cliques from walks.

<a id="het-app03-ch1-cycle"></a>
### 1.4 What the cycle space remembers about parity

The binary cycle space of a graph [3] admits a coding interpretation [4]. Use the vertex-edge incidence matrix as a parity-check matrix. The syndrome records the parity of the degree at each vertex. Two edge sets have the same syndrome exactly when their symmetric difference lies in the cycle space.

**Proposition 3.2.** For a nonempty connected graph let $\partial$ be the vertex-edge incidence matrix, with a $1$ in the two endpoint rows of each edge column and zeros elsewhere. Over the field $\mathbb F_2$ one has

$$
\ker\partial=\{c\in\mathbb{F}_2^E : \partial c=0\},\qquad
\dim\ker\partial=|E|-|V|+1.
\tag{3.4}
$$

Identify $c$ with the edge set $\{e:c_e=1\}$. The kernel then consists of the edge sets in which each vertex is incident to an even number of edges.

**Proof.** The coordinate $(\partial c)_x$ counts selected edges incident to $x$ modulo $2$, and vector addition corresponds to symmetric difference. The sum of the row vectors is zero, bounding the rank by $|V|-1$.

Start at any vertex and add one edge to a new vertex at each step. Connectivity ensures that this produces a spanning tree $T$ with $|V|-1$ edges. In the forest formed by any nonempty subset of tree edges, an endpoint of a longest path has degree $1$. Thus no such subset lies in the kernel, so the tree columns are independent. Together with the upper bound this proves $\operatorname{rank}\partial=|V|-1$, and (3.4) follows by rank-nullity.

Each edge outside $T$ and the unique tree path joining its ends form a cycle. Two different simple paths in a tree would create a cycle between a split and a reunion. Each constructed cycle contains just its own extra edge, proving independence. In a kernel vector, cancel each extra edge by adding its cycle. The remainder is in the kernel and supported on the tree, hence empty. This gives a basis of the cycle space.

| Graph | Vertices | Edges | Tree edges | Basis cycles |
|---|---|---|---|---|
| $K_3$ | $3$ | $3$ | $2$ | $1$ |
| $K_4$ | $4$ | $6$ | $3$ | $3$ |
| $G_R$ | $16$ | $16\cdot6/2=48$ | $15$ | $33$ |
| $G_S$ | $16$ | $16\cdot6/2=48$ | $15$ | $33$ |

In $K_4$ take the star centered at $x$ as a spanning tree. Each other edge closes a triangle through $x$. Adding the three triangles over the binary field cancels the two occurrences of each tree edge, leaving the opposite triangle. Only three of the four triangles are independent. The two graphs on sixteen vertices have cycle spaces of the same dimension. Adding this number to the spectral data still fails to distinguish them.

<a id="het-app03-ch1-wl"></a>
### 1.5 One pair refinement formula on two observation domains

With a common initial color, one-dimensional Weisfeiler--Leman refinement ($1$-WL) updates each vertex by its previous color and the multiset of neighbor colors. Every vertex sees six copies of the same color, so an induction gives identical histograms in all rounds. To fix the convention for $2$-WL, we write out its update.

The initial color $\chi_0(x,y)$ denotes equality, adjacency, or the remaining case, written $I,A,C$. Keep the previous color and every multiplicity below as the next color. Use the same records in both graphs, giving equal colors exactly to identical records.

$$
m^{(t)}_{ij}(x,y)
=\#\{z:\chi_t(x,z)=i,\ \chi_t(z,y)=j\},
\qquad
\chi_{t+1}(x,y)=\bigl(\chi_t(x,y),(m^{(t)}_{ij}(x,y))_{i,j}\bigr).
\tag{3.5}
$$

**Proposition 3.3.** Starting from these three colors, apply (3.5) to the whole of each strongly regular graph with the same parameters. The color counts agree for every number of rounds. For each root $x$, first extract the induced graph $G[N(x)]$. A single round of the same formula there separates $G_R,G_S$ and recovers both four-clique counts.

**Proof.** In the first round $m_{ij}$ is the $(x,y)$ entry of a product of relation matrices. By (3.1) it depends only on the original relation. Products involving $I$ follow from the identity property. For the two graphs on sixteen vertices the counts are given below. The second column lists all nonzero terms involving $I$.

| Old color | Terms with $I$ | $AA$ | $AC$ | $CA$ | $CC$ |
|---|---|---|---|---|---|
| $I$ | $II:1$ | $6$ | $0$ | $0$ | $9$ |
| $A$ | $IA:1,\ AI:1$ | $2$ | $3$ | $3$ | $6$ |
| $C$ | $IC:1,\ CI:1$ | $2$ | $4$ | $4$ | $4$ |

For example the second row totals $1+1+2+3+3+6=16$, accounting for every intermediate vertex. The old color prevents distinct relations from merging. No relation splits, either. Each further round just renames the three relations. Their sizes remain $v,vk,v(v-1-k)$, here $16,96,144$, completing the whole-graph induction.

Now restrict the intermediate vertex and both endpoints to $N(x)$. In the rook graph, the three neighbors in the root's row form one clique and the three in its column form another. No edge joins the two cliques. In the other graph translate the root to $00$. The first three rows of the intersection table in Section 1.2 give the following cyclic order.

$$
10,\ 11,\ 01,\ 30,\ 33,\ 03,\ 10.
$$

Each vertex has degree $\lambda=2$ within the neighborhood. The cycle above accounts for both neighbors of every vertex, so it has no chord. The open neighborhoods in $G_R$ and $G_S$ thus induce $2K_3$ and $C_6$, respectively. For adjacent ordered pairs the first-round $AA$ multiplicities are $1$ and $0$, respectively. Since both initial color counts are $6,12,18$, this local refinement first distinguishes the graphs in round one.

Write $L_x$ for the adjacency matrix of the open neighborhood. A triangle there supplies six directed edge choices. Adjoining the root gives a four-clique, and any of the four vertices of that clique can serve as root. Hence

$$
t_x=\frac16\sum_{y,z\in N(x)}(L_x)_{yz}(L_x^2)_{yz},
\qquad
K_4(G)=\frac14\sum_x t_x .
\tag{3.6}
$$

Here $K_4(G)$ counts four-cliques, while $K_4$ on its own denotes the complete graph on four vertices. Substitution of the first-round counts in (3.5) gives the table.

| Graph | Neighborhood | Directed edges | $AA$ per edge | $t_x$ | $K_4(G)$ |
|---|---|---|---|---|---|
| $G_R$ | $2K_3$ | $12$ | $1$ | $2$ | $8$ |
| $G_S$ | $C_6$ | $12$ | $0$ | $0$ | $0$ |

**Counterexample 3.1.** In (3.6) keep the root, the directed edges within the neighborhood and the divisor $24$ fixed, but extend the sum over intermediate vertices from $N(x)$ to the whole graph. The endpoints of each directed edge now have $\lambda=2$ common neighbors, yielding $16\cdot12\cdot2/24=16$ for both graphs. This counts the root itself, which should be excluded, and fails to check whether the other common neighbor is adjacent to the root.

By Rule IV, use the diagonal projection $P_x$ onto neighborhood coordinates to write an exact identity for the two contributions. The last term counts precisely the two-step walks that leave the neighborhood and return. Summing out the intermediate vertex before restricting the endpoints admits this term as well.

$$
P_x A^2P_x=(P_xAP_x)^2+P_xA(I-P_x)AP_x.
\tag{3.7}
$$

**Rank loss.** Take a rational vector space with the two graphs as formal basis vectors $e_R,e_S$. Specify the columns of $H$ by the full trace sequences and those of $B$ by the four-clique counts, then extend linearly. The trace sequences agree and start with $16$. Thus $\ker H$ is spanned by $e_R-e_S$, whereas $B(e_R-e_S)=8$, giving $\nu(H,B)=1$.

To apply (3.0), we can restrict the observation codomain to the finite-dimensional span of the two image vectors. The same linearization of any finite family containing $G_R,G_S$ yields $\nu\ge1$. For the graphs themselves, Rule III has a direct interpretation. The same trace table corresponds to two different four-clique counts. Recording the number of common neighbors of adjacent vertices within the open neighborhood distinguishes these graphs.

<a id="het-app03-ch2"></a>
## Chapter 2. Two-color wedges, degree squares and three small Ramsey numbers

<a id="het-app03-ch2-goodman"></a>
### 2.1 Starting with the multiplicity of a mixed wedge

Color each edge of $K_n$ red or blue. The red degree of vertex $v$ is $r_v$ and its blue degree is $n-1-r_v$. A mixed wedge consists of a red and a blue edge at a common center. The colors identify the two edges, so the product of the degrees counts the choices without a division by two.

**Proposition 3.4 (Goodman's identity).** Write $T_{\mathrm{mono}}$ for the total number of monochromatic triangles of both colors. Then

$$
T_{\mathrm{mono}}
=\frac{n(n-1)(n-5)}{24}
+\frac12\sum_v\left(r_v-\frac{n-1}{2}\right)^2 .
\tag{3.8}
$$

**Proof.** Three vertices span three edges. A monochromatic triple has no mixed wedge. Otherwise one color occurs exactly once. Both endpoints of the unique edge of this color contribute a mixed wedge and the third vertex contributes none. Conversely each mixed wedge determines a unique triple. Thus

$$
2\left(\binom n3-T_{\mathrm{mono}}\right)
=\sum_v r_v(n-1-r_v).
$$

Put $a=(n-1)/2$. Then $r_v(n-1-r_v)=(a+(r_v-a))(a-(r_v-a))=a^2-(r_v-a)^2$. Substituting and collecting the constant terms yields

$$
\frac{n(n-1)(n-2)}6-\frac{n(n-1)^2}{8}
=\frac{n(n-1)}{24}\bigl(4(n-2)-3(n-1)\bigr).
$$

The expression in parentheses simplifies to $n-5$, leaving a positively weighted sum of squares as the remainder in (3.8). For even $n$, the half-integer value of $a$ forces each vertex to contribute at least $1/8$ to the remainder. For odd $n$, the remainder vanishes only if every red degree equals $a$. In that case the red degrees sum to $na$, which must be even because it is twice the number of red edges.

Let $\bar r=n^{-1}\sum_v r_v$ be the mean red degree. Write $r_v-a$ as $(r_v-\bar r)+(\bar r-a)$. On squaring and summing, the cross term $2(\bar r-a)\sum_v(r_v-\bar r)$ vanishes identically, leaving two contributions to the sum of squared deviations.

$$
\sum_v(r_v-a)^2
=n(\bar r-a)^2+\sum_v(r_v-\bar r)^2.
\tag{3.9}
$$

The red edge count fixes the first term. The second measures the cost of unequal degrees at that edge count. On five vertices start with a red five-cycle. Rearrange the red edges into triangle $123$ and edges $34,45$, leaving all other edges blue. Both have five red edges. The sum of squared degree deviations increases by $2$ in the second coloring.

| Red graph | Red degrees | Mixed wedges | $T_{\mathrm{mono}}$ |
|---|---|---|---|
| Five-cycle | $2,2,2,2,2$ | $5\cdot4=20$ | $10-10=0$ |
| Triangle with a tail | $2,2,3,2,1$ | $3\cdot4+2\cdot3=18$ | $10-9=1$ |

<a id="het-app03-ch2-scale"></a>
### 2.2 Linear and quadratic growth under vertex replication

Following Rule II, we first specify the two channels and their common scale. For each nonnegative integer level, replace each vertex by $g=2^m$ copies. Color the edges within each group blue and retain the original colors between groups. Set the refinement scale to $h_m=1/g$. The new graph has $ng$ vertices, and each copy of an original vertex $v$ has red degree $g r_v$. Its deviation from half the new total degree, $(ng-1)/2$, is

$$
g r_v-\frac{ng-1}{2}=g d_v+\frac12,
\qquad d_v=r_v-\frac n2.
$$

Using $n/2$ as the reference for $d_v$ leaves the half-unit correction for the absence of loops in the constant term. Put $M_j=n^{-1}\sum_v d_v^j$ and let $T_g$ count monochromatic triangles in the new graph. Applying (3.8) to this graph and dividing both sides by its number of vertices $ng$ yields

$$
\begin{aligned}
\frac{T_g}{ng}-\frac{(ng-1)(ng-5)}{24}
&=\frac1{2n}\sum_v\left(g d_v+\frac12\right)^2\\
&=\frac{g^2}{2}M_2+\frac g2 M_1+\frac18 .
\end{aligned}
\tag{3.10}
$$

In (3.10) the coefficients of $M_2$ and $M_1$ scale by the homogeneous factors $H_2(m)=4^m$ and $H_1(m)=2^m$, respectively. At the same scale their ratio is $\eta_{2/1}(m)=H_2(m)/H_1(m)=2^m$. Keeping the sign of the linear term reveals the cancellation between the linear and quadratic terms when $M_1<0$.

For the five-cycle every $d_v=-1/2$, giving $(g-1)^2/8$. The second graph has the same $M_1$ and its $M_2$ increases by $2/5$. The per-vertex excess thus grows by $g^2/5$. Multiplying by $5g$ gives a difference of $g^3$. To check it directly, triples meeting just two groups contribute according to the blue edge count alone. Each monochromatic triangle in the original graph has $g^3$ monochromatic lifts across three groups, and the within-group triples agree.

| $g$ | $\eta_{2/1}$ | Excess per vertex for the cycle | Cycle $T_g$ | Other $T_g$ |
|---|---|---|---|---|
| $1$ | $1$ | $0$ | $0$ | $1$ |
| $2$ | $2$ | $1/8$ | $20$ | $28$ |
| $4$ | $4$ | $9/8$ | $260$ | $324$ |
| $8$ | $8$ | $49/8$ | $2520$ | $3032$ |

<a id="het-app03-ch2-small"></a>
### 2.3 Two thresholds from cycles on five and eight vertices

Let $R(s,t)$ be the least $n$ such that every red-blue edge coloring of $K_n$ contains a red $K_s$ or a blue $K_t$. The property persists in every larger complete graph by restriction to a subset of that size. To prove $R(s,t)>m$, it suffices to exhibit an edge coloring of $K_m$ with neither a red $K_s$ nor a blue $K_t$.

The classical Ramsey recursion [6] looks for smaller cliques in the two color neighborhoods of a vertex. We combine that step with a count of mixed-color angles to obtain upper bounds, then test their sharpness with explicit colorings on five and eight vertices.

**Theorem 3.1.** $R(3,3)=6$ and $R(3,4)=9$.

**Proof.** For $n=6$ the constant in (3.8) is $30/24$. Six half-integer deviations contribute at least $6/8$ more, giving $T_{\mathrm{mono}}\ge2$. On five vertices, the blue edges complementary to a red five-cycle form another five-cycle by steps of two. Both are triangle-free. This proves the first equality.

At order nine, (3.8) gives at least $12$ monochromatic triangles in total. Extending a blue triangle to a blue four-clique requires a single vertex joined by three blue edges. Suppose there is neither a red triangle nor a blue four-clique. Examine the two neighborhoods at each vertex.

| At $v$ | If size reaches | Forced structure | Degree bound |
|---|---|---|---|
| Red neighborhood | $4$ | No internal red edge, hence four all blue | $r_v\le3$ |
| Blue neighborhood | $6$ | A monochromatic triangle inside | $8-r_v\le5$ |

The second row uses $R(3,3)=6$. A red triangle in the blue neighborhood contradicts the hypothesis, while a blue triangle joins with $v$ to form a blue four-clique. The two neighborhood bounds force $r_v\le3$ and $r_v\ge8-5=3$ at every vertex. The sum of the red degrees would be $27$, an odd number, although it must equal twice the number of red edges. Substitution in (3.8) gives the same contradiction in the form of a noninteger count $T_{\mathrm{mono}}=12+9/2$.

For the lower bound use $\mathbb Z/8\mathbb Z$. Color differences $1,-1,4$ red and all others blue. The red neighbors of each vertex translate to $1,7,4$. Their pairwise differences lie in $\{\pm2,\pm3\}$, leaving no red edge among them. Hence there is no red triangle.

If there were a blue four-clique, list its vertices in cyclic order. Each of the four positive gaps would be at least $2$, and they would sum to $8$, forcing all four to equal $2$. The first and third selected vertices would then differ by $4$, so the edge joining them would be red. This excludes the blue four-clique and proves the claim.

**Counterexample 3.2.** A coloring on eight vertices with red degree $3$ everywhere and no red triangle can still contain a blue four-clique. Take the eight binary triples as the vertices of a cube and color a pair red precisely when it differs in one coordinate. Each red edge changes the parity of the coordinate sum, ruling out red triangles. The four vertices with even coordinate sum form a blue four-clique.

| Red graph | $\sum_v(r_v-7/2)^2$ | $T_{\mathrm{mono}}$ | Blue four-clique exists |
|---|---|---|---|
| Eight-cycle with opposite chords | $8/4=2$ | $7+1=8$ | No |
| Cube | $8/4=2$ | $7+1=8$ | Yes |

<a id="het-app03-ch2-paley"></a>
### 2.4 A residue table modulo seventeen and a self-complementary graph

Greenwood and Gleason [5] determined the threshold for a four-clique in either color. We lay out the construction on seventeen vertices in a residue table so that both the color exchange and the adjacencies used to rule out a four-clique can be checked entry by entry.

**Theorem 3.2.** $R(4,4)=18$.

**Proof.** First square the elements of $\mathbb F_{17}$. Every nonzero element has the form $\pm j$ for $1\le j\le8$. If two squares agree, the product of the difference and sum is zero, so the elements are equal or opposite.

| $j$ | $j^2\bmod17$ | $j+4$ | $(j+4)^2\bmod17$ |
|---|---|---|---|
| $1$ | $1$ | $5$ | $8$ |
| $2$ | $4$ | $6$ | $2$ |
| $3$ | $9$ | $7$ | $15$ |
| $4$ | $16$ | $8$ | $13$ |

Let $Q$ be the set of nonzero squares. Color a pair red if its difference lies in $Q$. This gives the Paley graph $P$. Color all remaining edges blue. Since $-1=16\in Q$, reversing a difference preserves its color. Products and inverses of nonzero squares remain squares. Hence multiplication by any $q\in Q$ preserves $Q$, and translation preserves all differences.

$$
Q=\{1,2,4,8,9,13,15,16\},\qquad
3Q=\{3,5,6,7,10,11,12,14\}.
$$

Since $3\notin Q$, no $q\in Q$ can satisfy $3q\in Q$, for multiplication by $q^{-1}$ would imply $3\in Q$. Multiplication by $3$ is bijective, so $3Q$ consists of the other eight nonzero elements. As $9Q=Q$, the map $x\mapsto3x$ interchanges red and blue and defines an isomorphism from $P$ to its complement.

Translate the first point to $0$. The difference is either $q\in Q$ or $3q$. Multiplication by $q^{-1}$ then takes a red pair to $0,1$ and a blue pair to $0,3$, respectively. For each difference $d$ the table tests every $z\in Q$ and keeps precisely those with $z-d\in Q$.

| $d$ | $Q\cap(d+Q)$ | Surviving $z-d$ | Common red neighbors |
|---|---|---|---|
| $1$ | $2,9,16$ | $1,8,15$ | $3$ |
| $3$ | $1,2,4,16$ | $15,16,1,13$ | $4$ |

Every vertex has eight red neighbors, giving parameters $(17,8,3,4)$. Normalize one edge of a hypothetical red four-clique to $0,1$. Its remaining two vertices must be adjacent members of $2,9,16$. The three positive differences are $7,7,14$, all in $3Q$, a contradiction. A blue four-clique would map to a red one by multiplication by $3$. Equivalently the red graph has no independent four-set.

All squares in (3.8) vanish, giving $T_{\mathrm{mono}}=17\cdot16\cdot12/24=136$. Independently, there are $17\cdot8/2=68$ red edges. Each is in three red triangles and each triangle contains three edges. Hence there are $68\cdot3/3=68$ red triangles. Complement isomorphism gives as many blue triangles, agreeing with the first count.

Among $18$ vertices choose any vertex $v$. Of its $17$ incident edges, at least $9$ have the same color, say red. By Theorem 3.1, if these $9$ red neighbors contain no blue four-clique, they contain a red triangle that forms a red four-clique with $v$. Together with the construction on $17$ vertices, this proves $R(4,4)=18$.

<a id="het-app03-ch2-boundary"></a>
### 2.5 Additional information for larger cliques

To prove finiteness in general, start with $R(1,t)=R(s,1)=1$. For $s,t\ge2$, choose a vertex among $R(s-1,t)+R(s,t-1)$ vertices. If it has fewer than $R(s-1,t)$ red neighbors, it has at least $R(s,t-1)$ blue neighbors. A neighborhood meeting its threshold contains either the target clique of the other color or a clique in its own color that extends to the target by adding the chosen vertex. Induction on $s+t$ proves finiteness.

For $k\ge3$ let $u=R(k-1,k)$. By symmetry of the two colors, the preceding argument on $2u$ vertices yields $R(k,k)\le2u$. If a coloring on $2u-1$ vertices has no monochromatic $k$-clique, the red and blue degrees at every vertex are both at most $u-1$. Since they sum to $2u-2$, each must equal $u-1$.

Continue to assume that the coloring avoids both target cliques. Set $n=2u-1-d$ for an integer $d$ with $0\le d\le u-1$. The two degree bounds give $u-1-d\le r_v\le u-1$. The midpoint is $(n-1)/2$, and absolute deviations are at most $d/2$. The weighted sum of squares in (3.8) is therefore at most $nd^2/8$.

For $d=0$ the weighted sum of squares is $0$. For $d=1$ the two possible red degrees give deviations of $\pm1/2$, so the weighted sum is always $n/8$. Only for $d\ge2$ does the interval allow different squared deviations at a vertex. For example, the upper endpoint and the integer just below it yield $(d/2)^2$ and $(d/2-1)^2$, respectively.

For any $k\ge5$, the two graphs from Chapter 1 yield a stronger pair of counterexamples even when all red degrees are known. Start with $G_R$ or $G_S$ as the red graph. Add $k-4$ new vertices joined in red to one another and to every old vertex. Old red degrees are $6+k-4$ and new red degrees are $16+k-5$ in both graphs. The entire red degree lists and total monochromatic triangle counts still agree.

Any red four-clique in $G_R$ together with all $k-4$ new vertices forms a red $k$-clique. In the extension of $G_S$, a red $k$-clique would contain at least four old vertices mutually joined in red, contradicting $K_4(G_S)=0$ from Chapter 1. Thus even the full red degree sequence and the total number of monochromatic triangles computed from (3.8) do not determine whether a red $k$-clique exists.

<a id="het-app03-ch3"></a>
## Chapter 3. Two-sample separation, unimodular inversion and two frequencies

<a id="het-app03-ch3-two"></a>
### 3.1 Canceling one echo in the second observation

Let two channels start at $u,v$. A first observation gives only their sum. At the next step the channels are multiplied by known factors $\lambda_1,\lambda_2$. The observations $y_0,y_1$ are exact. We seek both original values. We work first over the rationals, and the calculation also holds over the complex numbers.

Kalman's observability criterion [7] lets us test uniqueness of the initial state by stacking the outputs at two times. Here we can also eliminate a channel explicitly. To predict the next reading at the second channel's rate, we must apply that rate to the entire initial sum.

$$
\begin{pmatrix}y_0\\y_1\end{pmatrix}
=H_{\lambda_1,\lambda_2}\begin{pmatrix}u\\v\end{pmatrix},
\qquad
H_{\lambda_1,\lambda_2}=
\begin{pmatrix}1&1\\\lambda_1&\lambda_2\end{pmatrix}.
$$

Rows index observation times and columns index channels. For $d=1$, let $M$ denote the sampling matrix of Theorem 0.4(1) in Core Volume 00. Equation (5.4) gives its inverse. Here we use the transpose convention $H_{\lambda_1,\lambda_2}=M^{\mathsf T}$, so whenever the inverse exists we have $H_{\lambda_1,\lambda_2}^{-1}=(M^{-1})^{\mathsf T}$.

**Proposition 3.5.** Both initial values are uniquely recoverable from the two observations if and only if $\lambda_1\ne\lambda_2$. In that case

$$
H_{\lambda_1,\lambda_2}^{-1}
=\frac1{\lambda_1-\lambda_2}
\begin{pmatrix}-\lambda_2&1\\\lambda_1&-1\end{pmatrix}.
\tag{3.11}
$$

**Proof.** Use $y_0$ to predict the echo $\lambda_2 y_0$ if the whole sum evolved by the second multiplier. Subtract it from $y_1$ to eliminate the second channel. Exchange the channels and reverse the subtraction to keep the same denominator.

$$
\begin{aligned}
y_1-\lambda_2 y_0&=(\lambda_1-\lambda_2)u,\\
\lambda_1 y_0-y_1&=(\lambda_1-\lambda_2)v .
\end{aligned}
$$

When $\lambda_1-\lambda_2\ne0$, dividing both equations by this difference yields (3.11). The recovered values sum to $y_0$, and their weighted sum with weights $\lambda_1,\lambda_2$ equals $y_1$. Conversely, if $\lambda_1=\lambda_2$, the second row is a multiple of the first and all pairs $(u+c,v-c)$ produce the same observations. Thus $\lambda_1\ne\lambda_2$ is necessary and sufficient for unique separation.

| $(u,v)$ | $(\lambda_1,\lambda_2)$ | $(y_0,y_1)$ | First numerator | Second numerator |
|---|---|---|---|---|
| $(7,-4)$ | $(3,-2)$ | $(3,29)$ | $29+6=35$ | $9-29=-20$ |
| $(7,-4)$ | $(3,5/2)$ | $(3,11)$ | $11-15/2=7/2$ | $9-11=-2$ |
| $(7,-4)$ | $(3,3)$ | $(3,9)$ | $0$ | $0$ |
| $(8,-5)$ | $(3,3)$ | $(3,9)$ | $0$ | $0$ |

Divide the first row by $5$ and the second by $1/2$ to obtain the same values. An early triangle inequality on the first numerator in row two would give only $|u|\le(11+15/2)/(1/2)=37$, far above $7$. Rule IV preserves the phase of the echo and the order of subtraction. In the last two rows the zero numerators come with a zero denominator. They cannot establish zero channel values.

<a id="het-app03-ch3-lattice"></a>
### 3.2 Divisibility for integer recovery from a rational inverse

Let $H$ be an invertible rational matrix of order $r$ and $B$ a rational target matrix of size $s\times r$. We seek an integer matrix $F\in\mathbb Z^{s\times r}$ such that for every rational input $x$ the observation $y=Hx$ yields $Bx=Fy$. Then $F$ maps every integer observation vector to an integer target vector without rounding.

This is a row-by-row instance of the lattice membership problem in integer linear algebra [8]. After clearing a common denominator, we ask whether each target row is an integer combination of the observation rows. Invertibility over the rationals alone leaves that question undecided.

**Proposition 3.6.** Take a positive common denominator $d$ for both matrices and put $A=dH,\ D=dB$. The following conditions are equivalent.

$$
\begin{aligned}
 &F=BH^{-1}\in\mathbb Z^{s\times r},\\
 &B(H^{-1}\mathbb Z^r)\subseteq\mathbb Z^s,\\
 &\exists F\in\mathbb{Z}^{s\times r},\ D=FA,\\
 &|\det A|\mid (D\operatorname{adj}(A))_{ij}\quad(1\le i\le s,\ 1\le j\le r).
\end{aligned}
\tag{3.12}
$$

The third line says that each row of $D$ is an integer linear combination of the rows of $A$. The fourth says that $|\det A|$ divides every entry of $D\operatorname{adj}(A)$.

**Proof.** Surjectivity of the observation makes the recovery matrix unique. Right multiplication by $H^{-1}$ gives the candidate in the first line. An integer matrix maps every integer vector to an integer vector. Conversely, insert the standard basis vectors one at a time. Their integer images are its columns. This proves the equivalence of the first two lines.

Multiplying $B=FH$ by $d$ gives $D=FA$, where $F$ supplies in row $i$ the coefficients that combine the rows of $A$ into the $i$-th target row. By cofactor expansion the diagonal entries of $A\operatorname{adj}(A)$ equal $\det A$. Off-diagonal entries are determinants with a repeated row and vanish. Thus $F=D\operatorname{adj}(A)/\det A$, and entrywise divisibility gives the last line.

For instance let $H=\operatorname{diag}(1/2,3/2)$. Taking $d=2$ gives $A=\operatorname{diag}(1,3)$ and $\det A=3$. Changing only the target changes the answer.

| $B$ | $D$ | $D\operatorname{adj}(A)$ | $F$ | Integral |
|---|---|---|---|---|
| $(1,3)$ | $(2,6)$ | $(6,6)$ | $(2,2)$ | Yes |
| $(1,1)$ | $(2,2)$ | $(6,2)$ | $(2,2/3)$ | No |

For the second row take $y=(0,1)^{\mathsf T}$. Recovery gives $2/3$, disproving integer recovery on the whole lattice. If $x$ is required to be integral, attainable observations can be restricted. For $H=\operatorname{diag}(2,1)$ and integer inputs, the first coordinate $y_1$ is always even. Thus $y_1/2$ is integer-valued on that image, although its coefficient is $1/2$.

<a id="het-app03-ch3-five"></a>
### 3.3 Five observations and the independent role of each row

Take $x=(2,-1,3,0,-2)^{\mathsf T}$. Index the five unknowns from zero through four. Row $i$ uses the first $i+1$ entries with weights $\binom ij$. This gives the unit lower triangular matrix below and a candidate inverse with alternating signs.

$$
H_5=\begin{pmatrix}
1&0&0&0&0\\
1&1&0&0&0\\
1&2&1&0&0\\
1&3&3&1&0\\
1&4&6&4&1
\end{pmatrix},\qquad
L_5=\begin{pmatrix}
1&0&0&0&0\\
-1&1&0&0&0\\
1&-2&1&0&0\\
-1&3&-3&1&0\\
1&-4&6&-4&1
\end{pmatrix}.
\tag{3.13}
$$

The two matrices in (3.13) satisfy $H_5L_5=I_5$.

**Proof.** From $i$ objects choose $k$ and mark $j$ of those chosen. Equivalently mark $j$ first and add $k-j$ from the remaining objects. Thus $\binom ik\binom kj=\binom ij\binom{i-j}{k-j}$. In $H_5L_5$, for $i\ge j$ put $\ell=k-j$ and substitute term by term to obtain

$$
(H_5L_5)_{ij}
=\binom ij\sum_{\ell=0}^{i-j}(-1)^\ell\binom{i-j}{\ell}
=\begin{cases}1&i=j,\\0&i>j.\end{cases}
$$

For $i>j$ the binomial theorem reduces the sum to $(1-1)^{i-j}=0$, while for $i=j$ the sole term is $1$. For $i<j$ the product entry vanishes because both factors are lower triangular. The unit lower triangular matrix $H_5$ has determinant $1$, so $H_5$ is unimodular and $L_5=H_5^{-1}$. The table checks the observations $y=H_5x$ and verifies $L_5y=x$ row by row.

| $i$ | Expansion of $y_i$ | $y_i$ | Expansion of $(L_5y)_i$ | $x_i$ |
|---|---|---|---|---|
| $0$ | $2$ | $2$ | $2$ | $2$ |
| $1$ | $2-1$ | $1$ | $-2+1$ | $-1$ |
| $2$ | $2-2+3$ | $3$ | $2-2+3$ | $3$ |
| $3$ | $2-3+9$ | $8$ | $-2+3-9+8$ | $0$ |
| $4$ | $2-4+18-2$ | $14$ | $2-4+18-32+14$ | $-2$ |

For just the total, use the target row $B=(1,1,1,1,1)$. Column sums of $L_5$ give $F=BL_5=(1,-2,4,-3,1)$, so $Bx=2-2+12-24+14=2$. Can one omit one of the five original measurements if this is the only target?

Zhang, Fernando, and Darouach [9] quantify the information added by a target row through a rank difference. For each observation row we delete, we take the corresponding column of the inverse. Varying the input along that column tests whether the four remaining readings determine the sum.

Let $H_{-i}$ omit row $i$ and take $w_i=L_5e_i$. Then $H_5 w_i=e_i$, changing only the omitted observation. Read the vectors below as columns.

| Deleted row | $w_i$ | $H_{-i}w_i$ | $Bw_i$ | $B(x+w_i)$ |
|---|---|---|---|---|
| $0$ | $(1,-1,1,-1,1)$ | $0$ | $1$ | $3$ |
| $1$ | $(0,1,-2,3,-4)$ | $0$ | $-2$ | $0$ |
| $2$ | $(0,0,1,-3,6)$ | $0$ | $4$ | $6$ |
| $3$ | $(0,0,0,1,-4)$ | $0$ | $-3$ | $-1$ |
| $4$ | $(0,0,0,0,1)$ | $0$ | $1$ | $3$ |

The remaining four rows are independent, so $\ker H_{-i}$ has dimension one. For each $i$ the table shows $Bw_i\ne0$, hence $\nu(H_{-i},B)=1$. The inputs $x$ and $x+w_i$ have identical observations but different totals, so no decoder can recover the total uniquely. If the choice is confined to the rows of $H_5$, all five are indispensable. If the measurements can be redesigned, the single row $B$ suffices.

<a id="het-app03-ch3-frequency"></a>
### 3.4 The frequency-difference condition for complex samples

Let the angular frequencies $\omega_1,\omega_2$ be known real numbers and the unknown amplitudes $a,b$ be complex. We observe complete complex values, including both real and imaginary parts. Sample at $t_j=j\Delta t$ for $\Delta t>0$ and $j=0,1,\ldots$. With $z_k=e^{\mathrm i\omega_k\Delta t}$, we have

$$
y_j=a z_1^j+b z_2^j,\qquad
H(\Delta t)=\begin{pmatrix}1&1\\ z_1&z_2\end{pmatrix},
\qquad B=I_2 .
$$

**Theorem 3.3.** The first two complex samples determine $(a,b)$ uniquely if and only if $(\omega_1-\omega_2)\Delta t\notin2\pi\mathbb Z$. If this product equals $2\pi m$ for $m\in\mathbb Z$, the observation map has a one-dimensional complex kernel even when all samples at that spacing are retained.

**Proof.** Since $z_2$ is nonzero, $z_1=z_2$ is equivalent to $e^{\mathrm i(\omega_1-\omega_2)\Delta t}=1$, the stated full-period condition. For distinct factors use (3.11). When both equal $z$, every sample has the form $y_j=(a+b)z^j$. The observation maps for the first two samples and for the entire sequence have the same kernel

$$
\left\{(+c,-c)^{\mathsf T}:c\in\mathbb C\right\}.
$$

With $B=I_2$ we get $\nu(H,B)=1$. If the target is only $a+b$, the row $(1,1)$ vanishes on that kernel and the loss immediately drops to zero. The resolving power of a sampling system must be stated together with its target.

**Counterexample 3.3.** For angular frequencies $(3,1)$ and the same two pairs of amplitudes, change the sampling interval from $\pi/2$ to $\pi$. The table lists the first three complex samples in each case.

| $\Delta t$ | $(z_1,z_2)$ | $(a,b)$ | $y_0$ | $y_1$ | $y_2$ |
|---|---|---|---|---|---|
| $\pi/2$ | $(-\mathrm i,\mathrm i)$ | $(4,1)$ | $5$ | $-3\mathrm i$ | $-5$ |
| $\pi/2$ | $(-\mathrm i,\mathrm i)$ | $(5,0)$ | $5$ | $-5\mathrm i$ | $-5$ |
| $\pi$ | $(-1,-1)$ | $(4,1)$ | $5$ | $-5$ | $5$ |
| $\pi$ | $(-1,-1)$ | $(5,0)$ | $5$ | $-5$ | $5$ |

Substituting the first row into $a=(y_1-z_2 y_0)/(z_1-z_2)$ yields $(-3\mathrm i-5\mathrm i)/(-2\mathrm i)=4$, and the sum then gives $b=1$. Retaining only real parts reduces the first three samples in both of the first two rows to $(5,0,-5)$. Thus the uniqueness result in Theorem 3.3 relies on observing the full complex values.

<a id="het-app03-ch3-scale"></a>
### 3.5 Error amplification while separation is possible

Moitra [10] studied how node separation affects the condition number of Vandermonde matrices. For the two frequencies below, perturbing only the second sample gives the error in each amplitude as an explicit function of the chord length between the sampling nodes.

Continue with $(3,1)$. Perturb only the second sample by $\epsilon\ne0$. The reconstruction errors are $\pm\epsilon/(z_1-z_2)$. Write $h=\Delta t$ and combine the phases using $z_1-z_2=e^{2\mathrm ih}(e^{\mathrm ih}-e^{-\mathrm ih})$. For $0<h<\pi$ this gives

$$
|\delta a|=\frac{|\epsilon|}{2\sin h},\qquad
|\delta a|^2+|\delta b|^2
=\frac{|\epsilon|^2}{2\sin^2 h}.
\tag{3.14}
$$

| $h$ | $2\sin h$ | $\lvert\delta a\rvert/\lvert\epsilon\rvert$ | Total squared gain |
|---|---|---|---|
| $\pi/2$ | $2$ | $1/2$ | $1/2$ |
| $\pi/4$ | $\sqrt2$ | $1/\sqrt2$ | $1$ |
| $\pi/6$ | $1$ | $1$ | $2$ |

Isolate the nonhomogeneous correction in the phase difference. Set $h_m=2^{-m}h_0$, with $0<h_0\le\pi/2$, and $s_m=h_m/\sin h_m$. Use $|\epsilon|/(2h_0)$ and $|\epsilon|^2/(2h_0^2)$ as the reference quantities of the two channels. Then

$$
|\delta a|=\frac{|\epsilon|}{2h_0}\,2^m s_m,\qquad
|\delta a|^2+|\delta b|^2
=\frac{|\epsilon|^2}{2h_0^2}\,4^m s_m^2 .
$$

In Rule II the ratio of homogeneous scales is $4^m/2^m=2^m$. Including the correction factors makes the ratio $2^m s_m$. For $0<h<\pi/2$, the identity $\sin h=\int_0^h\cos t\,dt$ implies $h\cos h\le\sin h\le h$, so $s_m\to1$ by the squeeze theorem. Although the observation matrix has full rank for each finite $m$, the reconstruction error for a fixed nonzero perturbation has no uniform upper bound.

<a id="het-app03-ch4"></a>
## Chapter 4. Multistage state summaries and streaming weighted means

<a id="het-app03-ch4-factor"></a>
### 4.1 Defining answers on attainable keys

Myhill [11] used continuations to distinguish prefixes of input strings. In a multistage decision, a continuation also tests whether an action is feasible. Including those answers in the target lets us check the sufficiency of a summary on the keys that actually occur.

A decision prefix can be recorded in many ways, and data blocks can use different local units. Rule III asks whether later calculations can distinguish inputs recorded under a common key. Let $\Omega$ be the allowed inputs, $q:\Omega\to\mathcal K$ the summary key and $f:\Omega\to\mathcal Y$ the target. For any such map $p$ write

$$
\mathcal E(p)=\{(x,x')\in\Omega^2:p(x)=p(x')\}.
$$

**Theorem 3.4.** On the set of attainable keys $q(\Omega)$ there is a unique map $\bar f:q(\Omega)\to\mathcal Y$ such that $f=\bar f\circ q$ if and only if

$$
\mathcal E(q)\subseteq\mathcal E(f).
\tag{3.15}
$$

**Proof.** If a factorization exists and $q(x)=q(x')$, applying $\bar f$ to both sides yields $f(x)=f(x')$. Conversely, for an attainable key $k$ collect the target values of all inputs with $q(x)=k$. Attainability makes this set nonempty, and (3.15) makes any two of its elements equal. Taking $\bar f(k)$ to be its unique element yields $\bar f(q(x))=f(x)$.

At each $k=q(x)$ any second factorization must also give $f(x)$, proving uniqueness. The identity assigns no value to unattainable keys in $\mathcal K$. For example, take $\Omega=\{a\}$, $\mathcal K=\{0,1\}$, $q(a)=0$ and $f(a)=7$ with integer target values. At key $1$ either value $8$ or $9$ leaves the composite unchanged.

For finite $\Omega$, choose for each attainable key $k$ a representative $j(k)$ in its fiber. The resulting map $j$ is a section satisfying $q(j(k))=k$. By (3.15), $f(j(q(x)))=f(x)$ regardless of the choice of representative. If one key has two different answers, any fixed representative fails for at least one. For a family of subsequent questions, collect the answers in a vector $f$ and test (3.15) component by component.

<a id="het-app03-ch4-budget"></a>
### 4.2 Example 4A. How a unit of budget changes the last row

The budget is $W=4$. At stage one choose one of four branches $A,B,C,D$ and receive the listed reward $p$. The remaining budget $w$ equals $4$ minus cost. In the state key $(1,p,w)$, the leading $1$ denotes stage one. At stage two choose one affordable action from a common menu, including the option of spending nothing. Unused budget has no terminal value.

Under Nerode's criterion [12], one distinguishing continuation rules out merging two prefixes. Two paths here have earned the same reward and differ by one unit of remaining budget. Which choices at the second stage does that unit change?

| Stage one | Cost | $p$ | $w$ | State key |
|---|---|---|---|---|
| $A$ | $3$ | $5$ | $1$ | $(1,5,1)$ |
| $B$ | $2$ | $5$ | $2$ | $(1,5,2)$ |
| $C$ | $1$ | $2$ | $3$ | $(1,2,3)$ |
| $D$ | $0$ | $0$ | $4$ | $(1,0,4)$ |

| Stage two action | $a_0$ | $a_1$ | $a_2$ | $a_3$ |
|---|---|---|---|---|
| Cost $c$ | $0$ | $1$ | $2$ | $3$ |
| Gain $g(c)$ | $0$ | $4$ | $5$ | $6$ |

Let $G(w)$ be the largest gain available at stage two and let $f$ be the optimal final value after a given prefix. After stage one the calculation reads

$$
G(w)=\max_{\substack{c\in\{0,1,2,3\}\\c\le w}}g(c),
\qquad
\bar f(1,p,w)=p+G(w).
\tag{3.16}
$$

As the budget increases, compare the gain from each newly affordable action with the previous maximum. For budgets $0,1,2,3,4$, the values of $G$ are $0,4,5,6,6$, respectively. A dash indicates that the action is infeasible under the remaining budget.

| Prefix | $a_0$ | $a_1$ | $a_2$ | $a_3$ | Optimum |
|---|---|---|---|---|---|
| $A$ | $5$ | $9$ | $-$ | $-$ | $9$ |
| $B$ | $5$ | $9$ | $10$ | $-$ | $10$ |
| $C$ | $2$ | $6$ | $7$ | $8$ | $8$ |
| $D$ | $0$ | $4$ | $5$ | $6$ | $6$ |

**Proof of (3.16).** Two prefixes with the same stage, earned reward and remaining budget have the same menu. After stage one action $c$ updates the key to $(2,p+g(c),w-c)$, and the terminal rule reads the second coordinate. Thus every feasible action gives the same terminal value on equal keys, as does the maximum. Theorem 3.4 gives precisely (3.16). The largest of the four branch optima is $10$, attained by $B$ followed by $a_2$.

**Counterexample 3.4A.** Process the inputs in order $A,B,C,D$ and keep the first arrival for each key. Omitting the remaining budget maps both $(1,5,1)$ and $(1,5,2)$ to $(1,5)$, so only the former survives. The three retained rows have maximum $\max(9,8,6)=9$, which is $1$ below the true optimum. The lost gain comes from the additional action $a_2$ available to the second prefix.

Keeping the later arrival would recover the global optimum in this instance, yet key $(1,5)$ would still fail to answer both prefix questions. For the maximum alone a separate dominance proof is possible. At equal earned reward, the larger budget gives a superset of feasible actions. Applying that pruning rule still requires a budget comparison.

At the end of stage one we can compress the budget coordinate to $\min(w,3)$. Once $w\ge3$, every action is feasible and a larger budget changes neither the terminal value of any action nor the optimum. Merging budgets $w=1$ and $w=2$ would fail, as the counterexample in rows $A,B$ shows. Thus the actions available at the next stage determine which budget distinctions the key must preserve.

<a id="het-app03-ch4-stream"></a>
### 4.3 Example 4B. Local maxima and a common unit for merging

Each item of a finite nonempty index set $I$ has a real score $s_i$ and real value $x_i$. We want the exponentially weighted mean. Subtracting a common $c$ from all scores multiplies both numerator and denominator by $e^{-c}$, leaving their ratio unchanged. Rule I permits removing this common shift.

$$
M(I)=\frac{\sum_{i\in I}e^{s_i}x_i}{\sum_{i\in I}e^{s_i}}
=\frac{\sum_{i\in I}e^{s_i-c}x_i}{\sum_{i\in I}e^{s_i-c}}.
\tag{3.17}
$$

In streaming input the individual items may be discarded once a block has been read. Choose the local maximum as reference in each nonempty block $I_r$ and define

$$
m_r=\max_{i\in I_r}s_i,\qquad
Z_r=\sum_{i\in I_r}e^{s_i-m_r},\qquad
N_r=\sum_{i\in I_r}e^{s_i-m_r}x_i.
$$

All exponents are nonpositive and a maximizing item has weight exactly $1$, so $1\le Z_r\le |I_r|$. The block mean is $N_r/Z_r$. Changing the reference to $c$ multiplies both stored sums by $e^{m_r-c}$, since $s_i-c=(s_i-m_r)+(m_r-c)$.

Directional derivatives in convex analysis [13] give another view of this mean. Vary the score vector in the direction of the data vector. The initial rate of change of the log of the sum of exponentials is the weighted mean. When computing this derivative by blocks, the difference between the peaks sets their relative scale.

**Proposition 3.7.** Let $I=I_a\sqcup I_b$ be a disjoint union of nonempty blocks. Put $m_*=\max(m_a,m_b)$, $\alpha=e^{m_a-m_*}$ and $\beta=e^{m_b-m_*}$. The two local summaries determine the merged summary and mean by

$$
\begin{aligned}
Z_*&=\alpha Z_a+\beta Z_b,\\
N_*&=\alpha N_a+\beta N_b,\\
q(I)&=(m_*,Z_*,N_*),\qquad M(I)=N_*/Z_* .
\end{aligned}
\tag{3.18}
$$

**Proof.** Split the sums on $I$ at reference $m_*$ by block. For $i\in I_a$ the factor $e^{m_a-m_*}$ is independent of $i$ and gives $\alpha Z_a$ when taken outside. With $x_i$ inserted in each summand, the same step gives $\alpha N_a$. Apply this argument to the other block. Disjointness counts each contribution once. The denominator is positive, so the ratio is defined.

Subdivide $I_a$ again. A subblock with maximum $m_j$ undergoes two rescalings whose product is $e^{m_j-m_a}e^{m_a-m_*}=e^{m_j-m_*}$. The intermediate exponents cancel at any finite depth. The maximum itself is independent of the grouping. Thus merging is associative and commutative in exact real arithmetic. A new stream item has summary $(s_i,1,x_i)$.

With fixed maxima we can check rank loss by (3.0). Place the local weights $z_i=e^{s_i-m_r}$ and weighted values $n_i=z_ix_i$ in $2|I|$ coordinates. Treat these coordinates as independent real variables. Let $H$ sum them by block into $(Z_a,N_a,Z_b,N_b)^{\mathsf T}$. Let $B$ sum the items directly on the common reference.

Factoring out the block multipliers as above gives identical coefficients for each item in the two calculations. Hence on the entire linear space

$$
B=FH,\qquad
F=\begin{pmatrix}
\alpha&0&\beta&0\\
0&\alpha&0&\beta
\end{pmatrix},
\qquad
\ker H\subseteq\ker B.
$$

Since both blocks are nonempty, the four rows of $H$ have disjoint nonempty supports, so $\operatorname{rank}H=4$. The kernel $\ker H$ has dimension $2|I|-4$ and lies in $\ker B$, hence $\nu(H,B)=0$. For varying maxima, (3.18) shows that each pair of local summaries uniquely determines the global mean, satisfying (3.15). The rank formula (3.0) covers linear sums, and the criterion (3.15) for set maps covers maximization and division.

<a id="het-app03-ch4-drift"></a>
### 4.4 Sign, magnitude and zeros of the error from omitting rescaling

In numerical stability analysis [14] it matters whether an error comes from rounding or from the expression being evaluated. The rational arithmetic below isolates the effect of omitting the rescaling step. We can determine the sign of the error and exactly when it vanishes.

**Counterexample 3.4B.** Specify the data by $w_i=e^{s_i}$, taking scores $\log w_i$, so that all hand calculations use integers and rationals. First compute the global numerator and denominator directly.

| Block | $w_i$ | $x_i$ | $w_ix_i$ | $e^{s_i-m_r}$ | $e^{s_i-m_r}x_i$ |
|---|---|---|---|---|---|
| $a$ | $2$ | $4$ | $8$ | $1$ | $4$ |
| $a$ | $1$ | $-2$ | $-2$ | $1/2$ | $-1$ |
| $b$ | $8$ | $7$ | $56$ | $1$ | $7$ |
| $b$ | $4$ | $3$ | $12$ | $1/2$ | $3/2$ |
| $b$ | $4$ | $-1$ | $-4$ | $1/2$ | $-1/2$ |

The direct totals are $2+1+8+4+4=19$ and $8-2+56+12-4=70$, so $M=70/19$. Local maxima are $\log2$ and $\log8$. Sum the last two columns within each block, then use (3.18) to move to the common reference $\log8$.

| Block | $Z_r$ | $N_r$ | Factor | Denominator term | Numerator term |
|---|---|---|---|---|---|
| $a$ | $3/2$ | $3$ | $1/4$ | $3/8$ | $3/4$ |
| $b$ | $2$ | $8$ | $1$ | $2$ | $8$ |
| Merged | $-$ | $-$ | $-$ | $19/8$ | $35/4$ |

After rescaling the ratio is $(35/4)/(19/8)=70/19$. Keep the partition and local calculations fixed. At merging alone, replace both factors by $1$. The resulting value and signed error are

$$
M_0=\frac{3+8}{3/2+2}=\frac{22}{7},
\qquad
M_0-M=\frac{22}{7}-\frac{70}{19}=-\frac{72}{133}.
\tag{3.19}
$$

The error direction can be predicted. Set $u=N_a/Z_a,\ v=N_b/Z_b$. Putting the difference of the two means over a common denominator yields the numerator

$$
\begin{aligned}
&(Z_a u+Z_b v)(\alpha Z_a+\beta Z_b)\\
&\quad-(\alpha Z_a u+\beta Z_b v)(Z_a+Z_b)\\
&=Z_aZ_b(\beta u+\alpha v-\alpha u-\beta v).
\end{aligned}
$$

Rule IV cancels the within-block square terms exactly before any bound. What remains is a product of differences between blocks, giving

$$
M_0-M=
\frac{Z_a Z_b(\beta-\alpha)(u-v)}
{(Z_a+Z_b)(\alpha Z_a+\beta Z_b)} .
\tag{3.20}
$$

Since the denominator and $Z_a,Z_b$ are strictly positive, the error vanishes exactly when the two maxima agree ($\alpha=\beta$) or the two means agree ($u=v$). Here $\beta>\alpha$ and $u=2<4=v$. Adding the local sums without rescaling gives too much weight to the block with the lower mean, so the error is negative. Taking absolute values before cancellation would hide both zero-error conditions in the resulting bound.

Finally divide all weights of block $b$ by $4$, obtaining $2,1,1$. Its locally normalized weights remain $1,1/2,1/2$, so the two summaries without maxima are unchanged. Yet the new global mean is $(6+16)/(3+4)=22/7$. This input pair proves that without the relative peak information no later processing of the two local sum pairs can recover the general global mean.

Given the two pairs of local sums, the difference between the maxima suffices to compute the final mean. To admit future items, the current common reference must be comparable to a new score. Shifting both blocks together preserves the current mean but changes their weight relative to the same incoming item. Keeping $m_*$ makes (3.18) reusable without revisiting earlier data.

<a id="het-app03-summary"></a>
## Closing summary. Working back from the answer to the data needed

| Question | Decisive calculation | Check |
|---|---|---|
| Walk traces and four-cliques | Rules I, III and IV. Separate the constant direction and keep the intermediate vertex inside the neighborhood | Equal spectra, clique counts $8,0$ |
| Cliques in two colors | Rules II and IV. Compare scales after square completion, then restrict neighborhoods | Three thresholds $6,9,18$ |
| Five-row inverse | Rules III and IV. Divisibility and directions exposed by deletion | Deleting any row gives rank loss $1$ for the total |
| Two complex tones | Rules II and IV. Cancel the echo before checking the denominator and gain | At a full difference period only the sum remains |
| Two-stage budget | Rule III. Check feasible actions on every key | First arrival gives $9$ without budget, optimum $10$ |
| Block means | Rules I, III and IV. Add after changing to a common reference | Drift without rescaling is $-72/133$ |

The two people in the introduction can exchange a small new table. For each root, work in the graph induced by its open neighborhood. Sum the common-neighbor counts in that graph over its directed edges. Add the entries and divide by $24$ to get the four-clique count. The total alone answers the original question. To identify vertices lying in a four-clique, keep the separate root entries. How far the table can be compressed depends on the next question.

<a id="het-app03-references"></a>

## References

[1] S. S. Shrikhande (1959), "The uniqueness of the L2 association scheme," *Annals of Mathematical Statistics* 30(3), 781--798.

[2] A. E. Brouwer and W. H. Haemers (2012), *Spectra of Graphs*, Springer, New York.

[3] B. Bollobas (1998), *Modern Graph Theory*, Graduate Texts in Mathematics 184, Springer, New York.

[4] F. J. MacWilliams and N. J. A. Sloane (1977), *The Theory of Error-Correcting Codes*, North-Holland, Amsterdam.

[5] R. E. Greenwood and A. M. Gleason (1955), "Combinatorial relations and chromatic graphs," *Canadian Journal of Mathematics* 7, 1--7.

[6] R. L. Graham, B. L. Rothschild, and J. H. Spencer (1990), *Ramsey Theory*, 2nd ed., Wiley, New York.

[7] R. E. Kalman (1960), "On the general theory of control systems," *Proceedings of the First IFAC World Congress, Butterworths, London* 1, 481--492.

[8] A. Schrijver (1986), *Theory of Linear and Integer Programming*, Wiley, Chichester.

[9] Y. Zhang, T. Fernando, and M. Darouach (2025), "Functional Observability, Structural Functional Observability, and Optimal Sensor Placement," *IEEE Transactions on Automatic Control* 70(3), 1592--1607.

[10] A. Moitra (2015), "Super-resolution, extremal functions and the condition number of Vandermonde matrices," *Proceedings of the 47th Annual ACM Symposium on Theory of Computing (STOC 2015)*, pp. 821--830.

[11] J. Myhill (1957), "Finite automata and the representation of events," *Fundamental Concepts in the Theory of Systems, WADC Technical Report 57-624, Wright Air Development Center*, pp. 112--137.

[12] A. Nerode (1958), "Linear automaton transformations," *Proceedings of the American Mathematical Society* 9(4), 541--544.

[13] R. T. Rockafellar (1970), *Convex Analysis*, Princeton University Press, Princeton.

[14] N. J. Higham (2002), *Accuracy and Stability of Numerical Algorithms*, 2nd ed., SIAM, Philadelphia.
