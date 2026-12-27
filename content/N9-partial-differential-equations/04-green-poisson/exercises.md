---
title: 练习
---

::: exercise exr:pgn-harmonic {level=1}
由@eq:pgn-gradient计算$x \ne 0$的$\partial_j \partial_i \Phi(x)$，并证明在那里$\Delta \Phi = 0$。
:::

::: exercise exr:pgn-cube-flux {level=1}
证明$\nabla\Phi$从球面$\partial B(0, r)$向外的通量为$-1$。然后求它在$\mathbb{R}^3$中的立方体$(-1, 1)^3$上以及立方体一个面上的通量。
:::

::: exercise exr:pgn-quarter-plane {level=1}
1. 证明@eq:pgn-quarter-plane中的$G$在两个坐标轴上都是$0$。
2. 第一象限的边$x_2 = 0$上温度为$1$，边$x_1 = 0$上温度为$0$。求一个具有这些边界值的有界调和函数，并求它在$(\sqrt3, 1)$处的值。
:::

::: exercise exr:pgn-center {level=1}
求球$B(0, r)$在中心处的泊松核$K(0, y)$。泊松公式在$x = 0$处给出了调和函数的什么性质？对于哪些$x$，$K(x, y)$对球面上所有$y$都相同？
:::

::: exercise exr:pgn-shell {level=2}
$\mathbb{R}^3$中的球壳$a < |x| < b$密度为$1$。求它在三个区域$|x| \le a$、$a \le |x| \le b$和$|x| \ge b$中的牛顿势。场$0$在哪里为零？它在哪里最强？
:::

::: exercise exr:pgn-symmetry {level=2}
证明 @prop:pgn-symmetry。

1. 对于第2部分，挖去$x$周围一个满足$G(x, \cdot) > 0$的小球，并使用最大值原理。
2. 对于第3部分，把@eq:pgn-green-second应用于$U$上的$v = G(x, \cdot)$和$w = G(y, \cdot)$，并去掉$x$和$y$周围的小球。
:::

::: exercise exr:pgn-harnack-three {level=2}
设$u \ge 0$在$B(0, 1) \subset \mathbb{R}^3$上调和。由泊松公式证明，对$|x| = \frac12$有$\frac29 u(0) \le u(x) \le 6 u(0)$。给出一个函数$u$，使两个界都能取到，并计算它在两个点处的值。
:::

::: exercise exr:pgn-half-ball {level=2}
设$B^+$是单位球中满足$x_n > 0$的部分。设$u$在$\bar B^+$上连续，在$B^+$上调和，且对$x_n = 0$有$0$。

1. 把$u$在平直部分上的值延拓为球面上的奇函数$g$。用$g$的泊松积分证明，$u$可以延拓为球上的调和函数。
2. 设对$x_n = 0$也成立$\partial_n u = 0$。证明$u = 0$。
:::

::: exercise exr:pgn-half-ball-green {level=2}
用像法求半球$B^+$在$\mathbb{R}^3$中的格林函数。电荷位于何处？它们有多大？
:::

::: exercise exr:pgn-kelvin {level=3}
证明@prop:pgn-kelvin。设$\sigma(x) = \frac{x}{|x|^2}$。计算$\sigma$、$J J^{\mathsf T}$和$\Delta \sigma$的一阶导数矩阵$J$。然后用乘积法则计算$\Delta(|x|^{2-n} \, u(\sigma(x)))$。
:::

::: exercise exr:pgn-half-space {level=3}
证明 @prop:pgn-half-space。利用 $P(x, y)$ 是 $\partial_n \Phi(x - y)$ 的常数倍。
:::

::: exercise exr:pgn-exterior-ball {level=3}
设$g$在$\mathbb{R}^3$的单位球面上连续。

1. 证明在$|x| > 1$上至多有一个调和函数$u$，在边界上取值$g$，并满足当$|x| \to \infty$时$u(x) \to 0$。
2. 用凯尔文变换构造它，并推出$n = 3$和$r = 1$时的@eq:pgn-exterior。
3. 求$|x| \, u(x)$当$|x| \to \infty$时的极限。
:::

::: exercise exr:pgn-punctured-disc {level=3}
1. 证明不存在这样的函数：它在闭单位圆盘上连续，在$0 < |x| < 1$中调和，在圆周上等于$0$，在中心处等于$1$。
2. 把中心换成小圆盘$|x| \le \delta$，并保持它为$1$。求$\delta < |x| < 1$中的解。对于$\delta = 10^{-6}$，它在$|x| = \frac12$处的值是多少？
:::

::: exercise exr:pgn-exterior-cone {level=3}
设$U \subset \mathbb{R}^2$有界且开，并且$0 \in \partial U$。使用极坐标，其中$-\pi < \theta \le \pi$。

1. 假设对某个$\rho, \alpha > 0$，集合$U$中不含满足$r < \rho$和$|\theta| > \pi - \alpha$的点。证明$r^s \cos(s\theta)$对于适当的$s$是$0$附近的障碍。所以$0$是正则的。
2. 证明：只要$U$不含$0$出发的线段上的任意一点就够了。
:::

::: exercise exr:pgn-green-essay {level=4 source=green1828}
格林在空间中研究单位电荷的势$\frac{1}{|x - y|}$。用我们的记号，他的函数是$4\pi G$。他从物理中得到了它的存在性：电荷周围有一个接地导体时，导体上会感应出电荷，使势为$0$。

1. 设$\partial U$是光滑的，设$h_x$在$\bar U$附近的开集上属于类$C^2$。墙上$y$处的电荷密度为$\partial_\nu G(x, y)$。证明它处处不为正，且总电荷为$-1$。
2. 用格林函数写出调和函数$u$的@eq:pgn-green-solution。它说明了墙上的电荷是怎样的？
3. 证明挖去球心的球$0 < |y| < 1$在@def:pgn-green的意义下没有格林函数。所以，物理中的论证需要对边界加一个条件。
:::

::: exercise exr:pgn-perron-1923 {level=4 source=perron1923}
Perron 的方法也可以从上方开始。对于有界开集$U$和$\partial U$上的连续函数$g$，令$\bar u_g$为所有满足以下条件的函数$w$的下确界：在$\bar U$上连续，在$U$上超调和，并且在$\partial U$上满足$w \ge g$。

1. 证明$\bar u_g = -u_{-g}$，证明$\bar u_g$是调和的，且证明$u_g \le \bar u_g$。
2. 证明：若所有边界点均为正则点，则$u_g = \bar u_g$成立。
3. 证明在@ex:pgn-punctured-ball中也成立$u_g = \bar u_g$。
:::

::: exercise exr:pgn-ellipsoid-square {level=2 compute=true}
设$U$为以$0$为中心、半轴分别为$1$、$0.8$和$0.6$的椭球体，且设$g(x) = x_1^2$。使用@alg:pgn-charges，在椭球体上放置$k = 25, 50, 100, 200$个电荷，其强度为$s = 1.5, 2, 3, 4$倍。记录边界上的最大误差。然后求出精确解的形式为$x_1^2 + c \, q(x)$，其中$q$为一个多项式，在$\partial U$上满足$0$，并记录内部的最大误差。
:::

::: exercise exr:pgn-lean-radial {level=1 lean=true}
在 Lean 中用 Mathlib 证明：$w(r) = \frac1r$对$r > 0$满足$w'' + \frac2r w' = 0$。这是$\mathbb{R}^3$中径向调和函数的方程。
:::

## 讨论

- 格林函数是对称的：位于$x$的源会使$y$升温，就如同位于$y$的源会使$x$升温。这种对称性在狭窄海湾中的一个点上是否合理？如果你遇到一个不相信这一结论的人，你会如何向他解释？
- 电脑几乎可以求解每一个区域的狄利克雷问题。泊松公式仍适用于什么情况？
- 用镜子和灯给别人讲镜像法。镜子正确地显示了什么？图像又在哪里失效？
- 项目：将程序扩展到立方体，并把电荷放在顶点和棱上。边界上的误差如何变化？误差最大的位置在哪里？
