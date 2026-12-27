---
title: 练习
---

::: exercise exr:rsym-cylinder {level=1}
求$S^1 \times \mathbb{R}$在点$(e^{ia}, b)$处的对称性，以及它的所有不动点。
:::

::: exercise exr:rsym-diagonal {level=1}
计算$d(\operatorname{diag}(1, 2, 4), \operatorname{diag}(2, 2, 1))$在$\mathcal{P}_3$中的值，以及它们之间测地线的中点。
:::

::: exercise exr:rsym-rank-products {level=1}
求$S^2 \times S^2$和$T^2$的秩，并分别指出其中的一个极大平坦面。
:::

::: exercise exr:rsym-h2-brackets {level=1}
设$E_1 = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$、$E_2 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$和$U = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$。计算三个括号，并对$\mathbb{H}^2$这一对检验@eq:rsym-brackets。
:::

::: exercise exr:rsym-product {level=2}
设$M$和$N$是连通的黎曼流形。证明$M \times N$是对称空间的充要条件是$M$和$N$都是对称空间。
:::

::: exercise exr:rsym-transport {level=2}
设$M$是对称空间，$c$是从$p$到$q$的分段测地线。证明沿$c$的平行移动是$M$的一个等距变换在$p$处的导数。因此对$q = p$，它是固定$p$的等距变换的导数。那么，对于有三个直角的三角形，它在$S^2$上是哪一个等距变换？
:::

::: exercise exr:rsym-invariance {level=2}
证明当$A, B \in \mathcal{P}_n$和$C \in \mathrm{GL}(n, \mathbb{R})$时，$d(A, B) = d(A^{-1}, B^{-1}) = d(CAC^{\mathsf{T}}, CBC^{\mathsf{T}})$。找出$\mathcal{P}_n$的一个等距变换，交换$A$和$B$。
:::

::: exercise exr:rsym-closed-geodesics {level=2}
设$M$是秩为$1$的紧对称空间。证明它的所有测地线都是闭曲线，并且在单位速度下具有相同的最小周期。考虑$\{\exp(tX)\}$在$G$中的闭包。
:::

::: exercise exr:rsym-determinant {level=2}
设$\gamma$为$\mathcal{P}_n$上从$A$到$B$的测地线。证明$\det \gamma(t) = (\det A)^{1 - t}(\det B)^t$。证明$\det((1 - t)A + tB)$在$0 \le t \le 1$上至少同样大。何时相等？
:::

::: exercise exr:rsym-abelian {level=3}
证明对称空间的基本群是阿贝尔群。先考察$p$处关于$p$的测地回路的对称作用。
:::

::: exercise exr:rsym-cpn-dual {level=3}
设$n \ge 2$，设$\mathfrak{p}$是矩阵$X_v = \begin{pmatrix} 0 & -v^* \\ v & 0 \end{pmatrix}$构成的空间，其中$v \in \mathbb{C}^n$且$|X_v| = |v|$，对应数对$(\mathrm{SU}(n + 1), \mathrm{S}(\mathrm{U}(1) \times \mathrm{U}(n)))$。

1. 用括号对正交归一的$v, w$计算$K(X_v, X_w)$，并与@eq:rcur-cpn比较。
2. 对偶空间有哪些曲率？哪些全测地曲面具有极值曲率？
:::

::: exercise exr:rsym-conjugate {level=3}
设$X \in \mathfrak{p}$是单位向量，$\gamma(t) = \exp(tX)o$。证明$(\operatorname{ad} X)^2$是$\mathfrak{p}$上的对称映射，且沿$\gamma$的$o$的共轭点是$\gamma(\frac{\pi m}{\lambda})$，其中$m = 1, 2, \dots$，对应特征值$-\lambda^2 < 0$。它们的重数是多少？检验$S^n$、$\mathbb{C}P^n$和非紧致型。
:::

::: exercise exr:rsym-polar {level=3}
设$g \in \mathrm{GL}(n, \mathbb{R})$。利用从$1$到$gg^{\mathsf{T}}$的$\mathcal{P}_n$中的测地线，证明$g = pk$恰有一个$p \in \mathcal{P}_n$和一个$k \in \mathrm{O}(n)$。证明$(p, k) \mapsto pk$是从$\mathcal{P}_n \times \mathrm{O}(n)$到$\mathrm{GL}(n, \mathbb{R})$的微分同胚。
:::

::: exercise exr:rsym-sl3 {level=3}
设$V, W$是$\mathcal{P}_3^1$在$1$处的正交归一单位切向量。证明$-\frac{1}{2} \le K(V, W) \le 0$。对哪些平面有$K = 0$？包含测地线$e^{tV}$的极大平坦面有多少个？
:::

::: exercise exr:rsym-tori {level=4 source=hunt1956b}
设$U$是紧致连通的矩阵群，其李代数为$\mathfrak{u}$，并带有双不变度量。

1. 设$\mathfrak{t} \subseteq \mathfrak{u}$是极大阿贝尔子空间。证明存在某个$H \in \mathfrak{t}$，它只与$\mathfrak{t}$中的元素交换。
2. 证明对每个$X \in \mathfrak{u}$，都存在一个$u \in U$，使得$\mathrm{Ad}(u)X \in \mathfrak{t}$。
3. 证明$U$中的所有极大环面都共轭，且$U$的每个元素都包含在其中一个里。
:::

::: exercise exr:rsym-negative {level=4 source=helgason2001}
设$M$紧致且局部对称，$K < 0$，$\dim M \ge 2$。证明它的万有覆叠$\tilde{M}$是秩为$1$的非紧致型对称空间，且$\tilde{M}$的等距变换在单位切向量上是传递的。然后从来源中找出这些空间的列表。
:::

::: exercise exr:rsym-newton {level=2 compute=true}
随机取十个$3 \times 3$的正定矩阵，用牛顿法逐步计算它们的质心。$\frac{1}{2}d(\cdot, A)^2$在$X$处的海森矩阵，在$L = \log(X^{-1/2}AX^{-1/2})$的一个特征基下，把$S$的元素$(a, b)$乘以$\kappa\coth\kappa$，其中$\kappa = \frac{1}{2}|\mu_a - \mu_b|$，对应$L$的特征值$\mu_a, \mu_b$（当$\kappa = 0$时该因子为$1$）。比较步数与@alg:rsym-mean，并检验在$A \mapsto CAC^{\mathsf{T}}$下的不变性。
:::

::: exercise exr:rsym-lean {level=2 lean=true}
用 Lean 证明@eq:rsym-brackets的第三条规则。

```lean
example {L : Type*} [LieRing L] [LieAlgebra ℝ L] (θ : L →ₗ⁅ℝ⁆ L) {X Y : L}
    (hX : θ X = -X) (hY : θ Y = -Y) : θ ⁅X, Y⁆ = ⁅X, Y⁆ := by
  sorry
```
:::
