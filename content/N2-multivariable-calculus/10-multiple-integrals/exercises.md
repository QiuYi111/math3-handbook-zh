---
title: 练习
---

::: exercise exr:mult-box-practice {level=1}
用迭代积分计算。

1. $\iint_{[0,2] \times [0,1]} (x^2 y + 3y^2) \, dA$.
2. $\iint_{[0,\pi] \times [0,\pi/2]} \sin x \cos y \, dA$.
3. $\iiint_{[0,1] \times [0,2] \times [0,3]} (x + y + z) \, dV$.
:::

::: exercise exr:mult-region-practice {level=1}
画出区域并计算积分。

1. $\iint_D (x + y) \, dA$，其中$D$是顶点为$(0, 0)$、$(2, 0)$和$(0, 2)$的三角形。
2. $\iint_D y \, dA$，其中$D$由$y = \sqrt{x}$、$y = 0$和$x = 4$所围成。
3. 两条抛物线 $y = x^2$ 和 $y = 2 - x^2$ 之间的区域的面积。
:::

::: exercise exr:mult-sums-practice {level=1}
设函数$f(x, y) = x + 2y$定义在正方形$Q = [0, 2] \times [0, 2]$上，并设$P$是把$Q$分成四个单位正方形的划分。

1. 计算下和$L(f, P)$与上和$U(f, P)$。
2. 计算中点和，即以每个小方格中心为采样点的黎曼和。
3. 计算$\iint_Q f \, dA$的方法是@thm:fubini-box。验证它的值介于$L(f, P)$与$U(f, P)$之间，并解释中点法为何能精确得到它。
:::

::: exercise exr:mult-mass-practice {level=1}
一块薄板填充了正方形$[0, 1]^2$，其密度为$\rho(x, y) = 1 + x$。

1. 求平板的质量。
2. 求其质心（@def:centre-of-mass）。它在正方形中心的左边还是右边？为什么？
3. 求其关于$z$轴的转动惯量，该轴通过原点且垂直于板面（@def:moment-of-inertia）。
:::

::: exercise exr:mult-order-practice {level=2}
改变积分顺序，然后计算。

1. $\int_0^1 \int_{\sqrt y}^1 \sqrt{1 + x^3} \, dx \, dy$.
2. $\int_0^2 \int_{y/2}^1 e^{x^2} \, dx \, dy$.
3. $\int_0^1 \int_x^1 \frac{\sin y}{y} \, dy \, dx$.
:::

::: exercise exr:mult-cone {level=2}
1. 计算以点$(0, 0, 0)$、$(1, 0, 0)$、$(0, 1, 0)$和$(0, 0, 1)$为顶点的四面体的体积，作为三重积分，积分顺序为$dz \, dy \, dx$。
2. 一个圆锥的高为$h$，底面是一个半径为$r$的圆盘。用与底面平行的薄片和@eq:mult-slices，证明其体积为$\frac13 \pi r^2 h$。可以使用：半径为$\rho$的圆盘，其面积为$\pi \rho^2$。
3. 用同样的方法，求一个高为$h$、底面是边长为$s$的正方形的棱锥的体积。
:::

::: exercise exr:mult-centroid {level=2}
1. 求曲线$y = \sin x$一个拱下方区域的质心，其中$0 \le x \le \pi$。
2. 求半球体$x^2 + y^2 + z^2 \le 1$、$z \ge 0$的质心。以高度$z$为切片，利用半球体的体积$\frac23 \pi$。
:::

::: exercise exr:mult-parallel-axis {level=2}
设$D$是质量为$m$、质心为$\bar{\mathbf{x}}$的物体。设$L$是一根轴，$L_0$是过点$\bar{\mathbf{x}}$且与$L$平行、与$L$相距$s$的轴。

1. 证明平行轴定理：$I_L = I_{L_0} + m s^2$。把$L_0$放在$z$轴上，让$L$通过点$(s, 0, 0)$，并使用$\int_D x \rho = 0$。
2. 对于密度为1的立方体$[0, 1]^3$，计算其关于$z$轴上的棱的转动惯量，以及关于通过其中心且平行于该轴的轴的转动惯量，并验证第1部分。
:::

::: exercise exr:mult-improper-practice {level=2}
如同@chk:mult-improper，连续函数$f \ge 0$在$[1, \infty)^2$上的积分是其在正方形$[1, a]^2$上积分的极限$a \to \infty$，当此极限为有限值时。设$p > 0$。

1. 证明$\iint_{[1,\infty)^2} (xy)^{-p} \, dA$有限当且仅当$p > 1$，并求出此时的值。
2. 证明当$p > 2$成立时，$\iint_{[1,\infty)^2} (x + y)^{-p} \, dA$为有限值，且在$p = 3$条件下其值为$\frac14$。
3. 证明在第2部分中，对于$p = 2$，积分是无穷大，因而对所有$p \le 2$也是如此。在该区域上使用不等式$x + y \le xy + 1 \le 2xy$，可解释为何第2部分的积分需要比第1部分更高的幂次。
:::

::: exercise exr:mult-differentiate-under {level=3}
设$f$和$\partial f/\partial x$在$[a, b] \times [c, d]$上连续，且$F(x) = \int_c^d f(x, y) \, dy$。证明$F$可导，并且
$$ F'(x) = \int_c^d \frac{\partial f}{\partial x}(x, y) \, dy . $$
设$G$为右边表达式。证明$G$是连续的，通过@thm:fubini-box及微积分基本定理计算$\int_a^x G(t) \, dt$，并求导。与@lem:tech-differentiate-under比较。
:::

::: exercise exr:mult-graph-content-zero {level=3}
1. 设$f \colon [a, b] \to \mathbb{R}$在N1意义下可积。证明$f$的图像在$\mathbb{R}^2$中具有零内容。使用带有$U(f, P) - L(f, P) < \varepsilon$的划分，如@fig:mult-content-zero所示。
2. 设$\boldsymbol{\gamma} \colon [0, 1] \to \mathbb{R}^2$满足$\lVert \boldsymbol{\gamma}(s) - \boldsymbol{\gamma}(t) \rVert \le K |s - t|$。证明$\boldsymbol{\gamma}$的像具有零内容。将$[0, 1]$切成$k$等份，并用一个正方形覆盖每一份的像。
3. 设$D_1$和$D_2$是乔丹可测的。证明$D_1 \cap D_2$和$D_1 \setminus D_2$是乔丹可测的。
:::

::: exercise exr:mult-iterated-differ {level=3}
令$f(x, y) = \dfrac{x - y}{(x + y)^3}$代入$(x, y)$于$[0, 1]^2$，除原点外。

1. 证明 $\frac{\partial}{\partial y} \frac{y}{(x + y)^2} = f(x, y)$，并计算 $\int_0^1 \big( \int_0^1 f(x, y) \, dy \big) dx$。
2. 换序计算这个积分。为何这不与@thm:fubini-box矛盾？
3. 证明对每个$\delta$∈$(0, 1)$，$\iint_{[\delta, 1]^2} f \, dA = 0$成立。因此，在正方形$[\delta, 1]^2$上的极限为 0，这是第三个答案。
:::

::: exercise exr:mult-cubature-compute {level=2 compute=true}
使用函数`Product`、`MidpointRule`和`MonteCarlo`的`examples/N2/cubature`。

1. 估计$\iint_D e^{-(x^2 + y^2)} \, dA$在单位圆盘$D$上的值，其精确值为$\pi(1 - e^{-1})$（见第11章）。将函数在$[-1, 1]^2$上延拓为0。对$N = k^2$个点、$k = 10, 30, 100, 300, 1000$次的中点法和蒙特卡洛方法，列出误差表。
2. 用中点法则在$k = 2, \dots, 6$的情形下估计$\int_{[0,1]^6} e^{x_1 + \dots + x_6} \, d\mathbf{x} = (e - 1)^6$，得$N = k^6$；对相同的$N$使用蒙特卡洛方法。以$N$为横坐标，在对数刻度上画出相对误差，并估计斜率。哪种方法更好？从哪个$N$开始？
:::

::: exercise exr:mult-fubini-lean {level=2 lean=true}
在 Mathlib 中，积分是勒贝格积分（@rem:mult-lebesgue），矩形 $[a, b] \times [c, d]$ 是 `Set.Icc a b ×ˢ Set.Icc c d`。设 `f : ℝ × ℝ → ℝ` 为连续函数。在 Lean 中证明：函数 `f` 在矩形上的积分等于迭代积分，其中使用 `MeasureTheory.setIntegral_prod`。然后证明两个迭代积分相等，其中使用 `MeasureTheory.integral_integral_swap`。在两种情况下，首先证明 `f` 在矩形上可积，因为它在紧集上连续。
:::

::: lean exr:mult-fubini-lean
:::

::: exercise exr:mult-basel {level=4 source=beukers1993}
本题用二重积分证明$\sum_{n=1}^\infty \frac{1}{n^2} = \frac{\pi^2}{6}$，结果出自 Beukers、Calabi 和 Kolk 的工作。第4部分用到了第11章的变量替换定理（@thm:change-of-variables）。

1. 设$0 < a < 1$。把$\frac{1}{1 - xy}$展开成几何级数，证明$\iint_{[0,a]^2} \frac{dA}{1 - xy} = \sum_{n=1}^\infty \frac{a^{2n}}{n^2}$。令$a \to 1$，得到反常积分$\iint_{[0,1]^2} \frac{dA}{1 - xy} = \sum_{n \ge 1} \frac{1}{n^2}$。
2. 同样地，证明 $\iint_{[0,1]^2} \frac{dA}{1 - x^2 y^2} = \sum_{k \ge 0} \frac{1}{(2k + 1)^2}$。
3. 证明 $\sum_{n \ge 1} \frac{1}{n^2} = \frac43 \sum_{k \ge 0} \frac{1}{(2k + 1)^2}$。
4. 设$T$为开三角形$u > 0$、$v > 0$、$u + v < \pi/2$。证明$\Phi(u, v) = \big( \frac{\sin u}{\cos v}, \frac{\sin v}{\cos u} \big)$将$T$一一映射到开方形$(0, 1)^2$，且其雅可比行列式在像点$(x, y)$处为$1 - x^2 y^2$。由此得出$\iint_{[0,1]^2} \frac{dA}{1 - x^2 y^2}$等于$T$的面积，即$\pi^2/8$。
5. 得出 $\sum_{n \ge 1} \frac{1}{n^2} = \frac{\pi^2}{6}$。
:::

## 谈谈它

- 在@exr:mult-iterated-differ中，同一函数的两个迭代积分不同。@thm:fubini-box中的哪一个假设失效？谈谈一个仅计算迭代积分的程序如何在不发出警告的情况下给出错误答案。
- 正方形中两个坐标均为有理数的点所组成的集合，在本章的意义下没有面积（@pit:mult-not-jordan），但它是一个可数集。讨论它是否应有面积 0，以及@rem:mult-lebesgue对此有何说明。
- 乘积中点法则在$n$维需要$k^n$个点，蒙特卡洛方法在每维约需$\sigma^2 / \varepsilon^2$个点以达到标准误差$\varepsilon$。讨论蒙特卡洛方法在哪个维度开始占优。
- 教朋友如何在@ex:mult-order-swap中改变积分顺序。画出区域，先用竖直线切开，再用水平线切开，从图中读出新的积分限。
- 一个小项目：编写一个程序，用一组小正方形覆盖平面上的一个区域，并将其中心位于该区域内的正方形的面积相加。利用该程序估算单位圆的面积，以及位于$y = x^2$与$y = 2 - x^2$之间的区域的面积，并展示当正方形变小时误差如何减小。
