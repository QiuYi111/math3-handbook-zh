---
title: 练习
---

如同文中所述，$X$是亏格为$g$的紧黎曼面，$K$是$X$上的典范除子。

::: exercise exr:rroc-sphere-spaces {level=1}
利用@thm:rroc-riemann-roch证明：对$\mathbb{P}^1$上的每个除子$D$，都有$l(D) = \max(0, \deg D + 1)$。
:::

::: exercise exr:rroc-torus-terms {level=1}
设 $X = \mathbb{C}/\Lambda$。求 $l(K)$、$h^1(0)$、$h^1([0])$ 和 $h^1(-[0])$。
:::

::: exercise exr:rroc-sphere-gaps {level=1}
设 $a \in \mathbb{C}$。求 $L(n [a])$ 在 $\mathbb{P}^1$ 上关于 $n \geq 0$ 的一组基。由 @def:rroc-gap 推出在 $[a]$ 处无缺口。
:::

::: exercise exr:rroc-h1-sphere {level=1}
1. 对每个整数$n$，求$\mathbb{P}^1$上的$h^1(n \infty)$。
2. 设$D = -3 [0]$在$\mathbb{P}^1$上。求$\Omega(D)$的一组基，以及$\mathcal{R}$中表示$H^1(D)$的对偶基的族。
:::

::: exercise exr:rroc-base-points {level=2}
1. 由@thm:rroc-riemann-roch推导出$\deg D > 2g - 2$的$l(D) = \deg D + 1 - g$。
2. 设$\deg D = 2g - 1$和$p \in X$。证明$p$是$|D|$的基点，当且仅当$D \sim K + p$。假设$g \geq 1$。
3. 由此推出：对$g \geq 1$，@prop:rroc-large-degree第 2 部分中的界$2g$不能改进。
:::

::: exercise exr:rroc-genus-one-degree-two {level=2}
设 $g = 1$ 和 $p, q \in X$。

1. 证明$X$上存在次数为$2$的亚纯函数，其极点为$p$和$q$；若$p = q$，则在$p$处有二阶极点。
2. 这样的函数有多少个分歧点？
:::

::: exercise exr:rroc-degree-one {level=2}
设$f$是$X$上的亚纯函数，恰有一个极点$p$，阶为$1$。通过比较$l(np)$与$\deg (np) + 1 - g$（当$n$很大时）证明$g = 0$。不要使用@cor:brc-simple-pole。
:::

::: exercise exr:rroc-gaps-seven {level=2}
设$X$是曲面$y^2 = x^7 - 1$。

1. 由$x$和$y$的极点阶数，求$\infty$处的空缺和重量。
2. 对$\infty$处的每个空缺$n$，求在$\infty$处阶为$n - 1$的全纯微分。
3. 求$(1, 0)$处的空缺，以及$(0, i)$处的空缺。
:::

::: exercise exr:rroc-genus-two-pairs {level=2}
设 $g = 2$ 和 $p, q \in X$。

1. 证明：若$p + q$是典范除子，则$l(p + q) = 2$；否则$l(p + q) = 1$。
2. 对$y^2 = x^5 - 1$，描述所有第一种型的数对$p, q$。
:::

::: exercise exr:rroc-torus-principal-parts {level=2}
设$a_1, \dots, a_k$是$\mathbb{C}/\Lambda$和$c_1, \dots, c_k \in \mathbb{C}$的不同点。

1. 证明：存在具有主部$c_i/(z - a_i)$且无其他极点的椭圆函数，当且仅当$c_1 + \dots + c_k = 0$。
2. 设$a \in \mathbb{C}$，且$2a \notin \Lambda$。求该函数的极点和主部。
$$ \frac{\wp'(z) + \wp'(a)}{\wp(z) - \wp(a)} . $$
:::

::: exercise exr:rroc-exact-sequence {level=3}
设$D \leq E$是$X$上的除子。

1. 证明序列中的自然映射
$$ 0 \to L(D) \to L(E) \to \mathcal{R}(E)/\mathcal{R}(D) \to H^1(D) \to H^1(E) \to 0 $$
是良定义的，且该序列是正合的：每个映射的像都是下一个映射的核。
2. 由这个序列和$h^1(0) = g$推出@thm:rroc-first-form。
:::

::: exercise exr:rroc-period-proof {level=3}
这是对有效除子$D$的@thm:rroc-riemann-roch的另一个证明。它不使用$H^1(D)$。设$\tilde\sigma$和$W(D)$如第 6.2 节所述。

1. 设$\beta = \theta_1 + \bar\theta_2$，其中$\theta_1, \theta_2 \in \Omega(X)$，并假设对所有$\sigma \in W(D)$都有$\int_X \tilde\sigma \wedge \beta = 0$。证明$\theta_2 = 0$。
2. 设$\theta \in \Omega(X)$和$\sigma \in W(D)$在点$p_i$附近有原函数$G_i$，证明$\int_X \tilde\sigma \wedge \theta = 2 \pi i \sum_i \operatorname{Res}_{p_i} (G_i \theta)$。
3. 由此推出$W(D)$在$H^1(X; \mathbb{C})$中的像的余维为$\dim \Omega(D)$，并证明该定理。
:::

::: exercise exr:rroc-genus-two-equation {level=3}
设 $g = 2$，且设 $p$ 是 $X$ 的一个魏尔斯特拉斯点。

1. 证明存在$x \in L(2p)$和$y \in L(5p)$，其极点阶数分别为$2$和$5$，并且对次数为$5$的多项式$h$有$y^2 = h(x)$。计算$L(10p)$中的函数个数。
2. 证明$h$有互异的根。
3. 证明$X$与紧致曲面$y^2 = h(x)$是双全纯等价的。
:::

::: exercise exr:rroc-clifford-cases {level=3}
设 $g \geq 2$。

1. 证明：对每个满足$0 \leq \deg D \leq 2g - 2$的$D$，都有$l(D) \leq \frac{1}{2} \deg D + 1$；当$l(K - D) = 0$时也成立。
2. 设$p$是次数为$2$的全纯映射$X \to \mathbb{P}^1$的分歧点。证明对所有满足条件的$0 \leq k \leq g - 1$，都有$l(2kp) = k + 1$。
3. 证明$X$是超椭圆曲线，当且仅当$X$上存在满足$\deg D = 2$和$l(D) = 2$的除子$D$。
4. 证明光滑平面四次曲线不是超椭圆曲线。比较它们的权重。
:::

::: exercise exr:rroc-weil {level=4 source=weil1938}
Weil在没有使用积分和留数的情况下证明了这个定理。在本练习中，请使用@thm:rroc-first-form，但除@lem:rroc-functionals外不要使用6.4节。设$\mathcal{W}$为所有满足以下条件的线性映射$\varphi \colon \mathcal{R} \to \mathbb{C}$的集合：对于某个除子$D$，该映射在$\mathcal{M}(X)$和$\mathcal{R}(D)$上均为$0$，而这个除子可以依赖于$\varphi$。

1. 证明$\mathcal{W}$是域$\mathcal{M}(X)$上的一个维数为$1$的向量空间，具有$(f \varphi)(r) = \varphi(f r)$。
2. 设$\varphi \in \mathcal{W}$不为零，且假设$\varphi = 0$在$\mathcal{R}(D)$上成立。证明$l(D) \leq g$，并推得$\deg D \leq 2g - 1$。
3. 证明这些$D$中有一个最大的。称它为$\operatorname{div} \varphi$，并证明对$f \neq 0$有$\operatorname{div}(f \varphi) = \operatorname{div} f + \operatorname{div} \varphi$。
4. 设$W = \operatorname{div} \varphi$。证明对每个除子$D$，有$h^1(D) = l(W - D)$，且$l(W) = g$和$\deg W = 2g - 2$。
:::

::: exercise exr:rroc-brill-noether {level=4 source=brillnoether1874}
布里尔和诺特研究了平面曲线上由其他曲线截出的点群。设$D = p_1 + \dots + p_d$由互不相同的点组成，设$\omega_1, \dots, \omega_g$是$\Omega(X)$的一组基，且$g \geq 1$，设$\omega_j = h_{ij} \, dz_i$在$p_i$附近，并设$B$是以数$h_{ij}(p_i)$为元素的矩阵。

1. 证明$l(D) = d + 1 - \operatorname{rank} B$，因此@exr:divl-brill-noether中的界取等号。
2. 设 $D + D' \sim K$。证明互反律 $l(D) - l(D') = \frac{1}{2} (\deg D - \deg D')$。
3. 设$C$是一条光滑平面四次曲线。求$l(D)$：对$C$上共线的三个不同点，对不共线的三个点，以及对一条不与$C$相切的直线与该曲线的四个交点。
:::

::: exercise exr:rroc-compute {level=2 compute=true}
使用 Go 包 `riemannroch`，或在 @alg:rroc-table之后编写自己的程序。

1. 在$y^2 = x^{2g + 1} - 1$上对$1 \leq g \leq 4$和$0 \leq n \leq 4g$列出$l(n \infty)$的表格，并逐行检验定理。
2. 读出空缺部分，并与$1, 3, \dots, 2g - 1$进行比较。
3. 对$g = 4$，求$l(n \infty) - (n + 1 - g)$的最大值，以及它首次为$0$时的$n$。
:::

::: exercise exr:rroc-lean-count {level=2 lean=true}
在$y^2 = x^5 - 1$中，形如$x^i y^j$的单项式，带有$j \leq 1$和$2i + 5j \leq 10$，构成$L(10 \infty)$的一组基。用Lean证明它们共有$9 = 10 + 1 - 2$个。

```lean
import Mathlib.Data.Finset.Prod

example : ((Finset.range 6 ×ˢ Finset.range 2).filter
    (fun p => 2 * p.1 + 5 * p.2 ≤ 10)).card = 9 := by
  sorry
```
:::
