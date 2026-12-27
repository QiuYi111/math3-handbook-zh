---
title: 球面上的测度集中与高斯空间中的测度集中
---

地球上，距赤道高度在$-\frac1{10}$和$\frac1{10}$之间的带状区域占$10$%的面积。在$\mathbb{R}^{1000}$的单位球面上，同样的带状区域$\lvert x_1 \rvert \le \frac1{10}$占测度的$99.8$%。没有任何方向是特殊的，所以对每个其他赤道周围的带状区域也一样。@fig:cms-opening展示了球面上$n$取四个值时的随机点。

::: figure fig:cms-opening {fig=p8-cms-opening width=1.0 panels=4}
球面在$\mathbb{R}^n$中的区域$\lvert x_1 \rvert \le \frac1{10}$，其中$n = 3$、$30$、$100$和$1{,}000$。纵轴是$x_1$，横轴是其余坐标的长度（带随机符号），每个小图显示$200$个随机点。该区域的测度分别为$0.100$、$0.408$、$0.680$和$0.998$。
:::

坐标$x_1$是球面上的一个函数。本章证明，对于那些变化不快的任意函数都成立。如果$f$在点$x$和$y$之间变化不超过$\lvert x - y \rvert$，那么$f$在大部分空间上接近某个固定数值。

## 目标

学完本章后，你可以：

- 估计球面上帽状区域的测度，并计算各维度下的值；
- 在两种表述之间互相转换：大集合有大邻域，利普希茨函数几乎为常数；
- 通过两个独立副本的旋转，证明高斯向量的Lipschitz函数的集中性。
- 用利普希茨映射将集中性从球面传递到立方体和球；
- 投影$N$指向一个维度数量级为$\log N$的空间，其中所有距离发生微小变化；
- 求高斯向量范数波动的尺度，并观察集中现象在何处失效。

## 先决条件

你需要$\psi_2$范数（@def:sgv-psi2，@thm:sgv-equivalence）和高斯向量的方向（@lem:rvd-direction）。从P1和P3你需要中位数（@sec:rv-quantiles）、切尔诺夫界（@thm:chernoff-bound）以及高斯向量的线性映射（@prop:lind-gaussian-linear）。从N6你需要表面测度（@def:cvar-surface-measure）、詹森不等式（@prop:lsp-jensen）和托内利定理（@thm:fub-tonelli）。从N3你需要度量空间的利普希茨映射。

一个函数$f$是$L$-Lipschitz，如果$\lvert f(x) - f(y) \rvert \le L \, d(x, y)$对所有$x$和$y$成立。在$\mathbb{R}^n$及其子集上，$d$是欧几里得距离$\lvert x - y \rvert$，除非文本指定了其他距离。如前所述，$g$是一个标准高斯向量，$\theta$在$S^{n-1}$上均匀分布，其分布律为$\sigma_{n-1}$，而$C$和$c$是正的通用常数。我们用$\gamma^n$表示$g$的分布律，用$\Phi$表示$N(0, 1)$的分布函数。

程序位于`examples/P8/concentration/`。
