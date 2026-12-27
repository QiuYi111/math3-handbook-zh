---
title: 缩小边界
---

$D1_E$知道$E$的边界在哪里。边界在哪些点上有方向？@fig:fper-reduced展示了集合边界的三个点以及每个点附近的一个小圆盘。我们在每个圆盘内取外法向量的平均值。如果法向量几乎一致，其平均值的长度近似为$1$。如果它们不一致，则部分法向量会相互抵消。

::: figure fig:fper-reduced {fig=n20-fper-reduced width=0.95}
小圆盘分别位于光滑点、角点$90°$处和尖点$\{ |y| < x^2, \ x > 0 \}$处。箭头表示圆盘内边界上外法向量的平均值。当圆盘很小时，该箭头的长度分别趋近于$1$、$\frac{\sqrt2}{2}$和$0$。
:::

本节中$E$在开集$U$内具有局部有限周长。

::: definition def:fper-reduced-boundary (缩小边界)
$E$在$U$中的**约化边界** $\partial^*E$是由所有满足$|D1_E|(\overline{B}(x, r)) > 0$的$x \in U$组成的集合，其中对任意足够小的$r > 0$都成立，且该极限……
$$ \nu_E(x) = \lim_{r \to 0} \frac{-D1_E(\overline{B}(x, r))}{|D1_E|(\overline{B}(x, r))} $$ {#eq:fper-normal-limit}
存在且长度为$1$。向量$\nu_E(x)$是$E$在$x$处的*外法向量*。
:::

我们已有来自极坐标形式的函数$\nu_E$，该函数仅在$|D1_E|$上几乎处处有定义。下一个结论说明两者在那里一致。从现在起，@eq:fper-normal-limit确定了$\nu_E$在$\partial^*E$上的取值。

::: proposition prop:fper-reduced-full (几乎每一个点)
集合$\partial^*E$是博雷尔集，$\nu_E \colon \partial^*E \to S^{n-1}$是博雷尔函数。我们有$|D1_E|(U \setminus \partial^*E) = 0$，而@eq:fper-normal-limit给出了在$|D1_E|$几乎每一个点处的极坐标形式函数。对每个$x \in \partial^*E$
$$ \lim_{r \to 0} \frac{1}{|D1_E|(\overline{B}(x, r))} \int_{\overline{B}(x, r)} |\nu_E(y) - \nu_E(x)|^2 \, d|D1_E|(y) = 0 . $$ {#eq:fper-excess}
:::

::: proof
设 $\nu$ 为极坐标形式的函数。由 @cor:hcov-lebesgue-points 和 $|D1_E|$ 几乎处处成立，$x$ 是 $\nu$ 的勒贝格点。在这样的点上，@eq:fper-normal-limit 中的商等于 $\nu$ 在 $\overline{B}(x, r)$ 上的平均值，并趋于 $\nu(x)$，其长度为 $1$。这证明了第二句话。

*博雷尔集。* 设$\mu$是$U$上的拉东测度。对固定的$r$，函数$x \mapsto \mu(\overline{B}(x, r))$在$\overline{B}(x, r) \subset U$处是上半连续的：若$x_j \to x$，则位于无穷多个球$\overline{B}(x_j, r)$中的点都属于$\overline{B}(x, r)$。集合$D1_E$的分布导数（的分量）是两个拉东测度之差。因此，对每个$r$，@eq:fper-normal-limit中的商是$x$的博雷尔函数。作为$r$的函数，它右连续。所以，$r \to 0$的极限存在当且仅当$r$为有理数时极限存在，且两者相同。因此，极限存在的点集是博雷尔集，该极限是博雷尔函数。

*最后一个公式。* 我们有 $|\nu(y) - \nu_E(x)|^2 = 2 - 2 \nu(y) \cdot \nu_E(x)$。对 $\overline{B}(x, r)$取平均。右边趋近于 $2 - 2|\nu_E(x)|^2 = 0$。
:::

::: example ex:fper-corner (角点与尖点)
一个正方形。设 $Q = (0, 1)^2$。在一条边内部，法向量恒定，因此这些点属于 $\partial^*Q$。在角落的一个小圆盘内 $0$，边界由两段等长的部分组成，法向量分别为 $(-1, 0)$ 和 $(0, -1)$。平均值为 $(-\frac12, -\frac12)$。其长度为 $\frac{\sqrt2}{2} = 0.7071$，对每个小 $r$ 都成立，所以 $0 \notin \partial^*Q$。简化边界是去掉四个角后的边界。

一个尖点。设 $E = \{ (x, y) : 0 < x < 1, \ |y| < x^2 \}$。在点 $(x, \pm x^2)$处，外法向量为 $\frac{(-2x, \pm 1)}{\sqrt{1 + 4x^2}}$，长度元素为 $\sqrt{1 + 4x^2} \, dx$。边界在 $\overline{B}(0, r)$的部分由 $0 \le x \le \rho$给出，其中有一个数 $\rho \le r$。因此，法向量的平均值为
$$ \frac{\int_0^\rho (-4x, 0) \, dx}{2 \int_0^\rho \sqrt{1 + 4x^2} \, dx} , \qquad \text{with the length at most } \frac{2\rho^2}{2\rho} = \rho \to 0 . $$
两旁的法向量几乎相反。所有角点和尖点都是拓扑边界上被简化边界排除的点。
:::

## 用球切割

我们想将小球内的$E$的周长与$E$在那里测得的值进行比较。为此，我们将$E$与球相截。新集合在球内的边界保持不变，并增加了一部分球面。

::: lemma lem:fper-cut ($E \cap B(x, r)$的周长)
设$n \ge 2$，$\overline{B}(x, R) \subset U$，且$E$为一个贝塞尔集。对几乎每一个$r \in (0, R)$，对所有$X \in C^1(U; \mathbb{R}^n)$均有成立，且满足$B_r = B(x, r)$：
$$ \int_{E \cap B_r} \operatorname{div} X \, dy = \int_{B_r} X \cdot \nu_E \, d|D1_E| + \int_{E \cap \partial B_r} X \cdot \frac{y - x}{r} \, d\mathcal{H}^{n-1}(y) . $$ {#eq:fper-cut}
对于这些$r$，我们有$P(E \cap B_r) = P(E; B_r) + \mathcal{H}^{n-1}(E \cap \partial B_r)$。
:::

::: proof
设 $x = 0$。对于在 $\overline{B}(0, R)$ 上定义的连续场 $X$ 和 $0 < \rho < R$，令 $G_X(\rho) = \int_{E \cap \partial B_\rho} X \cdot \frac y\rho \, d\mathcal{H}^{n-1}$。由 @cor:arco-coarea-change 及函数 $|y|$，可知这是关于 $\rho$ 的可测且有界的函数。

*半径的零集。* 设$\mathcal{P}$为各分量是有理系数多项式的场构成的可数集。我们取这样的半径$r$，使得
$$ \lim_{\delta \to 0} \frac1\delta \int_{r - \delta}^r G_X(\rho) \, d\rho = G_X(r) $$ {#eq:fper-good-radius}
对所有$X \in \mathcal{P}$成立。由@thm:ldiff-lebesgue-differentiation可知，几乎所有的$r$都具有这一性质。根据Stone和Weierstrass定理（@thm:sw-stone-weierstrass），每个定义在$\overline{B}(0, R)$上的连续场都是$\mathcal{P}$场的均匀极限。由于$|G_X - G_Y| \le n \omega_n R^{n-1} \sup |X - Y|$，因此对于这些$r$上的所有连续$X$，@eq:fper-good-radius成立。

*公式。* 设$\eta_\delta(y) = 1$在$|y| \le r - \delta$时成立，$\eta_\delta(y) = 0$在$|y| \ge r$时成立，并且在$|y|$上呈线性。场$\eta_\delta X$在$U$中满足利普希茨条件且具有紧支集。因此，利用@eq:fper-normal和极坐标可得
$$ \int_E \eta_\delta \operatorname{div} X \, dy - \frac1\delta \int_{r - \delta}^r G_X(\rho) \, d\rho = \int \eta_\delta \, X \cdot \nu_E \, d|D1_E| . $$
设 $\delta \to 0$。则 $\eta_\delta \to 1_{B_r}$在每一点成立，且 @eq:fper-cut由控制收敛定理得出。

所以$-D1_{E \cap B_r}$是测度$\nu_E |D1_E| \llcorner B_r$与测度$\frac yr \mathcal{H}^{n-1} \llcorner (E \cap \partial B_r)$的和。它们定义在不相交的集合上，因此总变差相加。
:::

如果我们在一个零测集上改变$E$，那么对于几乎每一个$r$，$\mathcal{H}^{n-1}(E \cap \partial B_r)$不会改变，由极坐标可得。

::: lemma lem:fper-density (密度界限)
设 $n \ge 2$。存在一个仅依赖于 $n$的常数 $c > 0$，具有如下性质：对每个 $x \in \partial^*E$，存在一个 $r_0 > 0$，使得对所有 $r \in (0, r_0)$成立。
$$ |E \cap B(x, r)| \ge c \, r^n , \qquad |B(x, r) \setminus E| \ge c \, r^n , $$ {#eq:fper-volume-density}
$$ c \, r^{n-1} \le P(E; B(x, r)) \le 2 n \omega_n \, r^{n-1} . $$ {#eq:fper-area-density}
:::

::: proof
设$B_r = B(x, r)$、$\nu = \nu_E(x)$和$m(r) = |E \cap B_r|$。由@eq:fper-normal-limit知，存在$r_0$使得$B_{r_0} \Subset U$且
$$ -\nu \cdot D1_E(\overline{B_r}) \ge \tfrac12 |D1_E|(\overline{B_r}) \qquad \text{for } 0 < r < r_0 . $$ {#eq:fper-half}

*上界。*测度$|D1_E|(\partial B_r)$对所有$r$（至多可数个例外）都等于$0$。设$r < r_0$为这样的半径：它同时使@lem:fper-cut成立。对常数场$X = \nu$使用@eq:fper-cut，其散度为$0$。由@eq:fper-half
$$ \tfrac12 P(E; B_r) \le \int_{B_r} \nu \cdot \nu_E \, d|D1_E| = - \int_{E \cap \partial B_r} \nu \cdot \frac{y - x}{r} \, d\mathcal{H}^{n-1} \le \mathcal{H}^{n-1}(E \cap \partial B_r) . $$ {#eq:fper-sphere-bound}
右边至多为$n \omega_n r^{n-1}$。这对几乎每个$r$给出了@eq:fper-area-density中的上界。两边作为$r$的函数都是左连续的，所以它对每个$r < r_0$都成立。

*体积。*由极坐标公式，对几乎每个$r$，$m$关于$m'(r) = \mathcal{H}^{n-1}(E \cap \partial B_r)$绝对连续。由@lem:fper-cut和@eq:fper-sphere-bound得$P(E \cap B_r) \le 3 m'(r)$。关于$E \cap B_r$的不等式@eq:fper-isoperimetric给出
$$ m(r)^{(n-1)/n} \le \frac{3}{2 \sqrt n} \, m'(r) \qquad \text{for almost every } r \in (0, r_0) . $$ {#eq:fper-ode}
此外，对每个$r > 0$都有$m(r) > 0$，否则$D1_E = 0$会在$B_r$中成立。所以$m^{1/n}$在$(0, r_0)$的每个紧子区间上绝对连续，且导数$\frac1n m^{1/n - 1} m' \ge \frac{2}{3 \sqrt n}$。从$0$积分，得$m(r) \ge \big( \frac{2r}{3 \sqrt n} \big)^n$。

集合$U \setminus E$在$x$处有法向量$-\nu$，且$x \in \partial^*(U \setminus E)$。所以同样的界对$|B_r \setminus E|$成立。

*下界。* 由 @thm:fper-relative $C(n) P(E; B_r) \ge \big( \frac{2r}{3 \sqrt n} \big)^{n-1}$。
:::

半径$r_0$依赖于点。取带@ex:fper-corner尖点的集合$E$，及其边界点$x = (d, d^2)$，其中$d > 0$很小。对$r \le d$有$|E \cap B(x, r)| \le 2r \cdot 2 (d + r)^2 \le 16 d^2 r$。当$r > \frac{16 d^2}{c}$时，它小于$c \, r^2$。所以$r_0$至多为$\frac{16 d^2}{c}$，远小于到尖点的距离$d$。在尖点$0$本身处有$|E \cap B(0, r)| \le \frac23 r^3$，且没有$r_0 > 0$满足要求。

由@prop:fper-line，当$n = 1$时，$\partial^*E$中的一点是$E$的某个区间的端点。在该点有$|E \cap B(x, r)| = r$，且对小的$r$有$P(E; B(x, r)) = 1$。

::: check chk:fper-reduced
1. 求内角为$\beta$的多边形顶点处的平均法向量长度。
2. 满足$|E \Delta B(x, 1)| = 0$的点$x$在约化边界上吗？
3. @lem:fper-density的证明在哪里用到了$x$位于约化边界（而不只是在$|D1_E|$的支集内）这一事实？
:::
