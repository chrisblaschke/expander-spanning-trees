# Uniform spanning trees of expanders and complete graphs versus nonnegative probabilistic circuits

Chris Blaschke (Ax0s) · Preprint, not peer reviewed · [Paper (PDF)](paper/expander-spanning-trees.pdf) · [All versions on Zenodo](https://doi.org/10.5281/zenodo.23934515) · [All our research](https://github.com/chrisblaschke/research)

Pick a spanning tree uniformly at random: keep just enough edges to connect every vertex without forming a cycle. How large a circuit does it take to describe the probabilities of all the possible outcomes?

On complete graphs and on bounded-degree expanders that stay connected after any one vertex is removed, the circuit size grows exponentially in the number of vertices, even at fixed total variation error below one. The circuits use nonnegative weights. They add functions of the same edges and multiply functions of disjoint sets of edges. Each input can read at most two thirds of the edges. It does not make individual probabilities hard to compute: determinants give an efficient way to find them.

## Results

Use one binary variable for each of the $M$ edges of a simple graph on $N$ vertices. Let $P$ be the uniform spanning-tree distribution. The probabilistic circuit $C$ has nonnegative weights and leaves that each read at most $2M/3$ variables. Children of a sum read the same variables (smoothness); children of a product read disjoint variables (decomposability). Size counts nodes plus wires. The normalized output is within total variation $\varepsilon<1$ of $P$. Determinism is not required.

- **Expanders (Theorem 1.1, Corollary 1.2).** Suppose the graph is 2-connected, has maximum degree at most $D$ and has edge expansion at least $h>0$: every vertex set of size at most $N/2$ has at least $h$ outgoing edges per vertex on average. Then

  $$
  \lvert C\rvert\ge (1-\varepsilon)^2 e^{cN},\qquad c=\frac{\min(h,1)^{5D+4}}{(D+1)^{4(D+1)}e^{10(D+1)}}.
  $$

  For fixed $D,h,\varepsilon$, optimal size is $2^{\Theta(M)}$. There is no girth condition. Examples include random regular graphs of fixed degree at least three with high probability, and the Lubotzky–Phillips–Sarnak graphs. A spectral bound gives $c\ge 8\cdot10^{-8}$ for 6-regular Ramanujan graphs.
- **Short cycles (Corollary 1.3, §8).** Prisms and squares of bounded-degree expanders admit better constants: $c\ge 3\cdot10^{-7}$ for the prism over a cubic graph of edge expansion at least $1/5$. On the $L\times L$ grid, the bound is $(1-\varepsilon)^2 e^{L/2^{17}}$. Section 8 also gives exponential bounds for exact spanning-tree support on expanders, including for binary monotone arithmetic circuits.
- **Complete and dense graphs (§5).** On $K_N$ for $N\ge3$, size is at least $(1-\varepsilon)^2e^{N/146}/(e^3\sqrt N)$, and optimal size is $2^{\Theta(N)}$ for fixed error. For fixed error, a second-smallest Laplacian eigenvalue of at least $\kappa N$ for fixed $\kappa>0$ suffices for $2^{\Omega(N)}$. Two cliques joined by a perfect matching show why minimum degree $N/2$ alone does not suffice for this argument.
- **Matroids (§9).** The two proofs extend to uniform bases via local bounds for all matroids and a global bound for balanced matroids. Attaching Fano planes to linked expanders gives an exponential bound for a family of binary matroids that are neither graphic nor cographic.
- **Subtraction (§10).** On the expanders of Theorem 1.1, signed circuits following one binary tree of variable splits still need $2^{\Omega(N)}$ size at fixed half-$\ell_1$ error below $1/2$, or below $1$ if the output sums to one. This covers structured circuits with blocks of at most $2M/3$ edges and, without smoothness, circuits aligned with a tree of individual edges. Normalized squares of structured amplitudes satisfy the nonnegative bound. Section 10 also gives restricted results for formulas, bounded product-depth and sums of structured circuits.

## What this paper does not claim

- This is not a lower bound on computing a marginal probability. Two determinants suffice. Without the leaf restriction, a single leaf can store the entire distribution.
- Exact lower bounds on complete graphs predate this paper (§12). The balanced-split reduction builds on [the square-grid dimer paper](https://github.com/chrisblaschke/square-grid-dimers). The distinction here is the allowance for fixed error, even without determinism.
- The constants can be very small. The paper does not prove a uniform rate as expansion vanishes, a rate inverse-polynomial in both $D$ and $1/h$, or a general exponential bound for signed decomposable circuits without a common tree. For exact representation with smooth sums and indicator leaves, the latter model corresponds up to polynomial overhead to syntactically multilinear circuits for the spanning-tree polynomial (§10).

[Research notes](research-notes/r3/) preserve the November 4, 2026 drafts and AI-assisted internal reviews. Their references to future work and unpublished scripts are historical. Use the paper for the statements and constants.

## Verify

From the repository root with Bash, `g++` and [uv](https://docs.astral.sh/uv/) installed:

```sh
bash verify/run_all.sh
```

Allow about four minutes. The script compiles the tree enumerator, runs the Python checks and refreshes [saved output](verify/out/). It stops on failure and ends a successful run with `ALL CHECKS PASSED`. The checks cover finite examples, inequalities and constants, using exact, interval and floating-point arithmetic (Appendix A). They do not prove the general results.

## Build the paper

With [Tectonic](https://tectonic-typesetting.github.io/) installed, from the repository root:

```sh
cd paper
tectonic expander-spanning-trees.tex
```

## Versions

- v2.0.1 · 2026-11-18 · [10.5281/zenodo.24328535](https://doi.org/10.5281/zenodo.24328535) · Updated GitHub links; no mathematical changes.
- v2.0 · 2026-11-04 · [10.5281/zenodo.23959688](https://doi.org/10.5281/zenodo.23959688) · Extended the result to all 2-connected bounded-degree expanders, complete and dense graphs; added matroids and signed circuits.
- v1.0.1 · 2026-11-04 · [10.5281/zenodo.23934516](https://doi.org/10.5281/zenodo.23934516) · Archived the original prism and square results without changes.
- v1.0 · 2026-11-03 · [Original GitHub release](https://github.com/chrisblaschke/expander-spanning-trees/releases/tag/v1.0) · No separate DOI; archived as v1.0.1.

## Cite

Use [CITATION.cff](CITATION.cff) for the latest release or the DOI above for the version you used.

## License and AI disclosure

Paper: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code: [MIT](LICENSE).

AI systems contributed to the research, developed proofs, wrote code and drafted the manuscript. No human expert has reviewed the paper. Chris Blaschke takes full responsibility.
