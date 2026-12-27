---
title: 马斯兰德定理
---

我们能否在直线上找到对应于$s = \log 2/\log 3$的$s$-均匀测度？如果它的支撑集$S$不是整条直线，那么$S$包含某个间隙的端点$y$。在$y$处作放大，得到一个从$0$开始的半直线上的$s$-均匀测度。现在$0$是一个点，其支撑集中的邻近点都在同一侧。我们将会看到这是不可能的。在$\mathbb{R}^n$中，超平面代替了点$0$，每做一步就去掉一维。

## 均匀测度的放大

::: lemma lem:mdns-uniform-blow-up (放大后仍保持均匀)
设$\nu$在$\mathbb{R}^n$上是$s$-均匀的，常数为$c$，且$s > 0$。设$y \in \operatorname{supp} \nu$和$\varrho_j \to 0$。则$\nu_j = \varrho_j^{-s} \nu_{y,\varrho_j}$的一个子列弱*收敛到测度$\tau$，该测度是$s$-均匀的，常数仍为$c$，且$0 \in \operatorname{supp} \tau$。对每个$w \in \operatorname{supp} \tau$，存在点$w_j \in \operatorname{supp} \nu$，沿此子列有$\frac{w_j - y}{\varrho_j} \to w$。
:::

::: proof
由@eq:mdns-blow-up-rules，每个$\nu_j$都是$s$-均匀的，常数为$c$，且其支撑集包含$0$。因此$\nu_j(\overline{B}(0, R)) = c R^s$对所有$R$成立，且有一个子列收敛到某个$\tau$。由@prop:hcov-weak-limits得$\tau(\overline{B}(0, R)) \ge c R^s$，故$\tau \ne 0$且$0 \in \operatorname{supp} \tau$。

设$w \in \operatorname{supp} \tau$和$\delta > 0$。则$\liminf_j \nu_j(B(w, \delta)) \ge \tau(B(w, \delta)) > 0$。因此当$j$足够大时，$\nu_j$的支撑集与$B(w, \delta)$相交，且存在$z_j \in \operatorname{supp} \nu_j$满足$z_j \to w$。点$w_j = y + \varrho_j z_j$在$\operatorname{supp} \nu$中。由$\delta_j = |z_j - w|$和$\varrho > 0$得到
$$ \tau(B(w, \varrho)) \le \liminf_j c \, (\varrho + \delta_j)^s = c \varrho^s , \qquad \tau(\overline{B}(w, \varrho)) \ge \limsup_j c \, (\varrho - \delta_j)^s = c \varrho^s . $$
对半径$\varrho' > \varrho$的第一个界给出$\tau(\overline{B}(w, \varrho)) \le c \varrho^s$。
:::

## 质心

设$\nu$是$s$-均匀的，常数为$c$，且设$0 \in \operatorname{supp} \nu$。$\nu$在半径为$r$的球内的*质心*是
$$ b(r) = \frac{1}{c r^s} \int_{\overline{B}(0, r)} z \, d\nu(z) . $$ {#eq:mdns-center}
若$\nu$位于过$0$的超平面的一侧，则$b(r)$指向这一侧，如@fig:mdns-center所示。均匀性给出$b(r) \cdot y$对支撑集的点$y$的界。

::: figure fig:mdns-center {fig=n20-mdns-center width=0.9}
(a) 直线一侧的测度，其质心为$b(r)$。(b) @lem:mdns-half-space的证明中的两个球。球壳位于半径为$r - |y|$的较小球之外。
:::

::: lemma lem:mdns-half-space (单侧均匀测度)
设$\nu$在$\mathbb{R}^n$上是$s$-均匀的，常数为$c$，且$s > 0$和$0 \in \operatorname{supp} \nu$。

1. 对每一个$y \in \operatorname{supp} \nu$和每一个$r \ge |y|$
$$ |2 \, b(r) \cdot y| \le 5 \max(1, s) \, |y|^2 . $$ {#eq:mdns-center-bound}
2. 设$e$为一个单位向量，满足对所有$z \in \operatorname{supp} \nu$有$z \cdot e \ge 0$。则每一个$\tau \in \operatorname{Tan}(\nu, 0)$的支撑都在超平面$e^\perp = \{ z : z \cdot e = 0 \}$内。
:::

::: proof
*第1部分。* 设$h = |y|$和$0 < h \le r$。对$x \in \operatorname{supp} \nu$，分层公式（@prop:fub-layer-cake）表明
$$ \int_{\overline{B}(x, r)} (r^2 - |z - x|^2) \, d\nu(z) = \int_0^r 2t \, \nu(\overline{B}(x, t)) \, dt $$
对所有$x$都是同一个数。设$B = \overline{B}(0, r)$、$B' = \overline{B}(y, r)$和$g(z) = r^2 - |z - y|^2 = (r^2 - |z|^2) + 2 z \cdot y - h^2$。将$g$在$B$上积分。第一项给出的数与$g$在$B'$上积分得到的数相同。所以
$$ 2 c r^s \, b(r) \cdot y = h^2 c r^s + \int_{B \setminus B'} g \, d\nu - \int_{B' \setminus B} g \, d\nu . $$
在$B \setminus B'$中我们有$g < 0$，在$B' \setminus B$中我们有$g \ge 0$。因此右边至多为$h^2 c r^s$。

下面估计两个积分，以得到下界。在$B \setminus B'$中有$r < |z - y| \le r + h$，所以$|g| \le h(2r + h) \le 3rh$。在$B' \setminus B$中有$|z - y| \ge |z| - h > r - h$，所以$0 \le g \le r^2 - (r - h)^2 \le 2rh$。集合$B \cap B'$包含以$0$和$y$为中心、半径为$r - h$的球。因此每个壳层的质量至多为
$$ c \, \big( r^s - (r - h)^s \big) \le c \max(1, s) \, r^{s-1} h . $$
对$s \ge 1$，这是中值定理；对$s < 1$，由$(1 - u)^s \ge 1 - u$取$u = h/r$可得。两个积分的绝对值之和至多为$5 c \max(1, s) \, r^s h^2$。除以$c r^s$后，下界为$h^2 - 5 \max(1, s) h^2$。这就证明了第1部分。对$y = 0$，两边都等于$0$。

*第二部分。* 由@prop:mdns-tangent-exists和@lem:mdns-uniform-blow-up可知，$\tau$是一个测度列$\nu_j = \varrho_j^{-s} \nu_{0,\varrho_j}$的极限的倍数，该测度列关于$s$是均匀的，常数为$c$。常数因子不改变支撑集，所以令$\tau$为这个极限。令$w \in \operatorname{supp} \tau$，并取$w_j \in \operatorname{supp} \nu$，使$w_j/\varrho_j \to w$。固定$r > 0$。当$j$充分大时，由第一部分得$|2 \, b(r) \cdot w_j| \le 5 \max(1, s) |w_j|^2$。两边除以$\varrho_j$，再令$j \to \infty$。右边趋于$0$，所以
$$ b(r) \cdot w = 0 \qquad \text{for all } w \in \operatorname{supp} \tau \text{ and all } r > 0 . $$ {#eq:mdns-center-orthogonal}

设$b_\tau(r)$为$\tau$的质心。代入$z = \varrho_j w$得
$$ \frac{b(\varrho_j r)}{\varrho_j} = \frac{1}{c r^s} \int_{\overline{B}(0, r)} w \, d\nu_j(w) \to b_\tau(r) . $$
为取极限，注意$\tau(\overline{B}(0, t)) = c t^s$关于$t$连续，所以以$0$为球心的球是$\tau$的零测集。对测度$f \, \nu_j$应用@prop:hcov-weak-limits，其中$f$是$w$的某个坐标的正部或负部。由@eq:mdns-center-orthogonal，把$\varrho_j r$换成$r$后，也有$b_\tau(r) \cdot w = 0$对所有$w \in \operatorname{supp} \tau$成立。对它在$\overline{B}(0, r)$上关于$\tau$积分，得$|b_\tau(r)|^2 = 0$，所以$\int_{\overline{B}(0, r)} w \cdot e \, d\tau(w) = 0$对所有$r > 0$成立。$\tau$的支撑集包含在闭半空间$\{ w \cdot e \ge 0 \}$中，因为其中的点都是$w_j/\varrho_j$的极限点。所以，对$\tau$-几乎处处的$w$，有$w \cdot e = 0$；再由支撑集上的连续性得出。
:::

## 定理

::: theorem thm:mdns-marstrand (马尔斯坦德定理)
设$s > 0$，并设$\mu$是$\mathbb{R}^n$上的 Radon 测度，其中$n \ge 1$。假设密度$\Theta^s(\mu, x)$存在，并且对$\mu$的一个正测度子集中的每个$x$，都有$0 < \Theta^s(\mu, x) < \infty$。那么$s$是整数，且$1 \le s \le n$。
:::

这就是**马斯特兰密度定理**。

::: proof
由@prop:mdns-uniform可知，存在一点$a$，使得$\mu$的所有切测度都是$s$-均匀的；再由@prop:mdns-tangent-exists可知至少存在一个切测度。因此，$\mathbb{R}^n$上存在一个$s$-均匀测度。我们关于$n \ge 0$用归纳法证明：*若$\mathbb{R}^n$上存在一个$s$-均匀测度，且$s > 0$，则$s \in \{1, \dots, n\}$。*

*起点。* 空间$\mathbb{R}^0$只有一个点，所有球的质量都相同。这不等于$c r^s$（其中$s > 0$）。所以不存在这样的测度，命题对$n = 0$成立。

*第一步，第一种情况。* 设$n \ge 1$，并设$\nu$是$\mathbb{R}^n$上的$s$-均匀测度，且$\operatorname{supp} \nu = \mathbb{R}^n$。把单位立方体$Q$分成$N^n$个边长为$\frac1N$的小立方体。以每个小立方体的中心为球心、半径为$\frac{\sqrt{n}}{N}$的球盖住该小立方体，半径为$\frac{1}{4N}$的球则该小立方体的内部。因此
$$ N^n \, c \, \Big( \frac{1}{4N} \Big)^s \le \nu(Q) \le N^n \, c \, \Big( \frac{\sqrt{n}}{N} \Big)^s \qquad \text{for all } N \ge 1 . $$
若$s < n$，则左边趋于$\infty$，但$\nu(Q)$为有限值。若$s > n$，则右边趋于$0$，但$\nu(Q) > 0$。所以$s = n$。

*第二步，第二种情况。* 设$\nu$是$\operatorname{supp} \nu \ne \mathbb{R}^n$-均匀的，且$s$。取支撑集外的一点$p$，再取闭集$\operatorname{supp} \nu$中离$p$最近的点$y$，最近距离为$R > 0$。平移后使$y = 0$。对$z \in \operatorname{supp} \nu$，有$|z - p|^2 \ge R^2 = |p|^2$，所以$2 z \cdot p \le |z|^2$。设$\tau$是$\nu$在$0$处的爆破，如@lem:mdns-uniform-blow-up所述。对$w \in \operatorname{supp} \tau$，存在$w_j \in \operatorname{supp} \nu$，使$w_j/\varrho_j \to w$，且$2 \frac{w_j}{\varrho_j} \cdot p \le \varrho_j |\frac{w_j}{\varrho_j}|^2 \to 0$。所以$w \cdot p \le 0$。$\tau$的支撑集包含在$e = -p/R$的半空间$\{ w \cdot e \ge 0 \}$中，并且它包含$0$。@fig:mdns-touching说明了这一点。

现在$\tau$是$s$-均匀且单侧的。取$\tau$在$0$处的爆破$\sigma$。由@lem:mdns-uniform-blow-up可知它是$s$-均匀的，由@lem:mdns-half-space可知它的支撑集包含在$e^\perp$中。以$e^\perp$中一点为球心、半径为$\mathbb{R}^n$的球，与$e^\perp$的交集是$e^\perp$中的一个同半径的球。因此$\sigma$是某个空间上的$s$-均匀测度，该空间与$\mathbb{R}^{n-1}$等距。由归纳假设得$s \in \{1, \dots, n - 1\}$。
:::

::: figure fig:mdns-touching {fig=n20-mdns-touching width=0.9}
(a) 以$p$为球心的一个球，其内部不含支撑集的点，且与支撑集相切于$y$。(b) 在$y$处爆破后，这个球变成一个半空间，其中不含支撑集的点。
:::

::: corollary cor:mdns-no-density (分数维中没有密度)
设$s > 0$不是整数，并设$E \subset \mathbb{R}^n$是 Borel 集，满足$0 < \mathcal{H}^s(E) < \infty$。则对$\mathcal{H}^s$-几乎处处的$x \in E$，有$\Theta_*^s(\mathcal{H}^s \llcorner E, x) < \Theta^{*s}(\mathcal{H}^s \llcorner E, x)$。
:::

::: proof
由@cor:hcov-density-bounds可知，在$E$的几乎每一点处，上密度介于$2^{-s}$和$1$之间。如果两个密度在一个正测度集上相等，那么该集合上密度存在，且取值在$[2^{-s}, 1]$中。这与@thm:mdns-marstrand矛盾。
:::

所以，无论怎样安排空隙，我们在@sec:mdns-opening中要找的集合都不存在。

::: pitfall pit:mdns-zero-density (密度必须为正且有限)
没有这个条件，定理不成立。$\mathbb{R}^n$上的勒贝格测度在每一点处，当$s < n$时$\Theta^s = 0$，当$s > n$时$\Theta^s = \infty$。该定理对零测集也毫无信息：对每个$s > 0$，直线上的测度$|x|^{s-1} dx$在点$0$处的$s$维密度为$\frac{2}{s \, \omega_s}$。
:::

::: check chk:mdns-marstrand
1. @thm:mdns-marstrand的证明中哪里用到了$s > 0$？
2. 证明在归纳法的一个步骤中进行了两次吹胀。每次吹胀分别起到什么作用？
3. 如果$b(r) \cdot y$是$|y|$的固定倍数，那么当$|y|$较小时，@eq:mdns-center-bound中的两项哪一项更大？
:::
