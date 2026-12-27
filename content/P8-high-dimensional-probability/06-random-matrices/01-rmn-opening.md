---
title: 噪声表有多大
---

设$A$为实$m \times n$矩阵，其奇异值为$s_1(A) \ge \cdots \ge s_n(A) \ge 0$。当$m < n$时，我们在列表中添加零，使其始终有$n$个元素。其中最大的一个是范数$\lVert A \rVert$。奇异值分解（@thm:svd）的正交基给出$\lvert Ax \rvert^2 = \sum_k s_k(A)^2 y_k^2$，其中$y_k$是$x$在此基下的坐标。所以
$$ s_1(A) = \lVert A \rVert = \max_{\lvert x \rvert = 1} \lvert Ax \rvert , \qquad s_n(A) = \min_{\lvert x \rvert = 1} \lvert Ax \rvert . $$ {#eq:rmn-extreme}
矩阵会把每个长度改变为原来的某个倍数，这个倍数介于这两个数值之间。

::: example ex:rmn-signs (一千行符号)
设$m = 1{,}000$且$n = 250$，并设$A$的元素是独立的随机符号。固定一个单位向量$x$。向量$Ax$的坐标相互独立，均值为$0$，方差为$1$，且子高斯范数有界（@eq:sgv-signs），因此$\mathbb{P}\big( \big\lvert \lvert Ax \rvert - \sqrt m \big\rvert \ge t \big) \le 2e^{-ct^2}$，其中$\sqrt m = 31.6$（@eq:rvd-norm-tail）。在 @fig:rmn-opening 个样本中，$250$ 个随机单位向量的长度介于$29.8$与$34.1$之间。奇异值并不会这样集中。它们填满从$16.1$到$47.0$的区间。

区间两端接近 $\sqrt m - \sqrt n = 15.8$ 和 $\sqrt m + \sqrt n = 47.4$。在 $100$ 个样本中，$s_1(A)$ 介于 $46.4$ 和 $48.0$ 之间，$s_{250}(A)$ 介于 $15.5$ 和 $16.4$ 之间。
:::

不依赖于$A$的方向看到的长度是$\sqrt m$。@eq:rmn-extreme中的最大值也是在依赖于$A$的方向上取的，在例子中它大约大了$\sqrt n$。对一个方向的界，怎么能给出无穷多个方向的界？

约$e^{Cn}$个有限点几乎接近球面上的每一个点，且$\lvert Ax \rvert$在邻近点之间变化很小。对于并界，某一方向的尾部必须小于数量$e^{Cn}$。高斯尾部$e^{-t^2}$能实现$t = C \sqrt n$，即@fig:rmn-opening中的偏差大小。

::: check chk:rmn-opening
1. 设一个$m \times n$矩阵的所有元素都等于相同的随机符号。它的奇异值是多少？
2. 矩阵@ex:rmn-signs满足$\sum_k s_k(A)^2 = \lVert A \rVert_F^2$。这个数是多少？$s_k(A)^2$的平均值的平方根是多少？
:::
