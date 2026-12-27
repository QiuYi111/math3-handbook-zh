---
title: 本章小结
---

- 到闭集的距离在可微处满足程函方程$|\nabla u| = 1$（@prop:phj-distance）。在圆盘中，不存在边界上满足$u = 0$的$C^1$解。
- $F(\nabla u, u, x) = 0$的特征系统是$x' = D_pF$、$z' = p \cdot D_pF$、$p' = -D_xF - pF_z$（@prop:phj-characteristics）。如果数据对所选的斜率不是特征数据，那么在点（@thm:phj-local）附近恰有一个$C^2$解。
- 解族的包络线也是解（@prop:phj-envelope）。
- 到光滑曲线的距离是沿法线量出的长度，最多量到距离为$\frac1\kappa$的焦点处（@prop:phj-eikonal）。对于$x_2 = x_1^2$，第一个焦点是$(0, \frac12)$。
- 对于$u_t + H(\nabla u) = 0$，特征线是斜率恒为$\nabla u$的直线。光滑解可能在有限时间内终止（@prop:phj-smooth）。
- 对于凸超线性函数$H$，函数$L(q) = \max_p (p \cdot q - H(p))$是凸且超线性的，且$H(p) = \max_q (p \cdot q - L(q))$（@prop:phj-duality）。
- 霍普夫-拉克斯公式$u(x, t) = \min_y \{ tL(\frac{x - y}{t}) + g(y) \}$给出一个利普希茨函数；该函数在可微处、从而几乎处处满足方程（@thm:phj-hopf-lax，@prop:phj-rademacher）。
- 几乎处处满足方程并不能确定$u$。若$H$属于$C^2$类且一致凸，则霍普夫-拉克斯解是半凹的，常数为$\frac{1}{\theta t}$（@prop:phj-semiconcave），并且它是这类解中唯一的（@thm:phj-unique）。
- 在直线网格上，通过抛物线的下包络，可在关于网格点数线性的时间内求出最小值。按四种次序扫描，可计算平面中的距离。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $d_K$ | 点到闭集 $K$ 的距离 | @sec:phj-opening |
| $H$ | 哈密顿量，是关于斜率$p$的函数 | @sec:phj-hamilton |
| $L$ | 哈密顿量$H$的拉格朗日量，即其凸共轭 | @sec:phj-duality |
| $\theta$ | 哈密顿量$H$的一致凸性常数 | @sec:phj-uniqueness |
