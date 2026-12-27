---
title: 将双线性映射转化为线性映射
---

取$v \in F^2$和$w \in F^3$，以及矩阵
$$ M = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \end{bmatrix}. $$
这个数$\beta(v, w) = v^{\mathsf T} M w = v_1 w_1 + 2 v_1 w_3 + v_2 w_2 - v_2 w_3$取决于六个数，即$v$和$w$的坐标。它不是这些六个数的线性函数：$\beta(2v, 2w) = 4\beta(v, w)$。但如果固定$w$，它就是$v$的线性函数；如果固定$v$，它就是$w$的线性函数。每一项是$v$的一个坐标乘以$w$的一个坐标。

::: definition def:tp-bilinear (双线性映射)
设$V$、$W$和$U$为数域$F$上的向量空间。映射$\beta : V \times W \to U$是**双线性映射**，如果在固定另一个变量时，它对每个变量都是线性的：
$$ \beta(v + v', w) = \beta(v, w) + \beta(v', w), \qquad \beta(cv, w) = c\,\beta(v, w), $$
$$ \beta(v, w + w') = \beta(v, w) + \beta(v, w'), \qquad \beta(v, cw) = c\,\beta(v, w), $$
对所有$v, v' \in V$、$w, w' \in W$和$c \in F$成立。
:::

::: lean def:tp-bilinear
:::

当$U = F$和$W = V$时，这就是一个双线性型，是第十章的主题。这里两个空间可以不同，其值可以位于任意空间$U$中。

::: example ex:tp-bilinear-maps (乘积是双线性的。)
这些映射都是双线性的。检验内容是分配律以及A1中关于标量的规则。

1. 点积 $F^n \times F^n \to F$，$(v, w) \mapsto v^{\mathsf T} w$。
2. 外积$F^m \times F^n \to F^{m \times n}$、$(v, w) \mapsto v w^{\mathsf T}$，其值为$m \times n$矩阵，元素为$v_i w_j$。
3. 矩阵$F^{m \times n} \times F^{n \times p} \to F^{m \times p}$与矩阵$(A, B) \mapsto AB$的乘积。
4. 多项式乘积 $P_a \times P_b \to P_{a+b}$，其中 $P_d$ 是次数不超过 $d$ 的多项式空间。
5. 叉积 $\mathbb{R}^3 \times \mathbb{R}^3 \to \mathbb{R}^3$。
:::

一个双线性映射不是定义在对数空间$V \times W$上的线性映射。对$(v, w)$而言，其和为$(v, 0) + (0, w)$，且为$\beta(v, 0) = \beta(0, w) = 0$，因此线性映射会给出$\beta(v, w) = 0$。两种概念仅在零映射时一致。尽管如此，双线性映射仍可通过一个有限的值表来描述，就像线性映射一样。

::: proposition prop:tp-bilinear-basis (一个双线性映射由其在基向量对上的取值唯一确定。)
设$e_1, \dots, e_m$为$V$的一组基，$f_1, \dots, f_n$为$W$的一组基。对于$U$中的任意$mn$个向量$u_{ij}$，存在唯一一个双线性映射$\beta : V \times W \to U$，使得对所有$i$和$j$都有$\beta(e_i, f_j) = u_{ij}$。它是一
$$ \beta(v, w) = \sum_{i=1}^{m} \sum_{j=1}^{n} v_i w_j\, u_{ij}, \qquad v = \sum_i v_i e_i, \quad w = \sum_j w_j f_j. $$ {#eq:tp-bilinear-coordinates}
:::

::: proof
如果$\beta$是双线性的，将$v$在第一个槽中展开，再将$w$在第二个槽中展开：$\beta(v, w) = \sum_i v_i \beta(e_i, w) = \sum_i \sum_j v_i w_j \beta(e_i, f_j)$。因此，值$\beta(e_i, f_j)$确定了$\beta$。反之，@eq:tp-bilinear-coordinates的右边是双线性的，因为坐标$v_i$关于$v$是线性的，而$w_j$关于$w$也是线性的，并且在$(e_i, f_j)$处取值为$u_{ij}$。
:::

::: lean prop:tp-bilinear-basis
:::

所以双线性映射$V \times W \to U$构成一个维数为$mn \dim U$的向量空间，其维数与从维数为$mn$的空间到$U$的线性映射的维数相同。双线性映射$V \times W \to F$是$mn$个数的表格：对于上面的映射$\beta$，$u_{ij}$是第$M_{ij}$个元素。这引出了本章的问题。

*问题.* 找一个维度为 $mn$ 的空间 $T$，以及一个双线性映射 $\otimes : V \times W \to T$，使得：每一个双线性映射 $\beta : V \times W \to U$ 都是 $T$ 上的一个线性映射与 $\otimes$ 的复合。

对于$V = F^m$和$W = F^n$，@ex:tp-bilinear-maps的外积是一个候选，其定义在$T$这个$m \times n$矩阵的空间上。一个双线性映射$\beta$，其值在基对上为$u_{ij}$，给出矩阵上的线性映射$L(X) = \sum_{i, j} X_{ij} u_{ij}$，且$L(v w^{\mathsf T}) = \sum v_i w_j u_{ij} = \beta(v, w)$。因此$\beta = L \circ \otimes$。下一节将这一概念转化为不依赖于基的定义。

外积的像不是子空间。它是秩至多为1的矩阵组成的集合$v w^{\mathsf T}$，两个这样的矩阵之和的秩可能为2：
$$ e_1 e_1^{\mathsf T} + e_2 e_2^{\mathsf T} = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix} + \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix} = I. $$
所以空间$T$由值$v \otimes w$张成，但其中大多数元素并非这种形式。@fig:tp-rank-one-cone画出了对称$2 \times 2$矩阵的情形。秩至多为1的矩阵构成一个锥，且该锥内任意两点之和仍在此锥内。

::: figure fig:tp-rank-one-cone {fig=a2-tp-rank-one-cone width=0.5}
实对称矩阵$\begin{bmatrix} a & b \\ b & c \end{bmatrix}$作为空间中的点$\bigl(\tfrac{a - c}{2}, b, \tfrac{a + c}{2}\bigr)$。秩至多为1且满足$a, c \ge 0$的矩阵$v v^{\mathsf T}$填满了锥体$ac = b^2$。点$P = e_1 e_1^{\mathsf T}$和$Q = e_2 e_2^{\mathsf T}$位于锥体上，但$P + Q = I$在锥体内部且秩为2。
:::

::: check chk:tp-problem
1. $(v, w) \mapsto v_1 w_2 - v_2 w_1$在$F^2 \times F^2$上是双线性的吗？$(v, w) \mapsto v_1 v_2$呢？
2. 写出本节开头映射$\beta(v, w) = v^{\mathsf T} M w$的值$\beta(e_i, f_j)$。
3. 双线性映射空间的维数是$F^2 \times F^3 \to F^4$。
:::
