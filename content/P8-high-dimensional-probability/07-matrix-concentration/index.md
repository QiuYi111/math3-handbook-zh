---
title: 矩阵集中不等式
---

第一章通过指数的均值来界定独立数的和。在本章中，这些项是独立的对称矩阵，我们希望得到和的范数。对于数值$e^{a+b} = e^a e^b$，但对矩阵而言，这一规则不成立。

@fig:mci-opening展示了矩阵$A = \operatorname{diag}(1, -1)$和$B$在行$(0, 1)$与$(1, 0)$上的失效情况。

::: figure fig:mci-opening {fig=p8-mci-opening width=1.0 panels=2}
单位圆的像，用点线表示。（a）在$e^A$（实线）和$e^B$（虚线）下的像。（b）在$e^{A+B}$（实线）和对称矩阵$e^{A/2} e^B e^{A/2}$（虚线）下的像。椭圆的半轴长是特征值。在（b）中，实线椭圆的半轴之和为$4.356$，虚线椭圆的半轴之和为$4.762$。
:::

对所有对称矩阵$A$和$B$，$e^{A+B}$的迹至多为$e^A e^B$的迹。这个不等式和利布的一个更强的不等式，把霍夫丁和伯恩斯坦的证明推广到了矩阵。代价是指数函数前多了一个因子$n$，即维度。一个求和项的各个元素可以相互依赖。因此，这些界适用于随机图、列样本和不完整的表格。

## 目标

学完本章后，你可以：

- 比较对称矩阵，并说明哪些函数保持顺序；
- 证明黄金-汤普森不等式以及李伯的凹性定理。
- 用方差给出独立矩阵之和的范数的界；
- 说当需要对维度取对数时；
- 将界应用于图、矩阵乘积和含有缺失项的表格；
- 通过旋转计算对称矩阵的函数。

## 先决条件

第一章：@thm:sgv-bernstein-bounded，@prop:sgv-gaussian-maximum，@prop:sgv-degrees。第五章：@thm:lsi-variational。第六章：@thm:rmn-upper。P1：@thm:markov-inequality，@thm:chebyshev-inequality，@thm:union-bound。A1：@thm:spectral-real，@thm:exp-diagonal，@thm:norm-sigma，@thm:eckart-young。A2：@cor:man-weyl。N6：@thm:fub-tonelli，@prop:lsp-jensen，@thm:lsp-holder，@thm:mct-dominated。

所有矩阵都是实矩阵。字母$n$表示维度，字母$N$表示项数。范数$\lVert A \rVert$是最大的奇异值（@thm:norm-sigma），对于对称矩阵$A$，它等于最大绝对特征值，而$\lVert A \rVert_F$是弗罗贝尼乌斯范数。最大的和最小的特征值分别是$\lambda_{\max}(A)$和$\lambda_{\min}(A)$。符号$\varepsilon_1, \varepsilon_2, \ldots$是独立的，取值为$1$和$-1$，每种取值的概率均为$\frac12$。随机矩阵的均值是其各个元素均值构成的矩阵。

程序位于`examples/P8/matrixsums/`。
