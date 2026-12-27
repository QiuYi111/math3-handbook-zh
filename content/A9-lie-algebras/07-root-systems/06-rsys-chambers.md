---
title: 韦伊室
---

不同的正则向量可以给出相同的基。现在我们来看这究竟在什么时候发生。

## 镜面之间的区域

对$\alpha \in \Phi$，设$P_\alpha = \{v \in E : (v, \alpha) = 0\}$是$s_\alpha$的镜面。它是$E$的一个超平面，并且$P_{-\alpha} = P_\alpha$。一个向量是正则的，当且仅当它不在任何$P_\alpha$上。

::: definition def:rsys-chamber (韦伊室) {lean="none: Mathlib has no Weyl chambers for root systems"}
两个正则向量$\gamma, \gamma' \in E$若在所有反射镜的同侧，则当$(\gamma, \alpha)$和$(\gamma', \alpha)$对每一个$\alpha \in \Phi$具有相同符号时成立。这是正则向量上的一个等价关系，其等价类称为$\Phi$的**韦伊室**。
:::

这些室是$E$去掉超平面$P_\alpha$之后的连通部分。事实上，如果$\gamma$和$\gamma'$在同一个室中，那么对$0 \leq t \leq 1$，数$((1 - t)\gamma + t\gamma', \alpha)$与$(\gamma, \alpha)$符号相同。所以从$\gamma$到$\gamma'$的线段还在这个室中。如果它们在不同的室中，那么对某个$\alpha$，数$(\gamma, \alpha)$和$(\gamma', \alpha)$符号不同。在从$\gamma$到$\gamma'$的连续路径上，与$\alpha$的内积是连续的，所以它在某处为$0$。因此这条路径与$P_\alpha$相交。

## 室与基

对基$\Delta$，令
$$ C(\Delta) = \{v \in E : (v, \alpha) > 0 \text{ for all } \alpha \in \Delta\} . $$ {#eq:rsys-fundamental}

::: proposition prop:rsys-chambers-bases (室与基) {lean="none: needs Weyl chambers, which Mathlib does not have"}
设$\Phi$是$E$中的根系。

1. 如果$\gamma$和$\gamma'$在同一个韦伊室中，那么$\Delta(\gamma) = \Delta(\gamma')$。
2. 对每一个基$\Delta$，集合$C(\Delta)$都是一个韦伊室。
3. 映射$C \mapsto \Delta(\gamma)$，其中$\gamma \in C$，与映射$\Delta \mapsto C(\Delta)$互为逆映射。所以它们给出了韦伊室与$\Phi$的基之间的一一对应。
:::

::: proof
1. 按定义，数$(\gamma, \alpha)$和$(\gamma', \alpha)$具有相同的符号。所以$\Phi^+(\gamma) = \Phi^+(\gamma')$，不可分解元素也相同。

2. 由@thm:rsys-base-exists可知，存在正则的$\gamma$，使得$\Delta = \Delta(\gamma)$，$\Phi^+ = \Phi^+(\gamma)$。我们来证明$C(\Delta)$是$\gamma$的室。设$v \in C(\Delta)$。每个正根都是$\Delta$的组合，系数为$\geq 0$，且不全为$0$，所以对所有$\beta \in \Phi^+$都有$(v, \beta) > 0$，对所有$\beta \in \Phi^-$都有$(v, \beta) < 0$。所以$v$是正则的，并且在$\gamma$的室中。反过来，设$v$在$\gamma$的室中。对$\alpha \in \Delta$，我们有$(\gamma, \alpha) > 0$，所以$(v, \alpha) > 0$。因此$v \in C(\Delta)$。

3. 由第1部分可知，第一个映射与$\gamma \in C$的选择无关。设$C$是一个室，$\gamma \in C$，$\Delta = \Delta(\gamma)$。由第2部分的证明，$C(\Delta)$是$\gamma$的室，也就是$C$。现在设$\Delta$是一个基。在第2部分的证明中，我们找到了$\gamma \in C(\Delta)$，使得$\Delta(\gamma) = \Delta$。所以第一个映射把$C(\Delta)$映回$\Delta$。
:::

如果我们固定一个基$\Delta$，那么$C(\Delta)$是$\Delta$的基本室（@fig:rsys-chambers-a2）。它是$\ell$个严格不等式的解集，每个单根对应一个不等式。其他正根不会给出新的条件。每个正根都是单根的组合，系数为$\geq 0$，所以当单根与$v$的内积都为正时，它的内积也为正。

::: figure fig:rsys-chambers-a2 {fig=a9-rsys-chambers-a2 width=0.58}
$A_2$的六个韦伊室。基$\alpha_1, \alpha_2$的基本室涂有阴影。它的边界位于$\alpha_1$和$\alpha_2$的镜面上，根$\alpha_1 + \alpha_2$指向它的中线方向。
:::

::: example ex:rsys-a2-sectors (六个扇区和六组基)
在@fig:rsys-chambers-a2中，根$\alpha_1$的方向是$0^\circ$，根$\alpha_2$的方向是$120^\circ$。镜面的方向是$30^\circ$、$90^\circ$和$150^\circ$。所以每个扇区的中线都沿着一个根的方向，我们把这条根取为$\gamma$。正根是$\gamma$及其两个相邻的根，而$\gamma$是它们的和。所以这两个相邻的根组成基。

| 中线 | $\gamma$ | 基$\Delta(\gamma)$ |
| --- | --- | --- |
| $60^\circ$ | $\alpha_1 + \alpha_2$ | $\alpha_1$, $\alpha_2$ |
| $120^\circ$ | $\alpha_2$ | $\alpha_1 + \alpha_2$, $-\alpha_1$ |
| $180^\circ$ | $-\alpha_1$ | $\alpha_2$, $-\alpha_1 - \alpha_2$ |
| $240^\circ$ | $-\alpha_1 - \alpha_2$ | $-\alpha_1$, $-\alpha_2$ |
| $300^\circ$ | $-\alpha_2$ | $-\alpha_1 - \alpha_2$, $\alpha_1$ |
| $0^\circ$ | $\alpha_1$ | $-\alpha_2$, $\alpha_1 + \alpha_2$ |

从一行到下一行，我们穿过一个镜面。这个镜面对应的单根改变符号。
:::

::: example ex:rsys-chambers-rank-two (平面中的室)
$R_m$的$2m$个根有$m$个镜面，通过$0$的$m$条直线把平面分成$2m$个扇形区域。所以$A_1 \times A_1$有$4$个室，$A_2$有$6$个，$B_2$有$8$个，$G_2$有$12$个（@fig:rsys-chambers-g2）。这些镜面的方向（整体旋转一个角度后）都是$180^\circ/m$的倍数，所以每个扇形区域的角是$180^\circ/m$。由@prop:rsys-chambers-bases可知，这些数也是基的个数。
:::

::: figure fig:rsys-chambers-g2 {fig=a9-rsys-chambers-g2 width=0.62}
$G_2$的十二个韦伊室位于它的六个镜面之间，每个室的角为$30^\circ$。$\alpha_1, \alpha_2$的基本室涂了阴影。
:::

在秩$2$时，室的个数和根的个数一样多。这是平面上的巧合。考虑$A_3$，即$\mathfrak{sl}_4$的根系。它的$12$个根是$\mathbb{R}^4$中坐标和为$0$的向量（第7.9节），形如$\varepsilon_i - \varepsilon_j$。它有$24$个室。$\varepsilon_i - \varepsilon_j$的镜面由$v_i = v_j$给出。所以一个室是坐标顺序固定的向量集合，比如$v_2 > v_4 > v_1 > v_3$，共有$4! = 24$种顺序。每种坐标顺序在这个空间中都能实现，因为我们可以减去平均值。

## 镜面把室移到别处

反射$s_\alpha$（其中$\alpha \in \Phi$）保持内积，并把$\Phi$映到$\Phi$。所以它把正则向量映到正则向量。它也把整个室映到整个室：如果$\gamma$和$\gamma'$对所有根都有相同的符号，那么$(s_\alpha\gamma, \beta) = (\gamma, s_\alpha\beta)$和$(s_\alpha\gamma', \beta) = (\gamma', s_\alpha\beta)$对每个根$\beta$都有相同的符号。所以$s_\alpha$把每个室映到某个室。由于$s_\alpha^2 = 1$，它把该室映到自身。同样，当$\Delta$是基时，$s_\alpha(\Delta)$也是基。

在@fig:rsys-chambers-a2中，镜面把基本室依次移到全部六个室。这在每个根系中都成立吗？我们能这样数室的个数吗？第8章用反射生成的群回答了这两个问题，并解释了数$6$、$8$、$12$和$24$。

::: check chk:rsys-chambers
1. 对于以$\varepsilon_1 - \varepsilon_2$、$\varepsilon_2$为基的$B_2$，用不等式描述基本室，并把它画出来。
2. $A_2$的哪个基属于与基本室相对的室？
3. 一个秩为$1$的根系有多少个室？
:::
