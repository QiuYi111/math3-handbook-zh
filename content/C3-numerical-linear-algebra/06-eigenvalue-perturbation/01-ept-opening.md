---
title: 一个特征值远离的矩阵
---

设$J$为 16 阶若尔当块，特征值为 0；设$E$只在$(16, 1)$位置有非零元素$10^{-16}$，约等于一个单位舍入误差（$u = 2^{-53} \approx 1.1 \cdot 10^{-16}$）。沿第一列展开，
$$ \det(z I - J - E) = z^{16} - 10^{-16} . $$ {#eq:ept-corner}
它的根是@fig:ept-opening中的 16 个点$0.1 \, e^{2 \pi i k / 16}$。仅改变$10^{-16}$，就使特征值移动了$0.1$。

C1 证明了：当$\lVert E \rVert_2 \le 1/n$时（@prop:evc-jordan-perturbation），$J_n(\lambda) + E$的每个特征值$\mu$都满足$\lvert \mu - \lambda \rvert \le (n \lVert E \rVert_2)^{1/n}$。这里该上界为$(1.6 \cdot 10^{-15})^{1/16} = 0.119$。只有一个大小为$n$的若尔当块时，特征值随扰动的$n$次方根移动，因此它的条件数为无穷大。

## 对称矩阵的相同变化

设$T$为 16 阶对称三对角矩阵，对角元素为 2，上下对角线元素为$-1$；再在角上加进同样的元素。由 Bauer-Fike 定理（@prop:man-bauer-fike），特征值的移动不超过$10^{-16}$。$T + E$与$T$的计算特征值在$10^{-14}$的精度内一致，这正是舍入误差的水平。

差异在于特征向量：$T$具有它们的一个正交归一基，而$J$仅有唯一的特征向量，至多相差一个比例因子。

## 计算出的特征值意味着什么

C1 的 QR 算法计算的是某个$A + E$的精确特征值，其中$\lVert E \rVert_2$只是$u \lVert A \rVert_2$的适度倍数。因此问题是：对哪些$z$，存在这样大小的$E$，使$z$是$A + E$的特征值？

对于若尔当块，答案是半径约为 0.1 的圆盘。在$z = 0.1$处，$z I - J$的最小奇异值为$0.99 \cdot 10^{-16}$。圆盘中的任意一点都和 0 一样回答，因为数据无法更精确地确定特征值。

@sec:ept-left-right和@sec:ept-normality度量特征值的灵敏度，@sec:ept-hermitian和@sec:ept-subspaces讨论厄米矩阵，@sec:ept-pseudospectra画出这样的圆盘，@sec:ept-field转向$\lVert A^k \rVert$和$\lVert e^{tA} \rVert$。

::: check chk:ept-opening
1. 求 $J_n + \varepsilon e_n e_1^{\mathsf T}$ 对于 $n = 8$ 和 $\varepsilon = 10^{-16}$ 的特征值。它们的模是多少？
2. 为什么鲍尔-菲克定理对矩阵$T$给出界限$\lVert E \rVert_2$？
3. 一个程序对矩阵$J_{16}$返回了特征值$0.05$，误差在$10^{-16}$以内。你能说这个程序错了吗？
:::
