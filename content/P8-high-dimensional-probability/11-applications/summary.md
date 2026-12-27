---
title: 本章小结
---

- 对于亚高斯向量，只需与维度同数量级的样本即可以固定相对精度估计协方差矩阵（@thm:aps-covariance）。对于高斯向量，更小数量级的样本是不够的（@prop:aps-covariance-lower）。
- 对于有界向量，最坏情况下的量级为$n \log n$（@thm:aps-covariance-general），而缩放后的基需要对数（@ex:aps-basis）。
- 第一个主成分的求解误差不超过$\Sigma_N$除以间隙（@prop:aps-components）。
- 若扩散只集中在少数方向上，则有效秩可替代维度（@thm:aps-effective-rank）。
- 向量能被精确恢复，当且仅当$A$的核与其下降锥的交集只有$0$（@prop:aps-kernel）。对于高斯矩阵$A$，略多于$w(T)^2$个测量值就足够了（@thm:aps-escape-recovery）。
- 对于$s$-稀疏向量，$w(T)^2$至多约为$2s \log(n/s)$（@lem:aps-descent-width）；对于秩为$r$的矩阵，它至多为$3r(n_1 + n_2 - r)$（@prop:aps-low-rank）。
- 一个大约有$s \log(en/s)$行的随机矩阵，忽略常数因子，几乎保持所有$s$-稀疏向量的长度（@thm:aps-isometry）。然后一个矩阵可以恢复所有这些向量（@thm:aps-isometry-recovery）。
- 一个有界集合的余维数为$m$的随机截面，其平均直径至多为$w(T)/\sqrt m$的量级（@thm:aps-section），并且这限制了有噪声时的误差（@cor:aps-noise）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Sigma$ | 二阶矩矩阵 | @sec:aps-opening |
| $\Sigma_N$ | 从$N$个点的样本中对$\Sigma$的估计值 | @sec:aps-opening |
| $K$ | $X$的投影尾部的界，或其长度的界 | @sec:aps-covariance |
| $r(\Sigma)$ | 有效秩，$\operatorname{tr} \Sigma / \lVert \Sigma \rVert$ | @sec:aps-general |
| $\gamma$ | 第一与第二特征值之间的差距 | @sec:aps-components |
| $D_x$ | 某个范数在$x$处的下降锥 | @sec:aps-recovery |
| $\Delta_A(T)$ | $T$中具有相同测量值的两点之间的最大距离 | @sec:aps-noise |
| $\lVert X \rVert_*$ | 核范数，奇异值之和 | @sec:aps-low-rank |
| $\operatorname{sd}(D)$ | 一个锥体的统计维数 | @sec:aps-low-rank |
