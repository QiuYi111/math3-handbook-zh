---
title: 本章小结
---

- 一个随机矩阵的元素都不小于0，且各列之和为1。它把概率向量映射到概率向量，马尔可夫链$\mathbf{x}_{k+1} = P\mathbf{x}_k$则一步步追踪随机过程的概率变化。
- 每个随机矩阵都有特征值1，且它的每个特征值都满足$|\lambda| \le 1$。稳态是一个满足$P\mathbf{q} = \mathbf{q}$的概率向量。
- 如果$P$的某个幂次含正项，则称这条链是正规的。这时稳态唯一，从任何初始状态出发，链都会收敛到该稳态，误差按$|\lambda_2|^k$的速率减小。
- 页秩是随机浏览者以概率$\alpha$遵循链接，其余情况则随机跳转时所对应的矩阵$G = \alpha M + \frac{1 - \alpha}{n}J$的稳态。其其他特征值的绝对值至多为$\alpha$，因此在任何网页上，幂法收敛速度为$\alpha^k$。
- 图的关联矩阵$B$在每条边上取差值。拉普拉斯矩阵$L = D - A = B^{\mathsf T}B$是对称且半正定的，在边上具有形式$\mathbf{x}^{\mathsf T}L\mathbf{x} = \sum (x_i - x_j)^2$。
- $L$的零度为图中的连通分支个数。第二小特征值衡量连通图的连接有多紧密，其特征向量的符号暗示了一种割。
- 系统$\mathbf{x}' = A\mathbf{x}$对每个特征对都有解$e^{\lambda t}\mathbf{v}$。当$A$可对角化时，每个解都是$\sum c_ie^{\lambda_it}\mathbf{v}_i$的形式，而特征值决定相图的类型：鞍点、节点、螺线或中心。
- 矩阵指数$e^{tA} = I + tA + t^2A^2/2! + \dots$对每个矩阵都收敛，而$\mathbf{x}(t) = e^{tA}\mathbf{x}_0$是满足$\mathbf{x}(0) = \mathbf{x}_0$的唯一解。当$A = SDS^{-1}$时，$e^{tA} = Se^{tD}S^{-1}$。一般情况下，$e^{A+B} \ne e^Ae^B$。
- 系统$\mathbf{x}' = A\mathbf{x}$在每个特征值的实部都为负时稳定，迭代$\mathbf{u}_{k+1} = A\mathbf{u}_k$在每个特征值都满足$|\lambda| < 1$时稳定。一个实的$2 \times 2$系统稳定，当且仅当$\operatorname{tr} A < 0$和$\det A > 0$。
- 欧拉法将$e^{hA}$替换为$I + hA$。它仅在每个$|1 + h\lambda_i| < 1$成立时才稳定，因此刚性系统需要采用较小的步长。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbf{1}$ | 分量全为1的向量 | @sec:markov-chains |
| $L$ | 图的拉普拉斯矩阵 | @sec:laplacian |
| $e^{tA}$ | 方阵的指数，级数$I + A + A^2/2! + \dots$的和 | @sec:matrix-exponential |
