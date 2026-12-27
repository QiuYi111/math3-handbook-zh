---
title: 本章小结
---

- 靠近曲面的多面体，其面积不必接近曲面的面积（@ex:arco-lantern）。
- 线性映射的雅可比式$J_L$是格拉姆行列式的根，或是各余子式的平方和的根。对于$m \le N$，它等于$\mathcal{H}^m$（@prop:arco-linear）。
- 面积公式（@thm:arco-area）：$\int_A Jf$是$A$位于$y$上方的点数的积分。对于单射$f$，其值为$\mathcal{H}^m(f(A))$。
- 长度、图像的面积、球面的测度$\sigma$以及子流形的体积，都是豪斯多夫测度（@prop:arco-surfaces）。
- *Eilenberg 不等式*（@thm:arco-eilenberg）用集合自身的测度来估计它的切片。
- *余面积公式*（@thm:arco-coarea）：$\int_A Jf$是各切片$A \cap f^{-1}(y)$的测度的积分。测度为$0$的集合，对几乎每个$y$而言，其切片测度为$0$。
- 管在几乎每个$r$（@prop:arco-tubes）处的体积导数为$\mathcal{H}^{n-1}(\{d = r\})$。
- 凸体的面积是其平均投影面积的$\frac{n \omega_n}{\omega_{n-1}}$倍（@thm:arco-cauchy）。在空间中，这个因子是$4$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $J_L$ | 线性映射$L$的雅可比式，即$L^{\mathsf T} L$或$L L^{\mathsf T}$的行列式的平方根 | @sec:arco-jacobian |
| $Jf$ | 利普希茨映射$f$的雅可比式，是其定义域上的一个函数 | @sec:arco-jacobian |
| $\int^* g$ | 可能不可测的函数的上积分 | @sec:arco-eilenberg |
| $\pi_e$ | 到单位向量$e$的正交补空间上的正交投影 | @sec:arco-cauchy |
