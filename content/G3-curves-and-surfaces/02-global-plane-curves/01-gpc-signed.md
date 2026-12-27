---
title: 有向曲率与角函数
---

在平面中，一条曲线可以向左或向右弯曲，而第一章中的曲率无法区分这两种情况。本节为曲率赋予符号。它将单位切向量表示为$(\cos\theta, \sin\theta)$，其中$\theta$是连续的角度，并表明有符号的曲率就是这个角度的变化率。借助角度，可以通过两个积分由曲率写出平面曲线。

全章中，$J(x, y) = (-y, x)$表示平面绕$\pi/2$的旋转，如同N2所述。对于角度$\alpha$，记为$\mathbf{e}(\alpha) = (\cos\alpha, \sin\alpha)$，因此有$J\mathbf{e}(\alpha) = \mathbf{e}(\alpha + \pi/2)$。如同第一章，$\boldsymbol{\beta}$是一条以弧长参数化的曲线，其弧长为$\mathbf{T} = \boldsymbol{\beta}'$，而$\boldsymbol{\gamma}$是一条任意参数的正则曲线。

## 有符号曲率

设$\boldsymbol{\beta}$为一类$C^2$的单位速度平面曲线。由于$\mathbf{T} \cdot \mathbf{T} = 1$，导数$\mathbf{T}'$与$\mathbf{T}$垂直，因此是$J\mathbf{T}$的倍数。

::: definition def:gpc-signed-curvature (有符号曲率)
**曲率**是单位速度平面曲线$\boldsymbol{\beta}$属于$C^2$类的函数$\kappa_s$，其为
$$ \mathbf{T}'(s) = \kappa_s(s)\, J\mathbf{T}(s) , \qquad \text{that is,} \qquad \kappa_s = \mathbf{T}' \cdot J\mathbf{T} = \det(\mathbf{T}, \mathbf{T}') . $$ {#eq:gpc-signed}
:::

::: lean def:gpc-signed-curvature
:::

曲率是$\kappa = \lVert \mathbf{T}' \rVert = \lvert \kappa_s \rvert$。符号表示曲线转向哪一侧：$\kappa_s > 0$处向左转，即逆时针方向；$\kappa_s < 0$处向右转。N2 把这个函数记作$k$（@eq:cur-signed-curvature）。在$\kappa_s \ne 0$处，主法向量是$\mathbf{N} = \pm J\mathbf{T}$，其符号与$\kappa_s$一致。法向量$J\mathbf{T}$处处连续，即使在曲线有拐点、$\mathbf{N}$发生跳跃的地方也是如此。

::: proposition prop:gpc-signed-formula (任意参数下的有符号曲率)
设$\boldsymbol{\gamma}(t) = (x(t), y(t))$为一类$C^2$的平面正则曲线。在$\boldsymbol{\gamma}$的弧长参数下，其有向曲率是
$$ \kappa_s = \frac{\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'')}{\lVert \boldsymbol{\gamma}' \rVert^3} = \frac{x'y'' - y'x''}{(x'^2 + y'^2)^{3/2}} . $$ {#eq:gpc-signed-formula}
:::

::: proof
设 $v = \lVert \boldsymbol{\gamma}' \rVert$，所以 $\mathbf{T} = \boldsymbol{\gamma}'/v$ 和 $d/ds = (1/v)\,d/dt$。则
$$ \frac{d\mathbf{T}}{ds} = \frac{1}{v}\Big( \frac{\boldsymbol{\gamma}''}{v} - \frac{v'}{v^2}\boldsymbol{\gamma}' \Big) . $$
行列式对每一列都是线性的，并且$\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}') = 0$。因此$\det(\mathbf{T}, d\mathbf{T}/ds) = \det(\boldsymbol{\gamma}'/v, \boldsymbol{\gamma}''/v^2) = \det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'')/v^3$。
:::

::: example ex:gpc-signed-examples (圆、椭圆与图形)
圆$(r\cos t, r\sin t)$有$\boldsymbol{\gamma}' = (-r\sin t, r\cos t)$和$\boldsymbol{\gamma}'' = (-r\cos t, -r\sin t)$，所以判别式是$r^2$和$\kappa_s = r^2/r^3 = 1/r$。顺时针运行，如$(r\cos t, -r\sin t)$，它有$\kappa_s = -1/r$。

椭圆$(a\cos t, b\sin t)$具有$a, b > 0$，因此有$\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'') = ab\sin^2 t + ab\cos^2 t = ab$，所以
$$ \kappa_s(t) = \frac{ab}{(a^2\sin^2 t + b^2\cos^2 t)^{3/2}} . $$ {#eq:gpc-ellipse-curvature}
对于$a > b$而言，它在长轴的两端$a/b^2$最大，在短轴的两端$t = 0, \pi$最小，而在短轴两端$b/a^2$最小。

函数$(t, f(t))$的图形属于$C^2$类，具有$\kappa_s = f''/(1 + f'^2)^{3/2}$。其符号与$f''$相同，因此在$f$为凸时，图像向左弯曲。
:::

曲率的符号取决于曲线的走向。如果$\tilde{\boldsymbol{\beta}}(s) = \boldsymbol{\beta}(-s)$，则$\tilde{\mathbf{T}}(s) = -\mathbf{T}(-s)$且$\tilde{\mathbf{T}}'(s) = \mathbf{T}'(-s)$，因此$\tilde\kappa_s(s) = \det(-\mathbf{T}, \mathbf{T}')(-s) = -\kappa_s(-s)$。适当的刚体运动保持$\kappa_s$，而反射会使其符号改变，如同在@prop:scv-invariance（@exr:gpc-reflection-sign）中的扭转一样。

## 角度函数

平面曲线的单位切向量是单位圆上的一个点$S^1$，因此在每一个$s$处都有一个角度$\alpha$，与$\mathbf{T}(s) = \mathbf{e}(\alpha)$相关。该角度仅在$2\pi$的倍数范围内确定。我们希望选择一个角度，使其随着$s$连续变化。

::: definition def:gpc-angle-function (角度函数)
设$K \subseteq \mathbb{R}^m$，设$\boldsymbol{\varphi} : K \to S^1$连续。函数$\theta : K \to \mathbb{R}$是$\boldsymbol{\varphi}$的一个**角函数**，当且仅当对所有$\mathbf{p} \in K$有$\boldsymbol{\varphi}(\mathbf{p}) = \mathbf{e}(\theta(\mathbf{p}))$。平面正则曲线的角函数是其单位切向量的角函数。
:::

::: lean def:gpc-angle-function
:::

证明角函数存在性利用了两个单位向量$\mathbf{u}$和$\mathbf{w}$满足$\mathbf{u} \cdot \mathbf{w} > 0$的一个简单事实。将
$$ \operatorname{ang}(\mathbf{u}, \mathbf{w}) = \arcsin \det(\mathbf{u}, \mathbf{w}) \in (-\pi/2, \pi/2) . $$ {#eq:gpc-ang}
向量$\mathbf{u}$和$J\mathbf{u}$构成一个正交归一基，且$\mathbf{w} = (\mathbf{u} \cdot \mathbf{w})\mathbf{u} + \det(\mathbf{u}, \mathbf{w})\,J\mathbf{u}$。取$\delta = \operatorname{ang}(\mathbf{u}, \mathbf{w})$，第二个系数是$\sin\delta$，第一个系数是$1 - \sin^2\delta$的正根$\cos\delta$。由于$\mathbf{e}(\alpha + \delta) = \cos\delta\,\mathbf{e}(\alpha) + \sin\delta\,J\mathbf{e}(\alpha)$，我们得到
$$ \mathbf{u} = \mathbf{e}(\alpha) \implies \mathbf{w} = \mathbf{e}\big(\alpha + \operatorname{ang}(\mathbf{u}, \mathbf{w})\big) . $$ {#eq:gpc-ang-step}
函数$\operatorname{ang}$在满足$\mathbf{u} \cdot \mathbf{w} > 0$和$\operatorname{ang}(\mathbf{u}, \mathbf{u}) = 0$的数对集合上连续。

::: theorem thm:gpc-lifting (角函数的存在性与唯一性) {lean="none: this library has only the uniqueness of the angle function, not its existence"}
设$K \subseteq \mathbb{R}^m$为紧致且凸集，设$\boldsymbol{\varphi} : K \to S^1$为连续函数，设$\mathbf{p}_0 \in K$，且设$\theta_0$为一个具有$\boldsymbol{\varphi}(\mathbf{p}_0) = \mathbf{e}(\theta_0)$的角。则$\boldsymbol{\varphi}$恰好有一个角函数$\theta$，满足$\theta(\mathbf{p}_0) = \theta_0$。
:::

::: proof
唯一性。设$\theta$和$\tilde\theta$是两个这样的角函数。对每个$\mathbf{p}$，$\mathbf{e}(\theta(\mathbf{p})) = \mathbf{e}(\tilde\theta(\mathbf{p}))$，所以$g = (\theta - \tilde\theta)/2\pi$取整数值。对于$\mathbf{p} \in K$，从$\mathbf{p}_0$到$\mathbf{p}$的线段位于$K$内，且$g$在此线段上连续。由中间值定理（@thm:intermediate-value），$g$在此线段上为常数，因此$g(\mathbf{p}) = g(\mathbf{p}_0) = 0$。

存在性。由@thm:uniform-continuity-rn，$\boldsymbol{\varphi}$在$K$上一致连续，所以存在$\delta > 0$，使得当$\lVert \mathbf{p} - \mathbf{q} \rVert < \delta$时，$\lVert \boldsymbol{\varphi}(\mathbf{p}) - \boldsymbol{\varphi}(\mathbf{q}) \rVert < \sqrt{2}$。对单位向量，有$\lVert \mathbf{u} - \mathbf{w} \rVert^2 = 2 - 2\,\mathbf{u} \cdot \mathbf{w}$，所以此时$\boldsymbol{\varphi}(\mathbf{p}) \cdot \boldsymbol{\varphi}(\mathbf{q}) > 0$。集合$K$有界，设其直径为$D$。取整数$n$，使$D/n < \delta$。对$\mathbf{p} \in K$，令$\mathbf{p}_k = \mathbf{p}_0 + \frac{k}{n}(\mathbf{p} - \mathbf{p}_0)$，其中$k = 0, \dots, n$。这些点都在$K$中，因为$K$是凸的，而且$\lVert \mathbf{p}_k - \mathbf{p}_{k-1} \rVert \le D/n < \delta$。定义
$$ \theta(\mathbf{p}) = \theta_0 + \sum_{k=1}^{n} \operatorname{ang}\big(\boldsymbol{\varphi}(\mathbf{p}_{k-1}), \boldsymbol{\varphi}(\mathbf{p}_k)\big) . $$
由@eq:gpc-ang-step并对$k$归纳，得$\boldsymbol{\varphi}(\mathbf{p}_k) = \mathbf{e}(\theta_0 + \text{the first } k \text{ terms})$，所以$\boldsymbol{\varphi}(\mathbf{p}) = \mathbf{e}(\theta(\mathbf{p}))$。每个$\mathbf{p}_k$都连续依赖于$\mathbf{p}$，且每一对相邻值的点积为正，所以每一项在$\mathbf{p}$中都连续。当$\mathbf{p} = \mathbf{p}_0$时，所有项都由$\operatorname{ang}(\mathbf{u}, \mathbf{u}) = 0$给出，所以$\theta(\mathbf{p}_0) = \theta_0$。
:::

对$[a, b]$上的正则曲线，我们使用$K = [a, b]$的情形。同一条曲线的两个角函数相差常数$2\pi k$，因为由唯一性，每个角函数都由它在$a$处的值确定。在开区间上，角函数也存在：在递增的紧区间序列上构造它们，由唯一性它们是一致的。@sec:gpc-rotation-index用到矩形上的定理，@sec:gpc-turning-tangents用到三角形上的定理。

::: proposition prop:gpc-angle-derivative (角度的变化率等于曲率。)
设$\boldsymbol{\beta}$是$C^2$类的单位速度平面曲线，$\theta$是它的角函数。则$\theta$是$C^1$类的，且$\theta' = \kappa_s$。
:::

::: proof
固定$s_1$。对$s_1$附近的$s$，有$\mathbf{T}(s_1) \cdot \mathbf{T}(s) > 0$，由@eq:gpc-ang-step知$\theta(s_1) + \operatorname{ang}(\mathbf{T}(s_1), \mathbf{T}(s))$在那里是角函数。它在$s_1$处与$\theta$一致，所以由唯一性，在$s_1$附近它与$\theta$相等。反正弦函数的导数是$1/\sqrt{1 - y^2}$，而在$s = s_1$处$\det(\mathbf{T}(s_1), \mathbf{T}(s)) = 0$。所以$\theta'(s_1) = \det(\mathbf{T}(s_1), \mathbf{T}'(s_1)) = \kappa_s(s_1)$，且$\kappa_s$连续。
:::

::: lean prop:gpc-angle-derivative
:::

## 由曲率构造曲线

在空间中，第一章需要一个关于线性方程组的定理，才能从$\kappa$和$\tau$重建一条曲线。在平面中，角度将问题转化为两个积分，且不需要条件$\kappa > 0$。

::: theorem thm:gpc-plane-fundamental (平面曲线的基本定理) {lean="none: this library has only the existence of the curve for the whole line, not the uniqueness up to a rigid motion"}
设$\kappa$在区间$I$上连续，设$s_0 \in I$，并设$\mathbf{p}_0 \in \mathbb{R}^2$和$\theta_0 \in \mathbb{R}$。令
$$ \theta(s) = \theta_0 + \int_{s_0}^{s} \kappa(u)\,du , \qquad \boldsymbol{\beta}(s) = \mathbf{p}_0 + \int_{s_0}^{s} \mathbf{e}(\theta(u))\,du . $$ {#eq:gpc-rebuild}
则$\boldsymbol{\beta}$是$C^2$类的单位速度曲线，其有向曲率为$\kappa$，并且$\boldsymbol{\beta}(s_0) = \mathbf{p}_0$、$\mathbf{T}(s_0) = \mathbf{e}(\theta_0)$。在$I$上具有有向曲率$\kappa$的每条单位速度曲线，都是$\boldsymbol{\beta}$经一次适当刚体运动得到的像。
:::

::: proof
根据微积分基本定理，$\boldsymbol{\beta}' = \mathbf{e}(\theta)$，其长度为$1$，且$\mathbf{T}' = \theta'\,J\mathbf{e}(\theta) = \kappa\,J\mathbf{T}$。因此$\boldsymbol{\beta}$的有向曲率是$\kappa$，在$s_0$处的值是正确的。

设$\tilde{\boldsymbol{\beta}}$为另一条单位速度曲线，其有向曲率是$\kappa$，设$\tilde\theta$为其一个角度函数。由@prop:gpc-angle-derivative、$\tilde\theta' = \kappa = \theta'$可知，故$\tilde\theta = \theta + c$对常数$c$成立。设$R$为旋转$c$，使得$R\,\mathbf{e}(\alpha) = \mathbf{e}(\alpha + c)$成立。则$\tilde{\mathbf{T}} = \mathbf{e}(\theta + c) = R\mathbf{T}$，因此$\tilde{\boldsymbol{\beta}} - R\boldsymbol{\beta}$的导数是$\mathbf{0}$，且为常数$\mathbf{b}$。映射$\mathbf{x} \mapsto R\mathbf{x} + \mathbf{b}$是一个恰当的刚体运动（@def:scv-rigid-motion）。
:::

::: example ex:gpc-clothoid (欧拉螺线)
取$\kappa(s) = s$，其中$s_0 = 0$、$\mathbf{p}_0 = \mathbf{0}$和$\theta_0 = 0$。则$\theta(s) = s^2/2$，并且
$$ \boldsymbol{\beta}(s) = \Big( \int_0^s \cos\frac{u^2}{2}\,du , \; \int_0^s \sin\frac{u^2}{2}\,du \Big) . $$
这条曲线称为[欧拉螺线]{.idx}或羊角螺线，其曲率与弧长成正比，所以道路和铁路的设计者用它连接直线和曲线。换元$w = u^2/2$把第一个积分化为$\int \cos w\,(2w)^{-1/2}\,dw$。在$\cos w$的相邻零点之间，这个积分的各段符号交替变化且逐渐缩小，所以当$s \to \infty$时它收敛，第二个积分也收敛。这两个极限是菲涅耳积分，都等于$\sqrt{\pi}/2$，这个值我们不加证明地采用。曲线盘旋趋向点$\pm(\sqrt{\pi}/2, \sqrt{\pi}/2)$，因为$\kappa$是奇函数，且$\boldsymbol{\beta}(-s) = -\boldsymbol{\beta}(s)$。@fig:gpc-angle展示了这条曲线及其角函数。
:::

::: figure fig:gpc-angle {fig=g3-gpc-angle width=1.0}
左：@ex:gpc-clothoid的欧拉螺线，其中$-3.5 \le s \le 3.5$，以及它在$s = -2, -1, 0, 1, 2$处的单位切向量。右：它的角函数$\theta(s) = s^2/2$。在$s = \pm\sqrt{2\pi} \approx \pm 2.51$处，角度为$\pi$，切向量指向$(-1, 0)$方向。
:::

对于一般的$\kappa$，@eq:gpc-rebuild中的积分没有闭式解。计算机使用数值积分法则来求解它们，这种方法比@alg:scv-rebuild中的龙格-库塔法更简单。

::: check chk:gpc-signed
1. 求抛物线$(t, t^2)$及$(t, -t^2)$在$t = 0$处的有向曲率。
2. 使用@eq:gpc-rebuild与$\kappa(s) = 1/(1 + s^2)$、$s_0 = 0$、$\mathbf{p}_0 = \mathbf{0}$和$\theta_0 = 0$。证明$\boldsymbol{\beta}(s) = (\operatorname{arsinh} s, \sqrt{1 + s^2} - 1)$，是函数$\cosh x - 1$的图像的一部分。
3. 一条曲线在$[0, 1]$处的角函数具有$\theta(0) = 0.3$。同一曲线在$0$处的另一个角函数可以取哪些值？
:::
