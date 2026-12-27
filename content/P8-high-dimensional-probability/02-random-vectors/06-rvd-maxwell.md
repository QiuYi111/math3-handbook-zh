---
title: 球面看起来像是高斯的
---

取球面半径为$\sqrt n$的随机点的前$k$个坐标。根据上一节内容，这些坐标的尾部具有子高斯性质。事实上，它们的整体分布接近高斯分布：由@lem:rvd-direction可知，$\sqrt n \, \theta$的坐标等于$g$乘以$\sqrt n / \lvert g \rvert$，而这个因子接近$1$。为了说明其接近程度，我们计算密度。

::: proposition prop:rvd-coordinates (某些坐标的分布) {lean="none: the marginals of the surface measure are not in Mathlib"}
设$1 \le k < n$，设$\theta$在$S^{n-1}$上均匀分布。向量$(\theta_1, \ldots, \theta_k)$的密度为
$$ \frac{\Gamma(\frac n2)}{\pi^{k/2} \, \Gamma(\frac{n-k}{2})} \, \big( 1 - \lvert y \rvert^2 \big)^{(n-k)/2 - 1} \qquad (y \in \mathbb{R}^k , \ \lvert y \rvert < 1) , $$ {#eq:rvd-coordinates}
密度为$0$对于$\lvert y \rvert \ge 1$。对于$n \ge 2$，$\sqrt n \, \theta$的一个坐标具有密度
$$ c_n \Big( 1 - \frac{x^2}{n} \Big)^{(n-3)/2} \quad (\lvert x \rvert < \sqrt n) , \qquad c_n = \frac{\Gamma(\frac n2)}{\sqrt{\pi n} \; \Gamma(\frac{n-1}{2})} . $$ {#eq:rvd-one-coordinate}
:::

::: proof
设$f \ge 0$是定义在$\mathbb{R}^k$上的博雷尔函数。我们用两种方式计算$f(x' / \lvert x \rvert) \, e^{-\lvert x \rvert^2}$在$x = (x', x'') \in \mathbb{R}^k \times \mathbb{R}^{n-k}$上关于$I$的积分。在$\mathbb{R}^n$中使用极坐标（@thm:cvar-polar）得到$I = \sigma(S^{n-1}) \; \mathbb{E} f(\theta_1, \ldots, \theta_k) \; J$，其中$J = \int_0^\infty e^{-\rho^2} \rho^{n-1} \, d\rho$。第二种方法使用托内利定理（@thm:fub-tonelli），仅在$x''$中使用极坐标，并令$r = \lvert x'' \rvert$：
$$ I = \sigma(S^{n-k-1}) \int_0^\infty \int_{\mathbb{R}^k} f\Big( \frac{x'}{\sqrt{\lvert x' \rvert^2 + r^2}} \Big) e^{-\lvert x' \rvert^2 - r^2} \, dx' \; r^{n-k-1} \, dr . $$
对固定的$r$，令$x' = r y / \sqrt{1 - \lvert y \rvert^2}$，其中$\lvert y \rvert < 1$。那么$\lvert x' \rvert^2 + r^2 = r^2 / (1 - \lvert y \rvert^2)$，并且$f$的自变量是$y$。这个映射在$y$方向上拉伸了$r (1 - \lvert y \rvert^2)^{-3/2}$倍，在垂直于它的$k - 1$个方向上拉伸了$r (1 - \lvert y \rvert^2)^{-1/2}$倍。因此它的雅可比行列式为$r^k (1 - \lvert y \rvert^2)^{-(k+2)/2}$，由@thm:cvar-change-of-variables可得
$$ I = \sigma(S^{n-k-1}) \int_{\lvert y \rvert < 1} f(y) \, (1 - \lvert y \rvert^2)^{-(k+2)/2} \int_0^\infty e^{-r^2/(1 - \lvert y \rvert^2)} \, r^{n-1} \, dr \, dy . $$
内层积分是$(1 - \lvert y \rvert^2)^{n/2} J$，其中$r = \rho \sqrt{1 - \lvert y \rvert^2}$。比较两个结果。密度等于$(1 - \lvert y \rvert^2)^{(n - k - 2)/2}$乘以$\sigma(S^{n-k-1}) / \sigma(S^{n-1})$，而@prop:cvar-sphere-area给出了这个比值。对于第二个公式，取$k = 1$和$y = x / \sqrt n$。
:::

指数$\frac{n-3}{2}$在$n = 3$时等于$0$。因此普通球面上的坐标是均匀分布的。这就是阿基米德关于球带上面积的定理（@exr:rvd-archimedes）。当$n$较大时，密度趋于钟形曲线，正如@fig:rvd-sphere-density所示。

::: figure fig:rvd-sphere-density {fig=p8-rvd-sphere-density width=0.9}
$\sqrt n \, \theta$的一个坐标在$n = 3$、$5$和$20$时的密度，以及$N(0, 1)$的密度（虚线）。当$n = 3$时，该坐标在$[-\sqrt3, \sqrt3]$上均匀分布。
:::

对固定的$x$，有$(1 - \frac{x^2}{n})^{(n-3)/2} \to e^{-x^2/2}$。**庞加莱-麦克斯韦-博雷尔定理**把这一点表述为关于分布的结论。

::: theorem thm:rvd-maxwell (庞加莱-麦克斯韦-博雷尔定理) {lean="none: the surface measure in the limit is not in Mathlib"}
设$k \ge 1$为固定值，对于$n > k$，设$\theta^{(n)}$在$S^{n-1}$上服从均匀分布。设$f_n$为$\sqrt n \, \theta^{(n)}$的前$k$个坐标的密度，且设$\varphi_k(x) = (2\pi)^{-k/2} e^{-\lvert x \rvert^2/2}$。则
$$ \int_{\mathbb{R}^k} \lvert f_n(x) - \varphi_k(x) \rvert \, dx \longrightarrow 0 \qquad (n \to \infty) . $$ {#eq:rvd-maxwell}
特别地，$\sqrt n \, \theta^{(n)}$的前$k$个坐标在分布上收敛于$\mathbb{R}^k$中的标准高斯向量。
:::

::: proof
由@prop:rvd-coordinates，$f_n = a_n h_n$，其中$a_n$是常数，且当$\lvert x \rvert < \sqrt n$时$h_n(x) = (1 - \lvert x \rvert^2/n)^{(n-k)/2 - 1}$，否则为$h_n(x) = 0$。设$n \ge 2k + 4$。则指数$\frac{n-k-2}{2}$至少为$\frac n4$，由$1 - u \le e^{-u}$得$0 \le h_n(x) \le e^{-\lvert x \rvert^2/4}$，这是不依赖$n$的可积上界。对固定的$x$，有$\log h_n(x) = \frac{n-k-2}{2} \log(1 - \lvert x \rvert^2/n) \to -\lvert x \rvert^2/2$。因此由@thm:mct-dominated得$\int h_n \, dx \to \int e^{-\lvert x \rvert^2/2} \, dx = (2\pi)^{k/2}$。由于$\int f_n \, dx = 1$，这说明$a_n \to (2\pi)^{-k/2}$。所以在每一点都有$f_n \to \varphi_k$。这些数$a_n$有界，设其不超过$a$，于是$\lvert f_n - \varphi_k \rvert \le a e^{-\lvert x \rvert^2/4} + \varphi_k$，再次由控制收敛定理得@eq:rvd-maxwell。因此每个有界连续函数的均值都收敛。
:::

::: remark rem:rvd-diaconis-freedman (有多少个坐标)
该定理中的$k$是固定的。Diaconis 和 Freedman 证明了@eq:rvd-maxwell中的积分至多为
$$ \frac{2(k+3)}{n - k - 3} \qquad (1 \le k \le n - 4) $$ {#eq:rvd-diaconis-freedman}
@diaconisfreedman1987。所以只要$k/n \to 0$，$k$就可以随$n$增长。他们还证明了阶数$k/n$是最优的。@exr:rvd-total-variation证明了$40 k/n$这一界可以从@eq:rvd-coordinates推出，而不需要伽马函数。
:::

随机方向向一个方向的投影也很少远小于$1/\sqrt n$。函数$\log \Gamma$是凸函数，因此$\Gamma(\frac n2)^2 \le \Gamma(\frac{n-1}{2}) \, \Gamma(\frac{n+1}{2}) = \frac{n-1}{2} \, \Gamma(\frac{n-1}{2})^2$。结合@eq:rvd-one-coordinate
$$ c_n \le \sqrt{\frac{n-1}{2 \pi n}} < \frac{1}{\sqrt{2\pi}} < 0.4 . $$ {#eq:rvd-density-bound}
当$n \ge 3$时，$\langle \sqrt n \, \theta, x \rangle$的密度至多为$c_n$，因此对每个单位向量$x$，有$\mathbb{P}(\lvert \langle \theta, x \rangle \rvert \le t / \sqrt n) \le 0.8 \, t$。取$t = \frac12$，概率至多为$0.4$。第六章需要这一结果，用于矩阵的最小奇异值。

::: check chk:rvd-maxwell
1. 对于$\theta$的前$n$个坐标，即$k = n$的情形，存在密度吗？当$k = n - 1$时，密度在何处较大？
2. 当$n = 5$时，写出$\theta$的一个坐标的密度，并计算$\mathbb{P}(\lvert \theta_1 \rvert \le \frac12)$。
3. 球面$S^{999}$被两个位于球心两侧的平行超平面截开，每个超平面到球心的距离为$0.0316$。它们之间的球面部分约占多少？
:::
