---
title: 切秩
---

## 从两个变量到三个变量

两个变量的函数$M(x, y)$在有限集合$A$和$B$上是一个矩阵。它秩至多为$r$当且仅当它是$r$个$u(x) \, g(y)$的乘积之和。这提供了一种限制集合大小的方法。若$M$是元素在$A$中的对角矩阵，且对角线上无0，则它的秩为$\lvert A \rvert$。如果还能将$M$写成少数乘积之和，那么$A$就很小。

对于$\mathbb{F}_3^n$中的直线，我们取三个点而非两个，因此需要为三元函数定义一个秩。在乘积中，我们只分离出一个变量。

::: definition def:capm-slice-rank (切片秩)
设$A$、$B$和$C$为有限集，设$F$为一个域。一个“切片”是定义在$A \times B \times C$上、值域为$F$的函数，且具有以下三种形式之一：
$$ u(x) \, g(y, z) , \qquad u(y) \, g(x, z) , \qquad u(z) \, g(x, y) . $$
**切片秩**是函数$T : A \times B \times C \to F$的最小数值$r \ge 0$，使得$T$可表示为$r$个切片的和。零函数的切片秩为0，因为它是空和。
:::

@fig:capm-slice-rank展示了三种形式的层次结构。

::: figure fig:capm-slice-rank {fig=d7-capm-slice-rank width=1}
设定义在$A \times B \times C$上的函数，其取值可看作$\lvert A \rvert = \lvert B \rvert = \lvert C \rvert = 3$的 27 个数构成的立方体。在第一种形式的切片中，固定$x$的三个层都是同一个表$g(y, z)$的倍数。第二种和第三种形式则分别有固定$y$和固定$z$的这类层。
:::

切片秩至多为$\lvert A \rvert$，因为
$$ T(x, y, z) = \sum_{a \in A} \delta_a(x) \, T(a, y, z) , $$ {#eq:capm-trivial-slices}
其中$\delta_a(x)$在$x = a$时为1，否则为0。同样地，它最多为$\lvert B \rvert$，也最多为$\lvert C \rvert$。如果我们把$T$限制在更小的集合$A' \subseteq A$$B' \subseteq B$$C' \subseteq C$上，则每个切片仍保持为一个切片。因此切片秩不会增加。

::: example ex:capm-exactly-one (一个切片秩为 2 的函数)
设$T(x, y, z)$在$\{0, 1\}^3$上为1，当且仅当三个数$x, y, z$中恰好有一个是1；否则为0。切片秩至多为2，因为集合中有两个元素。它不等于0。假设其为1，设为$T(x, y, z) = u(x) \, g(y, z)$。则$T(1, 0, 0) = 1$得出$u(1) \ne 0$，$T(0, 1, 0) = 1$得出$g(1, 0) \ne 0$。因此$T(1, 1, 0) = u(1) \, g(1, 0) \ne 0$。但$T(1, 1, 0) = 0$。该函数具有对称性，因此另外两种形式以同样的理由也不可能成立。切片秩为2。
:::

::: pitfall pit:capm-tensor-rank (切片秩不是三个函数的乘积的个数。)
设$\lvert A \rvert = m$，并在$A \times A \times A$上定义函数$T(x, y, z)$：当$y = z$时取值为 1，否则为 0。这个函数与$x$无关，所以它是一个切片$1 \cdot g(y, z)$，切片秩为 1。但如果$T$是$r$个乘积$u(x) \, v(y) \, w(z)$之和，则固定$x$后，单位矩阵就是$r$个乘积$v(y) \, w(z)$之和。所以$r \ge m$。一个切片可以包含两个变量的任意函数。
:::

## 对角函数

对角线上没有 0 的对角矩阵是满秩的。切片秩也是如此，但证明需要多一步。我们用$F^A$表示所有函数$A \to F$构成的向量空间。$v \in F^A$的支撑集是所有满足$v(x) \ne 0$的$x \in A$的集合。

::: lemma lem:capm-support (支持集较大的向量)
设$A$为有限集，设$V$是$F^A$的子空间，维数为$d$。则$V$中存在一个向量，其支撑集至少有$d$个元素。
:::

::: proof
设$v \in V$的支撑集为$S$，且包含尽可能多的元素，假设$\lvert S \rvert < d$。将函数限制在$S$上的线性映射$V \to F^S$不是单射，因为$\dim F^S = \lvert S \rvert < d$。因此存在一个$w \ne 0$属于$V$，使得对所有$x \in S$都有$w(x) = 0$。向量$v + w$在$S$上等于$v$，在$S$之外等于$w$。所以它的支撑集包含$S$以及至少另一个元素。这与$v$的选择矛盾。
:::

::: lemma lem:capm-diagonal (对角函数具有满切秩)
设$A$为有限集，$F$为数域，$T : A \times A \times A \to F$为一个函数，且
$$ T(x, y, z) \ne 0 \iff x = y = z . $$
那么$T$的切秩是$\lvert A \rvert$。
:::

计划：我们对$x$求和，权重消去所有第一类切片。剩下的矩阵属于$y$和$z$。该矩阵是对角阵，权重的选择使得其许多对角元素不为零。

::: proof
由@eq:capm-trivial-slices可知，切秩至多为$\lvert A \rvert$。假设它更小，则
$$ T(x, y, z) = \sum_{i=1}^{a} u_i(x) \, f_i(y, z) + \sum_{j=1}^{b} v_j(y) \, g_j(x, z) + \sum_{k=1}^{c} w_k(z) \, h_k(x, y) $$
其中$a + b + c < \lvert A \rvert$。设$V$为所有满足$\sum_{x \in A} \lambda(x) \, u_i(x) = 0$（$i = 1, \dots, a$）的$\lambda \in F^A$构成的空间。这些是$a$个线性方程，因此$\dim V \ge \lvert A \rvert - a$。由@lem:capm-support可知，存在一个$\lambda \in V$，其支撑集至少有$\lvert A \rvert - a$个元素。

考虑矩阵 $M(y, z) = \sum_{x \in A} \lambda(x) \, T(x, y, z)$。对于 $y \ne z$，所有项均为 0。对于 $y = z$，只有项 $x = y$剩余，因此 $M(y, y) = \lambda(y) \, T(y, y, y)$。这在 $y$属于 $\lambda$的支持集时，并不恰好为 0。所以 $M$是一个秩至少为 $\lvert A \rvert - a$的对角矩阵。

另一方面，我们把$T$代入求和式。第一组给出 0，因为$\lambda \in V$。所以
$$ M(y, z) = \sum_{j=1}^{b} v_j(y) \Big( \sum_{x \in A} \lambda(x) \, g_j(x, z) \Big) + \sum_{k=1}^{c} w_k(z) \Big( \sum_{x \in A} \lambda(x) \, h_k(x, y) \Big) . $$
这是$b + c$个$y$的函数与$z$的函数乘积之和，因此$M$的秩至多为$b + c$。故得$\lvert A \rvert - a \le b + c$，矛盾。
:::

这个引理将切秩的界转化为集合大小的界。我们需要一个定义在$\mathbb{F}_3^n$上的函数$T$，它在每一个帽集$A$上的限制恰好在对角线上非零，并且可以表示为少数几个切片的和。下一节会找到这样的函数。T. Tao 在2016年5月的一篇博文中给出了这种对称形式的证明[@tao2016slice]。

::: check chk:capm-slice-rank
1. 设 $T(x, y, z) = 1$ 对于所有 $x, y, z$ 成立，其中 $A$ 是一个有限非空集合。它的切秩是多少？
2. 设$V \subseteq \mathbb{R}^3$为所有$(v_1, v_2, v_3)$满足$v_1 + v_2 + v_3 = 0$的平面。$V$中出现哪些支撑？$V$是否包含具有超过$\dim V$个非零坐标的向量？
3. 兰兰证明@lem:capm-diagonal时，如何使用了$T(x, x, x) \ne 0$？又为何$T$在对角线外为0？
:::
