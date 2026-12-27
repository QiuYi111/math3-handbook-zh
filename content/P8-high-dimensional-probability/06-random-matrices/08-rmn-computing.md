---
title: 计算
---

如果只需要最大和最小的奇异值，反复相乘就够了。把 $S = A^{\mathsf T} A$ 多次作用于随机方向 $x$。$x$ 在最大特征值对应的方向 $s_1(A)^2$ 上的分量增长最快。求最小奇异值时，改用 $S^{-1}$。

::: algorithm alg:rmn-singular (最大与最小奇异值)
1. 给定 $m \times n$ 矩阵 $A$、其秩为 $n$、步数 $k$
2. 取随机单位向量 $x \in \mathbb{R}^n$，令 $y = x$，并令 $S = A^{\mathsf T} A$
3. 计算矩阵 $S = L L^{\mathsf T}$ 的 Cholesky 因子 $L$
4. 重复 $k$ 次
5. | 集合 $x = Sx$ 并将其长度 $x$ 除以长度
6. | 解 $L L^{\mathsf T} z = y$，并令 $y = z / \lvert z \rvert$
7. 返回 $\lvert Ax \rvert$ 和 $\lvert Ay \rvert$
:::

由 @eq:rmn-extreme，结果满足 $\lvert Ax \rvert \le s_1(A)$ 和 $\lvert Ay \rvert \ge s_n(A)$。该误差界不需要奇异值之间有间隙。

::: proposition prop:rmn-power (幂法的误差) {lean="none: a computation with a random start"}
设 $x$ 为 @alg:rmn-singular 经过 $k$ 步后的结果。以至少 $\frac12$ 的概率（针对初始向量）
$$ (4n)^{-1/(4k+2)} \, s_1(A) \le \lvert Ax \rvert \le s_1(A) . $$ {#eq:rmn-power}
:::

::: proof
设 $\theta$ 为初始向量，设 $u_1, \ldots, u_n$ 为正交基，满足 $S u_i = \lambda_i u_i$ 和 $\lambda_1 = s_1(A)^2$，并令 $b_i = \langle \theta, u_i \rangle^2$。$b_i$ 之和为 $1$。由于 $x$ 是 $S^k \theta$ 除以它的长度，
$$ \lvert Ax \rvert^2 = \langle Sx, x \rangle = \frac{\sum_i b_i \lambda_i^{2k+1}}{\sum_i b_i \lambda_i^{2k}} \ge \Big( \sum_i b_i \lambda_i^{2k+1} \Big)^{1/(2k+1)} \ge b_1^{1/(2k+1)} \lambda_1 . $$
第一个不等式是对权重 $b_i$ 应用 Jensen 不等式（@prop:lsp-jensen）：$\sum b_i \lambda_i^{2k} \le \big( \sum b_i \lambda_i^{2k+1} \big)^{2k/(2k+1)}$。与 @thm:rmn-smallest 的证明一样，以至少 $\frac12$ 的概率有 $b_1 \ge \frac{1}{4n}$。再开方。
:::

对于 $n = 250$ 和 $k = 100$，该因子为 $0.983$。求最小值时取 $\mu_i = 1/\lambda_i$，使 $\lvert Ay \rvert^2 = \sum_i b_i \mu_i^{2k-1} / \sum_i b_i \mu_i^{2k}$。用同样的证明、换成这两个指数，同样以至少 $\frac12$ 的概率得到 $\lvert Ay \rvert \le (4n)^{1/(4k)} s_n(A)$。

@prop:rmn-packing 的证明会尽可能多地加点。程序只能尝试一部分点。

::: algorithm alg:rmn-net (随机搜索球面网格)
1. 给定$n$、$\varepsilon > 0$以及失败次数$R$
2. 从空列表开始
3. 重复，直到连续 $R$ 次抽取失败
4. | 从 $S^{n-1}$ 中均匀抽取一点 $\theta$
5. | 如果列表中的每个 $x$ 满足 $\lvert \theta - x \rvert \ge \varepsilon$，就将 $\theta$ 添加到列表中
6. | 否则这次抽取失败
7. 返回列表
:::

所有距离至少为$\varepsilon$，所以由@prop:rmn-volume可知，程序至多在$(1 + 2/\varepsilon)^n$个点处停止。这个列表是所有尝试过的点的网，但不一定是球面的网。如果球面上与列表中各点距离都不小于$\varepsilon$的点所占面积比例为$\eta$，那么接下来的$R$次抽取全部失败的概率是$(1 - \eta)^R$。

取$\varepsilon = \frac14$和$R = 10{,}000$，运行一次后在平面上得到$18$个点，在$\mathbb{R}^3$中得到$136$个点，在$\mathbb{R}^4$中得到$808$个点。界$9^n$的取值分别为$81$、$729$和$6{,}561$。在$10{,}000$个额外的随机点中，前两个列表覆盖了全部点，第三个列表遗漏了$4$个。对于@ex:rmn-signs的$250$列，网太大了，而@alg:rmn-singular根本不需要网。

::: check chk:rmn-computing
1. 如果$A$是单位矩阵，@alg:rmn-singular对$\lvert Ax \rvert$会返回什么？
2. 当因子取$0.99$、且$n = 250$时，@eq:rmn-power给出的步数$k$是多少？
3. 球面$S^0$有两个点。对于$n = 1$和$\varepsilon = 1$，@alg:rmn-net可以返回哪些列表？其中哪些是网？
:::
