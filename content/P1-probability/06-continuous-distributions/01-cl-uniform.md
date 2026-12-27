---
title: 均匀分布规律
---

一家商店把每个价格四舍五入到最接近的分。舍入误差在$-\frac12$分到$\frac12$分之间，这个区间内没有哪一部分更可能。公交车每10分钟来一趟，你在一个随机时刻到达车站。等待时间在0到10分钟之间，同样没有哪一部分更可能。这两个结果在各自区间上都服从均匀分布。

## 定义

第一章把区间上的均匀概率作为概率空间建立起来（@def:uniform-interval）。这里我们把它看作一个随机变量的分布律。

::: definition def:uniform-law (均匀分布)
设$a < b$为实数。随机变量$X$在$[a, b]$上具有**均匀分布**，若其密度为
$$ f(x) = \begin{cases} \dfrac{1}{b - a} , & a \le x \le b , \\[1ex] 0 , & \text{otherwise.} \end{cases} $$
我们写$X \sim \operatorname{Unif}(a, b)$。
:::

::: lean def:uniform-law
:::

密度在$[a, b]$上为常数，其积分为$(b - a) \cdot \frac{1}{b - a} = 1$。密度在单点上的取值不改变任何概率（@prop:rv-density-facts）。所以开区间$(a, b)$给出同样的分布律，我们不再区分这两种情形。对密度积分就得到分布函数。
$$ F(x) = \begin{cases} 0 , & x < a , \\ \dfrac{x - a}{b - a} , & a \le x \le b , \\ 1 , & x > b . \end{cases} $$ {#eq:cl-uniform-cdf}
@fig:cl-uniform展示了两个函数在$\operatorname{Unif}(1, 4)$中的图像。区间内任一段的概率等于该段长度除以$b - a$，无论该段位于何处。

::: figure fig:cl-uniform {fig=p1-uniform-density width=1}
$[1, 4]$上的均匀分布。 (a) 密度在$[1, 4]$上取值为$\frac13$；阴影区域在$[2, 3]$上的面积为$\mathbb{P}(2 \le X \le 3) = \frac13$。 (b) 分布函数是一条从1处值为0、到4处值为1的直线；在2到3之间上升了$\frac13$。
:::

均匀随机变量的例子：

- 价格的舍入误差，以分为单位，$\operatorname{Unif}(-\frac12, \frac12)$；
- 每10分钟来一趟的公交车，等待它的时间，$\operatorname{Unif}(0, 10)$——前提是我们随机时刻到达；
- 转盘转过的角度，$\operatorname{Unif}(0, 2\pi)$；
- 随机数生成器的输出，$\operatorname{Unif}(0, 1)$；它有许多取值，这里把它理想化。

反例：在整个实轴上不存在均匀分布 $\mathbb{R}$。在 $\mathbb{R}$ 上的常数密度 $c$ 的积分 $\infty$ 当 $c > 0$ 时成立，当 $0$ 时为 $c = 0$，永远不等于 1。同样地，在 $[0, \infty)$ 上也不存在均匀分布。所有取值等可能的“随机实数”并不存在。

## 均匀分布的性质

::: proposition prop:cl-uniform-facts (均匀分布的性质)
设 $X \sim \operatorname{Unif}(a, b)$。

1. 对于$a \le c \le d \le b$，$\mathbb{P}(c \le X \le d) = \dfrac{d - c}{b - a}$。
2. 如果 $U \sim \operatorname{Unif}(0, 1)$，那么 $a + (b - a) U \sim \operatorname{Unif}(a, b)$。
3. $\mathbb{E}[X] = \dfrac{a + b}{2}$ 和 $\operatorname{Var}(X) = \dfrac{(b - a)^2}{12}$。
:::

::: proof
1. 由@prop:rv-density-facts可知，概率为$\int_c^d \frac{dx}{b - a} = \frac{d - c}{b - a}$。
2. 应用 @thm:density-transform 与 $I = (0, 1)$ 和 $g(u) = a + (b - a) u$。$U$ 在 $I$ 和 $g'(u) = b - a \neq 0$ 上的密度为 1，因此 $J = (a, b)$ 的逆是 $h(y) = (y - a)/(b - a)$ 和 $h'(y) = 1/(b - a)$。该定理给出了在 $1 \cdot \frac{1}{b - a}$ 上的密度 $(a, b)$，其余地方为 0。
3. 首先令 $U \sim \operatorname{Unif}(0, 1)$。然后令 $\mathbb{E}[U] = \int_0^1 u \, du = \frac12$，并由 @thm:lotus得 $\mathbb{E}[U^2] = \int_0^1 u^2 \, du = \frac13$。所以由 @prop:variance-formula得 $\operatorname{Var}(U) = \frac13 - \frac14 = \frac1{12}$。由第2部分可知，$X$的分布与 $a + (b - a) U$相同，且均值和方差仅依赖于分布。线性性（@thm:linearity-expectation）给出 $\mathbb{E}[X] = a + \frac{b - a}{2} = \frac{a + b}{2}$，而 @prop:variance-formula给出 $\operatorname{Var}(X) = (b - a)^2 \cdot \frac1{12}$。
:::

::: lean prop:cl-uniform-facts
:::

期望是中点，正如对称性所提示的。标准差为$(b - a)/\sqrt{12} \approx 0.29 \, (b - a)$。性质2反过来也成立：若$X \sim \operatorname{Unif}(a, b)$，则$(X - a)/(b - a) \sim \operatorname{Unif}(0, 1)$。所以每个均匀分布都是标准均匀分布$\operatorname{Unif}(0, 1)$经过拉伸和平移得到的。

::: example ex:cl-uniform-stick (例题：较近的一端)
一个点$X$在长度为1的棒上均匀分布，即$[0, 1]$。设$D$为点$X$到较近一端的距离。求$D$的分布律及其期望。

该距离为$D = \min(X, 1 - X)$，取值在$[0, \frac12]$中。对$0 \le d \le \frac12$，事件$\{D \le d\}$就是$\{X \le d\} \cup \{X \ge 1 - d\}$，它是两个不相交部分的并，每部分长度为$d$。所以$F_D(d) = 2d$在$[0, \frac12]$上成立，在下方$F_D = 0$，在上方$F_D = 1$。这是@eq:cl-uniform-cdf，取$a = 0$和$b = \frac12$，所以$D \sim \operatorname{Unif}(0, \frac12)$，且$\mathbb{E}[D] = \frac14$。
:::

::: pitfall pit:cl-uniform-functions (均匀随机变量的函数很少还是均匀的)
若$U \sim \operatorname{Unif}(0, 1)$，则$2U$和$3 - U$都是均匀的，但$U^2$不是。它的分布函数在$0 \le y \le 1$上为$\mathbb{P}(U^2 \le y) = \mathbb{P}(U \le \sqrt y) = \sqrt y$，所以$U^2$取小值的次数比取大值的次数多。只有仿射变换能保持分布律均匀。
:::

::: check chk:cl-uniform
1. 价格的舍入误差$E$以分为单位服从$\operatorname{Unif}(-\frac12, \frac12)$。求$\mathbb{P}(\lvert E \rvert > 0.4)$和$E$的标准差。
2. 公交车每15分钟来一趟，你在一个随机时刻到达。求等待超过10分钟的概率，以及平均等待时间。
3. 设$X \sim \operatorname{Unif}(0, 2)$。求$\mathbb{E}[X^3]$和$1 - X/2$的分布律。
:::
