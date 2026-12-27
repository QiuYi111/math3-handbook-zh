---
title: 二进制立方体
---

两个球可能以多种方式重叠，所以 N6 需要维塔利的覆盖引理。现在我们选择彼此只相交于边界的立方体。于是，使平均值较大的最大立方体自然是互不相交的。

设 $k$ 为整数。第$k$代立方体是满足 $j \in \mathbb{Z}^n$ 的 $2^{-k} ( j + [0, 1)^n )$。其边长为 $2^{-k}$，所以 $k$ 越大，立方体越小。**二进制立方体**是某一代的立方体。用 $\mathcal{D}_k$ 表示所有第$k$代立方体的集合，用 $\mathcal{D}$ 表示所有二进制立方体的集合。

::: proposition prop:hmx-dyadic-cubes (二进制立方体)
1. 对每个 $k$，$\mathcal{D}_k$ 中的立方体互不相交，其并集为 $\mathbb{R}^n$。
2. $\mathcal{D}_k$ 中的每个立方体恰好属于 $\mathcal{D}_{k-1}$ 中的一个立方体，即它的父立方体。一个立方体是它作为父立方体的那 $2^n$ 个子立方体的不交并，这些子立方体称为它的子立方体。
3. 两个二进制立方体要么不相交，要么一个包含另一个。
4. 设 $\mathcal{F} \subseteq \mathcal{D}$ 是一族立方体，其边长有界。$\mathcal{F}$ 中的每个立方体都包含在 $\mathcal{F}$ 的某个最大立方体中，即包含在不再包含于 $\mathcal{F}$ 的任何其他立方体中的立方体中。这些最大立方体互不相交，它们的并集等于 $\mathcal{F}$ 的并集。
:::

::: proof
点$x$位于$2^{-k}(j + [0, 1)^n)$中，当且仅当$j_i$是$2^k x_i$的整数部分，对每个$i$成立。这是第一部分。区间$2^{-k}[j_i, j_i + 1)$位于$2^{-k+1}[l_i, l_i + 1)$中，其中$l_i$是$j_i / 2$的整数部分，且它是该区间的两个半区间的其中之一。这给出第二部分。

对第 3 部分，设 $Q \in \mathcal{D}_k$ 和 $Q' \in \mathcal{D}_l$，且 $l \le k$。由第 2 部分，$Q$ 位于某个立方体 $Q'' \in \mathcal{D}_l$ 中。由第 1 部分，$Q'' = Q'$ 或 $Q'' \cap Q' = \emptyset$。对第 4 部分，包含给定 $Q \in \mathcal{F}$ 且边长低于该界的二进制立方体只有有限多个。其中属于 $\mathcal{F}$ 的最大者是极大元。由第 3 部分，两个极大立方体互不相交。
:::

::: lean prop:hmx-dyadic-cubes
:::

## 最大函数

设 $\mu$ 是 $\mathbb{R}^n$ 上的 Radon 测度。二进制立方体的闭包是紧致的，因此其测度有限。若 $f$ 是 Borel 函数，且在每个有界集上对 $\mu$ 可积，则记为 $f \in L^1_{\mathrm{loc}}(\mu)$。

::: definition def:hmx-dyadic-maximal (二元最大函数)
设 $f \in L^1_{\mathrm{loc}}(\mu)$。函数 $f$ 关于测度 $\mu$ 的**二进制最大函数**为
$$ M_d^\mu f(x) = \sup_{Q \ni x} \frac{1}{\mu(Q)} \int_Q |f| \, d\mu , $$ {#eq:hmx-dyadic-maximal}
其中$Q$遍历满足$x \in Q$和$\mu(Q) > 0$的二进制立方体。对于勒贝格测度，我们记为$M_d f$。若不存在这样的立方体，则值为$0$。
:::

::: lean def:hmx-dyadic-maximal
:::

对直线上的 $f = 1_{[0, 1)}$，设 $2^{k-1} \le x < 2^k$，其中 $k \ge 1$。包含 $x$ 并与该块相交的最小二进制区间是 $[0, 2^k)$。所以在 $M_d f(x) = 2^{-k}$ 处，该值介于 $\frac{1}{2x}$ 与 $\frac1x$ 之间。对 $x < 0$，没有二进制区间同时包含 $x$ 并与该块相交，因此 $M_d f(x) = 0$，而 $Mf(x) = \frac{1}{2(1 - x)}$。

因此，并不存在一个常数$C$使得$Mf \le C M_d f$在每一点都成立。第1.4节比较了两个函数值较大的集合的大小。

## 弱界与$L^p$界

固定一个高度 $\alpha$。均值为 $|f|$ 且高于 $\alpha$ 的最大二进制立方体彼此不相交，并且填满了集合 $M_d^\mu f > \alpha$。对这些立方体求和可得到弱估计，且无损失。

对幂函数的积分，我们用分层蛋糕公式。设 $\mu$ 为 σ-有限测度，$g \ge 0$ 可测且 $0 < p < \infty$。在 $\int g^p \, d\mu = \int_0^\infty \mu\{g^p > t\} \, dt$（@prop:fub-layer-cake）中令 $t = \alpha^p$。这给出
$$ \int g^p \, d\mu = p \int_0^\infty \alpha^{p-1} \mu\{g > \alpha\} \, d\alpha . $$ {#eq:hmx-layer-cake}

::: theorem thm:hmx-dyadic (二元极大定理) {lean="none: this library has the dyadic maximal function, but not its bounds"}
设$\mu$是定义在$\mathbb{R}^n$上的Radon测度。

1. 对于$f \in L^1_{\mathrm{loc}}(\mu)$和$\alpha > 0$，
$$ \mu\{M_d^\mu f > \alpha\} \le \frac1\alpha \int_{\{M_d^\mu f > \alpha\}} |f| \, d\mu . $$ {#eq:hmx-dyadic-weak}
特别是 $\mu\{M_d^\mu f > \alpha\} \le \frac1\alpha \lVert f \rVert_{L^1(\mu)}$。
2. 对于$1 < p \le \infty$和$f \in L^p(\mu)$，
$$ \lVert M_d^\mu f \rVert_{L^p(\mu)} \le p' \, \lVert f \rVert_{L^p(\mu)} , \qquad p' = \frac{p}{p - 1} . $$ {#eq:hmx-dyadic-lp}
:::

::: proof
*第 1 部分。* 可能不存在最大立方体，因此先限制边长。对 $N \ge 1$，令 $\mathcal{F}_N$ 为满足 $\mu(Q) > 0$ 和 $\int_Q |f| \, d\mu > \alpha \mu(Q)$、边长不超过 $2^N$ 的二进制立方体 $Q$ 之族，并令 $E_N$ 为它们的并。由 @prop:hmx-dyadic-cubes，$\mathcal{F}_N$ 的极大立方体 $Q_1, Q_2, \dots$ 互不相交，并集为 $E_N$。所以
$$ \mu(E_N) = \sum_j \mu(Q_j) \le \frac1\alpha \sum_j \int_{Q_j} |f| \, d\mu = \frac1\alpha \int_{E_N} |f| \, d\mu . $$
集合 $E_N$ 随 $N$ 增大，其并集为 $\{M_d^\mu f > \alpha\}$。这个集合是可数个立方体之并，因此 $M_d^\mu f$ 是 Borel 函数。现在令 $N \to \infty$。由单调收敛，两边都收敛。

*第 2 部分。* 当 $p = \infty$ 时，每个平均值 $|f|$ 至多为 $\lVert f \rVert_\infty$，且 $p' = 1$。设 $1 < p < \infty$，记 $g = M_d^\mu f$。先假设 $f \in L^1(\mu) \cap L^p(\mu)$。对 $A > 0$，令 $g_A = \min(g, A)$。则 $\{g_A > \alpha\}$ 在 $\alpha < A$ 时为 $\{g > \alpha\}$，在 $\alpha \ge A$ 时为空集。由 @eq:hmx-layer-cake、第 1 部分和 Tonelli 定理，
$$ \begin{aligned} \int g_A^p \, d\mu &= p \int_0^A \alpha^{p-1} \mu\{g > \alpha\} \, d\alpha \le p \int_0^A \alpha^{p-2} \int_{\{g > \alpha\}} |f| \, d\mu \, d\alpha \\ &= p \int |f| \int_0^{g_A} \alpha^{p-2} \, d\alpha \, d\mu = p' \int |f| \, g_A^{p-1} \, d\mu . \end{aligned} $$
由 Hölder 不等式，最后一个积分至多为 $\lVert f \rVert_p \lVert g_A \rVert_p^{p-1}$。范数 $\lVert g_A \rVert_p$ 是有限的，因为弱估计给出 $\int g_A^p \, d\mu \le p \int_0^A \alpha^{p-2} \lVert f \rVert_1 \, d\alpha < \infty$。若它为 $0$，则无需证明。否则可除以 $\lVert g_A \rVert_p^{p-1}$。由此得 $\lVert g_A \rVert_p \le p' \lVert f \rVert_p$，再由 $A \to \infty$ 和单调收敛即得结论。

对一般的 $f \in L^p(\mu)$，设 $f_i = |f| \, 1_{B_i(0)}$。由于 $\mu(B_i(0)) < \infty$，由 Hölder 不等式可知 $f_i \in L^1(\mu)$。$f_i$ 单调递增到 $|f|$。因此它们在每个立方体上的平均值趋向于 $|f|$ 的平均值，且 $M_d^\mu f_i$ 递增到 $M_d^\mu f$。单调收敛把该估计带到极限。
:::

第 1 部分中的常数 $1$ 是最优的，$f = 1_{[0, 1)}$ 在 $\alpha \to 1$ 时说明了这一点。常数 $p'$ 在 $p \to 1$ 时的增长与 $\frac{1}{p - 1}$ 相同，由 @exr:hmx-dyadic-constant 可知其不能更小。

## 停时立方体

最大立方体对勒贝格测度还有一条性质。设 $f \in L^1(\mathbb{R}^n)$。函数 $|f|$ 在立方体 $Q$ 上的平均值至多为 $\lVert f \rVert_1 / |Q|$，所以平均值超过 $\alpha$ 的立方体边长有界，极大者存在。我们称它们为 $f$ 在高度 $\alpha$ 处的停时立方体：从大立方体向它的子立方体下降时，平均值第一次超过 $\alpha$ 就停下。停时立方体 $Q$ 的父立方体 $Q'$ 的平均值至多为 $\alpha$，且 $|Q'| = 2^n |Q|$。所以
$$ \alpha < \frac{1}{|Q|} \int_Q |f| \, dx \le 2^n \alpha . $$ {#eq:hmx-stopping}
不包含停时立方体中任何一点的二进制立方体，其平均值至多为 $\alpha$。包含 $x$ 的立方体很好地收缩到 $x$（@prop:ldiff-nicely），所以
$$ |f(x)| \le \alpha \qquad \text{for almost every } x \text{ outside the stopping cubes.} $$ {#eq:hmx-stopping-outside}
在 @fig:hmx-dyadic 中，较高高度的立方体位于较低高度的立方体之中。

::: figure fig:hmx-dyadic {fig=n13-hmx-dyadic width=0.95}
$[0, 1)^2$ 上的函数在 $1024$ 个小方格上取常数（左图，值越大越深），以及它的停时立方体。高度 $1$ 时有 $15$ 个，高度 $2$ 时有 $22$ 个。每个停时立方体上的平均值都大于 $\alpha$ 且至多为 $4\alpha$。右图的虚线方格是高度 $1$ 的那些立方体。
:::

::: check chk:hmx-dyadic
1. 哪些二进制区间包含点$\frac13$，并满足边长至少为$\frac14$、至多为$2$？
2. 设$\mu$为直线上的质量$1$（位于$0$）与质量$3$（位于$\frac12$）之和，并设$f = 1_{\{0\}}$。求$M_d^\mu f(0)$和$M_d^\mu f(\frac12)$。
3. @thm:hmx-dyadic第2部分的证明在哪里用到$p > 1$？
:::
