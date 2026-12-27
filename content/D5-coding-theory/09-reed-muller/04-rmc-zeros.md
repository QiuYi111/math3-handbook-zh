---
title: 多项式的零点
---

距离$2^{m-r}$是关于多项式的事实：一个非零的、次数较小的约化多项式不能在太多点上取值为0。我们现在不借助编码，对任意域来证明这一点，并允许每个变量的更高次数。

## 坐标为 0 和 1 的点

::: proposition prop:rmc-zeros (立方体上的非零值) {lean="none: an induction on the number of the variables of a polynomial that is multilinear; the proof is long"}
设 $0 \le r \le m$，设 $F$为一个域。设 $f \ne 0$是定义在 $F$上的、关于 $m$个变量的多项式，对每个变量次数不超过 1，总次数不超过 $r$。则 $f$在 $\{0, 1\}^m$中非零的点至少有 $2^{m-r}$个。
:::

::: proof
对$m$进行归纳。当$m = 0$时，该多项式是非零常数，因而恰有一个非零点。设$m \ge 1$，并按@eq:rmc-split的写法将$f = g + x_m h$表示出来。$f$的取值是：当$x_m = 0$时，$g$在这些点上的取值；以及当$x_m = 1$时，$g + h$在这些点上的取值。多项式$g$和$g + h$不会同时为零。

设 $r = m$。由$g$与$g + h$中恰有一个非零，且它关于$m - 1$个变量的次数至多为$m - 1$。由归纳假设，它在至少一个点上非零。这正是要证的结论。

设 $r \le m - 1$。若$g$和$g + h$都非零，则每个的次数至多为$r$，因此每个都至少在$2^{m-1-r}$个点上非零。两者合起来就得到$2^{m-r}$。若其中恰有一个为零，则另一个是$h$或$-h$。所以$h \ne 0$，这需要$r \ge 1$；而$h$的次数至多为$r - 1$。于是$h$至少在$2^{(m-1) - (r-1)} = 2^{m-r}$个点上非零。
:::

单项式$x_1 x_2 \cdots x_r$表明，该上界对每个域都是紧的。在$\mathbb{F}_2$上，该命题是@thm:rmc-distance的另一种证明。

## 较大域的所有点

::: proposition prop:rmc-zeros-q ($\mathbb{F}_q$的零点)
设 $m \ge 1$，设$f \ne 0$ 是定义在$\mathbb{F}_q$ 上、关于$m$ 个变量、总次数为$d$的多项式。则$f$ 在$\mathbb{F}_q^m$中至多有$d q^{m-1}$ 个零点。
:::

::: proof
对$m$进行归纳。对于$m = 1$，次数为$d$的多项式最多有$d$个根（@thm:pring-roots）。设$m \ge 2$，并按最后一个变量的幂次对$f$排序：
$$ f = h_0 + h_1 x_m + \dots + h_t x_m^t , \qquad h_t \ne 0 , $$
其中$h_j$是$x_1, \dots, x_{m-1}$中的多项式。则 $\deg h_t \le d - t$。

固定一个点$x' \in \mathbb{F}_q^{m-1}$，并数一数零点$(x', x_m)$的个数。若$h_t(x') = 0$，则这样的零点至多有$q$个。由归纳假设，这种情况至多对$(d - t) q^{m-2}$个点$x'$发生。若$h_t(x') \ne 0$，则$f(x', x_m)$是关于$x_m$的次数为$t$的多项式，因此至多有$t$个零点。这样的点至多有$q^{m-1}$个。总共有至多$(d - t) q^{m-2} \cdot q + t q^{m-1} = d q^{m-1}$个零点。
:::

::: lean prop:rmc-zeros-q
:::

当$d \le q$时，这个界是紧的。取$\mathbb{F}_q$中$d$个不同的元素$\alpha_1, \dots, \alpha_d$，以及多项式$(x_1 - \alpha_1) \cdots (x_1 - \alpha_d)$。当$d \ge q$时，该界不说明任何问题，因为总共只有$q^m$个点。而且这时一个非零多项式可以处处为零：$x_1^q - x_1$就是如此。

::: example ex:rmc-two-bounds (两个界对照)
设 $f = x_1 x_2 + x_3 x_4$，其中包含 $m = 4$，总次数为 2。由@prop:rmc-zeros可知，它在$\{0, 1\}^4$中至少有 4 个点处非零，这对任意域都成立。在$\mathbb{R}$上，只有当两个乘积都为 0 时取值才为 0，此时还有$16 - 9 = 7$个其他点。在$\mathbb{F}_2$上，点$(1, 1, 1, 1)$也是零点，于是剩下 6 个点非零。在$\mathbb{F}_5$上，由@prop:rmc-zeros-q可知，它在全部 625 个点中至多有$2 \cdot 5^3 = 250$个零点。
:::

## 大域上的码

$\operatorname{RM}(r, m)$的定义在$\mathbb{F}_q$上仍然有意义。对任意$x \in \mathbb{F}_q$，都有$x^q = x$，所以每个指数都可以约化到至多$q - 1$。不同的约化多项式给出不同的函数（@exr:rmc-dim-q）。阶为$r$的广义 Reed-Muller 码，由总次数至多为$r$的所有多项式$f$所对应的字$(f(x))_{x \in \mathbb{F}_q^m}$组成。其长度为$q^m$。对于$q = 2$，它就是$\operatorname{RM}(r, m)$。对于$m = 1$和$r \le q - 1$，它是第7章中的 Reed-Solomon 码$\operatorname{RS}_q[q, r + 1]$。

::: proposition prop:rmc-grm (广义码的距离) {lean="none: the theorem of Kasami, Lin and Peterson on the generalized codes is not in Mathlib; the proof is long"}
设 $m \ge 1$ 和$0 \le r < m(q - 1)$。将$r = a(q - 1) + b$写成其中带整数$a \ge 0$和$0 \le b < q - 1$的形式。则在$m$个变量上、阶为$r$的、定义在$\mathbb{F}_q$上的广义 Reed-Muller 码的最小距离为
$$ d = (q - b) \, q^{m - a - 1} . $$ {#eq:rmc-grm}
:::

这是卡萨米、林和佩特森的结果 [@kasami1968]，[@ghorpade2024, 第2节] 介绍了该结果及其历史。对于 $r = m(q - 1)$，每个函数都会出现，距离为1。

对于$r \le q - 2$，我们有$a = 0$和$b = r$，该公式由@prop:rmc-zeros-q及其等号情形推出。对于$q = 2$，我们有$b = 0$和$a = r$，该公式给出$2^{m-r}$。本章的程序在八个较小情形中尝试了所有多项式，使用了$q = 2, 3, 4, 5$，每次公式均成立。例如，编码$q = 3$、$m = 2$和$r = 1, 2, 3$的距离分别为 6、3 和 2。

## 零的随机检验 {#sec:rmc-link-d3 link=D3}

取$\mathbb{F}_q^m$中的一个随机点。由@prop:rmc-zeros-q可知，次数为$d$的非零多项式在该点取值为 0 的概率至多为$d/q$。D3 对所有有限值集都证明了这一点，称为 Schwartz-Zippel 引理（@thm:gmx-schwartz-zippel）。它用这个引理来检验一个图是否有完美匹配。

::: check chk:rmc-zeros
1. 一个系数在$\mathbb{F}_7$中的二元非零多项式，其总次数为 3。@prop:rmc-zeros-q关于它的零点说了什么？
2. 求定义在$\mathbb{F}_4$上、关于两个变量、阶为 4 的广义 Reed-Muller 码的距离。
3. 为什么@prop:rmc-zeros在每个变量中次数最多为1？
:::
