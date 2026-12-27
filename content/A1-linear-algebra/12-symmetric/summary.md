---
title: 本章小结
---

- 实对称矩阵的特征值都是实数，而对应于不同特征值的特征向量两两正交（@thm:symmetric-real-eigenvalues）。这两个事实都来自把$A$从点积的一边移到另一边。
- 谱定理：每个实对称矩阵都可分解为$A = Q\Lambda Q^{\mathsf T}$，其中$Q$是由特征向量组成的正交矩阵，$\Lambda$是特征值构成的对角矩阵；特征值重复时结论依然成立（@thm:spectral-real）。反过来，这样的乘积都是对称矩阵。
- 同样的结论写成求和形式：$A = \lambda_1\mathbf{q}_1\mathbf{q}_1^{\mathsf T} + \dots + \lambda_n\mathbf{q}_n\mathbf{q}_n^{\mathsf T}$，即互相垂直的直线上的投影矩阵的组合。$A$的函数作用于特征值：$A^k$、$A^{-1}$和$\sqrt A$有相同的$Q$。
- 在主轴的坐标$\mathbf{y} = Q^{\mathsf T}\mathbf{x}$下，二次型$\mathbf{x}^{\mathsf T}A\mathbf{x}$化为$\lambda_1y_1^2 + \dots + \lambda_ny_n^2$。在平面上，两个特征值的符号决定$\mathbf{x}^{\mathsf T}A\mathbf{x} = 1$是椭圆、双曲线还是两条直线。
- 一个对称矩阵是正定的，当且仅当它的能量$\mathbf{x}^{\mathsf T}A\mathbf{x}$对每个$\mathbf{x} \neq \mathbf{0}$都为正。以下五条判据等价：能量为正、特征值为正、$A = R^{\mathsf T}R$中的$R$列向量线性无关、顺序主子式都为正、主元都为正（@thm:positive-definite-tests）。对半正定矩阵，仅看顺序主子式还不够。
- 正定矩阵有且仅有一个 Cholesky 分解$A = LL^{\mathsf T}$（@thm:cholesky）。该算法约需$\tfrac13 n^3$次运算，是$LU$运算量的一半；它不需要行交换，是判断矩阵是否正定最省力的方法。
- 瑞利商$R(\mathbf{x})$介于最小特征值与最大特征值之间，并在特征向量处取到这两个值（@thm:rayleigh）。向量中的误差$\varepsilon$会给估计值带来$\varepsilon^2$量级的误差。
- 雅可比方法通过平面旋转把矩阵化为对角矩阵。每次旋转使非对角线元素的平方和减少$2a_{pq}^2$；经过几轮扫描后，收敛是二次的。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\bar{\mathbf{x}}$ | 向量的复共轭，即逐项取复共轭 | @sec:real-eigenvalues |
| $\Lambda$ | 特征值的对角矩阵 | @sec:spectral-theorem |
| $Q$ | 以特征向量为列的正交矩阵 | @sec:spectral-theorem |
| $\mathbf{x}^{\mathsf T}A\mathbf{x}$ | $A$的二次型，即在$\mathbf{x}$处的能量 | @sec:principal-axes |
| $LL^{\mathsf T}$ | 正定矩阵的Cholesky分解 | @sec:cholesky |
| $R(\mathbf{x})$ | 对称矩阵在$\mathbf{x}$处的瑞利商 | @sec:rayleigh |
| $\operatorname{off}(A)$ | 非对角线元素平方和的平方根 | @sec:rayleigh |
