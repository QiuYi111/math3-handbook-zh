---
title: 环量与通量
---

把平面中的一个向量场$\mathbf{F}$想象成一层薄流体的速度。流体中的一条闭合曲线给出两个数值。第一个数值表示流体沿曲线流动了多少，第二个数值表示有多少流体穿过这条曲线。格林公式为这两个数值各给出一个二重积分。

## 环量

设$\boldsymbol{\gamma}$为一正则闭合曲线，其单位切向量为$\mathbf{T}$，$ds$为弧长元素。则$d\mathbf{r} = \mathbf{T} \, ds$，所以
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot \mathbf{T} \, ds . $$
被积函数是场沿曲线的分量。该积分表示 $\mathbf{F}$ 绕 $\boldsymbol{\gamma}$ 的[环量]{.idx}。用这种语言，格林公式说明，绕 $\partial D$ 的环量等于标量旋度在 $D$ 上的积分：
$$ \int_{\partial D} \mathbf{F} \cdot \mathbf{T} \, ds = \iint_D \operatorname{curl} \mathbf{F} \, dA . $$ {#eq:green-circulation}

将此方法应用于一个边长为 $h$ 的小正方形 $R_h$，其中心为 $\mathbf{p}$。标量旋度是连续的，因此在 $R_h$ 上，当 $h$ 很小时，它与 $\operatorname{curl} \mathbf{F}(\mathbf{p})$ 相差一个很小的量。因此
$$ \operatorname{curl} \mathbf{F}(\mathbf{p}) = \lim_{h \to 0} \frac{1}{h^2} \int_{\partial R_h} \mathbf{F} \cdot \mathbf{T} \, ds . $$ {#eq:green-curl-limit}
某点的标量旋度是该点周围单位面积的环量。在$\mathbf{p}$处往流体中放一个小叶轮，当$\operatorname{curl} \mathbf{F}(\mathbf{p}) > 0$时它逆时针旋转，当该值为负时它顺时针旋转。@fig:green-circulation-cells展示了小正方形的环量如何叠加成边界上的环量。

一个场可以转动叶轮，而流体并不绕圈流动。剪切流$\mathbf{F} = (y, 0)$把$x$轴上方的流体向右推，下方的流体向左推。它的流线是直线，但$\operatorname{curl} \mathbf{F} = 0 - 1 = -1$。叶轮上侧的流速比下侧快，所以它会顺时针转。相反，@eq:green-angle-field所示的角度场绕圈流动，但它的标量旋度在原点以外都是0。

## 通量

对于逆时针绕某个区域一周的曲线，指向区域外的单位法向量是把$\mathbf{T}$顺时针转四分之一圈得到的：
$$ \mathbf{n} = (T_2, -T_1) . $$
确实，把$\mathbf{T}$逆时针转四分之一圈，就得到指向区域内的向量（依据@def:positively-oriented-boundary），而$\mathbf{n}$是它的反方向。

::: definition def:flux-plane (曲线上的通量)
设$\boldsymbol{\gamma}$为一条正则闭合曲线，其单位切向量为$\mathbf{T}$，法向量为$\mathbf{n} = (T_2, -T_1)$，且$\mathbf{F} = (P, Q)$在其轨迹上连续。$\mathbf{F}$穿过$\boldsymbol{\gamma}$的**通量**为
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot \mathbf{n} \, ds = \int_{\boldsymbol{\gamma}} P \, dy - Q \, dx . $$
:::

::: lean def:flux-plane
:::

两种形式一致：$\mathbf{T} \, ds = (dx, dy)$，因此$\mathbf{n} \, ds = (dy, -dx)$，且$\mathbf{F} \cdot \mathbf{n} \, ds = P \, dy - Q \, dx$。若$\mathbf{F}$为流体的速度，$\mathbf{F} \cdot \mathbf{n} \, ds$为流体在曲线一段长度$ds$上单位时间内穿过该截面的面积，当流体流出时取正值。

::: definition def:divergence-plane (平面中的散度)
设$\mathbf{F} = (P, Q)$是在开集$U \subseteq \mathbb{R}^2$上的$C^1$类向量场。$\mathbf{F}$的**散度**是函数
$$ \operatorname{div} \mathbf{F} = \frac{\partial P}{\partial x} + \frac{\partial Q}{\partial y} \quad \text{on } U . $$
:::

::: lean def:divergence-plane
:::

::: proposition prop:green-flux-form (通量形式的格林定理) {lean="none: this library has only the case of a rectangle, not of a general region"}
设$D$和$\mathbf{F} = (P, Q)$如@thm:green-general所述，设$\mathbf{n}$为指向$D$外侧的$\partial D$的单位法向量。则
$$ \int_{\partial D} \mathbf{F} \cdot \mathbf{n} \, ds = \iint_D \operatorname{div} \mathbf{F} \, dA . $$ {#eq:green-flux}
:::

::: proof
对场$\mathbf{G} = (-Q, P)$应用格林公式，该场是$\mathbf{F}$逆时针旋转四分之一圈得到的。它的标量旋度是$\partial P / \partial x - \partial (-Q) / \partial y = \operatorname{div} \mathbf{F}$，线积分是$\int_{\partial D} -Q \, dx + P \, dy$，即$\mathbf{F}$穿过$\partial D$的通量。
:::

在@fig:green-flux-boundary中，场$\mathbf{F}(x, y) = (x, y)/2$穿过一个圆盘的边界。它的散度是$1/2 + 1/2 = 1$，因此通量等于圆盘的面积。

::: figure fig:green-flux-boundary {fig=n2-flux-boundary width=0.7}
矢量场 $\mathbf{F}(x, y) = (x, y)/2$ 和半径为 1.5 的圆盘。在边界圆上的八个点处，矢量场以颜色绘制，其值等于 $0.75 \, \mathbf{n}$，其中 $\mathbf{n}$ 是向外的单位法向量。该矢量场处处从圆盘流出，其散度在每一点均为 1，因此通量等于圆盘的面积 $2.25\pi$。
:::

与旋度的论证相同，可以得到散度的含义。它是单位面积上通过一个小正方形的通量：
$$ \operatorname{div} \mathbf{F}(\mathbf{p}) = \lim_{h \to 0} \frac{1}{h^2} \int_{\partial R_h} \mathbf{F} \cdot \mathbf{n} \, ds . $$
在$\operatorname{div} \mathbf{F} > 0$处流体从源点扩散开来，在$\operatorname{div} \mathbf{F} < 0$处流体汇聚到汇点。若流体不可压缩且没有源，则有$\operatorname{div} \mathbf{F} = 0$，此时在$U$中包围任一区域的任意闭合曲线上的通量为0。

::: example ex:green-radial-rotation (一个径向场和一个旋涡场)
对于径向场 $\mathbf{F} = (x, y)$，我们得到 $\operatorname{div} \mathbf{F} = 2$ 和 $\operatorname{curl} \mathbf{F} = 0$。在半径为 $r$ 的圆上，场是 $r\mathbf{n}$，因此通量为 $r \cdot 2\pi r = 2\pi r^2$，等于两倍的面积。环量为 0，因为 $\mathbf{F} \cdot \mathbf{T} = 0$。

对于旋涡场$\mathbf{G} = (-y, x)$，角色发生改变：$\operatorname{div} \mathbf{G} = 0$和$\operatorname{curl} \mathbf{G} = 2$。在圆周上，场是$r\mathbf{T}$，因此通量为0，环量是$2\pi r^2$。
:::

::: check chk:green-flux
1. 计算$\mathbf{F} = (x^2 - y, \ xy)$的$\operatorname{div} \mathbf{F}$和$\operatorname{curl} \mathbf{F}$。
2. 用@prop:green-flux-form计算$\mathbf{F} = (x^3, y^3)$穿过正方形$[0, 1]^2$边界的通量。
:::
