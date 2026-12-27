---
title: 本章小结
---

- 矩阵补全可找出与低秩矩阵接近的矩阵中的隐藏元素。在数字图像中，当一半像素被隐藏时，它把隐藏元素的误差从列均值法的0.555降至0.406（@sec:mcp-opening）。
- 核范数是奇异值之和。它是谱范数的对偶（@eq:mcp-dual），也是秩在谱单位球上的凸包络（@prop:mcp-fazel）。它在$U_r \Sigma_r V_r^{\mathsf T}$处的次梯度为$U_r V_r^{\mathsf T} + W$，其中$W$与两个子空间都正交，且$\lVert W \rVert_2 \le 1$（@thm:mcp-subdifferential）。它是$\frac12 (\lVert U \rVert_F^2 + \lVert V \rVert_F^2)$在$Z = U V^{\mathsf T}$上的最小值（@thm:mcp-variational）。
- 奇异值阈值化$\mathcal{D}_\lambda$是$\lambda \lVert \cdot \rVert_*$的近邻算子（@thm:mcp-svt）。硬阈值化可用于求解按秩加约束的问题（@sec:mcp-svt）。
- 若矩阵的大部分集中在少数元素上，或掩码存在空行，则无法补全（@prop:mcp-unrecoverable）。对于不相干矩阵，约$r (n_1 + n_2) \log^2 n_2$个均匀采样就足以进行核范数最小化（@thm:mcp-recovery）。
- 软填充填充隐藏项并做阈值化。它在每一步都降低惩罚目标函数，且其迭代序列的每个极限点都是极小化点（@thm:mcp-soft-impute，@alg:mcp-soft-impute）。
- 对$U V^{\mathsf T}$进行交替最小二乘法，对每一行求解一个岭回归（@prop:mcp-als-ridge）。它降低自己的目标函数；该函数始终不低于凸目标函数，且当$k$足够大时，其最小值与凸目标函数相同（@thm:mcp-als-descent）。
- 主成分追踪将矩阵分解为低秩部分和稀疏部分（@prop:mcp-rpca）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lVert A \rVert_*$ | $A$的核范数 | @sec:mcp-nuclear |
| $\langle A, B \rangle$ | 矩阵的内积 $\operatorname{tr}(A^{\mathsf T} B)$ | @sec:mcp-nuclear |
| $\mathcal{D}_\lambda(A)$ | 在$\lambda$处对$A$进行的奇异值阈值化 | @sec:mcp-svt |
| $H_\tau(A)$ | 在$\tau$处对$A$进行的硬阈值化 | @sec:mcp-svt |
| $\Omega$ | 观测位置的集合 | @sec:mcp-problem |
| $P_\Omega$ | 抽样算子 | @sec:mcp-problem |
| $\mu(\mathcal{U})$ | 子空间的相干性 | @sec:mcp-problem |
| $f(Z)$ | 软填充的惩罚目标函数 | @sec:mcp-soft-impute |
| $F(U, V)$ | 交替最小二乘法的目标函数 | @sec:mcp-als |
