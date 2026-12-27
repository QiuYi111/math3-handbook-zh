---
title: 练习
---

::: exercise exr:inv-exp-map {level=1}
设$\mathbf{f}(x, y) = (e^x \cos y, \ e^x \sin y)$，它表示复指数函数$z \mapsto e^z$在实坐标下的形式。

1. 计算 $D\mathbf{f}(x, y)$，并证明 $\det D\mathbf{f}(x, y) = e^{2x}$，因此 $\mathbf{f}$在平面内每一点都是局部微分同胚。
2. 证明$\mathbf{f}$在$\mathbb{R}^2$上不是单射。
3. 设$\mathbf{g}$是$\mathbf{f}$在$\mathbf{f}(0, \pi/2) = (0, 1)$附近的局部反函数，且满足$\mathbf{g}(0, 1) = (0, \pi/2)$。求$D\mathbf{g}(0, 1)$。
:::

::: exercise exr:inv-implicit-apply {level=1}
对每个方程和点，判断隐函数定理是否在点的附近把$y$确定为关于$x$的$C^1$函数$\varphi$。如果可以，求出该点处的$\varphi'$。

1. $x^3 + y^3 - 3xy = 0$在$(\tfrac32, \tfrac32)$。
2. $x^3 + y^3 - 3xy = 0$在$(0, 0)$。
3. $x e^y + y = 0$在$(0, 0)$。
:::

::: exercise exr:inv-regular-values {level=1}
设 $F(x, y) = x^2 - y^2$。

1. 求$F$的临界点和临界值。其中哪些值是正则值？
2. 画出等值线 $F = 1$、$F = 0$ 和 $F = -1$。其中哪一条在每一点都是光滑曲线？
3. 求水平集$F = 1$在$(\sqrt2, 1)$处的切空间。
:::

::: exercise exr:inv-contraction-practice {level=1}
设 $\mathbf{g}(x, y) = \big(\tfrac14(1 + \cos y), \ \tfrac14 \sin x + \tfrac12\big)$。

1. 证明在每一点处 $\lVert D\mathbf{g}(x, y) \rVert \le \tfrac14$ 成立，因此 $\mathbf{g}$ 是 $\mathbb{R}^2$ 的收缩。
2. 由$\mathbf{x}_0 = (0, 0)$计算$\mathbf{x}_1$和$\mathbf{x}_2$。
3. @eq:inv-contraction-error要求多少步，才能使误差低于$10^{-6}$？
:::

::: exercise exr:inv-newton-one-step {level=1}
对于系统$x^2 + y^2 = 4$，@ex:inv-newton-circle中的$xy = 1$：

1. 从$(2, 0)$进行一步牛顿法迭代。
2. 解释牛顿法为什么不能从$(1, 1)$开始。圆$x^2 + y^2 = r^2$与双曲线$xy = c$在直线$y = x$上怎样相交？
:::

::: exercise exr:inv-second-derivative {level=2}
设$F$属于$C^2$类，满足$F(a, b) = 0$和$F_y(a, b) \ne 0$，令$\varphi$为@thm:implicit-function-two-variables中的隐函数。

1. 证明$\varphi$属于$C^2$类，且
$$ \varphi'' = -\frac{F_{xx} F_y^2 - 2F_{xy} F_x F_y + F_{yy} F_x^2}{F_y^3} , $$
在$(x, \varphi(x))$处取偏导数。
2. 用$(0.6, 0.8)$检查圆$x^2 + y^2 = 1$的公式。
:::

::: exercise exr:inv-not-c1 {level=2}
设对$x \ne 0$，$f(x) = x + 2x^2 \sin(1/x)$；且$f(0) = 0$。

1. 证明$f$在$\mathbb{R}$上可导，且$f'(0) = 1$。
2. 证明对每个正整数$k$，$f'(1/(2\pi k)) = -1$和$f'(1/((2k + 1)\pi)) = 3$成立。
3. 证明$f$在任何区间$(-\delta, \delta)$上都不是单射的。@thm:inverse-function中的哪一个假设不成立？
:::

::: exercise exr:inv-polar-inverse {level=2}
设$\mathbf{P}(r, \theta) = (r\cos\theta, r\sin\theta)$为极坐标映射（@def:polar-map）。

1. 利用@prop:inverse-derivative-rn，用$x$、$y$和$r$表示：求$r$和$\theta$分别对$x$和$y$的偏导数。
2. 验证$\partial r/\partial x$的方法是对$r = \sqrt{x^2 + y^2}$求导。
3. 证明 $\partial \theta / \partial x$ 不等于 $1/(\partial x / \partial \theta)$，并说明原因。
:::

::: exercise exr:inv-space-curve {level=2}
曲面$x^2 + y^2 + z^2 = 3$与曲面$x^2 - y^2 + z = 1$在点$(1, 1, 1)$处相交于一条曲线。

1. 证明$(1, 1, 1)$是$\mathbf{F}(x, y, z) = (x^2 + y^2 + z^2, \ x^2 - y^2 + z)$的正则点。
2. 求曲线在$(1, 1, 1)$处的切线。
3. 哪些变量可以作为曲线在$(1, 1, 1)$附近的参数？求出$dy/dx$和$dz/dx$。
:::

::: exercise exr:inv-one-variable {level=2}
设$f \colon \mathbb{R} \to \mathbb{R}$属于$C^1$类，且对所有$x$都有$f'(x) \ne 0$。证明$f$是一一映射，$f(\mathbb{R})$是开区间$J$，且$f$是$\mathbb{R}$到$J$的微分同胚。与@exr:inv-exp-map比较：为什么该论证在平面上不成立？
:::

::: exercise exr:inv-cusp {level=2}
设 $\mathbf{f}(x, y) = (x, \ y^3 + xy)$。

1. 求$\det D\mathbf{f} = 0$所表示的集合。画出该集合。
2. 对于$t > 0$，找出三个像为$(-t^2, 0)$的点。得出结论：$\mathbf{f}$在原点附近的任何圆盘上都不是一一对应的。
3. 证明$\mathbf{f}$在半平面$x > 0$上是一对一的。
:::

::: exercise exr:inv-perturbation {level=2}
设$A$为可逆的$n \times n$矩阵，设$N$为$n \times n$矩阵，且$\lVert A^{-1} \rVert \, \lVert N - A \rVert \le \theta < 1$。

1. 证明$N$可逆，并且$\lVert N^{-1} \rVert \le \lVert A^{-1} \rVert / (1 - \theta)$。
2. 证明 $\lVert N^{-1} - A^{-1} \rVert \le \lVert A^{-1} \rVert^2 \, \lVert N - A \rVert / (1 - \theta)$。得出映射 $M \mapsto M^{-1}$在可逆矩阵上是连续的。
:::

::: exercise exr:inv-newton-compute {level=2}
使用@sec:inv-newton的函数`Solve`，或自编程序来求该系统的解
$$ x^2 + y^2 + z^2 = 6, \qquad x + y + z = 4, \qquad x = z^3 . $$

1. 从$(2, 2, 0)$和$(2, 1, 1)$出发运行牛顿法。展示两个初值导致两个不同的解，并验证$(1, 2, 1)$是其中之一。
2. 打印误差 $e_k = \lVert \mathbf{x}_k - \mathbf{p} \rVert$，绘制 $\log_{10} e_k$ 对 $k$ 的图像，并在最后几步附近检查误差是否大致呈平方关系。
3. 起点$(1.5, 1.5, 1.5)$为何失效。
:::

::: exercise exr:inv-from-implicit {level=3}
@sec:inv-implicit由反函数定理推出隐函数定理。证明其逆命题：由@thm:implicit-function推出@thm:inverse-function。设$\mathbf{f} \colon U \to \mathbb{R}^n$属于$C^1$类，且$D\mathbf{f}(\mathbf{a})$可逆。对定义在$\mathbb{R}^n \times U$上的$\mathbf{F}(\mathbf{y}, \mathbf{x}) = \mathbf{f}(\mathbf{x}) - \mathbf{y}$应用隐函数定理，解出$\mathbf{x}$。构造反函数定理中的开集$V$和$W$，并证明$\mathbf{f}$把$V$一一映到$W$上，且其逆属于$C^1$类。
:::

::: exercise exr:inv-system-near {level=3}
这个系统
$$ x + y + z + u^2 = 0, \qquad x - y + z + u + z^3 = 0 $$
在$\mathbb{R}^4$的原点处成立。

1. 证明在原点附近，该系统把$x$和$y$定义为$(z, u)$的$C^1$函数，并求出它们在原点处的四个偏导数。
2. 用它们估计满足$z = 0.1$和$u = 0.2$的解，并与精确解比较。
3. 在原点处，定理适用于哪些变量对？证明该系统在原点附近不能将$x$和$z$表示为$C^1$关于$(y, u)$的函数。
:::

::: exercise exr:inv-global-lipschitz {level=3}
设$\mathbf{g} \colon \mathbb{R}^n \to \mathbb{R}^n$满足$\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$与$L < 1$，且设$\mathbf{f}(\mathbf{x}) = \mathbf{x} + \mathbf{g}(\mathbf{x})$。

1. 证明$\mathbf{f}$是$\mathbb{R}^n$到$\mathbb{R}^n$的双射，且其逆满足$\lVert \mathbf{f}^{-1}(\mathbf{y}) - \mathbf{f}^{-1}(\mathbf{y}') \rVert \le \lVert \mathbf{y} - \mathbf{y}' \rVert/(1 - L)$。
2. 设$\mathbf{g}$也属于类$C^1$。证明$\lVert D\mathbf{g}(\mathbf{x}) \rVert \le L$，并得出$\mathbf{f}$是$\mathbb{R}^n$到$\mathbb{R}^n$的微分同胚。
:::

::: exercise exr:inv-open-map {level=3}
设$U \subseteq \mathbb{R}^n$为开集，$\mathbf{F} \colon U \to \mathbb{R}^m$属于$C^1$类且满足$m \le n$。假设$U$的每一点都是$\mathbf{F}$的正则点。证明：对每个开集$O \subseteq U$，$\mathbf{F}(O)$都是开集。提示：在某点附近，把$\mathbf{F}$写成@thm:implicit-function证明中的映射$\mathbf{G}$，再复合一个投影。
:::

::: exercise exr:inv-kantorovich {level=4 source=ortega2000}
本题证明坎托罗维奇定理。与@thm:newton-rn不同，它不假定解存在：它在起点$\mathbf{x}_0$检验条件，然后推出解存在。设$U \subseteq \mathbb{R}^n$为开集，$\mathbf{F} \colon U \to \mathbb{R}^n$可微，$\mathbf{x}_0 \in U$且$D\mathbf{F}(\mathbf{x}_0)$可逆。设$\beta$、$\gamma$和$\eta$为正数，满足
$$ \lVert D\mathbf{F}(\mathbf{x}_0)^{-1} \rVert \le \beta, \qquad \lVert D\mathbf{F}(\mathbf{x}_0)^{-1} \mathbf{F}(\mathbf{x}_0) \rVert \le \eta, \qquad K = \beta\gamma, \qquad h = K\eta \le \tfrac12 , $$
设$t^* = (1 - \sqrt{1 - 2h})/K$，并假设闭球$\bar B = \bar B(\mathbf{x}_0, t^*)$位于$U$内，且$\lVert D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{y}) \rVert \le \gamma \lVert \mathbf{x} - \mathbf{y} \rVert$在$\bar B$上。

1. 证明对$\bar B$中的$\mathbf{x}, \mathbf{y}$，$\lVert \mathbf{F}(\mathbf{y}) - \mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{x})(\mathbf{y} - \mathbf{x}) \rVert \le \tfrac{\gamma}{2} \lVert \mathbf{y} - \mathbf{x} \rVert^2$成立。提示：对单位向量$\mathbf{w}$，把微积分基本定理用于$\psi(t) = \mathbf{w} \cdot \big(\mathbf{F}(\mathbf{x} + t(\mathbf{y} - \mathbf{x})) - t \, D\mathbf{F}(\mathbf{x})(\mathbf{y} - \mathbf{x})\big)$。
2. 设$\mathbf{x} \in \bar B$，且$\lVert \mathbf{x} - \mathbf{x}_0 \rVert \le t < 1/K$。证明$D\mathbf{F}(\mathbf{x})$可逆，且$\lVert D\mathbf{F}(\mathbf{x})^{-1} \rVert \le \beta/(1 - Kt)$成立。利用@exr:inv-perturbation。
3. 设$p(t) = \tfrac{K}{2} t^2 - t + \eta$，其较小根为$t^*$。证明对$p$使用从$t_0 = 0$出发的牛顿法得到一个递增序列$t_k < t^*$，该序列收敛于$t^*$。
4. 用数学归纳法证明：对所有$k$，$\mathbf{F}$的牛顿迭代$\mathbf{x}_k$有定义，且成立$\lVert \mathbf{x}_{k+1} - \mathbf{x}_k \rVert \le t_{k+1} - t_k$和$\lVert \mathbf{x}_k - \mathbf{x}_0 \rVert \le t_k$。
5. 从而得出：迭代序列收敛到$\bar B$中的一点$\mathbf{p}$，且$\mathbf{F}(\mathbf{p}) = \mathbf{0}$。
:::
