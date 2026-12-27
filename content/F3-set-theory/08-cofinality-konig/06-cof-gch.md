---
title: 广义连续统假设下的幂
---

在$\mathsf{GCH}$下，无限基数的每个幂$\kappa^\lambda$的取值都由$\kappa$的共尾度决定。我们先给那些较小基数的幂无法达到的基数命名。

::: definition def:cof-strong-limit (强极限基数)
一个无穷基数$\kappa$是**强极限基数**，如果$2^\lambda < \kappa$对每个基数$\lambda < \kappa$成立。
:::

::: lean def:cof-strong-limit
:::

基数$\aleph_0$是强极限基数，因为对每个$n$，$2^n$都是有限的。beth 数$\beth_\omega$是强极限基数（@def:crd-beth）。每个$\lambda < \beth_\omega$都小于某个$\beth_n$，于是$2^\lambda \le 2^{\beth_n} = \beth_{n + 1} < \beth_\omega$。强极限基数一定是极限基数，因为$2^\lambda \ge \lambda^+$。在$\mathsf{GCH}$下，$2^\lambda = \lambda^+$，所以每个极限基数都是强极限基数。

::: proposition prop:cof-gch-powers (GCH 下的幂)
假设 $\mathsf{GCH}$。设 $\kappa$ 和 $\lambda$ 为无穷基数。

1. 如果 $\kappa \le \lambda$，那么 $\kappa^\lambda = \lambda^+$。
2. 如果 $\operatorname{cf} \kappa \le \lambda < \kappa$，那么 $\kappa^\lambda = \kappa^+$。
3. 如果 $\lambda < \operatorname{cf} \kappa$，那么 $\kappa^\lambda = \kappa$。
:::

::: proof
1. $2^\lambda \le \kappa^\lambda \le (2^\kappa)^\lambda = 2^{\kappa \cdot \lambda} = 2^\lambda$，且$2^\lambda = \lambda^+$。
2. 由@thm:cof-power-cof及第一部分，得$\kappa < \kappa^{\operatorname{cf} \kappa} \le \kappa^\lambda \le \kappa^\kappa = \kappa^+$。
3. 这里$\lambda < \kappa$。每个函数$f : \lambda \to \kappa$的值域大小至多为$\lambda < \operatorname{cf} \kappa$。由@lem:cof-bounded，值域包含于某个$\alpha < \kappa$中。因此，从$\lambda$到$\kappa$的函数集合，是对所有$\alpha < \kappa$取得从$\lambda$到$\alpha$的函数集合的并。设$\alpha < \kappa$，取$\mu = \max(|\alpha|, \lambda)$，这是小于$\kappa$的无限基数。则$|\alpha|^\lambda \le \mu^\mu = 2^\mu = \mu^+ \le \kappa$。并由并的上界得$\kappa^\lambda \le \kappa \cdot \kappa = \kappa$，由$\kappa \le \kappa^\lambda$。
:::

::: lean prop:cof-gch-powers
:::

@fig:cof-gch-table列出了五个基数的幂。只有奇异基数$\aleph_\omega$所在的行适用第 2 部分。

::: figure fig:cof-gch-table {fig=f3-cof-gch-table width=0.7}
在$\mathsf{GCH}$下$\kappa^\lambda$的取值，行中为$\kappa$，列中为$\lambda$。对角线上及以上，$\kappa^\lambda = \lambda^+$。对角线以下，$\kappa^\lambda = \kappa$，但行$\aleph_\omega$的阴影单元格除外，那里$\operatorname{cf} \aleph_\omega \le \lambda$且$\kappa^\lambda = \aleph_{\omega + 1}$。
:::

没有$\mathsf{GCH}$时，后继阿列夫的幂仍可化为较小基数的幂。这就是 Hausdorff 公式。

::: theorem thm:cof-hausdorff (Hausdorff 公式)
对于所有序数 $\alpha$ 和 $\beta$，
$$\aleph_{\alpha + 1}^{\aleph_\beta} = \aleph_{\alpha + 1} \cdot \aleph_\alpha^{\aleph_\beta}.$$
:::

::: proof
右边至多等于左边，因为两个因子均至多为$\aleph_{\alpha + 1}^{\aleph_\beta}$，且无限基数的乘积等于它们的最大值（@prop:crd-max）。对于反向情形，分两种情况。

如果 $\beta \ge \alpha + 1$，那么 $2 \le \aleph_\alpha < \aleph_{\alpha + 1} \le 2^{\aleph_\beta}$。所以 $\aleph_{\alpha + 1}^{\aleph_\beta} \le (2^{\aleph_\beta})^{\aleph_\beta} = 2^{\aleph_\beta} \le \aleph_\alpha^{\aleph_\beta}$。

若$\beta \le \alpha$，则由@thm:cof-successor-regular得$\aleph_\beta < \aleph_{\alpha + 1} = \operatorname{cf} \aleph_{\alpha + 1}$。与@prop:cof-gch-powers的第 3 部分一样，从$\omega_\beta$到$\omega_{\alpha + 1}$的每个函数，其值域都包含在某个$\gamma < \omega_{\alpha + 1}$中，且$|\gamma| \le \aleph_\alpha$。由并的上界得$\aleph_{\alpha + 1}^{\aleph_\beta} \le \aleph_{\alpha + 1} \cdot \aleph_\alpha^{\aleph_\beta}$。
:::

::: lean thm:cof-hausdorff
:::

例如，$\aleph_1^{\aleph_0} = \aleph_1 \cdot \aleph_0^{\aleph_0} = \aleph_1 \cdot 2^{\aleph_0} = 2^{\aleph_0}$。由归纳法可知，$\aleph_n^{\aleph_0} = \aleph_n \cdot 2^{\aleph_0}$对每个$n < \omega$（@exr:cof-hausdorff-powers）成立。

::: check chk:cof-gch
1. 在$\mathsf{GCH}$下，求$\aleph_\omega^{\aleph_0}$、$\aleph_\omega^{\aleph_\omega}$、$\aleph_1^{\aleph_0}$和$\aleph_{\omega_1}^{\aleph_0}$。
2. $\aleph_1$是一个强极限基数吗？
3. 利用 Hausdorff 公式证明$\aleph_2^{\aleph_0} = \aleph_2 \cdot 2^{\aleph_0}$。
:::
