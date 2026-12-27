---
title: 练习
---

::: exercise exr:jul-escape-3i {level=1}
设 $c = 3i$。求逃逸半径 $R$，第一个 $n$ 满足 $|f^n(0)| > R$，并判断 $3i \in M$。@thm:jul-dichotomy 对 $K_{3i}$ 有何说明？对 $c = -2.1$ 重复上述过程。
:::

::: exercise exr:jul-orbit-i {level=1}
计算$0$在$z \mapsto z^2 + i$下的轨道，并判断$0 \in K_i$与$i \in M$。然后从$z = \frac12 \pm \sqrt{\frac14 - i}$中找出$z \mapsto z^2 + i$的不动点，并判断它们是吸引还是排斥。
:::

::: exercise exr:jul-fixed-chebyshev {level=1}
求$z \mapsto z^2 - 2$的不动点及其乘子。由@prop:jul-repelling证明两个不动点都在$J_{-2}$中，并求$t \in [0, \pi]$，使$2\cos t$分别等于它们。
:::

::: exercise exr:jul-conjugacy {level=2}
1. 证明$z \mapsto z^2 + az + b$与$z \mapsto z^2 + c$关于$c = b + a/2 - a^2/4$共轭。
2. 利用@prop:jul-normal-form证明逻辑斯蒂映射$x \mapsto \mu x(1 - x)$与$f_c$共轭，其中$c = \mu/2 - \mu^2/4$，如@eq:jul-logistic-parameter所示。
3. 对哪些$\mu$，两个逻辑斯蒂映射给出相同的$c$？用共轭关系解释答案。
4. 求$c$在$\mu = 3.2$时的值，并验证它位于$|c + 1| < 1/4$所围的圆盘@sec:jul-mandelbrot内。这对$\mu = 3.2$时的逻辑斯蒂映射说明了什么？
:::

::: exercise exr:jul-period-two {level=2}
1. 验证 $f^2(z) - z = (z^2 - z + c)(z^2 + z + c + 1)$。
2. 求$c = -1$和$c = 0$的周期为$2$的循环。
3. 当$c$取什么值时，第二个因子的点与不动点重合？求此时该不动点的乘子。
4. 求函数$c = -2$中周期为$2$的点，并证明它们都在$[-2, 2]$内。
:::

::: exercise exr:jul-disc-boundary {level=2}
证明：在圆 $|c + 1| = 1/4$ 上，当 $c = -1 + e^{i\theta}/4$ 时，周期为 $2$ 的循环的乘子为 $e^{i\theta}$。圆周上的哪些点在实轴上？循环在这些点处会怎样？
:::

::: exercise exr:jul-real-steps {level=2}
设$c > 1/4$为实数。证明$0$的轨道至多经过$2/(c - \frac14) + 1$步就离开$[-2, 2]$。将这个界与@pit:jul-slow在$c = 0.26$时所需的$30$步比较，再与$c = \frac14 + 10^{-4}$时所需的$312$步比较。
:::

::: exercise exr:jul-cardioid-third {level=2}
求主心形边界上的点$c$，使其吸引不动点的乘子为$e^{2\pi i/3}$。将它和兔子$c = -0.1226 + 0.7449i$比较，并将它与乘子$\alpha$在@sec:jul-basins中转角的辐角$0.333176$比较。
:::

::: exercise exr:jul-misiurewicz {level=2}
设$c = i$。证明$0$的轨道落在周期为$2$的循环上，求该循环的乘子，并由@rem:jul-one-cycle推出$f_i$没有吸引循环。
:::

::: exercise exr:jul-escape-sharp {level=3}
设 $r_0 = \frac12 + \sqrt{\frac14 + |c|}$。

1. 证明$|z| > r_0$蕴含$f^n(z) \to \infty$，从而$K_c \subseteq D_{r_0}$。
2. 证明 $r_0 \le \max(2, |c|)$，等号成立当且仅当 $|c| = 2$。
3. 证明对于给定模量的每一个$c$，$r_0$是适用的最小半径，通过情形$c = -|c|$实现。
4. 对于$c = i$，将$r_0$与$R = 2$进行比较。
:::

::: exercise exr:jul-chebyshev-cycles {level=3}
设 $f(z) = z^2 - 2$。利用 @thm:jul-chebyshev证明方程 $f^n(z) = z$的 $2^n$个解为 $2\cos(2\pi k/(2^n - 1))$ 和 $2\cos(2\pi k/(2^n + 1))$，且在每个解处除 $z = 2$外都满足 $|(f^n)'(z)| = 2^n$。因此，$f$的所有周期轨道均被排斥，且在 $J_{-2}$中稠密。
:::

::: exercise exr:jul-circle-two {level=3}
证明直线 $M$ 仅与圆 $|c| = 2$ 相交于点 $c = -2$。提示：对于 $|c| = 2$，将 $|c^2 + c| = 2|c + 1|$ 与 $2$ 比较。
:::

::: exercise exr:jul-cantor-extend {level=3}
设 $|c| > (5 + 2\sqrt5)/4 = 2.368034$。证明存在一个 $r$，满足 $r^2 - r \ge |c|$ 和 $|c| - r > \frac14$，且 @thm:jul-cantor 的证明可适用于 $\kappa = 1/(2\sqrt{|c| - r}) < 1$。检验 @fig:jul-cantor 中的数值 $r = 2.2$ 和 $\kappa = 0.9129$。
:::

::: exercise exr:jul-area-compute {level=2 compute=true}
运行 Go 包 `julia`中的函数 `Area`，对 $h = 0.01, 0.005, 0.0025$ 和 $n_{\max} = 100, 10^3, 10^4$ 进行计算。当 $n_{\max}$ 增大时，估计值为何下降？为何边项不随 $n_{\max}$ 减小？若边项与 $h$ 成正比，当 $h$ 小到什么程度时，边项才会低于 $0.01$？
:::

::: exercise exr:jul-two-methods-compute {level=3 compute=true}
画出$J_{-1}$以及兔子的Julia集，以两种方式：作为逃逸时间网格的边界单元（@alg:jul-escape），以及通过逆迭代（@alg:jul-inverse）使用$10^5$个点。统计每种方法中，所达到的网格边界单元所占比例。逆迭代最后到达$J_c$的哪些部分？
:::

::: exercise exr:jul-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，定义 $g(z) = z^2 - 2$ 在 $\mathbb{C}$ 上。证明 $2$ 是 $g$（`Function.IsFixedPt`）的不动点，并且对每一个 $n$ 都有 $\lVert g^{[n]}(0) \rVert \le 2$。
:::

::: exercise exr:jul-dense-cycles {level=4 source=julia1918}
兰兰证明了$J_c$是其周期点的闭包。分三步证明。设$U$是一个开圆盘，它与$J_c$相交，不包含$c$，且足够小，使得$f^{-1}$在$U$上有两个连续分支$g_1 \ne g_2$。

1. 假设对所有$z \in U$和$n \ge 1$，都有$f^n(z) \ne g_1(z)$和$f^n(z) \ne g_2(z)$。证明$h_n = (f^n - g_1)/(g_2 - g_1)$在$U$上遗漏了$0$和$1$。
2. 由关于遗漏值的蒙特尔定理（见本章最后一节）可推得$f^n$在$U$上是正规的，这却是错误的。
3. 可得$U$中存在一个周期点。
:::

::: exercise exr:jul-full {level=4 source=douady1982}
兰兰和哈伯德证明了$M$是连通的。第一步是：$M$没有空洞；即$\mathbb{C} \setminus M$是连通的。证明这一点。

1. 证明多项式$P$满足$P(c_0) = \frac{1}{2\pi}\int_0^{2\pi} P(c_0 + re^{it})\,dt$，并由此推出：在有界开集$W$的闭包上，$|P|$的最大值在$\partial W$上取得。
2. 设$W$是$\mathbb{C} \setminus M$的一个有界成分。对$P_n(c) = f_c^n(0)$在$W$上应用步骤1，得到与@thm:jul-mandelbrot-disc的矛盾。
:::
