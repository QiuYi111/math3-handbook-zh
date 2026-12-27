---
title: 陈述与证明计划
---

设$E$是定义在$\mathbb{Q}$上的椭圆曲线，由满足$\Delta \neq 0$的有理系数韦尔斯特拉斯方程给出。第二章使$E(\mathbb{Q})$成为一个阿贝尔群，其零元为$O$（@thm:glaw-group-law）。庞加莱问这个群能有多大，莫德尔回答了这个问题。

::: theorem thm:mord-mordell (莫德尔定理)
设$E$是定义在$\mathbb{Q}$上的椭圆曲线。则群$E(\mathbb{Q})$是有限生成的。
:::

这就是**莫德尔定理**。它的证明将占据本章的其余部分：@sec:mord-weak对具有一个 2 阶有理点的曲线完成证明，@sec:mord-general则对所有曲线完成证明，其中引用了一步。

## 秩与挠子群

一个有限生成阿贝尔群具有标准形式（@thm:fab-structure）。设$E(\mathbb{Q})_{\mathrm{tors}}$为$E(\mathbb{Q})$的挠子群，即有限阶点（@def:fab-torsion）。则莫德尔定理给出
$$ E(\mathbb{Q}) \cong \mathbb{Z}^r \times E(\mathbb{Q})_{\mathrm{tors}} , $$ {#eq:mord-structure}
其中$E(\mathbb{Q})_{\mathrm{tors}}$有限，$r \geq 0$是只依赖于$E$的整数。由马祖尔定理（@thm:tors-mazur），挠部分属于十五种群之一，而对$r$尚无已知上界。

::: definition def:mord-rank (椭圆曲线的秩)
设$E$是$\mathbb{Q}$上的椭圆曲线。**椭圆曲线的秩** 是$E$的秩，即整数$r$，也就是@eq:mord-structure的秩（@def:fab-rank），即自由阿贝尔群$E(\mathbb{Q})/E(\mathbb{Q})_{\mathrm{tors}}$的秩。
:::

所以存在无限阶点$P_1, \dots, P_r$，它们构成自由部分的一组基；还有有限个挠点$T_j$。每个有理点都可写成$n_1P_1 + \dots + n_rP_r + T_j$，其中整数$n_i$和点$T_j$的选取适当（@fig:mord-structure）。

::: figure fig:mord-structure {fig=t4-mord-structure width=0.85}
这个群$\Gamma \cong \mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$由无限阶点$P$和 2 阶点$T$生成，画成点$nP + kT$的网格。四种深浅标出$2\Gamma$的四个陪集：$n$的奇偶性，以及$k = 0$或$1$。
:::

第2章中的两条曲线分别展示这两部分。

- 在$y^2 = x^3 + 1$上，@prop:glaw-e1-z6的六个点构成了$E(\mathbb{Q})$的全部，正如欧拉所证明的。因此$r = 0$，且$E(\mathbb{Q}) \cong \mathbb{Z}/6\mathbb{Z}$。
- 在$y^2 + y = x^3 - x$上，点$P = (0, 0)$具有无限阶。可容许变换$X = 4x$、$Y = 8y + 4$给出$Y^2 = X^3 - 16X + 16$，其系数为整数。它把$7P$映到一个满足$X = -\tfrac{20}{9}$的点。根据纳格尔–卢茨定理（@thm:tors-nagell-lutz），该模型上的有限阶点具有整数坐标。因此$7P$，从而$P$，具有无限阶，于是$r \geq 1$。

尚无已知算法能计算每条曲线的秩。第5章在许多情形下计算了它。

## 证明的思路

证明结合了两个要点。第一个是高度，即一个函数$h : E(\mathbb{Q}) \to \mathbb{R}$，用来衡量点中数值的大小。它具有三个性质：

1. 对每个$M$，高度不超过$M$的点只有有限多个；
2. 对每个固定的$Q$，存在常数$\kappa_Q$，使得对所有$P$都有$h(P + Q) \leq 2h(P) + \kappa_Q$；
3. 存在一个常数$\kappa$，对所有$P$有$h(2P) \geq 4h(P) - \kappa$。

第二个要点是商群$E(\mathbb{Q})/2E(\mathbb{Q})$的有限性。@sec:mord-descent证明这四个事实合起来推出$E(\mathbb{Q})$是有限生成的（@fig:mord-plan）。

::: figure fig:mord-plan {fig=t4-mord-plan width=0.9}
证明计划。高度的三个性质和$E(\mathbb{Q})/2E(\mathbb{Q})$的有限性共同推出下降定理，再由下降定理得到莫德尔定理。每个方框标出了所在的小节。
:::

第一个性质是一个计数结论，下一节将证明它。另外两个是关于加法公式的估计，在@sec:mord-height-lemmas中证明。$E(\mathbb{Q})/2E(\mathbb{Q})$的有限性就是弱莫德尔定理，算术内容主要在这里。

::: check chk:mord-statement
1. 在$y^2 + y = x^3 - x$上，为什么一个无限阶点$P = (0, 0)$就能给出$r \geq 1$？
2. 如果 $E(\mathbb{Q}) \cong \mathbb{Z}^2 \times \mathbb{Z}/2\mathbb{Z}$，$E(\mathbb{Q})/2E(\mathbb{Q})$有多少个元素？
3. 对于群$(\mathbb{Q}, +)$，当$h(p/q) = \log \max(|p|, q)$时，三个高度性质中的哪一个失效？
:::
