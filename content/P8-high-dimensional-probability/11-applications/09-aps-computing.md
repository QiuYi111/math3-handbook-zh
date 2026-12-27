---
title: 计算
---

该程序 @eq:aps-program 经过变量替换后成为线性规划，任何线性规划求解器都可以处理。当 $n$ 较大时，少量迭代就足够。它使用两个容易计算的映射。第一个映射使每个坐标的绝对值变小。
$$ S(z)_i = \operatorname{sgn}(z_i) \, ( \lvert z_i \rvert - 1 )_+ , $$ {#eq:aps-soft}
第二个是对 $Az = b$ 的解的正交投影。若 $A$ 的秩为 $m$，它就是 $P(v) = v - A^{\mathsf T} (AA^{\mathsf T})^{-1} (Av - b)$。该迭代方法是 Douglas 和 Rachford [@douglasrachford1956; @lionsmercier1979] 的分裂方法。

::: algorithm alg:aps-l1 (最小 $\ell^1$ 范数)
1. 给定一个秩为$m$的$m \times n$矩阵$A$，一个向量$b$和一个数$\eta > 0$
2. 设 $z = 0$
3. 重复以下步骤
4. | 设 $x = S(z)$
5. | 设 $y = P(2x - z)$
6. | 若 $\lvert y - x \rvert \le \eta$，则返回 $y$
7. | 将$z$替换为$z + y - x$
:::

点 $x$ 在大多数步中有很多零坐标，而 $y$ 满足 $Ay = b$。当两者一致时，该点就是该程序的解。下面的界带有误差地说明了这一点，因此停止规则是可靠的。

::: proposition prop:aps-stopping (停止规则) {lean="none: not in Mathlib"}
设 $x$ 和 $y$ 为 @alg:aps-l1 的某一步中的两个点，并设 $d = \lvert y - x \rvert$。对每个满足 $Au = b$ 的 $u$，
$$ \lVert y \rVert_1 \le \lVert u \rVert_1 + d \, \big( 2 \sqrt n + \lvert u - y \rvert \big) . $$ {#eq:aps-stopping}
:::

::: proof
设 $v = z - x$。由 @eq:aps-soft，对所有 $i$ 有 $\lvert v_i \rvert \le 1$，且当 $x_i \ne 0$ 时 $v_i = \operatorname{sgn} x_i$。因此 $\langle v, x \rangle = \lVert x \rVert_1$ 且 $\langle v, u \rangle \le \lVert u \rVert_1$。由于 $2x - z = x - v$，向量 $y - (x - v)$ 与包含 $u - y$ 的 $\ker A$ 正交。故 $\langle v, u - y \rangle = \langle x - y, u - y \rangle \ge - d \lvert u - y \rvert$，并且
$$ \lVert u \rVert_1 \ge \langle v, x \rangle + \langle v, y - x \rangle + \langle v, u - y \rangle \ge \lVert x \rVert_1 - d \sqrt n - d \lvert u - y \rvert . $$
最后 $\lVert x \rVert_1 \ge \lVert y \rVert_1 - d \sqrt n$。
:::

$\lvert y - x \rvert$ 趋于 $0$ 是 Lions 和 Mercier 关于该方法的定理，我们不加证明地使用它 [@lionsmercier1979]。在 @eq:aps-soft 中，阈值 $1$ 适用于坐标量级为 $1$ 的向量。对于其他数据，先把 $b$ 除以一个数。

在程序中，先把 $A$ 的行正交归一化，这不会改变解。随机向量 $x$ 有 $s$ 个随机位置取 $N(0, 1)$ 值。矩阵 $A$ 是高斯矩阵，对每个 $x$ 都是新的。若最后的 $y$ 到这个向量的距离不超过其长度的 $0.001$ 倍，则本次运行成功。这里 $\eta = 10^{-5}$。当 $n = 1{,}000$、$s = 10$、$m = 160$ 时，测试的十个向量全部找到，其中九个用了不到 $600$ 步，一个用了 $2{,}103$ 步。表中给出 $n = 200$ 和 $s = 10$，每个 $m$ 对应 $50$ 个向量，最多 $1{,}000$ 步。

| $m$ | $20$ | $30$ | $40$ | $50$ | $60$ | $70$ |
| --- | --- | --- | --- | --- | --- | --- |
| 成功次数 | $0$ | $2$ | $26$ | $46$ | $50$ | $50$ |

这里的界 @eq:aps-descent-width 为 $72.4$，而最优的 $\tau$ 给出 $40.8$。对于小矩阵，用测试把算法与完全搜索进行比较。线性规划有一个解至多有 $m$ 个非零坐标，因此当 $m = 3$、$n = 7$ 时，只需解 $\binom73 = 35$ 个方程组。

协方差不需要迭代，只有 $\Sigma_N - \Sigma$ 的范数例外，它由程序用幂法求得。对于 $\mathbb{R}^{100}$ 中的高斯向量，用 $100$、$1{,}000$ 和 $10{,}000$ 个点得到的误差分别为 $3.11$、$0.68$ 和 $0.20$。

::: check chk:aps-computing
1. 当 $b = 0$ 时，算法会怎样？
2. 设 $n = 2$，$A = (3, 1)$，$b = 3$。从 $z = 0$ 开始做第一步。
3. 算法停止时，$y$ 离实验中点 $x$ 很远。这是算法的错误吗？
:::
