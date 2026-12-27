---
title: 面积的第一变分
---

兰兰在一根金属框上形成的肥皂膜会自行收缩，直到其面积不能再减少。本节计算当表面的一小块区域沿其法线方向移动时，其面积如何变化。结果包含平均曲率，它表明：当且仅当$H = 0$时，该表面对于面积是临界状态。

## 法向变分

设$\mathbf{x} \colon U \to S$为一个正则曲面的参数化，单位法向量为$N = \mathbf{x}_u \times \mathbf{x}_v / \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$。我们将区域$\mathbf{x}(D)$上的点沿$N$移动一段距离，该距离依赖于点的位置。

::: definition def:msf-normal-variation (法向变分)
设$D \subseteq U$为有界开集，其闭包$\overline D$包含于$U$，并设$\varphi \colon U \to \mathbb{R}$为光滑函数。由$\varphi$给出的$\mathbf{x}(\overline D)$的**法向变分**是如下映射族
$$ \mathbf{x}^t(u, v) = \mathbf{x}(u, v) + t \, \varphi(u, v) \, N(u, v) , \qquad (u, v) \in \overline D , \quad t \in (-\varepsilon, \varepsilon) . $$ {#eq:msf-variation}
它的面积函数为
$$ A(t) = \iint_D \lVert \mathbf{x}^t_u \times \mathbf{x}^t_v \rVert \, du \, dv . $$
:::

::: lean def:msf-normal-variation
:::

当$t = 0$时，映射$\mathbf{x}^0$就是映射$\mathbf{x}$，而$A(0)$是@def:ffm-area所围区域$\mathbf{x}(D)$的面积。若在$D$的边界附近$\varphi = 0$为零，则所有映射$\mathbf{x}^t$的边界曲线都相同，就像线框固定的肥皂膜一样。此类变分可用@fig:msf-variation表示。

::: figure fig:msf-variation {fig=g3-msf-variation width=0.75}
一块曲面（灰色）及其法向变分得到的曲面$\mathbf{x}^t$（画成曲线网格），由函数$\varphi$给出，该函数在$D$的边界上为$0$。每个点沿法向量$N$移动距离$t\varphi$。箭头表示某些点处的移动量$t\varphi N$。
:::

## 面积的导数

该曲面是正则曲面，其平均曲率$H$由第一、第二基本形式的系数按@thm:gcv-formulas给出：
$$ H = \frac{eG - 2fF + gE}{2(EG - F^2)} , \qquad e = -\langle \mathbf{x}_u, N_u \rangle , \quad f = -\langle \mathbf{x}_u, N_v \rangle = -\langle \mathbf{x}_v, N_u \rangle , \quad g = -\langle \mathbf{x}_v, N_v \rangle . $$ {#eq:msf-mean}
$e$、$f$、$g$的公式与@lem:gmap-second-form-coefficients相同。

::: theorem thm:msf-first-variation (面积的第一变分) {lean="none: this library has only the derivative of the area element at one point, not the derivative of the area"}
设$\mathbf{x}^t$是$\mathbf{x}(\overline D)$由$\varphi$给出的法向变分。则$A(t)$在$\lvert t \rvert$较小时有定义，且
$$ A'(0) = -2 \iint_D H \varphi \sqrt{EG - F^2} \, du \, dv . $$ {#eq:msf-first-variation}
:::

::: proof
**第1步：求$\mathbf{x}^t$的系数。** 偏导数为
$$ \mathbf{x}^t_u = \mathbf{x}_u + t\varphi N_u + t\varphi_u N , \qquad \mathbf{x}^t_v = \mathbf{x}_v + t\varphi N_v + t\varphi_v N . $$
由于$\langle \mathbf{x}_u, N \rangle = \langle \mathbf{x}_v, N \rangle = 0$，内积中$t$的一阶项为$2t\varphi\langle \mathbf{x}_u, N_u \rangle$之类。由@eq:msf-mean可得
$$ E^t = E - 2t\varphi e + t^2 R_1 , \qquad F^t = F - 2t\varphi f + t^2 R_2 , \qquad G^t = G - 2t\varphi g + t^2 R_3 , $$
其中$R_1$、$R_2$、$R_3$是关于$t$的多项式，其系数是$\overline D$上的连续函数。

**步骤2：面积元。** 展开并使用公式$H$：
$$ E^t G^t - (F^t)^2 = EG - F^2 - 2t\varphi(eG - 2fF + gE) + t^2 R = (EG - F^2)(1 - 4t\varphi H) + t^2 R . $$
这里$R$仍然是关于$t$的多项式，且系数连续。集合$\overline D$是紧集，因此$EG - F^2 \ge m > 0$在其上成立，且$\lvert \varphi H \rvert$以及$R$的系数在其上有界。所以存在$\varepsilon > 0$和$C$使得
$$ \frac{E^t G^t - (F^t)^2}{EG - F^2} = 1 + s , \qquad s = -4t\varphi H + t^2 \frac{R}{EG - F^2} , \qquad \lvert s \rvert \le C\lvert t \rvert \le \tfrac12 $$
对于$\lvert t \rvert < \varepsilon$。特别地，$\mathbf{x}^t$在$\overline D$上是正则的，针对这些$t$。

**第3步：求导。** 对于$\lvert s \rvert \le \frac12$，由@thm:taylor-lagrange可得$\lvert \sqrt{1 + s} - 1 - s/2 \rvert \le s^2/2$。利用@eq:ffm-gram的$\lVert \mathbf{x}^t_u \times \mathbf{x}^t_v \rVert = \sqrt{E^t G^t - (F^t)^2}$，得到
$$ \Big\lvert A(t) - A(0) + 2t \iint_D H \varphi \sqrt{EG - F^2} \, du \, dv \Big\rvert \le C' t^2 $$
其中$C'$为常数。除以$t$，并令$t \to 0$。
:::

::: example ex:msf-sphere-variation (一个不断增长的球体)
在以原点为球心、半径为$r$的球面上，取外法向量$N = \mathbf{x}/r$和$\varphi = 1$。则$N_u = \mathbf{x}_u / r$，因此$e = -E/r$，$f = -F/r$，$g = -G/r$，和$H = -1/r$。变分$\mathbf{x}^t = (1 + t/r)\mathbf{x}$是半径为$r + t$的球面。该公式给出$A'(0) = -2 \cdot (-1/r) \cdot 4\pi r^2 = 8\pi r$，这是$4\pi(r + t)^2$在$t = 0$处的导数。
:::

@eq:msf-first-variation的符号具有意义。向量$HN$不依赖于$N$的选择，因为$H$随$N$改变符号。沿$HN$方向的推力会使面积变小。在@ex:msf-sphere-variation的球面上，$HN = -\mathbf{x}/r^2$指向中心。

## 最小曲面

::: definition def:msf-minimal-surface (最小曲面)
一个正则曲面是**极小曲面**，如果其平均曲率在每一点都为$0$。参数化$\mathbf{x}$是极小的，如果在其定义域上$H = 0$成立。
:::

::: lean def:msf-minimal-surface
:::

条件$H = 0$不依赖于单位法向量的选择，因此在所有正则曲面上定义，也适用于非定向曲面。名称来源于以下定理：极小曲面是面积的临界点。许多极小曲面对于其边界并不具有最小面积（@sec:msf-plateau），因此这里的“极小”意为“临界”。

::: corollary cor:msf-critical (对面积至关重要)
一个参数化$\mathbf{x} \colon U \to S$是最小的，当且仅当$A'(0) = 0$对于每个区域$\mathbf{x}(\overline D)$的法向变化，由函数$\varphi$实现，且该函数在$D$的边界上是$0$的。
:::

::: proof
若$H = 0$，则@eq:msf-first-variation给出$A'(0) = 0$。假设$H(u_0, v_0) \ne 0$。取圆盘$D$，圆心为$(u_0, v_0)$，半径为$\rho$，满足$\overline D \subseteq U$，并令$\varphi = H \cdot (\rho^2 - (u - u_0)^2 - (v - v_0)^2)$。则在边界圆上$\varphi = 0$，且
$$ A'(0) = -2 \iint_D H^2 \big( \rho^2 - (u - u_0)^2 - (v - v_0)^2 \big) \sqrt{EG - F^2} \, du \, dv < 0 , $$
由于被积函数连续，在$D$上至少为$0$，并且在中心附近为正。
:::

## 图像与 Lagrange 方程

拉格朗日寻找的是平面上某一区域上方面积最小的图象，其边界上的高度已给定。函数$h$在$D$上的图象面积是$\iint_D \sqrt{1 + h_x^2 + h_y^2} \, dx \, dy$。对于图象坐标图，条件$H = 0$变成关于$h$的偏微分方程。

::: proposition prop:msf-minimal-equation (最小曲面方程)
设函数$h$在开集$V \subseteq \mathbb{R}^2$上光滑，并设$W = \sqrt{1 + h_x^2 + h_y^2}$。函数$h$的图象的平均曲率为
$$ H = \frac{(1 + h_y^2)h_{xx} - 2h_x h_y h_{xy} + (1 + h_x^2)h_{yy}}{2W^3} $$
其中单位法向量为$N = (-h_x, -h_y, 1)/W$。因此，当且仅当
$$ (1 + h_y^2) \, h_{xx} - 2 h_x h_y \, h_{xy} + (1 + h_x^2) \, h_{yy} = 0 . $$ {#eq:msf-minimal-equation}
:::

::: proof
坐标图$\mathbf{x}(x, y) = (x, y, h)$有$\mathbf{x}_x = (1, 0, h_x)$和$\mathbf{x}_y = (0, 1, h_y)$。所以$E = 1 + h_x^2$、$F = h_x h_y$、$G = 1 + h_y^2$、$EG - F^2 = W^2$，由$\mathbf{x}_x \times \mathbf{x}_y = (-h_x, -h_y, 1)$得$N$。二阶导数是$(0, 0, h_{xx})$、$(0, 0, h_{xy})$和$(0, 0, h_{yy})$，因此由@lem:gmap-second-form-coefficients得$e = h_{xx}/W$、$f = h_{xy}/W$和$g = h_{yy}/W$。把这些代入@eq:msf-mean。
:::

::: lean prop:msf-minimal-equation
:::

方程@eq:msf-minimal-equation是**极小曲面方程**。它的左边$M$也可写成$W^3 \operatorname{div}(\nabla h / W)$，这正是拉格朗日发现的临界面积条件（@exr:msf-graph-equation）。仿射函数$h = a + bx + cy$是它的解，它们的图象是平面。拉格朗日没有找到其他解，梅斯尼耶找到了最早的非平面解：@sec:msf-examples中的悬链面和螺旋面。

::: check chk:msf-variation
1. 对于平面$z = 0$，取$N = (0, 0, 1)$和$\varphi = 1$，$\mathbf{x}^t$是多少？为什么$A'(0) = 0$？
2. 在半径为$r$的圆柱体上，以外法向量为方向时，$H$是多少？在关于$\varphi = 1$的变化中，$t$取何符号会使面积变小？
3. 对$h = x^2 - y^2$，在原点及$(1, 0)$处检验@eq:msf-minimal-equation。这个图象是极小曲面吗？
:::
