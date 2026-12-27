---
title: 拐点与海森曲线
---

## 贴得过紧的切线

在光滑点处，切线与曲线相交的阶数至少为$2$（@prop:pcrv-lines）。在三次曲线$y = x^3 - 3x$上，点$(a, b)$处的切线斜率为$3a^2 - 3$，沿该切线我们得到
$$ (a + t)^3 - 3(a + t) - b - (3a^2 - 3)t = 3at^2 + t^3 . $$
当$\operatorname{char} k \ne 3$时，$a \ne 0$的阶为$2$。对于$a = 0$，阶为$3$。

曲线$F$的*拐点*是$F$的光滑点$p$，其切线$L$与$F$在$p$处相交，交的阶至少为$3$，或者该切线是$F$的一个分支。若$F$没有重因子，这意味着$\operatorname{ord}_p(L) \ge 3$。

$F$的二阶导数构成一个对称矩阵。用$x_1, x_2, x_3$代替$x, y, z$，我们写作
$$ H(F) = \left( \frac{\partial^2 F}{\partial x_i\,\partial x_j} \right)_{1 \le i, j \le 3} , \qquad h_F = \det H(F) . $$

::: definition def:pcrv-hessian (Hessian曲线)
设$F$为次数为$d \ge 2$的曲线。多项式$h_F$是$0$或次数为$3(d - 2)$的形式。若它不是常数，则定义了$F$的**海森曲线**。
:::

::: lean def:pcrv-hessian
:::

在坐标变换$A$下，由链式法则得到$H(F \circ A) = A^{\mathsf{T}}\,(H(F) \circ A)\,A$。所以
$$ h_{F \circ A} = (\det A)^2 \; h_F \circ A , $$ {#eq:pcrv-hessian-change}
海森曲线随$F$一起变化。

::: theorem thm:pcrv-hessian (拐点与海森曲线) {lean="none: Mathlib has the Euler identity, but not the flexes of a plane curve as points where the tangent meets with order at least 3, so their relation to the Hessian has no statement there"}
设$F$为次数为$d \ge 2$的曲线，且$2(d - 1) \ne 0$在$k$中。这成立当且仅当$\operatorname{char} k = 0$或$\operatorname{char} k > d$。

1. $F$的一条光滑点$p$是拐点，当且仅当$h_F(p) = 0$。
2. 在$F$的每一个奇点处，海森矩阵$h_F$是$0$。
:::

::: proof
设$p = [a]$，设$H$为$H(F)$在$a$处的矩阵，设$\nabla F$为在$a$处的一阶导数行。这些导数是次数为$d - 1$的形式，因此欧拉恒等式对它们成立
$$ a^{\mathsf{T}} H = (d - 1)\,\nabla F . $$ {#eq:pcrv-euler-second}
如果$p$是奇点，则$\nabla F = 0$。所以$a^{\mathsf{T}}H = 0$且$a \ne 0$，并且$\det H = 0$。这就是第2部分。

设$p$为光滑点。切线由满足$\nabla F \cdot v = 0$的点$[v]$组成。它包含$a$，因为$\nabla F \cdot a = dF(a) = 0$。选取$v_0$，使得$a, v_0$是该平面在$k^3$中的一组基，并取一个不在该平面内的向量$w$。则$\beta = (d - 1)\,\nabla F \cdot w \ne 0$。由@eq:pcrv-euler-second可得$a^{\mathsf{T}}Ha = 0$、$a^{\mathsf{T}}Hv_0 = 0$和$a^{\mathsf{T}}Hw = \beta$。设$B$为以$a, v_0, w$为列的矩阵。取$\gamma = v_0^{\mathsf{T}}Hv_0$，得到
$$ B^{\mathsf{T}}HB = \begin{pmatrix} 0 & 0 & \beta \\ 0 & \gamma & * \\ \beta & * & * \end{pmatrix} , \qquad (\det B)^2 \det H = -\beta^2\gamma . $$
所以$h_F(p) = 0$当且仅当$\gamma = 0$。

在切线上，次数不超过$2$的泰勒公式为
$$ F(a + tv_0) = F(a) + t\,\nabla F \cdot v_0 + \tfrac{1}{2}t^2\,v_0^{\mathsf{T}}Hv_0 + \cdots = \tfrac{1}{2}\gamma t^2 + (\text{terms of degree at least } 3) . $$
因此，$\gamma = 0$意味着$F$在$p$处的切线上以至少$3$的重数消失，或恒为零。
:::

::: corollary cor:pcrv-flex (拐点的存在性) {lean="none: Mathlib has no flexes of plane curves and no Bezout's theorem, which the existence of a flex needs"}
设$F$为次数$d \ge 3$的光滑曲线，且$2(d - 1) \ne 0$在$k$中。则$F$有拐点。
:::

::: proof
若$h_F = 0$，则每个点都是拐点。否则$h_F$是次数为$3(d - 2) \ge 3$的形式。三个变量中两个正次数的形式在$\mathbb{P}^2$中有公共零点（@cor:vdim-many-equations）。$F$与$h_F$的公共零点是$F$的光滑点，因此是拐点。
:::

::: example ex:pcrv-fermat (九个拐点)
设$\operatorname{char} k \ne 2, 3$且$F = x^3 + y^3 + z^3$。导数$3x^2, 3y^2, 3z^2$没有公共零点，所以$F$是光滑的。矩阵$H(F)$是对角阵，且$h_F = 216\,xyz$。所以拐点是曲线上满足$xyz = 0$的点。对于$x = 0$，它们是满足$[0 : 1 : -\varepsilon]$且$\varepsilon^3 = 1$的点。对$y = 0$和$z = 0$也是如此，并且没有点有两个零坐标。这就得到九个拐点。海森曲线是一个三角形，每条边上有其中三个拐点。

其中三个拐点是实的：$[0 : 1 : -1]$、$[1 : 0 : -1]$和$[1 : -1 : 0]$。它们在直线$x + y + z = 0$上。
:::

在@fig:pcrv-hessian中，海森曲线不是三角形。

::: figure fig:pcrv-hessian {fig=g7-pcrv-hessian width=0.68}
$x^3 + y^3 + z^3 + 3\lambda xyz$族中的一条光滑三次曲线及其海森曲线（虚线），画在实仿射部分中。它们相交于三个实拐点，这三个拐点共线。另外六个拐点不是实的。
:::

设$\operatorname{char} k \ne 2, 3$，并设$F = x^3 + y^3 + z^3 + 3\lambda xyz$是@fig:pcrv-hessian中的三次曲线。它的海森曲线属于同一族：
$$ h_F = -54\lambda^2(x^3 + y^3 + z^3) + 54(4 + \lambda^3)\,xyz . $$ {#eq:pcrv-hesse-family}
在$F$上，有$x^3 + y^3 + z^3 = -3\lambda xyz$，所以在那里$h_F = 216(1 + \lambda^3)\,xyz$。对于$\lambda^3 \ne -1$，公共点仍然是@ex:pcrv-fermat中的九个点。

::: pitfall pit:pcrv-small-characteristic (小特征下的海森曲线)
设$\operatorname{char} k = 3$且$F = yz^3 - x^2z^2 - x^4$，曲线为$y = x^2 + x^4$。这里$d = 4$，所以在$k$中$d - 1 = 0$。导数$\partial F/\partial y = z^3$的各偏导数为$0$、$0$和$3z^2 = 0$。因此$H(F)$有一行全为零，且$h_F = 0$。但是$(a, b)$中没有拐点：沿切线，次数为$2$的项是$(1 + 6a^2)t^2 = t^2$。在特征$2$下，对称矩阵$H(F)$的对角元对每个$F$都是$0$，所以对任意曲线都有$h_F = 0$。
:::

::: check chk:pcrv-hessian
1. 用海森曲线说明：若$\operatorname{char} k \ne 2$，则光滑二次曲线没有拐点。
2. 求$yz^2 = x^3$在$\operatorname{char} k \ne 2, 3$下的拐点。这条曲线光滑吗？
3. 曲线$F$以直线$L$为分支。若$2(d - 1) \ne 0$在$k$中，为什么$L$整除$h_F$？
:::
