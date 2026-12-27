---
title: 角度场与绕数
---

去掉原点的平面上的角度场是闭场，但不是保守场，因此@thm:poincare-lemma需要集合上的条件。它沿闭曲线的线积分等于曲线绕原点的圈数。这个圈数叫绕数，是整数。

## 角度场

::: definition def:angle-field (角度场)
**角度场**是$\mathbb{R}^2 \setminus \{\mathbf{0}\}$上的向量场
$$ \mathbf{A}(x, y) = \Big( \frac{-y}{x^2 + y^2}, \ \frac{x}{x^2 + y^2} \Big) . $$ {#eq:li-angle-field}
:::

::: lean def:angle-field
:::

它的箭头绕原点逆时针转，长度为$1/\lVert (x, y) \rVert$，所以近原点时长，远处短（@fig:li-angle-field）。该场是$C^1$类的，且是闭场：
$$ \frac{\partial}{\partial x} \frac{x}{x^2 + y^2} = \frac{y^2 - x^2}{(x^2 + y^2)^2} = \frac{\partial}{\partial y} \frac{-y}{x^2 + y^2} . $$
在以原点为圆心、半径为$\rho$的圆上，取$\boldsymbol{\gamma}(t) = (\rho\cos t, \rho\sin t)$，其中$0 \le t \le 2\pi$，得到$\mathbf{A}(\boldsymbol{\gamma}(t)) = \frac{1}{\rho}(-\sin t, \cos t)$和$\boldsymbol{\gamma}'(t) = \rho(-\sin t, \cos t)$。点积为1，所以
$$ \oint_{\boldsymbol{\gamma}} \mathbf{A} \cdot d\mathbf{r} = 2\pi , $$ {#eq:li-angle-circle}
对每个半径$\rho$都如此。

::: figure fig:li-angle-field {fig=n2-angle-field width=0.6}
去掉原点的平面上的角度场$\mathbf{A}$。近原点的箭头画得比实际短。圆$C$逆时针绕原点一圈，且$\oint_C \mathbf{A} \cdot d\mathbf{r} = 2\pi$。小虚线环$L$不绕原点，且$\oint_L \mathbf{A} \cdot d\mathbf{r} = 0$。
:::

::: proposition prop:angle-form-not-exact (角度场是闭场，但不是保守场)
角度场$\mathbf{A}$是$\mathbb{R}^2 \setminus \{\mathbf{0}\}$上的闭场，但在那里不是保守场。
:::

::: proof
我们上面已证明$\mathbf{A}$是闭场。如果$\mathbf{A}$是保守场，那么由@thm:gradient-theorem，它沿每条闭曲线的线积分都为0。由@eq:li-angle-circle，它沿单位圆的线积分为$2\pi$。
:::

::: lean prop:angle-form-not-exact
:::

所以@thm:poincare-lemma在$\mathbb{R}^2 \setminus \{\mathbf{0}\}$上不成立。在没有孔的集合上，该场有势函数，即极坐标的角度，这也解释了该场的名称。

::: proposition prop:li-angle-potential (角度是势函数) {lean="none: the proof needs the derivative of the angle on the plane without the negative x-axis, and it is long"}
设$U = \mathbb{R}^2 \setminus \{(x, 0) : x \le 0\}$是去掉负$x$轴和原点的平面。$U$中每一点都唯一地写成$(r\cos\theta, r\sin\theta)$，其中$r > 0$，$\theta \in (-\pi, \pi)$。函数$\theta \colon U \to (-\pi, \pi)$是$C^1$类的，且在$U$上满足$\nabla \theta = \mathbf{A}$。
:::

::: proof
集合$U$是开集，且关于$(1, 0)$星形。确实，从$(1, 0)$到$U$中一点的线段只能在起点与$x$轴相交，或者它就在正$x$轴上。由@thm:poincare-lemma，$\mathbf{A}$在$U$上有势函数$f$，并且可取$f(1, 0) = 0$。由@thm:conservative-iff-path-independent，可沿$U$内从$(1, 0)$出发的任意曲线计算$f(r\cos\theta, r\sin\theta)$。先沿$x$轴从$(1, 0)$走到$(r, 0)$，此时$\mathbf{A} = (0, 1/x)$与路径正交，所以积分为0。再沿弧$(r\cos s, r\sin s)$从$s = 0$走到$s = \theta$；因为$|\theta| < \pi$，该弧始终在$U$内。弧上被积函数为1，如@eq:li-angle-circle，所以该积分为$\theta$。因此$f = \theta$，且$\theta$是$C^1$类的，满足$\nabla \theta = \mathbf{A}$。
:::

同样的论证适用于去掉从原点出发的任意一条闭半直线的平面，角度在长度为$2\pi$的适当区间内测量。因此，在$\mathbb{R}^2 \setminus \{\mathbf{0}\}$中每一点附近，角度场都是某个角度函数的梯度。

## 绕数

对于一点$\mathbf{p} \in \mathbb{R}^2$，设$\mathbf{A}_{\mathbf{p}}(\mathbf{x}) = \mathbf{A}(\mathbf{x} - \mathbf{p})$为平移到中心$\mathbf{p}$处的角度场。

::: definition def:winding-number (绕数)
设$\boldsymbol{\gamma}$是$\mathbb{R}^2$中的闭合分段光滑曲线，设$\mathbf{p}$是不在其轨迹上的点。$\boldsymbol{\gamma}$围绕$\mathbf{p}$的**环绕数**是
$$ w(\boldsymbol{\gamma}, \mathbf{p}) = \frac{1}{2\pi} \oint_{\boldsymbol{\gamma}} \mathbf{A}_{\mathbf{p}} \cdot d\mathbf{r} = \frac{1}{2\pi} \oint_{\boldsymbol{\gamma}} \frac{-(y - p_2) \, dx + (x - p_1) \, dy}{(x - p_1)^2 + (y - p_2)^2} . $$ {#eq:li-winding}
:::

::: lean def:winding-number
:::

由@eq:li-angle-circle可知，绕$\mathbf{p}$的圆逆时针转一圈，对$\mathbf{p}$的环绕数为1。转$n$圈，环绕数为$n$。顺时针转，由@thm:line-integral-reparametrization可知，环绕数为$-1$。@fig:li-winding-number展示了一条有三个不同环绕数的曲线。

::: figure fig:li-winding-number {fig=n2-winding-number width=0.7}
蚶线$\boldsymbol{\gamma}(t) = (r\cos t, r\sin t)$，其中$r = \frac12 + \cos t$，$0 \le t \le 2\pi$。它在小内环中绕点$\mathbf{p}_1$两圈，在两环之间绕点$\mathbf{p}_2$一圈，不绕外部的点$\mathbf{p}_3$。各点旁的数字是环绕数$w(\boldsymbol{\gamma}, \mathbf{p}_i)$。
:::

::: theorem thm:winding-integer (环绕数是一个整数) {lean="none: the proof needs a continuous choice of the angle along the curve, and it is long"}
设$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^2$是一条闭合的分段光滑曲线，设$\mathbf{p}$是不在其轨迹上的点。则$w(\boldsymbol{\gamma}, \mathbf{p})$是一个整数。
:::

::: proof
平移后，可以取$\mathbf{p} = \mathbf{0}$。设$r(t) = \lVert \boldsymbol{\gamma}(t) \rVert$，它是正数。选取起点的一个角$\theta_0$，使得$\boldsymbol{\gamma}(a) = r(a)(\cos\theta_0, \sin\theta_0)$，并设
$$ \theta(t) = \theta_0 + \int_a^t \mathbf{A}(\boldsymbol{\gamma}(s)) \cdot \boldsymbol{\gamma}'(s) \, ds . $$
则$\theta$是连续的，并且在每一段光滑部分上$\theta' = \mathbf{A}(\boldsymbol{\gamma}) \cdot \boldsymbol{\gamma}'$。我们证明：对每个$t$，$\theta(t)$都是$\boldsymbol{\gamma}(t)$的一个角。

设$J(x, y) = (-y, x)$是直角旋转，设$R(\varphi)$是转角为$\varphi$的旋转。则$\frac{d}{d\varphi} R(\varphi) = R(\varphi) J$，且$R(\varphi)$与$J$可交换。写成$\boldsymbol{\gamma} = (x, y)$。两个向量$\boldsymbol{\gamma}$和$J\boldsymbol{\gamma}$正交，长度都是$r$，因此在每一段光滑部分上
$$ \boldsymbol{\gamma}' = \frac{\boldsymbol{\gamma}' \cdot \boldsymbol{\gamma}}{r^2} \, \boldsymbol{\gamma} + \frac{\boldsymbol{\gamma}' \cdot J\boldsymbol{\gamma}}{r^2} \, J\boldsymbol{\gamma} = \frac{r'}{r} \, \boldsymbol{\gamma} + \theta' \, J\boldsymbol{\gamma} . $$
这里 $\boldsymbol{\gamma}' \cdot \boldsymbol{\gamma} = r r'$，因为 $r^2 = \boldsymbol{\gamma} \cdot \boldsymbol{\gamma}$，并且 $\boldsymbol{\gamma}' \cdot J\boldsymbol{\gamma} / r^2 = (-y x' + x y') / r^2 = \mathbf{A}(\boldsymbol{\gamma}) \cdot \boldsymbol{\gamma}' = \theta'$。

现在设$\mathbf{q}(t) = R(-\theta(t)) \, \boldsymbol{\gamma}(t) / r(t)$，点$\boldsymbol{\gamma}(t)$绕角度$\theta(t)$旋转后缩放至长度为1。在每一段光滑部分上，由乘积法则和链式法则得，
$$ \mathbf{q}' = R(-\theta) \Big( -\theta' \, \frac{J\boldsymbol{\gamma}}{r} + \frac{\boldsymbol{\gamma}'}{r} - \frac{r'}{r^2} \, \boldsymbol{\gamma} \Big) = R(-\theta) \Big( -\theta' \, \frac{J\boldsymbol{\gamma}}{r} + \frac{r'}{r^2} \, \boldsymbol{\gamma} + \theta' \, \frac{J\boldsymbol{\gamma}}{r} - \frac{r'}{r^2} \, \boldsymbol{\gamma} \Big) = \mathbf{0} . $$
所以$\mathbf{q}$在每一段上是常数，且由于它连续，因此在$[a, b]$上是常数。它在$a$处的值为$R(-\theta_0)(\cos\theta_0, \sin\theta_0) = (1, 0)$。所以$\boldsymbol{\gamma}(t) = r(t)(\cos\theta(t), \sin\theta(t))$对所有$t$成立。

这条曲线是闭合的，所以 $\boldsymbol{\gamma}(b) = \boldsymbol{\gamma}(a)$ 和 $(\cos\theta(b), \sin\theta(b)) = (\cos\theta_0, \sin\theta_0)$。两个角具有相同的余弦和相同的正弦，它们相差一个整数倍的 $2\pi$，所以 $\theta(b) - \theta_0 = 2\pi k$ 与 $k \in \mathbb{Z}$。但 $\theta(b) - \theta_0 = \oint_{\boldsymbol{\gamma}} \mathbf{A} \cdot d\mathbf{r}$，所以 $w(\boldsymbol{\gamma}, \mathbf{0}) = k$。
:::

证明中的函数$\theta$是沿曲线的连续角。环绕数是它的总变化除以$2\pi$。

::: proposition prop:li-winding-rules (环绕数的规则) {lean="none: the proof of rules 2 and 3 needs a potential of the angle field on a half plane, and it is long"}
设$\boldsymbol{\gamma}$是位于$\mathbb{R}^2$内的一个闭合分段光滑曲线，设$\mathbf{p}$是不在该曲线轨迹上的一个点。

1. $w(-\boldsymbol{\gamma}, \mathbf{p}) = -w(\boldsymbol{\gamma}, \mathbf{p})$.
2. 如果$\boldsymbol{\gamma}$的迹位于不包含$\mathbf{p}$的开半平面内，则$w(\boldsymbol{\gamma}, \mathbf{p}) = 0$。
3. 如果$\boldsymbol{\gamma}$的轨迹位于圆盘$B(\mathbf{c}, \rho)$内，且$\lVert \mathbf{p} - \mathbf{c} \rVert \ge \rho$，则$w(\boldsymbol{\gamma}, \mathbf{p}) = 0$。
:::

::: proof
第一部分是@thm:line-integral-reparametrization。对于第二部分，场$\mathbf{A}_{\mathbf{p}}$在半平面$H$上是闭的，因为$\mathbf{p} \notin H$，且$H$是凸的。由@thm:poincare-lemma，它在$H$上是保守的；由@thm:gradient-theorem，它沿闭合曲线$\boldsymbol{\gamma}$的线积分是0。对于第三部分，令$\mathbf{u} = (\mathbf{p} - \mathbf{c}) / \lVert \mathbf{p} - \mathbf{c} \rVert$。由柯西-施瓦茨不等式，半平面$\{\mathbf{x} : (\mathbf{x} - \mathbf{c}) \cdot \mathbf{u} < \rho\}$包含该圆盘；又因为$(\mathbf{p} - \mathbf{c}) \cdot \mathbf{u} = \lVert \mathbf{p} - \mathbf{c} \rVert \ge \rho$，它不包含$\mathbf{p}$。现在用第二部分的结果。
:::

在@exr:li-winding-constant中，你证明当$\mathbf{p}$移动而不穿过轨迹时，$w(\boldsymbol{\gamma}, \mathbf{p})$不变。结合第3部分，这证明远离曲线的所有点的环绕数都是0。在@exr:li-fta中，环绕数给出了代数基本定理的一个证明。第13章用格林公式计算环绕数。

计算机根据曲线上的一系列点求环绕数，方法是把@sec:li-integrals的规则@eq:li-polyline用于$\mathbf{A}_{\mathbf{p}}$。估算值不是恰好为整数，但误差很小，四舍五入就得到环绕数。对于有2000个点的蚶线，对应$\mathbf{p}_1$、$\mathbf{p}_2$、$\mathbf{p}_3$的估算值分别为$2.000007$、$1.000002$、$0.000000$（@exr:li-compute）。

::: remark rem:li-wire (空间中的一个带洞场)
场$\mathbf{B}(x, y, z) = \frac{1}{x^2 + y^2}(-y, x, 0)$在去掉$z$轴的$\mathbb{R}^3$上是闭的，这是由$\mathbf{A}$的计算以及它的分量不依赖于$z$得出的。它绕$z$轴的圆一周的线积分是$2\pi$，所以它不是保守场。除一个常数因子外，它就是通电长直导线周围的磁场。安培定律说，磁场沿一条闭合曲线的线积分与穿过该曲线的电流成正比。
:::

::: pitfall pit:li-winding-on-curve
环绕数$w(\boldsymbol{\gamma}, \mathbf{p})$只对不在轨迹上的点$\mathbf{p}$有定义。对于轨迹上的点，@eq:li-winding的被积函数分母为零，积分可能不存在。计算机即使有一列点，也会返回一个数，但这个数没有意义。
:::

::: check chk:li-winding
1. $(\cos 3t, -\sin 3t)$、$0 \le t \le 2\pi$绕原点的环绕数是多少？
2. 设$\boldsymbol{\gamma}$为正方形$[1, 2] \times [1, 2]$的边界。$w(\boldsymbol{\gamma}, \mathbf{0})$是什么？@prop:li-winding-rules的哪一部分给出它？
3. $\mathbf{A}$ 在右半平面 $\{x > 0\}$ 上是否保守？如果是，给出一个势函数。
:::
