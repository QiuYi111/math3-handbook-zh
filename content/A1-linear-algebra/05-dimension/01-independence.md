---
title: 线性无关
---

在第一章的@ex:three-vectors中，向量$\mathbf{w}_3$是$\mathbf{w}_1$和$\mathbf{w}_2$的组合，所以它没有给它们的张成增加新的方向。有两种方式表达这一点没有发生。第一种：列表中没有向量是其余向量的组合。第二种同时看所有向量：得到$\mathbf{0}$的唯一组合是所有系数都为0的组合。第二种形式是定义，因为它对向量是对称的，并且能导出一个线性方程组。

::: definition def:linearly-independent (线性无关)
设$\mathbf{v}_1, \dots, \mathbf{v}_k$是向量空间$V$中的向量。当……时，它们**线性无关**
$$ c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = \mathbf{0} \quad\text{only for}\quad c_1 = \dots = c_k = 0 . $$
否则它们线性相关：存在某个权重$c_i \neq 0$，使得某个组合等于$\mathbf{0}$。
:::

所有系数都为0的组合总等于$\mathbf{0}$，我们称它为平凡组合。所以，当平凡组合是得到$\mathbf{0}$的唯一组合时，这些向量线性无关。使得某个$c_i \neq 0$成立的关系$c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = \mathbf{0}$称为这些向量间的一个线性相关关系。空列表（此时$k = 0$）是线性无关的。一个向量$\mathbf{v}$线性无关当且仅当$\mathbf{v} \neq \mathbf{0}$，因为当$c \neq 0$时，由$c\mathbf{v} = \mathbf{0}$可得$\mathbf{v} = \mathbf{0}$（@prop:scalar-rules）。包含$\mathbf{0}$的列表，或者包含同一个向量两次的列表，是线性相关的：$1 \cdot \mathbf{0} = \mathbf{0}$，并且$1\mathbf{v} - 1\mathbf{v} = \mathbf{0}$。

::: proposition prop:independence-criterion (线性无关与其余向量)
向量$\mathbf{v}_1, \dots, \mathbf{v}_k$线性相关，当且仅当其中一个是其余向量的线性组合。
:::

::: proof
假设$c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = \mathbf{0}$且$c_i \neq 0$。把其余各项移到右边，再除以$c_i$：
$$ \mathbf{v}_i = -\frac{c_1}{c_i}\mathbf{v}_1 - \dots - \frac{c_k}{c_i}\mathbf{v}_k , $$
其中求和时略去$\mathbf{v}_i$这一项。反过来，如果$\mathbf{v}_i = \sum_{j \neq i} d_j\mathbf{v}_j$，那么$\sum_{j \neq i} d_j\mathbf{v}_j - \mathbf{v}_i = \mathbf{0}$是一个相关关系，其中$\mathbf{v}_i$的系数是$-1 \neq 0$。
:::

该命题并不是说线性相关的列表中的每个向量都是其余向量的线性组合。在$\mathbb{R}^2$中的列表$(1, 0)$、$(2, 0)$、$(0, 1)$里，前两个向量互为倍数，但$(0, 1)$不是$(1, 0)$和$(2, 0)$的线性组合。@fig:dependent-planar展示了平面上的三个线性相关的向量，其中每一个都是另外两个的线性组合。

::: figure fig:dependent-planar {fig=a1-dependent-planar width=0.6}
$\mathbb{R}^2$中的三个线性相关向量：$\mathbf{w} = 2\mathbf{u} - \mathbf{v}$，所以$2\mathbf{u} - \mathbf{v} - \mathbf{w} = \mathbf{0}$。虚线用$2\mathbf{u}$和$-\mathbf{v}$作出$\mathbf{w}$。
:::

下面的事实是逐次添加一个向量来构建线性无关列表的工具。

::: proposition prop:add-vector (添加张成之外的向量)
设$\mathbf{v}_1, \dots, \mathbf{v}_k$线性无关，$\mathbf{w}$是不在$\operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_k)$中的向量。那么$\mathbf{v}_1, \dots, \mathbf{v}_k, \mathbf{w}$线性无关。
:::

::: proof
设$c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k + d\mathbf{w} = \mathbf{0}$。如果$d \neq 0$，那么$\mathbf{w} = -(c_1/d)\mathbf{v}_1 - \dots - (c_k/d)\mathbf{v}_k$属于张成，这是错误的。所以$d = 0$。于是$c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = \mathbf{0}$，而$\mathbf{v}_i$的线性无关性给出$c_1 = \dots = c_k = 0$。
:::

## 用消元法检验

对于$\mathbb{R}^m$中的向量，这个定义是一个关于齐次方程组的问题。把$\mathbf{v}_1, \dots, \mathbf{v}_k$作为$m \times k$矩阵$A$的各列。那么$c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = A\mathbf{c}$，所以线性相关就是$A\mathbf{c} = \mathbf{0}$的一个非零解。

::: proposition prop:independence-test (消元检验)
$m \times k$矩阵$A$的各列线性无关，当且仅当$N(A) = \{\mathbf{0}\}$，也就是当$\operatorname{rank} A = k$且$A$的每一列都是主元列。
:::

::: proof
第一部分是命题前的说明。由@thm:rank-nullity可知，$A\mathbf{c} = \mathbf{0}$有$k - \operatorname{rank} A$个特解，并且每个解都是这些特解的线性组合。所以$N(A) = \{\mathbf{0}\}$当且仅当没有特解，也就是当$\operatorname{rank} A = k$时成立。
:::

由此立即得到两个结论。超过$m$个的$\mathbb{R}^m$中的向量总是线性相关的，因为此时$A$的列数多于行数，由@cor:more-unknowns可知它有非零解。而$n$个$\mathbb{R}^n$中的向量线性无关，当且仅当方阵$A$可逆，这由@thm:invertible-elementary可得。

::: example ex:four-columns-independence (第2章的矩阵)
@eq:free-example的各列$\mathbf{a}_1 = (1, 2, 1)$、$\mathbf{a}_2 = (3, 6, 3)$、$\mathbf{a}_3 = (0, 1, 2)$、$\mathbf{a}_4 = (2, 7, 8)$线性相关：因为$\mathbb{R}^3$中有四个向量。特解给出两个线性相关关系，即$-3\mathbf{a}_1 + \mathbf{a}_2 = \mathbf{0}$和$-2\mathbf{a}_1 - 3\mathbf{a}_3 + \mathbf{a}_4 = \mathbf{0}$。主元列$\mathbf{a}_1$和$\mathbf{a}_3$线性无关：由这两列组成的矩阵化到两个主元，因为它的第$(1, 0)$行和第$(2, 1)$行已经含有这两个主元。
:::

当我们像@sec:span对张成所做的那样比较系数时，这个检验在其他空间中同样适用。

::: example ex:independent-polynomials (多项式与函数)
1. $\mathcal{P}_2$中的多项式$1 + x$、$x + x^2$和$1 + x^2$线性无关。组合$a(1 + x) + b(x + x^2) + c(1 + x^2)$的系数是$a + c$、$a + b$和$b + c$。这三个系数全为0，当且仅当$a = b = c = 0$：把第一个和第三个相加，再减去第二个，得到$2c = 0$。
2. 单项式$1, x, \dots, x^n$在$\mathcal{P}_n$中是线性无关的，因为一个多项式只有当所有系数都为0时才是零多项式。
3. 函数$\sin x$和$\cos x$在$\mathcal{F}(\mathbb{R})$中是线性无关的。若$a\sin x + b\cos x = 0$对每一个$x$成立，则$x = 0$给出$b = 0$，且$x = \pi/2$给出$a = 0$。
4. 函数$1$、$\cos^2 x$和$\sin^2 x$是相关的，因为$\cos^2 x + \sin^2 x - 1 = 0$对每一个$x$成立。
:::

::: pitfall pit:pairwise
三个向量可能线性相关，即使其中任何两个都不平行。向量$(1, 0)$、$(0, 1)$和$(1, 1)$指向三个不同的方向，并且$(1, 0) + (0, 1) - (1, 1) = \mathbf{0}$。线性无关是整个向量组的性质，而不是其中任意两个向量的性质。
:::

本书的 Lean 库按正文的定义，用组合`∑ i, c i • v i`来定义向量列表`v 0, ..., v (n-1)`是否线性无关，并证明这一定义就是 Mathlib 的`LinearIndependent`。它还证明了@prop:independence-criterion、@prop:add-vector和@prop:independence-test。最后一条的形式是“$A$的列线性无关，当且仅当$A\mathbf{x} = \mathbf{0}$推出$\mathbf{x} = \mathbf{0}$”。

::: lean def:linearly-independent
:::

::: check chk:independence
1. $(1, 2, 3)$、$(2, 3, 4)$和$(3, 4, 5)$是否独立？如果不独立，找出其依赖关系。
2. 对于哪些数$t$，$(1, t)$和$(t, 4)$在$\mathbb{R}^2$中是独立的？
3. $x$、$x^2$和$x(x - 1)$在$\mathcal{P}_2$中是否独立？
:::
