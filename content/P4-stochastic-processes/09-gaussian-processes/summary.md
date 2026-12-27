---
title: 本章小结
---

- 集合上的协方差函数是对称函数，其矩阵为半正定矩阵。每个协方差函数与每个均值一起，属于一个高斯过程，该过程的有限维分布是唯一的（@thm:gpr-existence）。
- 非负系数的和、乘积、逐点极限以及时间变换都给出新的协方差函数（@prop:gpr-closure）。
- 协方差在对角线上连续意味着均方连续。它并不使路径连续（@lem:gpr-mean-square）。
- 对于高斯过程，弱平稳性和严格平稳性一致。在$\mathbb{R}$上的连续平稳协方差是有限对称测度的余弦变换（@prop:gpr-stationary，@thm:gpr-spectral）。
- 一个在概率意义下连续的平稳高斯马尔可夫过程具有协方差 $\sigma^2 e^{-\lambda |s - t|}$，当满足 $\sigma, \lambda > 0$ 时，这就是奥尔斯坦-乌伦贝克过程，它是布朗运动的一个时间变换（@prop:gpr-doob，@prop:gpr-ou-time-change）。
- 布朗桥$B_t - tB_1$与$B_1$相互独立，其分布是$B$在给定$|B_1| \le \varepsilon$条件下的分布律当$\varepsilon \to 0$（@prop:gpr-bridge）时的极限。分数布朗运动在$0 < H < 1$（@prop:gpr-fbm）下存在。
- 以$[0, 1]$为参数集、路径连续且协方差连续的中心化高斯过程，在均方意义下是固定函数乘以相互独立的正态变量的级数（@thm:gpr-karhunen-loeve）。
- 给定具有可逆矩阵$A$的噪声值，高斯过程仍然是高斯分布，其均值和协方差具有显式表达式（@thm:gpr-posterior）。带宽的性能完全取决于所选择的协方差函数。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $K(s, t)$, $m(t)$ | 协方差函数和均值 | @sec:gpr-covariance |
| $r(h)$ | 平稳过程在间隔$h$处的协方差 | @sec:gpr-stationary |
| $\ell$ | 平方指数协方差的长度 | @sec:gpr-covariance |
| $\mu$ | 谱测度 | @sec:gpr-stationary |
| $\sigma$, $\lambda$ | 奥尔斯坦-乌伦贝克过程的标准差和速率 | @sec:gpr-ou |
| $H$, $K_H$ | 分数布朗运动的赫斯特指数与协方差 | @sec:gpr-bridge |
| $\lambda_k$, $e_k$, $Z_k$ | 特征值、特征函数及展开系数 | @sec:gpr-karhunen |
| $\hat m_y$, $\hat K$ | 给定$y$时的均值和协方差 | @sec:gpr-regression |
| $\theta$ | 协方差的参数 | @sec:gpr-regression |
