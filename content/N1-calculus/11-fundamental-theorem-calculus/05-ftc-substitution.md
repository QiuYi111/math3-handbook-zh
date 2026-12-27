---
title: 换元法
---

链式法则给出第二条计算法则。在中学里，它就是“令$u = g(x)$，$du = g'(x) \, dx$”的法则。下面是它背后的定理。

::: theorem thm:substitution (换元法)
设$g$在$[a, b]$上可导，且其导数$g'$连续。设$f$在包含$g([a, b])$的区间$J$上连续。则
$$ \int_a^b f\big( g(x) \big) \, g'(x) \, dx = \int_{g(a)}^{g(b)} f(u) \, du . $$ {#eq:ftc-substitution}
:::

::: proof
函数$g$在$[a, b]$上连续，所以由极值定理（@thm:extreme-value）和介值定理（@thm:intermediate-value），其像集$g([a, b])$是闭区间$[p, q]$，包含在$J$内。若$p = q$，则$g$为常数，$g' = 0$，且@eq:ftc-substitution两边都为0。令$p < q$。

我们把$f$和$g$延拓到$\mathbb{R}$，使@thm:chain-rule中的链式法则（它在开区间上陈述）适用。令$\tilde f(u) = f(p)$（当$u < p$时），$\tilde f(u) = f(u)$（当$p \le u \le q$时），$\tilde f(u) = f(q)$（当$u > q$时）。该函数在$\mathbb{R}$上连续。令$\tilde g(x) = g(a) + g'(a)(x - a)$（当$x < a$时），$\tilde g(x) = g(x)$在$[a, b]$上，$\tilde g(x) = g(b) + g'(b)(x - b)$（当$x > b$时）。在$a$和$b$处的单侧导数两边一致，所以$\tilde g$在$\mathbb{R}$上可导。

设 $F(u) = \int_{p}^{u} \tilde f$ 对 $u \in \mathbb{R}$，遵循方向约定 @eq:ri-additivity-any-order。在每个区间 $[-r, r]$ 上应用 @cor:ftc-continuous，得 $F$ 在 $\mathbb{R}$ 上可导，且导数为 $F' = \tilde f$。链式法则表明，对每个 $x$ 属于 $[a, b]$，
$$ (F \circ \tilde g)'(x) = \tilde f\big( \tilde g(x) \big) \, \tilde g'(x) = f\big( g(x) \big) \, g'(x) , $$
在$a$和$b$处有单侧导数。右端在$[a, b]$上连续，所以可积。第二种形式（@thm:ftc-second）给出
$$ \int_a^b f\big( g(x) \big) \, g'(x) \, dx = F\big( g(b) \big) - F\big( g(a) \big) = \int_{g(a)}^{g(b)} f(u) \, du , $$
其中最后一步是写成@eq:ri-additivity-any-order形式的可加性。
:::

::: lean thm:substitution
:::

该定理不要求$g$递增，甚至不要求它是单射。如果$g$先升后降，那么右边积分在$g$覆盖两次的部分上按相反方向取了两次，这两部分相互抵消。也允许$g(b) < g(a)$，并按方向约定处理。

## 图

@fig:ftc-substitution-stretch显示了递增的$g$所对应的法则。映射$u = g(x)$把区间$[a, b]$拉伸成$[g(a), g(b)]$。在$x$附近，宽度为$\Delta x$的一小段变成$g(x)$附近宽度约为$g'(x) \Delta x$的一小段。所以，在像的那一小段上、高为$f(g(x))$的矩形，面积约等于原区间那一小段上、高为$f(g(x)) g'(x)$的矩形。因子$g'(x)$补偿了这一拉伸。

::: figure fig:ftc-substitution-stretch {fig=n1-substitution-stretch width=1}
代换$u = g(x) = x^2/2$作用在$[0, 2]$上，其中$f(u) = 1 + 0.6u - 0.2u^2$。(a)$f(g(x)) \, g'(x)$在$[0, 2]$上的图像下方的区域。(b)$f$在$[g(0), g(2)] = [0, 2]$上的图像下方的区域。标记$x_k = k/4$在(a)中等距，其像$u_k = x_k^2/2$在(b)中靠近0处密集，靠近2处稀疏。两个区域的面积都是$8/3$。
:::

## 从左到右使用该法则

第一种用法：认出@eq:ftc-substitution的左边，即$g(x)$的函数乘以导数$g'(x)$。

::: example ex:ftc-substitution-forward (识别 $g$ 及其导数)
1. 在$\int_0^1 x (1 + x^2)^3 \, dx$中，取$g(x) = 1 + x^2$，其中$g'(x) = 2x$，并取$f(u) = u^3/2$。然后
$$ \int_0^1 x (1 + x^2)^3 \, dx = \int_1^2 \frac{u^3}{2} \, du = \Big[ \frac{u^4}{8} \Big]_1^2 = \frac{16 - 1}{8} = \frac{15}{8} . $$
2. 在$\int_0^2 x \sqrt{1 + x^2} \, dx$中，相同的$g$和$f(u) = \sqrt{u}/2$给出
$$ \int_1^5 \frac{\sqrt{u}}{2} \, du = \Big[ \frac{u^{3/2}}{3} \Big]_1^5 = \frac{5 \sqrt5 - 1}{3} \approx 3.393 . $$
:::

中学记号$du = g'(x) \, dx$帮助记忆因子$g'(x)$。别忘了换上下限：$x = a$变成$u = g(a)$。

::: corollary cor:ftc-linear-substitution (线性代换)
设$f$在包含点$c a + d$和$c b + d$及它们之间所有点的区间上连续，且设$c \ne 0$。则
$$ \int_a^b f(c x + d) \, dx = \frac1c \int_{ca + d}^{cb + d} f(u) \, du . $$
特别是$\int_a^b f(x + d) \, dx = \int_{a + d}^{b + d} f(u) \, du$（平移）和$\int_a^b f(c x) \, dx = \frac1c \int_{ca}^{cb} f(u) \, du$（伸缩）。
:::

::: proof
将@thm:substitution应用于$g(x) = c x + d$，其具有$g'(x) = c$，以及函数$f/c$。
:::

## 从右到左使用该规则

第二种用法：从$\int_\alpha^\beta f(u) \, du$出发，为你选择的函数$g$令$u = g(x)$。你需要$a$和$b$，满足$g(a) = \alpha$和$g(b) = \beta$，然后从右到左用@eq:ftc-substitution，得到$\int_a^b f(g(x)) g'(x) \, dx$。

::: example ex:ftc-substitution-backward (消去根号的换元)
计算$\int_0^3 \frac{u}{\sqrt{1 + u}} \, du$时，在$[1, 2]$上令$u = g(x) = x^2 - 1$。此时$g(1) = 0$、$g(2) = 3$、$g'(x) = 2x$，并且当$x \ge 1$时$\sqrt{1 + g(x)} = x$。所以
$$ \int_0^3 \frac{u}{\sqrt{1 + u}} \, du = \int_1^2 \frac{x^2 - 1}{x} \, 2x \, dx = \int_1^2 (2x^2 - 2) \, dx = \Big[ \frac{2x^3}{3} - 2x \Big]_1^2 = \frac{8}{3} . $$
:::

::: pitfall pit:ftc-substitution-domain
代换必须在整个区间$[a, b]$上可导。积分$\int_{-1}^1 \frac{dx}{1 + x^2}$为正，因为被积函数为正。令$x = 1/u$，形式上$dx = -du/u^2$，且$\frac{1}{1 + x^2} = \frac{u^2}{u^2 + 1}$。新的上下限是$u = -1$和$u = 1$，计算得到
$$ \int_{-1}^{1} \frac{u^2}{1 + u^2} \cdot \Big( -\frac{1}{u^2} \Big) \, du = -\int_{-1}^1 \frac{du}{1 + u^2} , $$
这样积分就等于自身的相反数，因而为0。错误在于：$x = 1/u$在$u = 0$处未定义，所以不存在在$[-1, 1]$上可导的$g$，能这样把该区间映到$[-1, 1]$。
:::

::: check chk:ftc-substitution
1. 用$u = 1 + x^3$计算$\int_0^1 x^2 (1 + x^3)^4 \, dx$。
2. 使用@cor:ftc-linear-substitution计算$\int_0^1 (2x + 1)^5 \, dx$。
3. 设$f$在$[-c, c]$上连续且为奇函数，即$f(-x) = -f(x)$。使用代换$u = -x$证明$\int_{-c}^{c} f = 0$。
:::
