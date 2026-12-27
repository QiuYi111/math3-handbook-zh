---
title: 本章小结
---

- 具有$S^k \times S^k$对称性的超曲面是四分之一平面中的一条曲线，其面积是带权重$(uv)^k$的长度（@prop:scon-weight）。锥对应对角线，代价为$\frac{\sqrt2}{2k+1}$。
- 面积的二阶变分为$\int_M \lvert \nabla \varphi \rvert^2 - \lvert A \rvert^2 \varphi^2$（@thm:scon-second-variation）。周长极小化者的正则部分是稳定的（@prop:scon-minimizer-stable）。
- 满足$\lvert A \rvert^2 = c / r^2$的极小锥是稳定的，当且仅当$c \le \frac{(n-3)^2}{4}$（@prop:scon-cone-stability）。
- 在极小超曲面上，$\frac12 \Delta \lvert A \rvert^2 = \lvert \nabla A \rvert^2 - \lvert A \rvert^4$（@thm:scon-simons-identity）。
- 对于$3 \le n \le 7$，除顶点外光滑的稳定极小锥是超平面（@thm:scon-stable-cones）。
- 在$\mathbb{R}^n$中，当$n \le 7$时，周长极小化者的边界是光滑的。当$n = 8$时，奇点是孤立的；当$n \ge 9$时，奇点集的维数至多为$n - 8$（@thm:scon-regularity）。
- 以$S^k \times S^k$为顶点的锥体在$k \ge 3$情况下具有最小面积，因为其场的散度在每侧均有符号（@thm:scon-simons）。因此维度$8$是紧的（@cor:scon-sharp）。
- 在整个$\mathbb{R}^m$上，当$m \le 7$时（@thm:scon-bernstein），最小曲面方程的解是仿射的；如果梯度有界，对每个$m$也如此（@thm:scon-moser）。在$\mathbb{R}^8$上存在其他解（@rem:scon-nonaffine）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $M_\gamma$ | 四分之一平面中曲线$\gamma$上方的超曲面 | @sec:scon-opening |
| $A$, $\lvert A \rvert$ | 超曲面的第二基本形式，以及主曲率平方和的平方根 | @sec:scon-second-variation |
| $H$ | 平均曲率，主曲率之和 | @sec:scon-second-variation |
| $Q(\varphi)$ | 在方向 $\varphi$ 上面积的二阶变分 | @sec:scon-second-variation |
| $\delta_i f$ | 梯度$f$沿超曲面的$i$分量 | @sec:scon-simons-identity |
| $\lvert \nabla A \rvert$ | 二阶基本形式的导数的长度 | @sec:scon-simons-identity |
| $\xi$ | 施蒙斯锥的场 $\nabla f / \lvert \nabla f \rvert$ | @sec:scon-simons-cone |
| $\lambda_1(R)$ | 锥体环$1 < r < R$上二阶变分的第一个特征值 | @sec:scon-computing |
