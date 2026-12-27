---
title: 低秩矩阵
---

同样的方法可以从少量数据中恢复一个矩阵。设$X$为一个秩为$r$的$n_1 \times n_2$矩阵。对于矩阵，我们使用$\langle X, Y \rangle = \operatorname{tr}(X^{\mathsf T} Y)$和长度$\lVert X \rVert_F$，所以它们就是$\mathbb{R}^{n_1 n_2}$中的向量。测量值是$b_i = \langle A_i, X \rangle$，其中$m$个矩阵$A_i$相互独立，且各有相互独立的$N(0, 1)$元素。秩为$r$的矩阵只有少数非零奇异值，所以我们用这些奇异值的和代替$\lVert \cdot \rVert_1$。这就是核范数。
$$ \lVert X \rVert_* = \sum_k \sigma_k(X) = \max_{\lVert Y \rVert \le 1} \langle X, Y \rangle . $$ {#eq:aps-nuclear}

最大值由奇异值分解$X = U \operatorname{diag}(\sigma_k) V^{\mathsf T}$得到。这里，$U$和$V$都有$r$个标准正交列，并且$\langle X, Y \rangle = \sum_k \sigma_k \langle u_k, Y v_k \rangle \le \lVert Y \rVert \sum_k \sigma_k$，当且仅当$Y = UV^{\mathsf T}$时取等号。所以核范数是范数。秩为$r$的矩阵依赖于约$r(n_1 + n_2 - r)$个参数。这个数的三倍足以保证平方宽度。

::: proposition prop:aps-low-rank (低秩矩阵的宽度) {lean="none: not in Mathlib"}
设$X$为一个秩为$r \ge 1$的$n_1 \times n_2$矩阵，设$T$为满足$\lVert H \rVert_F = 1$且位于$\lVert \cdot \rVert_*$在$X$处的下降锥闭包中的所有矩阵$H$组成的集合。则
$$ w(T)^2 \le 3 r ( n_1 + n_2 - r ) . $$ {#eq:aps-low-rank}
所以当$t \ge 0$和$m \ge \big( \sqrt{3r(n_1 + n_2 - r)} + t \big)^2 + 1$时，矩阵$X$以至少$1 - e^{-t^2/2}$的概率是核范数最小的唯一解。
:::

下降锥不是闭的，例如在$X = \operatorname{diag}(1, 0)$处，但@thm:aps-escape-recovery需要的是它的闭包。该定理给出了第二部分。当$r = 0$时，下降锥是$\{0\}$，且每个$A$都能恢复$X = 0$。@eq:aps-low-rank的证明是@exr:aps-low-rank。与稀疏向量类似，我们要找一个接近$G$的矩阵$Z$，使得对所有$H \in T$都有$\langle Z, H \rangle \le 0$。当$\tau \ge 0$、$\lVert W \rVert \le 1$、$U^{\mathsf T} W = 0$和$WV = 0$时，倍数$\tau (UV^{\mathsf T} + W)$具有这一性质。

::: example ex:aps-rank-one (秩为一的表)
设$n_1 = n_2 = 100$和$r = 1$。表有$10{,}000$个元素。界为$3 \cdot 199 = 597$，当$t = 3$时，取$m = 754$就足够，且概率大于$0.988$。在@sec:mci-uses中，数据是表中的单个元素。该问题需要对$X$加一个条件，因为对含有一个大元素的表，大多数元素并不能说明什么。高斯测量对所有秩一的矩阵一视同仁。
:::

逃逸定理说明了多少次测量就足够。对高斯矩阵，几乎同样多的测量也是必要的。正确的数目中，均值内含有平方。

::: definition def:aps-statistical-dimension (统计维数) {lean="none: not in Mathlib"}
设$D \subseteq \mathbb{R}^n$为一个闭凸锥，设$\Pi_D y$是$D$上距离$y$最近的点。$D$的**统计维数**为$\operatorname{sd}(D) = \mathbb{E} \lvert \Pi_D g \rvert^2$。
:::

对于一个线性子空间，这就是维数。如果 $T$ 是 $D$ 中满足 $T \ne \emptyset$ 的单位向量集合，那么 $w(T)^2 \le \operatorname{sd}(D) \le w(T)^2 + 1$ [@amelunxen2014]。对 @eq:aps-width-tau 的证明也给出了统计维数的界，因为对每个满足 $\langle z, h \rangle \le 0$ 的 $z$，在 $D$ 上有 $\lvert \Pi_D g \rvert \le \lvert g - z \rvert$。对于稀疏向量，同一篇论文还表明，关于 $\tau$ 的最小上界至多比 $2\sqrt{n/s}$ 大。

::: theorem thm:aps-sharp (急剧的变化) {lean="none: not in Mathlib"}
设 $f$ 是 $\mathbb{R}^n$ 上的范数，$x \in \mathbb{R}^n$，并设 $A$ 是$m \times n$矩阵，其元素相互独立且服从 $N(0, 1)$。设 $\operatorname{sd}$ 为 $D_x$ 的闭包的统计维数。对于 $0 < q < 1$，设 $u = \sqrt{8 \log(4/q)} \, \sqrt n$。

1. 若 $m \le \operatorname{sd} - u$，则以至多 $q$ 的概率恢复 $x$。
2. 若 $m \ge \operatorname{sd} + u$，则以至少 $1 - q$ 的概率恢复 $x$。
:::

我们陈述 Amelunxen、Lotz、McCoy 和 Tropp 的一个定理，不给出证明@amelunxen2014。该定理使用锥的几何性质，而不仅依赖宽度。从失败到成功的转变发生在一个长度至多为 $\sqrt n$ 阶的区间内。@fig:aps-low-rank 给出了两个秩的情况。

::: figure fig:aps-low-rank {fig=p8-aps-low-rank width=0.8}
在$m$个高斯测量下、用最小核范数恢复$40$个随机$12 \times 12$矩阵的比例，分别对应秩为 $1$（实线）和秩为 $2$（虚线）。垂直线段位于 $r(24 - r)$ 处，即参数个数 $23$ 和 $44$ 的位置。由 @eq:aps-low-rank 得到的界为 $69$ 和 $132$。横轴从 $10$ 开始，每次运行最多 $1{,}000$ 步。若最后一个点到 $X$ 的距离不超过 $0.001 \lVert X \rVert_F$，则称该矩阵被恢复。连续三次比例达到 $1$ 时，就直接画出比例 $1$，不再运行。
:::

::: check chk:aps-low-rank
1. 计算 $X = I_n$ 时的 $\lVert X \rVert_*$、$\lVert X \rVert_F$ 和 $\lVert X \rVert$。
2. 半直线在$\mathbb{R}^n$中的统计维数是多少？
3. @eq:aps-low-rank 对 $n_1 = n_2 = r$ 有用吗？
:::
