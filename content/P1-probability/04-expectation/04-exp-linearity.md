---
title: 线性与函数的期望值
---

在一场聚会上，$n$位客人将帽子放在门口。结束时，帽子以随机顺序归还：在全部$n!$种排列中，每种排列的可能性都相等。平均而言，有多少位客人能拿回自己的帽子？这个数量的分布并不简单：无人拿回自己帽子的概率涉及D1中的错排。但平均值为1，对每个$n$都成立，且证明只需两行。该证明用了本章最有用的规则：和的期望等于期望的和。

## 线性与单调性

::: theorem thm:linearity-expectation (线性与单调性)
设$X$和$Y$是同一个概率空间上的可积随机变量，且$a, b \in \mathbb{R}$。则$aX + bY$是可积的，且
$$ \mathbb{E}[aX + bY] = a \, \mathbb{E}[X] + b \, \mathbb{E}[Y] . $$
若在每个结果上$X \le Y$，则$\mathbb{E}[X] \le \mathbb{E}[Y]$。
:::

::: proof
证明分为三个步骤。第一个步骤在这里已完成。第二个步骤使用了@thm:exp-general-agrees的第一部分，该部分在N6中已证明。

第一步：有限个取值。设$X$取值为$s \in S$，$Y$取值为$t \in T$，且$S$与$T$为有限值。事件$A_{st} = \{X = s, Y = t\}$互不相交，且其并集为$\Omega$。因此$\mathbb{P}(X = s) = \sum_{t} \mathbb{P}(A_{st})$与$\mathbb{E}[X] = \sum_{s, t} s \, \mathbb{P}(A_{st})$，同样地，$\mathbb{E}[Y] = \sum_{s, t} t \, \mathbb{P}(A_{st})$成立。变量$Z = aX + bY$在事件$A_{st}$的并集上取值为$z$，且$as + bt = z$成立。
$$ \mathbb{E}[Z] = \sum_{z} z \sum_{as + bt = z} \mathbb{P}(A_{st}) = \sum_{s, t} (as + bt) \, \mathbb{P}(A_{st}) = a \, \mathbb{E}[X] + b \, \mathbb{E}[Y] . $$

步骤2：$X, Y \ge 0$且$a, b \ge 0$。令$X_n = \psi_n(X)$，$Y_n = \psi_n(Y)$。变量$a X_n + b Y_n$只有有限个取值，它们都至少为0，并且递增趋于$aX + bY$。由@thm:exp-general-agrees的第1部分以及步骤1，
$$ \mathbb{E}[aX + bY] = \lim_n \mathbb{E}[a X_n + b Y_n] = \lim_n \big(a \, \mathbb{E}[X_n] + b \, \mathbb{E}[Y_n]\big) = a \, \mathbb{E}[X] + b \, \mathbb{E}[Y] , $$
当某些值为$\infty$时也成立。特别地，由$0 \le X \le Y$得$\mathbb{E}[Y] = \mathbb{E}[X] + \mathbb{E}[Y - X] \ge \mathbb{E}[X]$。

步骤3：一般情形。由$|aX + bY| \le |a| \, |X| + |b| \, |Y|$和步骤2得$\mathbb{E}[|aX + bY|] \le |a| \, \mathbb{E}[|X|] + |b| \, \mathbb{E}[|Y|] < \infty$，所以$aX + bY$可积。当$a = -1$时：$(-X)^+ = X^-$且$(-X)^- = X^+$，所以$\mathbb{E}[-X] = -\mathbb{E}[X]$。当$a > 0$时：$(aX)^\pm = a X^\pm$，所以由步骤2得$\mathbb{E}[aX] = a \, \mathbb{E}[X]$。对于和，记$Z = X + Y$。则$Z^+ - Z^- = X^+ - X^- + Y^+ - Y^-$，所以
$$ Z^+ + X^- + Y^- = Z^- + X^+ + Y^+ . $$
两边都是非负可积随机变量的和。步骤2给出$\mathbb{E}[Z^+] + \mathbb{E}[X^-] + \mathbb{E}[Y^-] = \mathbb{E}[Z^-] + \mathbb{E}[X^+] + \mathbb{E}[Y^+]$，且所有这些数都是有限的。整理得$\mathbb{E}[Z] = \mathbb{E}[X] + \mathbb{E}[Y]$。最后，若$X \le Y$，则$Y - X \ge 0$，所以$\mathbb{E}[Y] - \mathbb{E}[X] = \mathbb{E}[Y - X] \ge 0$。
:::

::: lean thm:linearity-expectation
:::

由归纳法可知，$\mathbb{E}[X_1 + \cdots + X_n] = \mathbb{E}[X_1] + \cdots + \mathbb{E}[X_n]$对可积的$X_1, \ldots, X_n$成立。此外，对常数$c$有$\mathbb{E}[X + c] = \mathbb{E}[X] + c$，且$|\mathbb{E}[X]| \le \mathbb{E}[|X|]$来自$-|X| \le X \le |X|$。无需独立性：变量可以以任何方式相互依赖。

::: example ex:exp-hats (一个实例：帽子问题)
设$I_k$为事件“客人$k$拿到自己的帽子”的指示变量。每顶帽子等可能地分给每位客人，因此$\mathbb{E}[I_k] = \mathbb{P}(I_k = 1) = \frac1n$。拿回自己帽子的客人数为$N = I_1 + \cdots + I_n$。由线性性质，
$$ \mathbb{E}[N] = \sum_{k=1}^{n} \mathbb{E}[I_k] = n \cdot \frac1n = 1 . $$
这些事件不独立：若$n - 1$位客人拿回自己的帽子，最后一位客人也必定拿回自己的帽子。线性性质不要求独立性。
:::

同样地，一枚正面概率为$p$的硬币抛$n$次，正面次数是$n$个指示变量之和，每个的期望为$p$。因此它的期望为$np$。第五章借助二项分布概率推导这一结果，但过程更繁琐。

## X 的函数的期望值

设$X$为一个均匀的骰子。$\mathbb{E}[X^2]$是多少？变量$Y = X^2$取值为1、4、9、16、25、36，每个值的概率为$\frac16$，因此$\mathbb{E}[Y] = \frac{91}{6}$。我们不需要知道$Y$的分布：可以用$X$的概率$p_X(x)$来对$x^2$的值加权。当$g$不是一一对应时，多个$X$的值得到同一个$g(X)$值，它们的概率相加，如@fig:exp-lotus所示。统计学家在有人证明这条规则之前就长期使用它，因此它被称为“无意识统计学家定律”。

::: figure fig:exp-lotus {fig=p1-lotus width=1}
无意识统计学家定律用于$X$在$\{-2, -1, 0, 1, 2\}$上均匀分布、且$g(x) = x^2$的情形。(a)$X$的概率质量函数，箭头指向$g$的取值。(b)$Y = X^2$的概率质量函数：1和4处的柱各合并了两根柱。两种方法都得到$\mathbb{E}[X^2] = 2$。
:::

::: theorem thm:lotus (无意识统计学家定律)
设$X$为一个随机变量，$g : \mathbb{R} \to \mathbb{R}$为一个函数，使得$g(X)$为一个随机变量。

1. 若$X$是离散的，取值为$x \in S$，则$g(X)$可积当且仅当$\sum_{x \in S} |g(x)| \, p_X(x) < \infty$，此时
$$ \mathbb{E}[g(X)] = \sum_{x \in S} g(x) \, p_X(x) . $$
2. 若$X$有密度$f_X$，且$g$分段连续，则$g(X)$可积当且仅当$\int_{-\infty}^{\infty} |g(x)| f_X(x) \, dx < \infty$，此时
$$ \mathbb{E}[g(X)] = \int_{-\infty}^{\infty} g(x) \, f_X(x) \, dx . $$
:::

::: proof
第1部分。变量$Y = g(X)$是离散的，取值为$y \in g(S)$。事件$\{Y = y\}$是事件$\{X = x\}$（满足$g(x) = y$）的不交并，所以$p_Y(y) = \sum_{x : g(x) = y} p_X(x)$。非负项之和可以任意分组，因此
$$ \sum_{y} |y| \, p_Y(y) = \sum_{y} \sum_{x : g(x) = y} |g(x)| \, p_X(x) = \sum_{x \in S} |g(x)| \, p_X(x) . $$
这证明了该条件。当这些和为有限和时，将$g(x) > 0$的项和$g(x) < 0$的项按同样方式分别分组，再相减。

第2部分。一般证明见N6。我们证明如下情形：$g$在包含$X$取值的一个开区间$J$上可导，且$g' > 0$和$g'$都连续。那么$g$严格递增，由@thm:density-transform知变量$Y = g(X)$在$g(J)$上的密度为$f_Y(y) = f_X(h(y)) \, h'(y)$，其中$h$是$g$的反函数。作代换$y = g(x)$、$x = h(y)$，得
$$ \int_{g(J)} |y| \, f_Y(y) \, dy = \int_{g(J)} |y| \, f_X(h(y)) \, h'(y) \, dy = \int_J |g(x)| \, f_X(x) \, dx , $$
去掉绝对值时同理。
:::

::: lean thm:lotus
:::

::: example ex:exp-lotus-examples (函数的期望值)
1. 若$X$在$[0, 1]$上均匀分布，则$\mathbb{E}[X^2] = \int_0^1 x^2 \, dx = \frac13$，而$\mathbb{E}[X^2]$不等于$\mathbb{E}[X]^2 = \frac14$。
2. 若$X$服从速率为$\lambda$的指数分布，且$t < \lambda$，则$\mathbb{E}[e^{tX}] = \int_0^\infty e^{tx} \lambda e^{-\lambda x} \, dx = \frac{\lambda}{\lambda - t}$。当$t \ge \lambda$时，积分发散，且$e^{tX}$不可积。
3. 抛公平硬币，首次出现正面的次数为$N$，则$\mathbb{E}[2^{-N}] = \sum_n 2^{-n} 2^{-n} = \frac13$。
:::

一个反例：期望不具备乘法性。设$X$为$1$或$-1$，每个的概率为$\frac12$，且设$Y = X$。则$\mathbb{E}[X] \, \mathbb{E}[Y] = 0$，但$XY = X^2 = 1$，所以$\mathbb{E}[XY] = 1$。第七章说明，对于独立变量，$\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$成立。

::: pitfall pit:exp-g-of-mean (g(X)的均值不是g作用在均值上。)
一般地，$\mathbb{E}[g(X)] \ne g(\mathbb{E}[X])$不成立。均匀分布给出$\mathbb{E}[X^2] = \frac13$和$\mathbb{E}[X]^2 = \frac14$。一辆车以30 km/h行驶一半路程、以90 km/h行驶另一半路程，其平均速度并不是60 km/h。所用时间是$1/v$的均值，而不是对$v$的均值再取$1/$。当$g(x) = ax + b$时，由线性性质等号成立。对于凸函数$g$，@sec:exp-jensen说明哪一边更大。
:::

::: check chk:exp-linearity
1. 用两种方法求两枚均匀骰子点数之和的均值：从36种结果出发，以及利用线性性。
2. 掷十枚均匀的骰子。求六点的期望个数。
3. 设$X$在$\{1, 2, 3\}$上服从均匀分布。求$\mathbb{E}[1/X]$，并它与$1/\mathbb{E}[X]$作比较。
:::
