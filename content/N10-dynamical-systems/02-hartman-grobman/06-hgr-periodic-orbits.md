---
title: 双曲周期轨道
---

@sec:orb-flows-maps将流的一个周期轨道转化为其庞加莱映射的一个不动点。本节定义此类轨道何时为双曲的，将其定义与N4的Floquet特征值联系起来，并将Hartman-Grobman定理应用于庞加莱映射。

## 映射的周期点

设$p$是映射$f$的周期点，其最小周期为$k$。@sec:hgr-hyperbolic指出，周期轨道$p_j = f^j(p)$在各点处的导数$Df^k(p_j)$是按循环次序由相同因子$Df(p_i)$相乘得到的。两个同阶方阵的乘积$XY$和$YX$具有相同的特征多项式，因此这些导数都具有相同的特征值，双曲性于是成为整个周期轨道的性质。这些因子本身不必以同样的方式具有双曲性，如本节末尾第一个问题所示。

## 流的周期轨道

设$\Gamma$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的周期轨道，周期为$T > 0$，经过$\mathbf{p}$，$\mathbf{f}$为$C^1$类。由@thm:dep-differentiable可知，$Y(t) = D\varphi_t(\mathbf{p})$满足变分方程
$$ Y' = D\mathbf{f}(\varphi_t(\mathbf{p})) \, Y , \qquad Y(0) = I , $$
系数以$T$为周期的线性系统。它的单值矩阵（@def:lvar-monodromy）是$D\varphi_T(\mathbf{p})$。$\Gamma$的 Floquet 乘子是这个矩阵的特征值。

::: proposition prop:hgr-cycle-multipliers (周期轨道的乘子)
在此设定中，设$P$为经过$\mathbf{p}$的截面$\Sigma$上的庞加莱映射，如@thm:orb-poincare-map所示。则$D\varphi_T(\mathbf{p}) \, \mathbf{f}(\mathbf{p}) = \mathbf{f}(\mathbf{p})$，且
$$ \det \big( \mu I - D\varphi_T(\mathbf{p}) \big) = (\mu - 1) \det \big( \mu I - DP(\mathbf{p}) \big) . $$ {#eq:hgr-cycle-char}
因此，$\Gamma$的 Floquet 乘子是$1$，再加上$DP(\mathbf{p})$的特征值。
:::

::: proof
对$\varphi_T(\varphi_t(\mathbf{p})) = \varphi_t(\mathbf{p})$在$t$中关于$t = 0$求导；链式法则给出$D\varphi_T(\mathbf{p}) \mathbf{f}(\mathbf{p}) = \mathbf{f}(\mathbf{p})$。设$W$为平行于$\Sigma$的超平面$\{ \mathbf{w} : \mathbf{n} \cdot \mathbf{w} = 0 \}$，因此$\mathbb{R}^n = \mathbb{R} \mathbf{f}(\mathbf{p}) \oplus W$。对于$\mathbf{w} \in W$，对$P(\mathbf{x}) = \varphi_{\tau(\mathbf{x})}(\mathbf{x})$在$\mathbf{p}$处求导得到
$$ DP(\mathbf{p}) \mathbf{w} = D\varphi_T(\mathbf{p}) \mathbf{w} + \big( D\tau(\mathbf{p}) \mathbf{w} \big) \, \mathbf{f}(\mathbf{p}) . $$
所以$D\varphi_T(\mathbf{p}) \mathbf{w} = DP(\mathbf{p}) \mathbf{w} - (D\tau(\mathbf{p}) \mathbf{w}) \mathbf{f}(\mathbf{p})$，其中$DP(\mathbf{p}) \mathbf{w} \in W$。在以$\mathbf{f}(\mathbf{p})$和$W$的一组基构成的基下，$D\varphi_T(\mathbf{p})$的矩阵是分块上三角矩阵，对角块为$1$和$DP(\mathbf{p})$。它的特征多项式是这两个块的特征多项式的乘积。
:::

::: definition def:hgr-hyperbolic-cycle (双曲周期轨道)
若一个$C^1$流的周期轨道$\Gamma$除平凡乘子外的 Floquet 乘子都不在单位圆上，则称它为一个**双曲周期轨道**。等价地，$\Gamma$上的每个点$\mathbf{p}$都是$\mathbf{p}$处 Poincaré 映射的双曲不动点。
:::

平凡乘子$1$属于轨道方向：沿$\Gamma$移开的点，位移量保持不变。它永远无法去掉，因此定义中不考虑它。由@eq:hgr-cycle-char可知，这个条件与截面无关，因为等式左边不依赖于截面。它也不依赖于$\Gamma$上的点$\mathbf{p}$，因为$D\varphi_T$在$\Gamma$的任意两点处都是相似矩阵。

在平面中只有一个非平凡乘子，且@eq:hgr-cycle-char与@eq:lvar-det-m联立可得到@eq:pbt-multiplier：两个乘子的乘积是$\exp \int_0^T \operatorname{div} \mathbf{f}(\gamma(t)) \, dt$，其中一个是$1$。当这个积分不为$0$时，平面周期轨道是双曲的。

::: example ex:hgr-saddle-cycle (空间中的鞍点循环)
在柱坐标$(r, \theta, z)$中考虑
$$ r' = 0.1 \, r (1 - r^2), \qquad \theta' = 1, \qquad z' = 0.1 \, z . $$ {#eq:hgr-saddle-cycle}
圆周$r = 1$、$z = 0$是一个周期为$T = 2\pi$的周期轨道。在截面$\theta = 0$上，Poincaré 映射是$P(r, z) = (R(r), \, e^{0.2\pi} z)$，其中$R$是$r' = 0.1 r (1 - r^2)$的时间$2\pi$映射。$0.1 r(1 - r^2)$在$r = 1$处的导数是$-0.2$，所以$R'(1) = e^{-0.4\pi} = 0.2846$。乘子为$1$、$0.2846$和$e^{0.2\pi} = 1.8745$，该轨道是鞍型的双曲轨道。平面$z = 0$中的解趋向于该轨道，柱面$r = 1$上的解则在$t \to -\infty$时趋向于它（@fig:hgr-cycle）。
:::

::: figure fig:hgr-cycle {fig=n10-hgr-cycle panels=2 width=1.0}
@eq:hgr-saddle-cycle的鞍型周期轨道。(a) 空间中：周期轨道（醒目显示），平面$z = 0$中两条螺旋趋近于它的解，以及柱面$r = 1$上两条离开它的解。(b) 截面$\theta = 0$上的 Poincaré 映射，使用坐标$(r, z)$，以及$P$在其鞍点$(1, 0)$附近的轨道。乘子为$0.2846$和$1.8745$。
:::

将@thm:hgr-hartman-grobman应用于 Poincaré 映射，可以描述双曲周期轨道附近的解。映射$P$在$\mathbf{p}$附近与$DP(\mathbf{p})$共轭，因此邻近解的穿越方式与线性映射的情形相同。当所有非平凡乘子都在单位圆内时，每个邻近解都趋向$\Gamma$。当一些乘子在单位圆内、一些在圆外时，如@ex:hgr-saddle-cycle所示，趋向$\Gamma$的解构成一个低维集合。

::: check chk:hgr-periodic-orbits
1. 平面映射有一个$2$-周期轨道$\{p_0, p_1\}$，其中$Df(p_0) = \operatorname{diag}(2, \frac14)$，$Df(p_1) = \operatorname{diag}(\frac13, 3)$。这个周期轨道是双曲的吗？
2. 把@eq:hgr-saddle-cycle改为$z' = -0.1 z$。乘子是什么？这是哪一类周期轨道？
3. 一个流的周期轨道总是具有乘子$1$，而一个映射的周期点却不一定具有。
:::
