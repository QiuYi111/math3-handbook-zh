---
title: 插值问题
---

表格给出了$\sin x$在$x = 0, 0.5, 1, 1.5$处的值，我们想求$\sin 0.7$。过这四个点的三次多项式给出$0.64329$，而$\sin 0.7 = 0.64422$。这类表格是插值的最早用途。如今，插值是求积（第六章）、微分方程方法（第十一章）以及计算机中函数表示的基础。

## 范德蒙德方程组

设$x_0, \dots, x_n$为互异的实数，称为节点，设$f_0, \dots, f_n$为对应值。我们寻求一个次数不超过$n$的多项式$p$，使得
$$ p(x_i) = f_i \qquad (i = 0, \dots, n) . $$ {#eq:itp-problem}
由S17，这个插值多项式存在且唯一（@thm:rft-interpolation）。用$\mathcal{P}_n$表示次数不超过$n$的多项式。取$p(x) = a_0 + a_1 x + \dots + a_n x^n$，条件@eq:itp-problem构成关于系数的线性方程组。

::: definition def:itp-vandermonde (范德蒙矩阵)
节点$x_0, \dots, x_n$的**范德蒙德矩阵**是$(n + 1) \times (n + 1)$矩阵$V$，其元素为$V_{ij} = x_i^{j}$，$i, j = 0, \dots, n$：
$$ V = \begin{pmatrix} 1 & x_0 & x_0^2 & \cdots & x_0^n \\ \vdots & \vdots & \vdots & & \vdots \\ 1 & x_n & x_n^2 & \cdots & x_n^n \end{pmatrix} , \qquad V \mathbf{a} = \mathbf{f} . $$ {#eq:itp-vandermonde}
:::

::: lean def:itp-vandermonde
:::

::: proposition prop:itp-vandermonde-det (范德蒙行列式)
$$ \det V = \prod_{0 \le i < j \le n} (x_j - x_i) . $$
所以当且仅当节点互不相同时，$V$可逆；此时@eq:itp-problem在$\mathcal{P}_n$中恰有一个解。
:::

::: proof
对$n$归纳；当$n = 0$时，两边都是$1$。把最后一行的$x_n$换成变量$t$。沿这一行展开，可知$D(t) = \det V$是$t$的次数不超过$n$的多项式，其$t^n$的系数是$x_0, \dots, x_{n - 1}$的范德蒙德行列式。对于$t = x_i$和$i < n$，两行相同，所以$D(x_i) = 0$。因此$D(t) = c \prod_{i < n} (t - x_i)$，其中$c$是$t^n$的系数；由归纳假设得$c = \prod_{0 \le i < j \le n - 1} (x_j - x_i)$。令$t = x_n$。
:::

::: lean prop:itp-vandermonde-det
:::

::: example ex:itp-four-points (用范德蒙德方程组求三次多项式)
对于节点$-1, 0, 1, 2$和值$2, 1, 2, 7$，该系统是
$$ \begin{pmatrix} 1 & -1 & 1 & -1 \\ 1 & 0 & 0 & 0 \\ 1 & 1 & 1 & 1 \\ 1 & 2 & 4 & 8 \end{pmatrix} \mathbf{a} = \begin{pmatrix} 2 \\ 1 \\ 2 \\ 7 \end{pmatrix} . $$
第二行给出$a_0 = 1$。第一行和第三行分别给出$a_2 = 1$和$a_1 + a_3 = 0$，最后一行给出$2 a_1 + 8 a_3 = 2$。所以$a_3 = 1/3$，$a_1 = -1/3$，$p(x) = 1 - x/3 + x^2 + x^3/3$。行列式为$1 \cdot 2 \cdot 3 \cdot 1 \cdot 2 \cdot 1 = 12$。
:::

反例：五个数据点和一个三次多项式时，方程组@eq:itp-vandermonde有五行四列。一般无解，且A1中的最小二乘最佳拟合不经过这些点。插值要求系数个数等于条件个数。

## 拉格朗日基函数

A2中的拉格朗日基不必解方程组就能解出@eq:itp-problem。对于节点$x_0, \dots, x_n$，令
$$ \ell_j(x) = \prod_{k \ne j} \frac{x - x_k}{x_j - x_k} \qquad (j = 0, \dots, n) . $$ {#eq:itp-lagrange}
那么当$i = j$时$\ell_j(x_i) = 1$，否则为$0$，所以
$$ p(x) = \sum_{j = 0}^{n} f_j \, \ell_j(x) $$ {#eq:itp-lagrange-form}
即解出该问题。在此基下，@eq:itp-problem的矩阵是单位矩阵。@fig:itp-lagrange-basis展示了节点$0, 1, \dots, 5$的六个基多项式。

::: figure fig:itp-lagrange-basis {fig=c1-itp-lagrange-basis width=0.9}
节点$0, 1, \dots, 5$的拉格朗日基多项式$\ell_0, \dots, \ell_5$，其中$\ell_2$用强调色标出。每个多项式在自身节点处为$1$，在其他节点处为$0$。在区间两端，它们从$-0.86$摆动到$1.26$；@sec:itp-runge衡量这种摆动。
:::

取$f = 1$，由@eq:itp-lagrange-form得$\sum_j \ell_j(x) = 1$对每个$x$成立，因为常数$1$是它自身的插值多项式。@sec:itp-barycentric用到这个恒等式。

## 单项式基条件数很差

唯一性说明这三种方法描述的是同一个多项式。但在计算机中它们并不等价。随着$j$增大，@eq:itp-vandermonde的列$x^{j}$在$[0, 1]$上越来越相似，因此矩阵接近奇异。@fig:itp-vandermonde展示了条件数$\kappa_2(V)$，它随$n$几何增长。

::: figure fig:itp-vandermonde {fig=c1-itp-vandermonde width=0.9}
范德蒙德矩阵的条件数$\kappa_2(V)$随$n$的变化，纵轴为10的幂次。图中给出$n + 1$个等距节点在$[0, 1]$上的情形、$[-1, 1]$上的情形（虚线），以及@sec:itp-runge上的切比雪夫点（强调色）。每条曲线都几何增长。$[0, 1]$的曲线在$n = 17$处越过$10^{14}$。
:::

由A1，$V \mathbf{a} = \mathbf{f}$的向后稳定求解器在$\mathbf{a}$中约损失$\log_{10} \kappa_2(V)$位数字。取$u = 2^{-53}$（第一章），在$[0, 1]$上用20个等距节点时，不剩任何精度。插值本身不是病态的：@sec:itp-runge表明，在好的节点上，$p$的值对数据有良好的依赖。问题在于基。

::: pitfall pit:itp-monomial
不要先解范德蒙德方程组再计算$\sum a_j x^{j}$来求插值多项式。应使用下两节的重心公式或牛顿形式。
:::

::: check chk:itp-problem
1. 计算$\det V$在节点$0, 1, 3$处的值。
2. 为节点$0, 1, 3$写出$\ell_1$，并验证$\ell_1(0) = \ell_1(3) = 0$。
3. 为什么过三次多项式$q \in \mathcal{P}_n$的图象上$n + 1$个点、次数不超过$n$的插值多项式就是$q$？
:::
