---
title: 敏感依赖
---

本章的定理在时间 $T$ 之前成立，其界中含有因子 $e^{LT}$。本节考察一个该因子为实数的方程：其解以指数速率增长，却仍保持在有界集合内。本章的首幅图展示了该方程的两个解。

## 洛伦兹方程组

1963年，洛伦兹研究了一个关于从下方加热流体层对流的模型，将其简化为三个方程[@lorenz1963]：
$$ x' = \sigma (y - x) , \qquad y' = x (\rho - z) - y , \qquad z' = xy - \beta z , $$ {#eq:dep-lorenz}
以$\sigma = 10$、$\rho = 28$和$\beta = 8/3$为准。大致上，$x$衡量滚动运动的速度，而$y$和$z$衡量温度的差异。右边是一个多项式，因此该流动在其定义域上属于$C^\infty$类（@cor:dep-ck）。

平衡点满足 $y = x$、$x(\rho - 1 - z) = 0$ 和 $x^2 = \beta z$。因此，它们是原点以及两个点。
$$ C_\pm = \big( \pm\sqrt{\beta(\rho - 1)}, \, \pm\sqrt{\beta(\rho - 1)}, \, \rho - 1 \big) = \big( \pm\sqrt{72}, \, \pm\sqrt{72}, \, 27 \big) . $$
在原点处，雅可比矩阵具有块$\begin{bmatrix} -10 & 10 \\ 28 & -1 \end{bmatrix}$，位于$(x, y)$中，其迹为$-11$，行列式为$-270$。因此它有一个正特征值，约为$11.8$，原点在某一方向上排斥解。场的散度为
$$ \operatorname{div} \mathbf{f} = -\sigma - 1 - \beta = -\tfrac{41}{3} $$
处处皆然。根据@prop:dep-volume，初始状态的每一区域体积都缩小了$e^{-41t/3}$倍。

体积缩小，但并非所有解都趋于平衡态。一个解绕$C_+$几圈，穿越到绕$C_-$几圈，如此循环，形成一种永不重复的模式。@fig:dep-lorenz展示了$(x, z)$平面上的一个解。它始终停留在空间的一个有界区域内，正如下一命题所证明的那样。

::: proposition prop:dep-lorenz-bounded (兰兰的解是有界的) {lean="none: this library has only the derivative of `V` along a solution, not that the solutions are bounded"}
设 $V(x, y, z) = x^2 + y^2 + (z - \sigma - \rho)^2$。在每一个 @eq:dep-lorenz 的解上，
$$ \frac{d}{dt} V = -2 \big( \sigma x^2 + y^2 + \beta z^2 - \beta(\sigma + \rho) z \big) . $$
存在一个数 $M$，使得 $V(\mathbf{x}(t)) \le \max\big(V(\mathbf{x}(0)), M\big)$ 对所有 $t \ge 0$ 成立。特别地，每个解对所有 $t \ge 0$ 都存在且有界。
:::

::: proof
沿解的$V$的导数是
$$ 2x \sigma(y - x) + 2y \big( x(\rho - z) - y \big) + 2(z - \sigma - \rho)(xy - \beta z) . $$
$xy$的各项是$2\sigma xy + 2\rho xy - 2(\sigma + \rho) xy = 0$，而$-2xyz$与$2xyz$相消。剩下的是$-2\sigma x^2 - 2y^2 - 2\beta z^2 + 2\beta(\sigma + \rho)z$，这就是公式。

集合$E$中，$\sigma x^2 + y^2 + \beta z^2 \le \beta(\sigma + \rho) z$是一个椭球体，因此是紧集，且$V$在其上取得最大值$M$。在$E$之外，$\frac{d}{dt}V < 0$。设$c = \max(V(\mathbf{x}(0)), M)$，并假设在最大区间内存在某个$t > 0$使得$V(\mathbf{x}(t)) > c$成立。令$s$为$t$之前最后满足$V(\mathbf{x}(s)) = c$的时刻。在$(s, t]$上，$V(\mathbf{x}) > c \ge M$成立，因此$\mathbf{x}$位于$E$之外，且$V$在此处递减。于是得到$V(\mathbf{x}(t)) < V(\mathbf{x}(s)) = c$，这与假设矛盾。所以解始终位于紧集$\{V \le c\}$中，由@thm:exu-blowup可知，解对所有$t \ge 0$都存在。
:::

::: figure fig:dep-lorenz {fig=n4-dep-lorenz width=0.55}
兰兰所绘制的洛伦兹方程组在$0 \le t \le 40$中的一个解，起始点靠近吸引子，画在$(x, z)$平面内。点标记了平衡点$C_\pm$与$z = 27$，该解依次环绕这些平衡点。原点是第三个平衡点。
:::

伴随着体积的损失，该命题意味着解会聚集到一个有限体积的集合$0$上。这个集合称为洛伦兹吸引子，图中显示了它的部分形状。其形态是第N10卷的主题。

## 两次开始

开头的图形使用了起点$\boldsymbol{\xi} \approx (13.79, 12.95, 34.90)$、解在时间$20$时到达的点$(1, 1, 1)$，以及第二个起点$\boldsymbol{\xi} + 10^{-8} \mathbf{e}_1$。两个解均采用具有$h = 0.001$的龙格-库塔法计算。@fig:dep-error-growth展示了它们在对数尺度上的距离$d(t)$。在$d \approx 10^{-2}$之前，$d$的对数沿一条直线增长，带有许多小波浪，拟合该部分的直线斜率为$0.88$。因此，距离平均增长如$e^{0.88 t}$。距离首次达到$1$的时间为$t \approx 18.2$，对应的步长为$0.001$和$0.0005$。此后距离不再增长，因为两个解都停留在有界的吸引子上，并在约$1$与吸引子大小之间来回波动。

::: figure fig:dep-error-growth {fig=n4-dep-error-growth width=0.8}
在开启图中两个洛伦兹解的$\mathbb{R}^3$中，初始距离为$10^{-8}$的$d(t)$，在对数尺度上表示。虚线的斜率$0.88$是根据$d < 10^{-2}$部分拟合的。在时间$18$之后，距离达到吸引子的量级并停止增长。
:::

由@eq:dep-two-starts可知，距离的增长最多如同$e^{Lt}$，在包含吸引子的区域内，其Lipschitz常数为$L$。沿计算解，算子范数$\lVert D\mathbf{f} \rVert$大约达到$30$，因此该上界远超过实际观测到的增长。真实增长率来自变分方程。沿解，$X(t)$在一个方向上的拉伸平均约为$e^{0.88t}$，而$\det X(t) = e^{-41t/3}$则由Liouville公式给出。

这个图形的特性有个名称。

::: definition def:dep-sensitive (对初值的敏感依赖性)
设$A$是流$\varphi$的一个不变集，且在$t \ge 0$上所有解均存在。若存在一个$\delta > 0$，具有如下性质：对任意$\boldsymbol{\xi} \in A$和任意$\varepsilon > 0$，都存在一个点$\boldsymbol{\eta} \in A$满足$\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \varepsilon$，以及一个时间$t \ge 0$满足$\lVert \varphi_t(\boldsymbol{\eta}) - \varphi_t(\boldsymbol{\xi}) \rVert \ge \delta$，则该流在$A$上具有**对初始条件的敏感依赖性**。
:::

::: lean def:dep-sensitive
:::

这个定义并不与@prop:dep-flow-continuous矛盾。连续性先固定时间$T$，然后要求一个很小的$\varepsilon$。敏感依赖先固定$\varepsilon$，然后让时间增长。通过@eq:dep-two-starts在定义中将时间$t$至少设为$\tfrac1L \log(\delta/\varepsilon)$，因此其增长仅与精度的对数成正比。

该定义在有界集合上具有意义。流 $\varphi_t(\xi) = \xi e^t$ 在 $x' = x$ 上关于 $\mathbb{R}$ 具有敏感依赖性，但其解会离开每一个有界集合。在洛伦兹流中，解保持有界，而邻近的解则会逐渐分离。洛伦兹从他的计算中发现，略微不同的初始状态可能会演化为显著不同的状态 [@lorenz1963]。证明其流具有敏感依赖性要困难得多，超出了本书的范围。

## 计算能提供什么

数值方法在每一步都会产生一个小误差，而在洛伦兹吸引子上，这些误差会像初始值的改变一样不断增长。因此，计算出的解仅在有限时间内接近精确解。从$\boldsymbol{\xi}$开始的两个计算过程，采用步长$0.001$和$0.0005$，在时间$10$时相差$5.4 \cdot 10^{-6}$，到时间$t \approx 21.8$时其距离达到$1$。即使只是舍入误差，大小为$10^{-16}$，也会在约$40$时间内增长到大小为$1$，增长速率约为$0.88$。在浮点运算中，没有任何方法能精确计算出$\boldsymbol{\xi}$在时间$100$时的解。

留存的是运动的统计特性。在$[20, 220]$上，由三次启动、每次两步长计算出的$z(t)$的时间平均值，在所有六次运行中均位于$23.49$与$23.71$之间，尽管六种解完全不同。

求解器的容差如同@sec:dep-step-control所示，并不会改变这一点。它控制每一步的误差，全局误差则约为$\mathrm{tol}$倍的增长因子$e^{0.88t}$。对于上一节中的弹簧，该因子约为$1$。在吸引子上，该因子约为$4 \cdot 10^{7}$在$t = 20$处，以及$10^{38}$在$t = 100$处。

::: check chk:dep-sensitive
1. 验证$C_+ = (\sqrt{72}, \sqrt{72}, 27)$是@eq:dep-lorenz的平衡点。
2. 两个解以速率$e^{0.9t}$收敛。已知初始值为$10^{-6}$，当误差小于$0.1$时，该解是有效的。它有效多长时间？若初始值已知为$10^{-12}$，则有效时间又是多少？
3. 兰兰和本的旋转$x' = -y$、$y' = x$是否在单位圆上对初始条件有敏感依赖？为什么？
:::
