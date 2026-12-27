---
title: 存在性与唯一性
---

上一节的公式只解特殊的方程。大多数方程，例如$y' = x^2 + y^2$，不能用初等函数表示其解。于是先提出两个问题：初值问题有解吗？解只有一个吗？第二个问题的答案并不总是肯定的。

::: example ex:ode-non-unique (从一点出发的多个解)
考虑 $y' = 3y^{2/3}$, $y(0) = 0$, 其中 $y^{2/3} = (y^2)^{1/3} \ge 0$。函数 $y = 0$是一个解，$y = x^3$也是一个解，因为 $(x^3)' = 3x^2 = 3(x^3)^{2/3}$。对于每一个 $c \ge 0$，函数
$$ y_c(x) = \begin{cases} 0, & x \le c , \\ (x - c)^3, & x > c \end{cases} $$
也是解：两段都满足方程，且在$x = c$处的函数值和导数都是0。所以这个问题有无穷多个解（@fig:ode-non-uniqueness）。静止在这条曲线顶端的小球，可以随时开始滚动。
:::

::: figure fig:ode-non-uniqueness {fig=n1-non-uniqueness width=0.8}
方程$y' = 3y^{2/3}$满足$y(0) = 0$的解：零函数，以及$c = 0, \tfrac12, 1, \tfrac32$时的函数$y_c$，它们在$c$之前一直为0，之后沿着$(x - c)^3$变化。图中还画出了$x < 0$的情形：曲线$x^3$。经过满足$p > 0$的每个点$(p, 0)$，都有无穷多个解：一直留在坐标轴上的零函数，以及每个$c \ge p$的$y_c$，它在$c$处离开坐标轴。
:::

右边$3y^{2/3}$是连续的，但在$y = 0$附近，它随$y$增长得过快：$3y^{2/3}/y = 3y^{-1/3} \to \infty$，当$y \to 0^+$时。下面的条件排除了这种情况。

::: definition def:lipschitz (利普希茨条件)
设$D \subseteq \mathbb{R}^2$。若函数$f : D \to \mathbb{R}$在$D$上关于$y$满足**利普希茨条件**，且常数为$L \ge 0$，即
$$ |f(x, y) - f(x, z)| \le L\, |y - z| \quad\text{for all } (x, y), (x, z) \in D . $$
:::

若对每个固定的$x$，函数$y \mapsto f(x, y)$可导，且导数的绝对值不超过$L$，则由@prop:mvt-lipschitz知该条件成立。所以$f(x, y) = y - x$在$\mathbb{R}^2$上满足该条件，常数取$L = 1$；而$f(x, y) = y^2$在带状区域$|y| \le b$上满足该条件，常数取$L = 2b$，因为$|y^2 - z^2| = |y + z|\,|y - z|$。函数$3y^{2/3}$在包含满足$y = 0$的点的任何矩形上都不满足该条件。

若每当$(x, y) \in D$且所有$(x_n, y_n) \in D$、$x_n \to x$、$y_n \to y$时，都有$f(x_n, y_n) \to f(x, y)$，则称$f : D \to \mathbb{R}$连续。那么，若函数$y$在区间上连续，且其图像在$D$中，则由@thm:sequential-criterion知函数$t \mapsto f(t, y(t))$连续。

## 积分方程

证明的第一步把微分方程化为带积分的方程，这样的方程更容易用极限处理。

::: lemma lem:ode-integral-equation (积分形式)
设$f : D \to \mathbb{R}$连续，$I$是包含$x_0 \in I$的区间，设$y : I \to \mathbb{R}$连续，且对每个$x \in I$有$(x, y(x)) \in D$。则$y$在$I$上是初值问题@eq:ode-ivp的解，当且仅当
$$ y(x) = y_0 + \int_{x_0}^x f(t, y(t))\,dt \quad\text{for all } x \in I . $$ {#eq:ode-integral-equation}
:::

::: proof
被积函数$t \mapsto f(t, y(t))$是连续的。如果$y$是解，那么$y'$就是这个连续函数，由@thm:ftc-second得$y(x) - y(x_0) = \int_{x_0}^x y'$，这正是@eq:ode-integral-equation。如果@eq:ode-integral-equation成立，那么$y(x_0) = y_0$，并且由@thm:ftc-first，$y$可导，且$y'(x) = f(x, y(x))$。
:::

::: lean lem:ode-integral-equation
:::

## 皮卡迭代法

方程@eq:ode-integral-equation说明，$y$是把函数$u$映到$y_0 + \int_{x_0}^x f(t, u(t))\,dt$的映射的不动点。第6章讨论了把区间映到自身的连续映射的不动点（@prop:fixed-point-interval）。这里我们要在函数中找不动点，并尝试最简单的方法：反复应用这个映射。从常数函数$y_0$开始，令
$$ \varphi_0(x) = y_0, \qquad \varphi_{n+1}(x) = y_0 + \int_{x_0}^x f\big(t, \varphi_n(t)\big)\,dt . $$ {#eq:ode-picard}
这就是**皮卡迭代**，函数$\varphi_n$是皮卡迭代项。

::: example ex:ode-picard-exp (y' = y 的皮卡迭代)
对$y' = y$、$y(0) = 1$，得$\varphi_0 = 1$，$\varphi_1(x) = 1 + \int_0^x 1\,dt = 1 + x$，$\varphi_2(x) = 1 + \int_0^x (1 + t)\,dt = 1 + x + x^2/2$，由归纳法得
$$ \varphi_n(x) = 1 + x + \frac{x^2}{2!} + \cdots + \frac{x^n}{n!} . $$
迭代项是级数$\exp$的前n项和，它们在每个有界区间（@fig:ode-picard-iterates）上一致收敛到$e^x$。
:::

::: figure fig:ode-picard-iterates {fig=n1-picard-iterates width=0.8}
方程$y' = y$、$y(0) = 1$在区间$[-2, 2]$上的皮卡迭代$\varphi_0, \dots, \varphi_4$，以及解$e^x$（以彩色显示）。每次迭代增加级数的一项。在$[-1, 1]$上，$\varphi_4$的误差至多为$e/5! = 0.023$。
:::

::: theorem thm:picard-lindelof (皮卡与林德勒夫)
设$a, b > 0$，$R = [x_0 - a, x_0 + a] \times [y_0 - b, y_0 + b]$。设$f : R \to \mathbb{R}$连续，对某个数$M > 0$有$|f| \le M$在$R$上成立，并设$f$在$R$上关于$y$满足利普希茨条件，常数为$L$。设$h = \min(a, b/M)$，$J = [x_0 - h, x_0 + h]$。则问题$y' = f(x, y)$、$y(x_0) = y_0$在$J$上恰有一个解，且皮卡迭代在$J$上一致收敛到它。
:::

::: proof
*第1步：迭代项留在$R$中。* 我们用归纳法证明，每个$\varphi_n$在$J$上连续，且$|\varphi_n(x) - y_0| \le b$。对$\varphi_0$这显然成立。若对$\varphi_n$成立，则$t \mapsto f(t, \varphi_n(t))$在$J$上连续，且绝对值不超过$M$。所以由@thm:ftc-first，$\varphi_{n+1}$有定义且连续，而且$|\varphi_{n+1}(x) - y_0| \le M|x - x_0| \le Mh \le b$。

*第2步：差的缩小很快。* 我们用归纳法证明，对$x \in J$，
$$ |\varphi_{n+1}(x) - \varphi_n(x)| \le \frac{M L^n |x - x_0|^{n+1}}{(n + 1)!} . $$ {#eq:ode-picard-step}
对$n = 0$，这就是第1步的界。假设它对$n$成立，并设$x \ge x_0$；$x < x_0$的情形相同。由利普希茨条件，
$$ |\varphi_{n+2}(x) - \varphi_{n+1}(x)| \le \int_{x_0}^x \big| f(t, \varphi_{n+1}(t)) - f(t, \varphi_n(t)) \big|\,dt \le L \int_{x_0}^x \frac{M L^n (t - x_0)^{n+1}}{(n + 1)!}\,dt , $$
最后一个积分是 $M L^{n+1} (x - x_0)^{n+2}/(n + 2)!$。

*第3步：迭代项收敛。* 记$\varphi_n = y_0 + \sum_{k=0}^{n-1} (\varphi_{k+1} - \varphi_k)$。由@eq:ode-picard-step，第$k$项在$J$上的绝对值不超过$M_k = M L^k h^{k+1}/(k + 1)!$，而$\sum M_k$通过与$\exp(Lh)$的级数比较而收敛。由@thm:weierstrass-m-test，$\varphi_n$在$J$上一致收敛到函数$y$，它由@thm:uniform-limit-continuous是连续的，并满足$|y - y_0| \le b$。

*第4步：极限满足方程。* 对$t \in J$，$|f(t, \varphi_n(t)) - f(t, y(t))| \le L |\varphi_n(t) - y(t)|$，所以在$J$上一致地有$f(t, \varphi_n(t)) \to f(t, y(t))$。由@thm:uniform-limit-integral，@eq:ode-picard中的积分收敛，取极限$n \to \infty$得@eq:ode-integral-equation。由@lem:ode-integral-equation，$y$是$J$上的解。

*第五步：没有其他解。* 设$z$是$J$上的一个解；由@def:ode-first-order可知，其图像位于$R$中。设$u = |y - z|$。由@eq:ode-integral-equation，对$y$和$z$有$u(x) \le L \int_{x_0}^x u(t)\,dt$，再结合利普希茨条件，得在$J$内$x \ge x_0$。由格朗沃尔不等式，结合$C = 0$，得$u = 0$成立。情形$x < x_0$可通过变量替换$x \mapsto 2x_0 - x$同样处理。
:::

::: theorem thm:gronwall (Gronwall不等式)
设$u$在$[x_0, x_1]$上连续且$u \ge 0$，并设$C, L \ge 0$满足
$$ u(x) \le C + L \int_{x_0}^x u(t)\,dt \quad\text{for all } x \in [x_0, x_1] . $$
则对所有$x \in [x_0, x_1]$有$u(x) \le Ce^{L(x - x_0)}$。
:::

::: proof
设$U(x) = C + L \int_{x_0}^x u(t)\,dt$。由@thm:ftc-first，得$U' = Lu \le LU$。所以
$$ \big( e^{-L(x - x_0)} U(x) \big)' = e^{-L(x - x_0)} \big( U'(x) - L U(x) \big) \le 0 , $$
由@prop:derivative-sign-monotone，函数$e^{-L(x - x_0)} U(x)$递减。它在$x_0$处的值为$C$。所以$u(x) \le U(x) \le Ce^{L(x - x_0)}$。
:::

取$C > 0$，同样的论证说明解连续依赖于初值：满足$y(x_0) = y_0$和$z(x_0) = z_0$的两个解满足$|y(x) - z(x)| \le |y_0 - z_0|\, e^{L|x - x_0|}$（@exr:ode-continuous-dependence）。因子$e^{L|x - x_0|}$正是@fig:ode-direction-field所指出的增长。

定理中的区间$J$可以远短于解存在的区间。例如$y' = y^2$、$y(0) = 1$，取$a = b = 1$的矩形，得$M = 4$、$L = 4$和$h = \tfrac14$，而@ex:ode-separable-blowup的解$1/(1 - x)$在$(-\infty, 1)$上存在。可以在$J$的端点再次应用定理，逐步延拓解；后续关于微分方程的一卷会这样做。对于线性方程@thm:linear-first-order，已经给出整个区间上的解。没有利普希茨条件时，连续的右端仍至少给出$x_0$附近的一个解。这是佩亚诺定理（@exr:ode-peano），而@ex:ode-non-unique说明唯一性可能不成立。

::: check chk:ode-picard
1. 计算$y' = 2xy$、$y(0) = 1$的 Picard 迭代$\varphi_1, \varphi_2, \varphi_3$。它们趋近于哪个函数？
2. $f(x, y) = |y|$在$\mathbb{R}^2$上关于$y$满足利普希茨条件吗？$\sqrt{|y|}$呢？
3. 对于$y' = 1 + y^2$、$y(0) = 0$、$a = b = 1$，求$M$、$L$和$h$。比较$h$与@ex:ode-tan。
:::
