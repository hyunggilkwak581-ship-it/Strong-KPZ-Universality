# Strong KPZ universality for directed polymers and last-passage percolation

[Read the paper](Polymer_DLPP.pdf) · [LaTeX source](Polymer_DLPP.tex) · [Proof outline](Polymer_DLPP.pdf#page=15) · [BibTeX](Strong-KPZ.bib)

> **Proposed proof.** Only AI models have checked the proofs. Independent human verification remains incomplete. Hyung-Gil Kwak and Yuxuan Zong formulated the questions and directed the investigation. AI models developed substantial parts of the argument and drafted much of the text. See [Contributions and use of AI](Polymer_DLPP.pdf#page=7).

The question is whether the random values associated with **all pairs of space-time endpoints** converge together. The proposed limit is the directed landscape. After centering, time, space and height have scales $n$, $n^{2/3}$ and $n^{1/3}$, respectively. The same landscape drives evolutions from different initial height profiles.

## Models and hypotheses

Give each site of the square lattice an independent copy of a nonconstant real random variable $\xi$. For an up-right path $\pi$, let $E(\pi)$ be the sum of the site weights up to but excluding the last vertex.

| Model | Value between two endpoints | Directions in [Theorem 1.1](Polymer_DLPP.pdf#page=11) |
| --- | --- | --- |
| Directed polymer | $\log\sum_{\pi}\exp(\beta E(\pi))$ | The diagonal, at each fixed inverse temperature $\beta\gt 0$ |
| Directed last-passage percolation (DLPP) | $\max_\pi E(\pi)$ | Interior directions $(v,1-v)$ with $f(v)\lt \operatorname{ess}\sup\xi$ |

Here $f(v)$ is the limiting passage time per step. The theorem assumes $\mathbb E|\xi|^p\lt \infty$ for every $0\lt p\lt 6$. It allows atoms and does not require an exponential moment. The convergence is in law, locally uniformly in both endpoints with strictly increasing times. [Theorem 1.5](Polymer_DLPP.pdf#page=14) gives the coupled KPZ fixed points.

The weaker hypothesis $\mathbb P(|\xi|\gt u)=O(u^{-\rho})$ for some $5\lt \rho\le 6$ gives the DLPP conclusion for Lebesgue almost every such direction by [Corollary 1.3](Polymer_DLPP.pdf#page=13). At a prescribed direction the argument needs an additional condition.

## What can a single endpoint tell us?

Write $Z_n^\circ$ for the value from $(0,0)$ to $(n,n)$ in either model. Forcing the path through the midpoint of the doubled square gives mean $2\mathbb E Z_n^\circ$. Dropping this constraint cancels the linear centering in the difference of the means.

Under the weaker tail hypothesis above, with the same restriction on the DLPP direction, [Theorem 33.1](Polymer_DLPP.pdf#page=220) gives the following criterion on the diagonal. Convergence of the field is equivalent to the existence of $c\gt 0$ and $\alpha\gt 1/(\rho-2)$ such that, for all sufficiently large dyadic $n$,

```math
\mathbb E Z_{2n}^\circ-2\mathbb E Z_n^\circ
   \ge c n^\alpha .
```

For the full field a necessary tail condition is $u^5\mathbb P(|\xi|\gt u)\to0$ by [Proposition 3.4](Polymer_DLPP.pdf#page=20). Whether this alone suffices under the directional assumptions is open here. [Section 36](Polymer_DLPP.pdf#page=236) constructs examples with a finite fifth absolute moment and no higher absolute moment.

## Two paths in a fixed environment

Take two steps with all path weights equal to one. The initial columns are $0,1$ and the final columns are $1,2$. Choose one bridge for each corresponding pair of endpoints.

![The four pairs of intermediate columns are (0,1), (0,2), (1,1) and (1,2). Only (1,1) gives a meeting.](paths.svg)

There are four equally likely pairs. Three are disjoint. With rows and columns indexed in increasing order, the matrix of partition functions is

```math
Z=\begin{pmatrix}2&1\\1&2\end{pmatrix}.
```

Thus the probability of disjoint paths is

```math
\mathbb P(\text{no meeting}\mid \xi)
=\frac{\det Z}{Z_{11} Z_{22}}
=\frac34 .
```

The determinant identity continues to hold for arbitrary positive path weights obtained from the sites. Exchange the two tails at the first meeting. This preserves the product of the weights, and every pair with reversed endpoints meets. Thus the determinant removes exactly the intersecting pairs. The conditional probability in [equation (7.1)](Polymer_DLPP.pdf#page=41) appears in a Jacobian in [equation (11.7)](Polymer_DLPP.pdf#page=63). The argument uses normalized probabilities even when the mean partition function is infinite.

## Reading the proof

| Sections | Question | Where to start |
| --- | --- | --- |
| 1–6 | Which finite tests determine the field and its action on initial profiles? | [Field criterion](Polymer_DLPP.pdf#page=15) |
| 7–12 | How do intersections control stationary height differences? | [Area identities](Polymer_DLPP.pdf#page=61) |
| 13–23 | How are the intrinsic scales obtained and large weights controlled? | [Scales](Polymer_DLPP.pdf#page=72) · [Visit estimates](Polymer_DLPP.pdf#page=121) |
| 24–27 | Why are there subsequential limits, and when do optimal paths meet? | [Compactness](Polymer_DLPP.pdf#page=143) · [Coalescence](Polymer_DLPP.pdf#page=145) |
| 28 | How is a stationary spatial profile compared with Brownian motion at a power rate? | [Theorem 28.1](Polymer_DLPP.pdf#page=158) · [Figure 7](Polymer_DLPP.pdf#page=186) · [Conditional estimate](Polymer_DLPP.pdf#page=188) |
| 29–30 | What identifies the landscape and fixes the scale across subsequences? | [Limiting kernel](Polymer_DLPP.pdf#page=193) · [Drift comparison](Polymer_DLPP.pdf#page=205) |
| 31–33 | How do paths converge, and what gives Hölder convergence? | [Joint convergence](Polymer_DLPP.pdf#page=207) · [Sharp tail condition](Polymer_DLPP.pdf#page=212) |
| 34–36 | What remains uniform when the distribution varies? | [Stability](Polymer_DLPP.pdf#page=223) · [Generic laws](Polymer_DLPP.pdf#page=235) · [Common tail bound](Polymer_DLPP.pdf#page=236) |

For a close reading of Section 28, compare [Proposition 28.7](Polymer_DLPP.pdf#page=180) with [Proposition 28.11](Polymer_DLPP.pdf#page=188). The upper and lower estimates carry the same factor $g\pi(e)$. In particular, the exterior event may have very small conditional probability. [Proposition 34.5](Polymer_DLPP.pdf#page=227) addresses the estimates needed as the law varies.

## Build and check

The manuscript is self-contained in `Polymer_DLPP.tex`, including its TikZ figures and bibliography. A full TeX Live installation with pdfLaTeX and a POSIX shell with Make suffice. Run

```sh
make check
```

This runs three passes in a temporary directory, compares the auxiliary files and contents from the last two passes, and checks the log for warnings, missing glyphs and overfull boxes. It replaces the local PDF only on success. These checks concern the document build. They cannot verify the mathematical arguments.

To build without Make, run `pdflatex -halt-on-error Polymer_DLPP.tex` three times. The [BibTeX entry](Strong-KPZ.bib) is for citing the manuscript.

## Correspondence

[Hyung-Gil Kwak](mailto:hyunggilkwak581@gmail.com) · [Yuxuan Zong](mailto:yxzong25@stu.pku.edu.cn) (School of Mathematical Sciences, Peking University)

When reporting a possible gap, please include the statement or equation number, the step in question and the assumptions used there.
