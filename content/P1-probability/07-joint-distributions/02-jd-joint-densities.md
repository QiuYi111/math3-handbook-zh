---
title: 联合质量函数、联合密度和边缘分布
---

抛一枚公平硬币三次。设$X$为前两次抛掷中出现的正面数，$Y$为三次抛掷中出现的正面总数。每种序列的概率均为$\frac18$。有序对$(X, Y)$仅取六个值，我们可以将每个值的概率列成一张表格。

## 联合概率质量函数

::: definition def:jd-joint-pmf (联合概率质量函数)
若随机向量$(X, Y)$的取值都在可数集合$S \subseteq \mathbb{R}^2$中，则称它为离散随机向量。它的**联合概率质量函数**（简称联合 pmf）是
$$ p_{X,Y}(x, y) = \mathbb{P}(X = x, \ Y = y) , \qquad (x, y) \in \mathbb{R}^2 . $$
:::

::: lean def:jd-joint-pmf
:::

这对变量是离散的，当且仅当$X$和$Y$都离散：若$X$的取值在$S_1$中，$Y$的取值在$S_2$中，则$(X, Y)$的取值在可数集合$S_1 \times S_2$中。联合 pmf 处处不小于 0，在$S$之外为 0，并且由可数可加性，其值之和为 1。对平面上的集合$B$，
$$ \mathbb{P}\big((X, Y) \in B\big) = \sum_{(x, y) \in B \cap S} p_{X,Y}(x, y) . $$

在抛硬币的例子中，第三次抛掷为反面时$X = Y$，为正面时$Y = X + 1$。于是对$x = 0, 1, 2$有$p_{X,Y}(x, x) = p_{X,Y}(x, x + 1) = \frac12 \, \mathbb{P}(X = x)$，其值为$\frac18$、$\frac28$、$\frac18$。@fig:jd-joint-pmf-table给出了表格。

::: figure fig:jd-joint-pmf-table {fig=p1-joint-pmf-table width=0.8}
$X$（前三次抛掷中前两次的正面数）与$Y$（三次中的正面总数）的联合 pmf，单位为$\frac18$。每行之和是$X$的概率（右边缘），每列之和是$Y$的概率（下边缘）。空单元格的概率为 0。
:::

## 边缘分布

::: definition def:marginal (边缘分布)
设$(X, Y)$为随机向量。$X$的分布和$Y$的分布称为$(X, Y)$的**边缘分布**，简称边缘分布。同样，$(X_1, \ldots, X_n)$的边缘分布就是坐标$X_i$的分布。
:::

::: lean def:marginal
:::

::: proposition prop:jd-marginal-pmf (边缘 pmf)
设$(X, Y)$是离散随机向量，取值在$S_1 \times S_2$中。则
$$ p_X(x) = \sum_{y \in S_2} p_{X,Y}(x, y) , \qquad p_Y(y) = \sum_{x \in S_1} p_{X,Y}(x, y) . $$
:::

::: proof
事件$\{X = x\}$是可数多个事件$\{X = x, Y = y\}$、$y \in S_2$的不相交并，因为$Y$在$S_2$中取一个值。可数可加性给出第一个公式。第二个公式是将角色互换后得到的。
:::

::: lean prop:jd-marginal-pmf
:::

在抛硬币的例子中，$p_X = (\frac14, \frac12, \frac14)$在$\{0, 1, 2\}$上，$p_Y = (\frac18, \frac38, \frac38, \frac18)$在$\{0, 1, 2, 3\}$上。这正是第 5 章中的分布$\operatorname{Bin}(2, \frac12)$和$\operatorname{Bin}(3, \frac12)$。

## 联合密度函数

对平面某一区域内的连续取点，例如@sec:jd-random-vectors中的飞镖，表格行不通：每个单独点的概率都是 0。与一元情形一样，我们使用密度，不过现在它是二元函数；我们通过计算其图像下方的体积来求概率。

这里需要用到二重积分。你不需要在这里学它的理论。你只需把区域上的积分写成先算一个单积分、再算另一个单积分；证明见 N2 第 10 章。平面上的函数$f$若只在有限多条直线和连续函数图像以外连续，就称为分段连续的。对这样的$f \ge 0$和由这类曲线围成的区域$B$，二重积分$\iint_B f(x, y) \, dx \, dy$就是$f$的图像在$B$上的体积。计算时，先固定$x$，对$y$积分，再把结果对$x$积分。交换积分次序得到相同的值。这对无界的$B$也成立，此时允许积分值为$\infty$。我们只在$f \ge 0$的情形，或积分绝对收敛时使用它。

::: definition def:joint-density (联合密度函数)
随机向量$(X, Y)$的**联合密度**是一个分段连续函数$f : \mathbb{R}^2 \to [0, \infty)$，满足
$$ \mathbb{P}(a < X \le b, \ c < Y \le d) = \int_a^b \!\! \int_c^d f(x, y) \, dy \, dx $$
对所有$a < b$和$c < d$成立。我们用$f_{X,Y}$表示$(X, Y)$的联合密度。$(X_1, \ldots, X_n)$的联合密度定义相同，只是要把方框换成$\mathbb{R}^n$中的。
:::

::: lean def:joint-density
:::

由矩形可得到其他区域。设$B$是由有限多条直线和连续函数图像围成的区域。则
$$ \mathbb{P}\big((X, Y) \in B\big) = \iint_B f_{X,Y}(x, y) \, dx \, dy . $$
两边在矩形上都一致，N6 证明它们在所有博雷尔集上都一致。特别地，$F_{X,Y}(x, y) = \int_{-\infty}^x \int_{-\infty}^y f$，即$f$下方总体积为 1；在$f$连续的点处，$\partial^2 F_{X,Y} / \partial x \, \partial y = f$。@fig:jd-joint-density-surface把联合密度画成一张曲面。

::: figure fig:jd-joint-density-surface {fig=p1-joint-density-surface width=0.85}
飞镖两个坐标的联合密度$f(x, y) = \frac{1}{2\pi} e^{-(x^2 + y^2)/2}$，定义在正方形$[-3, 3]^2$上。深色正方形$(0, 1]^2$上方的体积就是飞镖落在该处的概率，即$\big(\int_0^1 \varphi\big)^2 \approx 0.3413^2 \approx 0.117$；其中$\varphi$是第 6 章的标准正态密度。
:::

::: proposition prop:jd-marginal-density (边缘密度)
设$(X, Y)$的联合密度为$f$。则$X$和$Y$都有密度，且
$$ f_X(x) = \int_{-\infty}^{\infty} f(x, y) \, dy , \qquad f_Y(y) = \int_{-\infty}^{\infty} f(x, y) \, dx $$
分别是$X$和$Y$的密度，只要这些积分函数是分段连续的。
:::

::: proof
事件$\{X \le x\}$就是半平面$B = (-\infty, x] \times \mathbb{R}$所对应的$\{(X, Y) \in B\}$。把$B$上的体积写成累次积分，其中$y$的积分在里层：
$$ F_X(x) = \iint_B f = \int_{-\infty}^{x} \Big( \int_{-\infty}^{\infty} f(u, y) \, dy \Big) du = \int_{-\infty}^{x} f_X(u) \, du . $$
这正是密度的定义（@def:density）。$Y$的证明相同，只需把里层的积分改为对$x$积分。
:::

::: lean prop:jd-marginal-density
:::

::: example ex:jd-x-plus-y (正方形上的密度)
设$(X, Y)$在单位正方形$[0, 1]^2$上的联合密度为$f(x, y) = x + y$，其他处为 0。总体积为$\int_0^1 \int_0^1 (x + y) \, dy \, dx = \int_0^1 (x + \frac12) \, dx = 1$，所以$f$是密度。内层积分给出边缘密度：在$[0, 1]$上$f_X(x) = x + \frac12$，由对称性得$f_Y(y) = y + \frac12$。事件$X + Y \le 1$的概率就是直线$x + y = 1$下方三角形的体积：
$$ \mathbb{P}(X + Y \le 1) = \int_0^1 \int_0^{1-x} (x + y) \, dy \, dx = \int_0^1 \Big( x(1 - x) + \frac{(1 - x)^2}{2} \Big) dx = \int_0^1 \frac{1 - x^2}{2} \, dx = \frac13 . $$
:::

::: example ex:jd-min-max-density (例题：较小值和较大值)
在@ex:jd-min-max-cdf中，我们求得$F_{X,Y}(x, y) = 2xy - x^2$对所有$0 \le x \le y \le 1$成立，其中$X$和$Y$是正方形内均匀点的较小和较大坐标。在那里$\partial^2 F / \partial x \, \partial y = 2$。当$x > y$时，函数$F = y^2$与$x$无关，因此混合导数为 0。这提示联合密度为
$$ f_{X,Y}(x, y) = 2 \quad \text{for } 0 \le x \le y \le 1 , \qquad 0 \text{ otherwise} . $$
我们在一个象限上检验定义：对$0 \le x \le y \le 1$，$\int_0^x \int_u^y 2 \, dv \, du = \int_0^x 2(y - u) \, du = 2xy - x^2$，符合要求；由@thm:jd-joint-cdf-properties的矩形公式可得到矩形上的值。边缘密度为
$$ f_X(x) = \int_x^1 2 \, dy = 2(1 - x) , \qquad f_Y(y) = \int_0^y 2 \, dx = 2y , \qquad 0 \le x, y \le 1 . $$
较小的值趋于接近 0，较大的值趋于接近 1。@fig:jd-marginal-projection展示了三角形以及两个边际分布。
:::

::: figure fig:jd-marginal-projection {fig=p1-marginal-projection width=0.8}
两个独立的均匀分布数值中，较小的值$X$，较大的值$Y$。联合密度在阴影三角形区域内为2，这些小点代表300组模拟数据对。三角形下方是边缘密度$f_X(x) = 2(1 - x)$，左侧旋转90度后是边缘密度$f_Y(y) = 2y$。
:::

反例：设$X$在$[0, 1]$上均匀分布，且$Y = X$。单独看，$X$和$Y$各自都有密度，但这一对随机变量没有联合密度。全部概率都落在对角线$\{y = x\}$上，因此在$\mathbb{P}((X, Y) \in D) = 1$中，$D$表示对角线。若存在联合密度$f$，则正方形内一条细条带$D_\varepsilon = \{|y - x| \le \varepsilon\}$的概率应为$\iint_{D_\varepsilon} f$，且当$\varepsilon \to 0$时，该概率趋于0。但这条条带包含$D$，所以它的概率为1。

## 两个变量的函数的期望

对于一个变量，无意识统计学家定律（@thm:lotus）根据$X$的分布来计算$\mathbb{E}[g(X)]$。对于一对变量，同样如此。

::: theorem thm:jd-lotus (两个变量的函数的期望)
设$(X, Y)$为一个随机向量，$g : \mathbb{R}^2 \to \mathbb{R}$为一个函数，使得$g(X, Y)$是一个随机变量。

1. 如果$(X, Y)$是离散的，取值于$S$，则$g(X, Y)$可积当且仅当$\sum_{(x, y) \in S} |g(x, y)| \, p_{X,Y}(x, y) < \infty$，此时$\mathbb{E}[g(X, Y)] = \sum_{(x, y) \in S} g(x, y) \, p_{X,Y}(x, y)$。
2. 若$(X, Y)$具有联合密度$f$，且$g$分段连续，则$g(X, Y)$可积当且仅当$\iint |g| f < \infty$，此时
$$ \mathbb{E}[g(X, Y)] = \iint_{\mathbb{R}^2} g(x, y) \, f(x, y) \, dx \, dy . $$
:::

::: proof
第1部分逐字给出@thm:lotus第1部分的证明：按$g$的取值把$S$的点$(x, y)$分组。第2部分在N6中证明。若$g$在区域$B_k$上只取有限多个值$v_k$，则可由$\mathbb{P}(g(X, Y) = v_k) = \iint_{B_k} f$推出。
:::

::: lean thm:jd-lotus
:::

例如，对于@ex:jd-x-plus-y的密度$x + y$，有$\mathbb{E}[XY] = \int_0^1 \int_0^1 xy(x + y) \, dy \, dx = 2 \int_0^1 \int_0^1 x^2 y \, dy \, dx = \frac13$。

::: pitfall pit:jd-no-joint-density (两个随机变量各有密度，未必有联合密度)
如果$X$和$Y$各自都有密度，那么这一对随机变量$(X, Y)$未必有联合密度，反例$Y = X$就说明了这一点。此外，联合密度在整个平面上的积分必须等于1，而不是只在一条线上的积分等于1。积分之前，先检查所用的公式是否确实是这一对随机变量的联合密度，并找出它不为0的区域。
:::

::: check chk:jd-joint-densities
1. 在硬币例子中，从表格中找出$\mathbb{P}(X = Y)$和$\mathbb{P}(Y - X = 1)$。
2. 在$f(x, y) = c\,xy$上定义为$[0, 1] \times [0, 2]$，在其余区域为0。求$c$以及边缘密度函数。
3. 对于较小值和较大值的@ex:jd-min-max-density，求$\mathbb{P}(Y > 2X)$。
4. 用@thm:jd-lotus求两个公平骰子的$\mathbb{E}[\max(X, Y)]$。
:::
