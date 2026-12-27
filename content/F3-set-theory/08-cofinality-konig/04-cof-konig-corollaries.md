---
title: 柯尼希定理的推论
---

奇异基数是比其大小更少的若干部分的并，每一部分都小于整体。柯尼希定理把它转化为幂的不等式。@fig:cof-konig-pieces展示了$\aleph_\omega$的各个部分。

::: figure fig:cof-konig-pieces {fig=f3-cof-konig-pieces width=0.75}
基数 $\aleph_\omega$ 是 $A_n = \omega_n$ 对于 $n < \omega$ 的并集。共有 $\omega$ 个部分，每个部分的大小为 $\aleph_n < \aleph_\omega$。宽度仅表示各部分的顺序，而不表示其大小。
:::

::: theorem thm:cof-power-cof (一个基数小于它以共尾度为指数的幂)
对于每一个无穷基数 $\kappa$，$\kappa < \kappa^{\operatorname{cf} \kappa}$。
:::

::: proof
设 $\theta = \operatorname{cf} \kappa$，且设 $f : \theta \to \kappa$是共终的。序数 $\kappa$是极限序数，因此每个 $\beta < \kappa$都位于某个 $f(\xi)$之下，且 $\kappa = \bigcup_{\xi < \theta} f(\xi)$。将每个 $\beta < \kappa$映射到对 $(\xi, \beta)$，其中 $\xi$是最小的索引使得 $\beta < f(\xi)$成立。这是 $\kappa$到集合 $f(\xi)$的不交并的单射。所以
$$\kappa \le \sum_{\xi < \theta} |f(\xi)| < \prod_{\xi < \theta} \kappa = \kappa^\theta.$$
这个严格不等式就是柯尼希定理，因为对每个$\xi$，$|f(\xi)| < \kappa$。
:::

::: lean thm:cof-power-cof
:::

对于一个正则的$\kappa$，该定理说明$\kappa < \kappa^\kappa = 2^\kappa$，这就是康托尔定理。对于一个奇异的$\kappa$，这是新的结果：例如$\aleph_\omega < \aleph_\omega^{\aleph_0}$。

::: corollary cor:cof-cof-power (幂的共尾度)
设$\kappa$为一个无限基数，且$\lambda \ge 2$。则$\operatorname{cf} \lambda^\kappa > \kappa$。特别地，$\operatorname{cf} 2^\kappa > \kappa$。
:::

::: proof
设 $\mu = \lambda^\kappa$。则 $\mu \ge 2^\kappa > \kappa$，所以 $\mu$是无穷的。假设 $\operatorname{cf} \mu \le \kappa$。则 @thm:cof-power-cof、@prop:crd-power-laws和 @thm:crd-hessenberg给出
$$\mu < \mu^{\operatorname{cf} \mu} \le \mu^\kappa = (\lambda^\kappa)^\kappa = \lambda^{\kappa \cdot \kappa} = \lambda^\kappa = \mu.$$
这是错误的，所以$\operatorname{cf} \mu > \kappa$。
:::

::: lean cor:cof-cof-power
:::

::: corollary cor:cof-continuum-not-aleph-omega (连续统不是阿列夫欧米伽)
$2^{\aleph_0} \ne \aleph_\omega$.
:::

::: proof
由@cor:cof-cof-power，$\operatorname{cf} 2^{\aleph_0} > \aleph_0$。由@prop:cof-aleph-omega，$\operatorname{cf} \aleph_\omega = \aleph_0$。
:::

::: lean cor:cof-continuum-not-aleph-omega
:::

同样的证明表明，对任何共尾度为$\omega$的极限序数$\alpha$，如$\omega \cdot 2$或$\omega^2$（@exr:cof-continuum-values），$2^{\aleph_0}$都不是$\aleph_\alpha$。康托尔定理排除了$\aleph_0$。第8.5节说，ZFC不排除其他任何阿列夫。

::: check chk:cof-corollaries
1. 证明 $2^{\aleph_1} \ne \aleph_{\omega_1}$。
2. König 定理是否排除了$2^{\aleph_0} = \aleph_{\omega_1}$？
3. 哪个结果给出了$\aleph_\omega < \aleph_\omega^{\aleph_0}$？
:::
