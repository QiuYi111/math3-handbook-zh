---
title: 导数
---

## 梯度估计

调和函数是它各值的平均值。如果我们稍微移动球，平均值只会有很小的变化。这就用函数的大小来估计导数。

::: proposition prop:plp-gradient (导数的估计) {lean="none: needs the mean value property for harmonic functions on balls of R^n, which Mathlib has only in the plane"}
设$u$在$U$上调和，并设$\bar B(x, r) \subseteq U$。

1. $\displaystyle |\nabla u(x)| \le \frac{2 \omega_{n-1}}{\omega_n r} \max_{\partial B(x, r)} |u| \le \frac{n}{r} \max_{\partial B(x, r)} |u|$.
2. 对每个满足$|\alpha| = k \ge 1$的多重指标$\alpha$，
$$ |D^\alpha u(x)| \le \Big( \frac{nk}{r} \Big)^k \max_{\bar B(x, r)} |u| . $$ {#eq:plp-derivative-bound}
:::

::: proof
*第一部分.* 设$e$为单位向量，设$h > 0$足够小，使得$\bar B(x, r + h) \subseteq U$成立。令$M_h$为$|u|$在$\bar B(x, r + h)$上的最大值。定义$B = B(x, r)$和$B' = B(x + he, r)$。在两个球上应用平均值性质，
$$ u(x + he) - u(x) = \frac{1}{\omega_n r^n} \Big( \int_{B' \setminus B} u \, dy - \int_{B \setminus B'} u \, dy \Big) , $$
因为$B \cap B'$这部分抵消了。平行于$e$的直线与$B$相交于一个区间，与$B'$相交于同一区间平移$h$后的区间。因此它与$B' \setminus B$的交集长度至多为$h$。与$B$相交的直线组成一个维度为$n - 1$、半径为$r$的球。因此$B' \setminus B$的体积至多为$h \omega_{n-1} r^{n-1}$，对$B \setminus B'$也成立。所以
$$ \frac{|u(x + he) - u(x)|}{h} \le \frac{2 \omega_{n-1} r^{n-1}}{\omega_n r^n} \, M_h = \frac{2 \omega_{n-1}}{\omega_n r} \, M_h . $$
设$h \to 0$。由一致连续性，$M_h$趋于$|u|$在$\bar B(x, r)$上的最大值。由@thm:plp-strong-maximum的第2部分，对$u$和$-u$，这是$\partial B(x, r)$上的最大值。因此第一个估计对$|e \cdot \nabla u(x)|$成立。如果$\nabla u(x) \ne 0$，取$e = \nabla u(x)/|\nabla u(x)|$。

对于第二个估计，我们需要$2\omega_{n-1} \le n\omega_n$。单位球包含由满足$y \in \mathbb{R}^{n-1}$和$|y| < 1 - |t|$的点$(y, t)$组成的双锥。其体积为$\omega_{n-1} \int_{-1}^1 (1 - |t|)^{n-1} \, dt = \frac{2 \omega_{n-1}}{n}$。

*第二部分.* 我们对 $k$ 进行归纳。对于 $k = 1$，它由第一部分得出。设 $k \ge 2$，并将 $D^\alpha u = \partial_i (D^\beta u)$ 写成 $|\beta| = k - 1$ 的形式。函数 $D^\beta u$ 由 @cor:plp-smooth 得到是调和的。设 $M = \max_{\bar B(x, r)} |u|$。第一部分在半径为 $\frac{r}{k}$ 的球上的结论给出
$$ |D^\alpha u(x)| \le \frac{nk}{r} \max_{\bar B(x, r/k)} |D^\beta u| . $$
对$y \in \bar B(x, \frac{r}{k})$，以$y$为球心、半径为$\frac{(k-1) r}{k}$的闭球包含在$\bar B(x, r)$中。对这个球用归纳假设，
$$ |D^\beta u(y)| \le \Big( \frac{n(k - 1) k}{(k - 1) r} \Big)^{k-1} M = \Big( \frac{nk}{r} \Big)^{k-1} M . $$
这两个估计的乘积是@eq:plp-derivative-bound。
:::

第一个常数在平面内是$\frac{4}{\pi} \cdot \frac1r$，在$\mathbb{R}^3$中是$\frac32 \cdot \frac1r$。@exr:plp-gradient用散度定理证明了估计$\frac{n}{r}$。

::: example ex:plp-gradient-numbers (温度梯度)
在没有热源的物体中，所有温度都在$0$到$100$摄氏度之间。在距表面$2$厘米处，梯度最大能有多大？对$u - 50$应用第1部分，它的最大值至多为$50$。对于$n = 3$和每个$r < 2$，梯度至多为$\frac{3}{2r} \cdot 50$。所以梯度至多为$37.5$摄氏度每厘米。
:::

## 解析性

::: proposition prop:plp-analytic (调和函数是解析的) {lean="none: this library has only the case of the plane, not that of `ℝⁿ`"}
设$u$在$U$上调和，并设$\bar B(x_0, r) \subseteq U$。则对$|h| < \frac{r}{2 e n^{3/2}}$，$u$在$x_0$处的泰勒级数绝对收敛，且
$$ u(x_0 + h) = \sum_\alpha \frac{D^\alpha u(x_0)}{\alpha!} \, h^\alpha . $$ {#eq:plp-taylor}
:::

::: proof
设$M = \max_{\bar B(x_0, r)} |u|$，$s = \frac{r}{2}$。则$|h| < s$。对于从$x_0$到$x_0 + h$的线段上的每个点$y$，球$\bar B(y, s)$包含在$\bar B(x_0, r)$中。由@eq:plp-derivative-bound和二项式定理，
$$ \sum_{|\alpha| = k} \frac{|D^\alpha u(y)|}{\alpha!} \, |h^\alpha| \le M \Big( \frac{nk}{s} \Big)^k \sum_{|\alpha| = k} \frac{|h^\alpha|}{\alpha!} = M \Big( \frac{nk}{s} \Big)^k \frac{(|h_1| + \dots + |h_n|)^k}{k!} . $$
这里$|h_1| + \dots + |h_n| \le \sqrt n \, |h|$，且$\frac{k^k}{k!} \le e^k$，因为$\frac{k^k}{k!}$是$e^k$的级数中的一项。所以左边至多为$M q^k$，其中
$$ q = \frac{e n^{3/2} |h|}{s} = \frac{2 e n^{3/2} |h|}{r} < 1 . $$
取$y = x_0$时，这说明该级数绝对收敛。由泰勒公式（@thm:taylor-higher-order-rn的第1部分），$u(x_0 + h)$与含$|\alpha| < k$的各项之差是同样形式的和，其中某些$y$在线段上。它至多为$M q^k$，而它趋于$0$。
:::

因此，如果调和函数在连通集$U$上，且在某个小球上为$0$，则它在整个$U$上为$0$。为说明这一点，设$E$是$U$中所有使所有$D^\alpha u$都等于$0$的点组成的集合。它在$U$中是闭的。由@eq:plp-taylor，它是开的。它不是空的，所以$E = U$。

## 刘维尔定理

::: corollary cor:plp-liouville (刘维尔定理) {lean="none: this library has only the case of the plane, not that of `ℝⁿ`"}
设$u$在整个$\mathbb{R}^n$上调和的。

1. 如果$u$有界，那么$u$是常数。
2. 如果存在$C$和整数$k \ge 0$，使得对所有$x$都有$|u(x)| \le C(1 + |x|)^k$，那么$u$是次数至多为$k$的多项式。
:::

::: proof
设 $|u| \le M$。由 @prop:plp-gradient知，$|\nabla u(x)| \le \frac{nM}{r}$对每个 $r > 0$成立。设 $r \to \infty$。则 $\nabla u = 0$，且由 @prop:zero-derivative-constant-rn知 $u$为常数。第二部分以相同方式使用阶数为 $k + 1$的导数，而 @exr:plp-polynomial要求此内容。
:::

多项式$x_1^2 - x_2^2$表明，第2部分对$k = 2$是紧的。一侧的界已足以支持第1部分（@exr:plp-positive）。

## 极限

::: proposition prop:plp-limits (调和函数的极限) {lean="none: Mathlib has no theorem that a locally uniform limit of harmonic functions on R^n is harmonic"}
设$u_1, u_2, \dots$在$U$上是调和的，且$u_k \to u$在$U$的每个紧子集上一致成立。则$u$在$U$上是调和的，且对每个$\alpha$，$D^\alpha u_k \to D^\alpha u$在$U$的每个紧子集上一致成立。
:::

::: proof
极限$u$是连续的。对于$\bar B(x, r) \subseteq U$，函数在球面上一致收敛，因此$M_{u_k}(x, r) \to M_u(x, r)$。由于$M_{u_k}(x, r) = u_k(x) \to u(x)$，我们得到$u(x) = M_u(x, r)$。由@thm:plp-converse可知，$u$是调和的。

设$K \subset U$为紧集。选取$r > 0$，使得到$K$的距离不超过$r$的所有点构成的集合$K_r$包含于$U$。该集合是紧的。对$x \in K$和$|\alpha| = m \ge 1$，调和函数$u_k - u$的界@eq:plp-derivative-bound给出
$$ |D^\alpha u_k(x) - D^\alpha u(x)| \le \Big( \frac{nm}{r} \Big)^m \max_{K_r} |u_k - u| \longrightarrow 0 . $$
:::

对一般函数，这是错误的：$\frac1k \sin(kx) \to 0$在$\mathbb{R}$上一致收敛，但导数$\cos(kx)$不收敛。

::: check chk:plp-derivatives
1. 设$u$在$B(0, 1) \subset \mathbb{R}^2$上是调和的，且$|u| \le 1$。估计$|\nabla u(0)|$，并与$u = x_1$比较。
2. 在$\mathbb{R}^n$上是否为调和函数且具有$|u(x)| \le 5 + \sqrt{|x|}$常数？
3. 设$u$在$\mathbb{R}^2$上调和，且在$x_1^2 + x_2^2 < 1$上$0$。那么$u(7, 7)$是什么？
:::
