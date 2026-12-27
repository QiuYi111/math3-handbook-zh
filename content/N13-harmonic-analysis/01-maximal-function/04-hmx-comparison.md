---
title: 从立方体到球体
---

我们对$M_d$有最好的弱估计。要将其推广到中心化形式，我们需要比较集合，因为无法在每个点上直接比较函数。对于一个立方体$Q$，令$2Q$为具有相同中心且边长为原来的两倍的立方体。令$M_c f(x)$为以$x$为中心、边与坐标轴平行的所有立方体上$|f|$的平均值的上确界。集合$\{M_c f > \alpha\}$是开集，如同球体一样。

::: proposition prop:hmx-compare (中心立方体与二进制立方体) {lean="none: Mathlib has no centred maximal function on cubes"}
设$1 \le p < \infty$，$f \in L^p(\mathbb{R}^n)$，且$\alpha > 0$。设$Q_1, Q_2, \dots$是$|f|$的平均值高于$\alpha$的极大二进制立方体。则
$$ \{M_c f > 4^n \alpha\} \subseteq \bigcup_j 2Q_j , \qquad |\{M_c f > 4^n \alpha\}| \le 2^n |\{M_d f > \alpha\}| . $$ {#eq:hmx-compare}
:::

::: proof
由霍尔德不等式可知，$|f|$在立方体$Q$上的平均值至多为$|Q|^{-1/p} \lVert f \rVert_p$。因此，平均值超过$\alpha$的立方体边长有界，且$Q_j$存在、互不相交，并填满$\{M_d f > \alpha\}$（@prop:hmx-dyadic-cubes）。

设$x \notin \bigcup_j 2Q_j$，设$Q$为中心是$x$、边长为$\ell$的立方体。选取整数$k$，满足$2^{k-1} \le \ell < 2^k$。在$Q$的每个坐标方向，其长度都小于$2^k$，所以它至多与两个长度为$2^k$的二进制区间相交。因此$Q$至多与$2^n$个边长为$2^k$的二进制立方体$R$相交。

这些$R$都不在立方体$Q_j$内。假设$R \subseteq Q_j$。则$Q_j$的边长至少为$2^k > \ell$。立方体$Q$与$Q_j$相交，所以$x$的每个坐标到$Q_j$在该坐标轴上投影的距离至多为$\frac{\ell}{2}$。由于$\frac\ell2 < \frac12 \ell(Q_j)$，点$x$在$2Q_j$内，这与我们对$x$的选择矛盾。

所以没有$R$的平均值高于$\alpha$，否则$R$就会落在一个极大立方体内。我们得到
$$ \frac{1}{|Q|} \int_Q |f| \, dy \le \frac{1}{\ell^n} \sum_R \int_R |f| \, dy \le \frac{2^n \cdot 2^{kn} \alpha}{\ell^n} \le 4^n \alpha , $$
因为$2^k \le 2\ell$。因此$M_c f(x) \le 4^n \alpha$。这是@eq:hmx-compare的第一个结论。第二个结论也成立，因为并集的测度至多为$\sum_j 2^n |Q_j| = 2^n |\{M_d f > \alpha\}|$。
:::

球$B_r(x)$包含在以$x$为中心、边长为$2r$的立方体内，而这个立方体包含在半径为$r \sqrt n$的闭球内。因此对所有$x$
$$ Mf(x) \le \frac{2^n}{\omega_n} M_c f(x) , \qquad M_c f(x) \le \frac{\omega_n n^{n/2}}{2^n} Mf(x) . $$ {#eq:hmx-balls-cubes}
由@thm:hmx-dyadic又证明了$Mf$的界。这些常数比N6中的大，但@eq:hmx-compare指出了起作用的立方体，1.6节把这一点用于权。

## 移位网格

小立方体可能横跨这样一个面：这个面属于各种大小的二进制立方体。区间$(-\varepsilon, \varepsilon)$不包含在任何二进制区间内。第二个网格的端点远离第一个网格的端点，这能解决这个问题。它的平移符号逐代改变。@fig:hmx-shifted画出了这两个网格。

对于$\tau \in \{0, \frac13\}^n$，设$\mathcal{D}^\tau_k$为满足$j \in \mathbb{Z}^n$的立方体$2^{-k} \big( j + (-1)^k \tau + [0, 1)^n \big)$的集合，且设$\mathcal{D}^\tau$为所有$k \in \mathbb{Z}$的并集。则$\mathcal{D}^0 = \mathcal{D}$。

::: lemma lem:hmx-shifted-grids (平移网格) {lean="none: this library has the dyadic cubes, but not the shifted grids"}
1. 对每个$\tau$，$\mathcal{D}^\tau$中的立方体都具有@prop:hmx-dyadic-cubes中性质1至4。
2. 每个立方体$Q$都有$\tau \in \{0, \frac13\}^n$和$Q' \in \mathcal{D}^\tau$，满足$Q \subseteq Q'$和$\ell(Q') \le 6 \, \ell(Q)$。
:::

::: proof
*第1部分.* 只需看一个坐标，并取$\tau = \frac13$。令$\sigma = (-1)^k$。第$k$代的端点是数$2^{-k}( j + \frac\sigma3 )$。第$k - 1$代的一个端点是$2^{-k+1} ( j - \frac\sigma3 ) = 2^{-k} ( 2j - \sigma + \frac\sigma3 )$，因为$-\frac23 = -1 + \frac13$。所以它也是第$k$代的端点。因此，第$k - 1$代的每个区间都是第$k$代两个区间的并集，其余性质与前面一样由此推出。

*第2部分。* 设 $\ell = \ell(Q)$，选取 $k$ 满足 $3\ell < 2^{-k} \le 6\ell$。生成 $k$ 的端点在某个坐标轴上的取值分别为 $2^{-k}\mathbb{Z}$（对应位移 $0$）和 $2^{-k}(\mathbb{Z} \pm \frac13)$（对应位移 $\frac13$）。第一组中的一点与第二组中的一点之间的距离至少为 $\frac13 2^{-k} > \ell$。因此，对每个 $i$，$Q$的第 $i$ 条边（长度为 $\ell$）不能同时含有两类端点。设 $\tau_i$ 为一种位移，其上不含端点。那么这条边位于生成 $k$ 中位移为 $\tau_i$ 的那个区间内。这些区间的乘积构成一个立方体 $Q' \in \mathcal{D}^\tau$，边长为 $2^{-k}$。
:::

::: figure fig:hmx-shifted {fig=n13-hmx-shifted width=0.95}
位移为 $0$（上）和 $\frac13$（下）的格点格子在四代时的端点。区间 $I = [-0.1, 0.1]$ 包含点 $0$，该点是第一组格点每一代的端点。在第二组格点中，点 $I$ 位于 $[-\frac16, \frac13)$ 内，而该区间的长度 $\frac12$ 小于 $6 \cdot 0.2$。
:::

由第一部分可知，对每个网格 $\mathcal{D}^\tau$，@thm:hmx-dyadic 成立，其最大函数为 $M^\tau$，且证明相同。由第二部分可知，一个立方体 $Q$ 上的平均值若满足 $x$，则至多为 $6^n$ 倍于另一个立方体 $Q' \ni x$ 上某个网格的平均值。因此，$6^n \max_\tau M^\tau f(x)$ 是所有满足 $x$ 的网格 $|f|$ 在立方体上的平均值的上界，且 $2^n$ 类的二进制最大函数在每个点上控制所有立方体。@exr:hmx-two-shifts 表明单个网格是不够的。

## 一个点的一侧

在直线上我们也可以只向右看。设 $M_+ f(x)$ 为 $|f|$ 在区间 $(x, x + h)$（其中 $h > 0$）上的平均值的上确界，并设 $M_- f$ 为在区间 $(x - h, x)$ 上的平均值的上确界。F. Riesz 发现，$M_+$ 的弱估计是等式。设 $F(x) = \int_0^x |f| \, dy - \alpha x$。在 $(x, x + h)$ 上的平均值大于 $\alpha$，当且仅当 $F(x + h) > F(x)$ 成立。把 $F$ 的图形看作山脉，太阳在右边。如果右边的点更高，则点 $x$ 处于阴影中。因此 $\{M_+ f > \alpha\}$ 就是阴影中的集合。

::: lemma lem:hmx-rising-sun (升日引理) {lean="none: Mathlib has no one-sided maximal function"}
设 $f \in L^1(\mathbb{R})$ 和 $\alpha > 0$。集合 $E = \{M_+ f > \alpha\}$ 是开集，并且是可数个互不相交的有界开区间 $(a_j, b_j)$ 的并，其中
$$ \int_{a_j}^{b_j} |f| \, dy = \alpha (b_j - a_j) . $$ {#eq:hmx-rising-interval}
特别是
$$ \alpha \, |\{M_+ f > \alpha\}| = \int_{\{M_+ f > \alpha\}} |f| \, dy . $$ {#eq:hmx-rising-sun}
:::

这就是**日出引理**，它的证明是 @exr:hmx-rising-sun。照到山脊 $b_j$ 的光线越过山谷，在相同高度再次与图形相交于 $a_j$。因此 $F(a_j) = F(b_j)$，如同 @fig:hmx-rising-sun，而这就是 @eq:hmx-rising-interval。

::: figure fig:hmx-rising-sun {fig=n13-hmx-rising-sun width=0.95}
函数 $F(x) = \int_0^x f \, dy - 2x$ 针对阶跃函数 $f$，其在 $[0, 8)$ 上的取值是 $0, 0, 1, 4, 0, 0, 3, 0$。光线从右边来。阴影覆盖 $(1.5, 4)$ 和 $(5.5, 7)$，总长度为 $4$，而在这些阴影上 $f$ 的积分是 $8 = 2 \cdot 4$。
:::

点 $x$ 把它所在的闭区间分成两部分，该区间上的平均值是这两部分平均值的加权平均。反过来，区间 $(x - \varepsilon, x + h)$ 会接近 $(x, x + h)$。因此在直线上
$$ \widetilde{M}f(x) = \max\big( M_+ f(x), M_- f(x) \big) , \qquad |\{\widetilde{M}f > \alpha\}| \le \frac2\alpha \lVert f \rVert_1 . $$ {#eq:hmx-uncentred-line}
这一块表明 $2$ 是最优的。因此 $C = 2$ 对中心最大函数也足够，这比 N6 中的常数 $3$ 更好。单侧最大函数也满足 $\lVert M_+ f \rVert_p \le p' \lVert f \rVert_p$，对 $1 < p < \infty$ 成立，因为 @thm:hmx-dyadic 第2部分的证明只用了第1部分的不等式。

::: check chk:hmx-comparison
1. 设 $n = 1$，$f = 1_{[0, 1)}$ 和 $\alpha = \frac18$。求 $\{M_d f > \alpha\}$，并将它的长度与 $\{M_c f > 4\alpha\}$ 的长度比较。
2. 找出一个长度不超过 $6 \cdot 0.02$ 的区间 $\mathcal{D}^{1/3}$，使得 $[0.99, 1.01]$ 成立。
3. 求 $M_+ f$（其中 $f = 1_{[0, 1]}$），并验证 @eq:hmx-rising-sun 对 $0 < \alpha < 1$ 成立。
:::
