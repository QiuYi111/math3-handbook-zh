---
title: 切平面意味着可求长性
---

可求长集具有切平面。本节证明其逆命题：如果一个集合在几乎每个点处都看起来平坦，且尺度依赖于该点，那么它位于可数多个利普希茨函数的图像上。我们不要求不同点之间有任何控制。

对于$T \in \mathbf{G}(n, m)$，设$P_T$为在$T$上的正交投影。对于$a > 0$，设
$$ X(x, T, a) = \{ y \in \mathbb{R}^n : |P_{T^\perp}(y - x)| \le a \, |P_T(y - x)| \} , $$ {#eq:rcfb-cone}
即以平面$x + T$为中心、开口为$a$的闭锥。若$E$是函数$\varphi \colon T \to T^\perp$的图像，且该函数的利普希茨常数为$a$，则对每个$x \in E$都有$E \subset X(x, T, a)$。现在我们来推导反向的结论。

::: lemma lem:rcfb-cone (锥与图)
设$E \subset \mathbb{R}^n$为任意集合。假设对每个$x \in E$，存在$T_x \in \mathbf{G}(n, m)$、$a_x > 0$和$r_x > 0$，使得
$$ E \cap B(x, r_x) \subset X(x, T_x, a_x) . $$
那么$E$包含在可数多个利普希茨函数$\varphi_i \colon S_i \to S_i^\perp$的图像的并集中，其中$S_i \in \mathbf{G}(n, m)$。
:::

::: proof
固定一个整数$k \ge 1$，令$\delta = \frac{1}{2(1 + k)}$。所有投影$P_T$构成的集合在矩阵空间中是有界的。因此存在有限多个平面$S_1, \dots, S_N$，使得每个$T$都对某个$j$满足$\|P_T - P_{S_j}\| \le \delta$。对某个固定的$j$，考虑满足$a_x \le k$、$r_x \ge \frac1k$和$\|P_{T_x} - P_{S_j}\| \le \delta$的点$x \in E$。将这些点构成的集合划分为可数多个直径小于$\frac1k$的部分。对所有$k$和$j$合起来，这样得到可数多个部分，且它们覆盖$E$。

设$x, y$为同一部分$A$中的两个点，并设$w = y - x$。则$y \in E \cap B(x, r_x)$，所以$w$满足锥的不等式，且
$$ |w| \le |P_{T_x} w| + |P_{T_x^\perp} w| \le (1 + k) |P_{T_x} w| \le (1 + k) \big( |P_{S_j} w| + \delta |w| \big) = (1 + k) |P_{S_j} w| + \tfrac12 |w| . $$
所以$|w| \le 2(1 + k) |P_{S_j} w|$。因此$P_{S_j}$在$A$上是单射，其逆映射$P_{S_j}(A) \to A$是利普希茨的。$S_j^\perp$中逆映射的那一部分可由@thm:lipf-kirszbraun延拓为利普希茨函数$\varphi \colon S_j \to S_j^\perp$。其图像包含$A$。
:::

证明将$E$按一个平面、一个开口和一个半径划分为若干部分。某一部的图像不必接近其他部分的图像，如@fig:rcfb-cone所示。

::: figure fig:rcfb-cone {fig=n20-rcfb-cone width=0.85}
平面中的一个集合$E$，在一点$x$处具有锥$X(x, T, a)$。在圆盘$B(x, r_x)$内，该集合保持在锥内。一个利普希茨图像包含$E$在圆盘内的部分，但不包含另一部分。
:::

::: theorem thm:rcfb-measure (具有平坦放大的测度)
设$\mu$是定义在$\mathbb{R}^n$上的Radon测度。假设对$\mu$几乎每一个$x$，存在$T_x \in \mathbf{G}(n, m)$和$\Theta(x) \in (0, \infty)$，使得
$$ \lim_{r \to 0} \ r^{-m} \int \varphi \Big( \frac{y - x}{r} \Big) d\mu(y) = \Theta(x) \int_{T_x} \varphi \, d\mathcal{H}^m \qquad \text{for all } \varphi \in C_c(\mathbb{R}^n) . $$ {#eq:rcfb-flat-blow-up}
那么存在一个$m$-可求长的博雷尔集$E$和一个博雷尔函数$\theta \colon E \to (0, \infty)$，满足$\mu = \theta \, \mathcal{H}^m \llcorner E$。此外，对$\mathcal{H}^m$-几乎每个$x \in E$都有$\theta(x) = \Theta(x) = \Theta^m(\mu, x)$。
:::

::: proof
*第一步：密度。* 在假设中的点$x$处，@prop:hcov-weak-limits给出$r^{-m} \mu(\overline{B}(x, r)) \to \Theta(x) \omega_m$，因为球面是$\mathcal{H}^m \llcorner T_x$的零测集。所以$\Theta^m(\mu, x) = \Theta(x)$。令$E$为所有使密度$\Theta^m(\mu, x)$存在且属于$(0, \infty)$的$x$构成的集合。这是一个博雷尔集，且$\mu(\mathbb{R}^n \setminus E) = 0$。对$j \in \mathbb{Z}$，令$E_j = \{ x \in E : 2^j \le \Theta^m(\mu, x) < 2^{j+1} \}$。由@thm:hcov-density-comparison可知，每个博雷尔集$A \subset E_j$都满足
$$ 2^j \mathcal{H}^m(A) \le \mu(A) \le 2^m 2^{j+1} \mathcal{H}^m(A) . $$ {#eq:rcfb-same-null-sets}
所以每个$E_j$在紧集上有有限测度$\mathcal{H}^m$，并且在$E$上，测度$\mu$与$\mathcal{H}^m$有相同的零测集。

*第二步：锥。* 设$E' \subset E$为满足假设的点构成的集合。集合$E \setminus E'$是$\mu$的零测集，因此也是$\mathcal{H}^m$的零测集。对$j \ge 1$，令
$$ C_j = \big\{ x \in E' : \mu(\overline{B}(x, r)) \ge \tfrac1j r^m \text{ for all } r \in (0, \tfrac1j] \big\} . $$
每个$x \in E'$都位于某个$C_j$中。我们断言，每个$x \in C_j$都有一个半径$r_x$，使得$C_j \cap B(x, r_x) \subset X(x, T_x, 1)$。

假设不成立。那么存在$y_i \in C_j$，满足$y_i \to x$且位于锥外。设$\rho_i = |y_i - x|$和$w_i = (y_i - x)/\rho_i$。单位向量$w_i$满足$|P_{T_x^\perp} w_i| \ge \frac{1}{\sqrt2}$。所以球$\overline{B}(w_i, \frac14)$位于紧集
$$ K = \big\{ w : |w| \le \tfrac54, \ |P_{T_x^\perp} w| \ge 0.45 \big\} , $$
因为$\frac{1}{\sqrt2} - \frac14 > 0.457$。当$i$足够大时，我们得到
$$ \rho_i^{-m} \mu(x + \rho_i K) \ge \rho_i^{-m} \mu \big( \overline{B}(y_i, \tfrac{\rho_i}{4}) \big) \ge \frac{1}{4^m j} . $$
但$K$是紧集，且与$T_x$不相交。所以由@prop:hcov-weak-limits可知，左边的上极限至多为$\Theta(x) \mathcal{H}^m(T_x \cap K) = 0$。这个矛盾证明了断言。

由@lem:rcfb-cone可知，每个$C_j$都位于可数多个利普希茨图像上。因此$E'$也如此，且$E$是$m$-可求长的。

*第3步：函数。* 由第1步可知，测度$\mu$关于σ-有限测度$\mathcal{H}^m \llcorner E$是绝对连续的。Radon与Nikodym定理（@thm:radn-radon-nikodym）给出一个Borel函数$\theta \ge 0$，满足$\mu = \theta \mathcal{H}^m \llcorner E$。这两个测度有相同的零测集，且$\mu$在紧集上有限，因此$0 < \theta < \infty$几乎处处成立，我们可以对$\theta$在零测集上进行修改。由@thm:hcov-differentiation知，对于几乎每一个$x \in E_j$
$$ \theta(x) = \lim_{r \to 0} \frac{\mu(\overline{B}(x, r))}{\mathcal{H}^m(E_j \cap \overline{B}(x, r))} . $$
将分数的分子和分母同时除以$\omega_m r^m$。分子部分趋近于$\Theta^m(\mu, x)$。分母部分趋近于$1$由@thm:rcfb-tangent得出，因为$E_j$在紧集上是可测且具有有限测度的。
:::

::: corollary cor:rcfb-tangent-converse (可求长意味着几乎处处有切平面)
设$E \subset \mathbb{R}^n$可测，且对每个紧集$K$都有$\mathcal{H}^m(E \cap K) < \infty$。那么，$E$是$m$-可求长的当且仅当$E$在$\mathcal{H}^m$-几乎每个$x \in E$处有近似切平面。
:::

::: proof
一个方向由@thm:rcfb-tangent给出。另一个方向，将@thm:rcfb-measure应用于Radon测度$\mu = \mathcal{H}^m \llcorner E$，取$\Theta = 1$。它给出一个$m$-可求长集$E_0$，满足$\mathcal{H}^m(E \setminus E_0) = \mu(\mathbb{R}^n \setminus E_0) = 0$。因此$E$可求长。
:::

::: pitfall pit:rcfb-factor (因子$r^{-m}$是假设的一部分。)
在@eq:rcfb-flat-blow-up中，一个球的测度与$r^m$进行比较。一个较弱的假设允许用任意因子$c(r) > 0$代替$r^{-m}$，并且只要求极限是$\mathcal{H}^m \llcorner T_x$的倍数。这时定理不成立，即使在$m = n = 1$的情形下也是如此：在$[0, 1]$上存在一个奇异测度$\mu$，其带自由因子的放大过程几乎处处趋于勒贝格测度。第5.3节研究带有自由因子的极限。

对$\mu$，独立地取$x$的二进制数字$x_k$：令$x_k = 1$的概率为$\frac12 + \varepsilon_k$，其中$\varepsilon_k = \frac{1}{4 \sqrt k}$。这样的数字序列存在于概率空间（@prop:fub-independent-sequences）上，且$\mu$是$\sum_k x_k 2^{-k}$的分布。只有可数多个数有两种展开，每个这样的数在$\mu$和勒贝格测度下的测度都是$0$。所以几乎必然地，$x_k$就是该数的数字。令$s_N = \sum_{k \le N} \varepsilon_k^2$，它趋于$\infty$。和$\sum_{k \le N} \varepsilon_k (2x_k - 1)$在$\mu$下的均值为$2 s_N$，在勒贝格测度下为$0$。独立项方差可加，所以两种情况下其方差至多为$s_N$。对与均值之差的平方应用马尔可夫不等式（@prop:lint-markov）。和落在$s_N$另一侧的概率至多为$\frac{1}{s_N}$。对满足$s_{N_j} \ge j^2$的$N_j$，这些数之和有限。由@prop:mct-borel-cantelli可知，几乎每个点只在有限多个$j$上落在另一侧。所以$\mu$和勒贝格测度分别集中在一组互不相交的集合上。

由 @prop:mct-borel-cantelli，对 $\mu$-几乎每个 $x$ 和所有足够大的 $k$，$x$ 中从 $k - 5 \log k$ 到 $k$ 的数位不会全都相同，因为相应的概率之和有限。因此，以 $x$ 为中心的第 $k$ 层二进区间与它的两个相邻区间只在这些数位上不同。它们的测度之比趋于 $1$，因为 $\varepsilon_k \log k \to 0$。对每个固定的 $i$，第 $k + i$ 层的各部分也有同样的结论。因此，在 $x$ 处的放大图变得一致。
:::

::: check chk:rcfb-cones
1. 当$m = n$时，集合$X(x, T, a)$是什么？此时@lem:rcfb-cone说的是什么？
2. 设集合$E \subset \mathbb{R}^2$对每个$x \in E$都位于$X(x, T, 1)$中，且所有$x$共用同一条直线$T$。它位于多少个图像上？
3. 第二步为何要用$y_i$是$C_j$上的点，而不仅仅只是$E'$上的点？
:::
