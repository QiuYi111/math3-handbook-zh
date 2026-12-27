---
title: 练习
---

::: exercise exr:hodg-torus-forms {level=1}
设$X = \mathbb{C}/\Lambda$是面积为$A$的环面，并设$\omega = a \, dx + b \, dy$，其中$a, b \in \mathbb{C}$。

1. 利用@def:hodg-harmonic-differential证明：$dx$和$dy$是$X$上的调和微分。
2. 求 $\omega^{1, 0}$、$\omega^{0, 1}$ 和 $\| \omega \|^2$。
:::

::: exercise exr:hodg-star-harmonic {level=1}
设$\omega$是黎曼曲面$X$上的调和微分。

1. 由@def:hodg-harmonic-differential可得$\star \omega$是调和的。
2. 证明 $\star \omega = - i \omega$ 当且仅当 $\omega \in \Omega(X)$。
:::

::: exercise exr:hodg-exact-coexact {level=1}
1. 设$f$和$g$是紧致黎曼面上的光滑函数。证明$df$和$\star dg$正交。
2. 计算$\langle df, \star dg \rangle$在$\mathbb{D}$上对$f = x$和$g = y$的值。这不与@prop:hodg-orthogonal矛盾，为什么？
:::

::: exercise exr:hodg-l-cover {level=2}
设$X_{a, b}$为@ex:hodg-l-shape的表面。

1. 在$X_{a, b}$中找$\| dz \|^2$。
2. 设$a$和$b$是正整数。证明：$z \mapsto z + \mathbb{Z} + i \mathbb{Z}$定义了一个全纯映射$f \colon X_{a, b} \to \mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$。求它的次数和分支点，并验证黎曼-胡尔维茨公式。
3. 对这样的$a$和$b$，在$X_{a, b}$上求一个非常值的亚纯函数。
:::

::: exercise exr:hodg-split {level=2}
设$\omega$是黎曼曲面$X$上的一个实调和微分。

1. 证明：$\alpha = \omega + i \star \omega$是唯一满足$\operatorname{Re} \alpha = \omega$的全纯微分。
2. 设$u$是圆盘$D$上的实调和函数，且$\omega = du$。利用第1部分，求$D$上实部为$u$的全纯函数。
:::

::: exercise exr:hodg-parallelogram {level=2}
1. 证明内积空间（标量域为$\mathbb{C}$）中的平行四边形法则@eq:hodg-parallelogram。
2. 证明：$\mathbb{R}^2$上的范数$\max(|x|, |y|)$不满足该法则，并且在这个范数下，点$(0, 1)$到直线$y = 0$有不止一个最近点。
:::

::: exercise exr:hodg-sphere {level=2}
不利用$\Omega(\mathbb{P}^1) = 0$，证明$\mathbb{P}^1$上的调和微分是$0$。由此推出$\Omega(\mathbb{P}^1) = 0$。
:::

::: exercise exr:hodg-zero-periods {level=2}
设$X$为一个紧致黎曼面，且$\alpha \in \Omega(X)$。

1. 证明：若$\alpha$的所有周期都是$0$，则$\alpha = 0$。
2. 证明：若$\alpha$的所有周期的实部都是$0$，则$\alpha = 0$。
:::

::: exercise exr:hodg-torus-parts {level=2}
在正方形环面$\mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$上令$\omega = \cos(2 \pi (x + y)) \, dx$。求@thm:hodg-decomposition的分解$\omega = h + df + \star dg$，并验证$\| \omega \|^2$的公式。
:::

::: exercise exr:hodg-disc {level=2}
1. 证明形式$z^n \, dz$、$n \ge 0$在$L^2(\mathbb{D})$中关于$\| z^n \, dz \|^2 = 2 \pi / (n + 1)$正交。推得$\mathcal{H}(\mathbb{D})$具有无限维性。
2. 证明：$\mathcal{H}(\mathbb{C}) = 0$。一个全纯函数$f$在中心为$w$的大圆盘上的平均值的界限$|f(w)|$。
:::

::: exercise exr:hodg-convex {level=3}
设$V$为定义在$\mathbb{R}$或$\mathbb{C}$上的完备内积空间，设$C \subseteq V$为闭合、凸且非空，且设$x \in V$。

1. 证明$C$恰好有一个点$k$到$x$的距离最近。
2. 证明对所有$c \in C$，有$\operatorname{Re} \langle x - k, c - k \rangle \le 0$，且$k$是$C$上具有此性质的唯一点。
3. 推导 @thm:hodg-projection。
:::

::: exercise exr:hodg-weyl-functions {level=3}
设$U \subseteq \mathbb{C}$为开集，设$V$是$C^\infty_c(U)$关于内积$\langle f, g \rangle = \int_U f \bar g \, dA$的完备化。设$\xi \in V$满足$\langle \xi, \Delta f \rangle = 0$对所有$f \in C^\infty_c(U)$成立。证明存在一个在$U$上的调和函数$u$，使得$\langle \xi, \varphi \rangle = \int_U u \bar\varphi \, dA$对所有$\varphi \in C^\infty_c(U)$成立。
:::

::: exercise exr:hodg-real-dimension {level=3}
设$X$为一个亏格为$g$的紧黎曼面。

1. 用@prop:hodg-closed-split和@exr:hodg-split证明$\dim_{\mathbb{R}} \Omega(X) = 2g$。这是$\dim_{\mathbb{C}} \Omega(X) = g$的第二个证明。
2. 设$c_1, \dots, c_{2g}$为$H_1(X, \mathbb{Z})$的一个基，且$r_1, \dots, r_{2g}$为实数。证明存在唯一的$\alpha \in \Omega(X)$，使得对所有$j$都有$\operatorname{Re} \int_{c_j} \alpha = r_j$。
:::

::: exercise exr:hodg-genus-zero {level=3}
设$X$为一个亏格为$0$的紧黎曼面，且$p \in X$。

1. 使用@thm:hodg-singularities，但不用@thm:hodg-functions-exist，求出在$X$上的亚纯函数，该函数在$p$处有单极点，且无其他极点。
2. 推导出$X$与$\mathbb{P}^1$是双全纯等价的。
:::

::: exercise exr:hodg-weyl1940 {level=4 source=weyl1940}
兰兰研究了定义在$\mathbb{R}^3$上的向量场。设$G \subseteq \mathbb{R}^3$为开集，设$V$是包含在$G$中的光滑实向量场（具有紧支集）的完备化，其中$\langle \xi, \eta \rangle = \int_G \xi \cdot \eta$成立。设$E$为梯度$\nabla f$的闭包，设$S$为旋度$\nabla \times v$的闭包，其中$f$和$v$在$G$中光滑且具有紧支集。

1. 证明 $V = E \oplus S \oplus H$ 对正交闭子空间成立。
2. 证明$H$中的每一个元素是在$G$上的光滑场，其散度为$0$，旋度为$0$。在$\mathbb{R}^3$中给予调和函数的平均值定理。
3. 证明 $H = 0$ 对于 $G = \mathbb{R}^3$。
:::

::: exercise exr:hodg-hilbert1900 {level=4 source=hilbert1900}
希尔伯特通过追踪一个能量趋于下确界的序列来证明了存在性。

1. 在$[0, 1]$上满足$f(0) = a$和$f(1) = b$的$C^1$函数中，设$f_n$是能量$\int_0^1 f_n'(x)^2 \, dx$趋于下确界的序列。用@eq:hodg-parallelogram证明$(f_n)$一致收敛，并求出极限。
2. 证明函数$\varphi_\varepsilon$和@ex:hodg-weierstrass在$\varepsilon \to 0$下不一致收敛。
3. 考虑在$\bar{\mathbb{D}}$上的连续、分段光滑函数$u$，其在圆周上满足$u = 0$，且满足$u(0) = 1$。利用$u_\varepsilon = \min(1, \log |z| / \log \varepsilon)$证明能量的下确界为$0$，且该下确界无法达到。
:::

::: exercise exr:hodg-compute-dirichlet {level=2 compute=true}
在单位正方形上设$u = e^x \cos y$。使用Go程序包`harmonic`，或自行编写程序@alg:hodg-relax，在每边有$n = 4, 8, 16, 32$个方格的网格上，取边界值为$u$。

1. 报告网格点的最大误差及达到容差$10^{-13}$所需的扫掠次数。
2. 它们在$n$加倍时会如何变化？
3. 兰兰解释为何$x^2 - y^2$中的边界值能给出网格上每个点的确切函数值。
:::

::: exercise exr:hodg-lean-projection {level=2 lean=true}
在Lean中证明：对于一个完备的实内积空间$V$中的闭子空间$K$，满足`Submodule.sup_orthogonal_of_hasOrthogonalProjection`，有$K + K^\perp = V$。

```lean
import Mathlib.Analysis.InnerProductSpace.Projection.Submodule

example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] [CompleteSpace V]
    (K : Submodule ℝ V) (hK : IsClosed (K : Set V)) : K ⊔ Kᗮ = ⊤ := by
  sorry
```
:::
