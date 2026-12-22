# Hamilton decompositions of random regular graphs

**Hongyi Lyu**  
School of Mathematics  
Monash University  
Clayton, VIC, Australia  
[`hongyi.lyu1@monash.edu`](mailto:hongyi.lyu1@monash.edu)

Research draft dated 22 December 2026 · [Read the paper (PDF, 46 pages)](Hamilton.pdf)

## Main results

Let $G_{n,d}$ be a uniformly random simple $d$-regular graph on $n$ labelled vertices, where $nd$ is even. A Hamilton decomposition is a partition of the edges into $\lfloor d/2\rfloor$ Hamilton cycles and, when $d$ is odd, a perfect matching.

**Theorem 1.1** proves a conjecture of Kühn and Osthus. Suppose that $d\to\infty$ and $d=o(n)$. Then with high probability $G_{n,d}$ has a Hamilton decomposition.

The proof compares the distributions of random regular graphs at successive degrees $d$ and $d-2$ by deleting a Hamilton cycle. The relative variances of the numbers of Hamilton cycles at degrees $d$ and $n+1-d$ control the total variation error in this comparison.

**Theorem 1.2** gives a uniform bound on the relative variance. Let $H$ count the Hamilton cycles of $G_{n,r}$ and put $p=r/(n-1)$ and $q=1-p$. For some absolute constant $r_0$, uniformly for $nr$ even and $\min(r,n-1-r)\ge r_0$,

```math
\frac{\mathrm{Var}\,H}{(\mathbb{E}H)^2}
=O\left((npq)^{-3}\right).
```

When $r\to\infty$ and $r=o(n)$, we obtain the asymptotic formula

```math
\frac{\mathrm{Var}\,H}{(\mathbb{E}H)^2}
\sim \frac{2}{3r^3}.
```

The resulting errors in the deletion argument are summable.

**Corollary 1.4** combines this argument with earlier results for fixed and large degrees. For every sequence $3\le d\le n-1$ with $nd$ even, $G_{n,d}$ has a Hamilton decomposition with high probability.

**Theorem 1.5** establishes the growing sublinear case of Gao's conjecture on the asymptotic normality of the number of Hamilton cycles. Suppose that $nr$ is even, $r\to\infty$ and $r=o(n)$. Let $X$ count the triangles of $G_{n,r}$. Then

```math
\frac{H-\mathbb{E}H}{\sqrt{\mathrm{Var}\,H}} +
\frac{X-\mathbb{E}X}{\sqrt{\mathrm{Var}\,X}}
\longrightarrow 0
\quad\text{in }L^2,
```

and

```math
\frac{H-\mathbb{E}H}{\sqrt{\mathrm{Var}\,H}}
\xrightarrow{d}N(0,1).
```

Thus the correlation between the numbers of Hamilton cycles and triangles tends to $-1$.

We also give a shorter proof of Theorem 1.1 for $d\to\infty$ and $d=o(n^{1/5})$, avoiding the degree integral.

## Suggested citation

Hongyi Lyu. *Hamilton decompositions of random regular graphs*. Research draft, 22 December 2026.

## Author’s disclosure

I used AI tools in developing the mathematics and preparing this paper. I take responsibility for the content.

I plan to formalise and verify the mathematical results of this paper in Lean after its initial public release on GitHub.
