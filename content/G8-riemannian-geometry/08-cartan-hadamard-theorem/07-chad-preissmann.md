---
title: 普雷西曼定理
---

环面的群是$\mathbb{Z}^2$，而且它有平坦度量。具有群$\mathbb{Z}^2$的紧致流形，或者具有包含它的更大群的紧致流形，能有$K < 0$的度量吗？

::: theorem thm:chad-preissmann (普雷西曼)
设$M$是一个紧致连通流形，具有$K < 0$。则$\pi_1(M)$的每一个含多个元素的阿贝尔子群都是无限循环群。
:::

这就是**普雷西曼定理**。*思路：* 与$\alpha$可交换的元素$\beta$保持$\alpha$的轴。这样的轴只有一条，因此整个群作用于同一条直线上。

::: proof
设$H$为万有覆盖，$\Gamma \cong \pi_1(M)$为覆叠变换群。设$A \subseteq \Gamma$为阿贝尔群，且$\alpha \in A$满足$\alpha \ne \mathrm{id}$。由第 3 部分的@prop:chad-axis知，$\alpha$有一条轴$c$，满足$\alpha(c(t)) = c(t + \ell)$和$\ell > 0$。由@cor:chad-one-axis知，这是唯一的轴。

*该群保持轴不变。* 设$\beta \in A$。则$\alpha(\beta(c(t))) = \beta(\alpha(c(t))) = \beta(c(t + \ell))$。所以$\beta \circ c$也是$\alpha$的轴，且$\beta(c(\mathbb{R})) = c(\mathbb{R})$。因此$\beta(c(t)) = c(\pm t + b)$，其中$b$是一个数。取符号$-$时，点$c(\frac{b}{2})$不动，于是有$\beta = \mathrm{id}$，其符号为$+$。所以$\beta(c(t)) = c(t + b(\beta))$。

*这个群是循环群。* 映射$b \colon A \to \mathbb{R}$是一个同态。它是单射，因为$b(\beta) = 0$的点都是不动点。点$c(0)$有一个半径为$\varepsilon > 0$的球，它与这个球在所有$\beta \ne \mathrm{id}$下的像都不相交。所以对这些$\beta$有$|b(\beta)| \ge \varepsilon$。$\mathbb{R}$的一个具有此性质的子群，若不是$0$，就由它的最小正元素生成。所以$A \cong \mathbb{Z}$。
:::

@fig:chad-preissmann展示了两个不交换的元素。

::: figure fig:chad-preissmann {fig=g8-chad-preissmann width=0.62}
亏格为$2$的曲面的万有覆盖$\mathbb{H}^2$的两个覆叠变换$a$和$b$。$a$的轴是$c$，$bab^{-1}$的轴是$b(c)$。映射$b$把$c$的点$y$映到$b(c)$的点$by$。若$a$和$b$可交换，则这两条线都会是$a$的轴。线$c$和$b(c)$不同，所以$ab \ne ba$。
:::

::: corollary cor:chad-products (环面与乘积)
这些流形没有具有$K < 0$的度量：

1. 环面$T^n$，其中$n \ge 2$；
2. 维数至少为$1$的紧致连通流形的每个乘积$A \times B$。
:::

::: proof
对于 1，$\pi_1(T^n) \cong \mathbb{Z}^n$（@cor:fgrp-torus，@prop:fgrp-product）是阿贝尔群，但不是循环群。

对于 2，假设$A \times B$有$K < 0$的度量。它的万有覆盖$\tilde{A} \times \tilde{B}$微分同胚于$\mathbb{R}^m$，因此是可缩的。我们证明$\pi_1(A)$不是平凡的。否则$\tilde{A} = A$就是维数为$k \ge 1$的紧致流形。对$q \in \tilde{B}$，$x \mapsto (x, q)$与投影的复合$A \to A \times \tilde{B} \to A$是恒等映射。因此$H_k(A; \mathbb{Z}/2)$的恒等映射经过$H_k(\mathbb{R}^m; \mathbb{Z}/2) = 0$分解。但由@thm:pdual-top-homology知$H_k(A; \mathbb{Z}/2) \cong \mathbb{Z}/2$，矛盾。同理，$\pi_1(B)$也不是平凡的。

现在设$\alpha \in \pi_1(A)$和$\beta \in \pi_1(B)$都不是$1$。在$\pi_1(A \times B) = \pi_1(A) \times \pi_1(B)$（@prop:fgrp-product）中它们可交换。由@cor:chad-torsion-free知，它们都是无限阶的，因此生成一个群$\mathbb{Z}^2$。这个群是阿贝尔群，但不是循环群，这与@thm:chad-preissmann矛盾。
:::

::: example ex:chad-genus-two-product (非正而非负)
设$\Sigma$是亏格为$2$的闭定向曲面，并带有$K = -1$的度量。$\Sigma \times \Sigma$上的乘积度量有$K \le 0$（@exr:chad-product）。该群包含$\mathbb{Z}^2$，所以这个流形上没有$K < 0$的度量。对克莱因瓶也同样成立，它有一个平坦度量：在@ex:chad-flat-manifolds中，元素$\alpha^2$和$\beta$生成$\mathbb{Z}^2$。
:::

::: pitfall pit:chad-compact (流形必须是紧致的)
度量$dr^2 + e^{2r}(dx^2 + dy^2)$在$\mathbb{R} \times T^2$上是完备的，并且满足$K = -1$。它的群是$\mathbb{Z}^2$。万有覆盖是$\mathbb{H}^3$，覆叠变换是半空间的平移$(x, y) \mapsto (x + k, y + l)$。它们没有轴，如@ex:chad-plane-isometries中$z \mapsto z + 1$所述。
:::

::: check chk:chad-preissmann
1. 为什么维数为$n \ge 2$的紧致$M$在$K < 0$下，其$\pi_1$不是阿贝尔群？请使用@exr:chad-centre-trivial。
2. 平坦环面证明中的哪些步骤不成立？
3. $S^1 \times S^2$是否有具$K < 0$的度量？给出两个理由。
:::
