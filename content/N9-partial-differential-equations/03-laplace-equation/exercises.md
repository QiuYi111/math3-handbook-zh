---
title: 练习
---

::: exercise exr:plp-which {level=1}
下列函数中哪些是调和函数？计算每个函数的拉普拉斯算子。

1. $x^3 - 3xy^2$在$\mathbb{R}^2$上。
2. $e^{2x} \sin y$在$\mathbb{R}^2$上。
3. $x^2 + y^2 - 2z^2$在$\mathbb{R}^3$上。
4. $|x|^{-2}$在$\mathbb{R}^4 \setminus \{0\}$上。
5. $|x|^{-1}$在$\mathbb{R}^2 \setminus \{0\}$上。
:::

::: exercise exr:plp-constant {level=1}
求常数$a$，使得$x^2 + y^2 + az^2$在$\mathbb{R}^3$上是调和函数。当$a$取何值时，它是次调和函数？
:::

::: exercise exr:plp-mean {level=1}
不用积分，求$x^2 + 3y$在$\mathbb{R}^3$中单位球面上的平均值。然后求它在一个以$(1, 2, 0)$为球心、半径为$2$的球面上的平均值。
:::

::: exercise exr:plp-max-disc {level=1}
求$x^2 - y^2$在闭单位圆盘上的最大值和最小值，并求出取到这些值的所有点。
:::

::: exercise exr:plp-radial {level=2}
证明@prop:plp-radial。

1. 推导@eq:plp-radial-laplacian。
2. 计算$\frac{d}{dr} \big( r^{n-1} \varphi'(r) \big)$，并求出所有$\varphi$。
:::

::: exercise exr:plp-square-harmonic {level=2}
设$u$和$u^2$在连通开集$U$上是调和函数。证明$u$是常数。若$U$不连通，结论如何？
:::

::: exercise exr:plp-ball-source {level=2}
设$-\Delta u = 1$在$\mathbb{R}^n$的单位球内成立，并且在边界上$u = 0$，其中$u$在闭球上连续。利用@prop:plp-bound给出$u$的上界和下界。然后求出$u$。
:::

::: exercise exr:plp-gradient-subharmonic {level=2}
设$u$在$U$上是调和的。证明$|\nabla u|^2$是亚调和的。在连通的$U$上，若$u$不是仿射函数，则$|\nabla u|$的最大值可能出现在何处？
:::

::: exercise exr:plp-positive {level=2}
设$u$在$\mathbb{R}^n$上是调和函数，且满足$u > 0$。证明$u$是常数。由此推出：在$\mathbb{R}^n$上有上界的调和函数必为常数。
:::

::: exercise exr:plp-gradient {level=3}
用散度定理证明@prop:plp-gradient中的估计$|\nabla u(x)| \le \frac{n}{r} \max_{\partial B(x, r)} |u|$。

1. 对单位向量$e$，将平均值性质应用于$e \cdot \nabla u$，并把球上的积分化为球面上的积分。
2. 保留因子$|e \cdot \nu|$，对$n = 3$求出更好的常数$\frac{3}{2r}$。
:::

::: exercise exr:plp-polynomial {level=3}
设$u$在$\mathbb{R}^n$上是调和函数，对所有$x$和整数$k \ge 0$满足$|u(x)| \le C(1 + |x|)^k$。证明$u$是次数至多为$k$的多项式。
:::

::: exercise exr:plp-removable {level=3}
设$n \ge 2$，并设$u$在$0 < |x| < R$上调和且有界。证明$u$可以延拓为$B(0, R)$上的调和函数。可以使用这样的结论：球域上的狄利克雷问题对连续数据有解（$n = 2$时见 N5，对所有$n$见第 4 章）。

1. 设$0 < \rho < R$，设$h$是在$B(0, \rho)$中满足球面上$h = u$的解。将$u - h$与一个径向调和函数的小倍数作比较，该函数在$|x| = \rho$上取值为$0$。
2. 证明中在哪里用到了$u$有界？对$n \ge 3$，什么更弱的条件就足够了？
:::

::: exercise exr:plp-exterior {level=3}
设 $E = \{ x \in \mathbb{R}^n : |x| > 1 \}$。

1. 对每个$n \ge 2$，求一个在$E$上调和、在$\bar E$上连续的函数，使它在$|x| = 1$上$0$，但并非处处为$0$。
2. 设$n \ge 3$。证明：给定$|x| = 1$上的值后，至多有一个解当$|x| \to \infty$时满足$u(x) \to 0$。
3. 设 $n = 2$。证明至多存在一个有界解。
:::

::: exercise exr:plp-corner {level=3}
设$Q = (0, 1)^2$，且$u(x, y) = -xy$。

1. 证明$u$是调和函数，在$\bar Q$上的最大值在角点$0$处取得，在$Q$内满足$u < u(0)$，并且在$0$处所有方向导数都为$0$。
2. 证明$Q$中任何开球的边界都不包含$0$。
3. 设$S$是极坐标下的扇形$0 < r < 1$、$0 < \theta < \alpha$，其中$\alpha < \pi$。求$S$上的一个调和函数，使它在$0$处出现同样的失效。
:::

::: exercise exr:plp-harnack-1887 {level=4 source=harnack1887}
在1887年关于对数势的著作中，哈纳克在平面中证明了他的不等式。设$u$在$|z| < R$上是调和函数，并记$q(r) = \frac{R + r}{R - r}$。

1. 设$u \ge 0$。利用 N5 的泊松公式（@thm:harm-poisson-formula）证明，当$|z| = r < R$时有$\frac{1}{q(r)} u(0) \le u(z) \le q(r) u(0)$。
2. 设 $m \le u \le M$ 对于 $|z| < R$。将第1部分应用于 $M - u$ 和 $u - m$，并证明
$$ \max_{|z| \le r} u - \min_{|z| \le r} u \le \frac{2r}{R + r} (M - m) . $$
3. 设$u$在$\mathbb{R}^2$上是调和函数，并设$\omega(R)$是它在$|z| < R$上的上确界与下确界之差。证明：如果当$R \to \infty$时$\omega(R)/R$不保持在某个正数之上，那么$u$是常数。
:::

::: exercise exr:plp-hopf-1952 {level=4 source=hopf1952}
霍普夫1952年的论文研究了变系数方程。设$Lu = \sum_{i,j} a_{ij} u_{x_i x_j} + \sum_i b_i u_{x_i}$，其中$a_{ij} = a_{ji}$和$b_i$是$U$上的函数。假设存在常数$0 < \lambda \le \Lambda$和$\beta \ge 0$，使得对所有$x \in U$和$\xi \in \mathbb{R}^n$有$\lambda |\xi|^2 \le \sum a_{ij}(x) \xi_i \xi_j \le \Lambda |\xi|^2$和$|b(x)| \le \beta$。

1. 证明：$Lw > 0$在$U$上成立时，$w$在$U$中不能有局部最大值。
2. 对@eq:plp-barrier中的函数$v$，求一个$\alpha$，使得当$\frac{R}{2} < |x| < R$时$Lv > 0$。由此推出@thm:plp-hopf，其中用$Lu \ge 0$代替$\Delta u \ge 0$。
3. 设$U$连通，$u$属于$C^2$，且满足$Lu \ge 0$；设$u$在$U$上的最大值在$U$中的某点取得。证明$u$是常数。这个证明不使用平均值。
:::

::: exercise exr:plp-best-factor {level=2 compute=true}
对只有一条热边的正方形使用@alg:plp-relax，公差为$10^{-10}$。对$N = 8, 16, 32$，尝试因子$\omega = 1.00, 1.01, \dots, 1.99$，找出迭代次数最少的那个。最佳因子和迭代次数如何随$N$变化？比较$\frac{2}{\omega} - 1$和$\sin \frac{\pi}{N}$。
:::

::: exercise exr:plp-lean-add {level=1 lean=true}
在 Lean 中使用 Mathlib，证明在集合$U \subseteq \mathbb{R}^3$上调和的两个函数之和在$U$上调和。使用`InnerProductSpace.HarmonicOnNhd.add`。
:::

## 谈谈它

- 本章给出了最大值原理的三种证明：用平均值、用$\varepsilon |x|^2$、用霍普夫球环。对于$\Delta u + u_{x_1} = 0$或$\Delta u + u = 0$，其中哪一种仍然成立？
- 一张地图显示了各区域的平均温度。如果某个区域比所有相邻区域都热，真实温度可能是调和函数吗？这张地图能说明热源的什么信息？
- 向只懂“平均数”的人讲平均值性质。先从@sec:plp-discrete中取$N = 2$的网格开始。
- 项目：修改程序，使正方形中有一个保持在温度$1$的孔。检验离散最大值原理，并找出最佳因子如何变化。
