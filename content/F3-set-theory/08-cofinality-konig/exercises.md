---
title: 练习
---

::: exercise exr:cof-small-ordinals {level=1}
求每个序数的共尾数：$0$，$7$，$\omega + 3$，$\omega \cdot 2$，$\omega^2$，$\omega^\omega + \omega$，$\omega_1 + \omega$ 和 $\omega_1 \cdot 2$。
:::

::: exercise exr:cof-which-regular {level=1}
指出下列基数中哪些是正则的，并给出每个的共尾数：$\aleph_0$，$\aleph_5$，$\aleph_\omega$，$\aleph_{\omega + 1}$，$\aleph_{\omega \cdot 2}$，$\aleph_{\omega_1}$和$\aleph_{\omega_1 + 1}$。
:::

::: exercise exr:cof-cofinal-subsets {level=1}
下列$\omega + \omega$的子集哪些是共终的：$\{\omega\}$，偶数集合，$\{\omega + n^2 : n < \omega\}$，$\{\omega + 1\}$和$(\omega + \omega) \setminus \omega$？
:::

::: exercise exr:cof-finite-sums {level=1}
1. 计算 $\sum_i \kappa_i$ 和 $\prod_i \lambda_i$，对于 $\kappa = (1, 2, 3)$ 和 $\lambda = (2, 3, 4)$，以及对于 $\kappa = (0, 0, 0)$ 和 $\lambda = (1, 1, 1)$。
2. 对于$\kappa = \lambda = (2, 2)$，将$\sum_i \kappa_i$与$\prod_i \lambda_i$进行比较。
3. 对于$\kappa_n = \lambda_n = 1$与$n < \omega$，比较$\sum_n \kappa_n$与$\prod_n \lambda_n$。在第2和第3部分中，柯尼希定理的哪一个假设失效了？
:::

::: exercise exr:cof-cof-cof {level=2}
证明 @prop:cof-cof-cof 的第 2 部分：$\operatorname{cf} \operatorname{cf} \alpha = \operatorname{cf} \alpha$。把一个从 $\operatorname{cf} \alpha$ 到 $\alpha$ 的严格递增共尾映射与一个从 $\operatorname{cf} \operatorname{cf} \alpha$ 到 $\operatorname{cf} \alpha$ 的严格递增共尾映射复合起来。
:::

::: exercise exr:cof-aleph-indices {level=2}
求 $\operatorname{cf} \omega_{\omega + \omega}$、$\operatorname{cf} \omega_{\omega_1}$、$\operatorname{cf} \omega_{\omega_\omega}$ 和 $\operatorname{cf} \omega_{\omega_1 + 1}$。
:::

::: exercise exr:cof-konig-finite {level=2}
用归纳法对自然的有限族证明柯尼希定理：若$\kappa_i < \lambda_i$对于$i < n$成立，则$\sum_{i < n} \kappa_i < \prod_{i < n} \lambda_i$。
:::

::: exercise exr:cof-omega1-omega {level=2}
求 $\operatorname{cf} (\omega_1 \cdot \omega)$ 和 $\operatorname{cf} (\omega \cdot \omega_1)$。首先将每个乘积写成上确界的形式。
:::

::: exercise exr:cof-compute {level=2 compute=true}
1. 利用 @alg:cof-ordinal 中的 `Cof` 和 `Seq`，求出$\omega^2 \cdot 3$、$\omega^3 + \omega$、$\omega^5$ 和 $\omega^\omega$ 的共尾数以及各项 $\alpha[0], \dots, \alpha[3]$。
2. 证明一个序数$0 < \alpha < \omega^\omega$的共尾数为$\omega$当且仅当其正规形的最后一项具有正指数。
:::

::: exercise exr:cof-strong-limits {level=2}
1. 证明 $\aleph_1$ 不是强极限基数。
2. 证明 $\beth_\omega$ 是一个奇异的强极限基数。
3. 在$\mathsf{GCH}$条件下，证明$\aleph_\omega$是一个强极限基数。
:::

::: exercise exr:cof-successor-countable {level=3}
证明在可数选择公理代替选择公理的情况下，$\aleph_1$是正则的。使用@prop:cho-countable-union，并说明证明中何处进行了无穷多次选择。
:::

::: exercise exr:cof-aleph-omega-power {level=3}
1. 证明 $\sum_{n < \omega} \aleph_n = \aleph_\omega$。
2. 对$\kappa_n = \aleph_n < \lambda_n = \aleph_{n + 1}$应用柯尼希定理，并推出$\aleph_\omega < \aleph_\omega^{\aleph_0}$。
3. 将此证明与@thm:cof-power-cof的证明进行比较。
:::

::: exercise exr:cof-continuum-values {level=3}
证明 $2^{\aleph_0} \ne \aleph_{\omega + \omega}$。然后找出每个序数 $\alpha$，使得本章的结果可证 $2^{\aleph_0} \ne \aleph_\alpha$。
:::

::: exercise exr:cof-hausdorff-powers {level=3}
1. 使用@thm:cof-hausdorff证明对每个$n < \omega$都有$\aleph_n^{\aleph_0} = \aleph_n \cdot 2^{\aleph_0}$。
2. 推导出$\aleph_n^{\aleph_0} = 2^{\aleph_0}$当$\aleph_n \le 2^{\aleph_0}$成立时。
3. 在$\mathsf{GCH}$下，将第一部分与@prop:cof-gch-powers对照。
:::

::: exercise exr:cof-two-to-aleph-omega {level=3}
证明$\operatorname{cf} 2^{\aleph_\omega} > \aleph_\omega$。推导出$2^{\aleph_\omega} \ne \aleph_{\omega \cdot 2}$和$2^{\aleph_\omega} \ne \aleph_{\omega_1}$。
:::

::: exercise exr:cof-konig-paper {level=4 source=konig1905}
在1904年的会议上，柯尼希陈述了@thm:cof-konig的一个较弱形式：如果$\kappa_0 < \kappa_1 < \kappa_2 < \dots$是非零基数，则$\sum_n \kappa_n < \prod_n \kappa_n$。从@thm:cof-konig推导出这一形式，并说明证明中何处需要$\kappa_0 \ne 0$。用它证明$\aleph_\omega < \aleph_\omega^{\aleph_0}$。然后阅读柯尼希1905年的论文，把其中的论证与@thm:cof-konig的证明进行比较。
:::

::: exercise exr:cof-hausdorff-paper {level=4 source=hausdorff1908}
豪斯多夫研究了线性序的共尾性，而不仅是序数的共尾性。对于一个线性序$L$，令$\operatorname{cf} L$为$L$的一个良序共尾子集的最小序型。

1. 用选择公理证明：每一个线性序都有一个良序的共终子集。
2. 证明 $\operatorname{cf} L$ 是 $0$、$1$ 或一个正则基数。
3. 求 $\operatorname{cf} \mathbb{Q}$、$\operatorname{cf} \mathbb{R}$，以及由 $\mathbb{Q}$ 后接 $\omega_1$ 所成序的共尾性。
:::

::: exercise exr:cof-easton-paper {level=4 source=easton1970}
1. 在ZFC公理体系中证明函数$\kappa \mapsto 2^\kappa$满足@rem:cof-easton中的两个条件。
2. 下列哪一组选择$2^{\aleph_0}$和$2^{\aleph_1}$同时满足条件：$(\aleph_2, \aleph_2)$；$(\aleph_3, \aleph_2)$；$(\aleph_{\omega_1}, \aleph_{\omega_1})$；$(\aleph_{\omega_1}, \aleph_{\omega_1 + 1})$？
:::
