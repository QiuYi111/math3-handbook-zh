---
title: 比例
---

一张照片宽3厘米，高2厘米。你把它放大，形状不变，新照片宽9厘米。它高多少厘米？@fig:fra-ratios展示了形状相同的矩形。每个矩形中，高除以宽都等于同一个数，即$\frac{2}{3}$。它们的角都在一条经过原点处角的直线上。

::: figure fig:fra-ratios {fig=s11-fra-ratios width=0.55}
宽$3$高$2$、宽$6$高$4$、宽$9$高$6$的矩形形状相同。每个矩形的高除以宽都是$\frac{2}{3} = \frac{4}{6} = \frac{6}{9}$，它的远角落在虚线上。
:::

设新照片的高为$x$，形状相同就得到方程$\frac{x}{9} = \frac{2}{3}$。表示两个分数相等的方程叫[比例]{.idx}。两边乘以9：$x = \frac{18}{3} = 6$。新照片高6厘米。

## 交叉相乘

在比例$\frac{4}{6} = \frac{10}{15}$中，将每个分子乘以另一边的分母：$4 \cdot 15 = 60$和$6 \cdot 10 = 60$。两个乘积相等。@fig:fra-cross以两条交叉箭头表示这两个乘积。

::: figure fig:fra-cross {fig=s11-fra-cross width=0.8}
(a) 在$\frac{4}{6} = \frac{10}{15}$中，沿每条箭头相乘：$4 \cdot 15 = 60$和$6 \cdot 10 = 60$。(b) 同样的规则用于字母：$\frac{a}{b} = \frac{c}{d}$得到$ad = bc$。
:::

::: definition def:fra-cross (交叉相乘) {lean="none: a name for a step; the fact behind it is the proposition below"}
在比例 $\frac{a}{b} = \frac{c}{d}$ 中，**交叉相乘**就是把这个比例换成方程 $ad = bc$。这一步叫做**交叉相乘**。
:::

这一步之所以可以这样做，是因为下面的命题。

::: proposition prop:fra-cross (交叉相乘)
设 $a$、$b$、$c$、$d$ 都是数，且 $b \ne 0$、$d \ne 0$。那么，$\frac{a}{b} = \frac{c}{d}$ 成立当且仅当 $ad = bc$ 成立。
:::

::: proof
假设 $\frac{a}{b} = \frac{c}{d}$。两边同时乘以 $bd$。左边得到 $\frac{a}{b} \cdot bd = ad$，因为 $b$ 被约去。右边得到 $\frac{c}{d} \cdot bd = bc$，因为 $d$ 被约去。所以 $ad = bc$。现在假设 $ad = bc$。数 $bd$ 不等于 0，因为 $b \ne 0$ 且 $d \ne 0$。两边同时除以 $bd$。左边得到 $\frac{ad}{bd} = \frac{a}{b}$，右边得到 $\frac{bc}{bd} = \frac{c}{d}$。所以 $\frac{a}{b} = \frac{c}{d}$。
:::

::: lean prop:fra-cross
:::

所以，交叉相乘得到的是等价方程。这与用公倍数 $bd$ 去分母的结果相同。

::: example ex:fra-syrup (一份食谱)
一杯饮料用 2 杯糖浆配 5 杯水。20 杯水需要多少杯糖浆？糖浆与水的比保持不变，所以 $\frac{x}{20} = \frac{2}{5}$。

$$
\begin{aligned} \frac{x}{20} &= \frac{2}{5} && \text{the proportion} \\ 5x &= 40 && \text{cross-multiply: } x \cdot 5 = 20 \cdot 2 \\ x &= 8 && \text{divide by } 5 \end{aligned}
$$

验证：$\frac{8}{20} = \frac{2}{5}$，因为两者都是$0.4$。所以是8杯糖浆。
:::

这个字母也可能出现在分母中。此时某些数是不允许的，因为分母不能为 0。

::: example ex:fra-letter-below (分母中的字母)
解 $\frac{3}{x + 1} = \frac{2}{x}$。分母 $x + 1$ 和 $x$ 都不能为 0，所以 $x \ne -1$ 且 $x \ne 0$。

$$
\begin{aligned} \frac{3}{x + 1} &= \frac{2}{x} && \text{the proportion} \\ 3x &= 2(x + 1) && \text{cross-multiply} \\ 3x &= 2x + 2 && \text{expand} \\ x &= 2 && \text{take away } 2x \end{aligned}
$$

数 2 是允许的。验算：$\frac{3}{2 + 1} = 1$ 且 $\frac{2}{2} = 1$。
:::

::: pitfall pit:fra-not-proportion (只有当一个分数等于一个分数时，才能交叉相乘。)
方程 $\frac{x}{2} + 1 = \frac{x}{3}$ 不是比例：左边是一个和。如果只把看得见的部分交叉相乘，就会得到 $3(x + 1) = 2x$，从而 $x = -3$。验算：$\frac{-3}{2} + 1 = -\frac{1}{2}$，但 $\frac{-3}{3} = -1$。所以答案不对。用 6 去分母：$3x + 6 = 2x$，所以 $x = -6$。验算：$-3 + 1 = -2$ 且 $\frac{-6}{3} = -2$。
:::

交叉相乘之前，先看方程的两边。每一边都必须是一个分数。如果某一边是一个和，先把它写成一个分数，或者对整个方程去分母。

::: check chk:fra-prop
1. 解 $\frac{x}{15} = \frac{4}{6}$。
2. 解 $\frac{4}{x - 2} = \frac{6}{x}$。哪些数不能是 $x$？
3. $\frac{x}{4} = \frac{3}{2} + 1$ 可以交叉相乘吗？解这个方程。
:::
