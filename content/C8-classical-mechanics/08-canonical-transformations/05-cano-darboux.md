---
title: 达布定理
---

在余切丛中，自然坐标是标准的。像带面积形式的球面这样的辛流形，给出时并没有这样的坐标。这样的坐标存在吗？

## 在一点处

在一点处，这个问题是线性代数。由@thm:form-symplectic-basis，带有非退化形式$\omega_z$的空间$T_zN$有辛基$e_1, \dots, e_n, f_1, \dots, f_n$，满足
$$ \omega_z(e_i, e_j) = 0 , \qquad \omega_z(f_i, f_j) = 0 , \qquad \omega_z(e_i, f_j) = \delta_{ij} . $$
@alg:form-symplectic-basis可以算出一组。设一个向量的坐标为$(q, p)$，则$w = \sum(q^ie_i + p_if_i)$。在这些坐标中，$\omega_z = \sum dq^i \wedge dp_i$。特别地，在$\mathbb{R}^{2n}$上系数为常数的形式有线性标准坐标。对于系数变化的形式，在$z$处适配的坐标图，一般在$z$附近的其他点处不适配。

## 在平面中

::: proposition prop:cano-darboux-planar (面积形式的规范坐标)
设$f$是在开集$U \subseteq \mathbb{R}^2$上光滑且无零点的函数，且设$\sigma = f\,dx \wedge dy$。设开矩形$R = (x_0 - a, x_0 + a) \times (y_0 - b, y_0 + b)$位于$U$内。则
$$ X = x , \qquad Y(x, y) = \int_{y_0}^yf(x, s)\,ds $$ {#eq:cano-darboux-planar}
$R$上的标准坐标：映射$(X, Y)$是$R$到某个开集上的微分同胚，且$dX \wedge dY = \sigma$。
:::

::: lean prop:cano-darboux-planar
:::

你将在@exr:cano-darboux-planar中证明这一点。积分保留在$R$中，这就是我们采用矩形的原因。在一般的$U$中，从$(x, y_0)$到$(x, y)$的竖直线段可能离开$U$。

::: example ex:cano-darboux-planar (以条形区域计的等面积分割)
设平面上$f = 1 + x^2 + y^2$，且$y_0 = 0$。则$Y = (1 + x^2)y + \frac13y^3$。在@fig:cano-darboux-planar中，曲线$Y = \text{const}$画在$x$和$y$所构成的平面中。它们与直线$x = \text{const}$一起，把平面分成面积相同的区域，每块的$\sigma$-面积都是$\frac14$。在$X$和$Y$所构成的平面中，这些区域是相等的正方形。
:::

::: figure fig:cano-darboux-planar {fig=c8-cano-darboux-planar width=0.95}
$\sigma = (1 + x^2 + y^2)\,dx \wedge dy$的标准坐标。（a）直线$x = \text{const}$和曲线$Y = \text{const}$，以及取值的间距$\frac12$。（b）在坐标$X$和$Y$中的同一网格。阴影单元格在（a）中的$\sigma$-面积为$\frac14$，在（b）中的通常面积为$\frac14$。
:::

::: example ex:cano-sphere (球体上的高度)
在单位球面上，用经度$\varphi$和纬度$\beta$，其中$\lvert\beta\rvert < \pi/2$。外法向的面积形式是$\cos\beta\,d\varphi \wedge d\beta$。取$y_0 = 0$得到$Y = \sin\beta$，即高度$z$。因此$\sigma = d\varphi \wedge dz$，经度和高度在远离两极和一条子午线的区域是标准坐标。它们保持面积：两个高度之间的带状区域，面积等于高度差乘以$2\pi$。
:::

## 一般定理

::: theorem thm:cano-darboux (达布定理) {lean="none: Mathlib does not have the theorem of Darboux, and the book gives only the idea of the proof here"}
设 $\omega$ 是流形 $N$ 上的一个闭合非退化的 $2$-形式，其维度为 $2n$。则 $N$ 中每一点都有一个邻域，该邻域具有规范坐标，即一个带有 $\omega = \sum_i dq^i \wedge dp_i$ 的坐标系。
:::

我们像 G4 在@sec:dfm-symplectic中那样陈述这个定理，完整证明留给 G16。证明见 [@arnold1989, §43] 和 [@lee2013, 第 22 章]。莫泽的想法很短。选一个坐标图，使该点为$0$，且$0$处的$\omega$具有标准形式$\omega_0 = \sum dq^i \wedge dp_i$，并把它按常系数延拓。用$\omega_t = \omega_0 + t(\omega - \omega_0)$把两个形式连起来。在$0$附近，所有满足$0 \le t \le 1$的$\omega_t$都是非退化的。由庞加莱引理（@thm:drc-poincare-lemma），$\omega - \omega_0 = d\alpha$，并且可以在点$0$处取$\alpha = 0$。设向量场$Z_t$由$i_{Z_t}\omega_t = -\alpha$给出。这些场的流在$0$附近把$\omega_0$变成$\omega$，因为$t$中$\omega_t$的变化与$Z_t$方向的变化相抵消。你将在@exr:cano-moser中补全这些步骤。

对$\omega$的两个假设都是必要的。如果每一点附近都有$\omega = \sum dq^i \wedge dp_i$，那么$\omega$是闭的且非退化的。

这个定理有一处出人意料。黎曼度量有曲率，一般不存在使它在一点附近等于平坦度量的坐标图。辛形式没有这样的局部不变量。在一点附近，所有同维数的辛流形看起来都一样。它们之间的差别只能在大范围上出现，例如总容积的大小。

::: check chk:cano-darboux
1. 求$r\,dr \wedge d\theta$在$r > 0$、$\lvert\theta\rvert < \pi$上的标准坐标$(X, Y)$，使$X = r$。再求一组标准坐标，使$Y = \theta$。
2. 设 $\sigma = (1 + y^2)\,dx \wedge dy$。由 @prop:cano-darboux-planar 用 $y_0 = 0$ 求 $(X, Y)$。
3. 在$\mathbb{R}^4$上，令$\sigma = (1 + (q^2)^2)\,dq^1 \wedge dp_1 + dq^2 \wedge dp_2$。为什么@thm:cano-darboux不适用？
:::
