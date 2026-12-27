---
title: 练习
---

::: exercise exr:pbt-polar-cycle {level=1}
求系统$r' = r (r - 1)(r - 2)(3 - r)$、$\theta' = 1$的周期轨道，并说明每个轨道是吸引的、排斥的，还是既不吸引也不排斥。对于满足$|\boldsymbol{\xi}| = \frac52$的点$\boldsymbol{\xi}$，$\omega(\boldsymbol{\xi})$是多少？$\alpha(\boldsymbol{\xi})$是多少？
:::

::: exercise exr:pbt-linear-omega {level=1}
对每一个$\boldsymbol{\xi}$和每个线性系统，求$\omega(\boldsymbol{\xi})$和$\alpha(\boldsymbol{\xi})$以及它们的定义域。

1. $x' = -x$, $y' = -2y$.
2. $x' = y$, $y' = -x$.
3. $x' = x$, $y' = -y$.
4. $x' = -x - y$, $y' = x - y$.
:::

::: exercise exr:pbt-is-transversal {level=1}
1. 对于哪个$c > 0$，开线段$\{ (s, 1) : -c < s < c \}$是$x' = y$、$y' = -x - y$的截线？
2. $\{ (s, 0) : 0 < s < 1 \}$是摆系统$x' = y$、$y' = -\sin x$的横截线吗？$\{ (s, 0) : \frac12 < s < 1 \}$呢？
3. 对于@eq:pbt-van-der-pol，证明正$x$轴上每一段其闭包避开$\mathbf{0}$的线段都是横截线，并求出轨道穿越该线段的方向。
:::

::: exercise exr:pbt-annulus {level=2}
考虑 $x' = x - y - x(x^2 + 2y^2)$, $y' = x + y - y(x^2 + 2y^2)$。

1. 证明 $r' = r \big( 1 - r^2 (1 + \sin^2 \theta) \big)$ 和 $\theta' = 1$。
2. 找出一个环形区域 $a \le r \le b$，使其为不含平衡点的捕获区域，并得出该系统存在周期轨道的结论。
3. 证明每一个周期轨道都位于环形区域$1/\sqrt2 \le r \le 1$中。
:::

::: exercise exr:pbt-polar-map {level=2}
考虑$r' = r (1 - r)$, $\theta' = 1$，即$r = \sqrt{x^2 + y^2}$时的系统$x' = x (1 - r) - y$, $y' = y (1 - r) + x$。

1. 解径向方程，并把正$x$轴上参数为$r_0$的庞加莱映射$P$写成闭式。
2. 证明$P$是递增的，其唯一的不动点是$1$，且$P'(1) = e^{-2\pi}$。
3. 计算矢量场的散度，并验证 $P'(1)$ 与 @thm:pbt-cycle-stability。
:::

::: exercise exr:pbt-multiplier {level=2}
设$h$在$(0, \infty)$上属于类$C^1$，考虑$r' = r h(r)$、$\theta' = 1$，满足$h(\rho) = 0$，对某个$\rho > 0$成立。

1. 在$\rho$处对径向方程线性化，并证明圆$r = \rho$的庞加莱映射满足$P'(\rho) = e^{2\pi \rho h'(\rho)}$。
2. 证明该场的散度为$2h(r) + r h'(r)$，并用@eq:pbt-multiplier验证第1部分。
3. 求$r' = r(1 - r^2)(r^2 - 4)$、$\theta' = 1$的两个闭轨的乘子。
:::

::: exercise exr:pbt-connected {level=2}
设$S$为带状区域$|x| < 1$，$\varepsilon > 0$，$H(x, y) = (1 - x^2)/(1 + y^2)$，并考虑$\mathbf{x}' = J \nabla H - \varepsilon H \nabla H$，其中$J$同@eq:pbt-saddle-cycle。

1. 证明直线$x = 1$和$x = -1$是不变的，它们各自构成一个轨道，且$S$也是不变的。
2. 证明$\frac{d}{dt} H = -\varepsilon H \lVert \nabla H \rVert^2$，并说明$\mathbf{0}$是$S$中唯一的平衡点。
3. 设$\boldsymbol{\xi} \in S$，$\boldsymbol{\xi} \ne \mathbf{0}$。证明$\omega(\boldsymbol{\xi})$不含$S$中的任何点。
4. 计算表明，从$(0, 1)$出发、取$\varepsilon = 0.1$的解沿环路运行，这些环路靠近两条直线，且$|y|$越来越大。解释为什么此时$\omega(\boldsymbol{\xi})$是这两条直线的并集，以及为什么这并不与@thm:pbt-limit-set矛盾。
:::

::: exercise exr:pbt-torus {level=2}
设$a$为无理数，用$\{ t \}$表示$t$的小数部分。

1. 证明$\{ k a \}$，$k = 0, 1, 2, \dots$，各不相同。
2. 已知$N \ge 1$，用抽屉原理证明$\{ 0 \cdot a \}, \dots, \{ N a \}$中有两个数彼此相差不到$1/N$，并由此推出：存在某个$\{ m a \}$，$m \ge 1$，它落在$(0, 1/N)$或$(1 - 1/N, 1)$中。
3. 由此推出$\{ k a \}$，$k \ge 0$，在$[0, 1]$中稠密，并且@sec:pbt-next的流在环面上的每条轨道都以整个环面为$\omega$-极限集。
:::

::: exercise exr:pbt-glycolysis-corners {level=2}
在@ex:pbt-glycolysis中，向量场在五边形$K$边界的某些点处与边界相切。

1. 找出这些点：顶点$(0, 0)$、$(0, b/a)$和$(b, b/a)$，以及零斜线竖直边顶端的点。
2. 对其中每一点，证明当$t \ge 0$较小时解仍留在$K$中，因此@lem:pbt-boundary适用。在$(0, b/a)$处计算$x'$、$y'$、$y''$和$y'''$。
3. 证明当$a = 0.08$、$b = 0.6$时，竖直边位于$x \approx 7.97$处，即直线$x + y = b + b/a$与零斜线$y = x/(a + x^2)$的交点处。
:::

::: exercise exr:pbt-compute {level=2 compute=true}
用 Go 包`poincare`或你自己的求解器，计算$\mu = 0.1, 0.5, 1, 2, 5, 10$时的范德波尔振子闭轨。

1. 求闭轨与正$x$轴的交点$(s^*, 0)$，以及周期$T(\mu)$。在$\mu$较小时将$T$与$2\pi$比较，在$\mu$较大时与$(3 - 2\ln 2)\mu$比较。
2. 将闭轨上$|x|$的最大值与$2$比较。
3. 用差商计算$\log P'(s^*)$，并用@eq:pbt-multiplier计算，即沿一个周期对$\mu (1 - x^2)$积分。
:::

::: exercise exr:pbt-lean {level=2 lean=true}
在 Lean 中证明常数函数$r(t) = 1$是$r' = r(1 - r^2)$的解，其中`norm_num`给出该场的值，并使用`hasDerivAt_const`。然后证明拓扑空间上流$\varphi \colon \mathbb{R} \to \alpha \to \alpha$的不动点$\mathbf{p}$属于其自身的 Mathlib$\omega$-极限集`omegaLimit atTop ϕ {p}`。
:::

::: lean exr:pbt-lean
:::

::: exercise exr:pbt-semistable {level=3}
考虑 $r' = r (1 - r)^2$, $\theta' = 1$。

1. 证明单位圆$\Gamma$是一个周期轨道，其内部的解趋向于它，而外部的解会离开每一个有界区域。
2. 由其庞加莱映射证明$P'(1) = 1$，分别用@exr:pbt-multiplier的方法和散度的方法。
3. $\Gamma$在@def:pbt-limit-cycle的意义下是极限环吗？它是吸引的吗？
:::

::: exercise exr:pbt-omega-intersection {level=3}
设$\boldsymbol{\xi}$的解对所有$t \ge 0$都存在。

1. 证明@eq:pbt-omega-intersection。
2. 推出$\omega(\boldsymbol{\xi})$是闭的，且无需对解作任何有界性假设。
3. 证明当$s \ge 0$时$\omega(\varphi_s(\boldsymbol{\xi})) = \omega(\boldsymbol{\xi})$。
4. 设$\boldsymbol{\xi}$的解对所有$t \le 0$都属于紧集$K \subseteq W$。陈述并证明@thm:pbt-limit-set的类似结论对$\alpha(\boldsymbol{\xi})$成立，并利用向量场$-\mathbf{f}$。
:::

::: exercise exr:pbt-encloses {level=3}
设$\mathbf{f}$在$\mathbb{R}^2$上属于类$C^2$，且设$K = \{ a \le r \le b \}$是一个不含平衡点的捕获区域。

1. 证明$K$中包含一个周期轨道$\Gamma$。
2. 证明$\Gamma$内部存在一个平衡点，且$\Gamma$包围了圆盘$r < a$。
3. 若$\operatorname{div} \mathbf{f} < 0$在$K$上成立，则$K$中恰好包含一个周期轨道。
:::

::: exercise exr:pbt-saddle-square {level=3}
考虑正方形$Q = [0, \pi]^2$上的@eq:pbt-saddle-cycle，其中$\varepsilon > 0$。

1. 证明$Q$是一个捕获区域。
2. 证明中心$\mathbf{c} = (\pi/2, \pi/2)$是一个排斥焦点，四个角点都是鞍点。
3. 证明$Q$中不存在周期轨道。
4. 哪一个@thm:pbt-trapping的假设不成立？
:::

::: exercise exr:pbt-lienard-apply {level=3}
1. 证明$x'' + \mu (x^4 - 1) x' + x = 0$与$\mu > 0$满足@prop:pbt-lienard的条件，并求出$a$。
2. 雷利方程 $x'' - (1 - x'^2) x' + x = 0$不是李纳德型方程。利用 @exr:phpl-lienard，证明它恰好有一个周期轨道，且该轨道吸引除 $\mathbf{0}$外的所有其他轨道。
3. 对于$g(x) = (x^2 - 1)(x^2 - 4)$和$h(x) = x$，计算$G$，并说明假设条件不成立。在$(0, \infty)$上计算$G$的符号变化次数。
:::

::: exercise exr:pbt-bendixson-paper {level=4 source=bendixson1901}
本迪克森1901年的论文@bendixson1901研究了$\frac{dy}{dx} = \frac{Y(x, y)}{X(x, y)}$的积分曲线。

1. 阅读关于半轨道极限的部分，用@thm:pbt-poincare-bendixson的记号表述他的结论。他假设了$X$和$Y$中的什么内容？他对奇点做了哪些假设？
2. 将他关于单调交叉的论证与@thm:pbt-monotone的证明进行比较。他用什么代替了乔丹曲线定理？
3. 找出他关于闭合曲线不存在的准则，并与@thm:phpl-dulac进行比较。
:::

::: exercise exr:pbt-vanderpol-paper {level=4 source=vanderpol1926}
范德波尔1926年发表的关于弛张振荡的论文[@vanderpol1926]研究了以他名字命名的方程。

1. 阅读论文并将其方程写成形式@eq:pbt-van-der-pol。他在电路中$\mu$的物理意义是什么？
2. 他采用等倾线法绘制积分曲线。画出$\frac{dy}{dx} = \frac{-x + \mu (1 - x^2) y}{y}$的$\mu = 1$的等倾线，并手工描绘认为周期的曲线。
3. 他估算了$\mu$较大时的周期。将他的估算与$(3 - 2\ln 2)\mu$比较，并与在$\mu = 5$、$\mu = 10$下计算出的周期$11.61$、$19.08$进行比较。
:::
