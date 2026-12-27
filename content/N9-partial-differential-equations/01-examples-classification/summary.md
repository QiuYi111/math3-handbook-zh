---
title: 本章小结
---

- 偏微分方程的解中含有任意函数。最高阶项的阶数决定方程的阶数，并决定它是否为拟线性的（@def:pcl-order-linear）。
- 平衡律是方程$u_t + \operatorname{div} \mathbf{F} = f$（@prop:pcl-balance）。给通量加上一条定律，就得到输运方程、热方程、波动方程和拉普拉斯方程。
- 在两个变量的情况下，$b^2 - ac$的符号决定方程的类型，且该类型与坐标无关（@def:pcl-types，@prop:pcl-invariant）。在类型恒定的点附近，存在标准形式：$v_{\xi\eta}$、$v_{\eta\eta}$或$v_{\xi\xi} + v_{\eta\eta}$加低阶项（@thm:pcl-canonical）。
- 在$n$个变量的情况下，方程类型由主符号的特征值符号决定（@def:pcl-symbol，@def:pcl-types-n，@prop:pcl-sylvester）。
- 若曲面不是特征曲面，柯西数据和方程给出曲面上的全部二阶导数（@def:pcl-characteristic-surface，@prop:pcl-cauchy-data）。
- 若一个问题恰有一个解，且该解连续依赖于数据，则称该问题为适定的（@def:pcl-well-posed）。拉普拉斯方程的柯西问题不是适定的（@prop:pcl-hadamard）。
- 阶为$1$、关于$x$、系数和数据均为全纯的线性方程$u_t = Lu$，对$|t| < \delta/(eC)$有解$\sum t^k L^k u_0/k!$，且没有其他全纯解（@thm:pcl-kovalevskaya）。能对$u_{tt}$求解的二阶方程具有这种形式（@cor:pcl-second-order）。
- 对于热方程，$t = 0$是特征曲面，数据$1/(1 + x^2)$给出的级数对每个$t \ne 0$都发散（@prop:pcl-heat-diverges）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $D^\alpha u$ | $u$ 按多指标$\alpha$求得的偏导数 | @sec:pcl-opening |
| $\nu$ | 边界的向外单位法向量，或曲面的单位法向量 | @sec:pcl-models |
| $Q$ | 二阶项构成的二次型$a p^2 + 2b\, pq + c q^2$ | @sec:pcl-two-variables |
| $\sigma(x, \xi)$ | 线性算子的主符号 | @sec:pcl-principal-symbol |
| $n_+$ | 二阶主符号的矩阵的正特征值个数，计重数 | @sec:pcl-principal-symbol |
| $n_-$ | 二阶主符号的矩阵的负特征值个数，计重数 | @sec:pcl-principal-symbol |
| $n_0$ | 2阶主符号矩阵的特征值0的重数 | @sec:pcl-principal-symbol |
| $P_r$ | 半径为$r$的多圆盘关于 0 | @sec:pcl-kovalevskaya |
| $\lVert v \rVert_r$ | $v$在$P_r$上的最大分量大小 | @sec:pcl-kovalevskaya |
