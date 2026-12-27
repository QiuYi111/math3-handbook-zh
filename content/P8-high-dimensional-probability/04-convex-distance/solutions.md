---
title: 答案与解法
---

## 自测

::: answer chk:tcd-opening
1. 这个点有$n$个1。它到$A$的距离是$\sqrt{5{,}000} = 70.7$。由@eq:tcd-hull-distance取$k = 5{,}000$，它到$K$的距离是$\frac{5{,}000}{\sqrt{10{,}000}} = 50$。
2. 设 $w \in K$，并设 $I$ 为$x$中取值为1的$m$个坐标组成的集合。$A$ 中每个点的1至多有$\frac n2$个，所以 $\sum_{i \in I} (1 - w_i) \ge m - \frac n2 = k$。由柯西-施瓦茨不等式得 $k \le \sqrt m \, \lvert x - w \rvert$。因此 $\lvert x - w \rvert \ge k/\sqrt m = \lvert x - z \rvert$。
:::

::: answer chk:tcd-distance
1. 这些模式依次是$(1, 0)$，然后$(1, 1)$，再是$(1, 0)$和$(0, 1)$。对应的距离是$1$、$\sqrt2$和$\frac1{\sqrt2}$。
2. 每个$y \in A$与$x$在第一个坐标上不同，且有一个$y$只在该坐标上不同。因此$d_H(x, A) = 1$，距离至多为$1$。价格$\alpha = (1, 0, \ldots, 0)$最多达到$1$。
:::

::: answer chk:tcd-inequality
1. 两次。先固定$\omega$，对$X'$求平均；这一步对法则$\mathbb{P}'$使用假设，而该法则不依赖于$\omega$。再对$X_{n+1}$求平均，它等于$I(X_{n+1})$的平均值。
2. 对于 $\lambda = 1$，界是 $1/p(\omega)$，这个界在 $\omega$ 上的平均可以是无穷大。对于 $\lambda = 0$，界是 $e^{1/4}/q$，且因子 $e^{1/4} > 1$ 在归纳的每一步都会出现。
:::

::: answer chk:tcd-convex
1. 是的。函数$-f$是凸的，且为$1$-利普希茨函数；它的中位数是$-Mf$，并且$\lvert -f + Mf \rvert = \lvert f - Mf \rvert$。
2. 该函数在$[0, 1]^n$上不是凸函数：它在$A$的两个顶点处取$0$，而在中间某点可以取正值。对$A$的凸包$K$，函数$d(x, K)$是凸的，且为$1$-利普希茨函数，所以定理适用。
:::

::: answer chk:tcd-certificate
1. 设$j$是一个满足$x_j = \max_i x_i$的指标。对其余指标，令$\alpha_j(x) = 1$，令$\alpha_i(x) = 0$。若$x_j = y_j$，则$f(y) \ge x_j = f(x)$。否则，和为$1$，且$f(x) \le 1 \le f(y) + 1$。
2. 此时和为 $d_H(x, y)$。改变一个坐标，至多使 $L$ 减少 $1$。这里 $\sigma^2 = n$，所以窗口的量级是 $\sqrt n$，这与有界差分的情形相同。
:::

::: answer chk:tcd-tour
沿边的路径长度为$4$，而且它最短：其他路径都要用到两条对角线，长度为$2 + 2\sqrt2$。平方和是$4$。所以这里也达到了@lem:tcd-squares中的常数。
:::

::: answer chk:tcd-limits
1. 有界差分鞅从均值出发，终止于$f(X)$。凸距离比较的是$\{f \le a\}$与$\{f \ge a + t\}$，而其中一个需要已知的概率。中位数至少给出$\frac12$。
2. $n^{1/4} > 2n^{1/6}$表示$n^{1/12} > 2$，因此$n > 2^{12} = 4{,}096$。
:::

::: answer chk:tcd-computing
1. 这时$0$是其中一个模式，并且是最短向量。步骤2返回的界是$0$和$0$。
2. 最小乘积是$v$和$(0, 0, 1)$的乘积。它等于$0$，因此上下界为$0$和$\frac1{\sqrt2} = 0.707$。真实值是$\frac1{\sqrt3} = 0.577$。
:::

## 习题

::: solution exr:tcd-by-hand
1. 这些模式是$(1, 0, 0)$和$(0, 1, 0)$，所以$d_H(x, A) = 1$。凸包上离$0$最近的点是$(\frac12, \frac12, 0)$，并且$d_T(x, A) = \frac1{\sqrt2} = 0.707$。
2. 由@prop:tcd-hull，得$\alpha = \frac1{\sqrt2} (1, 1, 0)$。$A$上的每一个点花费$\frac1{\sqrt2}$。第三个坐标没有价格，因为$A$的两个点在该坐标上都与$x$一致。
3. 现在这些模式是三个单位向量。最近的点是$\frac13(1, 1, 1)$，距离是$\frac1{\sqrt3} = 0.577$。
:::

::: solution exr:tcd-one-point-set
由 @ex:tcd-one-point 可知，$d_T(X, A)^2 = d_H(X, y)$ 是 $n$ 个相互独立的比特之和，每个比特以概率 $1 - \frac1m$ 满足 $1$。因此乘积为 $m^{-n} \big( \frac1m + ( 1 - \frac1m ) e^{1/4} \big)^n \le \big( \frac1m e^{1/4} \big)^n < 1$，因为 $e^{1/4} < 1.29 < 2 \le m$。
:::

::: solution exr:tcd-maximum
1. 两者都成立。线性函数的最大值是凸函数。若$x_j = \max_i x_i$，则$f(x) - f(y) \le x_j - y_j \le \lvert x - y \rvert$；交换$x$和$y$后同样成立。
2. 界是$4e^{-t^2/4}$。只有在$t > 2\sqrt{\log4} = 2.355$时，它才小于$1$。但$f$的取值在$[0, 1]$中，所以$\lvert f(X) - Mf \rvert \le 1$。对这个函数，定理没有给出任何结论。
:::

::: solution exr:tcd-hamming
1. $d_H(0, A) = 1$. 这些模式是$n$单位向量，且 hull 的最近点是$\frac1n(1, \ldots, 1)$。因此$d_T(0, A) = \frac1{\sqrt n}$。这是@eq:tcd-compare中的下界。上界是$1$。
2. 若$d_H(x, A) \ge s$，则由@eq:tcd-compare得$d_T(x, A) \ge s/\sqrt n$。因此，由该定理和马尔可夫不等式可得$e^{-s^2/(4n)}$。
:::

::: solution exr:tcd-hull
1. 设 $U = \{u_1, \ldots, u_k\}$。满足 $\lambda_j \ge 0$ 和 $\sum \lambda_j = 1$ 的权重 $\lambda$ 的集合在 $\mathbb{R}^k$ 中有界且闭，因此是紧集。它在连续映射 $\lambda \mapsto \sum \lambda_j u_j$ 下的像 $V$ 也是紧集。$V$ 中任意两点的平均仍属于 $V$，所以 $V$ 是凸集。连续函数 $\lvert \cdot \rvert$ 在 $V$ 上取到最小值。
2. 设 $v = \sum \lambda_j u_j$。最小值不超过任何一个平均，因此 $\min_{u \in U} \langle \alpha, u \rangle \le \sum \lambda_j \langle \alpha, u_j \rangle = \langle \alpha, v \rangle \le \lvert \alpha \rvert \lvert v \rvert = \lvert v \rvert$。对 $\alpha$ 取上确界，即得 $d_T(x, A) \le \lvert v \rvert$ 对所有$v \in V$成立。
3. 由@thm:lsp-projection，闭凸集$V$中离$0$最近的点$v$对所有$u \in V$都满足$\langle 0 - v, u - v \rangle \le 0$。因此$\langle v, u \rangle \ge \lvert v \rvert^2$。点$v$的坐标非负，因为所有模式的坐标都非负。所以可以取$\alpha = v/\lvert v \rvert$，于是$\min_{u \in U} \langle \alpha, u \rangle \ge \lvert v \rvert$。结合第2部分得$d_T(x, A) = \lvert v \rvert$，且$\alpha$取到上确界。当$v = 0$时，第2部分给出$d_T(x, A) \le 0$，而$d_T \ge 0$总是成立。所以两边都等于$0$。
:::

::: solution exr:tcd-exponent
1. $\lambda$的导数是$-\log r - \frac12(1 - \lambda)$，二阶导数是$\frac12 > 0$。导数在$\lambda = 1 + 2\log r$上为$0$。这在$[0, 1]$中对$r \ge e^{-1/2}$成立。对于$r < e^{-1/2}$，导数在$[0, 1]$上为正，因此$\lambda = 0$是最佳选择。
2. 对于$\lambda = 0$，@eq:tcd-exponent左边是$e^{1/4} < 1.285$。右边至少是$2 - e^{-1/2} > 1.39$。
3. 取$\lambda = 1 - 2y$，左边的对数为$\lambda y + \frac14 (2y)^2 = y - 2y^2 + y^2 = y - y^2$。因此命题变为$y - y^2 \le \log(2 - e^{-y})$，也就是$g(y) \ge 0$。令$w = e^{-y} \in (0, 1]$。于是
$$ g'(y) = \frac w{2 - w} - 1 + 2y , \qquad g''(y) = 2 - \frac{2w}{(2 - w)^2} . $$
所以$g(0) = 0$和$g'(0) = 0$。由于$w \le 1 \le (2 - w)^2$，我们有$g'' \ge 0$。所以$g' \ge 0$和$g \ge 0$适用于$y \ge 0$。
:::

::: solution exr:tcd-mean
1. 在$[0, 1]^n$上定义的利普希茨函数有界，因此$Y$可积。由@thm:fub-tonelli得$\lvert \mathbb{E}Y - Mf \rvert \le \mathbb{E}\lvert Y - Mf \rvert = \int_0^\infty \mathbb{P}(\lvert Y - Mf \rvert \ge t) \, dt$，概率至多为$\min(1, 4e^{-t^2/4})$。令$a = 2\sqrt{\log4}$，则$4e^{-a^2/4} = 1$。积到$a$为止的积分是$a$。对于其余部分
$$ \int_a^\infty 4e^{-t^2/4} \, dt \le \int_a^\infty \frac ta \, 4e^{-t^2/4} \, dt = \frac2a \cdot 4e^{-a^2/4} = \frac2a . $$
这个和是$a + \frac2a = 2.355 + 0.849 < 3.21$。
2. 若$e^{-u/2} \ge \frac12$，则$2e^{-u/2} \ge 1$。若$e^{-u/2} < \frac12$，则$4e^{-u} = 4e^{-u/2}e^{-u/2} < 2e^{-u/2}$。由$u = \frac{t^2}4$可得$\mathbb{P}(\lvert Y - Mf \rvert \ge t) \le 2e^{-t^2/8}$。@lem:cms-median-mean的第一部分结合$K^2 = 8$得到均值距离的上界$2e^{-t^2/96}$。
:::

::: solution exr:tcd-eigenvalue
1. 由谱定理（@thm:spectral-real），$\lambda_1 = \max_{\lvert v \rvert = 1} \langle Rv, v \rangle$。固定$v$时，这是矩阵元素的线性函数，因此取最大值得到的函数是凸函数。对于两个矩阵，$\langle Rv, v \rangle \le \langle R'v, v \rangle + \lVert R - R' \rVert$。因此$\lvert \lambda_1(R) - \lambda_1(R') \rvert \le \lVert R - R' \rVert$。由@thm:norm-sigma，其平方至多为$\sum_{i,j} (r_{ij} - r'_{ij})^2 \le 2\sum_{i \le j} (r_{ij} - r'_{ij})^2$，因为每个非对角元素出现两次。
2. 在@thm:tcd-convex的重新缩放形式中，区间的长度为$\ell = 2K$和$L = \sqrt2$。因此$4\ell^2L^2 = 32K^2$。
:::

::: solution exr:tcd-measurable
1. $U(x^{(k)}, A)$是$\{0, 1\}^n$的有限多个子集之一。其中有一个子集对无穷多个$k$成立。取这些$k$。
2. 选择 $y^{(k)} \in A$ 与 $h(x^{(k)}, y^{(k)}) = u$。由于 $A$ 是紧集，我们可以取一个子列使其满足 $y^{(k)} \to y \in A$。若 $u_i = 0$，则对所有 $k$ 都有 $x^{(k)}_i = y^{(k)}_i$，因此 $x_i = y_i$ 且 $h(x, y)_i = 0$。若 $u_i = 1$，则无需证明。
3. 由@prop:tcd-hull，凸包$U$中存在点$v = \sum_j \lambda_ju_j$满足$\lvert v \rvert = d_T(x^{(k)}, A) \le a$，且对所有$k$都相同。对每个$u_j$，取第2部分的点$y_j$。则$\sum_j \lambda_j h(x, y_j)$属于$V(x, A)$。它的坐标介于$0$与$v$的相应坐标之间，所以$d_T(x, A) \le \lvert v \rvert \le a$。因此集合$\{ d_T(\cdot, A) \le a \}$是闭集。当$a < 0$时它是空集，所以$d_T(\cdot, A)$是 Borel 函数。
:::

::: solution exr:tcd-squares
1. 当$p = P$或$p = Q$时等号成立。对于其他$p$，以$P$、$p$、$Q$为顶点的三角形在顶点$p$处的角至少为$90$度，因为$D$在以$P$到$Q$为直径的圆盘内。因此$\langle P - p, Q - p \rangle \le 0$，并且
$$ \lvert P - Q \rvert^2 = \lvert P - p \rvert^2 + \lvert p - Q \rvert^2 - 2 \langle P - p, Q - p \rangle \ge \lvert P - p \rvert^2 + \lvert p - Q \rvert^2 . $$
2. 如果$D$没有点，则从$P$步到$Q$步。若所有点都在同一位置$p$，则使用第1部分。在其他情况下，用从$R$引出的高线切割$D$。得到的两个部分仍是两个直角三角形，且两条边相等。它们的斜边，从$P$到$R$以及从$R$到$Q$，长度均为$c/\sqrt2$。将切痕上的点分配给第一部分。经过有限次切割后，每个三角形都变得非常小，其所有点都集中在一点处，因此可以对这两部分应用该结论。两条路径的总长度至多为$\frac{c^2}2 + \frac{c^2}2 = c^2$。

   现在删去$R$处的停靠点。设$p$是$R$前的停靠点，$q$是它后面的停靠点。它们都在$D$中，因此$\langle p - R, q - R \rangle \ge 0$，因为$D$在$R$处的角为$90$度。所以$\lvert p - q \rvert^2 \le \lvert p - R \rvert^2 + \lvert R - q \rvert^2$，总和不会增大。
3. 沿从$P = (0, 0)$到$Q = (1, 1)$的对角线切开正方形。两个三角形的斜边都是$\sqrt2$。第2部分给出从$P$到$Q$、经过第一个三角形中各点的路径，以及从$Q$到$P$、经过另一个三角形中各点的路径。两条路径的总长度至多为$2 + 2 = 4$。像第2部分那样删去停靠点$P$和$Q$，因为正方形的角是$90$度。当$N \ge 2$时，这就是访问各点的一条路径。当$N = 1$时，唯一的一段长度为$0$。
:::

::: solution exr:tcd-bins
1. 将物品一个接一个地放入当前箱子，当某个物品无法放入时，开启一个新的箱子。设$m$为箱子的数量。两个连续的箱子总重量超过$1$，所以$w \ge \lfloor \frac m2 \rfloor \ge \frac{m - 1}2$，即$m \le 2w + 1$。
2. 采用$y$的最佳装箱方案。每个物品$i$都有一个位置$x_i = y_i$。其余物品按第1部分的方法装箱。它们的总重量为$w = \sum_i x_i \mathbf{1}_{x_i \ne y_i}$，因此最多需要$2w + 1$个新箱子。
3. 函数$B$是博雷尔函数，因为$\{ B \le k \}$是有限个闭集的并，每个闭集对应一种物品分配方式。设$A = \{ B \le a \}$非空，$B(x) \ge a + 1 + t$且$y \in A$。由第2部分得$2\sum_i x_i \mathbf{1}_{x_i \ne y_i} \ge t$。向量$2x$的长度至多为$2b\sqrt n$，且不是$0$。因此$d_T(x, A) \ge \frac t{2b\sqrt n}$，再由@cor:tcd-borel得
$$ \mathbb{P}(B(X) \le a) \, \mathbb{P}(B(X) \ge a + 1 + t) \le e^{-t^2/(16b^2n)} . $$
取$a = M$和$a = M - 1 - t$，再把两部分尾部加起来。
:::

::: solution exr:tcd-tour-mean
1. 设$s_1, \ldots, s_N$为@lem:tcd-squares的行程步骤。则$T(x) \le \sum s_i \le \sqrt N \, \big( \sum s_i^2 \big)^{1/2} \le 2\sqrt N$。
2. 固定$X_i = x$。以$x$为圆心、半径为$r$的圆盘最多覆盖正方形的面积$\pi r^2 \le 1$。因此每个其他点落在圆盘外的概率至少为$1 - \pi r^2$，而这$N - 1$个其他点相互独立。在一次行程中，每个点$X_i$都有一段离开它的路。当$N \ge 2$时，这段路通向另一个编号的点，因此长度至少为$D_i$。对$i$求和得$T(X) \ge \sum_i D_i$。
3. 由@thm:fub-tonelli和第2部分，取$\sqrt\pi \, r = \sin\varphi$，得
$$ \mathbb{E}D_i \ge \int_0^{1/\sqrt\pi} (1 - \pi r^2)^{N-1} \, dr = \frac1{\sqrt\pi} \int_0^{\pi/2} \cos^{2N-1}\varphi \, d\varphi = \frac{J_{2N-1}}{\sqrt\pi} . $$
这些数$J_k$在$k$中递减，因此$J_{2N-1}^2 \ge J_{2N-1}J_{2N} = \frac\pi{4N}$。这得到$\mathbb{E}D_i \ge \frac1{2\sqrt N}$，以及$\mathbb{E} \, T(X) \ge N \cdot \frac1{2\sqrt N} = \frac12 \sqrt N$。

提示由$kJ_k = (k-1)J_{k-2}$（分部积分）得出：乘积$kJ_{k-1}J_k$与$k$无关，且对$k = 1$而言是$J_0J_1 = \frac\pi2$。
:::

::: solution exr:tcd-lower-tail
1. 集合$A = \{ f \le Mf - t \}$用来度量距离。在@eq:tcd-two-levels中，$f$的凸性只用于证明$\{ f \le a \}$的凸性。其余部分只用到$f$是$1$-利普希茨的。因此，若所有集合$\{ f \le a \}$都是凸集，定理仍成立。
2. 函数$f \le 0$在$A$上取值$0$，且$\mathbb{P}(A) > \frac12$，因此$Mf = 0$。由@sec:tcd-opening，当$X$中至少有$\frac n2 + \sqrt n$个1时$f(X) \le -n^{1/4}$成立，且该概率趋于$0.023$。证明需要$\{ f \le -n^{1/4} \}$是凸集。当$n$很大时这不成立，否则界$2e^{-\sqrt n/4}$会成立，而它趋于$0$。因此不能用@lem:tcd-convex-set。
:::

::: solution exr:tcd-banach
1. 当$\lVert \varphi \rVert \le 1$时，有$\varphi(v_i)^2 \le \lVert v_i \rVert^2$，因此$\sigma^2 \le \sum \lVert v_i \rVert^2$。给定$x$和$y$，存在线性泛函$\varphi$，满足$\lVert \varphi \rVert \le 1$和$\varphi\big( \sum (x_i - y_i)v_i \big) = \lVert \sum (x_i - y_i)v_i \rVert$（@thm:hahn-norming）。于是
$$ g(x) - g(y) \le \Big\lVert \sum (x_i - y_i)v_i \Big\rVert = \sum (x_i - y_i)\varphi(v_i) \le \sigma \lvert x - y \rvert . $$
   函数$g$由三角不等式可知是凸函数。将@thm:tcd-convex式以$\ell = 2$和$L = \sigma$进行缩放可得@cor:tcd-banach。
2. 设$\lVert \varphi \rVert \le 1$和$w = (\varphi(v_1), \ldots, \varphi(v_n)) \ne 0$。当$c > 0$足够小时，点$x = cw$在$[-1, 1]^n$内，且$g(x) - g(0) \ge \varphi\big( \sum x_iv_i \big) = c \lvert w \rvert^2 = \lvert w \rvert \lvert x \rvert$。因此任何利普希茨常数都不小于$\lvert w \rvert$，而$\lvert w \rvert$的上确界为$\sigma$。
3. 均值是平方平均意义下的最佳常数，因此
$$ \mathbb{E}Z^2 - (\mathbb{E}Z)^2 \le \mathbb{E}(Z - M)^2 = \int_0^\infty 2t \, \mathbb{P}(\lvert Z - M \rvert \ge t) \, dt \le \int_0^\infty 8t \, e^{-t^2/(16\sigma^2)} \, dt = 64\sigma^2 . $$
:::

::: solution exr:tcd-constant
1. 设$x$有$j \ge np + bs_n$个1，设$m$是满足$m \le np - as_n$的最大整数。当$n$很大时，$m \ge 0$。由@eq:tcd-levels得$d_T(x, A) = \frac{j-m}{\sqrt j} = \sqrt j - \frac m{\sqrt j}$。它随$j$增大而增大，随$m$增大而减小。因此它至少等于$j = np + bs_n$且$m = np - as_n$时的值，即$\frac{(a+b)s_n}{\sqrt{np + bs_n}}$。
2. 由@thm:clt，$\mathbb{P}(A) \to \Phi(-a)$。此外，至少$np + bs_n$的概率趋于$\Phi(-b)$。并且$\frac{s_n^2}{np + bs_n} \to 1 - p$。均值至少是第1部分中那些点的贡献。取极限时，这部分至少为$\Phi(-b) \, e^{\kappa(1-p)(a+b)^2}$。
3. 对于$a \ge 0$我们有$\Phi(-a) \ge \int_a^{a+1} \frac1{\sqrt{2\pi}} e^{-u^2/2} \, du \ge \frac1{\sqrt{2\pi}} e^{-(a+1)^2/2}$，而对于$b$也是如此。因此，第2部分下界的对数至少为$\kappa'(a + b)^2 - \frac{a^2 + b^2}2 - (a + b) - 1 - \log(2\pi)$。借助$b = \frac{2\kappa'a}{1 - 2\kappa'}$我们得到$a + b = \frac a{1 - 2\kappa'}$。包含平方项的部分是
$$ a^2 \Big( \frac{\kappa' - 2\kappa'^2}{(1 - 2\kappa')^2} - \frac12 \Big) = a^2 \Big( \frac{\kappa'}{1 - 2\kappa'} - \frac12 \Big) = \frac{(4\kappa' - 1) \, a^2}{2(1 - 2\kappa')} . $$
当$\frac14 < \kappa' < \frac12$时它为正，且按$a^2$的量级增长，因此当$a \to \infty$时下界趋于无穷。先让$a$很大，再让$n$很大，就得到$\mathbb{P}(A) \, \mathbb{E} \, e^{\kappa d_T(X, A)^2} > 1$。
:::

::: solution exr:tcd-passage
1. 直线路径有 $n$ 条边，所以 $T_n \le n$。边数超过 $n/\delta$ 的路径，其时耗高于 $n$。因此只需考虑边数不超过 $n/\delta$ 的路径。这样的路径只有有限多条，最短时耗在其中一条上取得。这些路径的边都落在一个有限的盒内。
2. 取 $S$ 为此盒各边对应区间 $[\delta, 1]$ 的乘积。函数 $T_n$ 在此连续，因为它是有限多个和的最小值。令 $x, y \in S$。对于取值 $y$，路径 $\pi(x)$ 的时耗至多为 $T_n(x) + \sum_{k \in \pi(x)} \mathbf{1}_{x_k \ne y_k}$，因为任何时耗都至多为 $1$。所以 $T_n(y) \le T_n(x) + \sum_k \alpha_k(x) \mathbf{1}_{x_k \ne y_k}$，而这正是对 $f = -T_n$ 的 @eq:tcd-weights。路径 $\pi(x)$ 不重复使用任何边，因为去掉一个回路至少能节省 $\delta$。所以 $\lvert \alpha(x) \rvert^2$ 是 $\pi(x)$ 的边数，因此 $\sigma^2 = \frac n\delta$。现在用 @thm:tcd-weights，再加上尾项。

没有假设 $X_k \ge \delta$ 时，就需要对最佳路径的边数给出上界。哈里·凯斯滕有这样的上界，他用鞅对 $T_n$ 的波动给出了上界 [@kesten1993]。
:::

::: solution exr:tcd-random-set
1. 对于 `TestRandomSets` 中的集合，结果如下

| $A$ 中的点 | $\mathbb{P}(A)$ | 乘积 | 最大的 $d_T$ | 最大的 $d_H$ | $\frac1{10}$ 时的乘积 |
| --- | --- | --- | --- | --- | --- |
| $10$ | $0.010$ | $0.014$ | $1.66$ | $5$ | $0.051$ |
| $50$ | $0.049$ | $0.057$ | $1.16$ | $3$ | $0.003$ |
| $100$ | $0.098$ | $0.108$ | $0.95$ | $3$ | $0.384$ |
| $300$ | $0.293$ | $0.305$ | $0.69$ | $2$ | $0.141$ |

2. 乘积位于第三列和最后一列。对于概率为 $\frac1{10}$ 的比特，点 $0$ 的概率为 $0.349$。只有含 $100$ 个点的那个集合包含它。
3. 所有乘积都小于 $1$，这与定理的结论一致。对于均匀分布，只要 $A$ 不太小，乘积就接近 $\mathbb{P}(A)$。所以对这些集合来说，该不等式的估计很不紧。
:::

::: solution exr:tcd-lean-patterns
比特的平方就是它本身，因此这个和统计的就是 $x$ 与 $y$ 取值不同的坐标个数。第二条结论就是柯西-施瓦茨不等式。

```lean
theorem pattern_sq {n : ℕ} {β : Type*} [DecidableEq β] (x y : Fin n → β) :
    ∑ i, (if x i ≠ y i then (1 : ℝ) else 0) ^ 2 = hammingDist x y := by
  simp [hammingDist, Finset.card_filter, ite_pow]

example {n : ℕ} {β : Type*} [DecidableEq β] (x y : Fin n → β) (α : Fin n → ℝ)
    (h : ∑ i, α i ^ 2 = 1) :
    (∑ i, α i * if x i ≠ y i then (1 : ℝ) else 0) ^ 2 ≤ hammingDist x y := by
  have hc := Finset.sum_mul_sq_le_sq_mul_sq Finset.univ α
    (fun i => if x i ≠ y i then (1 : ℝ) else 0)
  rw [h, one_mul, pattern_sq] at hc
  exact hc
```
:::
