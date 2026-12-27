---
title: 在整个空间上的唯一性
---

## 最大原理且增长有界

在$\mathbb{R}^n$上，唯一的边界是初始时刻$t = 0$。上一节的证明需要一个最大值点，而在无界集上可能没有这样的点：热量可能从无穷远处流入。因此对大的$|x|$，我们对$u$加上界，该界与@thm:pht-cauchy中数据的界相同。

我们用一个比较函数，它的增长速度比解所允许的更快。对$S > 0$，令
$$ \Phi_S(x, t) = \frac{1}{(S - t)^{n/2}} \exp\Big( \frac{|x|^2}{4(S - t)} \Big) , \qquad x \in \mathbb{R}^n , \; t < S . $$ {#eq:pht-barrier}
除一个常数因子外，这是把$t$换成$t - S$后得到的核，因此同样的计算表明$\Phi_S$满足热方程。它在$t = S$处变为无穷大。@fig:pht-growth画出了它与$u$的一个界。

::: figure fig:pht-growth {fig=n9-pht-growth width=0.8}
界$A e^{ax^2}$（取$A = 1$和$a = \frac14$，虚线），以及比较函数$\mu \Phi_S(x, 0)$（取$n = 1$、$S = \frac12$和$\mu = 0.1$、$0.01$、$0.001$，实线）。纵轴为对数刻度。每条实线都与虚线相交，此后在每一个时间$t \ge 0$都更大。当$\mu$减小时，交点向外移动。
:::

::: theorem thm:pht-growth (增长有界的最大值原理) {lean="none: needs the weak maximum principle for the heat equation and the Gaussian comparison functions, which Mathlib does not have"}
设$T > 0$，$u$在$\mathbb{R}^n \times [0, T]$上连续，且$u_t$、$u_{x_i}$和$u_{x_i x_j}$在$\mathbb{R}^n \times (0, T]$上连续。假设在该处有$u_t \le \Delta u$，并且存在常数$A, a > 0$，使
$$ u(x, t) \le A e^{a|x|^2} \qquad \text{for all } x \in \mathbb{R}^n , \; 0 \le t \le T . $$ {#eq:pht-growth-solution}
那么
$$ \sup_{\mathbb{R}^n \times [0, T]} u = \sup_{\mathbb{R}^n} u(\cdot, 0) . $$ {#eq:pht-growth-maximum}
:::

::: proof
令$M = \sup u(\cdot, 0)$。若$M = \infty$，则无需证明。思路：步骤1在某段短时间区间上证明$u \le M$，该区间的长度只依赖于$a$。步骤2从每个区间的末端出发，重复这一过程。

步骤1。先假设$T \le \frac{1}{8a}$，并令$S = \frac{3}{16a}$。那么当$0 \le t \le T$时，$S - t$介于$\frac{1}{16a}$和$\frac{3}{16a}$之间，并且
$$ \frac{1}{4(S - t)} \ge \frac{1}{4S} = \frac{4a}{3} > a . $$
令$\mu > 0$，并令$v = u - \mu \Phi_S$。则$v_t \le \Delta v$。当$|x| = r$和$0 \le t \le T$时，有$v(x, t) \le A e^{ar^2} - \mu S^{-n/2} e^{4ar^2/3}$。当$r \to \infty$时，右端趋于$-\infty$。因此对所有$r \ge r_0$，它至多为$M$，其中$r_0$依赖于$\mu$。

设$r \ge r_0$，并设$U$为开球$|x| < r$。在底面有$v \le u \le M$；由于$r$的选择，在侧面上有$v \le M$。由@thm:pht-maximum得$\overline{U_T}$上有$v \le M$。每个点$(x, t)$只要$r$足够大，就落在这样的柱体内。因此对所有$x$和$0 \le t \le T$，有$u(x, t) \le M + \mu \Phi_S(x, t)$。固定$(x, t)$，令$\mu \to 0$。于是$u \le M$。

步骤2。对一般的$T$，把$[0, T]$分成区间$[t_{j-1}, t_j]$，每个区间的长度至多为$\frac{1}{8a}$。函数$u(x, t_{j-1} + t)$满足同样的假设，$A$和$a$不变。因此由步骤1，当$t_{j-1} \le t \le t_j$时$\sup_x u(x, t) \le \sup_x u(x, t_{j-1})$。归纳可得它至多为$M$。
:::

定理只需@eq:pht-growth-solution给出上界。为证明唯一性，我们把它用于$u$和$-u$，所以需要$|u|$的界。常数$A$和$a$可以任意大，但对所有$t \in [0, T]$必须相同。

::: example ex:pht-growth (这个界排除了什么，又允许什么)
设$u$在$\mathbb{R} \times [0, T]$上满足热方程，且$u(x, 0) = 0$。若对所有$x$和$0 \le t \le T$有$|u| \le 10^6 e^{100 x^2}$，则$u = 0$。形如$e^{|x|^3}$的界不足以用于证明，因为没有比它更大的$\Phi_S$。下一节将说明，它对结论也不够。
:::

## 柯西问题是适定的

我们必须说明条件适用于哪些数据，以及解在哪一类函数中。设$0 < T < T_a = \frac{1}{4a}$，其中当$a = 0$时$T_a = \infty$。

*数据。* $g$在$\mathbb{R}^n$上连续，且在某些$A$处满足$|g(x)| \le A e^{a|x|^2}$。

解：设$\mathcal{E}_T$为所有在$\mathbb{R}^n \times [0, T]$上连续、在$\mathbb{R}^n \times (0, T]$上具有连续一阶导数$u_t$、二阶导数$u_{x_i}$和三阶导数$u_{x_i x_j}$，且在$\mathbb{R}^n \times [0, T]$上满足界条件$|u(x, t)| \le B e^{b|x|^2}$的函数$u$的集合。常数$B$和$b$可能依赖于$u$。

::: corollary cor:pht-well-posed (热方程的柯西问题) {lean="none: needs the solution formula and the maximum principle for the heat equation, which Mathlib does not have"}
对于上述的$g$和$T$，该问题
$$ u_t = \Delta u \ \text{ on } \mathbb{R}^n \times (0, T] , \qquad u(x, 0) = g(x) $$
在类$\mathcal{E}_T$中恰好有一个解，且@eq:pht-solution给出了该解在$t > 0$中的表达式。该解依赖于数据的连续性：设$u_1, u_2$为对应于$g_1$和$g_2$的解。

1. 如果$\sup |g_1 - g_2|$是有限的，则在$\mathbb{R}^n \times [0, T]$
$$ |u_1 - u_2| \le \sup |g_1 - g_2| . $$ {#eq:pht-stability}
2. 若 $|g_1(x) - g_2(x)| \le \delta e^{a|x|^2}$ 对所有 $x$ 成立，则
$$ |u_1(x, t) - u_2(x, t)| \le \delta \, (1 - 4at)^{-n/2} \exp\Big( \frac{a|x|^2}{1 - 4at} \Big) , \qquad 0 \le t \le T . $$ {#eq:pht-stability-weight}
:::

::: proof
存在性。设$u$由@eq:pht-solution在$t > 0$中给出，且设$u(x, 0) = g(x)$。由@thm:pht-cauchy知，它在$\mathbb{R}^n \times [0, T]$上连续，在$t > 0$上光滑，并满足该方程。由@eq:pht-solution-growth知，$|u|$至多为$B e^{b|x|^2}$，且满足$b = \frac{a}{1 - 4aT}$和$B = A(1 - 4aT)^{-n/2}$。因此，$u \in \mathcal{E}_T$。

唯一性。设$u$和$\tilde u$是$\mathcal{E}_T$中的两个解，且$w = u - \tilde u$。则$w_t = \Delta w$和$w(\cdot, 0) = 0$。若$|u| \le B e^{b|x|^2}$和$|\tilde u| \le \tilde B e^{\tilde b|x|^2}$，则$|w| \le (B + \tilde B) e^{c|x|^2}$满足$c = \max(b, \tilde b, 1)$。因此@thm:pht-growth适用于$w$和$-w$，得出$w \le 0$和$-w \le 0$。

依赖性。由唯一性$u_1 - u_2$给出为@eq:pht-solution，对应数据$g_1 - g_2$。@thm:pht-cauchy的第4部分给出@eq:pht-stability，第2部分对数据$g_1 - g_2$是@eq:pht-solution-growth。
:::

设$X$为在$\mathbb{R}^n$上的有界连续函数集，$Y$为在$\mathcal{E}_T$中的有界函数集，二者均以距离$\sup |u_1 - u_2|$定义。则对任意$T$，Cauchy问题在@def:pcl-well-posed意义下是良态的，估计中的常数为$1$。当数据增长如$e^{a|x|^2}$时，需满足条件$T < T_a$（@pit:pht-blow-up）。若对$u$的增长无任何有界限制，则唯一性不成立，下一节将展示此情形。

::: check chk:pht-growth
1. 验证$n = 1$中$\Phi_S$是否满足$u_t = u_{xx}$。
2. 设$u$在$\mathbb{R}^n \times [0, T]$上为有界解，且满足$u(x, 0) \ge 0$。为保证$u \ge 0$成立，需要@thm:pht-growth的什么界？是否成立？
3. 函数$u(x, t) = x$在$\mathbb{R}$上是一个起点无界的解。它是否是$\mathcal{E}_T$中具有$g(x) = x$的唯一解？
:::
