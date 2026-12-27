---
title: 零测度的集合
---

我们想对一个圆盘、一个三角形或一条曲线下的区域积分，而这些都不是盒子。计划是把区域$D$放入盒子$Q$中，并在$D$之外令$f$取值为0。新函数在$D$的边界上发生跳跃，因此不连续，@thm:continuous-integrable-box不适用。下面我们说明，当发生跳跃的集合按如下意义很小时，这些跳跃不会造成影响。

::: definition def:content-zero (零测度)
如果对每个$\varepsilon > 0$，都存在有限个盒子$B_1, \dots, B_k$满足（下列条件），则称集合$Z \subseteq \mathbb{R}^n$具有**零测度**。
$$ Z \subseteq B_1 \cup \dots \cup B_k \qquad \text{and} \qquad v(B_1) + \dots + v(B_k) < \varepsilon . $$
:::

::: lean def:content-zero
:::

一个点$\mathbb{R}^n$具有零测度：它位于一个边长为$s$的立方体中，当$s$很小时，有$s^n < \varepsilon$。所以每个有限集都具有零测度。零测度集合的子集具有零测度。有限个零测度集合的并具有零测度：用总体积小于$\varepsilon/m$的盒子覆盖第$j$个集合，其中$m$是集合的个数。$\mathbb{R}^2$中平行于坐标轴的线段具有零测度，因为它位于一个薄矩形中。同样，盒子的每个面具有零测度，所以盒子的边界具有零测度。

在定义中，我们可以要求$Z$位于各盒子内部的并集中。事实上，把每个$B_j$替换为一个中心相同、边长稍长的盒子，其体积小于$2 v(B_j)$。新盒子的总体积小于$2\varepsilon$，且它们的内部覆盖$Z$。

## 图像具有零测度

平面上的曲线是主要的例子。@fig:mult-content-zero说明了如何用细长的矩形覆盖一个图像。

::: figure fig:mult-content-zero {fig=n2-content-zero width=0.45}
$f(x) = x^2$在$[0, 1]$上的图像，用8个矩形覆盖。在$[\frac{k-1}{8}, \frac{k}{8}]$这一段上，矩形从$f$在该段上的最小值延伸到最大值。各矩形的高度之和为$f(1) - f(0) = 1$，所以总面积为$\frac18$。分成$n$段时，总面积为$\frac1n$。
:::

::: proposition prop:content-zero-graph (图像具有零测度) {lean="none: the proof needs a partition of the box into small boxes, and it is long"}
设$K$是$\mathbb{R}^{n-1}$中的一个盒子，$\varphi \colon K \to \mathbb{R}$连续。那么其图像
$$ \Gamma = \{ (\mathbf{x}, \varphi(\mathbf{x})) : \mathbf{x} \in K \} \subseteq \mathbb{R}^n $$
具有零测度。
:::

::: proof
设$\varepsilon > 0$。函数$\varphi$在紧集$K$上连续，所以由@thm:continuous-integrable-box可知，存在$K$的一个划分$P$，满足$U(\varphi, P) - L(\varphi, P) < \varepsilon$。对于$P$的每个子盒$S$，$S$上方的那部分图像位于一个盒子中，
$$ S \times [m_S(\varphi), M_S(\varphi)] \subseteq \mathbb{R}^n , $$
体积为$\big( M_S(\varphi) - m_S(\varphi) \big) v(S)$。若$m_S(\varphi) = M_S(\varphi)$，则使用边长为$[m_S, m_S + \eta]$的较小$\eta > 0$代替。这些盒子覆盖$\Gamma$，其总体积为$U(\varphi, P) - L(\varphi, P) < \varepsilon$，再加上至多$\eta \, v(K)$。
:::

同样地，对其他坐标上的图像也成立，例如平面上的$x = \psi(y)$。所以圆$x^2 + y^2 = 1$具有零测度：它是$\pm\sqrt{1 - x^2}$在$[-1, 1]$上的两个图像的并。更一般地，每个由有限个连续函数图像组成的曲线都具有零测度，$\mathbb{R}^3$中由有限个图像组成的每个曲面也具有零测度。

## 有跳跃的可积函数

::: theorem thm:mult-integrable-content-zero (在零测度集合上的不连续点) {lean="none: the statement uses integrability by lower and upper sums, which this library has not defined yet"}
设$Q$是一个盒子，$f \colon Q \to \mathbb{R}$有界。假设$Q$中$f$不连续的点构成零测度集合$Z$。那么$f$在$Q$上可积。
:::

::: proof
设$|f| \le M$在$Q$上，并设$\varepsilon > 0$。用总体积小于$\varepsilon$的盒子$B_1, \dots, B_k$覆盖$Z$，使得$Z$位于它们内部的并集$V$中。集合$K = Q \setminus V$是闭且有界的，所以是紧的。函数$f$在$K$的每一点都连续，所以它在$K$上的限制也连续，由@thm:uniform-continuity-rn可知它一致连续。选取$\delta > 0$，使得当$\mathbf{x}, \mathbf{y}$在$K$中且$\lVert \mathbf{x} - \mathbf{y} \rVert < \delta$时，有$|f(\mathbf{x}) - f(\mathbf{y})| < \varepsilon$。

设$P$是$Q$的划分，各子盒的直径小于$\delta$。此外，让它在$Q$每一侧的划分点包含位于$Q$该侧的每个盒子$B_j$的边的端点。取$P$的一个子盒$R$。由于这些选定的点，$R$要么位于某个$B_j$内，要么其内部与任何$B_j$都不相交，此时$R$位于$K$中。第一类子盒的总体积至多为$v(B_1) + \dots + v(B_k) < \varepsilon$，并且在每个这样的子盒上都有$M_R(f) - m_R(f) \le 2M$。在第二类子盒的每一个上，都有$M_R(f) - m_R(f) \le \varepsilon$，正如@thm:continuous-integrable-box的证明中那样。因此
$$ U(f, P) - L(f, P) \le 2M\varepsilon + \varepsilon \, v(Q) . $$
这个值可以任意小，所以由@prop:mult-riemann-criterion可知$f$可积。
:::

同一个划分还证明了我们需要的另一个事实。若$f$有界，且在零测度集合$Z$之外有$f = 0$，则$f$可积且$\int_Q f = 0$。事实上，第二类子盒位于$Q \setminus V$中，所以不与$Z$相交，且在它上面$f$。因此$|L(f, P)|$和$|U(f, P)|$至多为$M\varepsilon$。

## 区域上的积分

::: definition def:jordan-measurable (乔丹可测集)
一个有界集合$D \subseteq \mathbb{R}^n$是**乔丹可测的**，如果它的边界$\partial D$（@def:boundary）具有零测度。
:::

::: lean def:jordan-measurable
:::

由@prop:content-zero-graph可知，圆盘、三角形、多边形以及两个连续函数图像之间的区域都是乔丹可测的。

::: definition def:integral-over-region (区域上的积分)
设$D \subseteq \mathbb{R}^n$是乔丹可测的，$f \colon D \to \mathbb{R}$有界。选取包含$D$的盒子$Q$，令$f_D \colon Q \to \mathbb{R}$在$D$上等于$f$，在$Q \setminus D$上等于0。若$f_D$在$Q$上可积，则$f$在$D$上可积，且
$$ \int_D f = \int_Q f_D . $$
$D$的体积是$v(D) = \int_D 1$。在$\mathbb{R}^2$中，我们也称它为$D$的面积。
:::

::: lean def:integral-over-region
:::

这个积分与盒子的选取无关。如果$Q \subseteq Q'$是两个都包含$D$的盒子，取$Q'$的一个划分，使$Q$是它的一个子盒。函数$f_D$在所有其他子盒上为0，所以由@thm:mult-integral-properties的第5部分可知，在$Q$上和在$Q'$上的积分相同。对于一般的两个盒子，把它们都与一个同时包含两者的盒子比较。

::: proposition prop:mult-continuous-region (区域上的连续函数)
设$D$是乔丹可测的，$f$在$D$上有界，并且在$D$的每个内点处连续。则$f$在$D$上可积。特别地，$v(D)$有定义。
:::

::: proof
设$\mathbf{a}$是$Q$的一点。如果$\mathbf{a}$是$D$的内点，则$f_D = f$在以$\mathbf{a}$为中心的一个球上成立，因此$f_D$在$\mathbf{a}$处连续。如果$\mathbf{a}$不在$D$的闭包中，则$f_D = 0$在以$\mathbf{a}$为中心的一个球上成立，因此$f_D$在那里也连续。$Q$的其余点位于$\partial D$的内容量为零。现在应用@thm:mult-integrable-content-zero.
:::

::: lean prop:mult-continuous-region
:::

::: proposition prop:volume-additive (区域上的可加性)
设$D_1$和$D_2$是乔丹可测的，并假设$D_1 \cap D_2$具有零测度。则$D_1 \cup D_2$是乔丹可测的。若$f$在$D_1 \cup D_2$上有界，并且在$D_1$上和在$D_2$上都可积，则
$$ \int_{D_1 \cup D_2} f = \int_{D_1} f + \int_{D_2} f . $$
特别地，$v(D_1 \cup D_2) = v(D_1) + v(D_2)$。
:::

::: proof
的每个边界点$D_1 \cup D_2$是$D_1$或$D_2$的边界点，所以$\partial(D_1 \cup D_2)$属于$\partial D_1 \cup \partial D_2$，而后者测度为零。设$D = D_1 \cup D_2$。在包含$Q$的盒子$D$,
$$ f_D = f_{D_1} + f_{D_2} - f_{D_1 \cap D_2} . $$
最后一个函数有界且在$D_1 \cap D_2$之外为零，这是一个内容为零的集合。由@thm:mult-integrable-content-zero后的注记可知，该函数可积且积分值为0。该规则由@thm:mult-integral-properties的第一部分得出。
:::

::: lean prop:volume-additive
:::

所以，两个只沿一条曲线相交的区域，其面积相加，这与预期一致。沿对角线剪开一个正方形，得到两个三角形，每个三角形的面积都是原正方形面积的一半。

::: pitfall pit:mult-not-jordan
并非每个有界集合都是乔丹可测的。设$D$为$[0, 1]^2$中两个坐标均为有理数的点构成的集合。$[0, 1]^2$的每个点都是$D$的边界点，所以$\partial D = [0, 1]^2$，其面积为 1，但内容不是 0。函数$1_D$为@pit:mult-bounded-needed的函数，它不可积，所以$D$在本章意义下没有面积。
:::

::: remark rem:mult-measure-zero (零测集)
集合$Z$测度为零，如果对每个$\varepsilon > 0$，都存在可数多个盒子$B_1, B_2, \dots$覆盖$Z$，并且$\sum_j v(B_j) < \varepsilon$。集合$[0, 1]$中的有理数测度为零：把它们列为$q_1, q_2, \dots$，并用长度为$\varepsilon / 2^{j+1}$的区间覆盖每个$q_j$。但它内容不为零。有限个闭区间之并是闭集，所以如果它包含$[0, 1]$中的所有有理数，它就包含$[0, 1]$中的所有点，并且各区间长度之和至少为 1。由@thm:heine-borel和@rem:top-open-covers可知，测度为零的紧集内容为零。勒贝格证明了：盒子上的有界函数可积，当且仅当其间断点构成测度为零的集合。@thm:mult-integrable-content-zero是这一判别准则中我们所需的一半。
:::

::: check chk:mult-content
1. 证明以$(0, 0)$、$(1, 0)$和$(0, 1)$为顶点的三角形的边界内容为零。
2. 设$D = \{(x, y) : x^2 + y^2 \le 1\}$，并设当$x^2 + y^2 < 1$且$f(x, y) = 5$在圆上时$f(x, y) = 1$。$f$在$D$上可积吗？把值改为 5 会改变$\int_D f$吗？
:::
