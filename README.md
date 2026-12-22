# Strong KPZ universality for directed polymers and last-passage percolation

[Revised manuscript (224 pages)](Polymer_DLPP.pdf) · [TeX source](Polymer_DLPP.tex) · [First version (488 pages)](Polymer_DLPP-2026-12-14.pdf)

[Main results](#main-results) · [Proof strategy](#proof-strategy) · [How the proof changed](#how-the-proof-changed) · [The weight distribution](#the-weight-distribution)

The manuscript proposes a proof of convergence to the directed landscape. Independent human verification is incomplete.

Hyung-Gil Kwak and Yuxuan Zong formulated the questions and directed the investigation. AI models developed substantial parts of the argument, wrote much of the text and carried out the proof checks. See [Contributions and use of AI, p. 7](Polymer_DLPP.pdf#page=7).

Let $\pi$ be an up-right path in the square lattice. Give the sites independent copies of a nonconstant real random variable $\xi$ and write $E(\pi)$ for the sum of the weights on $\pi$, excluding its last vertex. For lattice points $a\le b$ in the coordinatewise order, set

```math
\begin{aligned}
 F(a,b)&=\log\sum_{\pi:a\to b}e^{\beta E(\pi)},\\
 L(a,b)&=\max_{\pi:a\to b}E(\pi).
\end{aligned}
```

These are the free energy of the directed polymer at fixed inverse temperature $\beta\gt0$ and the last-passage time, respectively. We use the same weights for all $a,b$.

Consider the cost of requiring a path from $(0,0)$ to $(2n,2n)$ to pass through $(n,n)$. Write $Z_n^\circ$ for either $F$ or $L$ from $(0,0)$ to $(n,n)$. With the above convention on endpoints the constrained value is the sum of two independent copies of $Z_n^\circ$. The mean cost is

```math
 J(n)=\mathbb E Z_{2n}^{\circ}-2\mathbb E Z_n^{\circ}.
```

For the polymer, let $P_n^\xi$ be the probability of visiting $(n,n)$ under the polymer measure from $(0,0)$ to $(2n,2n)$, conditional on the weights. The partition function of the constrained paths is $P_n^\xi$ times the unrestricted partition function. Hence $J(n)=-\mathbb E\log P_n^\xi$.

<details>
<summary>Example with one nonzero weight</summary>

Set $n=4$ and give $(6,2)$ weight $a\gt0$ and all other sites weight zero. Each path crosses the line $i+j=8$ once. The number crossing at $(j,8-j)$ is $\binom{8}{j}^2$, since each half of the path may be chosen independently.

![Two paths from the origin to (8,8). The bars give the contributions to the partition function along the line i+j=8.](midpoint.svg)

For $e^{\beta a}=8$ the contribution at $(6,2)$ is $8\binom{8}{6}^2=6272$. At $(4,4)$ it is $\binom{8}{4}^2=4900$. The sum of all nine contributions is $\binom{16}{8}+7\binom{8}{6}^2=18358$. In this environment the cost is $\log(18358/4900)$ for the polymer and $a$ for last-passage percolation.

</details>

## Main results

Suppose that $\mathbb P(|\xi|\gt u)\le C u^{-\rho}$ for $u\ge1$, where $5\lt\rho\le6$. For last-passage percolation assume also that the limiting passage time per step on the diagonal is strictly less than $\mathrm{ess}\sup\xi$.

For either model on the diagonal, [Theorem 33.1](Polymer_DLPP.pdf#page=203) gives the following necessary and sufficient condition for convergence of the field to the directed landscape. For some $c\gt0$ and $1/(\rho-2)\lt\alpha\lt1/3$ we have

```math
 J(2^k)\ge c\,2^{k\alpha}
 \quad\text{for all large } k.
```

One may replace $J(n)$ by $\mathbb E|Z_n^\circ-\mathbb E Z_n^\circ|$. Neither test requires knowledge of the limiting free energy per step.

The necessity of the bound follows from the [asymptotics of the mean](Polymer_DLPP.pdf#page=204). Under field convergence we have $\mathbb E Z_n^\circ=An-bn^{1/3}+o(n^{1/3})$ with $b\gt0$. The term $An$ cancels, leaving $J(n)\sim(2-2^{1/3})b n^{1/3}$. Most of the proof concerns the converse.

If $\mathbb E|\xi|^p\lt\infty$ for every $0\lt p\lt6$, [Theorem 1.1](Polymer_DLPP.pdf#page=11) gives convergence without any further hypothesis on the fluctuations. The polymer result is on the diagonal. In directed last-passage percolation (DLPP) one may take any direction $(v,1-v)$ with $0\lt v\lt1$ in which the limiting passage time per step is strictly less than $\mathrm{ess}\sup\xi$. Under the weaker tail bound above, [Corollary 1.3](Polymer_DLPP.pdf#page=13) gives the DLPP conclusion for Lebesgue almost every such $v$.

### The limiting field

Call $i+j$ the row of $(i,j)$ and $i$ its column. Write $f(v)$ for the limiting free energy or passage time per row in direction $(v,1-v)$. Set $m=-f'(v)$ in DLPP and take $v=1/2$, $m=0$ in the polymer. Put $p=f(v)+mv$. For a path of $r$ steps with displacement $j$ in the column coordinate, [the centering](Polymer_DLPP.pdf#page=10) amounts to subtracting $pr-mj$.

Measure time in units of $dn$ rows, where $d=2$ for the polymer and $d=1$ for DLPP. On row $r$ measure the column relative to $vr$ in units of $w_\infty n^{2/3}$. Divide the centered free energy or passage time by $s_\infty n^{1/3}$.

The resulting field converges in law, locally uniformly in $(x,s;y,t)$ with $s\lt t$, to the [directed landscape of Dauvergne, Ortmann and Virág](https://arxiv.org/pdf/1812.00309v7#page=5). Its value $\mathcal L(x,0;y,1)$ has the GUE Tracy–Widom distribution translated by $-(y-x)^2$. The joint law matters even for initial data supported on two points. If the initial heights at $x_1,x_2$ are $a_1,a_2$, the height at $y$ at time $t$ is

```math
 \max_{i=1,2}\{a_i+\mathcal L(x_i,0;y,t)\}.
```

For general initial data $h$ as in [Theorem 1.5](Polymer_DLPP.pdf#page=14), the maximum becomes $\sup_x\lbrace h(x)+\mathcal L(x,0;y,t)\rbrace$. For $h$ independent of the future landscape this is the [KPZ fixed point of Matetski, Quastel and Remenik](https://arxiv.org/pdf/1701.00018v3#page=28). Using one landscape for all $h$ gives a [coupling of the fixed points](https://arxiv.org/pdf/2104.08210v1#page=101) from different initial data.

By [Theorem 31.1](Polymer_DLPP.pdf#page=192) the stationary height converges jointly with the field. At a fixed time its limit, after subtraction of the value at the origin, has the law of $\sqrt{2}B$ for a standard two-sided Brownian motion $B$. For deterministic endpoints with $s\lt t$, [Corollary 31.2](Polymer_DLPP.pdf#page=193) gives convergence in law of the maximizing path in DLPP to the almost surely unique landscape geodesic. For the polymer the conditional law of the path given the weights converges in distribution to a point mass at this geodesic.

## Proof strategy

The proof first estimates the size of the fluctuations without assuming either KPZ exponent. The estimates use a stationary height function $H$. Given the heights on row $r+1$, the height at column $i$ on row $r$ is obtained by adding the weight at $(i,r-i)$ to

```math
 \max(a,b)\quad\text{or}\quad\log(e^a+e^b),
```

where $a,b$ are the two successor heights. The weight added is $\xi$ in DLPP and $\beta\xi$ for the polymer. Stationarity here means that the law of the height differences together with the environment is invariant under lattice translations. See [(1.8)](Polymer_DLPP.pdf#page=10) and [Section 2](Polymer_DLPP.pdf#page=15).

### The width of the set of endpoints

The mean slope of the stationary height is $m$. Write $X_j=H_0(j)-H_0(0)-mj$. Comparison with a symmetric random walk in [Corollary 12.2](Polymer_DLPP.pdf#page=63) gives $\mathbb E|X_j|\ge c\sqrt j$ for $j\ge1$.

Consider two possible endpoints $j$ columns apart. On the terminal row take a stationary height function independent of the preceding rows. Subtract the mean slope and the value at a fixed column. If $U,V$ are the two resulting heights then $\mathbb E U=\mathbb E V=0$ and $V-U$ has the law of $X_j$. Hence

```math
 \mathbb E\max(U,V)=\tfrac12\mathbb E|X_j|.
```

Suppose the two point-to-point means after centering are at least $-s$. Choose the endpoint with the larger terminal height. By independence this choice gives expected height at least $-s+\tfrac12\mathbb E|X_j|$. Allowing all endpoints can only increase it, also for the polymer. The resulting expectation is zero by stationarity and centering. Consequently $c\sqrt j\le 2s$, as in [(12.9)](Polymer_DLPP.pdf#page=64).

Write $K_h(i)$ for the free energy or passage time from column zero to column $i$ after $dh$ rows, with the centering above. Let $B_h$ be the expectation of its negative part, minimized over deterministic endpoints in DLPP and evaluated at the diagonal endpoint in the polymer. Put $S_T=1+\max_{1\le h\le T}B_h$.

Set $s=\max(S_T,T^{1/4})$. Consider those columns $i$ for which $\mathbb P(K_T(i)\ge-K_0s)\ge\pi_\ast$, with fixed $K_0$ large and $\pi_\ast\gt0$ small. The [width in (13.4)](Polymer_DLPP.pdf#page=65) is $W_T=1+i_{\max}-i_{\min}$. At both extreme columns the [expected negative part](Polymer_DLPP.pdf#page=66) is at most $Cs$. Hence $W_T\le Cs^2$. Since $S_T\ge cT^{1/4}$ by [(13.20)](Polymer_DLPP.pdf#page=70), we obtain $W_T\le C S_T^2$.

On the diagonal take $dh=2n$. By reflection and [concavity](Polymer_DLPP.pdf#page=39) the midpoint maximizes the mean. Put $L_h=-\mathbb E K_h(n)$. Then $0\le L_h\le B_h$ and [subtraction](Polymer_DLPP.pdf#page=204) gives $J(n)=2L_h-L_{2h}\le2B_h$. Choosing the largest dyadic $h\le T$ gives $S_T\ge c T^\alpha$ under the lower bound on $J$. In a rectangle of duration $T$ and width $W_T$ the expected number of weights larger than $S_T$ in absolute value is at most

```math
 \begin{aligned}
 C T W_T S_T^{-\rho}
 &\le C T S_T^{2-\rho}\\
 &\le C T^{1-\alpha(\rho-2)}.
 \end{aligned}
```

This is where the strict inequality $\alpha\gt1/(\rho-2)$ enters.

<details>
<summary>The argument under the moment assumption alone</summary>

The preliminary inequality $T\le C W_T S_T^2$ in [(14.11)](Polymer_DLPP.pdf#page=73) gives only $S_T\ge c T^{1/4}$. At this exponent the last estimate fails to decay even for $\rho=6$. [Theorem 18.1](Polymer_DLPP.pdf#page=90) strengthens the preliminary inequality to $T^{1+\delta}\le C W_T S_T^2$ for some $\delta\gt0$. The proof compares paths before and after inserting independent intervals of rows and estimates the variance by projection on the individual weights.

Consequently $S_T\ge c T^{(1+\delta)/4}$. If all moments of order less than six are finite, we can now choose $\rho\lt6$ so close to six that $(1+\delta)(\rho-2)\gt4$. [Theorem 19.1](Polymer_DLPP.pdf#page=98) gives the resulting estimate on large weights.

</details>

### Two paths and the variance of a height difference

Fix the environment. Number two starting points from left to right on one row and two endpoints in the same order on a later row. Let $Z_{ij}$ be the partition function from start $i$ to endpoint $j$. Assume $Z_{11}Z_{22}\gt0$. Sample a polymer path from start 1 to endpoint 1 and, independently, one from start 2 to endpoint 2. The probability that they do not meet is

```math
 \frac{\det Z}{Z_{11}Z_{22}}
 =1-\frac{Z_{12}Z_{21}}{Z_{11}Z_{22}}.
```

Indeed, exchange the two tails at the first common vertex. This preserves the product of the weights and reverses the order of the endpoints. Every pair with reversed endpoints meets, so this operation is a bijection. See [(7.1)](Polymer_DLPP.pdf#page=38).

![Four equally likely pairs of paths. The intermediate columns are (0,1), (0,2), (1,1) and (1,2). Only the third pair meets.](paths.svg)

In the figure each step either preserves the column or increases it by one. With all path weights equal to one, $Z_{11}=Z_{22}=2$ and $Z_{12}=Z_{21}=1$. Three of the four pairs are disjoint.

The determinant reappears when we vary two terminal heights $y_1,y_2$. With just these two endpoints available, the starting heights are $H_i=\log(Z_{i1}e^{y_1}+Z_{i2}e^{y_2})$. Each derivative $\partial H_i/\partial y_j$ is the probability of ending at $j$. Thus the Jacobian is the product of the two diagonal probabilities times the probability of disjointness above. For instance, at $y_1=y_2=0$ in the figure, the Jacobian is $(2/3)^2(3/4)=1/3$.

In [(11.7)](Polymer_DLPP.pdf#page=57) the two variables are the values assigned to the two ways of entering one vertex. Integrating the Jacobian gives the area between two curves of starting heights. In DLPP the maps are piecewise affine and the Jacobian is zero or one almost everywhere. For starts $j$ columns apart put

```math
 \begin{aligned}
 V(j)&=\mathbb E X_j^2,\\
 d_j&=V(j+1)-V(j).
 \end{aligned}
```

Shift the terminal profile one column and subtract $m$, changing one entry at a time. The areas on successive rows telescope. At the starting row, changing the right entry first replaces a difference over $j$ columns by one over $j+1$ columns. This gives $d_j/2$ for the sum of the expected areas by [(11.14)](Polymer_DLPP.pdf#page=59), since the random part of the slope vanishes (see [Corollary 16.6](Polymer_DLPP.pdf#page=82) for the polymer). The [estimate on visits to adjacent columns](Polymer_DLPP.pdf#page=110) controls the contribution of large weights to the corresponding moment calculation. [Theorem 23.2](Polymer_DLPP.pdf#page=122) gives $\lVert X_j\rVert_{p_0}\le C\sqrt j$ for some $p_0\gt2$ and $c\le d_j\le C$.

### From the variance to Brownian motion

Bounds on $d_j$ alone give little information about the joint law. In [(26.1)](Polymer_DLPP.pdf#page=142) one retains the row contributing to the area. One can then condition on the environment outside a neighborhood of the corresponding site.

There is a second way of assigning an area to the same site. Add one to the terminal heights, again one column at a time. The total area now equals $1/2$ for almost every environment. Twice this area therefore gives a [conditional probability on sites](Polymer_DLPP.pdf#page=146). In the polymer case it is [comparable to the probability of a first meeting](Polymer_DLPP.pdf#page=147) of two independent paths sampled from the stationary polymer measure.

Consider two independent copies of the environment, with starts at distance $j$ in the first copy and $N$ in the second. [Section 28](Polymer_DLPP.pdf#page=145) compares the product of the horizontal area in the first copy and the unit change in the second with the product obtained by interchanging the two changes. Integrate out the second copy. Its horizontal area has mean $d_N/2$ and its normalized unit change has mass one. Thus, when testing bounded Lipschitz functions of the rescaled heights in the first copy, the horizontal area can be replaced by $d_N/2$ times the original law, with an error small on average over $j$.

<details>
<summary>The common factor in the two estimates of Section 28</summary>

Condition on the weights outside a box containing the site. The two starting points give two functions $f_1,f_2$ of the column at which a path enters the box. By path order $f_2-f_1$ is nondecreasing. Denote its increase over a fixed interval by $g$. Write $\pi(e)$ for the conditional probability of the [exterior event in (28.32)](Polymer_DLPP.pdf#page=165), which in particular bounds the values of paths avoiding the central region.

With $R$ the scale parameter of Section 28, [Proposition 28.6](Polymer_DLPP.pdf#page=166) bounds the mass for the unit change on the specified event by $C(g+R^{-D_1})\pi(e)$. For $g\ge R^{-B_0}$ and $D_1\ge B_0$ this is at most $2Cg\pi(e)$. A lower bound proportional to $g$ times a smaller probability would be of little use, since $\pi(e)$ can be arbitrarily small.

The proof of [Proposition 28.10](Polymer_DLPP.pdf#page=173) uses [coalescence of paths](Polymer_DLPP.pdf#page=140) and the possibility of [prescribing values in disjoint strips](Polymer_DLPP.pdf#page=144) to restrict the paths to two routes. Vary the difference of their values. In DLPP the two starts prefer different routes when this difference lies between two thresholds. For the polymer the corresponding factor is the probability of the same event after adding the same logistic random variable to both thresholds, by [(28.52)](Polymer_DLPP.pdf#page=174).

Divide a bounded interval into cells of length $\zeta$. [Lemma 28.8](Polymer_DLPP.pdf#page=171) gives mass at least $c\zeta$ in each cell on the event in question. Retain exactly $c\zeta$ by independent randomization. An interval of length $q$ then has retained mass $cq+O(\zeta)$, since only its two end cells can be cut. Here the distance between the thresholds is $q\ge g$. Keeping a fraction $g/q$ gives the same factor $cg$ for the two changes, up to the [error in (28.53)](Polymer_DLPP.pdf#page=175). This argument allows atoms in the distribution of the weights.

Write $u,v$ for the retained masses for the unit and horizontal changes. Integrating over the same exterior event gives

$u\ge c g\pi(e)$ and $|v-q_\ast u|\le C R^{-D_2}(u+v)$.

The number $q_\ast$ is common to two independent copies at the same scale. At the [first scale at which both tests succeed](Polymer_DLPP.pdf#page=157), the term $q_\ast u_1u_2$ cancels in $v_1u_2-u_1v_2$. The comparison thus holds however small $\pi(e)$ may be.

</details>

Divide the heights by $\sqrt N$ and test their differences at finitely many columns by a smooth function $\varphi$. An increment at a column between two of these points shifts all subsequent heights by the same amount. Write $\partial$ for differentiation in this direction and $\partial_i$ for differentiation in an earlier height. Since a common shift of all heights leaves $\varphi$ unchanged, $\sum_i\partial_i\partial\varphi=-\partial^2\varphi$. The [area identity](Polymer_DLPP.pdf#page=59) expresses the expected change in terms of the mixed derivatives on the left, integrated against the corresponding areas with factor $-1/N$. Replacing each area as above gives the leading term

```math
 \frac{d_N}{2N}\,\mathbb E\,\partial^2\varphi .
```

This is exactly the term obtained by adding an independent centered Gaussian of variance $d_N/N$. [Section 28.22](Polymer_DLPP.pdf#page=175) sums the errors in these successive replacements and uses the moment bound to pass from finitely many columns to the whole interval.

The comparison initially gives a Brownian motion of variance $d_N$ per unit length. For $N\le N'\le2N$ the two approximations give estimates of the same number $\mathbb E|X_N|/\sqrt N$. For Brownian motion $B_a$ of variance $a$ per unit length we have $\mathbb E|B_a(N)|/\sqrt N=\sqrt{2a/\pi}$. Thus $|\sqrt{d_N}-\sqrt{d_{N'}}|\le C N^{-c}$. Summation over successive doublings gives a single limit $\chi\gt0$ for $d_N$.

In particular, if $\mu_N,\nu_N$ denote the laws of $X$ and $B_\chi$ on the integers in $[-N,N]$, [Theorem 28.1](Polymer_DLPP.pdf#page=145) gives

```math
 \begin{aligned}
 N^{-1/2}W_1(\mu_N,\nu_N)&\le C N^{-c},\\
 |d_N-\chi|&\le C N^{-c}.
 \end{aligned}
```

Here $W_1$ is the Wasserstein distance of order one for the supremum norm. Equivalently, minimize $\mathbb E\max_{|i|\le N}|X_i-B_\chi(i)|$ over all couplings.

### Identification of the limit

Give an endpoint in column $j$ an additional height $uj$. The limiting [point-to-line free energy](https://arxiv.org/pdf/1510.00859v2#page=6) per row is $P(u)=\max_w\lbrace f(w)+uw\rbrace$, where $f$ is the shape function in the model under consideration. The mean slope $m$ is chosen so that $v$ attains the maximum at $u=m$. The [centered free energy](Polymer_DLPP.pdf#page=9) per $d$ rows and its even part are

```math
 \begin{aligned}
 q(a)&=d[P(m+a)-P(m)-va],\\
 Q(a)&=\tfrac12[q(a)+q(-a)].
 \end{aligned}
```

A tilt $a$ over a width $W$ changes the height by $aW$. The stationary fluctuations over this width are of order $\sqrt W$. Equating both quantities to $S$ gives $W=S^2$ and $a=1/S$. Requiring also that $TQ(a)=S$ gives the [normalization in (2.1)](Polymer_DLPP.pdf#page=16)

```math
 \begin{gathered}
 TaQ(a)=1,\\
 S(T)=1/a,\qquad W(T)=S(T)^2.
 \end{gathered}
```

These units are [comparable](Polymer_DLPP.pdf#page=125) to the earlier $S_T,W_T$. In these units [Section 24](Polymer_DLPP.pdf#page=123) proves tightness. In either model a limiting kernel composes by taking a supremum over the intermediate point. Indeed the error made in replacing a logarithm of a sum of $k$ exponentials by the largest exponent is at most $\log k$. At a single intermediate row $k=O(T)$, so this error divided by $S(T)$ tends to zero.

The composition law leaves the time scale undetermined. In space units for which the stationary increments have variance two per unit length, [Proposition 29.3](Polymer_DLPP.pdf#page=179) shows that Brownian motion with drift $b$ retains its law after evolution and subtraction of the height at zero. The expected height at zero grows as $\kappa t b^2/4$. Over an interval of length $t$ the Brownian part of the initial data on $[-Ct,Ct]$ is of order $\sqrt t$. The location of the maximum lies in this interval with probability tending to one as $C$ increases, uniformly for large $t$. After division by $t$ the limit is therefore the same as for linear data. Comparing the two expressions for this limit, [Lemma 29.4](Polymer_DLPP.pdf#page=181) obtains $\kappa=\chi^2$ and $q(ra)/Q(a)\to r^2$ as $a\downarrow0$.

For the comparison with the landscape, start with two independent Brownian motions, each with $|x|$ subtracted. Evolve the first for time $t$ with the limiting kernel and the second for time $T-t$ with an independent rescaled landscape. Add a third, independent Brownian motion to the first resulting profile and subtract it from the second. Take the supremum of each and add the two suprema. For the [smooth functions of this sum in (29.16)](Polymer_DLPP.pdf#page=185), [Proposition 29.10](Polymer_DLPP.pdf#page=185) shows that changing $t$ to $t+h$ changes the expectation by $o(h)$, uniformly in $t$. The estimate holds also after multiplication by a bounded function of the two initial profiles. Summing over $T/h$ intervals gives equality of the expectations at $0$ and $T$.

By the [support of Brownian motion](Polymer_DLPP.pdf#page=187) one can pass to deterministic data on finite sets. Together with composition and independence on disjoint time intervals these tests determine the joint law by [Lemma 3.6](Polymer_DLPP.pdf#page=22). Thus [Theorem 29.1](Polymer_DLPP.pdf#page=178) identifies the limit in the units $S(T),W(T)$ as

```math
 \chi^{2/3}\mathcal L\left(
 \frac{x}{2\chi^{1/3}},s\,;\,
 \frac{y}{2\chi^{1/3}},t\right).
```

### Determining the two constants

The relation $S(2T)/S(T)\to 2^{1/3}$ would also hold for $S(T)=T^{1/3}\log T$. To prove that $S(T)/T^{1/3}$ has a finite, strictly positive limit, [Section 30](Polymer_DLPP.pdf#page=189) uses the rate in the Brownian approximation.

Start with an independent Brownian motion $B_\chi$ and add the linear function $x\mapsto zx$. Let $C_T$ be the second derivative at $z=0$ of the expected height at the origin after time $T$. Write $Y_T$ for this height at zero drift. If $[-L,L]$ contains all possible input columns and $U=B_\chi(L)-B_\chi(-L)$, the law with drift $z$ has density $\exp(zU/\chi-Lz^2/\chi)$ with respect to the law without drift. Differentiation gives

```math
 C_T=\chi^{-2}\operatorname{Cov}(Y_T,U^2).
```

The limit just identified gives $C_T/S(T)^3\to2$. For two successive intervals of length $T$, the estimate needed is

```math
 |C_{2T}-2C_T|\le C S(T)^3 T^{-c}.
```

<details>
<summary>The cancellation in the covariance</summary>

Restrict the paths to distance at most $rW(T)$ from their characteristic, with $r$ a large multiple of $\log(2+T)$. We may then take the Brownian increment over $[-k,k]$ with $k=\lceil10rW(T)\rceil$. Use height units $S(T)$ in the figure. Time runs downwards.

![Two intervals of length T. The gain in the middle uses the shaded central region. The gains at minus k and k use disjoint outer regions.](increments.svg)

Write $B$ for the initial profile, $Y$ for the intermediate one and $g(Y)$ for the gain at zero during the second interval. Put $U=B(k)-B(-k)$ and $V=Y(k)-Y(-k)$. Then $\Delta=V-U$ is the difference of two gains with the same law, so $\mathbb E\Delta=0$.

Split $U=U_c+U_o$ at the dashed lines. The pair $(g(Y),U_c)$ is independent of $(\Delta,U_o)$ since the gains are unchanged by adding a constant and the regions use disjoint weights and Brownian increments. Expanding $V^2-U^2=2U_c\Delta+2U_o\Delta+\Delta^2$ gives

$\operatorname{Cov}(g(Y),V^2-U^2)=0.$

Thus the covariance for the second gain can be computed with the increment of the intermediate profile. By [stationarity and the Brownian approximation](Polymer_DLPP.pdf#page=190) this profile, pinned at zero, can be coupled to Brownian motion independently of the second interval. Including the cost of restricting the paths gives [(30.5)](Polymer_DLPP.pdf#page=190).

</details>

It follows that $\log(C_T/(2T))$ changes by $O(T^{-c})$ on doubling. The sum over powers of two is finite. Since $S(uT)/S(T)\to u^{1/3}$ uniformly for $1\le u\le2$, [Proposition 30.1](Polymer_DLPP.pdf#page=189) gives $S(T)^3/T\to\Gamma\in(0,\infty)$ through all integers. The identity $S(T)^3/T=Q(a)/a^2$ identifies $\Gamma$ with the coefficient of the quadratic term in $q$. Returning to the original units gives

```math
 s_\infty=(\chi^2\Gamma)^{1/3},
 \qquad w_\infty=2s_\infty^2/\chi .
```

In DLPP with [exponential weights of mean one](Polymer_DLPP.pdf#page=64) on the diagonal, $\chi=8$ and $\Gamma=1/8$. Hence $s_\infty=2$ and $w_\infty=1$. The endpoint $(n,n)$ lies on row $2n$, so heights there are measured in units of $2^{4/3}n^{1/3}$.

## How the proof changed

In the [first version of 14 December 2026](Polymer_DLPP-2026-12-14.pdf) the comparison of areas was made after taking a subsequential limit. The [limiting measure](Polymer_DLPP-2026-12-14.pdf#page=235) records the time at which two paths in the stationary model first meet. For entrance profiles satisfying $g\ge g_0$ with $g_0\gt0$ fixed, [Proposition 27.6](Polymer_DLPP-2026-12-14.pdf#page=260) gave a common lower bound on the conditional law near the meeting. This led to [constancy of the density](Polymer_DLPP-2026-12-14.pdf#page=278) of this measure and hence to [Brownian spatial increments](Polymer_DLPP-2026-12-14.pdf#page=281). The variance per unit length could still depend on the subsequence.

To determine this variance, [Sections 30–39](Polymer_DLPP-2026-12-14.pdf#page=302) compared products of kernels on successive time intervals. On each interval an additive constant, a tilt and two scale factors were chosen by [equating four expectations](Polymer_DLPP-2026-12-14.pdf#page=321) to those for a rescaled Airy sheet. The estimates for adjacent intervals required [four cancellation conditions for Brownian bridges](Polymer_DLPP-2026-12-14.pdf#page=386). Only after [proving convergence of both scale factors](Polymer_DLPP-2026-12-14.pdf#page=438) could one conclude that every subsequence gave $\chi=2s_\infty^2/w_\infty$.

<details>
<summary>The four products in the first version</summary>

Let $V_{i,j}$ denote the change in the expectation of a fixed function when the reference distributions on intervals $i,\ldots,j$ are replaced by the lattice distributions. To find how the effect of the replacement at $i$ depends on that at $j$, take the difference

$V_{i,j}-V_{i+1,j}-V_{i,j-1}+V_{i+1,j-1}.$

![Four products with alternating signs. Only the factors at i and j vary. The intervening factors have the lattice law in all four products.](blocks.svg)

For $j\ge i+2$ the factor at $i+1$ has the lattice distribution in all four terms. This permits a coupling of the profiles arriving from the right before sampling the factor at $i$. See [Figure 9, p. 375](Polymer_DLPP-2026-12-14.pdf#page=375).

</details>

In the [revision](Polymer_DLPP.pdf), the comparison in [Section 28](Polymer_DLPP.pdf#page=145) takes place on the lattice. The lower bound allows $g$ to decrease to $R^{-B_0}$. The resulting error estimate determines $\chi$ before the limiting kernel is identified. It is used a second time in [Section 30](Polymer_DLPP.pdf#page=189), when the intermediate profile is replaced by Brownian motion. The estimate on $C_{2T}-2C_T$ then replaces the comparison of products in the original Sections 30–39. The material on paths, regularity and changes of the weight distribution in the original Sections 40–45 is now in [Sections 31–36](Polymer_DLPP.pdf#page=191).

## The weight distribution

A fixed rectangle of positive area in the rescaled space-time coordinates contains a number of sites proportional to $n^{5/3}$. For its largest absolute weight to be $o(n^{1/3})$ in probability we need

```math
 u^5\mathbb P(|\xi|\gt u)\longrightarrow0.
```

By independence this condition is also sufficient for the [bound on the largest weight](Polymer_DLPP.pdf#page=20). [Theorem 1.6](Polymer_DLPP.pdf#page=15) shows that convergence of the field forces this condition. Whether it alone suffices for convergence under the directional assumptions remains open in the manuscript.

For a precise criterion, prescribe heights on any two finite sets of points at times zero and one. Add the prescribed heights at the two ends of each path to the rescaled field and maximize over both endpoints. Convergence in law of each such maximum to its landscape counterpart, as in [(1.27)](Polymer_DLPP.pdf#page=15), together with $u^5\mathbb P(\xi\lt-u)\to0$, is equivalent to convergence of the field. [Theorem 32.1](Polymer_DLPP.pdf#page=196) gives the corresponding criterion for convergence in the local Hölder topology with exponents $\tau$ in time and $3\tau/2$ in space. For $0\lt\tau\lt1/3$ the additional tail condition is $u^{5/(1-3\tau)}\mathbb P(|\xi|\gt u)\to0$.

On the diagonal, consider laws with a common tail bound $C u^{-r}$, $r\gt5$. In this part of the paper a time unit consists of two rows in either model. By [Theorem 34.1](Polymer_DLPP.pdf#page=206), near any law for which convergence holds the two scale factors are Hölder continuous in the Wasserstein distance of order one. The [uniform estimates](Polymer_DLPP.pdf#page=211) allow the law to vary with $n$. If the laws tend to the given law one may use its two scale factors, while retaining the centering $p$ for each individual law. An error $\varepsilon$ per row in the centering gives an error of order $\varepsilon n^{2/3}$ in the rescaled height.

[Example 36.4](Polymer_DLPP.pdf#page=218) and [Corollary 36.5](Polymer_DLPP.pdf#page=218) construct a symmetric law on a countable set for which diagonal convergence holds in DLPP and in the polymer for every fixed $\beta\gt0$. Its fifth absolute moment is finite and every higher absolute moment is infinite.

## Source and citation

The [TeX source](Polymer_DLPP.tex) includes the figures and bibliography. To compile with TeX Live, run `pdflatex -halt-on-error Polymer_DLPP.tex` three times. Page numbers in the links refer to the two PDFs above.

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

We welcome corrections. Please indicate the version and the statement or equation concerned.
