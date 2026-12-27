---
title: 佩隆方法
---

## 最大的亚调和函数

设$U$为有界开集，$g$在$\partial U$上连续。设$m$和$M$分别为$g$的最小值和最大值。考虑函数族
$$ S_g = \{ v \text{ continuous on } \bar U , \text{ subharmonic on } U , \ v \le g \text{ on } \partial U \} . $$ {#eq:pgn-family}
它不是空集，因为常数函数$m$属于它。如果数据为$g$的狄利克雷问题有解$h$，那么由@prop:plp-subharmonic-rules中的比较定理，对每个$v \in S_g$都有$v \le h$。此外，$h$属于$S_g$。因此，$h$是$S_g$中的最大元素。

::: definition def:pgn-perron (佩龙解)
数据$g$的佩龙解是函数
$$ u_g(x) = \sup \{ v(x) : v \in S_g \} , \qquad x \in U . $$ {#eq:pgn-perron}
这样的上确界作为调和函数的构造方法称为**佩龙法**。
:::

::: lean def:pgn-perron
:::

与常数$M$比较可知，每一个$v \in S_g$满足$v \le M$。因此上确界是有限的，且$m \le u_g \le M$。

这个函数族的三个性质使证明得以成立。如果$v_1, v_2 \in S_g$，则$\max(v_1, v_2) \in S_g$。如果$v \in S_g$且$\bar B \subset U$是闭球，则$v$在$B$上的提升$V$属于$S_g$，且$v \le V$。提升的存在性由@thm:pgn-dirichlet-ball保证，并且它在$\partial U$上不改变$v$。最后，有上界的递增调和函数列有调和极限（@cor:plp-harnack-principle）。

::: theorem thm:pgn-perron (佩龙解是调和的函数) {lean="none: needs the Harnack principle and the harmonic lift on balls of R^n, which Mathlib does not have"}
设$U$为有界开集，$g$在$\partial U$上连续。则$u_g$在$U$上是调和的。若$U$和$g$的狄利克雷问题有解，则该解在$U$上就是$u_g$。
:::

::: proof
上一结论已在上文证明，因为对所有$v \in S_g$，都有$h \in S_g$和$v \le h$。记$u = u_g$。设$B$是以$\bar B \subset U$为球心的球，且令$x_0 \in B$。只需证明$u$在$B$上是调和的。我们构造$B$上的调和函数$V$，使其与$u$在$x_0$处相等，然后证明$V = u$在整个$B$上成立。

*第一步.* 选取$w_k \in S_g$，使$w_k(x_0) \to u(x_0)$成立，并令$v_k = \max(m, w_1, \dots, w_k)$。于是$v_k \in S_g$、$v_1 \le v_2 \le \dots$，且$v_k(x_0) \to u(x_0)$。设$V_k$为$v_k$在$B$上的提升。由@prop:plp-lift得$V_k \in S_g$、$v_k \le V_k$和$V_1 \le V_2 \le \dots$。因此$v_k(x_0) \le V_k(x_0) \le u(x_0)$，且$V_k(x_0) \to u(x_0)$。在$B$上，$V_k$是递增的调和函数，且都不超过$M$。由哈纳克原理，它们在$B$上收敛到一个调和函数$V$。我们有$V \le u$在$B$上，以及$V(x_0) = u(x_0)$。

*第二步.* 假设对某个$x_1 \in B$有$V(x_1) < u(x_1)$。由$u$的定义，存在$w \in S_g$，满足$V(x_1) < w(x_1)$。令$w_k' = \max(V_k, w) \in S_g$，设$W_k$为其在$B$上的提升。$w_k'$递增，因此$W_k$也递增。与第一步一样，它们在$B$上收敛到一个调和函数$W \le u$。由于$V_k \le w_k' \le W_k$，我们得到$V \le W$在$B$上成立。

*第三步.* 在$x_0$处有$u(x_0) = V(x_0) \le W(x_0) \le u(x_0)$。因此调和函数$W - V \ge 0$在$B$中的点$x_0$处取得最小值$0$。球是连通的，由强最大值原理可知$W = V$在整个$B$上成立。但$W(x_1) \ge w(x_1) > V(x_1)$。这一矛盾说明$V = u$在$B$上成立。
:::

::: example ex:pgn-perron-disc (递增趋于解的函数)
设$U$为单位圆盘，$g(y) = y_1^2$在圆周上。解为$u = \frac12 (1 + x_1^2 - x_2^2)$。函数$v = x_1^2$属于$S_g$，且在圆周上满足$v = g$。它在此以$0$为圆心、半径为$\rho < 1$的圆盘上的提升是$\frac12 (\rho^2 + x_1^2 - x_2^2)$。当$\rho \to 1$时，这些提升递增趋于$u$（@fig:pgn-perron）。$S_g$中的较小成员是常数$0$，以及对$0 < s < 1$而言的$2|x_1| s - s^2$，因为$(|y_1| - s)^2 \ge 0$。
:::

::: figure fig:pgn-perron {fig=n9-pgn-perron width=0.75}
$S_g$在单位圆盘中的成员，以及$g = y_1^2$在直线$x_2 = 0$上的情况：函数$\max(0, |x_1| - \frac14)$、函数$x_1^2$，以及$x_1^2$在半径为$0.5$和$0.8$的圆盘上的提升。粗曲线是解$\frac12(1 + x_1^2)$。
:::

## 取哪些边界值

$u_g$在边界处的极限可能错误，下一节将展示这一点。

::: definition def:pgn-regular (边界上的正则点)
设$U$为有界开集。若对每个在$\partial U$上连续的函数$g$，都有：当$x \to x_0$（$x \in U$）时$u_g(x) \to g(x_0)$，则点$x_0 \in \partial U$是**正则边界点**。
:::

::: lean def:pgn-regular
:::

检验正则性要用到一个比较函数。在$x_0$处的*障碍函数*是一个函数$\beta$，它在$\bar U$上连续，在$U$上超调和，且满足$\beta(x_0) = 0$，并在$\bar U \setminus \{x_0\}$上有$\beta > 0$。

::: lemma lem:pgn-barrier (障碍物) {lean="none: needs the Perron method and the maximum principle for subharmonic functions on R^n, which Mathlib does not have"}
设$U$为有界开集，且$x_0 \in \partial U$。

1. 如果在$x_0$处存在障碍函数，则$x_0$是正则点。
2. 只需在$x_0$附近有障碍函数就够了：存在数$\rho > 0$和函数$\beta$，它在$\bar U \cap \bar B(x_0, \rho)$上连续，在$U \cap B(x_0, \rho)$上超调和，在$x_0$处为$0$，在其他地方为正。
:::

::: proof
*第一部分.* 设$\varepsilon > 0$。选取$\delta > 0$，使对$y \in \partial U$有$|g(y) - g(x_0)| \le \varepsilon$（$|y - x_0| < \delta$）。在紧集$\bar U \setminus B(x_0, \delta)$上，障碍函数有正的最小值。因此存在$c > 0$，使在该集上有$c\beta \ge 2 \max |g|$。于是对所有$y \in \partial U$
$$ g(x_0) - \varepsilon - c\beta(y) \le g(y) \le g(x_0) + \varepsilon + c\beta(y) . $$ {#eq:pgn-barrier-bounds}
左边作为$\bar U$上的函数是连续的、亚调和的。因此它属于$S_g$，且不超过$u_g$。对每个$v \in S_g$，函数$v - c\beta$是亚调和的，由右不等式知它在$\partial U$上不超过$g(x_0) + \varepsilon$。由比较定理，它在$U$上不超过$g(x_0) + \varepsilon$。对$v$取上确界。总之，在$U$上有$|u_g(x) - g(x_0)| \le \varepsilon + c\beta(x)$。当$x \to x_0$时$\beta(x) \to 0$，而左边在$x_0$附近不超过$2\varepsilon$。

*第二部分.* 设$E$为$\bar U$中满足$\frac{\rho}{2} \le |x - x_0| \le \rho$的点的集合，它是紧集。设$s > 0$为$\beta$在$E$上的最小值，若$E$为空，则取$s = 1$。令$\beta' = \min(\beta, s)$表示$|x - x_0| \le \frac\rho2$，$\beta' = s$表示另一个$x \in \bar U$。在$E$上成立$\min(\beta, s) = s$，因此$\beta'$是连续的。$U$中的每一点都有一个邻域，使得$\beta'$在此邻域上是$\min(\beta, s)$或常数$s$。由@prop:plp-subharmonic-rules的第一部分对$-\beta$和$-s$可知，两者均为超调和函数。因此$\beta'$是一个屏障。
:::

如果存在开球$B(a, R)$，满足$B(a, R) \cap U = \emptyset$和$|x_0 - a| = R$（@fig:pgn-exterior-ball），则称集合$U$在$x_0 \in \partial U$处有外球。

::: figure fig:pgn-exterior-ball {fig=n9-pgn-exterior-ball width=0.95}
(a) 在$x_0$处有外球的区域。较小的球只在$x_0$处与区域的闭包相交。(b) 在从$a$经过$x_0$的直线上，区域$\mathbb{R}^3$中的障碍函数$\beta(x) = \frac{1}{R} - \frac{1}{|x - a|}$，其中$R = 1$。
:::

::: theorem thm:pgn-regular (有界区域上的狄利克雷问题) {lean="none: needs the Perron method with barriers, which Mathlib does not have"}
设$U$是$\mathbb{R}^n$中的有界开集，其中$n \ge 2$。

1. 如果$U$在$x_0 \in \partial U$处有外球，则$x_0$是正则边界点。
2. 狄利克雷问题
$$ \Delta u = 0 \ \text{ on } U , \qquad u = g \ \text{ on } \partial U , \qquad u \text{ continuous on } \bar U , $$ {#eq:pgn-dirichlet}
对每个在$\partial U$上连续的函数$g$，该问题有解，当且仅当每个边界点都是正则点。此时解唯一，且在$U$上等于$u_g$。

特别地，若$U$的每个边界点处都有外球，则@eq:pgn-dirichlet对每个连续函数$g$都恰有一个解。
:::

::: proof
*第一部分.* 设$B(a, R)$为外球。把它换成球$B(a', R')$，其中$R' = \frac R2$，$a' = \frac12(a + x_0)$。它的闭包包含在$B(a, R) \cup \{x_0\}$中。开球$B(a, R)$不与$U$相交，因此不与$\bar U$相交。于是$\bar B(a', R') \cap \bar U = \{x_0\}$。现在设
$$ \beta(x) = \Phi(x_0 - a') - \Phi(x - a') . $$ {#eq:pgn-ball-barrier}
它在$\mathbb{R}^n \setminus \{a'\}$上调和，并在$|x - a'| = R'$上取值为$0$。由于$\Phi(z)$随$|z|$严格递减，它在$|x - a'| > R'$处为正，从而在$\bar U \setminus \{x_0\}$上为正。因此$\beta$是障碍函数，由@lem:pgn-barrier即得结论。

*第二部分.* 设所有边界点都是正则的。令$u = u_g$在$U$上成立，$u = g$在$\partial U$上成立。由@thm:pgn-perron，它在$U$上是调和的。设$x_0 \in \partial U$。对$x \in U$，由正则性当$x \to x_0$时有$u(x) \to g(x_0)$；对$x \in \partial U$，由$g$的连续性即得。因此$u$在$\bar U$上连续，从而是一个解。由@cor:plp-uniqueness知解唯一。

反之，假设对每个$g$都有解。由@thm:pgn-perron知，它在$U$上等于$u_g$；又因为它在$\bar U$上连续，所以对每个$x_0 \in \partial U$都有$u_g(x) \to g(x_0)$。因此每个边界点都是正则的。最后的结论由上述两部分共同得到。
:::

一个凸集在边界每一点处，对每个半径都有一个外接球，位于支撑平面的另一侧。因此，狄利克雷问题可以在立方体、凸多面体以及所有其他有界的凸开集上求解。假设边界在局部是某类$C^2$函数的图形，且仅在一侧满足$U$。那么$U$在每一点都有外接球，因为二阶导数能限制曲率。指向区域内部的角点没有外接球。对于$n = 2$，@exr:pgn-exterior-cone表明一个外接锥就足够了。

::: corollary cor:pgn-green-exists (格林函数的存在性) {lean="none: needs the solution of the Dirichlet problem on a bounded open set, which Mathlib does not have"}
设$U$为有界开集，其边界点均为正则点，则$U$存在格林函数。若$f$在$\mathbb{R}^n$上属于类$C^1$，且在某球外属于类$0$，则在$U$上满足$-\Delta u = f$，且在$\partial U$上满足$u = g$的解，在$\bar U$上连续，对每个连续函数$g$，恰有一个。
:::

::: proof
对于$x \in U$，函数$y \mapsto \Phi(y - x)$在$\partial U$上连续，因此函数$h_x$关于@def:pgn-green存在。对于第二个命题，设$N$为$f$的牛顿势。由@thm:pgn-newtonian可知，$u$是解当且仅当$u - N$在$U$上是调和的，且边界值为$g - N$。这样的函数恰好存在一个。
:::

::: check chk:pgn-perron
1. 兰兰的@thm:pgn-perron的证明中，为何使用了$S_g$中的两个成员的最大值？
2. 设 $U = (0, 1)$ 和 $n = 1$。哪些函数是亚调和函数，以及 $u_g$ 是什么？
3. 设$U$为壳$1 < |x| < 2$。哪一点$a$和半径$R$能构成在点$x_0$处的外球，其具有$|x_0| = 1$？
:::
