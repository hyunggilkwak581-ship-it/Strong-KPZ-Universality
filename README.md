# Strong KPZ universality for directed polymers and last-passage percolation

[Revised paper · 224 pages](Polymer_DLPP.pdf) · [LaTeX](Polymer_DLPP.tex) · [First version · 488 pages](Polymer_DLPP-2026-12-14.pdf) · [Proof strategy](#proof-strategy) · [How the proof changed](#how-the-proof-changed)

> **Proposed proof.** Hyung-Gil Kwak and Yuxuan Zong formulated the questions and directed the investigation. AI models developed substantial parts of the argument, wrote much of the text and carried out the proof checks. Independent human verification remains incomplete. See [Contributions and use of AI, p. 7](Polymer_DLPP.pdf#page=7).

How much does the mean free energy between two fixed points tell us about the joint fluctuations as both endpoints vary?

Let $Z_n^\circ$ be the free energy of a directed polymer from $(0,0)$ to $(n,n)$. Consider the difference

```math
 J(n)=\mathbb E Z_{2n}^{\circ}-2\mathbb E Z_n^{\circ}.
```

The linear term in the mean cancels. To see what remains, require a path from $(0,0)$ to $(2n,2n)$ to visit $(n,n)$. The partition function then factors into the partition functions in the two smaller squares. Hence

```math
 J(n)=\mathbb E\!\left[-\log
 \mathbb P_\beta^\xi\{(n,n)\in\pi\}\right],
```

where the probability is conditional on the weights. In last-passage percolation the analogous difference is the expected loss from imposing the same constraint on the maximizing path.

<details>
<summary>A calculation on an eight-by-eight square</summary>

Take $n=4$. Give $(6,2)$ weight $a$ and every other site weight zero. A path crosses the line $i+j=8$ at just one site. Precisely $\binom{8}{j}^2$ paths cross at $(j,8-j)$.

![Two paths across the square visit different sites on the middle row. The bars give the contributions to the partition function, with 4900 at the midpoint and 6272 at the weighted site.](midpoint.svg)

For $e^{\beta a}=8$, the paths through $(6,2)$ contribute $8\binom{8}{6}^2=6272$ and those through the midpoint contribute $\binom{8}{4}^2=4900$. The total is $\binom{16}{8}+7\binom{8}{6}^2=18358$. In this environment the loss is $\log(18358/4900)$ for the polymer and $a$ for last-passage percolation.

</details>

## Main results

Give each site of the square lattice an independent copy of a nonconstant real random variable $\xi$. For an up-right path $\pi$, let $E(\pi)$ be the sum of the weights along $\pi$, omitting its last vertex. Thus the midpoint in the calculation above belongs to the second square. We use the same weights for all pairs of endpoints.

* For the **directed polymer** the free energy is $\log\sum_\pi\exp(\beta E(\pi))$. We fix $\beta\gt0$ and work on the diagonal.
* For **directed last-passage percolation** (DLPP) the passage time is $\max_\pi E(\pi)$. We take any interior direction $(v,1-v)$ in which the limiting passage time per step satisfies $f(v)\lt\mathrm{ess}\sup\xi$.

**Convergence of the field.** Suppose $\mathbb E|\xi|^p\lt\infty$ for every $0\lt p\lt6$. By [Theorem 1.1, p. 11](Polymer_DLPP.pdf#page=11), after [centering](Polymer_DLPP.pdf#page=10) and measuring time, space and height in units of $n$, $w_\infty n^{2/3}$ and $s_\infty n^{1/3}$, the field converges in law to the directed landscape $\mathcal L$ of Dauvergne, Ortmann and Virág. The topology is that of locally uniform convergence in the two endpoints $(x,s),(y,t)$ with $s\lt t$. The weights may have atoms. For the polymer even the mean partition function may be infinite.

**A criterion on the diagonal.** Write $Z_n^\circ$ for either value from $(0,0)$ to $(n,n)$ and define $J(n)$ as above. Suppose only that $\mathbb P(|\xi|\gt u)\le C u^{-\rho}$ for $u\ge1$ and some $5\lt\rho\le6$. In DLPP retain the condition on $f(1/2)$. In either model [Theorem 33.1, pp. 203–204](Polymer_DLPP.pdf#page=203) gives convergence of the field if and only if there are constants $c\gt0$ and $\alpha\gt1/(\rho-2)$ such that

```math
 J(n)\ge c n^\alpha
 \quad\text{for all large dyadic }n .
```

One may replace $J(n)$ by $\mathbb E|Z_n^\circ-\mathbb E Z_n^\circ|$. Either condition implies that both quantities are asymptotic to positive multiples of $n^{1/3}$. In DLPP the tail bound alone suffices for Lebesgue almost every direction satisfying the condition on $f$, by [Corollary 1.3](Polymer_DLPP.pdf#page=13).

<details>
<summary>Initial profiles, stationary heights and paths</summary>

For the initial data of [Theorem 1.5](Polymer_DLPP.pdf#page=14) the limiting height at $(y,t)$ is

```math
 \sup_x\{h(x)+\mathcal L(x,s;y,t)\}.
```

For deterministic $s$ and $h$ independent of the future landscape, this is the KPZ fixed point. A single landscape gives the joint evolution from different initial profiles. [Theorem 31.1](Polymer_DLPP.pdf#page=192) gives joint convergence of the stationary height and the kernel. At a fixed time the limiting spatial profile, pinned at zero, has the law of $\sqrt{2}B$ for standard two-sided Brownian motion $B$.

For fixed deterministic endpoints at distinct times, a maximizing path converges in distribution to the unique landscape geodesic. In the polymer model the conditional law of the path given the weights converges in distribution to a point mass at that geodesic. See [Corollary 31.2](Polymer_DLPP.pdf#page=193).

</details>

## Proof strategy

[Section 2, pp. 15–17](Polymer_DLPP.pdf#page=15) gives the outline. There are two questions about the normalization. Why should stationary heights fluctuate on the scale of Brownian motion? Once the limit has been identified in units depending on time, why can we replace these units by constant multiples of $n^{1/3}$ and $n^{2/3}$?

### Two paths in the same environment

Consider two paths of length two. At each step the column stays fixed or increases by one. The paths start in columns $0,1$ and end in columns $1,2$, respectively. Give every path weight one and choose the paths independently.

![Four equiprobable pairs of paths. The intermediate columns are (0,1), (0,2), (1,1) and (1,2). Only the third pair meets.](paths.svg)

With rows indexed by starting columns and columns by ending columns, the matrix of partition functions is

```math
 Z=\begin{pmatrix}2&1\\1&2\end{pmatrix},
 \qquad
 \frac{\det Z}{Z_{11}Z_{22}}=\frac34 .
```

The quotient is the probability that the paths do not meet. Indeed, exchanging the two tails at the first meeting preserves the product of the weights. Every pair with the endpoints in reverse order meets. Thus the second term in the determinant cancels precisely the intersecting pairs in the first. The argument applies to general site weights since we condition on the environment. See [(7.1)](Polymer_DLPP.pdf#page=38).

For two starting columns, vary the terminal heights one column at a time, first from the left and then from the right. In the plane of the two starting heights the resulting curves enclose a signed area. In the polymer model the probability above is a factor in the [Jacobian](Polymer_DLPP.pdf#page=57). For DLPP the maps are piecewise affine. Summing the areas over the rows gives [a formula for the difference of two stationary variances](Polymer_DLPP.pdf#page=59).

### From the variance to Brownian motion

Write $X_j=H_0(j)-H_0(0)-mj$ for the centered stationary height increment, $V(j)=\mathbb E X_j^2$ and $d_N=V(N+1)-V(N)$. For $j\ge1$, [Corollary 12.2](Polymer_DLPP.pdf#page=63) and [Theorem 23.2](Polymer_DLPP.pdf#page=122) give, for some $p\gt2$,

```math
 c\sqrt j\le\mathbb E|X_j|\le\lVert X_j\rVert_p\le C\sqrt j .
```
 The upper bound uses the [number of visits to adjacent columns](Polymer_DLPP.pdf#page=109) and the [estimate on large weights](Polymer_DLPP.pdf#page=98). In particular $V(j)$ is of order $j$.

The next step is to determine the joint law of the increments. Let $B_\chi$ be a two-sided Brownian motion starting at zero with variance $\chi$ per unit length. Denote by $\mu_N,\nu_N$ the respective laws of $X$ and $B_\chi$ on the integers in $[-N,N]$. For a fixed law of the weights, direction and temperature, [Theorem 28.1, p. 145](Polymer_DLPP.pdf#page=145) gives $\chi,c,C\gt0$ such that, for all large $N$,

```math
 \begin{aligned}
 N^{-1/2}W_1(\mu_N,\nu_N)&\le C N^{-c},\\
 |d_N-\chi|&\le C N^{-c}.
 \end{aligned}
```

Here $W_1$ is the Wasserstein distance of order one for the supremum norm. In particular the same $\chi$ occurs along every subsequence.

<details>
<summary>The conditional comparison in Section 28</summary>

For two starts $j$ columns apart, keep the row index in the area formula. Shifting the terminal profile by one column and subtracting the slope gives the [measure in (26.1)](Polymer_DLPP.pdf#page=142), of total mass $d_j/2$. Adding one to every terminal height instead gives, after normalization, a [probability measure](Polymer_DLPP.pdf#page=146) whose marginal on the weights is their original law. At each scale reveal the weights outside a box containing the marked site, as in [Lemma 28.4](Polymer_DLPP.pdf#page=156).

Write $g$ for the increase in the difference of the two entrance profiles across a fixed interval and $\pi(e)$ for the conditional probability of the event in [(28.32)](Polymer_DLPP.pdf#page=165). [Proposition 28.6, p. 166](Polymer_DLPP.pdf#page=166) bounds the mass of the refinements passing its tests by $C(g+R^{-D_1})\pi(e)$. For $g\ge R^{-B_0}$ take $D_1\ge B_0$. [Proposition 28.10, p. 173](Polymer_DLPP.pdf#page=173) gives a common test for the two measures. Their accepted masses $u_0,v_0$ satisfy

```math
 \begin{aligned}
 u_0&\ge c g\pi(e),\\
 |v_0-q_{\ast}u_0|&\le C R^{-D_2}(u_0+v_0).
 \end{aligned}
```

Thus the upper and lower bounds contain the same factor $g\pi(e)$, however small $\pi(e)$ may be. At a given level $q_{\ast}$ is the same in two independent experiments. At the [first level at which both succeed](Polymer_DLPP.pdf#page=157), the common ratio cancels when we compare the two products of masses. [Section 28.22](Polymer_DLPP.pdf#page=175) first compares $X$ on $[-N,N]$ with Brownian motion of variance rate $d_N$. For $N\le N'\le 2N$, both approximations estimate $\mathbb E|X_N|$. Since $\mathbb E|B_d(N)|=\sqrt{2dN/\pi}$, they give $|\sqrt{d_N}-\sqrt{d_{N'}}|\le C N^{-c}$. Summing over successive doublings yields a single limit $\chi$.

</details>

### Determining the two constants

Let $Q$ be the [even part of the centered point-to-line free energy](Polymer_DLPP.pdf#page=9). At time $T$ choose $a\gt0$ so that $TaQ(a)=1$. The [height and width in (2.1)](Polymer_DLPP.pdf#page=16) are

```math
 S(T)=1/a,\qquad W(T)=S(T)^2.
```

[Section 24](Polymer_DLPP.pdf#page=123) gives compactness and [Section 25](Polymer_DLPP.pdf#page=132) treats coalescence of optimal paths. To identify a limiting kernel, evolve Brownian initial profiles with drift and replace one short interval at a time by the corresponding landscape evolution. On an interval of length $t$, [Proposition 29.10](Polymer_DLPP.pdf#page=185) gives an error of $o(t)$ for the [test functions in (29.16)](Polymer_DLPP.pdf#page=185). Summing over a partition gives the identification in [Theorem 29.1](Polymer_DLPP.pdf#page=178).

The relation $S(2T)/S(T)\to 2^{1/3}$ still allows a logarithmic factor. To exclude it, [Section 30, pp. 189–191](Polymer_DLPP.pdf#page=189) considers the second derivative of the mean height with respect to the drift of independent Brownian data. Writing this derivative as a covariance $C_T(\chi)$ gives

```math
 \begin{aligned}
 C_T(\chi)/S(T)^3&\longrightarrow 2,\\
 |C_{2T}(\chi)-2C_T(\chi)|&\le C S(T)^3 T^{-c}.
 \end{aligned}
```

<details>
<summary>Why the covariance is nearly additive</summary>

Localize the evolution to paths within $rW(T)$ of their characteristic and put $k=\lceil10rW(T)\rceil$. In the figure time runs downwards. The profile $B$ evolves to $Y$ over the first interval. Write $g(Y)$ for the gain at zero over the second interval.

![The two intervals have duration T. The gain at zero uses the central region. The changes at minus k and k use the two outer regions and independent Brownian increments.](increments.svg)

Let $U=B(k)-B(-k)$ and $V=Y(k)-Y(-k)$. Then $\Delta=V-U$ is the difference of the gains at $k$ and $-k$, so $\mathbb E\Delta=0$. Split $U=U_c+U_o$ at the two dashed lines. The pair $(g(Y),U_c)$ is independent of $(\Delta,U_o)$. Expanding $V^2-U^2$ gives [the cancellation](Polymer_DLPP.pdf#page=190)

```math
 \mathrm{Cov}\big(g(Y),V^2-U^2\big)=0 .
```

We may therefore use the increment on the intermediate row in the covariance for the second interval. [Equation (30.3)](Polymer_DLPP.pdf#page=190) estimates the cost of replacing that profile, pinned at zero, by Brownian motion.

</details>

It follows that the changes of $\log(C_T(\chi)/(2T))$ are summable on doubling. [Proposition 30.1](Polymer_DLPP.pdf#page=189) gives $S(T)^3/T\to\Gamma\gt0$ and a bound of order $T^{-c}$ on $|C_T(\chi)/(2T)-\Gamma|$. The [height and space constants](Polymer_DLPP.pdf#page=191) are therefore

```math
 s_\infty=(\chi^2\Gamma)^{1/3},
 \qquad w_\infty=2s_\infty^2/\chi .
```

## How the proof changed

The [first version of 14 December 2026](Polymer_DLPP-2026-12-14.pdf) has 45 sections and 488 pages. The [revision](Polymer_DLPP.pdf) has 36 sections and 224 pages. The main difference is when the variance per unit length is determined.

**First version.** We first passed to a subsequential limit of the [area measure with its row index](Polymer_DLPP-2026-12-14.pdf#page=235). Its time coordinate records when two optimal paths first meet. For entrance profiles separated by a fixed $g_0\gt0$, [Proposition 27.6, p. 260](Polymer_DLPP-2026-12-14.pdf#page=260) gave a common lower bound for the conditional law near that meeting. The [constancy of the area density](Polymer_DLPP-2026-12-14.pdf#page=278) then gave [Brownian increments](Polymer_DLPP-2026-12-14.pdf#page=281) in the limit. At this point their variance per unit length could still depend on the subsequence.

In [Sections 30–39](Polymer_DLPP-2026-12-14.pdf#page=302) we compared products of kernels. We determined an additive constant, a tilt and two scales by [matching four expectations](Polymer_DLPP-2026-12-14.pdf#page=321) with those of a rescaled Airy sheet. The calculation for adjacent intervals involved [four cancellation conditions for Brownian bridges](Polymer_DLPP-2026-12-14.pdf#page=386). The [convergence of the two scales](Polymer_DLPP-2026-12-14.pdf#page=438) then fixed the variance through $\chi=2s_\infty^2/w_\infty$.

<details>
<summary>The four products in the first version</summary>

For a fixed test function let $V_{i,j}$ be the change of its expectation when the reference laws on intervals $i,\ldots,j$ are replaced by the lattice laws. The difference

```math
 \begin{aligned}
 D_{ij}={}&V_{i,j}-V_{i+1,j}\\
          &-V_{i,j-1}+V_{i+1,j-1}
 \end{aligned}
```

varies the laws at the two ends. When $j\ge i+2$, all four products use the lattice law at $i+1$. This allows the profiles arriving from the right to be coupled before sampling the factor at $i$. See [Figure 9, p. 375](Polymer_DLPP-2026-12-14.pdf#page=375).

![Four products with alternating signs. The two end factors vary, whereas every intervening factor has the same lattice law in all four products.](blocks.svg)

</details>

**Revision.** [Section 28](Polymer_DLPP.pdf#page=145) makes the comparison on the lattice, allowing the separation to decrease to $R^{-B_0}$. The error estimate fixes $\chi$ before [Section 29](Polymer_DLPP.pdf#page=177) identifies the limiting kernel. The single covariance estimate [(30.5)](Polymer_DLPP.pdf#page=190) now suffices to determine the remaining constant. This replaces the comparison of products in the original Sections 30–39. The results on paths, regularity and changes of the weight distribution in the original Sections 40–45 are now in [Sections 31–36](Polymer_DLPP.pdf#page=191).

## The weight distribution

**Tails.** [Theorem 1.6](Polymer_DLPP.pdf#page=15) reduces field convergence to a family of [scalar tests at one time](Polymer_DLPP.pdf#page=15) and the lower tail condition $u^5\mathbb P(\xi\lt-u)\to0$. Field convergence forces $u^5\mathbb P(|\xi|\gt u)\to0$. Whether this last condition alone suffices under the directional assumptions remains open here. [Example 36.4, p. 218](Polymer_DLPP.pdf#page=218) gives laws for which convergence holds with a finite fifth absolute moment and no higher absolute moment.

For $0\lt \tau\lt 1/3$, [Theorem 32.1](Polymer_DLPP.pdf#page=196) gives the corresponding criterion in the local Hölder topology of order $\tau$. Together with the same scalar tests one needs $u^{p_\tau}\mathbb P(|\xi|\gt u)\to0$, where $p_\tau=5/(1-3\tau)$.

**Varying the law.** On the diagonal fix a common tail bound $C u^{-r}$ with $r\gt5$. Within this class [Theorem 34.1](Polymer_DLPP.pdf#page=206) gives local Hölder continuity of the height and space constants in the Wasserstein distance of order one. For a sequence of laws tending to a law for which convergence holds, one may use the limiting height and space constants, keeping the centering for each individual law. The uniform estimates for the Brownian approximation and the drift covariance are in [Proposition 34.4, p. 211](Polymer_DLPP.pdf#page=211).

## Source and citation

The [LaTeX source](Polymer_DLPP.tex) contains the figures and bibliography. To compile it with TeX Live, run `pdflatex -halt-on-error Polymer_DLPP.tex` three times. Page references above refer to the distributed PDFs.

<details>
<summary>BibTeX</summary>

```bibtex
@misc{strong-kpz-polymer-dlpp,
  key   = {Strong KPZ universality},
  title = {Strong {KPZ} universality for directed polymers and last-passage percolation},
  year  = {2026},
  url   = {https://github.com/hyunggilkwak581-ship-it/Strong-KPZ-Universality},
  note  = {Proposed proof. Research direction and prompts by H.-G. Kwak and
           Y. Zong. Independent human verification remains incomplete.}
}
```

</details>

## Correspondence

[Hyung-Gil Kwak](mailto:hyunggilkwak581@gmail.com) · [Yuxuan Zong](mailto:yxzong25@stu.pku.edu.cn) (School of Mathematical Sciences, Peking University)

We welcome corrections. Please specify the version, the statement or equation number and the step in question.
