---
title: 练习
---

::: exercise exr:ggb-polyhedra-chi {level=1}
数出$V$、$E$和$F$，并求$V - E + F$：

1. 一个立方体；
2. 一个正八面体；
3. 一个三棱柱，以及底面为$n$边形的棱柱。

然后通过一条对角线将立方体的每个面切成两个三角形，并再次求出$V - E + F$。
:::

::: exercise exr:ggb-ellipsoid {level=1}
设$S$为椭球面$x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$。

1. 求 $\iint_S K\,dA$。
2. 设$\boldsymbol{\gamma}$为一条曲线，其中$S$与其中一个坐标面相交，例如$z = 0$。证明$S$在$\boldsymbol{\gamma}$方向上的法线位于该平面内，并推得$\boldsymbol{\gamma}$是一条测地线。
3. 求$\iint K\,dA$在$S$的半边$z \ge 0$上的值，以及在$S$位于卦限$x, y, z \ge 0$中的那部分上的值。
:::

::: exercise exr:ggb-saddle-index {level=1}
1. 直接从@def:winding-number求出平面场$(x, -y)$在$\mathbf{0}$处的指标。
2. 求$h(x, y) = x^2 - y^2$的梯度在$\mathbf{0}$处的指标，以及$h(x, y) = xy$的梯度的指标。
3. 求$h(x, y) = x^2 + y^2$的梯度和$h(x, y) = -x^2 - y^2$在$\mathbf{0}$处的指标。
:::

::: exercise exr:ggb-torus-grid {level=2}
将正方形$[0, 2\pi]^2$切成$m \times n$个小正方形，并通过@sec:ggb-triangulations中的图照把它们映射到旋转环面上。

1. 数一数环面的顶点、边和正方形的数量，并求出$V - E + F$。
2. 沿对角线将每个正方形切成两个三角形。再次求出$V$、$E$和$F$。
3. 证明对于$m = n = 2$，这些三角形不构成@def:ggb-triangulation意义上的三角剖分；而对于$m, n \ge 3$，它们确实构成三角剖分。
:::

::: exercise exr:ggb-genus-two-total {level=2}
设$S$为一个亏格为$2$的紧致曲面。

1. 求$\iint_S K\,dA$。
2. 设 $A$ 是 $K$ 在 $K > 0$ 所确定的集合上的积分，$B$ 是 $K < 0$ 所确定的集合上的积分。证明 $A > 0$ 和 $B = -4\pi - A$。
3. 已知对每个紧致曲面都有$A \ge 4\pi$，其证法与@exr:gcv-total-at-least类似，可直接采用。证明$B \le -8\pi$。亏格为$g \ge 1$的曲面的界是多少？
:::

::: exercise exr:ggb-hemisphere-geodesic {level=2}
在单位球面上应用@thm:ggb-gauss-bonnet-region。

1. 检验该定理对上半球面的情形，其边界为赤道。
2. 三个四分之一大圆围成球面在卦限$x, y, z \ge 0$中的部分。求它的角及其面积。
3. 两条在两极相交成角$\varphi$的经线围成一个二角形。求它的面积。
4. 一个球面上的测地三角形的三个角分别为$\frac{\pi}{2}$、$\frac{\pi}{3}$和$\frac{\pi}{3}$。求它的面积。
:::

::: exercise exr:ggb-euler-from-descartes {level=2}
假设我们知道凸多面体$P$的笛卡尔定理（@thm:ggb-descartes），但不知道欧拉公式。

1. 证明$P$的所有面角之和为$2\pi(E - F)$。
2. 由此推出$V - E + F = 2$。
3. 求出立方体和正八面体的每个角亏，检验笛卡尔定理。
:::

::: exercise exr:ggb-negative-genus {level=2}
1. 证明：亏格为$g \ge 1$的紧致曲面必有一点使得$K < 0$。
2. 证明：若紧致连通曲面处处满足$K \ge 0$，则它与球面微分同胚。
3. 在半径满足$a > r > 0$的旋转环面上，求满足$K < 0$的点集及其面积。
:::

::: exercise exr:ggb-refinement {level=3}
设$\mathcal{T}$是某个规则区域的三角剖分，包含$V$个顶点、$E$条边和$F$个三角形。

1. $\mathcal{T}$的重心细分在每条边内添加一个顶点，在每个三角形内也添加一个顶点，并将每个三角形分割为六个部分。求出$V'$、$E'$和$F'$，并证明$\chi$保持不变。
2. 中点细分在每条边的内部添加一个顶点，再连接各边上的新顶点，把每个三角形分成四个。照同样方法做。
3. 证明重心细分是@thm:ggb-refinement的移动结果。中点细分是否也是这样的结果？
:::

::: exercise exr:ggb-closed-geodesics-sharp {level=3}
@prop:ggb-closed-geodesics-meet假设$K > 0$。本题说明这一假设是必要的，且该命题确实表达了一些内容。

1. 设$S$是一旋转曲面，其母线中间有一段竖直线段，其余部分为凸，因此$K \ge 0$处处成立。证明：该线段上方部分上的两条纬线是互不相交的闭测地线。
2. 在三个轴不同的椭球面上，三条曲线@exr:ggb-ellipsoid是闭合测地线。证明其中任意两条都会相交，正如命题所述。
3. 在旋转环面上找出两条互不相交的闭测地线，并说明证明中的哪一步在这里不成立。
:::

::: exercise exr:ggb-index-power {level=3}
把平面看作复数，$z = x + iy$，并把向量场看作复函数。

1. 证明：当$n \ge 1$时，向量场$z^n$在$0$处的指标为$n$，$\bar{z}^n$的指标为$-n$。
2. 设$f$是次数为$n$且根互异的多项式。证明向量场$f(z)$在每个根处的指标为$1$，且它沿大圆的绕数为$n$。
3. 由此推出：次数满足$n \ge 1$的多项式有根，并与@thm:ggb-poincare-hopf比较。
:::

::: exercise exr:ggb-genus-from-gb {level=3}
使用 @lem:ggb-gluing。

1. 设$T_k$是旋转环面去掉$k$个互不相交的小圆盖的内部后的曲面。证明$\chi(T_k) = -k$。
2. 亏格满足$g \ge 2$的曲面，是两个$T_1$与$g - 2$个$T_2$沿边界圆依次粘合而成的。由此推出$\chi = 2 - 2g$，不必使用@def:ggb-genus。
3. 推导此类曲面的总曲率。
:::

::: exercise exr:ggb-bonnet1848 {level=4 source=bonnet1848}
邦内在1848年关于曲面一般理论的论著@bonnet1848中，把高斯关于测地三角形的定理推广到曲面上由任意闭曲线围成的区域。他用到边界的测地曲率，即边界曲线在其切平面内所见的曲率。他发现，对于圆盘型区域，测地曲率沿边界的积分加上区域内的高斯曲率积分等于$2\pi$。

1. 用@thm:lgb-gauss-bonnet的记号写出邦内的结论。其中拐角起什么作用？
2. 由它可推得高斯定理：测地三角形的内角和等于$\pi$加上曲率积分。
3. 邦内讨论的是圆盘型区域。对于两条闭曲线之间的环带状区域和紧致曲面，必须加上哪一项？与@thm:ggb-gauss-bonnet-region比较。
:::

::: exercise exr:ggb-poincare1885 {level=4 source=poincare1885}
在关于微分方程所定义曲线的论著的第三部分@poincare1885中，庞加莱研究了亏格为$p$的闭曲面上向量场的流线。他把零点分为结点（nœud）、焦点（foyer）和鞍点（col），并证明了$N + F - C = 2 - 2p$，其中$N$、$F$和$C$分别是结点、焦点和鞍点的个数。

1. 证明平面场$(x, y)$、$(-x, -y)$和$(x - y, x + y)$的指标为$1$，而$(x, -y)$的指标为$-1$。它们之中哪些是结点、焦点、鞍点？
2. 对于零点只属于这三种类型的向量场，由@thm:ggb-poincare-hopf和@prop:ggb-genus-chi推出庞加莱公式。
3. 把旋转环面立起来，设$\mathbf{w}$为高度的梯度。求它的零点，判断它们的类型，并验证公式。
:::

::: exercise exr:ggb-hopf1927 {level=4 source=hopf1927}
在"[@hopf1927] Vektorfelder in n-dimensionalen Mannigfaltigkeiten"中，霍普夫证明了：任意维闭流形上只有孤立零点的向量场，其零点指标之和等于该流形的欧拉示性数。这个数由胞腔分解定义，定义方式与$V - E + F$相同。

1. 在$\mathbb{R}^4$中的球面$x_1^2 + x_2^2 + x_3^2 + x_4^2 = 1$上，证明$\mathbf{w}(\mathbf{x}) = (-x_2, x_1, -x_4, x_3)$是切向量场且没有零点。霍普夫定理对这个球面的欧拉示性数有何说法？
2. 在圆$x_1^2 + x_2^2 = 1$上找一个没有零点的向量场，并说明同样的想法为什么在$S^2$上不成立。
3. 解释为什么毛球定理在偶数维球面上成立、在奇数维球面上不成立。已知$n$维球面的欧拉示性数是$1 + (-1)^n$。
:::

::: exercise exr:ggb-rado1925 {level=4 source=rado1925}
拉多（Radó）在1925年证明了每个曲面都有三角剖分@rado1925。本题问的是：紧致曲面的三角剖分最少需要多少个顶点？

1. 在三角剖分中，任意两个顶点之间至多有一条边。证明$E \le V(V - 1)/2$。
2. 对于一个紧致曲面，$3F = 2E$。证明 $E = 3(V - \chi)$。
3. 由此推出球面的三角剖分满足$V \ge 4$，环面的三角剖分满足$V \ge 7$。@sec:ggb-triangulations中哪些三角剖分能达到这些界？
:::

::: exercise exr:ggb-mesh-compute {level=2 compute=true}
使用包`examples/G3/mesh`中的`Slab`、`EulerCharacteristic`和`DefectSum`。

1. 重现已给出的@sec:ggb-discrete中的表格。
2. 将`Slab(2)`的每个顶点沿长度不超过$0.1$的随机向量移动。证明每个角亏都会改变，但总和在舍入误差内仍为$-4\pi$。
3. 从`Slab(0)`中移除一个三角形。求$V - E + F$以及新网格的缺陷总和，并解释与$2\pi\chi$的差异。
:::

::: exercise exr:ggb-lean {level=2 lean=true}
环面的三角剖分满足$3F = 2E$和$V - E + F = 0$，且任意两个顶点之间至多有一条边。补全$E = 3V$和$V \ge 7$的证明。策略`omega`和`nlinarith`会有帮助。

```lean
example (V E F : ℤ) (hV : 0 < V) (hF : 3 * F = 2 * E) (hχ : V - E + F = 0)
    (hK : 2 * E ≤ V * (V - 1)) : E = 3 * V ∧ 7 ≤ V := by
  sorry
```
:::

::: lean exr:ggb-lean
:::
