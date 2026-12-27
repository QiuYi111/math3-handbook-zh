---
title: 本章小结
---

- 二分法每步将区间减半。试位法取弦的零点；对凸函数，它保持一个端点不变，并以速率@eq:nle-falsi-rate线性收敛（@prop:nle-regula-falsi-linear）；伊利诺伊法消除了端点固定的问题。
- 一个固定点迭代法，若使用$g'(p) = \dots = g^{(q - 1)}(p) = 0 \ne g^{(q)}(p)$，则其收敛阶为$q$，渐近误差常数为$\lvert g^{(q)}(p) \rvert / q!$（@def:nle-superlinear，@thm:nle-fixed-point-order）。
- 艾特肯的$\Delta^2$过程使线性序列收敛更快（@prop:nle-aitken）；斯蒂芬森方法不需要导数，收敛阶为2（@thm:nle-steffensen）。
- 牛顿法满足$e_{n + 1} = f''(\xi_n) e_n^2 / (2 f'(x_n))$（@thm:nle-newton-local），在傅里叶符号条件下单调收敛（@prop:nle-newton-convex），在重数为$m$的根处具有线性收敛速率$(m - 1)/m$（@prop:nle-multiple-root）。
- 割线法的收敛阶为$\phi$（@thm:nle-secant-order）；当$f'$的计算代价高于一次$f$函数求值的$0.44$倍时（@eq:nle-cost），割线法优于牛顿法。
- 布伦特法保持一个区间，并在二分法、割线法和逆二次插值法（@eq:nle-iqi）之间选择；它不会比二分法慢很多。
- 牛顿法配合霍纳法，每次求出一个多项式的根；当小根先被求出时，前向降阶是稳定的（@eq:nle-deflate）。
- 在某种范数下，$\mathbb{R}^n$上的压缩映射恰有一个不动点（@prop:nle-contraction-rn）。用牛顿法解方程组时，每一步求解@eq:nle-newton-system，并在雅可比矩阵可逆的根附近二次收敛（@thm:nle-newton-system）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\hat{x}_{n}$ | 由$x_n, x_{n + 1}, x_{n + 2}$计算出的艾特肯值 | @sec:nle-fixed-point |
| $\phi$ | 黄金分割比 $(1 + \sqrt{5})/2$，即割线法的收敛阶 | @sec:nle-secant |
| $J_{\mathbf{f}}(\mathbf{x})$ | $\mathbf{f}$在$\mathbf{x}$处的雅可比矩阵 | @sec:nle-systems |
