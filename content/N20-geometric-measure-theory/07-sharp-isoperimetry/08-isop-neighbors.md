---
title: 定理的变体
---

本节把球换成另一种形状，换成一个近似球的集合，换成一个以上的区域。

## 一个依赖于方向的周长

一个晶体具有平直的面。其表面的单位面积能量取决于面的方向。设$f$是单位球面$S^{n-1}$上的正连续函数。对于满足$P(E) < \infty$的集合，令
$$ P_f(E) = \int_{\partial^*E} f(\nu_E) \, d\mathcal{H}^{n-1} , $$ {#eq:isop-weighted}
并且若$P(E) = \infty$，令$P_f(E) = \infty$。$f$的 **Wulff 形**是
$$ W = \{ x \in \mathbb{R}^n : x \cdot \nu < f(\nu) \ \text{ for all } \nu \in S^{n-1} \} . $$ {#eq:isop-wulff-shape}
它包含$0$，并且是凸的、有界的。它是开集，因为对$x \in W$，$f(\nu) - x \cdot \nu$在球面上的最小值是正的。当$f = 1$时，我们得到单位球和周长。

::: theorem thm:isop-wulff (Wulff 不等式)
设$E \subset \mathbb{R}^n$可测且$|E| < \infty$。则
$$ P_f(E) \ge n \, |W|^{1/n} \, |E|^{(n-1)/n} , $$ {#eq:isop-wulff}
等式对$E = a + rW$成立，其中$a \in \mathbb{R}^n$且$r > 0$。
:::

::: proof
*不等式。* 设$P(E) < \infty$和$h = h_W$。它是线性函数的上确界，在球面上满足$h \le f$，且$0 \le h(y) \le C|y|$。设$v = 1_E * \rho_\varepsilon$。由@eq:fper-structure得$-\nabla v(x) = \int_{\partial^*E} \rho_\varepsilon(x - y) \, \nu_E(y) \, d\mathcal{H}^{n-1}(y)$。线性函数可移入积分，因此
$$ h(-\nabla v(x)) \le \int_{\partial^*E} \rho_\varepsilon(x - y) \, h(\nu_E(y)) \, d\mathcal{H}^{n-1}(y) , \qquad \int h(-\nabla v) \, dx \le \int_{\partial^*E} h(\nu_E) \, d\mathcal{H}^{n-1} \le P_f(E) . $$ {#eq:isop-wulff-mollified}
设$\chi \in C_c^1(\mathbb{R}^n)$满足$0 \le \chi \le 1$，$\chi = 1$在$B(0, R)$上成立，且$|\nabla \chi| \le \frac2R$。则$h(-\nabla (\chi v)) \le h(-\nabla v) + \frac{2C}{R} v$。将$u = \chi v$和$K = W$代入@prop:isop-functions，得
$$ n |W|^{1/n} \, \lVert \chi v \rVert_{n/(n-1)} \le P_f(E) + \tfrac{2C}{R} |E| . $$
令$R \to \infty$，然后用 Fatou 引理得到$\varepsilon \to 0$。

*等式。* 平移保持$P_f$，且$P_f(rW) = r^{n-1} P_f(W)$。因此设$E = W$。由@exr:fper-convex知，$W$的周长有限。设$x \in \partial^*W$。则$x \in \partial W$，因此对所有$\nu$有$x \cdot \nu \le f(\nu)$。因为$x \notin W$，存在$\nu_0$，使$x \cdot \nu_0 = f(\nu_0)$。因此$W$位于半空间$\{ y : y \cdot \nu_0 < x \cdot \nu_0 \}$中。由@thm:fper-degiorgi知，$W$在$x$处的爆破收敛到外法向为$\nu_W(x)$的半空间。它位于$\{ y : y \cdot \nu_0 \le 0 \}$中，因此$\nu_W(x) = \nu_0$。故在$\partial^*W$上有$x \cdot \nu_W(x) = f(\nu_W(x))$。在$X(x) = x$下应用 Gauss-Green 公式得到$n |W| = P_f(W)$，这正是在等号成立时的@eq:isop-wulff。
:::

::: example ex:isop-wulff (一个正方晶体)
设$n = 2$，且$f(\nu) = |\nu_1| + |\nu_2|$。对所有$\nu$有$x \cdot \nu < |\nu_1| + |\nu_2|$，意味着$|x_1| < 1$和$|x_2| < 1$。因此$W = (-1, 1)^2$，它的四条边各满足$f = 1$和$P_f(W) = 8$。面积相同的圆盘$4$的半径为$r = \frac{2}{\sqrt\pi}$，
$$ P_f = r \int_0^{2\pi} \big( |\cos \theta| + |\sin \theta| \big) \, d\theta = 8r = \frac{16}{\sqrt\pi} = 9.027 . $$
对这个权重，正方形比圆盘更好。
:::

@fig:isop-wulff展示了这个权重和另外两个权重及其 Wulff 形。

::: figure fig:isop-wulff {fig=n20-isop-wulff width=0.95}
三个权重及其 Wulff 形。外曲线在方向$\nu$上距中心为$f(\nu)$。(a) $f = |\nu_1| + |\nu_2|$。(b) $f = \max(|\nu_1|, |\nu_2|)$。(c) $f = 1 + 0.3 \cos 4\theta$。
:::

在 (c) 中，$W$的四个角在$f$大的方向上不接触外曲线。具有这种法向的面代价太高，所以晶体没有这样的面。

## 近似球

设$0 < |E| < \infty$。假设$P(E)$只比体积相同的球$B$的周长大一点。$E$接近球吗？我们度量
$$ \delta(E) = \frac{P(E)}{P(B)} - 1 , \qquad \alpha(E) = \inf_{x \in \mathbb{R}^n} \frac{|E \Delta (x + B)|}{|B|} . $$ {#eq:isop-deficit}
Fusco、Maggi 和 Pratelli 证明了存在常数$C(n)$，使
$$ \alpha(E)^2 \le C(n) \, \delta(E) \qquad \text{for all measurable } E \text{ with } 0 < |E| < \infty $$ {#eq:isop-quantitative}
[@fuscomaggipratelli2008]。另一种证明把 Knothe 映射换成最优传输中的 Brenier 映射，且也适用于$P_f$[@figallimaggipratelli2010]。指数$2$是最好的。半轴为$e^s$和$e^{-s}$的椭圆说明了这一点：当$s$很小时，$\delta \approx \frac34 s^2$，且它与单位圆盘的差面积为$\approx 4s$。@exr:isop-fuglede沿用 Fuglede[@fuglede1989]，证明了圆盘附近的平面集合有这种形式的估计。

## 几个区域

两个相遇的肥皂泡共享一堵壁。这比两个分开的球的面积小。*标准双泡*有三块球面片，或在平面中是三段弧。它们在钝角$120°$处相交，见@exr:isop-double-bubble。若外层两片的半径为$r_1 \le r_2$，壁的半径为$r_3$，则
$$ \frac{1}{r_1} = \frac{1}{r_2} + \frac{1}{r_3} , $$ {#eq:isop-bubble-radii}
若壁是平的，则$r_3 = \infty$。@fig:isop-bubble显示其中两个标准双泡。

::: figure fig:isop-bubble {fig=n20-isop-bubble width=0.8}
平面中的标准双泡。(a) 面积相等：壁是线段。(b) 左侧区域的面积是右侧区域的四倍。壁弯向较大的区域。两幅图中两个角处的所有角都是$120°$。
:::

- Hutchings、Morgan、Ritoré 和 Ros 证明了，在$\mathbb{R}^3$中，标准双泡是围出两个给定体积并使它们分离的最小面积方式[@hutchings2002]。
- Milman 和 Neeman 证明：对于$\mathbb{R}^n$和球面$S^n$，当$n \ge 2$时，两个区域的最优形状是标准气泡；当$n \ge 3$时是三个区域；当$n \ge 4$时是四个区域[@milmanneeman2025]。各区域的体积可以任意。
- 对于平面中无数个面积相等的区域，正六边形是最优的。哈莱证明了蜂巢猜想：将平面划分为面积相等的区域时，其平均周长不小于正六边形的周长 [@hales2001]。

::: check chk:isop-neighbors
1. 常重$f = 2$的 Wulff 形状是什么？对于$n = 2$，$P_f(W)$是什么？
2. 在@thm:isop-wulff的证明中，为何使用了$W$的凸性？
3. 平面内两个面积相等的区域构成标准双泡。@eq:isop-bubble-radii对中间壁作了什么说明？
:::
