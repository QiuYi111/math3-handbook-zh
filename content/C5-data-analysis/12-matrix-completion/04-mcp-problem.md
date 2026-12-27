---
title: 补全问题
---

本节提出问题，说明低秩不足以保证结果，以及核范数在什么条件下能精确恢复隐藏的条目。

## 抽样

::: definition def:mcp-sampling (抽样算子)
设$\Omega \subseteq \{1, \dots, m\} \times \{1, \dots, n\}$为一组位置。**采样算子**$P_\Omega$保留$\Omega$中的元素，并将其余元素设为零：当$(i, j) \in \Omega$时为$P_\Omega(A)_{ij} = A_{ij}$，否则为$0$。其补集是$P_{\Omega^\perp} = I - P_\Omega$。在伯努利模型中，每个位置独立地以概率$q$出现在$\Omega$中。
:::

::: lean def:mcp-sampling
:::

$P_\Omega$是$\mathbb{R}^{m \times n}$在消失于$\Omega$的矩阵上的正交投影：$P_\Omega^2 = P_\Omega$和$\langle P_\Omega(A), B \rangle = \langle A, P_\Omega(B) \rangle$。@sec:mcp-opening的掩码遵循伯努利模型，参数为$q = f$。

已知一个低秩未知矩阵 $M$ 的样本 $P_\Omega(M)$，自然的问题是寻找与这些样本一致且秩最小的矩阵。秩不具备凸性，因此该问题一般情况下是困难的。其凸松弛形式为
$$ \text{minimize } \lVert Z \rVert_* \quad \text{subject to} \quad P_\Omega(Z) = P_\Omega(M) . $$ {#eq:mcp-nuclear-min}

## 无法完成的矩阵

::: proposition prop:mcp-unrecoverable (不可恢复的矩阵)
令 $\Omega$ 服从伯努利模型，以 $q < 1$ 作为 $\mathbb{R}^{m \times n}$ 中的参数。

1. 对于$M = e_1 e_1^{\mathsf T}$，以概率$1 - q$有$P_\Omega(M) = P_\Omega(0)$。在该事件上，没有任何规则将样本映射到矩阵，既对$M$返回$M$，又对$0$返回$0$。
2. 若$\Omega$在第$i$行没有位置，且$M$的第$i$行不为零，那么把$M$的第$i$行加倍得到的矩阵$M'$满足$M' \ne M$、$\operatorname{rank} M' = \operatorname{rank} M$和$P_\Omega(M') = P_\Omega(M)$。第$i$行为空的概率是$(1 - q)^n$。
:::

::: lean prop:mcp-unrecoverable
:::

证明见@exr:mcp-unrecoverable。第一部分说明：非零元素集中在少数几个位置的矩阵需要观测几乎全部位置。第二部分说明：每行和每列都必须有一个样本。由并集界，全部$m$行都至少有一个样本的概率不低于$1 - m (1 - q)^n \ge 1 - m e^{-q n}$，这要求$q n$的数量级为$\log m$。因此，即使对秩为一的矩阵（就像优惠券收集问题），也需要大约$n \log n$个样本。

@fig:mcp-coherent展示了在$f = \frac12$时种子为12的$10 \times 10$掩码上的两种秩为一的矩阵。掩码观测了47个元素，但不包括$(1, 1)$。矩阵$e_1 e_1^{\mathsf T}$看起来就是零。矩阵$x y^{\mathsf T}$的元素为$\pm 1$，每行和每列都有一个样本。它的样本确定了乘积$x_i y_j$；沿着一串样本，可以确定$x$和$y$的每个符号（至多相差一个共同的符号），而这个共同符号不改变$x y^{\mathsf T}$。

::: figure fig:mcp-coherent {fig=c5-mcp-coherent width=0.9}
两个秩为一的$10 \times 10$矩阵，圆点标出观测到的47个元素。(a)$e_1 e_1^{\mathsf T}$，其唯一的非零元素被隐藏。(b)$x y^{\mathsf T}$，元素为$+1$（蓝色）和$-1$（橙色），符号由种子7生成。
:::

## 不相干性

两个矩阵的区别在于，它们的行空间和列空间与坐标向量的距离有多远。

::: definition def:mcp-incoherence (一致性)
设$\mathcal{U}$是$\mathbb{R}^n$的子空间，维数为$r \ge 1$，其正交投影为$P_{\mathcal U}$。它的相干性是
$$ \mu(\mathcal{U}) = \frac{n}{r} \max_{1 \le i \le n} \lVert P_{\mathcal U} e_i \rVert^2 . $$
它满足$1 \le \mu(\mathcal{U}) \le n / r$。相干性小的子空间是**不相干的**；矩阵的行空间和列空间相干性小，称为**不相干性**。
:::

::: lean def:mcp-incoherence
:::

这些界成立，是因为$\sum_i \lVert P_{\mathcal U} e_i \rVert^2 = \operatorname{tr} P_{\mathcal U} = r$，所以最大项至少为$r / n$，且$\lVert P_{\mathcal U} e_i \rVert \le 1$。$e_1$的张成空间有最大的相干性$n$。$(1, \dots, 1)$的张成空间（它包含$x y^{\mathsf T}$的各列）有最小的相干性1。

## 恢复定理

下一个定理是Recht给出的Candès和Recht结果的形式。我们不给出证明。其中$M$具有紧凑的SVD$U \Sigma V^{\mathsf T}$，而$\lVert A \rVert_\infty$是最大的$|A_{ij}|$。

::: theorem thm:mcp-recovery (精确恢复定理) {lean="none: the proof uses the noncommutative Bernstein inequality and the golfing scheme, and Mathlib has no concentration inequalities for random matrices"}
设$M \in \mathbb{R}^{n_1 \times n_2}$的秩为$r$，且满足$n_1 \le n_2$。假设其列空间与行空间的相干性至多为$\mu_0$，且满足$\lVert U V^{\mathsf T} \rVert_\infty \le \mu_1 \sqrt{r / (n_1 n_2)}$。设$\Omega$在$m$个位置上均匀随机选取。若对某个$\beta > 1$，
$$ m \ge 32 \max(\mu_1^2, \mu_0) \, r (n_1 + n_2) \, \beta \log^2 (2 n_2) , $$
则 $M$ 是 @eq:mcp-nuclear-min 的唯一解，概率至少为 $1 - 6 \log(n_2) (n_1 + n_2)^{2 - 2\beta} - n_2^{2 - 2\sqrt\beta}$ [@recht2011]。
:::

样本数量为$r (n_1 + n_2)$，即自由度的阶，乘以$\log^2 n_2$和相干性常数。命题@prop:mcp-unrecoverable的第二部分表明，因子$\log n_2$无法去掉。Candès和Tao证明，当$n_1 = n_2 = n$时，需要数量级为$\mu_0 n r \log n$的样本，所以该定理接近最优[@candes2010]。该定理均匀地抽取$m$个位置，而我们的掩码以概率$q$独立保留每个位置。如果$q$略大于$m / (n_1 n_2)$，例如$q n_1 n_2 \ge 2 m$，则掩码以高概率至少保留$m$个位置。于是该定理对这些掩码也以略小的概率成立[@candes2010]。

@fig:mcp-phase在模拟的$30 \times 30$矩阵$A B^{\mathsf T}$上检验了该定理，矩阵的秩为$r$，其中$A$和$B$服从标准正态分布（种子为$1000 r + t$），掩码由种子$2000 r + t$生成，试验次数为$t = 0, \dots, 4$。对@sec:mcp-soft-impute使用很小的最后惩罚执行软填充，可以逼近@eq:mcp-nuclear-min。在全部五次试验中，秩为1的矩阵都在$f = 0.5$时被恢复。秩为6的矩阵只有在$f = 0.9$时，才在全部五次试验中被恢复。边界位于自由度计数的右侧，正如定理所述。

::: figure fig:mcp-phase {fig=c5-mcp-phase width=0.95}
模拟恢复秩为$r$的$30 \times 30$矩阵，在观测比例为$f$时：五次试验中相对误差低于$10^{-3}$的次数。虚线表示$r (2n - r) / n^2$，即自由度的比例。
:::

::: check chk:mcp-problem
1. 求$e_1 + e_2$在$\mathbb{R}^4$中的张成空间的相干性。
2. 一个$100 \times 100$掩码满足$q = 0.05$。求至少有一行为空的概率的上界。
3. 为何定理需要对行空间和列空间都给出条件？
:::
