---
title: 一个函数，四种顺序
---

## 点处的阶

设$f \neq 0$是定义在$\mathbb{C}$上的有理函数，且设$a \in \mathbb{C}$。我们将所有因子$t - a$从分子和分母中提取出来：
$$ f = (t - a)^n \cdot \frac gh , \qquad g(a) \neq 0, \quad h(a) \neq 0 . $$ {#eq:labs-order-at-point}
指数$n \in \mathbb{Z}$是$f$在$a$处的*阶*，记作$\operatorname{ord}_a(f)$。在零点为正，在极点为负，在其他点均为$0$。在无穷远处，我们令$t = \frac 1u$，取$u = 0$处的阶。

::: example ex:labs-four-orders ($\frac{t^2 - 1}{t^3}$的各阶)
设 $f = \frac{t^2 - 1}{t^3} = \frac{(t - 1)(t + 1)}{t^3}$。因此 $\operatorname{ord}_1(f) = \operatorname{ord}_{-1}(f) = 1$ 和 $\operatorname{ord}_0(f) = -3$。在无穷远处 $f = (\frac{1}{u^2} - 1)u^3 = u(1 - u^2)$，所以 $\operatorname{ord}_\infty(f) = 1$。所有阶次的和为 $1 + 1 - 3 + 1 = 0$。
:::

若$f = \frac gh$，其中$g$和$h$是多项式，则代入$t = \frac 1u$得$\operatorname{ord}_\infty(f) = \deg h - \deg g$。在各有限点处的阶之和为$\deg g - \deg h$，因为$\mathbb{C}$上次数为$n$的多项式有$n$个计重零点。所以对每个$f \neq 0$、$0$。

## 一个数的相同列表

对有理数$x \neq 0$，素数起着点的作用。写成$x = p^n\frac ab$，其中$a$和$b$是不被$p$整除的整数，$n = v_p(x)$是$x$在$p$处的阶。数$\frac{50}{3}$在$2$处的阶为$1$，在$5$处的阶为$2$，在$3$处的阶为$-1$。

一个数的阶不必加起来等于$0$，因为乘以因子$5$比乘以因子$2$使数变得更大。加上权重$\log p$，它们给出通常的大小：
$$ \sum_p v_p(x) \log p = \log \lvert x \rvert_\infty . $$
取$\lvert x \rvert_p = p^{-v_p(x)}$时，这就是乘积公式$\lvert x \rvert_\infty \prod_p \lvert x \rvert_p = 1$。对函数也可以这样做。我们固定一个数$c > 1$，令$\lvert f \rvert_a = c^{-\operatorname{ord}_a(f)}$。那么对所有点（含无穷远点）取乘积，结果为$1$。

| | 数字 | 函数 |
| --- | --- | --- |
| 域 | $\mathbb{Q}$ | $\mathbb{C}(t)$ |
| 环 | $\mathbb{Z}$ | $\mathbb{C}[t]$ |
| 环中的位点 | 素数 $p$ | 点 $a$，即素理想 $t - a$ |
| 该位点处的大小 | $\lvert x \rvert_p = p^{-v_p(x)}$ | $\lvert f \rvert_a = c^{-\operatorname{ord}_a(f)}$ |
| 环外的位点 | $\lvert x \rvert_\infty$ | $\lvert f \rvert_\infty = c^{\deg g - \deg h}$ |
| 关系 | 乘积为 $1$ | 乘积为 $1$ |

这张表隐藏了一个差别。代入$t \mapsto \frac 1t$是$\mathbb{C}(t)$的自同构，它交换位点$0$和$\infty$，所以无穷远点就像其他点一样。对$\mathbb{Q}$则不可能有这样的交换，因为位点$\infty$是阿基米德位点，而素数不是。

## 四个问题

这份清单提出了四个问题。

1. 不是$\mathbb{Q}$的域，其位点是什么？见@sec:labs-definition至@sec:labs-valuation。
2. 乘积公式把所有位点联系在一起。有限的几个位点之间是否也有关系？@sec:labs-approximation表明没有。
3. $k(t)$有哪些位点？例如在$\mathbb{F}_2$上，$t^2 + t + 1$没有零点时呢？见@sec:labs-rational-functions；若$k$本身有某个位点，见@sec:labs-gauss-norm。
4. 为什么“阿基米德”只用于通常的绝对值？见@sec:labs-archimedean。

::: check chk:labs-opening
1. 求$\frac{t}{t^2 + 1}$在$\mathbb{C}$上的所有阶，并验证其和。
2. 在$\mathbb{R}$上，函数$\frac{1}{t^2 + 1}$在实点处没有极点。它在实点及无穷远点处的阶数之和是多少？缺的是哪个位，它的权重是多少？
3. 找出一个有理数，使$v_2(x) = 3$，$v_3(x) = -1$，且对所有其他质数都有$v_p(x) = 0$。这样的数有多少个？
:::
