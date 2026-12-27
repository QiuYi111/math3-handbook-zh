---
title: 优化问题
---

本书的问题都有一个要最小化的函数和一组约束条件。最大化$f$等同于最小化$-f$，所以只需研究极小值问题。本节明确相关术语，并给出不分具体条件就成立的两个事实：何时存在极小值点，以及何时局部极小值点是全局极小值点。

## 标准形式

::: definition def:kkt-problem (优化问题)
设$f, g_1, \dots, g_m, h_1, \dots, h_p$是从$\mathbb{R}^n$到$\mathbb{R}$的函数。问题
$$ \text{minimize } f(x) \quad \text{subject to} \quad g_i(x) \le 0 \ (i = 1, \dots, m) , \quad h_j(x) = 0 \ (j = 1, \dots, p) $$ {#eq:kkt-problem}
**目标函数**为$f$，不等式约束为$g_i(x) \le 0$，等式约束为$h_j(x) = 0$。**可行集**$S$是满足所有约束的点的集合，其中的点是**可行点**。**最优值**为
$$ p^* = \inf \{ f(x) : x \in S \} , $$
当$S$为空集时取$p^* = +\infty$，当$f$在$S$上无下界时取$p^* = -\infty$。点$x^* \in S$是*全局极小点*，如果$f(x^*) \le f(x)$对所有$x \in S$成立；它是*局部极小点*，如果存在$r > 0$，使得对所有满足$\lVert x - x^* \rVert < r$的$x \in S$都有$f(x^*) \le f(x)$。如果不等号对$x \ne x^*$是严格的，则称其为*严格*的。
:::

::: lean def:kkt-problem
:::

约束$u(x) \ge v(x)$可写成$v(x) - u(x) \le 0$，框约束$l \le x \le u$包含$2n$个约束。在开篇问题$n = 2$中，$m = 2$和$p = 0$，其中$g_1(x, y) = x^2 + y^2 - 5$和$g_2(x, y) = y - 1$。极小点是$(2, 1)$，且$p^* = -4$。极小点常称为解。值$p^*$总是存在，但极小点不一定存在。对于$f(x) = e^x$在$\mathbb{R}$上，$p^* = 0$，但任何点都不能取得它。

::: proposition prop:kkt-existence (极小值的存在性)
设$f$、$g_i$和$h_j$连续，可行集$S$非空。则$S$是闭集，且在以下两种情况下，$f$在$S$上存在全局极小值。

1. $S$有界。
2. $f$是强制的：$\lVert x \rVert \to \infty$时，$f(x) \to \infty$。
:::

::: proof
集合$\{ g_i \le 0 \}$和$\{ h_j = 0 \}$分别是闭集在连续函数下的原像，因此是闭集，所以它们的交集$S$是闭集。在情况1中，$S$是紧集，@thm:extreme-value-rn保证极小点存在。在情况2中，取$x_0 \in S$。存在$R$，使得$f(x) > f(x_0)$对$\lVert x \rVert > R$成立。集合$K = \{ x \in S : \lVert x \rVert \le R \}$是紧集且包含$x_0$，所以$f$在$K$上有极小点$x^*$。对于$x \in S \setminus K$，有$f(x) > f(x_0) \ge f(x^*)$。所以$x^*$在整个$S$上最小化$f$。
:::

::: lean prop:kkt-existence
:::

情况2是N2的@prop:ext-coercive-min带约束的情形。在开篇问题中$S$有界，所以情况1适用。

## 凸问题

::: definition def:kkt-convex-problem (凸优化问题)
当$f$和$g_1, \dots, g_m$是凸函数、且$h_1, \dots, h_p$是仿射函数时，问题@eq:kkt-problem是一个**凸优化问题**，或**凸规划**。
:::

::: lean def:kkt-convex-problem
:::

凸规划的可行集是凸集。每个集合$\{ g_i \le 0 \}$是某个凸函数的下水平集，每个集合$\{ h_j = 0 \}$是超平面、$\mathbb{R}^n$的全集或空集，而凸集的交集是凸集。等式约束必须是仿射的：$\{ x^2 + y^2 - 1 = 0 \}$是一个圆，它不是凸集，尽管$x^2 + y^2 - 1$是凸函数。开篇问题是凸的，因为$f$是线性的，且两个$g_i$都是凸函数。

::: proposition prop:kkt-local-global (凸问题的局部极小值点也是全局极小值点。)
对于一个凸优化问题，每个局部极小值点都是全局极小值点，且极小值点的集合是凸集。如果$f$是严格凸的，则至多有一个极小值点。
:::

::: proof
设$x^*$是局部极小点，半径为$r$，并假设对某个$y \in S$有$f(y) < f(x^*)$。当$t > 0$很小时，点$x_t = (1 - t) x^* + t y$在$S$内，因为$S$是凸集，且$\lVert x_t - x^* \rVert < r$。由凸性得$f(x_t) \le (1 - t) f(x^*) + t f(y) < f(x^*)$，产生矛盾。极小点组成集合$\{ x \in S : f(x) \le p^* \}$，它是$S$与$f$的下水平集的交集，所以是凸集。若$x \ne y$是两个极小点，且$f$严格凸，则$f(\frac12 (x + y)) < p^*$在可行点处成立，这是不可能的。
:::

::: lean prop:kkt-local-global
:::

这是第二章的@prop:cvxf-minimizers，其中$f + \iota_S$代替了$f$。没有凸性时该结论不成立：$f(x) = x^4 - 2x^2 + \frac{x}{2}$在$\mathbb{R}$上有两个局部极小值，分别靠近$x = -1.06$和$x = 0.93$，而只有第一个是全局极小值。

## 投资组合问题

一位投资者将预算分配在$n$项资产上。权重$w_i$是资产$i$所用的预算比例，因此$w_1 + \dots + w_n = 1$。资产$i$的收益率是一个随机数，均值为$\mu_i$，各资产收益率的协方差矩阵为$\Sigma$，其估计方法见 A1 第14章。投资组合$w$的平均收益率为$\mu^{\mathsf T} w$，方差为$w^{\mathsf T} \Sigma w$。哈里·马科维茨提出，选择$w$，使方差（即风险）在给定平均收益率$r$下尽可能小[@markowitz1952]。
$$ \text{minimize } w^{\mathsf T} \Sigma w \quad \text{subject to} \quad \mu^{\mathsf T} w = r , \quad w_1 + \dots + w_n = 1 , \quad w \ge 0 . $$ {#eq:kkt-markowitz}
约束$w \ge 0$禁止卖空，有些版本省略了这一约束。协方差矩阵是半正定的，因此目标函数是凸的，@eq:kkt-markowitz是凸规划。可行域是多面体，所以可行域非空时，由@prop:kkt-existence可知最优解存在。@sec:kkt-worked求解了三个资产的情形。

::: check chk:kkt-problems
将问题“在 $x + y \le 4$、$x \ge 0$ 和 $y \ge 0$ 的约束下最大化 $xy$”写成 @eq:kkt-problem 的形式。是否存在极小值解？该问题是否为凸规划问题？在转换为最小化问题后，“在 $x + y \le 4$ 约束下最大化 $\log x + \log y$”是否为凸规划问题？
:::
