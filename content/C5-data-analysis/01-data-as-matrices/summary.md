---
title: 本章小结
---

- 数据矩阵$X \in \mathbb{R}^{n \times p}$每行一个项目，每列一个变量。342只完整的企鹅构成一个$342 \times 4$矩阵。
- 一个分类变量通过独热编码进入$X$。带有截距时，一组完整的$k$指示变量的秩为$k$，而非$k + 1$（@prop:dmx-one-hot-rank）。
- 标准化数据$Z = X_c D_s^{-1}$的协方差就是其相关矩阵$R = D_s^{-1} S D_s^{-1}$，且$R$不随单位变化（@prop:dmx-correlation-scaling）。主成分则会改变：原始企鹅体重贡献了 99.99% 的方差，标准化后的第一主成分贡献 68.84%。
- 马哈拉诺比斯距离使用$S^{-1}$，在可逆仿射变换下不变（@thm:dmx-mahalanobis-invariance）。用$S$的乔列斯基分解因子白化，可将其化为欧几里得距离（@prop:dmx-whitening）。
- 平方距离可由格拉姆矩阵得到，$D = g \mathbf{1}^{\mathsf T} + \mathbf{1} g^{\mathsf T} - 2G$（@thm:dmx-gram-distance）。有些距离矩阵，例如星形图的路径长度，并不来自任何点。
- 数值可能完全随机缺失、随机缺失或非随机缺失（@def:dmx-missing-mechanisms）。均值填补将方差缩小为$(m - 1)/(n - 1)$倍（@prop:dmx-mean-imputation）。
- 球占立方体的比例趋近于零（@prop:dmx-ball-volume）；当坐标独立时，随着$d$增大，一点到各点的距离都变得几乎相等（@thm:dmx-distance-concentration）。数字等实际数据则集中得多。
- $R$的散点图矩阵、平行坐标图和热力图显示了超过两列的数据，每幅图都是一个投影，可能会隐藏结构。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\bar{x}$ | 各行的均值 | @sec:dmx-opening |
| $X_c$ | 中心化数据$X - \mathbf{1} \bar{x}^{\mathsf T}$ | @sec:dmx-opening |
| $S$ | 样本协方差矩阵 | @sec:dmx-opening |
| $E$ | 一种独热编码 | @sec:dmx-variables |
| $D_s$ | 标准差的对角矩阵 | @sec:dmx-scaling |
| $Z$ | 标准化数据 | @sec:dmx-scaling |
| $R$ | 样本相关矩阵 | @sec:dmx-scaling |
| $d_M(x, y)$ | 马哈拉诺比斯距离 | @sec:dmx-distances |
| $G$ | 格拉姆矩阵$X X^{\mathsf T}$ | @sec:dmx-distances |
| $D$ | 平方距离矩阵 | @sec:dmx-distances |
| $J$ | 中心化矩阵 $I - \frac1n \mathbf{1} \mathbf{1}^{\mathsf T}$ | @sec:dmx-distances |
| $V_d$ | $\mathbb{R}^d$中单位球的体积 | @sec:dmx-dimension |
