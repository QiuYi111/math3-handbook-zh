---
title: 本章小结
---

- 载荷是中心化数据 $X_c = U \Sigma V^{\mathsf T}$ 的右奇异向量，得分是 $X_c V_k = U_k \Sigma_k$，且 $\lambda_j = \sigma_j^2 / (n - 1)$（@def:eym-scores，@eq:eym-s-from-svd）。
- 用 $k$ 个成分重构就是截断奇异值分解，平方误差为 $(n - 1) \sum_{j > k} \lambda_j$（@prop:eym-reconstruction-error）。
- 一个程序计算$X_c$的奇异值分解，从未形成$S$，这会使得比值$\sigma_1 / \sigma_j$（@alg:eym-pca）平方。当变量数量多于行数时，它可以使用Gram矩阵$X_c X_c^{\mathsf T}$（@prop:eym-gram-trick）。
- 成分数由方差所占比例、碎石图（@def:eym-scree）、Kaiser 准则或平行分析（@alg:eym-parallel）确定。对于手写数字数据，80% 的方差占比给出 13 个成分，Kaiser 准则给出 14 个，平行分析给出 9 个，而碎石图没有明显的拐点。
- 酉不变范数是奇异值的对称规范函数（@def:eym-symmetric-gauge、@prop:eym-ui-gauge），而规范函数关于绝对值是单调的（@prop:eym-gauge-monotone）。
- Eckart–Young–Mirsky 定理：在每种酉不变范数下，截断奇异值分解 $A_k$ 都是秩不超过 $k$ 的最佳近似。其误差等于奇异值尾部的范数（@thm:eym-mirsky-approximation、@cor:eym-ky-fan、@cor:eym-nuclear）。在 Frobenius 范数下，当 $\sigma_k > \sigma_{k+1}$（@thm:eym-frobenius-unique）时，它是唯一的。
- 按最大主角的正弦来衡量（@thm:eym-direction-stability），样本主子空间与真实主子空间的偏差不超过 $\lVert S - \Sigma \rVert_2 / \delta$。
- 平方距离矩阵恰好来自某些点时，它的双中心化矩阵是半正定矩阵（@def:eym-double-centring、@thm:eym-torgerson）。经典多维尺度法保留 $B$ 的前几个特征向量，在 Frobenius 范数下最优，并且当距离来自某些点时给出主得分（@def:eym-classical-mds、@thm:eym-mds-optimal、@alg:eym-mds）。
- 双标图把得分和载荷画在同一个平面上。概率主成分的最大似然估计就是奇异值分解（@def:eym-ppca、@thm:eym-ppca）。一个离群点就可能使成分发生很大变化。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V_k$ | 前 $k$ 个载荷组成的 $p$×$k$ 矩阵 | @sec:eym-svd |
| $A_k$ | 矩阵 $A$ 的秩为 $k$ 的截断奇异值分解 | @sec:eym-svd |
| $\Phi(x)$ | 一个对称的范数函数，是$\mathbb{R}^\nu$上的一个范数，具有在变量排列和符号变化下的不变性 | @sec:eym-milestone |
| $\lVert A \rVert_*$ | 矩阵的核范数，其奇异值之和 | @sec:eym-milestone |
| $B$ | 矩阵 $D$ 的平方距离矩阵的双重中心化矩阵 $-JDJ/2$ | @sec:eym-mds |
