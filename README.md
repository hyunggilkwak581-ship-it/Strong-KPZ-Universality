# Strong KPZ universality for directed polymers and last-passage percolation

*19 December 2026*

This paper studies convergence to the directed landscape for directed polymers at fixed positive temperature and for directed last-passage percolation.

[**AI statement**](#ai-statement) · [**Credit and authorship**](#credit-and-authorship) · [Paper (PDF)](Strong%20KPZ_Weak_Moments_Polymer_DLPP.pdf) · [Download PDF](Strong%20KPZ_Weak_Moments_Polymer_DLPP.pdf?raw=true) · [Main results](#models-and-main-results) · [Structure of the proof](#structure-of-the-proof) · [Citation](#citation)

*Acknowledgements.* We thank Dangzheng Liu for pointing out the relation between the growth recursions for directed polymers and directed last-passage percolation, in particular the approximation of $`|u|/2`$ by $`\beta^{-1}\log\cosh(\beta u/2)`$ as $`\beta\to\infty`$.

## AI statement

> **Only AI models have checked the proofs.** Hyung-Gil Kwak and Yuxuan Zong formulated the [questions below](#questions-we-put-to-the-models) and directed the investigation. AI models developed substantial parts of the proofs, drafted much of the manuscript and helped prepare this README.

### Credit and authorship

We respect and share the view expressed by many in the KPZ community that mathematical credit should reflect what each person has contributed. Formulating a question, finding an argument, checking it and explaining why it works are distinct contributions. Each deserves recognition in its own right.

We believe that authorship entails understanding the arguments in a paper and being prepared to explain and defend them. Neither of us has verified the proofs in this manuscript. We take responsibility for the account of our contributions given here and for circulating the manuscript. We claim neither authorship of the proofs nor priority for resolving the conjecture.

### Questions we put to the models

We first worked with GPT-6.2 Astra and Pharos on directed polymers in the intermediate disorder regime. The results of this investigation will appear separately in joint work of Yuxuan Zong with collaborators. We then used GPT-6.3 Astra in Persistent mode to study strong KPZ universality for directed polymers at fixed inverse temperature $`\beta>0`$.

We summarize three questions from our prompts and indicate where they arise in the argument. See also the [AI statement on page 7 of the paper](Strong%20KPZ_Weak_Moments_Polymer_DLPP.pdf#page=7).

**Comparison of transfer matrix products.** The work of [Mu, Saberi, and Kardar](https://arxiv.org/abs/2608.03730) on mutually avoiding polymers led us to ask how the same product of transfer matrices acts on different initial profiles. Drawing on [Kwak’s comparison of matrix products for circular ensembles](https://arxiv.org/pdf/2610.35808v1#page=671), we asked whether cancellations between terms of different orders could be used to compare the polymer with an integrable model without an exact formula for the distribution of the free energy.

The [example in Section 2](#comparison-of-products) illustrates why the order of summation matters. On three successive intervals, a quadratic term and a cubic term in the differences of the kernel distributions combine to restore the lattice distribution on the middle interval. The independent weights on this interval are used to couple two boundary profiles in the argument for [(35.14)](#separated-and-adjacent-intervals).

**Intersections of polymer paths.** The replica Bethe ansatz calculations of [Kardar](https://doi.org/10.1016/0550-3213%2887%2990203-3) and [Emig and Kardar](https://arxiv.org/abs/cond-mat/0101247) suggested a second question. Could one study the interaction between replicas by estimating intersections of paths in the same environment?

Even the mean of the partition function may be infinite under the hypotheses of the paper. Section 11 uses path probabilities conditional on the environment. The [probability that two independent polymer bridges do not meet](#two-paths-in-the-same-environment), given by (7.1), appears as a factor in the [Jacobian in (11.7)](#the-stationary-profile). This is where the geometry of two paths enters the calculation of stationary height fluctuations.

**Passage to zero temperature.** We asked which estimates for polymers extend to last-passage percolation. The growth recursion studied by [Liu, Luo, Wu, and Zong](https://arxiv.org/abs/2609.08308) led us to suggest approximating the maximum of two heights by the smooth function in the polymer recursion.

The [error bound](#the-passage-to-zero-temperature) over $n$ rows is $`n\beta^{-1}\log 2`$, too large on the scale $`n^{1/3}`$ at fixed $`\beta`$. Section 3.1 takes the zero-temperature limit on a finite network. In (32.13) the maximum is taken within each time interval and the sum only over the positions at the intermediate rows.

## Models and main results

Let $`(\xi_z)_{z\in\mathbb Z^2}`$ be independent copies of a nonconstant real random variable $`\xi`$. For an up-right path $`\pi`$ write $`E(\pi)`$ for the sum of the weights along $`\pi`$, excluding the last vertex. For $`x\le y`$ coordinatewise we consider the last-passage time and the polymer free energy

```math
\begin{aligned}
L(x,y)&=\max_{\pi:x\to y}E(\pi),\\
F_\beta(x,y)&=\log\sum_{\pi:x\to y}e^{\beta E(\pi)},
\end{aligned}
```

where $`\beta>0`$ is fixed. We use the same weights for all pairs of endpoints.

*A criterion on the diagonal.* Write $`Z_n^\circ`$ for either quantity from $(0,0)$ to $(n,n)$. Require a path from $(0,0)$ to $(2n,2n)$ to pass through $(n,n)$. The last-passage time under this restriction is the sum of two independent copies of $`Z_n^\circ`$. For the polymer the two partition functions multiply, so the same assertion holds for the free energy. The weight at $(n,n)$ occurs only in the second half.

Removing the restriction changes the mean from $`2\mathbb E Z_n^\circ`$ to $`\mathbb E Z_{2n}^\circ`$. In their difference the linear term cancels. How much does this difference tell us about the joint fluctuations as both endpoints vary?

Suppose that $`\mathbb P(|\xi|>u)\le Cu^{-\rho}`$ for $`u\ge1`$, where $`5<\rho\le6`$. In directed last-passage percolation (DLPP) suppose also that the limiting passage time per step on the diagonal is strictly less than $`\mathrm{ess\,sup}\,\xi`$. Theorem 42.1 asserts that convergence on the diagonal to the directed landscape is equivalent to

```math
\mathbb E Z_{2n}^\circ-2\mathbb E Z_n^\circ
   \ge c n^\alpha\qquad (\ast)
```

for some $`c>0`$, $`\alpha>1/(\rho-2)`$ and all sufficiently large dyadic $n$. The same criterion holds with the left-hand side replaced by $`\mathbb E|Z_n^\circ-\mathbb E Z_n^\circ|`$. When the field converges, each of these quantities is asymptotic to a positive constant times $n^{1/3}$.

*Convergence of the field.* Suppose that $`\mathbb E|\xi|^p<\infty`$ for every $`0<p<6`$. For the polymer, Theorem 1.1 asserts convergence to the directed landscape on the diagonal for each fixed $`\beta>0`$. For DLPP let $f(v)$ be the limiting passage time per step in direction $(v,1-v)$. The same theorem asserts convergence for every $`0<v<1`$ such that $`f(v)<\mathrm{ess\,sup}\,\xi`$. Under the weaker tail bound above, the DLPP conclusion holds for Lebesgue almost every such $v$ (Corollary 1.3).

More precisely, after centering and scaling, the field converges in distribution to the directed landscape $`\mathcal L`$ of [Dauvergne, Ortmann, and Virág](https://doi.org/10.4310/acta.2022.v229.n2.a1), locally uniformly in $(x,s;y,t)$ with $`s<t`$. The height and transverse scales are of orders $n^{1/3}$ and $n^{2/3}$, respectively. In the same units the centered stationary height at a fixed time, measured from its value at the origin, converges to $`\sqrt{2}B`$, where $B$ is a two-sided standard Brownian motion. For varying initial profiles, the height evolutions converge jointly to coupled KPZ fixed points (Theorem 1.5).

## Related work

For last-passage percolation with bounded weights, Theorem 1.1 of [*Strong KPZ universality for last-passage percolation*](https://github.com/nitromannitol/KPZ-universality/blob/da25e8f9c4893f5211330b84a2c29365deeadd5c/lpp/paper.pdf) (16 December 2026) assumes that the distribution function is log-concave and that the density belongs to $`L^{1+\epsilon}`$ for some $`\epsilon>0`$. It asserts convergence in every interior direction, local Hölder continuity of $f''$ and a positive lower bound on $-f''$ on compact subintervals of $(0,1)$. Sections 11–14 use a comparison of expected maxima for stationary and Brownian profiles to determine the curvature and the scaling constants before identifying the limiting field.

Here Proposition 2.1 identifies the limiting stationary profile as Brownian motion and the limiting field up to a change of scale that may depend on the subsequence. Proposition 2.2 concerns the [convergence of the scaling constants](#convergence-of-the-scaling-constants). The conclusion about curvature in Theorem 1.1 is at the prescribed direction.

The study [*The directed landscape for last-passage percolation with general vertex weights*](https://github.com/nitromannitol/KPZ-universality/blob/03678af5ccfd8534f85d65e880a67eff2eee708a/lpp-general/paper.pdf) (18 December 2026) also considers distributions with atoms and some unbounded distributions. Both texts are AI-generated and unverified. The AI agents were run by A. Bou-Rabee, Z. Yang and L. Zhang. See the [bibliographic information](https://github.com/nitromannitol/KPZ-universality#how-to-cite-these-texts).

## Structure of the proof

- **What determines the stationary profile in a subsequential limit?** The argument for Proposition 2.1 uses the [area identity](#the-stationary-profile) of Section 11. Theorem 26.1 relates the limiting area measure to the first meeting of two paths. Sections 27–28 address the change of measure and the identification of Brownian increments. Section 29 identifies the kernel up to a change of scale.
- **Why should the scales agree along different subsequences?** In the argument for Proposition 2.2, (35.14) estimates the contribution of [separated intervals](#separated-and-adjacent-intervals). The comparison on adjacent intervals leads to four coefficients in Section 36. Section 39 eliminates them to obtain an estimate that is summable over successive doublings.

### Products of transfer matrices

Write $`\xi_{r,i}`$ for the weight at $(i,r-i)$, which we call column $i$ of row $r$. In one step the column either stays fixed or increases by one. Let $`Z_{s,t}(i,j)`$ be the partition function from column $i$ on row $s$ to column $j$ on row $t$. With our convention on the last vertex we have

```math
\begin{aligned}
T_r(i,j)&=e^{\beta \xi_{r,i}}\mathbf{1}_{\{j=i\ \text{or}\ j=i+1\}},\\
Z_{s,t}&=T_s\cdots T_{t-1}.
\end{aligned}
```

For nonnegative vectors $a,b$ of finite support the partition function with these boundary weights is $`a^{\mathsf T}Z_{s,t}b`$, as in [Mu, Saberi, Moessner, and Kardar](https://doi.org/10.1103/cf3y-67f4). Summing over the position at an intermediate row $u$ gives $`Z_{s,t}=Z_{s,u}Z_{u,t}`$. Thus one product gives the partition functions for all choices of the boundary data.

This observation suggested a formulation of the problem related to [Wigner's question](https://doi.org/10.1137/1009001) on the approximation of an operator on Hilbert space by finite random matrices. For Wigner matrices [Kwak](https://arxiv.org/abs/2610.35808) proved convergence in distribution of the resolvents of the rescaled Lanczos matrices at the spectral edge to the resolvent of the stochastic Airy operator. The operator limit gives the joint limit of the eigenvalues and eigenfunctions.

For the polymer, consider the action of the same product on several initial profiles. In logarithmic coordinates, after centering and rescaling, the limiting action for $`s<t`$ is

```math
(\mathcal T_{s,t}h)(y)
=\sup_{x\in\mathbb R}\{h(x)+\mathcal L(x,s;y,t)\}.
```

Here $`h:\mathbb R\to[-\infty,\infty)`$ is upper semicontinuous, finite somewhere and satisfies $`\limsup_{|x|\to\infty}h(x)/x^2\le0`$. For $h$ independent of the future landscape this gives the KPZ fixed point of [Matetski, Quastel, and Remenik](https://doi.org/10.4310/acta.2021.v227.n1.a3).

For instance, let $`h(x_1)=0`$, $`h(x_2)=c`$ and $`h=-\infty`$ elsewhere. Write $`\mathcal L_i=\mathcal L(x_i,s;y,t)`$. Then

```math
\begin{aligned}
&\mathbb P(\max\{\mathcal L_1,c+\mathcal L_2\}\le z)\\
&\quad=\mathbb P(\mathcal L_1\le z,\ \mathcal L_2\le z-c).
\end{aligned}
```

Varying $c$ and $z$ thus recovers the joint distribution of the two landscape values. More generally, we prescribe heights at finitely many initial and terminal points and consider the resulting maximum. Theorem 1.6 gives a criterion for convergence of the field in terms of these scalar random variables and the lower tail of $`\xi`$. The proof uses the characterization of the directed landscape by [Dauvergne and L. Zhang](https://arxiv.org/abs/2412.13032).

### Two paths in the same environment

The replica Bethe ansatz calculations of [Kardar](https://doi.org/10.1016/0550-3213%2887%2990203-3) and [Emig and Kardar](https://arxiv.org/abs/cond-mat/0101247) suggested examining the sites visited by several paths. Indeed, in the expansion of an integer moment of the partition function, a site visited by $k$ replicas contributes $`\mathbb E e^{k\beta\xi}`$. Under our assumptions this expectation may be infinite even for $k=1$.

As in [Mu, Saberi, and Kardar](https://arxiv.org/abs/2608.03730), a single product of transfer matrices already contains information about several polymers. Its entries are the partition functions for one path, and its minors are the partition functions for families of disjoint paths. We can therefore study intersections by first normalizing the path weights in a fixed environment.

Consider, for example, two steps with all path weights equal to one. Take initial columns $0,1$ and terminal columns $1,2$, in this order.

![Four possible pairs of paths. Only the third pair, with both paths in middle column 1, meets.](paths.svg)

*Figure 1.* The labels give the two columns on the middle row. The paths meet only in the third pair.

With rows and columns indexed by the two lists of endpoints, the matrix of partition functions and its determinant are

```math
Z=\begin{pmatrix}2&1\\1&2\end{pmatrix},
\qquad
\det Z=4-1=3.
```

In general, conditional on the environment, take independent polymer paths between the corresponding endpoints. Exchanging their tails at the first meeting preserves the product of their weights. Since any two paths joining the endpoints in reversed order must meet, the exchange cancels exactly the intersecting pairs in the determinant. Thus, for $`Z_{11}Z_{22}>0`$,

```math
\begin{aligned}
\mathbb P_{\xi}(\text{no meeting})
&=\frac{\det Z}{Z_{11}Z_{22}}\\
&=1-\frac{Z_{12}Z_{21}}{Z_{11}Z_{22}}.
\end{aligned}
```

In Figure 1 this probability is $3/4$. [De Luca and Le Doussal](https://doi.org/10.1103/PhysRevE.92.040102) used the continuum analogue in a replica Bethe ansatz calculation of the crossing probability. In (11.7) the probability of no meeting occurs as a factor in a Jacobian.

<details>
<summary>Minors of a product</summary>

For ordered sets $I,J$ of the same size, Cauchy–Binet gives

<div align="center">

$`\displaystyle \det (AB)_{I,J} =\sum_K\det A_{I,K}\det B_{K,J}.`$

</div>

Here the sum is over sets $K$ of the same cardinality as $I$. For a family of disjoint paths, $K$ is the set of occupied columns on the intermediate row. In particular, composition preserves nonnegativity of the minors. This argument applies also to rectangular matrices. The exchange above is the case of two paths in the Lindström–Gessel–Viennot identity, equation (A2) of Mu, Saberi, and Kardar.

</details>

### The passage to zero temperature

Consider the discrete growth equation of [Adhikari and Chatterjee](https://doi.org/10.1214/23-AOP1660) in the form studied by Liu, Luo, Wu, and Zong. Write $m=(x+y)/2$ and $u=x-y$ for neighboring heights $x,y$. In energy units, before adding the weight of the new site, the polymer update is $`H_\beta=\beta^{-1}\log(e^{\beta x}+e^{\beta y})`$. Thus

```math
\begin{aligned}
H_\beta-\frac{\log 2}{\beta}
&=m+\frac1\beta\log\cosh\frac{\beta u}{2},\\
\max(x,y)&=m+\frac{|u|}{2}.
\end{aligned}
```

The first expression converges uniformly to the second as $`\beta\to\infty`$. For the original updates the difference is

```math
H_\beta-\max(x,y)
=\frac1\beta\log(1+e^{-\beta|u|}).
```

Summing the bound over $n$ rows gives $`n\beta^{-1}\log 2`$. A limit theorem at each fixed $`\beta`$ gives no control of this error on the scale $n^{1/3}$. Section 3.1 explains which path identities pass to zero temperature.

In the comparison of products we maximize over paths within each time interval. We sum only over the positions at the intermediate rows. For a fixed number of intervals of total duration $h$ the error in the logarithm is then $`O(\log h)`$, by (32.13).

<details>
<summary>Composition at an intermediate row</summary>

Let $K$ be the last-passage time on a finite network with $P$ admissible paths and write $`Z^\tau`$ for the partition function at inverse temperature $`1/\tau`$. Then

<div align="center">

$`\displaystyle K\le \tau\log Z^\tau\le K+\tau\log P.`$

</div>

For a fixed network this gives the limit as $`\tau\downarrow0`$. On the lattice $`\log P`$ may grow linearly in the number of rows. To see the effect of summing at a single row $u$ with $`s<u<t`$, write

<div align="center">

$`\displaystyle \begin{aligned} K_{s,t}(i,j)&=\max_k A_k,\\ A_k&=K_{s,u}(i,k)+K_{u,t}(k,j). \end{aligned}`$

</div>

Set $`B_{s,t}(i,j)=\exp K_{s,t}(i,j)`$. If there are $R$ admissible columns on row $u$, then

<div align="center">

$`\displaystyle \begin{gathered} 0\le\log\!\left(\sum_k e^{A_k}\right)-\max_k A_k\le\log R,\\ \sum_k e^{A_k}=(B_{s,u}B_{u,t})(i,j). \end{gathered}`$

</div>

For $M$ intervals of lengths $`\ell_1,\ldots,\ell_M`$ the total error is bounded by $`\sum_{i=1}^{M-1}\log(\ell_i+1)`$. For the polymer the product formula is exact. When we apply the comparison to a discontinuous function of the height, we also need to bound the probability of a height in a short interval about the discontinuity.

</details>

### The choice of scales

In the following argument the unit of time is one lattice step for DLPP and two steps for the polymer. Write $V(j)$ for the variance of a stationary height difference over $j$ columns. Let $q(a)$ denote the change in the limiting point-to-line free energy per unit time under a tilt $a$, after subtracting the linear term. Put $Q(a)=(q(a)+q(-a))/2$. At this stage we know neither the asymptotic variance per column nor the quadratic coefficient of $q$ at the origin.

Suppose that at distance $W$ the stationary height difference is of order $`\sqrt W`$. For a fluctuation of size $S$ we should then take $W=S^2$. A tilt $a$ changes the height across this interval by $aW$. Equating this to $S$, and the change $hQ(a)$ over time $h$ to the same quantity, gives

```math
\begin{gathered}
h\,a(h)Q(a(h))=1,\\
S(h)=1/a(h),\qquad W(h)=S(h)^2.
\end{gathered}
```

Proposition 24.2 justifies this choice. One difficulty is that the upper bound of order $`\sqrt j`$ on stationary differences itself requires an estimate on the number of large weights visited by a path.

<details>
<summary>Large weights and the exponent in the diagonal criterion</summary>

We first define a height $`S_T`$ and a width $`W_T`$ by probabilities of reaching specified levels at time $T$. A lower bound on stationary differences, obtained by comparison with a random walk, suffices to give $`W_T\le C S_T^2`$. The expected number of weights of absolute value greater than $`S_T`$ in a rectangle of length $T$ and width $`W_T`$ is then at most

<div align="center">

$`\displaystyle C\frac{T W_T}{S_T^\rho} \le C'\frac{T}{S_T^{\rho-2}}.`$

</div>

The lower bound in $`(*)`$ gives $`S_T\ge c'T^\alpha`$ by comparison with the preceding dyadic time. The resulting upper bound is of order $`T^{1-\alpha(\rho-2)}`$. This is where we use the strict inequality $`\alpha>1/(\rho-2)`$.

Under the moment assumption of Theorem 1.1 we insert independent time intervals. Theorem 18.1 gives $`T^{1+\delta_1}\le C W_T S_T^2`$ for some $`\delta_1>0`$. It follows that $`T\le C' S_T^{4/(1+\delta_1)}`$. We can now take $`\rho`$ strictly between $`2+4/(1+\delta_1)`$ and six. Together with the bound on visits to adjacent columns in Theorem 22.1, this gives an upper bound of order $`\sqrt j`$ in $`L^{p_0}`$ for some $`p_0>2`$ (Theorem 23.2).

</details>

### The stationary profile

In the picture of [Kardar and Zhang, Figure 2](https://doi.org/10.1103/PhysRevLett.58.2087), a segment common to two optimal paths makes no contribution to the difference of their energies. Reversing time suggests following the two paths up to their first meeting. At positive temperature many paths contribute to the free energy. We vary the terminal heights and consider the resulting changes in the two starting heights.

Change the terminal heights one column at a time, first from the left and in a second calculation from the right. The two curves in the plane of the starting heights enclose a signed area. To compute the change in this area as we move the terminal row, it suffices to vary the rewards at two adjacent columns.

For a polymer starting at $a$, write $`p_a^L,p_a^R`$ for the probabilities of using these two exits. For $`i<j`$ the Jacobian of the starting heights with respect to the two exit rewards is

```math
\begin{aligned}
J_{ij}
&=p_i^L p_j^R-p_i^R p_j^L \\
&=p_i^L p_j^R\,\mathbb P_{\xi}^{\,iL,jR}(\text{no meeting}).
\end{aligned}
```

The probability in the second line is for independent bridges from $i$ to $L$ and from $j$ to $R$ in the given environment, when both endpoints are reachable. For example, in Figure 1 with the two exits equally weighted we have $`J_{ij}=(2/3)^2(3/4)=1/3`$.

Let $`\mathcal T_t`$ be the sum of the resulting triangular areas on row $t$. For starting points $r$ columns apart, (11.13) gives

```math
\sum_{t\ge 0}\mathbb E\,\mathcal T_t
=\frac{V(r+1)-V(r)}{2}.
```

Summing the area identity gives the estimate on visits to adjacent columns used in Theorem 22.1. To identify the limit we retain the row $t$ in this sum. In the limit its rescaled value is the first meeting time of the two stationary paths (Theorem 26.1). Weighting by the areas changes the law of the field. The principal step in identifying the stationary profile is to show that the density in the limit is constant (Theorem 28.6).

<details>
<summary>The area identity</summary>

Write $u,v$ for the two terminal rewards. For fixed contributions $`\ell_a,r_a`$ to the log partition functions through the indicated columns and total mass $`C_a\ge0`$ through the other columns, we have

<div align="center">

$`\displaystyle \begin{aligned} H_a&=\log(e^{\ell_a+u}+e^{r_a+v}+C_a),\\ \nabla H_a&=(p_a^L,p_a^R). \end{aligned}`$

</div>

Changing the two rewards simultaneously and changing them successively gives a triangle in the $(u,v)$ plane. Its image has signed area equal to the integral of $`J_{ij}`$ over the triangle. The reward factors cancel in the quotient of partition functions. If $`p_i^L p_j^R=0`$, ordering gives $`J_{ij}=0`$.

For DLPP the heights are piecewise affine in $u,v$. The inequality $`K_{iL}+K_{jR}\ge K_{iR}+K_{jL}`$ for the last-passage times excludes strictly reversed choices. Thus almost everywhere the Jacobian is the indicator that the first path uses the left exit and the second uses the right exit. Ties between different affine functions with different gradients lie on lines. A tie between paths through the same exit has no effect on the derivative. This applies also when the weights have atoms.

Denoting the horizontal triangle at column $k$ of row $t$ by $`\Delta_{t,k}`$, we obtain

<div align="center">

$`\displaystyle \mathcal T_t=\sum_k\int_{\Delta_{t,k}}J_{ij}\,du\,dv.`$

</div>

The boundary integrals at successive rows cancel. The contribution of the distant boundary tends to zero in expectation. At the initial row the integral of $`x\,dx`$ gives half the difference of the second moments of the centered gaps at separations $r+1$ and $r$, as asserted.

</details>

<details>
<summary>The first meeting time and the characteristic function of the increments</summary>

Let $`\mathcal X_n`$ denote the rescaled field and stationary profile, with $`m_n`$ rows per unit of rescaled time. The measure in (26.1) is of the form

<div align="center">

$`\displaystyle \mu_n(f)=\sum_t\mathbb E\!\left[ \mathcal T_t f(\mathcal X_n,t/m_n)\right].`$

</div>

In the limit the time coordinate is the first meeting time $`\sigma_{ij}`$ and the marginal law of the field has a density $`\varphi_{ij}`$ with respect to its original law. We condition on the field outside a short time interval about the meeting. Under this conditioning the probability of a meeting in a prescribed rectangle may be arbitrarily small. The comparison in Section 27 gives a common lower bound for the laws of the restricted kernels on a smaller interval, proportional to this probability. The proportionality permits summation over the possible locations of the meeting. Comparing two independent realizations, even for different pairs of starting points, gives $`\varphi_{ij}=\alpha_0`$ for the same constant along the subsequence.

Let $`X_a`$ be the increments of the limiting stationary height over consecutive intervals of lengths $`u_a`$. For their joint characteristic function $`F(u)=\mathbb E\exp(i\sum_a\lambda_a X_a)`$ the area identity now reads

<div align="center">

$`\displaystyle \partial_{u_a}F=-\alpha_0\lambda_a^2 F, \qquad F(0)=1.`$

</div>

Integrating in the lengths gives

<div align="center">

$`\displaystyle F(u)=\prod_a \exp(-\alpha_0\lambda_a^2u_a).`$

</div>

Hence the increments are independent centered Gaussians with variance parameter $`\chi_*=2\alpha_0`$.

</details>

To identify the kernel, we evolve Brownian initial profiles with drift, once with the limiting kernel and once with a rescaled directed landscape. Proposition 29.11 bounds the difference of the relevant expectations over an interval of length $t$ by $o(t)$, uniformly in the location of the interval. Summing over a partition gives equality at every fixed time. The support of Brownian motion then allows us to pass to deterministic initial profiles.

*Local factorization.* We use the two-path identity a second time in comparing products of kernels. On a rectangle of endpoints where requiring the two paths to be disjoint entails a large loss, the kernel is approximately the sum of a function of the initial column and a function of the terminal column. After exponentiation this gives a matrix of rank one to leading order.

<details>
<summary>Mixed differences and the cost of disjointness</summary>

Write $K$ for the log partition function or the last-passage time. For the four corners of a rectangle of endpoints put

<div align="center">

$`\displaystyle \begin{aligned} d&=K_{11}+K_{22}-K_{12}-K_{21},\\ g&=K_{11}+K_{22}-K_{\mathrm{disj}}, \end{aligned}`$

</div>

where $`K_{\mathrm{disj}}`$ is the log partition function or the maximal total energy of disjoint pairs joining the endpoints in order. Both $d$ and $g$ are nonnegative.

For the polymer the determinant identity gives $1-e^{-d}=e^{-g}$. In particular $`d\le2e^{-g}`$ for $`g\ge\log 2`$. In DLPP, if $`g>0`$, any two maximizers for the ordered endpoints meet. Exchanging tails gives the reverse inequality for the mixed difference and hence $d=0$.

Since mixed differences are additive over rectangles and nonnegative, the value at the four outer corners bounds that of every subrectangle. Thus if $`g\ge cS`$ at the outer corners and $`(i_0,j_0)`$ is a fixed corner, we have

<div align="center">

$`\displaystyle \begin{aligned} K(i,j)={}&K(i,j_0)+K(i_0,j)\\ &-K(i_0,j_0)+\varepsilon_{ij}. \end{aligned}`$

</div>

Here $`\varepsilon_{ij}=0`$ in DLPP and $`|\varepsilon_{ij}|\le2e^{-cS}`$ for the polymer when $`cS\ge\log 2`$.

</details>

### Comparison of products

By Proposition 2.1 we have

```math
\frac{S(2h)}{S(h)}\longrightarrow 2^{1/3}.
```

The same relation holds for $`S(h)=h^{1/3}\log h`$. To prove convergence of the normalized scales we need an estimate which is summable along successive doublings.

Let $`G(x,y)=\mathcal L(x,0;y,1)`$ be the Airy sheet. We compare the centered lattice kernel at time $h$ with

```math
m_h+\lambda_h(y-x)+s_h G(x/w_h,y/w_h).
```

We choose the centering $`m_h`$, slope $`\lambda_h`$, height $`s_h`$ and width $`w_h`$ by equating four expectations (Definition 32.2). After division of the heights by $S(h)$ we apply two smooth functions $`\phi_1,\phi_2`$ at the column nearest zero and $`\phi_1`$ at each of the columns nearest $`\pm W(h)`$. Their derivatives are nonnegative and supported in disjoint ordered intervals. We shall see why a correction to the slope enters even after subtraction of the tangent plane to the shape.

*Cancellation in an ordered product.* A related example in Kwak's [work on random matrices](https://arxiv.org/pdf/2610.35808v1#page=44) concerns the integrated potentials of Jacobi matrices. There the first variation of the diagonal entry at index $j+1$ has the form $`C_{j+1}-C_j`$, with $`C_0=0`$. The variation of the sum of the first $K$ entries is therefore $`C_K`$. Estimating the absolute value of each variation before summing loses this cancellation.

<details>
<summary>Variations of Jacobi coefficients and ordered matrix products</summary>

Let $`q_0,\ldots,q_K`$ be orthonormal polynomials for a normalized moment functional $`\Lambda`$ whose Gram matrix through degree $K$ is positive definite. With $`q_{-1}=0`$, write for $`0\le j<K`$

<div align="center">

$`\displaystyle xq_j=b_{j+1}q_{j+1}+a_{j+1}q_j+b_jq_{j-1}.`$

</div>

Consider the variation $`\Lambda+\epsilon\nu`$ with $`\nu(1)=0`$. A dot denotes differentiation at $`\epsilon=0`$. Differentiating the orthonormality relations gives

<div align="center">

$`\displaystyle \dot q_j=-\sum_{i<j}\nu(q_iq_j)q_i -\tfrac12\nu(q_j^2)q_j.`$

</div>

Put $`C_j=b_j\nu(q_{j-1}q_j)`$ for $`j\ge1`$. Substitution in the recurrence gives

<div align="center">

$`\displaystyle \begin{aligned} \dot a_{j+1} &=\nu(xq_j^2)+2\Lambda(xq_j\dot q_j)\\ &=C_{j+1}-C_j,\\ \sum_{j=1}^K\dot a_j&=C_K. \end{aligned}`$

</div>

Similarly, for $`v_j=\nu(q_j^2)`$, comparison of leading coefficients gives $`2\dot b_j=b_j(v_j-v_{j-1})`$. Hence

<div align="center">

$`\displaystyle \begin{aligned} 2\sum_{j=1}^K\dot b_j &=b_Kv_K-b_1v_0\\ &\quad+\sum_{j=1}^{K-1}(b_j-b_{j+1})v_j. \end{aligned}`$

</div>

Thus each interior term contains a difference of consecutive coefficients. See [Kwak, Lemma 8.2.1](https://arxiv.org/pdf/2610.35808v1#page=858).

The order of the factors enters in a related way in the [comparison for circular ensembles](https://arxiv.org/pdf/2610.35808v1#page=671). Write $`C_j=e^{\zeta_j}B_j`$ and $`P_{k,j}=B_k\cdots B_{j-1}`$, with $`P_{k,k}=I`$. Then

<div align="center">

$`\displaystyle \begin{aligned} &(C_k\cdots C_m)(B_k\cdots B_m)^{-1}\\ &\qquad=\prod_{j=k}^m P_{k,j}e^{\zeta_j}P_{k,j}^{-1}. \end{aligned}`$

</div>

The conjugating matrix $`P_{k,j}`$ is known before $`\zeta_j`$ is revealed. Under the localization used there, the centered linear terms have conditional $L^2$ norm $O(j^{-3/2})$ and the corresponding means before centering are $O(j^{-2})$. For bounded predictable conjugations, summing the conditional variances gives an $L^2$ bound of order $k^{-1}$. Summing the individual norms gives only the bound $O(k^{-1/2})$.

In the present problem the matrices may be rectangular. We obtain the required conditioning by fixing the products on either side of an interval. This uses no inverses.

</details>

Divide a time interval of length $h$ into $M$ equal intervals. Let $`\mathsf B_i`$ denote the matrix obtained by exponentiating the centered lattice kernel on interval $i$. For fixed boundary vectors we have

```math
a^{\mathsf T}\mathsf B_1\cdots\mathsf B_M b=\mu_i^{\mathsf T}\mathsf B_i\nu_i,
```

where $`\mu_i^{\mathsf T}=a^{\mathsf T}\mathsf B_1\cdots\mathsf B_{i-1}`$ and $`\nu_i=\mathsf B_{i+1}\cdots\mathsf B_M b`$. Conditional on all the other factors, the boundary vectors $`\mu_i,\nu_i`$ are fixed and $`\mathsf B_i`$ has its original distribution.

For the reference kernel we use the construction of the directed landscape from Brownian last-passage percolation. The comparison uses the conditional law of Brownian bridges in Lemma 30.3, a finite version of the Brownian Gibbs property.

Write $`P_i`$ for the law of $`\mathsf B_i`$, $`R_i`$ for the corresponding law obtained from the directed landscape and $`\Delta_i=P_i-R_i`$. In the expansion of the product measure, group the terms according to the first and last indices at which a $`\Delta`$ occurs. For three intervals the terms with first index 1 and last index 3 have sum

```math
\begin{aligned}
&\Delta_1\otimes R_2\otimes\Delta_3\\
&\quad+\Delta_1\otimes\Delta_2\otimes\Delta_3\\
&=\Delta_1\otimes P_2\otimes\Delta_3.
\end{aligned}
```

The two terms on the left are of different orders in $`\Delta`$. Their sum restores the lattice law on the middle interval. In general, if the first and last indices are $`i<j`$, summation over the choices at each $`i<k<j`$ gives $`R_k+\Delta_k=P_k`$. All indices outside $`[i,j]`$ have the reference law. We use the independent lattice weights between $i$ and $j$ to couple two boundary profiles.

<details>
<summary>The two distributions on a time interval of length h/M</summary>

Take $M$ to be a large power of two and put $t=h/M$. Write $`\mathcal K_t`$ for the compensated lattice kernel in moving coordinates and set $`c=M^{2/3}/w_h`$. For each interval we take independent copies of the corresponding fields and put

<div align="center">

$`\displaystyle \begin{aligned} \log\mathsf B(x,y)&=\mathcal K_t(x,y)-m_h/M\\ &\quad-\lambda_h(y-x),\\ \log\mathsf G(x,y)&=s_h M^{-1/3}G(cx,cy). \end{aligned}`$

</div>

The affine terms add under composition. Both products use counting measure on the same intermediate row lattices. The expansion is an identity for signed measures and requires no bound on the total variation distance between $`P_i`$ and $`R_i`$.

</details>

### Separated and adjacent intervals

For a fixed test function let $`V_{i,j}`$ be the change in its expectation when we replace the reference laws by the lattice laws on intervals $`i,\ldots,j`$, leaving all other laws unchanged. Put $`V_{i,j}=0`$ for $`i>j`$. The sum of the terms with first and last indices $`i<j`$ is then

```math
\begin{aligned}
D_{ij}={}&V_{i,j}-V_{i+1,j}\\
         &-V_{i,j-1}+V_{i+1,j-1}.
\end{aligned}
```

*Separated intervals.* Suppose $`j\ge i+2`$. In each of the four products the factor at $i+1$ has its lattice law. The two choices of the law at $j$ give two right boundary profiles. We couple their evolutions through interval $i+1$ before sampling the factor at $i$.

![The four signed terms vary the laws at i and j. All use the lattice law at i plus one, where the two choices arriving from the right are coupled.](blocks.svg)

*Figure 2.* The four terms in $`D_{ij}`$. The law at $i+1$ is the same in all four terms.

The local factorization obtained from the two-path estimate allows us to couple the profiles simultaneously at many starting columns. Since the factor at $i$ is independent of the coupling, we can still estimate the change of law at $i$ on the event that the coupling fails. This gives (35.14).

<details>
<summary>The estimate for separated intervals</summary>

Fix $M$ and a compact spatial window. Write $E=1/N$ for the error to be estimated at duration $h$. On interval $i+1$ we use disjoint strips to obtain, outside an exceptional event, a representation of the form

<div align="center">

$`\displaystyle \mathsf B(x,y)\simeq\sum_\ell A_\ell(x)e^{Y_\ell}B_\ell(y).`$

</div>

The error in the logarithm is $`o(s_h N^{-3})`$. Conditional on the exterior, the profiles $`A_\ell,B_\ell`$ are fixed. We complete the strips independently, so that the finitely many random variables $`Y_\ell`$ are conditionally independent before we restrict to the event on which the approximation holds.

For the two right boundary measures $`\nu^+,\nu^-`$, the corresponding shifts of $`Y_\ell`$ are

<div align="center">

$`\displaystyle c_\ell^\pm=\log\int B_\ell(y)\,d\nu^\pm(y).`$

</div>

By the convergence in Proposition 2.1 the differences of the shifts are small in units of $`s_h`$. After adding a small independent noise we couple the shifted variables. On the event of agreement, the normalized logarithms differ by $O(N^{-3})$ uniformly over the retained starting columns. Averaging the indicator of a half-line over thresholds in an interval of length $N^{-3/2}$ gives an error $O(N^{-3/2})=o(E)$.

On the complementary event the conditional change in expectation at $i$ is $`O_M(E)`$ for each of the two profiles. This bound is multiplied by the probability of failure of the coupling. Letting $`N\to\infty`$ at fixed $M$ and then removing the auxiliary tolerances and spatial restrictions gives $`D_{ij}=o_M(E)`$.

</details>

*Adjacent intervals.* For $j=i+1$ there is no intervening factor. Near a maximum of the sum of the two exterior profiles we compare them with independent Brownian bridges of equal variance parameter. The sum and difference of the bridges are independent. The restriction on the maximum involves the sum, so we take a Fourier transform in the increment of the difference.

The expansion in Section 36.2 has four terms through the required order, proportional to $1,z,u+u'$ and $z^2$. Here $z$ is the Fourier variable and $u,u'$ correspond to the lengths on the two sides. Reversing space and time interchanges the lengths and preserves the increment of the difference. The linear term in $z$ may therefore be nonzero. This accounts for the slope correction $`\lambda_h`$. For the polymer on the diagonal, reflection gives $`\lambda_h=0`$.

<details>
<summary>The signed measure on two intervals and the four coefficients</summary>

By summation of the mixed differences we have $`V_{1,M}=\sum_i V_{i,i}+\sum_{i<j}D_{ij}`$. Assign half of each diagonal term to each neighboring pair, retaining a half term at either end. For two consecutive intervals the resulting signed measure is

<div align="center">

$`\displaystyle \begin{aligned} \Delta_{\mathrm{pair}} ={}&\mathrm{Law}(\mathsf B_1\mathsf B_2)\\ &-\tfrac12\mathrm{Law}(\mathsf B_1\mathsf G_2)\\ &-\tfrac12\mathrm{Law}(\mathsf G_1\mathsf B_2), \end{aligned}`$

</div>

where $`\mathsf B`$ and $`\mathsf G`$ are the lattice and reference factors, respectively. All three products sum over the same intermediate row.

Let $U,V$ be the two reference bridges of variance parameter $1/2$. Then the centered parts of $S=U+V$ and $D=U-V$ are independent standard bridges. For the sum, measured from the level of the maximum, the heat kernel on the positive half-line with killing at zero is

<div align="center">

$`\displaystyle G_\ell^+(x,y)=g_\ell(x-y)-g_\ell(x+y),`$

</div>

where $`g_\ell`$ is the centered Gaussian density of variance $`\ell`$. To sum over repeated visits to a strip near zero we use the resolvent. With generating variable $`\zeta=e^{-a^2/2}`$ the free kernel contributes the term

<div align="center">

$`\displaystyle \frac{e^{-a|x-y|}-e^{-a(x+y)}}{a}.`$

</div>

The odd part in $a$ of this expression is

<div align="center">

$`\displaystyle -2a\,h(a^2;x)h(a^2;y),`$

</div>

where $`h(a^2;x)=\sinh(ax)/a`$. Factoring out this rank-one term leaves a function analytic in $u=a^2$, $u'=(a')^2$ and $z$. Assigning degrees $2,2,1$ to $u,u',z$, respectively, the expansion (36.12) for a signed insertion $J$ is

<div align="center">

$`\displaystyle \begin{aligned} \mathcal B_J &=(1,z,u+u',z^2)\cdot\mathcal P(J)\\ &\quad+O_H(\Delta_J r^3),\\ r^2&=|u|+|u'|+|z|^2 . \end{aligned}`$

</div>

Here $`\Delta_J=\max_k\lVert J_k\rVert_\infty`$, $H$ is a cutoff and $`\mathcal P`$ is linear. When $`\mathcal P(J)=0`$, the normalized bridge estimate for comparable side lengths of order $d$ is $`O_H(\Delta_J d^{-3})`$ under the endpoint and increment restrictions of Section 36.

For example, take the unmarked weights $`A_k=0`$ for $`k\ge2`$ and put $`J_2=\mathrm{sgn}(D(2)-D(0))`$, $`J_k=0`$ otherwise. By symmetry the three even coefficients vanish. The linear coefficient is positive and for a choice of endpoints the normalized expression is at least $c d^{-2}$. Thus cancellation of the even coefficients alone would not suffice. Sections 37 and 38 estimate the errors in passing from the independent bridges to the exterior profiles, including the contribution from changes of the maximizing starting point.

</details>

### Convergence of the scaling constants

The four coefficients in the bridge calculation depend on the signed change on two adjacent intervals. The same four coefficients occur for each of the functions used to choose $`m_h,\lambda_h,s_h,w_h`$. They occur also for the indicator functions used to compare the distributions.

To eliminate them we make four changes in the reference landscape on the two intervals. We add a constant to the heights, multiply the heights by a constant, change the duration and translate the final position. By Lemma 36.2 the matrix of first differences of the four smooth expectations under these changes has a uniformly bounded inverse. This allows us to estimate the difference of distribution functions from the four equalities in Definition 32.2.

<details>
<summary>Elimination of the four coefficients</summary>

Suppose along a sequence of starting times $`H_*`$ that the comparison first fails at duration $h$. Put $`E=(h/H_*)^{-\delta}=1/N`$. After passing to a subsequence, a fifth test detects a difference of at least $`b_*E/2`$ for some $`b_*>0`$. This test averages a distribution function over a one-sided interval of length $N^{-3/2}$ with endpoint zero.

Write $`\mathbf C(J)`$ for the vector of the four smooth responses to an insertion $J$, and $`\mathcal T(J)`$ for its response to the fifth test. For $`H=M^{\kappa_1}`$ with $`\kappa_1>0`$ small, the bridge comparison gives

<div align="center">

$`\displaystyle \begin{aligned} \mathcal P(J)=0\ \Longrightarrow\quad &\lVert\mathbf C(J)\rVert+|\mathcal T(J)|\\ &\quad\le C H^C M^{-2\theta/3}\Delta_J . \end{aligned}`$

</div>

The map $`\mathcal P`$ is the same in all five applications because the unmarked weights $`A_k`$ are the same. Denote the insertion for the adjacent difference after normalization by $`J_*`$ and those for the four changes of the reference landscape by $`J_1,\ldots,J_4`$. For $`E'=C_\delta M^\delta E`$ we have

<div align="center">

$`\displaystyle \begin{aligned} V_{1,M}/E'&=\mathcal T(J_*)\\ &\quad+O_H(M^{-1/3})+o_M(1) \end{aligned}`$

</div>

for the fifth test, and the analogous statements for the four smooth functions. Here $`o_M(1)`$ tends to zero as $`N\to\infty`$ with $M$ fixed. For the smooth functions, matching expectations gives $`V_{1,M}=o_M(E)`$.

To see the inverse bound, put $S=S(h)$, $W=W(h)$ and $`r=W/w_h`$. Let $`J_1^{\rm fit},\ldots,J_4^{\rm fit}`$ denote the columns of the Jacobian of the four reference expectations with respect to $(a,d,c,e)$, where

<div align="center">

$`\displaystyle \begin{aligned} a&=m_h/S,\qquad &d&=s_h/S,\\ c&=\lambda_h W/S, &e&=d r^2. \end{aligned}`$

</div>

The two functions at the central column distinguish the shift and the scale. Once these have been determined, the two other columns distinguish the linear and quadratic terms in the displacement. The leading columns for the four changes of the landscape, after factoring out $d$, are

<div align="center">

$`\displaystyle \begin{aligned} &J_1^{\rm fit},\quad 2(J_2^{\rm fit}+r^2J_4^{\rm fit}),\\ &2(J_2^{\rm fit}/3-r^2J_4^{\rm fit}),\quad -2rJ_3^{\rm fit}. \end{aligned}`$

</div>

The absolute determinant of the change of columns, including the factor $d$, is $32d^4r^3/3$. Both $d$ and $r$ are bounded above and away from zero. The error in passing to the matrix $`C_{\rm fit}`$ with columns $`\mathbf C(J_r)`$ preserves the uniform inverse bound for sufficiently large $M$.

It follows that the vectors $`\mathcal P(J_r)`$ span $`\mathbb R^4`$. Indeed, if a linear combination with coefficient vector of norm one were zero, the bridge estimate would give an arbitrarily small norm for the same combination of the columns of $`C_{\rm fit}`$. This contradicts the inverse bound. Choose $`b^*`$ so that

<div align="center">

$`\displaystyle \begin{gathered} J^\circ=J_*-\sum_{r=1}^4 b_r^*J_r,\\ \mathcal P(J^\circ)=0. \end{gathered}`$

</div>

We have $`C_{\rm fit}b^*=\mathbf C(J_*)-\mathbf C(J^\circ)`$. The four equalities of expectations bound the first term and the bridge estimate bounds the second. Applying the inverse bound and absorbing the term proportional to $`\lVert b^*\rVert`$ gives a bound on $`b^*`$. Since the four values $`\mathcal T(J_r)`$ are bounded, we may use the same bridge estimate in

<div align="center">

$`\displaystyle \begin{aligned} \mathcal T(J_*)&=\mathcal T(J^\circ)\\ &\quad+\sum_{r=1}^4 b_r^*\mathcal T(J_r). \end{aligned}`$

</div>

Combining the resulting estimate with the lower bound for the fifth test gives, for some $`\theta>0`$,

<div align="center">

$`\displaystyle \begin{aligned} \frac{b_*}{2} &\le \liminf_{N\to\infty}\frac{|V_{1,M}|}{E}\\ &\le \limsup_{N\to\infty}\frac{|V_{1,M}|}{E} \le C C_\delta M^{\delta-\theta/4}. \end{aligned}`$

</div>

For $`0<\delta<\theta/8`$ we can choose $M$ so large that the right hand side is less than $`b_*/2`$. Taking the limit in $N$ for this fixed $M$ gives the contradiction.

</details>

Take $`H_*`$ to be a sufficiently large power of two. For $`h=2^jH_*`$, $`j\ge1`$, the comparison gives (32.10) with some $`\delta>0`$,

```math
\begin{aligned}
&\left|\log\frac{s_h}{2^{1/3}s_{h/2}}\right|
+\left|\log\frac{w_h}{2^{2/3}w_{h/2}}\right|\\
&\hspace{3em}\le C\,2^{-j\delta}.
\end{aligned}
```

Hence the logarithms of $`s_h/h^{1/3}`$ and $`w_h/h^{2/3}`$ converge along powers of two. Equation (32.7) extends the limits of the normalized scales to all integer times. Denote these limits by $`s_\infty,w_\infty`$, respectively.

Write $`\chi`$ for the limiting stationary variance per column and $`\Gamma`$ for the quadratic coefficient of $q$ at the origin. We obtain

```math
\begin{gathered}
\chi=\frac{2s_\infty^2}{w_\infty},
\qquad \Gamma=\frac{w_\infty^2}{4s_\infty},\\
s_\infty=(\chi^2\Gamma)^{1/3}.
\end{gathered}
```

<details>
<summary>Identification of the variance and the quadratic coefficient</summary>

In the units $S(h),W(h)$ of Proposition 2.1, let $`\chi_*`$ be the variance parameter of the stationary profile in a subsequential limit. The limiting kernel has the law of

<div align="center">

$`\displaystyle \chi_*^{2/3}\mathcal L\left( \frac{x}{2\chi_*^{1/3}},s; \frac{y}{2\chi_*^{1/3}},t \right).`$

</div>

By Proposition 2.2, along this subsequence,

<div align="center">

$`\displaystyle \begin{aligned} \frac{s_\infty h^{1/3}}{S(h)}&\to\chi_*^{2/3},\\ \frac{w_\infty h^{2/3}}{W(h)}&\to2\chi_*^{1/3}. \end{aligned}`$

</div>

Divide the square of the first ratio by the second. Since $W(h)=S(h)^2$, the quotient is $`s_\infty^2/w_\infty`$ for every $h$. It follows that $`\chi_*=2s_\infty^2/w_\infty`$ for every subsequential limit. Uniform integrability of the squared normalized stationary differences gives $`\chi=\chi_*`$.

By the choice of $a(h)$ and the first limit above,

<div align="center">

$`\displaystyle \frac{Q(a(h))}{a(h)^2} =\frac{S(h)^3}{h} \longrightarrow\frac{s_\infty^3}{\chi_*^2}.`$

</div>

Monotonicity extends this limit to real $`h\to\infty`$. Every sufficiently small $`a>0`$ occurs by setting $h=1/(aQ(a))$. Proposition 2.1 gives $`q(\pm a)/Q(a)\to1`$, whence $`\Gamma=s_\infty^3/\chi_*^2`$.

</details>

In the notation of the [work on log-concave distribution functions](#related-work), with one lattice step per unit of time in DLPP, $`\lambda=-f''(v)=1/(2\Gamma)`$ and $`D=\chi`$. The agreement of the normalizations follows from

```math
\frac{D^2}{2\lambda}=s_\infty^3,
\qquad \frac{2D}{\lambda^2}=w_\infty^3.
```

The arguments for Propositions 2.1 and 2.2 conclude in Sections 29 and 39, respectively. Rescaling the limiting kernel by the two constants gives the standard directed landscape. Section 40 deduces the main convergence theorems. In particular the one-point distribution at unit time and zero displacement is the GUE Tracy–Widom distribution.

## Correspondence

We welcome comments and corrections. Please also let us know of independent proofs, verifications or expositions so that we can acknowledge and cite them directly.

- [Hyung-Gil Kwak](mailto:hyunggilkwak581@gmail.com)
- [Yuxuan Zong](mailto:yxzong25@stu.pku.edu.cn), School of Mathematical Sciences, Peking University, Beijing, China

## Citation

Please cite the manuscript by title and date. The bibliographic note credits Hyung-Gil Kwak and Yuxuan Zong for directing the investigation and formulating the questions put to the models.

```bibtex
@misc{strong-kpz-polymer-dlpp-20261219,
  key          = {Strong KPZ universality},
  title        = {Strong {KPZ} universality for directed polymers and last-passage percolation},
  year         = {2026},
  howpublished = {\url{https://github.com/hyunggilkwak581-ship-it/Strong-KPZ-Universality}},
  note         = {Only AI models have checked the proofs. Research direction and
                  prompts by H.-G. Kwak and Y. Zong. Version of 19 December 2026}
}
```
