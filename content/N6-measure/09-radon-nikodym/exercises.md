---
title: 练习
---

::: exercise exr:radn-hahn-line {level=1}
在$[0, 3]$上定义$\nu = f \cdot m$，其中$f(x) = x - 1$。求$\nu$的一个哈恩分解，以及质量$\nu^+([0, 3])$、$\nu^-([0, 3])$和$|\nu|([0, 3])$。
:::

::: exercise exr:radn-dirac-lebesgue {level=1}
在$\mathcal{B}(\mathbb{R})$上，$\delta_0 \ll m$吗？$m \ll \delta_0$吗？$\delta_0$和$m$互奇异吗？
:::

::: exercise exr:radn-twice {level=1}
设$\mu$为σ-有限的。求$\frac{d(2\mu)}{d\mu}$和$\frac{d\mu}{d(2\mu)}$。
:::

::: exercise exr:radn-variation-sup {level=2}
设$\nu$为有符号测度。证明$|\nu|(A)$是$\sum_{i=1}^{k} |\nu(A_i)|$在$A$的一切可测划分$A_1, \dots, A_k$上的最大值。当$\nu = f \cdot \mu$时，推断该最大值为$\int_A |f| \, d\mu$。
:::

::: exercise exr:radn-chain-three {level=2}
在$(0, \infty)$上定义$\mu = m$、$\nu(A) = \int_A e^{-x} \, dx$和$\lambda(A) = \int_A x e^{-x} \, dx$。使用@prop:radn-chain-rule求出$\frac{d\lambda}{d\nu}$。然后证明$\frac{d\mu}{d\nu} = 1 / \frac{d\nu}{d\mu}$。
:::

::: exercise exr:radn-dirac-plus-lebesgue {level=2}
求$\delta_0 + m$关于$m$的勒贝格分解。然后证明$m \ll \delta_0 + m$，并求出$\frac{dm}{d(\delta_0 + m)}$。
:::

::: exercise exr:radn-partition {level=2}
设$\Omega = \{1, \dots, 6\}$为均匀概率空间，$f(\omega) = \omega^2$，且$\mathcal{G}$是由$\{1, 2, 3\}$和$\{4, 5, 6\}$生成的σ-代数。求$\mathbb{E}[f \mid \mathcal{G}]$，并用$\mathcal{H} = \{\emptyset, \Omega\}$验证@prop:radn-tower。
:::

::: exercise exr:radn-hahn-proof {level=3}
证明@thm:radn-hahn的证明所依赖的步骤：有符号测度是有界的。假设$\sup_A \nu(A) = \infty$，构造互不相交的集合$D_1, D_2, \dots$，满足$|\nu(D_k)| \ge 1$。
:::

::: exercise exr:radn-jordan-proof {level=3}
证明@thm:radn-jordan中的唯一性：若$\nu = \lambda_1 - \lambda_2$，且$\lambda_1 \perp \lambda_2$为有限测度，则$\lambda_1 = \nu^+$且$\lambda_2 = \nu^-$。
:::

::: exercise exr:radn-rn-proof {level=3}
完成@thm:radn-radon-nikodym的证明。证明两个导数$\mu$-几乎处处相等，并证明有符号测度的情形$\nu \ll \mu$。
:::

::: exercise exr:radn-epsilon-delta-proof {level=3}
证明@thm:radn-epsilon-delta。然后说明它对$(0, 1)$上的测度$\nu(A) = \int_A \frac{dx}{x}$不成立，并指出证明的哪一步失效。
:::

::: exercise exr:radn-radon1913 {level=4 source=radon1913}
拉东的论文@radon1913证明了$\mathbb{R}^n$上绝对连续的集合函数具有密度。设$\nu$是$[0, 1]$上的有限博雷尔测度，且$K > 0$。证明：对每个区间$I \subseteq [0, 1]$有$\nu(I) \le K m(I)$，当且仅当$\nu = g \cdot m$，其中$0 \le g \le K$。
:::

::: exercise exr:radn-nikodym1930 {level=4 source=nikodym1930}
尼科迪姆@nikodym1930证明了该定理对抽象测度空间成立。设$\mu$为有限测度，$\nu \ll \mu$为任意测度，一般不σ-有限。证明$\nu = g \cdot \mu$，其中$g : X \to [0, \infty]$可测。利用使$\nu$为σ-有限的集合。
:::

::: exercise exr:radn-compute {level=2 compute=true}
使用实现了@alg:radn-dyadic的 Go 包`radon`，取$[0, 1]$上的$\mu = m$，求出级别$n = 4$、$8$、$16$和$24$处的比值。

1. 对于$\nu$与$F(x) = x^2$，在点$x = 0.3$和$x = 0.5$处。你预计会有什么极限？
2. 对于康托测度，设$F = c$，考虑点$x = 0.5$和$x = \frac14$。
:::

::: exercise exr:radn-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，设 `μ : Measure α`。证明 `μ.withDensity 1 = μ`（用到 `MeasureTheory.withDensity_one`），并证明常密度 $2$ 对应的测度是 `2 • μ`。
:::
