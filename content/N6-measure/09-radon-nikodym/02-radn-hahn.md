---
title: 哈恩分解
---

对于$\nu = f \cdot \mu$，空间分成正集$\{f \ge 0\}$和负集$\{f < 0\}$。@fig:radn-hahn展示了平面上的这种分解。哈恩定理指出，每个有符号测度都能这样分解，不需要先有密度函数。

::: figure fig:radn-hahn {fig=n6-radn-hahn width=0.95}
$[-1, 1]^2$上的有符号测度$\nu = f \cdot m_2$，在极坐标下$f = R(\theta) - r$，且$R(\theta) = 0.55 + 0.15 \cos 3\theta$。左图：正集$P = \{r \le R(\theta)\}$，$\nu(P) \approx 0.194$；负集$N$，$\nu(N) \approx -1.054$。右图：圆盘$A$，$\nu(A) \approx -0.020$。它在$P$中的部分取值较大，为$\nu(A \cap P) \approx 0.023$。
:::

::: theorem thm:radn-hahn (哈恩分解)
设$\nu$是$(X, \mathcal{A})$上的有符号测度。存在正集$P$，使$N = X \setminus P$是负集。若$P'$和$N' = X \setminus P'$是另一对这样的集合，则$P \setminus P'$和$P' \setminus P$是$\nu$的零集。
:::

$(P, N)$是$\nu$的**Hahn 分解**。证明把$P$找出来，它使$\nu$取到最大值。

::: proof
设$s = \sup \{\nu(A) : A \in \mathcal{A}\}$。则$s \ge \nu(\emptyset) = 0$。$s < \infty$需要单独论证，@exr:radn-hahn-proof给出了这一论证。这里直接用这个结论。对任意$A, B \in \mathcal{A}$，$\nu(A \cup B) \le s$，因此
$$ \nu(A \cap B) = \nu(A) + \nu(B) - \nu(A \cup B) \ge \nu(A) + \nu(B) - s . $$ {#eq:radn-meet}
取$A_k \in \mathcal{A}$，满足$\nu(A_k) > s - 2^{-k}$。固定$n$。由@eq:radn-meet并对$j \ge n$归纳，得$\nu(A_n \cap \dots \cap A_j) \ge s - 2^{-n} - \dots - 2^{-j} > s - 2^{1 - n}$。这些集合递减到$B_n = \bigcap_{k \ge n} A_k$，由从上连续性得$\nu(B_n) \ge s - 2^{1 - n}$。集合$B_n$递增到一个集合$P$，由从下连续性得$\nu(P) \ge s$。所以$\nu(P) = s$。

如果$E \subseteq P$有$\nu(E) < 0$，那么$\nu(P \setminus E) = s - \nu(E) > s$。如果$E \subseteq N$有$\nu(E) > 0$，那么$\nu(P \cup E) = s + \nu(E) > s$。两者都不可能，所以$P$是正集，$N$是负集。

关于唯一性：$P \setminus P' = P \cap N'$既是正集$P$的子集，也是负集$N'$的子集。因此每个可测的$E \subseteq P \setminus P'$都满足$\nu(E) \ge 0$和$\nu(E) \le 0$。$P' \setminus P$也一样。
:::

正集 $P$ 给出 $\nu$ 的最大值，$N$ 给出最小值。在有限集合上无需限制。

::: algorithm alg:radn-hahn (有限集上的哈恩分解)
1. 已知有符号测度在$\{1, \dots, n\}$上的质量$w_1, \dots, w_n$
2. 令$P = \{i : w_i > 0\}$，并令$s = \sum_{i \in P} w_i$
3. 返回$P$、它的补集$N$和最大值$s$
:::

```go file=examples/N6/radon/radon.go region=hahn
pos = make([]bool, len(w))
for i, x := range w {
    if x > 0 { // the point i is in P
        pos[i] = true
        top += x
    }
}
return pos, top
```

每个子集$A$都满足$\nu(A) = \sum_{i \in A} w_i \le \sum_{i \in P} w_i$。测试把$s$与$n \le 16$的随机质量中所有$2^n$个和的最大值作比较。满足$w_i = 0$的点可以归入$P$，也可以归入$N$，所以分解不唯一，这与定理一致。

对于$\nu = f \cdot \mu$的对$\{f \ge 0\}$，$\{f < 0\}$是Hahn分解。另一个是$\{f > 0\}$，$\{f \le 0\}$。它们相差集合$\{f = 0\}$，该集合对$\nu$是零集。

::: check chk:radn-hahn
1. 求$\mathcal{B}(\mathbb{R})$上$\nu = \delta_0 - 2 \delta_1 + \frac12 \delta_2$的哈恩分解，以及$\nu$的最大值。
2. 对于$[0, 3]$上的$\nu = f \cdot m$，其中$f(x) = \pi \cos \pi x + \frac12$，哪个集合使$\nu$取到最大值？这个最大值是多少？
3. 证明中在哪里用到了$\nu$的可数可加性，而不只是有限可加性？
:::
