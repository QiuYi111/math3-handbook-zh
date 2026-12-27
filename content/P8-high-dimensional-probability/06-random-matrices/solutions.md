---
title: 答案与解法
---

## 自我检测

::: answer chk:rmn-opening
1. 矩阵是$\pm e f^{\mathsf T}$，具有$e = (1, \ldots, 1) \in \mathbb{R}^m$和$f = (1, \ldots, 1) \in \mathbb{R}^n$。它的秩为$1$，奇异值为$\sqrt{mn}, 0, \ldots, 0$。
2. 每个元素的平方是$1$，所以总和是$mn = 250{,}000$。平方的平均值是$m = 1{,}000$，其平方根是$31.6$。
:::

::: answer chk:rmn-covering
1. 当$\varepsilon \le 1$时，半径为$\varepsilon$的球只包含球心，所有距离都至少为$\varepsilon$。所以$N = P = k$。当$\varepsilon > 1$时，一个球包含所有点，打包中不允许有两个点。所以$N = P = 1$。
2. $9^{100} = 10^{100 \log_{10} 9}$，约等于$10^{95.4}$。
3. 不对。对于$\varepsilon = 1.01$，以$0$为中心的球包含$B$，所以$N(B, \varepsilon) = 1$。端点之间的距离是$2$，而网上的点必须在$T$中。所以$N(T, \varepsilon) = 2$。
:::

::: answer chk:rmn-upper
1. 联合界需要对不依赖于$A$的向量$x$和$y$使用$\langle Ax, y \rangle$的尾部。对于依赖于$A$的网，其点是随机的，而@eq:sgv-hoeffding-weights对此没有说明。
2. 这些网最多有$17^n$和$17^m$个点，引理的因子是$\frac43$。这得到$\frac83 \sqrt{\log 17} = 4.488\ldots$，因此$4.5$是足够的。
3. 对于$2 e^{-t^2} < 1$，即$t > \sqrt{\log 2} = 0.83$。
:::

::: answer chk:rmn-two-sided
1. 矩阵是一列，包含独立的项，$\mathbb{E} a_i^2 = 1$和$s_1(A) = \lvert A \rvert$。该定理指出$\big\lvert \lvert A \rvert - \sqrt m \big\rvert \le CK^2(1 + t)$。除常数外，它为@thm:rvd-norm。
2. $K = \sqrt{8/3}$，对每一个 $n$（@thm:rvd-sphere）。
3. $A = e X^{\mathsf T}$与$\lvert e \rvert = \sqrt m$相乘，因此奇异值为$\sqrt m \, \lvert X \rvert, 0, \ldots, 0$。行向量不独立，定理不适用。
:::

::: answer chk:rmn-chaos
1. 对于$B = (b)$，左边是$b^2 \, \mathbb{E} X_1^4$，右边是$16 b^2 (\mathbb{E} X_1^2)^2$。如果$\mathbb{E} X_1^4 > 16 (\mathbb{E} X_1^2)^2$且$b \ne 0$，则该不等式不成立。
2. 在每种情况下，这个式子都是$\sum_i a_{ii} X_i^2 = \operatorname{tr} A$，因此对每个$t > 0$，概率都是$0$。该定理只给出指数界，因为它用的是$\psi_2$范数，而没有用到各平方为常数这一性质。
3. $\mathbb{E} X_i X_j$是$1$对于$i = j$，否则是$0$。所以均值是$\operatorname{tr} A$。
:::

::: answer chk:rmn-communities
1. 第二步中，对于$q = 0$，$\bar A$的两个特征值相等，且第一个特征向量$e/\sqrt n$的特征值与$v/\sqrt n$相同。平面$e$和$v$中的每一个单位向量都是特征向量。
2. 对$v$和对$-v$，表中的规律相同。
3. 取$T = S + \delta y y^{\mathsf T}$，其中$\delta > 0$很小。最大特征值是$1 + \delta$，对应的特征向量是$y$，并且$\lVert T - S \rVert = \delta$。
:::

::: answer chk:rmn-square
1. $G$是单变量$g_1$，服从$N(0, 1)$，且$s_1(G) = \lvert g_1 \rvert$。精确概率$\mathbb{P}(\lvert g_1 \rvert \le \varepsilon)$最多为$\sqrt{2/\pi} \, \varepsilon$。该定理的界限是此值的四倍。
2. 如果$\nu$依赖于$G_1$，那么$\langle G_1, \nu \rangle$不一定具有规律$N(0, 1)$。对于$\nu$垂直于$G_1$的情况，它是$0$。
3. $\lVert G^{-1} \rVert \ge \lvert G^{-1} e_1 \rvert$，并且这个量服从$1/\lvert g_1 \rvert$的分布。$\lvert g_1 \rvert$在$[0, 1]$上的密度至少为常数$a > 0$，所以均值至少为$\int_0^1 \frac as \, ds = \infty$。
:::

::: answer chk:rmn-computing
1. 对每个起点和每个$k$，它都返回$\lvert x \rvert = 1$。
2. $1{,}000^{-1/(4k + 2)} \ge 0.99$表示$4k + 2 \ge \log 1{,}000 / \log(1/0.99) = 687.3$，因此$k \ge 172$。
3. 列表包含$1$，或包含$-1$，或两个点都包含，两点的距离为$2 \ge 1$。只有同时包含这两个点的列表才是网。其他列表出现在：取到第一个点后，接下来的$R$次抽取都重复第一个点时。
:::

## 练习题

::: solution exr:rmn-interval
六个点 $0, 0.2, \ldots, 1$ 到各点的距离至少为 $0.2$，七个点则需要长度 $1.2$。因此是 $P(T, 2\varepsilon) = 6$。同样地，$P(T, \varepsilon) = 11$。到 @eq:rmn-packing 和 $N(T, \varepsilon) \ge 6$ 时，这六个点不是一张网，因为 $0.1$ 到 $0$ 和 $0.2$ 的距离为 $0.1$。但六个点，从 $0.18$ 到 $0.05$ 以步长 $0.95$ 布置，构成一张网，因此是 $N(T, \varepsilon) = 6$。五个闭合球围绕 $0.1, 0.3, \ldots, 0.9$ 可覆盖 $T$。四个闭合球的总长度为 $0.8$，却无法覆盖。
:::

::: solution exr:rmn-row
矩阵的秩为$1$（或$0$），因此$s_1(A) = \lvert X \rvert$，且对$n \ge 2$有$s_n(A) = 0$。定理的下界至多为$1 - 12K^2 \sqrt n < 0$，说明不了什么。上界为$\lvert X \rvert \le 1 + CK^2 (\sqrt n + t)$。若坐标相互独立，@thm:rvd-norm给出更多信息：$\lvert X \rvert$与$\sqrt n$之差是阶为$K^2$的项。对一般各向同性的$X$，下界不成立。该向量以正概率等于$0$。
:::

::: solution exr:rmn-diagonal
1. $\lVert D \rVert = \max_i \lvert D_{ii} \rvert = 1$ 在所有情况下成立。@eq:rmn-upper 的界具有 $\sqrt n$ 的数量级。该定理并未使用大多数条目为 $0$ 这一事实。
2. $\lVert D \rVert = \max_i \lvert g_i \rvert$至少为$\max_i g_i$，且$\mathbb{E} \max_i g_i / \sqrt{2 \log n} \to 1$。由@prop:sgv-maximum得$\mathbb{E} \max_i \lvert g_i \rvert \le \sqrt{2 \log(2n)}$。所以$\mathbb{E} \lVert D \rVert / \sqrt{2 \log n} \to 1$。
:::

::: solution exr:rmn-equality
1. $T = \{0, 1\}$和$\varepsilon = \frac12$。这两个点之间的距离至少为$2 \varepsilon = 1$，且以其中一个点为中心、半径为$\frac12$的开球不包含另一个点。
2. 三个点两两之间的距离都等于$1$，且$\varepsilon = 1$。其中任意两点的距离都不至少为$2$，半径为$1$的开球只包含球心。
:::

::: solution exr:rmn-packing
*第一个不等式。* 若$N(T, d, \varepsilon) = \infty$，则无需证明。若不然，设$y_1, \ldots, y_N \in T$是一个含$N = N(T, d, \varepsilon)$个点的网，且$x_1, \ldots, x_k \in T$中两两距离至少为$2 \varepsilon$。对每个$x_i$，选一个$y_j$，使得$d(x_i, y_j) < \varepsilon$。不同的两点$x_i$和$x_l$不会对应同一个$y_j$，否则会有$d(x_i, x_l) < 2 \varepsilon$。因此$k \le N$。

*第二个不等式。* 若$P(T, d, \varepsilon) = \infty$，则无需证明。若不然，由整数构成的上确界可以取到，即在点$x_1, \ldots, x_P \in T$处取到，这些点两两距离至少为$\varepsilon$。若存在点$x \in T$到所有这些点的距离都至少为$\varepsilon$，就可以把它加进去。所以这样的点不存在，点$x_i$构成一个网，且$N(T, d, \varepsilon) \le P$。
:::

::: solution exr:rmn-net-norm
每部分的第一个不等式是柯西-施瓦茨不等式，$\lvert \langle Ax, y \rangle \rvert \le \lVert A \rVert \lvert x \rvert \lvert y \rvert$。

1. 设$M$为网的上确界。存在单位向量$x$和$y$，满足$\langle Ax, y \rangle = \lVert A \rVert$，它们是第一对奇异向量。选取$x_0 \in \mathcal N$和$y_0 \in \mathcal M$，满足$\lvert x - x_0 \rvert \le \varepsilon$和$\lvert y - y_0 \rvert \le \varepsilon$。然后
$$ \langle Ax, y \rangle = \langle Ax_0, y_0 \rangle + \langle A(x - x_0), y \rangle + \langle Ax_0, y - y_0 \rangle \le M + 2 \varepsilon \lVert A \rVert , $$
因为$\lvert y \rvert = \lvert x_0 \rvert = 1$。所以$(1 - 2 \varepsilon) \lVert A \rVert \le M$，并且$1 - 2 \varepsilon > 0$。
2. 属于最大绝对值特征值的特征向量满足$\lvert \langle Sx, x \rangle \rvert = \lVert S \rVert$。选取$x_0 \in \mathcal N$，使$\lvert x - x_0 \rvert \le \varepsilon$成立。把同样的三项中的$y = x$和$y_0 = x_0$替换后，得到$\lVert S \rVert \le M + 2 \varepsilon \lVert S \rVert$。
:::

::: solution exr:rmn-cube
1. 取一个两两距离至少为$r + 1$的极大点集。立方体中的每个点到该点集中某点的距离至多为$r$，否则可以把它加入点集。因此，半径为$r$的球覆盖了整个立方体，且$2^n \le P(T, d_H, r + 1) \, V(n, r)$。若点间距离至少为$2s + 1$，则由三角不等式，以这些点为中心、半径为$s$的球互不相交。所以$P(T, d_H, 2s + 1) \, V(n, s) \le 2^n$。
2. 设 $r = \lfloor n/4 \rfloor$。数 $2^{-n} V(n, r)$是 $n$个独立的公平比特之和不超过 $\frac n4 = \frac n2 - \frac n4$的概率。由 @thm:hoeffding可知，该概率至多为 $e^{-2 (n/4)^2/n} = e^{-n/8}$。因此第1部分给出至少 $e^{n/8}$个两两距离至少为 $r + 1 > \frac n4$的点。
:::

::: solution exr:rmn-symmetric
我们可以假设 $K > 0$。对于单位向量 $x$，$\langle Sx, x \rangle = \sum_i S_{ii} x_i^2 + \sum_{i<j} S_{ij} \cdot 2 x_i x_j$是若干独立项的和。权重的平方之和为 $\sum_i x_i^4 + 4 \sum_{i<j} x_i^2 x_j^2 \le 2 \lvert x \rvert^4 = 2$。因此，@eq:sgv-hoeffding-weights给出 $\mathbb{P}( \lvert \langle Sx, x \rangle \rvert \ge u) \le 2 e^{-u^2/(8K^2)}$。设 $\mathcal N$是 $S^{n-1}$的一个 $\frac14$-网，其点数至多为 $9^n$，且 $u = K \sqrt{8 (n \log 9 + t^2)}$。由并集界限和 @eq:rmn-net-symmetric可知，$\lVert S \rVert \le 2u$以至少 $1 - 2e^{-t^2}$的概率成立。并且 $2u \le 2 \sqrt{8 \log 9} \, K (\sqrt n + t) \le 9K (\sqrt n + t)$。
:::

::: solution exr:rmn-decoupling
乘积$X_i X_j$和$X_i X_j'$在$i \ne j$时是可积的。在$\mathbb{R}$上的凸函数有一个仿射函数作为下界，因此$F$下的所有平均值都存在，可能取值为$\infty$，且两个平均值的次序可以交换。

1. 当$i \ne j$时，有$\mathbb{E} \, \delta_i (1 - \delta_j) = \frac14$，且$b_{ii} = 0$。所以$\langle X, BX \rangle = \mathbb{E}_\delta Y_\delta$，其中$Y_\delta = 4 \sum_{i,j} \delta_i (1 - \delta_j) b_{ij} X_i X_j$。对$\delta$取平均并应用詹森不等式，得$F(\langle X, BX \rangle) \le \mathbb{E}_\delta F(Y_\delta)$。
2. 对$X$取平均：$\mathbb{E} F(\langle X, BX \rangle) \le \mathbb{E}_\delta \, \mathbb{E}_X F(Y_\delta)$。$\delta$的$2^n$个值的平均不超过最大值。所以存在集合$I = \{ i : \delta_i = 1 \}$使$\mathbb{E} F(\langle X, BX \rangle) \le \mathbb{E} F(Y_\delta)$。这里$Y_\delta = 4 \sum_{i \in I, j \notin I} b_{ij} X_i X_j$依赖于相互独立的$(X_i)_{i \in I}$和$(X_j)_{j \notin I}$。若把第二族换成$(X_j')_{j \notin I}$，和分布不变。把新的和记为$Z$。
3. 令$\mathcal G$由$X_i$（$i \in I$）和$X_j'$（$j \notin I$）生成。$4 \langle X, BX' \rangle$的其他项是$X_i X_j'$的倍数，其中$i \notin I$或$j \in I$。在第一种情形中，$X_i$与$\mathcal G$和$X_j'$独立，均值为$0$；在第二种情形中，$X_j'$与$\mathcal G$和$X_i$独立，均值为$0$。因此每一项的条件均值都是$0$，且$\mathbb{E}[ 4 \langle X, BX' \rangle \mid \mathcal G ] = Z$。由@thm:cexp-conditional-jensen得$\mathbb{E} F(Z) \le \mathbb{E} F(4 \langle X, BX' \rangle)$。若右边为$\infty$，则无需证明。
:::

::: solution exr:rmn-mean-norm
设 $a = 6K (\sqrt m + \sqrt n)$，并将 $u = a + 6Kt$代入积分中。由 @thm:rmn-upper结合 $C = 6$
$$ \mathbb{E} \lVert A \rVert \le a + 6K \int_0^\infty 2 e^{-t^2} \, dt = a + 6K \sqrt\pi \le 12K (\sqrt m + \sqrt n) , $$
因为 $\sqrt\pi < 2 \le \sqrt m + \sqrt n$。
:::

::: solution exr:rmn-lower
1. 由柯西-施瓦茨不等式，$\lVert G \rVert \ge \lvert G e_1 \rvert \ge \frac{1}{\sqrt m} \sum_{i=1}^m \lvert g_{i1} \rvert$。由于$\mathbb{E} \lvert g_{i1} \rvert = \sqrt{2/\pi}$，$\mathbb{E} \lVert G \rVert \ge \sqrt{2/\pi} \, \sqrt m$。转置得$\sqrt{2/\pi} \, \sqrt n$。两个界的平均值为$\frac{1}{\sqrt{2\pi}} (\sqrt m + \sqrt n)$。
2. $Gx$的第一个坐标是$\lvert G_1 \rvert$。行$G_2, \ldots, G_m$与$x$独立，因此给定$G_1$的任意取值，其他坐标$\langle G_i, x \rangle$相互独立，且服从分布$N(0, 1)$。所以$\lvert Gx \rvert^2$的分布与$n + (m - 1)$个独立标准高斯变量平方之和相同。它的均值为$m + n - 1$，且$\lVert G \rVert \ge \lvert Gx \rvert$。
:::

::: solution exr:rmn-distance
设$P$为到$H$的正交补空间的正交投影，该空间的维数为$k$。则$\operatorname{dist}(X, H)^2 = \lvert PX \rvert^2 = \langle X, PX \rangle$，其均值为$\sum_i P_{ii} = \operatorname{tr} P = k$。另外$\lVert P \rVert_F^2 = \operatorname{tr} P^{\mathsf T} P = k$且$\lVert P \rVert = 1$。由@prop:sgv-norm得$1 = \mathbb{E} X_i^2 \le K^2$，故$K \ge 1$。

设$z = \operatorname{dist}(X, H)/\sqrt k$和$\delta = t/\sqrt k$。若$\lvert z - 1 \rvert \ge \delta$，则$\lvert z^2 - 1 \rvert = \lvert z - 1 \rvert (z + 1) \ge \max(\delta, \delta^2)$，因为$z + 1 \ge \max(1, \lvert z - 1 \rvert)$。所以$\lvert \langle X, PX \rangle - k \rvert \ge u$，其中$u = \max(t \sqrt k, t^2)$。在@eq:rmn-hanson-wright中，我们有
$$ \frac{u^2}{K^4 k} \ge \frac{t^2}{K^4} \qquad \text{and} \qquad \frac{u}{K^2} \ge \frac{t^2}{K^2} \ge \frac{t^2}{K^4} . $$
这就是@eq:rmn-distance，其中$c$相同。
:::

::: solution exr:rmn-low-rank
设$X = \sum_{k \le r} s_k u_k v_k^{\mathsf T}$为奇异值分解，其中某些$s_k$可以取$0$。设$Y$的列为$s_k u_k$，$Z$的列是正交归一的向量$v_k$。则$X = Y Z^{\mathsf T}$且$\lVert Y \rVert_F = \lVert X \rVert_F \le 1$。

矩阵$Y$构成$\mathbb{R}^{mr}$中范数$\lVert \cdot \rVert_F$下的单位球。矩阵$Z$在$\mathbb{R}^{nr}$的算子范数下位于单位球内。在@eq:rmn-volume的证明中，对任意范数，$\mathbb{R}^d$中半径为$\rho$的球的体积都是$\rho^d v$。因此，这两个集合中都有半径$\varepsilon/2$的网，点数至多分别为$(1 + \frac4\varepsilon)^{mr} \le (\frac5\varepsilon)^{mr}$和$(\frac5\varepsilon)^{nr}$。对$X = Y Z^{\mathsf T}$，在网中选取$Y'$和$Z'$。然后
$$ \lVert Y Z^{\mathsf T} - Y' Z'^{\mathsf T} \rVert_F \le \lVert Y - Y' \rVert_F \lVert Z \rVert + \lVert Y' \rVert_F \lVert Z - Z' \rVert < \frac\varepsilon2 + \frac\varepsilon2 . $$
矩阵$Y' Z'^{\mathsf T}$属于$R_r$，且至多有$(5/\varepsilon)^{(m+n)r}$个。
:::

::: solution exr:rmn-density
1. 由@lem:rmn-inverse，$1/R$的分布与$\lvert g_1 \rvert$相同，对$s > 0$其密度为$\sqrt{2/\pi} \, e^{-s^2/2}$。所以$\mathbb{P}(R \le r) = \mathbb{P}(\lvert g_1 \rvert \ge 1/r)$，且$R$对$r > 0$的密度为$\sqrt{2/\pi} \, r^{-2} e^{-1/(2r^2)}$。它只按$r^{-2}$的速度衰减。
2. 对正交矩阵$U$，有$(GU)^{-1} e_1 = U^{\mathsf T} G^{-1} e_1$。因此$z = G^{-1} e_1$的分布在正交变换下不变。设$V$为服从 Haar 测度（@thm:rmk-haar）的随机正交矩阵，且与$G$独立。则$z$的分布与$Vz$相同。给定$z$，$Vz/\lvert Vz \rvert$的分布在旋转下不变，因此在球面上均匀分布，且$\lvert Vz \rvert = \lvert z \rvert$。所以方向均匀，且与长度独立。
3. 若$s_n(G) \le \varepsilon/\sqrt n$，则$\lVert G^{-1} \rVert_F \ge \lVert G^{-1} \rVert \ge \sqrt n/\varepsilon$，且$n$个向量$G^{-1} e_i$中有一个的长度至少为$1/\varepsilon$。由并集界和@eq:rmn-inverse得$\mathbb{P}(s_n(G) \le \varepsilon/\sqrt n) \le \sqrt{2/\pi} \, n \, \varepsilon$。随机方向把因子$n$换成了$4$。
:::

::: solution exr:rmn-three-groups
1. $\bar A = q \, e e^{\mathsf T} + (p - q) \sum_a \mathbf{1}_a \mathbf{1}_a^{\mathsf T}$，其中$\mathbf{1}_a$是组$a$对应的全1向量。在$\mathbf{1}_a$这三个向量张成的空间上，第二部分是单位矩阵的$h$倍。因此，特征值$nq + h$对应$e$，特征值$h$是二重的，对应张成空间中与$0$之和对应的向量，其余特征值为$0$。特征值$h$是二重的，所以定理中的间隔$\gamma$为$0$。
2. 设$\Lambda$是以$A$的三个最大特征值为对角元的对角矩阵，所以$AY = Y \Lambda$。由@cor:man-weyl，它们都至少为$h - \lVert E \rVert \ge h/2$。由于$(I - \Pi) \bar A = 0$，
$$ (I - \Pi) Y \Lambda = (I - \Pi) A Y = (I - \Pi) E Y . $$
所以 $\lVert Y - \Pi Y \rVert \le \lVert E \rVert \, \lVert \Lambda^{-1} \rVert \le 2 \lVert E \rVert / h$。
3. $\bar A$的像是向量$\mathbf{1}_a$的张成空间，所以$\Pi Y$的列在各组上是常数。记$\Pi Y = UM$，其中$U$的列$\sqrt{3/n} \, \mathbf{1}_a$是正交归一的向量，$M = U^{\mathsf T} Y$是$3 \times 3$矩阵。$\sqrt n \, \Pi Y$中组$a$对应的行是$\sqrt3$乘$M$的第$a$行。另外$M^{\mathsf T} M = Y^{\mathsf T} \Pi Y = I - (Y - \Pi Y)^{\mathsf T} (Y - \Pi Y)$。若$\lVert E \rVert \le h/4$，则最小特征值至少为$1 - \frac14$。因此，两个不同的行之间的距离至少为$\sqrt3 \cdot \sqrt{3/4} \cdot \sqrt2 = \frac{3}{\sqrt2} > 2$。

    矩阵$\sqrt n (Y - \Pi Y)$的秩至多为$3$，所以其 Frobenius 范数的平方至多为$3n (2 \lVert E \rVert/h)^2$。每个长度超过$\frac12$的行对这个平方的贡献大于$\frac14$。因此这样的行少于$48 n \lVert E \rVert^2/h^2$个。@eq:rmn-noise的证明也给出三个组情形的$\lVert E \rVert \le 6 \sqrt n$，概率至少为$1 - 2e^{-n}$。当$h = n(p - q)/3$时，该数目小于$15{,}552/(p - q)^2$，这个上界与$n$无关。其他所有行与其所在组的某一行的距离都在$\frac12$以内，所以同一组的人彼此的距离比与其他组的人的距离更近。
:::

::: solution exr:rmn-komlos
设$X_1, \ldots, X_n$为行，$V_k$为$X_1, \ldots, X_k$的列空间，且$N = n - L$。矩阵奇异当且仅当对某个$k \in \{0, \ldots, n - 1\}$，有$X_{k+1} \in V_k$。

1. 在一个维度为$d$的子空间中，有$d$个坐标确定每个向量。因此，它最多包含$2^d$个符号向量。由于$X_{k+1}$与$V_k$、及$\dim V_k \le k$独立，故$\mathbb{P}(X_{k+1} \in V_k) \le 2^{k-n}$成立。对$k < N$求和，结果小于$2^{-L}$。
2. 选择$k$个坐标，满足$a_i \ne 0$，比如前$k$个，并固定其余符号。则$\sum_{i \le k} a_i \varepsilon_i$必为固定数$b$。我们可以同时改变$a_i$和$\varepsilon_i$的符号，所以令$a_i > 0$，其中$i \le k$。设$\mathcal S$为所有解对应的集合$\{ i \le k : \varepsilon_i = 1 \}$构成的族。族$\mathcal S$中没有一个集合包含另一个集合，因为较大的集合对应较大的和。把$\{1, \ldots, k\}$的元素按均匀随机顺序逐个加入。含有$j$个元素的固定集合在过程中出现的概率为$1/\binom kj \ge 1/\binom{k}{\lfloor k/2 \rfloor}$。至多有一个含有$\mathcal S$个元素的集合出现。所以$\mathcal S$至多有$\binom{k}{\lfloor k/2 \rfloor}$个成员。每个集合出现的概率为$2^{-k}$，因此该上界对其他符号的所有取值都成立。

    当$k = 1, 2$时，这个上界为$\frac12$，且不随$k$增加。它也至多为$1/\sqrt k$。当$k = 2m$时，$\binom{2m}{m} 4^{-m}$的平方是$\prod_{j \le m} \big( \frac{2j-1}{2j} \big)^2 \le \prod_{j \le m} \frac{2j-1}{2j} \cdot \frac{2j}{2j+1} = \frac{1}{2m+1}$；当$k = 2m - 1$时，该上界与$2m$时的值相同。
3. 假设存在这样的向量。取一个这样的向量$a$，其非零坐标数最少，为$k \ge 1$，设这些非零坐标的集合为$S$。前$N$行在$S$上的限制构成一个$N \times k$矩阵。该矩阵核的维数为$1$。否则，核中两个无关向量的线性组合会有更少的非零坐标。因此，动态$k - 1$行确定了$a$（差一个比例因子），其余$N - k + 1$行与这些行无关，且与$a$正交。由第2部分可知，对于固定的$S$和固定的$k - 1$行，这种情形的概率至多为$2^{-(N - k + 1)}$。由并集上界得，至多
$$ \sum_{1 \le k < n/20} \binom nk \binom{N}{k-1} 2^{-(N - k + 1)} \le \frac{n}{20} \, (20e)^{n/10} \, 2^{-0.95n + L} \le \frac{n}{20} \, 2^{L - 0.37n} \to 0 . $$
这里我们使用了$\binom nk \le (en/k)^k$，它随$k \le n$增大，以及$(20e)^{1/10} < 2^{0.58}$。

*完。* 设$k \ge N$，并假设第3部分的事件成立，且$V_k \ne \mathbb{R}^n$。如同@lem:rmn-inverse的证明中一样，存在一个与$V_k$正交的单位向量$a$，它是$X_1, \ldots, X_k$的可测函数。它至少有$n/20$个非零坐标，所以由第2部分，$X_{k+1} \in V_k$的条件概率至多为$\sqrt{20/n}$。合起来
$$ \mathbb{P}(A \text{ is singular}) \le 2^{-L} + \frac{n}{20} \, 2^{L - 0.37n} + L \sqrt{\frac{20}{n}} \to 0 \qquad \text{for } L = \lceil \log n \rceil . $$
:::

::: solution exr:rmn-errors
1. 该软件包的测试使用种子$0, \ldots, 19$生成表格。

| $p - q$ | $0.20$ | $0.16$ | $0.12$ | $0.08$ | $0.04$ |
| --- | --- | --- | --- | --- | --- |
| 平均错误数 | $0$ | $0$ | $0.65$ | $14.5$ | $147.05$ |
| $n(p - q)/2$ | $40$ | $32$ | $24$ | $16$ | $8$ |

2. 没有信息时，该数值接近$\frac n2 = 200$，略低一些，因为我们取两个名称中较好的一个。当$n(p-q)/2$接近噪声的范数$16$时，误差增长得很快。当$p - q = 0.08$时，两个数值相等；当$0.04$时，超过三分之一的人分到了错误的组。
:::

::: solution exr:rmn-lean-net
把形式$x$在网格$y$处拆成关于$x - y$的两项。每一项至多为$\lVert S \rVert \varepsilon$。

```lean
open scoped InnerProductSpace

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (S : E →L[ℝ] E) (N : Set E) (ε M : ℝ) (hε : ε < 1 / 2)
    (hS : ∃ x, ‖x‖ = 1 ∧ |⟪S x, x⟫_ℝ| = ‖S‖)
    (hN : ∀ x, ‖x‖ = 1 → ∃ y ∈ N, ‖y‖ = 1 ∧ ‖x - y‖ ≤ ε)
    (hM : ∀ y ∈ N, |⟪S y, y⟫_ℝ| ≤ M) :
    ‖S‖ ≤ M / (1 - 2 * ε) := by
  obtain ⟨x, hx, hSx⟩ := hS
  obtain ⟨y, hyN, hy, hxy⟩ := hN x hx
  have split : ⟪S x, x⟫_ℝ = ⟪S y, y⟫_ℝ + (⟪S (x - y), x⟫_ℝ + ⟪S y, x - y⟫_ℝ) := by
    rw [map_sub, inner_sub_left, inner_sub_right]
    ring
  have small : ‖S‖ * ‖x - y‖ ≤ ‖S‖ * ε := mul_le_mul_of_nonneg_left hxy (norm_nonneg S)
  have first : |⟪S (x - y), x⟫_ℝ| ≤ ‖S‖ * ε := by
    have h1 := abs_real_inner_le_norm (S (x - y)) x
    rw [hx, mul_one] at h1
    exact h1.trans ((S.le_opNorm (x - y)).trans small)
  have second : |⟪S y, x - y⟫_ℝ| ≤ ‖S‖ * ε := by
    have h1 := abs_real_inner_le_norm (S y) (x - y)
    have h2 := S.le_opNorm y
    rw [hy, mul_one] at h2
    exact h1.trans ((mul_le_mul_of_nonneg_right h2 (norm_nonneg _)).trans small)
  have total : ‖S‖ ≤ M + (‖S‖ * ε + ‖S‖ * ε) := by
    have h1 := abs_add_le ⟪S y, y⟫_ℝ (⟪S (x - y), x⟫_ℝ + ⟪S y, x - y⟫_ℝ)
    have h2 := abs_add_le ⟪S (x - y), x⟫_ℝ ⟪S y, x - y⟫_ℝ
    rw [← split, hSx] at h1
    linarith [hM y hyN]
  rw [le_div_iff₀ (by linarith)]
  linarith
```
:::
