---
title: 练习
---

$U$是$\mathbb{R}^n$的非空开子集，$L$是算子@eq:emx-operator。若无其他说明，解在$U$上属于$C^2$类，并在$\bar U$上连续。

::: exercise exr:emx-ellipse {level=1}
设$U$为椭圆$\frac{x^2}{a^2} + \frac{y^2}{b^2} < 1$。求$-\Delta u = 1$在$U$中的解，它满足边界条件$u = 0$在$\partial U$上，并求其最大值。当$a \to \infty$且$b$固定时，极限是什么？
:::

::: exercise exr:emx-signs {level=1}
设$U$为$\mathbb{R}^n$中的单位球，设$u$是满足$u = 0$在$\partial U$上的解。下列哪些方程能由@thm:emx-weak得出$u = 0$？

1. $-\Delta u + 3u = 0$
2. $\Delta u + u = 0$
3. $-\Delta u + x_1 u = 0$
4. $\Delta u - |x|^2 u = 0$
5. $-\Delta u + u^3 = 0$

其余各题使用@exr:emx-narrow。
:::

::: exercise exr:emx-not-unique {level=1}
给出$-\Delta u - u = 0$的两个解，它们满足$u = 0$在$\partial U$上：第一个在平面上的正方形中，第二个在$\mathbb{R}^3$中的球中。球的情形可尝试$\frac{\sin |x|}{|x|}$。
:::

::: exercise exr:emx-two-domains {level=1}
设$U$有界，且$V \subset U$为开集。设$-\Delta u = 1$在$U$中，$-\Delta v = 1$在$V$中，其中$u = 0$位于$\partial U$上，$v = 0$位于$\partial V$上。证明$v \le u$在$V$中。利用此结论及两个圆盘，从两侧对正方形$U = (-1, 1)^2$中的$u(0)$进行界定。
:::

::: exercise exr:emx-narrow {level=2}
设$U$有界，且$0 < x_1 < d$在$U$中。设$A$和$c$有界，满足$b = 0$，且$c \ge -\gamma$在$\gamma > 0$中成立。

1. 设$d < \pi \sqrt{a_0 / \gamma}$。用余弦函数证明：若$Lu \le 0$在$U$中且$u \le 0$在$\partial U$上，则$u \le 0$在$U$中成立。
2. 设$L = -\Delta - \gamma$且$d > \pi / \sqrt \gamma$。在带状区域$0 < x_1 < d$中，找一个使该结论不成立的有界函数$U$。
:::

::: exercise exr:emx-strip {level=2}
设$S = \{ x \in \mathbb{R}^n : 0 < x_1 < d \}$且$n \ge 2$。设$u$是*有界的*，满足$-\Delta u \le 0$在$S$中，$u \le 0$在$\partial S$上。证明$u \le 0$在$S$中。利用一个在$|x|$大的地方也大的正调和函数。然后说明"有界"一词不能去掉。
:::

::: exercise exr:emx-corner {level=2}
1. 设$U = \{ x_1 > 0, x_2 > 0, |x| < 1 \}$且$u = -x_1 x_2$。则$u$是调和函数，满足$u < u(0)$在$U$中。证明：对每个满足$-t\nu \in U$的$t > 0$较小的单位向量$\nu$，@eq:emx-hopf在$x_0 = 0$处不成立。
2. 对角度为$\omega \in (0, 2\pi)$的扇形和函数$-r^\alpha \sin \alpha \theta$做同样的事。对哪些$\omega$，@eq:emx-hopf中的极限为正？
:::

::: exercise exr:emx-cubic {level=2}
设$U$有界，$f$在$U$上有界，$g$在$\partial U$上连续。证明问题：在$U$中$-\Delta u + u^3 = f$，在$\partial U$上$u = g$，至多有一个解。并证明$|u| \le \max \big( \max |g|, \, \sup |f|^{1/3} \big)$。为什么这个界成立，而与$U$的大小无关？
:::

::: exercise exr:emx-large-drift {level=2}
设$U$有界，且$|x_1| < R$在$U$中。设$|b| \le \beta$且$\beta > 0$。设$-\Delta u + b \cdot \nabla u = f$在$U$中，满足$u = 0$在$\partial U$上以及$|f| \le 1$。

1. 利用$e^{kR} - e^{k x_1}$的倍数，取$k = 2 \beta$，证明$|u| \le \frac{1}{2\beta^2} ( e^{4\beta R} - 1 )$。
2. 假设$b_1 \ge \beta_1 > 0$在$U$中成立。证明$|u| \le \frac{2R}{\beta_1}$。与@ex:emx-outward比较。
:::

::: exercise exr:emx-touching {level=3}
设$U$连通。

1. 设$u \ge 0$满足$Lu \ge 0$，系数有界，且$c$可取任意符号。又设对某个$x_1 \in U$，$u(x_1) = 0$成立。由@thm:emx-strong中$c \ge 0$的情形推出$u = 0$。
2. 设$f(x, s, p)$在$U \times \mathbb{R} \times \mathbb{R}^n$上属于类$C^1$，且$u \le v$是$-\Delta u = f(x, u, \nabla u)$的两个解。证明$u = v$，或$u < v$在$U$中成立。
3. 设$n = 1$。常微分方程的哪个定理给出了第2部分，甚至更多？
:::

::: exercise exr:emx-convex-direction {level=3}
设$U$在平面$x_1 = 0$上有界且对称，并在方向$x_1$上为凸：若两点$x, y$仅在第一坐标上不同，则$U$包含这两点之间的线段。设$f$在有界区间上满足利普希茨条件。设$u$在$\bar U$上属于类$C^2$，且$-\Delta u = f(u)$与$u > 0$在$U$中成立，在$\partial U$上满足$u = 0$。证明$u$关于平面$x_1$对称，且$\partial_1 u < 0$对$x_1 > 0$成立。帽状区域不必连通。
:::

::: exercise exr:emx-serrin {level=3}
设$n \ge 2$，并设$U$有界且连通，其边界属于类$C^2$。设$u$在$\bar U$上属于类$C^2$，且$-\Delta u = 1$在$U$中成立，在$\partial U$上成立$u = 0$和$\partial_\nu u = -\kappa$，其中$\kappa$为常数。Serrin 证明了$U$是一个球。将平面$x_1 = \lambda$从右侧移入。设$\Sigma_\lambda'$为帽状区域$\Sigma_\lambda = U \cap \{ x_1 > \lambda \}$的镜像。可利用如下事实：它一直位于$U$内，直到首次出现$\lambda^*$。此时，要么（a）$\bar \Sigma_{\lambda^*}'$在一点与$\partial U$相切，且该点处$x_1 < \lambda^*$成立，要么（b）平面在某点与$\partial U$垂直。

1. 设$w(x) = u(x^{\lambda^*}) - u(x)$在帽内。证明$w$是调和的，且$w \ge 0$成立。在帽的每个分量中，或者$w > 0$，或者$w = 0$。
2. 用霍普夫引理证明：在情形（a）中，在某个分量上有$w = 0$。
3. 在情形（b）中，设该点为$0$，$\lambda^* = 0$，并设$U$在$0$附近为$\{ x_n > \psi(x') \}$，其中$\nabla \psi(0) = 0$。证明$w$的所有一阶和二阶导数在$0$处均为$0$。若在$0$处的分量中有$w > 0$，则将$w$与$x_1 \big( e^{-k|x - y|^2} - e^{-kr^2} \big)$在半环$y = r e_n$中比较，并找到满足$\varepsilon > 0$的$w(t, 0, \dots, 0, t) \ge \varepsilon t^2$。这导致矛盾。
4. 推得$U$关于平面$x_1 = \lambda^*$对称，进而可知$U$是一个球。
:::

::: exercise exr:emx-logistic-unique {level=3}
设$U$有界且连通，且设$\mu > \lambda_1$。

1. 证明@eq:emx-logistic只有一个弱解$u \ge 0$，$u \ne 0$。首先，将解与来自@thm:emx-iteration的$u_{\max}$就$0$、$1$进行比较。然后，用其中一个方程检验另一个解。
2. 设$u_\mu$为该解。证明$\int_U u_\mu \varphi_1 \, dx \le \big( 1 - \frac{\lambda_1}{\mu} \big) \int_U \varphi_1 \, dx$。当$\mu \to \lambda_1$时会怎样？
:::

::: exercise exr:emx-cube {level=3}
设$Q = \{ |x_i| < d, \ i = 1, \dots, n \}$，并设$-\Delta u = f$在$Q$中，满足$|u| \le M$和$|f| \le F$。证明
$$ |\partial_n u(0)| \le \frac{n}{d} \, M + \frac d2 \, F . $$
考虑半立方体$x_n > 0$中的$\varphi(x) = \frac12 \big( u(x', x_n) - u(x', -x_n) \big)$。将其与$\frac{M}{d^2} \big( |x'|^2 + x_n ( nd - (n-1) x_n ) \big) + \frac F2 x_n (d - x_n)$比较。
:::

::: exercise exr:emx-gidas {level=4 source=gidas1979}
Gidas、Ni 和 Nirenberg 的论文讨论的内容不止于球。设$f$在有界区间上满足利普希茨条件。

1. 设$A = \{ \rho < |x| < R \}$，并设$u$在$\bar A$上属于类$C^2$，其中$-\Delta u = f(u)$和$u > 0$在$A$中成立，且对$|x| = R$有$u = 0$成立。对$|x| = \rho$不加任何假设。证明$u$的径向导数对$\frac{\rho + R}2 \le |x| < R$为负。图@fig:emx-annulus(b) 中的解在何处取得最大值？
2. 设$f(r, s)$连续，关于$r$在弱意义下递减，且在有界区间上关于$s$满足利普希茨条件，其中$r \in [0, R]$和$s$使用同一常数。证明对$-\Delta u = f(|x|, u)$有@thm:emx-moving-planes成立。
:::

::: exercise exr:emx-sliding {level=4 source=berestyckinirenberg1991}
Berestycki 和 Nirenberg 还用滑动函数代替反射函数。设$\omega \subset \mathbb{R}^{n-1}$有界、开且连通，并设$U = (-a, a) \times \omega$。设$f$在$[-1, 1]$上满足利普希茨条件。设$u$和$v$在$\bar U$上属于类$C^2$，且$-\Delta u = f(u)$、$-\Delta v = f(v)$和$-1 < u, v < 1$在$U$中成立。它们具有相同的边界值：在$x_1 = -a$上为$-1$，在$x_1 = a$上为$1$，而在$(-a, a) \times \partial \omega$上，边界值是关于$x_1$在弱意义下递增的函数。

1. 对$0 < \tau < 2a$，设$w_\tau(x) = u(x + \tau e_1) - v(x)$在$(-a, a - \tau) \times \omega$上定义。证明对所有$\tau$有$w_\tau \ge 0$成立。先从$2a$附近的$\tau$开始。
2. 得出$u = v$，且$u(x_1, y)$随$x_1$严格增加。
:::

::: exercise exr:emx-first-mu {level=2 compute=true}
从超解$1$出发、取$K = \mu$，对$-\Delta u = \mu u (1 - u)$作单调迭代，分别在区间$(0, 1)$上和单位正方形上。当$\mu$较小时，迭代收敛到$0$。用二分法找出使迭代收敛失效的最小$\mu$。使用`examples/N11/maximum`的`FirstMu`。与区域的和网格的$\lambda_1$作比较。当最大值低于$0.001$时程序停止。这使答案改变了多少？
:::

::: exercise exr:emx-lean-maximum {level=2 lean=true}
在 Lean 中证明：若$u$在$(0, 1)$上属于类$C^2$，且在那里满足$-u'' < 0$，则$u$在$(0, 1)$中没有局部最大值。使用 Mathlib 中针对局部*最小值*的二阶导数判别法。
:::

## 谈谈它

- 本章哪些证明着眼于一个点，哪些证明着眼于正测度的集合？每种方法各自需要$u$的哪些性质？
- “问题是对称的，所以解也是对称的。”举一个此说法不成立的例子，并说明@thm:emx-moving-planes补充了什么。
- 项目：用网格点填充一个正方形，并固定边界上的值。把每个内部点的值换成其四个相邻点的平均值，反复进行，可手算或用电子表格。一次从下方开始，一次从上方开始。两个表格何时在两位数字上一致？
