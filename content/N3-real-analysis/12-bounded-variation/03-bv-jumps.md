---
title: 跳跃与康托函数
---

递增函数可以通过两种方式增加：在单个点上跳跃，或连续增加。本节把这两部分分开处理，然后构造康托函数：它从$0$增至$1$，没有跳跃，但只在康托集上增加。

## 递增函数的跳跃

设$f$在$[a, b]$上递增。由@prop:cont-monotone-one-sided知，它在每点$c$有单侧极限$f(c^-)$和$f(c^+)$，且$f(c^-) \le f(c) \le f(c^+)$。令$f(a^-) = f(a)$，$f(b^+) = f(b)$。函数$f$在$c$处的跳跃为
$$ \sigma(c) = f(c^+) - f(c^-) \ge 0 , $$
且$f$在$c$处连续，当且仅当$\sigma(c) = 0$。不同点处的跳跃不能重叠：它们都包含在总增量之内。

::: lemma lem:bv-jump-sum (跳跃包含在增量之内)
设$f$在$[a, b]$上单调递增，设$a \le x < y \le b$，且设$x < c_1 < \dots < c_k < y$。则
$$ \big( f(x^+) - f(x) \big) + \sum_{j = 1}^{k} \sigma(c_j) + \big( f(y) - f(y^-) \big) \le f(y) - f(x) . $$
:::

::: proof
选取点$x < w_0 < u_1 < c_1 < w_1 < u_2 < c_2 < \dots < c_k < w_k < u_{k+1} < y$。由于$f$是递增的，因此$f(x^+) - f(x) \le f(w_0) - f(x)$、$\sigma(c_j) \le f(w_j) - f(u_j)$和$f(y) - f(y^-) \le f(y) - f(u_{k+1})$。区间$[x, w_0]$、$[u_j, w_j]$和$[u_{k+1}, y]$互不重叠，所以$f$在这些区间上的增加量之和最多为$f(y) - f(x)$。
:::

由$x = a$和$y = b$，引理表明：对于每个$m$，至多有$m (f(b) - f(a))$个点满足$\sigma(c) \ge 1/m$。因此间断点可数，正如N1在@prop:monotone-discontinuities-countable中所证明的，且所有跳跃之和至多为$f(b) - f(a)$。

::: definition def:bv-jump-function (跳跃函数)
设$f$在$[a, b]$上是递增的。它的**跳跃函数**是
$$ J(x) = \sum_{a \le c < x} \sigma(c) + \big( f(x) - f(x^-) \big) \qquad (a \le x \le b) , $$ {#eq:bv-jump-function}
其中求和遍历满足$\sigma(c) > 0$的可数多个$c < x$。
:::

这个级数的项都是非负的，根据引理，其部分和至多为$f(b) - f(a)$，因此级数收敛。函数$J$收集了$f$在$x$左侧的跳跃，以及$x$处跳跃中$f$已经完成的部分。

::: theorem thm:bv-jumps (跳跃与连续部分)
设$f$在$[a, b]$上单调递增，其跳跃函数为$J$。则$J$单调递增，函数$g = f - J$单调递增且连续。因此，每一个单调递增函数均可表示为其跳跃函数与一个连续单调递增函数之和。
:::

::: proof
设$a \le x < y \le b$。由@eq:bv-jump-function，
$$ J(y) - J(x) = \big( f(x^+) - f(x) \big) + \sum_{x < c < y} \sigma(c) + \big( f(y) - f(y^-) \big) . $$
所以$J(y) \ge J(x)$；对级数的有限部分应用@lem:bv-jump-sum，可得$J(y) - J(x) \le f(y) - f(x)$。由此得到$g(y) \ge g(x)$。同一公式还给出上界
$$ 0 \le g(y) - g(x) \le f(y) - f(x) - \big( f(x^+) - f(x) \big) - \big( f(y) - f(y^-) \big) = f(y^-) - f(x^+) . $$
当$y$减小到$x$时，右边趋于$f(x^+) - f(x^+) = 0$，所以$g$在$x$处右连续。当$x$增大到$y$时，它趋于$f(y^-) - f(y^-) = 0$，所以$g$在$y$处左连续。
:::

由@thm:bv-jordan，对每个$f \in BV[a, b]$同样成立：它是两个跳跃函数之差，加上一个有界变差的连续函数。

::: example ex:bv-jumps (累积跳跃)
设$f(x) = x/2 + \sum 2^{-n}$在$[0, 1]$上，其中求和遍历满足$1/n \le x$的所有$n \ge 2$。它在每个点$1/n$处跳跃$2^{-n}$，在其他点连续，在$0$处也连续，因为$0$右侧的跳跃越来越小。所有跳跃之和为$\frac12$，所以$f(1) = 1$。其跳跃函数就是该和，其连续部分为$g(x) = x/2$（@fig:bv-jumps）。
:::

::: figure fig:bv-jumps {fig=n3-bv-jumps width=0.8}
@ex:bv-jumps中的递增函数$f$在$[0, 1]$上，在点$\frac1n$处有大小为$2^{-n}$的跳跃，其连续部分为$g(x) = x/2$（虚线）。实心点表示跳跃处的函数值，空心点表示左极限。这些跳跃逐渐聚集到$0$，而$f$在该点连续。
:::

## 康托函数

@def:cpt-cantor-set的康托尔集是@eq:cpt-cantor-step中集合$C_n$的交。我们寻找一个函数$c$，它在构造过程中被移走的每个区间上为常数，并从$0$增加到$1$。在中间三分之一上，它应取值$\frac12$；在每个外侧三分之一上，它应按一半高度复制自身。这是一个不动点方程。在集合
$$ F = \{ g \in C[0, 1] : g(0) = 0, \ g(1) = 1 \} $$
定义
$$ (Tg)(x) = \begin{cases} \frac12 g(3x) & 0 \le x \le \frac13 , \\ \frac12 & \frac13 \le x \le \frac23 , \\ \frac12 + \frac12 g(3x - 2) & \frac23 \le x \le 1 . \end{cases} $$ {#eq:bv-cantor-equation}
在$x = \frac13$和$x = \frac23$处情形一致，因为$g(1) = 1$和$g(0) = 0$。所以$Tg$是连续的，且$T$将$F$映射到$F$。

::: proposition prop:bv-cantor-function (康托函数)
恰好有一个$c \in F$满足$Tc = c$。它具有以下性质。

1. 函数$c$是递增且连续的，具有$c(0) = 0$和$c(1) = 1$。
2. 对每个$n$，它在$[0, 1] \setminus C_n$的每个区间上为常数。
3. 对于$x = \sum_{k \ge 1} a_k 3^{-k}$，其各位数字为$a_k \in \{0, 2\}$、$c(x) = \sum_{k \ge 1} (a_k / 2) \, 2^{-k}$。因此，$c$将康托集映射到$[0, 1]$。
:::

::: proof
对于$g, h \in F$，@eq:bv-cantor-equation的每种情形都给出$|Tg(x) - Th(x)| \le \frac12 \lVert g - h \rVert_\infty$，所以$T$是压缩映射，压缩常数为$\frac12$。集合$F$在完备空间$C[0, 1]$（@cor:cmpl-continuous-functions）中闭，所以@thm:cmap-banach恰好给出一个不动点$c$。$F$中的递增函数构成闭集，而$T$将它映入自身。事实上，$Tg$在第一个三分之一上从$0$增加到$\frac12$，在第二个三分之一上保持为$\frac12$，在最后一个三分之一上从$\frac12$增加到$1$。$g_0(x) = x$的迭代$T^k g_0$保持在该集合中并收敛到$c$，所以$c$递增。这证明了第1部分。

对于第2部分，$[0, 1] \setminus C_1 = (\frac13, \frac23)$，其中$c = \frac12$。由@eq:cpt-cantor-step，$[0, 1] \setminus C_{n+1}$中除$(\frac13, \frac23)$外的每个区间都有形式$\frac13 I$或$\frac23 + \frac13 I$，其中$I$是$[0, 1] \setminus C_n$中的区间。在$\frac13 I$上，有$c(x) = \frac12 c(3x)$，其中$3x \in I$，由归纳法知其为常数；在$\frac23 + \frac13 I$上同样成立。

对于第3部分，设$x = \sum a_k 3^{-k}$，其各位数字属于$\{0, 2\}$，并设$x_m = \sum_{k \ge 1} a_{m+k} 3^{-k}$为各位数字左移$m$位所得的数。若$a_1 = 0$，则$x \le \frac13$且$c(x) = \frac12 c(x_1)$。若$a_1 = 2$，则$x \ge \frac23$且$c(x) = \frac12 + \frac12 c(x_1)$。两种情形下都有$c(x) = \frac{a_1}{2} \cdot \frac12 + \frac12 c(x_1)$，迭代$m$次得到
$$ c(x) = \sum_{k = 1}^{m} \frac{a_k}{2} \, 2^{-k} + 2^{-m} c(x_m) . $$
由于$0 \le c(x_m) \le 1$，最后一项趋于$0$。$[0, 1]$中的每个数都有二进制形式$\sum b_k 2^{-k}$，而数字$a_k = 2 b_k$给出康托尔集中的一个点，满足$c(x) = \sum b_k 2^{-k}$。
:::

函数$c$是**康托函数**（@fig:bv-cantor-function）。它从$0$增加到$1$，所以$V_0^1(c) = 1$；它没有跳跃，所以其跳跃函数为$0$。它在每个被移走的区间上导数为$0$，而这些被移走区间的总长度为$\sum_{n \ge 0} 2^n / 3^{n+1} = 1$。所以$c' = 0$在一个不含任何区间、长度为$0$的集合之外成立，但$c$并非常数。微积分基本定理的公式$c(x) = \int_0^x c'(t) \, dt$对$c$不成立。第13章将使“长度为$0$”这一说法精确化。

::: figure fig:bv-cantor-function {fig=n3-bv-cantor-function width=0.75}
康托函数$c$定义在$[0, 1]$上，在$[\frac13, \frac23]$上取值为$\frac12$，在接下来的两个被移走区间上分别取值为$\frac14$和$\frac34$，依此类推。第四阶段的康托尔集$C_4$画在横轴下方。该函数只在康托尔集上上升。
:::

::: check chk:bv-jumps
1. 求$f(x) = \lfloor x \rfloor + x$在$[0, 3]$上的跳跃及跳跃函数。
2. 计算康托函数的$c(\frac14)$。提示：$\frac14 = \sum_{k \ge 1} 2 \cdot 3^{-2k}$。
3. 证明：对$x \in [0, 1]$，$c(1 - x) = 1 - c(x)$。
:::
