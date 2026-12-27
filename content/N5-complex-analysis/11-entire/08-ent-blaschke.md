---
title: Blaschke 乘积
---

在单位圆盘 $\mathbb{D}$ 上，圆盘自同构 $\varphi_a(z) = \frac{z - a}{1 - \bar a z}$ 起了因子 $z - a$ 的作用。它有一个零点，位于 $a$，且在圆周上模为 $1$。这样的因子的乘积给出在圆盘上的函数，具有给定的零点以及在圆周上的模 $1$。

## 有限乘积

::: definition def:ent-blaschke (Blaschke 乘积)
次数为$n \ge 1$的**有限 Blaschke 乘积**是如下函数
$$ B(z) = e^{i\theta} \prod_{k=1}^{n} \frac{z - a_k}{1 - \bar a_k z} , \qquad a_1, \dots, a_n \in \mathbb{D}, \quad \theta \in \mathbb{R} . $$ {#eq:ent-blaschke}
对序列$a_1, a_2, \dots$（其中$\mathbb{D} \setminus \{0\}$且$m \ge 0$），无穷 **Blaschke 乘积**是
$$ B(z) = z^m \prod_{n=1}^{\infty} \frac{|a_n|}{a_n} \, \frac{a_n - z}{1 - \bar a_n z} , $$ {#eq:ent-blaschke-infinite}
在乘积收敛时。
:::

::: lean def:ent-blaschke
:::

有限 Blaschke 乘积在圆盘$D(0, R)$（其中$R > 1$）上全纯，其零点为$a_k$，并且在圆周上由@prop:conf-phi得$|B| = 1$。由最大模原理，在$\mathbb{D}$上$|B| < 1$。当$n = 1$时，有限 Blaschke 乘积是圆盘的自同构（@thm:conf-disc-automorphisms）。@fig:ent-blaschke展示了次数为$3$的一个例子。

::: figure fig:ent-blaschke {fig=n5-ent-blaschke width=0.42}
图$|B| = 0.05$、$0.15$、$0.4$和$0.8$是次数为$3$、零点为$0.5$、$-0.4 + 0.4i$和$-0.2 - 0.6i$（圆点）的 Blaschke 乘积$B$的等值线。对于两个较小的等值线，曲线分成三个闭合部分，分别围绕每个零点。曲线$|B| = 0.4$和$0.8$是围绕全部三个零点的单一闭合曲线，其中第二条接近单位圆，圆上$|B| = 1$。
:::

有限 Blaschke 乘积是唯一的这类函数。

::: corollary cor:ent-finite-blaschke (在圆周上模为1的圆盘映射) {lean="none: needs a product over the zeros in the disc and a count of the solutions; the proof is long"}
设$f$在$\bar{\mathbb{D}}$上连续，在$\mathbb{D}$上全纯，且对$|z| = 1$有$|f(z)| = 1$。则$f$是模为$1$的常数或有限 Blaschke 乘积。次数为$n$的有限 Blaschke 乘积在$\mathbb{D}$中取每个值$w \in \mathbb{D}$恰好$n$次（计重数）。
:::

::: proof
由连续性，在环域$1 - \delta \le |z| \le 1$上有$|f| > \frac{1}{2}$。因此$f$的零点位于紧致圆盘$|z| \le 1 - \delta$内。它们都是孤立的（@prop:cif-zeros-isolated），因为$f$并非处处为$0$，所以零点只有有限个。若没有零点，令$B = 1$。否则，令$B$为以$f$的零点（按阶重复）为零点的有限 Blaschke 乘积，并令$\theta = 0$。

商式$f/B$和$B/f$在零点处有可去奇点，由@prop:cif-factor可知，且在$\mathbb{D}$内无零点。它们在$\bar{\mathbb{D}}$上连续，且在圆周上模为$1$。由最大模原理（@cor:cif-maximum-boundary），$|f/B| \le 1$和$|B/f| \le 1$在$\mathbb{D}$上成立。因此$|f/B| = 1$，且$f/B$为常数$e^{i\theta}$，由@prop:hol-modulus-constant得证。

设$B$的次数为$n$，且$|w| < 1$。在圆周$|z| = r$上，靠近$1$时有$|B| > |w|$，因为$|B| \to 1$。由卢歇定理（@thm:argp-rouche），$B - w$和$B$在$D(0, r)$内的零点个数相同，而当$r$足够接近$1$时，这个数为$n$。
:::

所以有限 Blaschke 乘积就是把$\mathbb{D}$映到$\mathbb{D}$、在上连续到圆周且把圆周映到自身的映射。次数为$n$的多项式把$\mathbb{C}$映到$\mathbb{C}$，恰好覆盖$n$次；次数为$n$的有限 Blaschke 乘积对$\mathbb{D}$也是如此。

## 有界函数的零点

$\mathbb{D}$上的有界全纯函数可以有无穷多个零点，但这些零点趋近圆周不能太慢。Jensen 公式给出了精确的条件。

::: theorem thm:ent-blaschke-condition (Blaschke 条件) {lean="none: infinite Blaschke products are not in Mathlib; the proof is long"}
1. 设$f$在$\mathbb{D}$上全纯有界，且并非处处为$0$；设$a_1, a_2, \dots$为其零点（按阶重复）。则$\sum_n (1 - |a_n|) < \infty$。
2. 设$a_n \in \mathbb{D} \setminus \{0\}$，且$\sum_n (1 - |a_n|) < \infty$。则乘积@eq:ent-blaschke-infinite在$\mathbb{D}$上局部一致收敛。其零点为$0$，阶为$m$，且$a_n$，并在$\mathbb{D}$上$|B| < 1$。
:::

我们概述证明。第一部分：用$z^k$和一个界去除$f$，使得$|f| \le 1$且$f(0) \ne 0$。然后@eq:ent-jensen对每个$r < 1$给出$\sum_{|a_n| < r} \log \frac{r}{|a_n|} \le -\log |f(0)|$，而$\log \frac{1}{x} \ge 1 - x$给出该条件。第二部分：在$|z| \le r$上，$a$的因子与$1$相差至多$\frac{1 + r}{1 - r} (1 - |a|)$，且@thm:ent-product-holomorphic适用。

因子$\frac{|a_n|}{a_n}$使每个因子在$0$处为正；没有它，乘积可能发散。零点$1 - \frac{1}{n^2}$满足该条件，而零点$1 - \frac{1}{n}$不满足。所以在$\mathbb{D}$上，除了$0$之外，没有有界全纯函数能在所有点$1 - \frac{1}{n}$处为零，尽管整函数可以有任意没有极限点的零点。在 N7 中，Blaschke 乘积把每个有界全纯函数分解为其零点部分和一个无零点因子。

::: check chk:ent-blaschke
1. 求度数为$2$的有限贝拉克乘积，其零点为$0$和$\frac{1}{2}$及$B'(0) > 0$。
2. 证明：对有限 Blaschke 乘积$B$，当$|z| \to 1$时，有$|B(z)| \to 1$。
3. $\mathbb{D}$上的有界全纯函数能否以$1 - 2^{-n}$（对所有$n \ge 1$）为零点？
:::
