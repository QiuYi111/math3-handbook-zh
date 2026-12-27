---
title: 练习
---

::: exercise exr:lag-practice {level=1}
用@sec:lag-theorem的方法求最大值和最小值，以及取到这些值的点。

1. $f(x, y) = x^2 y$在圆$x^2 + y^2 = 3$上。
2. $f(x, y, z) = x - 2y + 2z$在球面$x^2 + y^2 + z^2 = 9$上。
3. $f(x, y) = x^2 + y^2$ 在曲线 $x^4 + y^4 = 1$ 上。与 @ex:lag-quartic 比较。
:::

::: exercise exr:lag-ellipse-distance {level=1}
曲线$x^2 + xy + y^2 = 3$是一个椭圆。求椭圆上离原点最近和最远的点，以及这两个距离。
:::

::: exercise exr:lag-can {level=1}
一个封闭的罐子是半径为$r$、高为$h$的圆柱，有顶盖和底。它的体积是固定数$V$。证明当$h = 2r$时表面积最小，即高等于直径时最小。先证明最小表面积存在。
:::

::: exercise exr:lag-two-constraints-practice {level=1}
在平面$x + y + z = 1$与柱面$y^2 + z^2 = 4$的交线上，求函数$f(x, y, z) = x + 2y$的极值。
:::

::: exercise exr:lag-weighted-am-gm {level=2}
设$w_1, \dots, w_n$是正数，满足$w_1 + \dots + w_n = 1$。证明对所有的正数$x_1, \dots, x_n$，
$$ x_1^{w_1} x_2^{w_2} \cdots x_n^{w_n} \le w_1 x_1 + w_2 x_2 + \dots + w_n x_n , $$
等号仅在所有的$x_i$都相等时成立。仿照@prop:lag-am-gm的证明。$w_i = 1/n$的情形就是该命题。
:::

::: exercise exr:lag-plane-distance {level=2}
设$\mathbf{a} \ne \mathbf{0}$是$\mathbb{R}^n$中的向量，$b$是一个数，$\mathbf{p}$是一个点。用乘子求超平面$\mathbf{a} \cdot \mathbf{x} = b$上离$\mathbf{p}$最近的点，并证明距离为$|\mathbf{a} \cdot \mathbf{p} - b| / \lVert \mathbf{a} \rVert$。与@prop:rn-distance-hyperplane比较。
:::

::: exercise exr:lag-snell {level=2}
光线从点$A = (0, a)$出发，位于直线$y = 0$上方，到达点$B = (d, -b)$，位于该直线下方，路径满足$a, b, d > 0$。光线在直线以上部分的速度为$v_1$，在直线以下部分的速度为$v_2$，其路径为耗时最短的路径，在两侧均为直线段。设$\theta_1$和$\theta_2$分别为两条直线段与竖直方向的夹角。

1. 将时间$T$表示为$\theta_1$和$\theta_2$的函数，并将路径在$B$结束的条件写成关于$\theta_1$和$\theta_2$的约束。
2. 用乘数证明，在最短时间内有 $\sin\theta_1 / v_1 = \sin\theta_2 / v_2$。这是斯涅尔折射定律。
:::

::: exercise exr:lag-entropy {level=2}
对于$p_1, \dots, p_n > 0$与$p_1 + \dots + p_n = 1$，熵为$H(\mathbf{p}) = -\sum_{i} p_i \ln p_i$。

1. 证明满足$\nabla H = \lambda \nabla g$且$g = p_1 + \dots + p_n$的唯一点是$p_1 = \dots = p_n = 1/n$，并求出该点的$H$。
2. 用$0 \ln 0 = 0$把$H$延拓到所有$p_i \ge 0$的闭集上，并证明它在该闭集上连续。用关于$n$的归纳法证明其最大值为$\ln n$。在归纳步骤中，证明最大值不在某个$p_i = 0$的点处取得。
:::

::: exercise exr:lag-multiplier-rate {level=2}
对每道题，求$M(c)$作为$c > 0$的函数的最大值，求最大值点处的乘数$\lambda(c)$，并验证@prop:lag-multiplier-rate，即$M'(c) = \lambda(c)$。

1. 求$f(x, y) = x + y$在圆$x^2 + y^2 = c$上的最大值和最小值。
2. 在直线$x + y = c$上求$f(x, y) = xy$的极值，其中$x, y > 0$。
:::

::: exercise exr:lag-disc-practice {level=2}
求$f(x, y) = x^2 - y^2 + y$在闭单位圆盘上的最大值和最小值。对每个满足方程组的边界点，给出乘子，并对照@prop:lag-boundary-sign检查符号。内部使梯度为零的点是什么类型的点？
:::

::: exercise exr:lag-second-eigenvalue {level=3}
设$A$是实对称$n \times n$矩阵，且$Q(\mathbf{x}) = \mathbf{x} \cdot A\mathbf{x}$。设$\mathbf{v}_1$是单位向量，使$Q$在单位球面上取得最大值$\lambda_1$，如@prop:rayleigh-quotient-extremum所示。

1. 证明$Q$在集合$\{\lVert \mathbf{x} \rVert = 1, \ \mathbf{x} \cdot \mathbf{v}_1 = 0\}$上取得最大值$\lambda_2$，并证明两个约束条件在该点处的梯度彼此独立。
2. 设$\mathbf{u}$是$\lambda_2$取到的点。证明$A\mathbf{u} = \lambda_2 \mathbf{u}$。利用$\mathbf{v}_1 \cdot A\mathbf{u} = A\mathbf{v}_1 \cdot \mathbf{u}$。
3. 求$\lambda_1$、$\mathbf{v}_1$、$\lambda_2$和$\mathbf{u}$：
$$ A = \begin{pmatrix} 4 & 1 & 0 \\ 1 & 4 & 0 \\ 0 & 0 & 2 \end{pmatrix} . $$
:::

::: exercise exr:lag-degenerate {level=3}
设$f(x, y) = x^2 + y^2$，$g(x, y) = (x - 1)^3 - y^2$。

1. 证明在曲线 $g = 0$ 上，表达式 $f$ 的最小值为 1，出现在点 $(1, 0)$。
2. 证明系统 $\nabla f = \lambda \nabla g$、$g = 0$无解。
3. 证明在$(1, 0)$处存在数$\mu$和$\lambda$，不同时为零，且满足$\mu \nabla f = \lambda \nabla g$。再证明：设$f$和$g$是$C^1$函数，定义在$\mathbb{R}^n$的一个开集上，则无论$\nabla g$在该点是否为零，这条较弱的规则在$f$于$\{g = c\}$上的每个局部极值点处都成立。
:::

::: exercise exr:lag-lean {level=3 lean=true}
Mathlib以@exr:lag-degenerate的弱形式陈述拉格朗日规则。对一个约束条件，该形式为`IsLocalExtrOn.exists_multipliers_of_hasStrictFDerivAt_1d`。设`f`在集合`{x | g x = g a}`上的`a`处取得局部极值，且`f`和`g`在`a`处分别有导数`f'`和`g'`。则存在不同时为零的数`μ`和`ν`，使得`μ • g' + ν • f' = 0`。这里`f'`和`g'`是从空间`E`到`ℝ`的线性映射，不是梯度；`HasStrictFDerivAt`是一种强可微性，每个$C^1$函数都具有它。在Lean中证明@thm:lagrange-one-constraint的形式：若进一步有`g' ≠ 0`，则存在实数`c`，使得`f' = c • g'`。
:::

::: lean exr:lag-lean
:::

::: exercise exr:lag-second-order {level=3}
设$f$和$g$在$\mathbb{R}^n$的一个开集上属于类$C^2$，设$\mathbf{a}$为一点，满足$g(\mathbf{a}) = c$和$\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$，且设$L = f - \lambda (g - c)$。

1. 设$\boldsymbol{\gamma}$是取值在$\{g = c\}$中的$C^2$曲线，满足$\boldsymbol{\gamma}(0) = \mathbf{a}$和$\boldsymbol{\gamma}'(0) = \mathbf{v}$。证明
$$ \frac{d^2}{dt^2} f(\boldsymbol{\gamma}(t)) \Big|_{t=0} = \mathbf{v} \cdot H_L(\mathbf{a}) \, \mathbf{v} , $$
其中$H_L$是$L$关于$\mathbf{x}$的海森矩阵（@def:hessian），且$\lambda$固定。同样对$g(\boldsymbol{\gamma}(t)) = c$求两次导数。
2. 可得，若$\mathbf{v} \cdot H_L(\mathbf{a}) \mathbf{v} < 0$，则$f(\boldsymbol{\gamma}(t))$在$t = 0$处有严格局部极大值。
3. 在$(1, 1)$处检查$f = xy$和$g = x^2 + y^2 = 2$，并用$\boldsymbol{\gamma}(t) = \big(\sqrt2 \cos(\pi/4 + t), \sqrt2 \sin(\pi/4 + t)\big)$进行验证。
:::

::: exercise exr:lag-isoperimetric-polygon {level=4 source=heath1921}
古希腊几何学家芝诺多罗斯（公元前二世纪）证明了：在给定周长的$n$边形中，正多边形的面积最大。他的著作已失传，但其内容由亚历山大的提奥和帕普斯保存了下来。本题用乘数法证明两个情形。设$n \ge 3$。

1. 内接于单位圆且包含圆心的多边形，其圆心角$\theta_1, \dots, \theta_n$满足$[0, \pi]$和$\theta_1 + \dots + \theta_n = 2\pi$，面积为$A = \tfrac12 \sum_i \sin\theta_i$。证明$A$在这组角度上取得最大值，且最大值不在$\theta_i = 0$或$\theta_i = \pi$的点处取得，并证明在最大值点处所有$\theta_i$都相等。所以，正$n$边形面积最大，为$\tfrac{n}{2} \sin(2\pi/n)$。
2. 内切圆半径为$r$的多边形，面积为$A = r^2 \sum_i \tan\alpha_i$，周长为$p = 2r \sum_i \tan\alpha_i$。这里$\alpha_i$是圆心角的一半，该圆心角所对的边是第$i$条边，因此$0 < \alpha_i < \pi/2$且$\alpha_1 + \dots + \alpha_n = \pi$。证明$A = p^2 / (4 \sum_i \tan\alpha_i)$。
3. 证明$F(\boldsymbol{\alpha}) = \sum_i \tan\alpha_i$在此集合上有最小值，且最小值在某个所有$\alpha_i > 0$都相等的点处取得；此时所有$\alpha_i$都相等。由此可得$A \le p^2 / (4n \tan(\pi/n))$，且仅当为正$n$边形时取等号。
4. 证明$n \tan(\pi/n) > \pi$，所以每个这样的多边形的面积都小于周长相同的圆的面积；并且当$n \to \infty$时，这个上界趋于该圆的面积$p^2/(4\pi)$。
:::
