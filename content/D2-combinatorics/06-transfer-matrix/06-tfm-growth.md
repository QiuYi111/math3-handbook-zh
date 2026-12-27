---
title: 增长率
---

有理生成函数能给出精确计数，但通常你希望知道这些计数增长的速度。答案是分母最接近0的根，而对于转移矩阵而言，它就是最大的特征值。本节陈述佩龙-弗罗贝尼乌斯定理，使这一结论精确化，并计算本章中计数的增长速率。

## 主特征根

设$a_n$具有有理生成函数$P(x)/Q(x)$，其中$Q(0) = 1$，并写成$Q(x) = \prod_i (1 - \lambda_i x)^{e_i}$，其中各数$\lambda_i$互不相同。由D1（@rem:gf-partial-fractions）的部分分式分解，当$n$充分大时，$a_n$是若干项$p_i(n) \lambda_i^n$之和，其中$p_i$是次数小于$e_i$的多项式。如果某个$\lambda_i$，比如$\rho$，其绝对值大于其他所有，且$e_i = 1$，那么它的项占优：
$$ a_n = C \rho^n + O(r^n) \quad \text{for each } r \text{ with } \lvert \lambda_j \rvert < r < \rho \text{ for } j \ne i , $$ {#eq:tfm-dominant}
其中$C$是常数，除非$P$含有因式$1 - \rho x$，否则它不为0。根据@prop:tfm-cramer-entries，对于图中的游走，$\lambda_i$是$A$的特征值，因为$x^m p_A(1/x) = \prod (1 - \lambda x)$按重数计入各个特征值$\lambda$。对于元素非负的矩阵，佩龙-弗罗贝尼乌斯定理说明了这种$\rho$何时存在。

::: theorem thm:tfm-growth (佩龙与弗罗贝尼乌斯) {lean="none: Perron-Frobenius is not in Mathlib, and A2 is not importable from D2"}
设$A$是一个元素非负的方阵，并假设它的某个幂$A^N$的所有元素都为正。那么$A$有一个正的特征值$\rho$，其代数重数为1；其他每个特征值$\lambda$都满足$\lvert \lambda \rvert < \rho$；并且存在元素为正的向量$\mathbf{v}$和$\mathbf{u}$，使得$A \mathbf{v} = \rho \mathbf{v}$和$\mathbf{u}^{\mathsf T} A = \rho \mathbf{u}^{\mathsf T}$成立。对所有$i$和$j$，
$$ (A^n)_{ij} = \frac{v_i u_j}{\mathbf{u}^{\mathsf T} \mathbf{v}} \, \rho^n + O(r^n) $$
其中某个$r < \rho$成立。
:::

我们陈述这个定理，但不给出证明。对于随机矩阵，它就是@thm:perron-positive，其中$\rho = 1$是全1向量，$\mathbf{u}$是体积 A2 中证明了一般情形。假设说明$A$的图是强连通的，即每个状态都能到达每个状态，并且它所有闭合游走的长度没有大于1的公因数。当假设成立时，任意两个状态之间长度为$n$的游走数增长趋势为$\rho^n$，且$(\log a_n)/n$的极限是$\log \rho$。在受限码的研究中，这个极限称为[熵]{.idx}；取以2为底的对数时，它表示每个字母能够携带的比特数。

## 本章的增长率

对于没有两个相邻1的词，该矩阵的行是$(1, 1)$和$(1, 0)$，它的平方是正矩阵，且$\rho$是$\lambda^2 - \lambda - 1$的根，即黄金比$\varphi \approx 1.618$。所以该约束每个字母携带$\log_2 \varphi \approx 0.694$比特。对于没有三个相邻1的词，最大根是$\lambda^3 - \lambda^2 - \lambda - 1$的根，约为1.839；而对于奇数段的词，增长因子又是$\varphi$，正如其计数$2F_n$所示。

避开长度为4的模式的词，其分母为$x^4 + (1 - 2x) c_w(x)$，增长率为它最小根的倒数。重叠越多的模式，避开的词反而越多：

| 模式 $w$ | $c_w(x)$ | 增长率 | 平均等待时间 |
|---|---|---|---|
| 0011 | $1$ | 1.839 | 16 |
| 0110 | $1 + x^3$ | 1.867 | 18 |
| 0101 | $1 + x^2$ | 1.883 | 20 |
| 0000 | $1 + x + x^2 + x^3$ | 1.928 | 30 |

$3 \times n$条带的多米诺铺法说明了该定理为什么要求闭合游走的长度没有公因数。@fig:tfm-domino-states的图是强连通的，但每条闭合游走的长度都是偶数，因为每走一步，状态中行数的奇偶性就改变或恢复一次。因此，矩阵的任意次幂都不是正矩阵。它的特征值成对出现，为$\pm \lambda$；计数$t_n$在$n$为奇数时为0，在$n$为偶数时按$(2 + \sqrt 3)^{n/2}$增长，约为$1.932^n$。@fig:tfm-growth画出了其中三个计数的对数。

::: figure fig:tfm-growth {fig=d2-tfm-growth width=0.85}
图中以$n$为横坐标、数字$\log_2 a_n$为纵坐标，画出了无两个相邻1的词、无三个相邻1的词，以及偶数位置$n$处$3 \times n$条带的多米诺铺法，各用一种颜色表示。这些点靠近斜率为$\log_2 \rho$的直线，斜率约为0.694、0.879和0.950。
:::

对于方形棋盘，@eq:tfm-kasteleyn的对数是黎曼和。Kasteleyn 以及 Temperley 和 Fisher 发现，$n \times n$棋盘的铺法数按$e^{G n^2/\pi}$增长，其中$G = 1 - \tfrac{1}{9} + \tfrac{1}{25} - \tfrac{1}{49} + \dots \approx 0.916$是卡塔兰常数。因此，大棋盘中每个方格对计数贡献约$e^{G/\pi} \approx 1.3385$的因子。宽度为$m$的转移矩阵给出每列的增长率，当$m$增大时，它的$m$次方根趋近于这个数。

::: check chk:tfm-growth
1. 求用 0、1、2 组成的、没有两个相邻字母相同的词的数量的增长率。
2. 奇数段词的矩阵，某个幂是正矩阵吗？请用四个状态的图解释答案。
3. 利用表格判断，在长度为20的词中，0011 和 0101 哪个被避开的词更多。
:::
