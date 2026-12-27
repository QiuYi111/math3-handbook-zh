---
title: Liebmann 定理
---

球面具有常曲率，海因里希·利曼于1899年证明了它是唯一具有这一性质的紧致曲面@liebmann1899。这被称为**利曼定理**。两年后，希尔伯特给出了一个简短的证明，该证明基于最大和最小主曲率的一个引理@hilbert1901。本节将证明该引理、该定理以及关于常平均曲率曲面的第二个定理。

## 曲率线坐标图

在每个点附近，我们可以选取一个单位法向量，并由此得到该点的主曲率$k_1 \ge k_2$@def:gmap-principal-curvatures。由@prop:gcv-principal-from-kh可知，它们是$k_{1,2} = H \pm \sqrt{H^2 - K}$，因此是连续的。在脐点之外的区域$k_1 > k_2$，它们则是光滑的。本节及下一节的证明使用了两个符合表面形状的坐标图。我们陈述其存在性，但不予以证明。

::: lemma lem:ccs-special-charts (曲率线坐标图和渐近线坐标图)
1. 在非脐点附近，存在一张坐标曲线为曲率线的坐标图。在这张图中$F = f = 0$。
2. 在具有$K < 0$的点附近，存在一张坐标曲线为渐近线的坐标图。在这张图中$e = g = 0$。
:::

两部分都来自这样一个定理：两个独立的光滑方向场在某点附近可以取作一张坐标图的坐标方向 [@docarmo2016, 第3-4节]。在第一类坐标图中，若$\mathbf{x}_u$沿$k_1$方向，则$-d\mathbf{N}$的矩阵是对角阵，因此$e = k_1E$和$g = k_2G$。Codazzi-Mainardi方程（@thm:egr-codazzi）在$F = f = 0$下变为
$$ e_v = \frac{E_v}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) , \qquad g_u = \frac{G_u}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) . $$ {#eq:ccs-codazzi-lines}
将$e = k_1E$代入第一个式子，得到$(k_1)_vE + k_1E_v = \tfrac12 E_v(k_1 + k_2)$。第二个式子同样得到$g = k_2G$。所以
$$ E_v = -\frac{2E\,(k_1)_v}{k_1 - k_2} , \qquad G_u = \frac{2G\,(k_2)_u}{k_1 - k_2} . $$ {#eq:ccs-ev-gu}

## 希尔伯特引理

::: theorem thm:ccs-hilbert-lemma (希尔伯特引理)
设$p$是$S$上的非脐点，于是在$p$处有$k_1 > k_2$。若$k_1$在$p$处取局部最大值，且$k_2$在$p$处取局部最小值，则$K(p) \le 0$。
:::

::: proof
取@lem:ccs-special-charts中围绕$p = \mathbf{x}(u_0, v_0)$的曲率线坐标图，使$\mathbf{x}_u$沿$k_1$方向，且取得足够小，使$k_1 > k_2$在其上成立。在$p$处，$k_1$和$k_2$的一阶导数为$0$，所以由@eq:ccs-ev-gu在$p$处得$E_v = G_u = 0$。函数$v \mapsto k_1(u_0, v)$在$v_0$处取局部最大值，故在该处$(k_1)_{vv} \le 0$。同样，在$p$处$(k_2)_{uu} \ge 0$。对@eq:ccs-ev-gu求导。所有含$(k_1)_v$或$(k_2)_u$的项在$p$处为零，且
$$ E_{vv} = -\frac{2E\,(k_1)_{vv}}{k_1 - k_2} \ge 0 , \qquad G_{uu} = \frac{2G\,(k_2)_{uu}}{k_1 - k_2} \ge 0 \qquad \text{at } p . $$
正交坐标系的公式（@thm:egr-orthogonal）是
$$ K = -\frac{1}{2\sqrt{EG}} \Big[ \Big( \frac{E_v}{\sqrt{EG}} \Big)_v + \Big( \frac{G_u}{\sqrt{EG}} \Big)_u \Big] . $$
在$p$处，含$E_v$和$G_u$的项消失，因此$K(p) = -(E_{vv} + G_{uu})/(2EG) \le 0$。
:::

该引理说的是：在满足$K > 0$的点处，较大的主曲率不能取最大值而较小的主曲率取最小值，除非该点是脐点。@fig:ccs-hilbert-lemma显示了一个满足这些条件的点，位于环面上。

::: figure fig:ccs-hilbert-lemma {fig=g3-ccs-hilbert-lemma width=1.0}
左：环面$\big( (2 + \cos v)\cos u, \ (2 + \cos v)\sin u, \ \sin v \big)$及其内赤道$v = \pi$。右：主曲率$k_1 = 1$与$k_2 = \cos v/(2 + \cos v)$及高斯曲率$K = k_1k_2$随$v$的变化。在内赤道处，$k_1$有最大值，$k_2$有最小值，且$K = -1 \le 0$，正如 Hilbert 引理所述。
:::

## 定理

::: theorem thm:ccs-liebmann (李布曼)
具有常高斯曲率$K$的紧致连通正则曲面$S$是半径为$1/\sqrt{K}$的球面。
:::

::: proof
由@thm:gcv-compact-elliptic，$S$上存在一点使$K > 0$，因此常数$K$为正。于是$H^2 \ge K > 0$，所以$H \ne 0$。在每一点选取单位法向量，使$H > 0$。这样选取后，$k_1 = H + \sqrt{H^2 - K}$和$k_2 = K/k_1$是$S$上的连续函数，且$k_1 \ge k_2 > 0$。

曲面是紧致的，所以$k_1$在某点$p$处取最大值。由于$k_2 = K/k_1$且$K$为常数，$k_2$在$p$处取最小值。若$p$不是脐点，希尔伯特引理将给出$K(p) \le 0$。所以$p$是脐点，并且对每个$q \in S$
$$ k_1(p) \ge k_1(q) \ge k_2(q) \ge k_2(p) = k_1(p) . $$
因此$S$的每个点都是脐点，由@thm:gmap-umbilical知连通曲面$S$位于一个平面或一个球面$\Sigma$上。由于$K > 0$，它位于半径为$1/\sqrt{K}$的球面上。集合$S$是紧致的，所以是$\Sigma$中的闭集。由@thm:rsf-inverse-function，$S$到$\Sigma$的包含映射是局部微分同胚，因为它的微分是$T_pS = T_p\Sigma$上的恒等映射。所以$S$在$\Sigma$中是开集。球面是连通的，所以$S = \Sigma$。
:::

同样的证明在$H$为常数而非$K$时也成立。

::: theorem thm:ccs-constant-mean (具有常平均曲率的紧致曲面)
满足$K > 0$且平均曲率$H$为常数的紧致连通正则曲面$S$是球面。
:::

::: proof
在每一点选取法向量，使$H > 0$，如前所述。于是$k_1 = H + \sqrt{H^2 - K}$在$K$最小时取最大值，$k_2 = 2H - k_1$在该处取最小值。设$p$是$K$在$S$上取最小值的点。若$p$不是脐点，希尔伯特引理将给出$K(p) \le 0$。所以$p$是脐点，$H^2 - K(p) = 0$，且对每个$q \in S$有$H^2 - K(q) \le H^2 - K(p) = 0$。因此每一点都是脐点，上一个证明的结尾适用。
:::

肥皂泡具有常平均曲率，因为由杨-拉普拉斯定律，内外的压力差是$H$的常数倍。亚历山德罗夫于1962年证明，每个具有常$H$的紧致嵌入曲面都是球面，不需要条件$K > 0$[@alexandrov1962]。不自交的条件不能去掉：温特于1986年找到了一个自交的常平均曲率环面[@wente1986]。

::: check chk:ccs-liebmann
1. 为什么李布曼定理不适用于@sec:ccs-revolution中的纺锤面，也不适用于圆柱面？
2. $k_2$在@fig:ccs-hilbert-lemma的环面上何处取最大值？该处的$K$是多少？为什么希尔伯特引理在该点不给出任何结论？
3. 椭球面$x^2 + y^2 + z^2/4 = 1$是紧致的，并具有$K > 0$。@thm:ccs-constant-mean关于其平均曲率说了什么？
:::
