---
title: 衔接：线性方程组
---

本节将上一节的松弛法与C1卷的迭代方法进行比较。

## C1中的五点方程 {#sec:plp-c1-link link=C1}

C1 以相同的方程和边界值$0$构成线性方程组（@eq:itm-five-point）。我们将其乘以$h^2$，并写成$Ax = b$。然后$A$的对角线上是$4$，每一对邻接点之间是$-1$，而$b$保存了$h^2 f(P)$以及紧邻$P$的边界值。采用$\omega = 1$的松弛法称为高斯-赛德尔方法（@def:itm-gauss-seidel），采用一般松弛因子则为逐次超松弛法（@def:itm-sor）。@prop:plp-relax是@thm:itm-ostrowski-reich的一个特例，它对每个对称正定矩阵都成立。我们的能量$J$则为$\frac12 x^{\mathsf T} A x - b^{\mathsf T} x$加上一个仅依赖于$g$的常数。

C1 也求出了迭代速度。每次迭代使误差乘以大约一个矩阵的谱半径$\rho$。由@prop:itm-model-rates，当$\omega = 1$时有$\rho = \cos^2(\pi/N)$。由@prop:itm-optimal-omega、即 Young [@young1954] 的结果可知，最佳因子及其谱半径为
$$ \omega_{\mathrm{opt}} = \frac{2}{1 + \sin(\pi/N)} , \qquad \rho = \omega_{\mathrm{opt}} - 1 . $$
对于$N = 32$，这给出当$\omega = 1$时的$\rho = 0.9904$。最佳因子是$1.8215$，此时$\rho = 0.8215$。要把误差除以$10$，使用$\omega = 1$大约需要$239$次迭代，而使用最佳因子大约需要$12$次。差距随$N$增大：迭代次数分别按$N^2$和$N$增长。

::: check chk:plp-c1-link
1. 计算当$N = 100$时的$\omega_{\mathrm{opt}}$。要把误差除以$10$，大约需要多少次迭代？
2. 最大值原理给出$|E| \le \frac{\tau}{8}$。这表达了关于矩阵$A$的哪一项结论？
:::
