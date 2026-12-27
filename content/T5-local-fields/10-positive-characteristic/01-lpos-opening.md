---
title: 两列对照
---

下面是两个整体域之间的词典。

| 数字 | 多项式 |
| --- | --- |
| 环$\mathbb{Z}$ | 环$A = \mathbb{F}_q[t]$ |
| 域$\mathbb{Q}$ | 域$F = \mathbb{F}_q(t)$ |
| 单位$\pm1$ | 单位$\mathbb{F}_q^\times$ |
| 正数 | 首一多项式 |
| 素数$p$ | 首一不可约多项式$P$ |
| $\lvert n \rvert$，$\mathbb{Z}/n$的元素个数|$\lvert a \rvert = q^{\deg a}$，$A/(a)$的元素个数 |
| $\mathbb{R}$ | $F_\infty = \mathbb{F}_q((1/t))$ |
| $\mathbb{Q}_p$ | $F_P \cong \mathbb{F}_{q^d}((X))$，其中$d = \deg P$ |

**什么是相同的？** 每个非零元素都是一个单位乘以若干素元的乘积。完备化是局部紧的，且一个元素的所有归一化绝对值的乘积为$1$（@prop:labs-product-formula）。在两列中都有$\lvert ab \rvert = \lvert a \rvert\lvert b \rvert$。

**什么更简单？** 没有阿基米德位。多项式有导数，且$\lvert a + b \rvert \leq \max(\lvert a \rvert, \lvert b \rvert)$使求和变得无害。我们还可以计数而没有误差项。

::: example ex:lpos-primes (计数质数)
恰有$q^n$个首一多项式$a$，满足$\lvert a \rvert = q^n$。对从$x$到$2x$的数，这样的计数有舍入误差。设$q = 3$。次数为$2$的首一多项式共有九个。其中三个是$t$、$t + 1$和$t + 2$的平方，三个是两个不同首一多项式的乘积。所以三个是不可约的：
$$ t^2 + 1 , \qquad t^2 + t + 2 , \qquad t^2 + 2t + 2 . $$
一般地，次数为$2$的首一不可约多项式有$\frac{q^2 - q}2$个。@sec:lpos-zeta对每个次数计数。对于素数，这类每个公式都有误差项或无穷多项。
:::

**什么是新的？** 域$F$的特征为$p$，且$x \mapsto x^p$是同态。三条事实随之立刻成立。

1. $\mathbb{F}_q((t))$中有一个没有$p$次根的元素，添加它得到不可分扩张。
2. 方程$y^p - y = a$代替$y^p = a$，而无穷多个右端得到不同的域。
3. 级数$\sum \frac{x^n}{n!}$没有意义，也不存在对数。我们在@sec:lcdv-units中看到，满足$u \equiv 1$的单位群远大于一个格。

::: example ex:lpos-seven-or-more (七个二次扩张，或无穷多个)
域$\mathbb{Q}_2$有七个二次扩张，对应$\mathbb{Q}_2^\times/\mathbb{Q}_2^{\times2}$中除$1$的类之外的每个类。这些扩张的差积的指数为$0, 2, 2, 3, 3, 3, 3$（@ex:ldif-seven-quadratic）。域$\mathbb{F}_2((t))$有相同的剩余域。… 的根
$$ y^2 + y = t^{-1} , \qquad y^2 + y = t^{-3} , \qquad y^2 + y = t^{-5} , \qquad \dots $$
由@ex:ldif-characteristic-p，它们给出指数为$2, 4, 6, \dots$的二次扩张。所以其中任意两个都不相等，而且没有尽头。
:::

::: check chk:lpos-opening
1. 当$q = 3$时，$A/(t^3 + t)$中有多少个元素？其中有多少个单位？
2. 找出所有$f \in \mathbb{F}_5(t)^\times$，使得它们在$t$和$\infty$之外的所有位处绝对值都为$1$。对于$\mathbb{Q}$，位$5$和$\infty$的类似情形是什么？
3. 给出一个导数$0$不为零的多项式$a \in \mathbb{F}_p[t]$。哪些$\mathbb{F}_p[t]$中的多项式导数为$0$？
:::
