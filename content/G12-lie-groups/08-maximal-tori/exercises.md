---
title: 练习
---

::: exercise exr:mtor-so4 {level=1}
给出$SO(4)$的一个极大环面$T$，并对其外尔群的每个元素，给出$N(T)$中的一个矩阵。
:::

::: exercise exr:mtor-seven-cycle {level=1}
$\mathbb{R}^7$的一个置换矩阵在一个长度为$7$的循环中移动坐标。求它的角度。
:::

::: exercise exr:mtor-diag-i {level=1}
证明$A = \operatorname{diag}(i, -i)$与$A^{-1}$在$SU(2)$中共轭，并求出满足$gAg^{-1} = A^{-1}$的$g$。
:::

::: exercise exr:mtor-product-rank {level=1}
求 $U(3) \times Sp(2) \times SO(7)$ 的秩及其韦伊群的阶数。
:::

::: exercise exr:mtor-independent {level=2}
设$t = \exp(2\pi i\sum_j x_jH_j)$如@thm:mtor-kronecker所示，其中$1, x_1, \dots, x_r$在$\mathbb{Q}$上线性无关。证明对$T$上每个连续函数$f$，都有$\frac1N\sum_{n=1}^N f(t^n) \to \int_T f$。从$f = e^\lambda$出发。再由此得出$t$是拓扑生成元。
:::

::: exercise exr:mtor-powers {level=2}
设$G$是紧致连通李群，且$k \ge 1$。证明每个$x \in G$都可写成$y^k$，其中$y \in G$。证明$\operatorname{diag}(-2, -\frac12)$在$SL(2, \mathbb{R})$中没有平方根。
:::

::: exercise exr:mtor-abelian-so3 {level=2}
求出$SO(3)$的所有极大阿贝尔子群。它们不必连通。
:::

::: exercise exr:mtor-weyl-even {level=2}
把$SO(2n)$嵌入$SO(2n + 1)$，作为固定最后一个基向量的群。不用根，由$SO(2n + 1)$的外尔群求出$SO(2n)$的外尔群。
:::

::: exercise exr:mtor-trivial-weyl {level=2}
设$G$是紧致李群，有极大环面$T$，使得$N(T) = T$。我们不假定$G$是连通的。证明$G = T$。
:::

::: exercise exr:mtor-fixed-points {level=2}
群$T$以$s \cdot gT = sgT$的方式作用在$G/T$上。证明其不动点正是满足$n \in N(T)$的陪集$nT$。当$SU(2)/T = S^2$时，这些点是什么？
:::

::: exercise exr:mtor-order-two {level=2}
求阶为$2$的元素在$SU(4)$和$SO(5)$中的共轭类。
:::

::: exercise exr:mtor-full-rank {level=2}
设$H$是紧连通李群$G$的一个闭连通子群，且$H$与$G$具有相同的秩。证明$Z(G) \subseteq H$。给出一个秩更小的情形，说明该结论不成立。
:::

::: exercise exr:mtor-hunt {level=3}
设$\mathfrak{t}$和$\mathfrak{t}'$是紧李群$G$的李代数的极大阿贝尔子代数。

1. 证明某个$H_0 \in \mathfrak{t}$只与$\mathfrak{t}$中的元素交换。
2. 设$X \in \mathfrak{g}$，设$X'$是轨道$\operatorname{Ad}(G)X$上离$H_0$最近的点。证明$X' \in \mathfrak{t}$。
3. 由此可得，对某个$g \in G$，$\operatorname{Ad}(g)\mathfrak{t}' = \mathfrak{t}$。这是@thm:mtor-conjugacy第2部分的第二个证明。
:::

::: exercise exr:mtor-generator-fixed {level=3}
设$G$是紧致连通的，且对$x \in G$有$f_x(gT) = xgT$。

1. 证明：拓扑生成元$t$在$T$上恰好有$|W|$个不动点，在$G/T$上，$1 - df_t$在每个不动点处可逆且行列式为正。
2. $f_x$对于一个正则$x$有多少个不动点？对于一个奇异$x$有多少个不动点？
:::

::: exercise exr:mtor-commutator {level=4 source=goto1949}
设$G$是中心有限的紧致连通李群。设$w = s_{\alpha_1} \cdots s_{\alpha_\ell}$是基反射的乘积。证明$w$保持$i\mathfrak{t}$中的向量，只有$0$这一个。由此可得，$G$中的每个元素都是一个交换子$aba^{-1}b^{-1}$。
:::

::: exercise exr:mtor-maximal-rank {level=4 source=boreldesiebenthal1949}
找出与$G$同秩的闭连通子群（不计共轭），分别对$G = SU(n)$和$G = Sp(2)$。
:::

::: exercise exr:mtor-random-angles {level=2 compute=true}
对$SO(5)$的$10{,}000$个随机元素，计算角度$\pi \ge \theta_1 \ge \theta_2 \ge 0$，并将它们画成三角形$T/W$中的点。哪些边附近点很少？用@prop:mtor-singular-codimension解释。
:::

::: exercise exr:mtor-lean {level=2 lean=true}
设$P$是有限群$G$的一个阿贝尔西尔维斯特子群，设$s, t \in P$在$G$中共轭。证明$t = nsn^{-1}$包含一个$n$，该元素正规化$P$。与@prop:mtor-conjugate-in-t比较。用Lean证明之。

```lean
import Mathlib.GroupTheory.Transfer

example {G : Type*} [Group G] [Finite G] {p : ℕ} [Fact p.Prime] (P : Sylow p G)
    (hP : ∀ a ∈ P, ∀ b ∈ P, a * b = b * a) (s t g : G) (hs : s ∈ P) (ht : t ∈ P)
    (h : t = g * s * g⁻¹) :
    ∃ n ∈ Subgroup.normalizer (P : Set G), t = n * s * n⁻¹ := by
  sorry
```
:::

::: lean exr:mtor-lean
:::
