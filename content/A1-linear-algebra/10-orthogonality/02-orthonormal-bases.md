---
title: 正交归一基
---

把$\mathbf{v} = (1, 2, 3)$写成$\mathbb{R}^3$的基$\mathbf{u}_1 = (1, 1, 1)$、$\mathbf{u}_2 = (1, -1, 0)$、$\mathbf{u}_3 = (1, 1, -2)$下的坐标。在第五章，这需要解一个$3 \times 3$方程组来求坐标。但这三个向量彼此正交：$\mathbf{u}_1 \cdot \mathbf{u}_2 = 0$、$\mathbf{u}_1 \cdot \mathbf{u}_3 = 0$和$\mathbf{u}_2 \cdot \mathbf{u}_3 = 0$。将$\mathbf{v} = c_1\mathbf{u}_1 + c_2\mathbf{u}_2 + c_3\mathbf{u}_3$与$\mathbf{u}_1$作点积。右边三项中有两项为0，剩下的是$\mathbf{v} \cdot \mathbf{u}_1 = c_1 \, \mathbf{u}_1 \cdot \mathbf{u}_1$，因此$c_1 = 6/3 = 2$。同样地，$c_2 = -1/2$、$c_3 = -3/6 = -1/2$。检验：$2(1, 1, 1) - \tfrac12(1, -1, 0) - \tfrac12(1, 1, -2) = (1, 2, 3)$。每个坐标只需一次点积，不用解方程组。

## 正交向量列与正交归一列表

::: definition def:orthogonal-set (正交向量组)
一个内积空间中的向量列$\mathbf{u}_1, \dots, \mathbf{u}_k$称为**正交向量组**，当且仅当对所有$i \neq j$，都有$\langle \mathbf{u}_i, \mathbf{u}_j \rangle = 0$。
:::

::: definition def:orthonormal (正交归一列与正交归一基)
一个向量列$\mathbf{q}_1, \dots, \mathbf{q}_k$称为**正交归一的**，当它是单位向量组成的正交向量组时：
$$ \langle \mathbf{q}_i, \mathbf{q}_j \rangle = \begin{cases} 1 & \text{if } i = j, \\ 0 & \text{if } i \neq j. \end{cases} $$ {#eq:orth-orthonormal}
内积空间$V$的一个**正交归一基**，是一个同时为$V$的基的正交归一列。
:::

我们用字母$\mathbf{q}$表示正交归一列中的向量。正交向量组可以含零向量，但正交归一列不能，因为其中每个向量的长度都是1。如果$\mathbf{u}_1, \dots, \mathbf{u}_k$是非零向量组成的正交向量组，那么$\mathbf{u}_1 / \lVert \mathbf{u}_1 \rVert, \dots, \mathbf{u}_k / \lVert \mathbf{u}_k \rVert$是正交归一的：除以正数后，内积仍为0，长度变为1。

::: example ex:orth-orthonormal-lists (正交归一列)
1. $\mathbb{R}^n$的标准基$\mathbf{e}_1, \dots, \mathbf{e}_n$是一个正交归一基。
2. 向量$\mathbf{q}_1 = (\tfrac35, \tfrac45)$和$\mathbf{q}_2 = (-\tfrac45, \tfrac35)$构成$\mathbb{R}^2$的一个正交归一基。它们是把标准基旋转角$\theta$得到的，其中$\cos\theta = \tfrac35$。
3. 向量$(1, 1, 1)/\sqrt3$、$(1, -1, 0)/\sqrt2$和$(1, 1, -2)/\sqrt6$是开篇例子中的三个向量各自除以自己的长度得到的结果。它们构成$\mathbb{R}^3$的一个正交归一基。
4. 在$[-\pi, \pi]$上的连续函数空间中，取$\langle f, g \rangle = \int_{-\pi}^{\pi} f g \, dx$，这组函数$1, \cos x, \sin x, \cos 2x, \sin 2x, \dots$构成正交函数组。例如$\int_{-\pi}^{\pi} \sin x \cos x \, dx = \tfrac12 \int_{-\pi}^{\pi} \sin 2x \, dx = 0$。第十一章用这组函数逼近函数。
5. 向量列$(1, 0)$、$(1, 1)$是$\mathbb{R}^2$的一个基，但不是正交向量组，因为$(1, 0) \cdot (1, 1) = 1$。
:::

## 正交向量组线性无关

::: theorem thm:orthogonal-independent (正交向量组线性无关)
由非零向量组成的正交向量组$\mathbf{u}_1, \dots, \mathbf{u}_k$线性无关。特别地，每个正交归一列都线性无关；一个由$n$个向量组成、位于$n$维空间中的正交归一列，就是一个正交归一基。
:::

::: proof
设$c_1\mathbf{u}_1 + \dots + c_k\mathbf{u}_k = \mathbf{0}$。将两边与$\mathbf{u}_j$作内积。由线性性，
$$ c_1 \langle \mathbf{u}_1, \mathbf{u}_j \rangle + \dots + c_k \langle \mathbf{u}_k, \mathbf{u}_j \rangle = \langle \mathbf{0}, \mathbf{u}_j \rangle = 0 . $$
含$i \neq j$的每一项都是0，因此$c_j \langle \mathbf{u}_j, \mathbf{u}_j \rangle = 0$。由于$\mathbf{u}_j \neq \mathbf{0}$，正定性给出$\langle \mathbf{u}_j, \mathbf{u}_j \rangle > 0$，于是$c_j = 0$。这对每个$j$都成立。最后一部分由@cor:n-vectors-basis得到：$n$个线性无关向量位于$n$维空间中，构成一组基。
:::

该定理告诉你，例如，函数$1, \cos x, \sin x, \dots, \cos nx, \sin nx$是线性无关的，这一点从它们的图像中很难直接看出。

## 由内积定义的坐标

开篇的计算对每个内积空间都成立。

::: proposition prop:orth-coordinates (正交基下的坐标)
设$\mathbf{u}_1, \dots, \mathbf{u}_n$是$V$的一个正交基，且由非零向量构成。则$V$中的每一个$\mathbf{v}$都是
$$ \mathbf{v} = \frac{\langle \mathbf{v}, \mathbf{u}_1 \rangle}{\langle \mathbf{u}_1, \mathbf{u}_1 \rangle}\mathbf{u}_1 + \dots + \frac{\langle \mathbf{v}, \mathbf{u}_n \rangle}{\langle \mathbf{u}_n, \mathbf{u}_n \rangle}\mathbf{u}_n . $$
如果基$\mathbf{q}_1, \dots, \mathbf{q}_n$是正交归一的，该公式变为
$$ \mathbf{v} = \langle \mathbf{v}, \mathbf{q}_1 \rangle \mathbf{q}_1 + \dots + \langle \mathbf{v}, \mathbf{q}_n \rangle \mathbf{q}_n . $$ {#eq:orth-coordinates}
:::

::: proof
由于$\mathbf{u}_i$构成一组基，对某些数$c_i$，有$\mathbf{v} = c_1\mathbf{u}_1 + \dots + c_n\mathbf{u}_n$。与$\mathbf{u}_j$作内积得到$\langle \mathbf{v}, \mathbf{u}_j \rangle = c_j \langle \mathbf{u}_j, \mathbf{u}_j \rangle$，正如@thm:orthogonal-independent的证明中那样。再除以$\langle \mathbf{u}_j, \mathbf{u}_j \rangle > 0$。对于正交归一基，每个$\langle \mathbf{q}_j, \mathbf{q}_j \rangle$都等于1。
:::

所以$\mathbf{v}$在正交归一基下的第$j$个坐标是$\langle \mathbf{v}, \mathbf{q}_j \rangle$，即$\mathbf{v}$在$\mathbf{q}_j$所在直线上投影长度的带符号值。@fig:orthonormal-coordinates在平面中显示了这一点。

::: figure fig:orthonormal-coordinates {fig=a1-orthonormal-coordinates width=0.6}
向量$\mathbf{v} = (2, 1)$在正交基$\mathbf{q}_1 = (\tfrac35, \tfrac45)$、$\mathbf{q}_2 = (-\tfrac45, \tfrac35)$下的坐标表示。虚线从$\mathbf{v}$分别垂直投向两条直线，落点分别为$\langle \mathbf{v}, \mathbf{q}_1 \rangle \mathbf{q}_1 = 2\mathbf{q}_1$和$\langle \mathbf{v}, \mathbf{q}_2 \rangle \mathbf{q}_2 = -\mathbf{q}_2$。
:::

这里 $\mathbf{v} \cdot \mathbf{q}_1 = \tfrac65 + \tfrac45 = 2$ 和 $\mathbf{v} \cdot \mathbf{q}_2 = -\tfrac85 + \tfrac35 = -1$，所以 $\mathbf{v} = 2\mathbf{q}_1 - \mathbf{q}_2$。验证：$2(\tfrac35, \tfrac45) - (-\tfrac45, \tfrac35) = (2, 1)$。

在正交基中，无论空间如何，内积和长度都通过点积从坐标计算得出。

::: proposition prop:orth-parseval (坐标求长度)
设$\mathbf{q}_1, \dots, \mathbf{q}_n$为$V$的一个标准正交基，并设$\mathbf{v} = \sum a_i\mathbf{q}_i$和$\mathbf{w} = \sum b_i\mathbf{q}_i$。则
$$ \langle \mathbf{v}, \mathbf{w} \rangle = a_1 b_1 + \dots + a_n b_n \quad\text{and}\quad \lVert \mathbf{v} \rVert^2 = a_1^2 + \dots + a_n^2 . $$ {#eq:orth-parseval}
:::

::: proof
按每个位置上的线性性质展开：$\langle \mathbf{v}, \mathbf{w} \rangle = \sum_i \sum_j a_i b_j \langle \mathbf{q}_i, \mathbf{q}_j \rangle$。由@eq:orth-orthonormal，只有$i = j$的项保留下来，每一项都是$a_i b_i$。把$\mathbf{w} = \mathbf{v}$代入第二个公式。
:::

::: lean prop:orth-parseval
:::

对于上面的$\mathbf{v} = (2, 1)$，$\lVert \mathbf{v} \rVert^2 = 2^2 + (-1)^2 = 5$，这也等于标准基下的$2^2 + 1^2$。公式@eq:orth-parseval就是勾股定理，两条直角边为$n$。在非正交基下这个公式不成立：在基$(1, 0)$、$(1, 1)$中，向量$(0, 1)$的坐标是$-1$和$1$，而$(-1)^2 + 1^2 = 2 \neq 1$。

## 列向量标准正交的矩阵

把$\mathbb{R}^m$中的向量$\mathbf{q}_1, \dots, \mathbf{q}_k$作为$m \times k$矩阵$Q$的列。矩阵$Q^{\mathsf T}Q$的$(i, j)$元是$Q^{\mathsf T}$的第$i$行与$Q$的第$j$列之积，即$\mathbf{q}_i \cdot \mathbf{q}_j$。所以
$$ \text{the columns of } Q \text{ are orthonormal} \quad\text{exactly when}\quad Q^{\mathsf T}Q = I_k . $$ {#eq:orth-qtq}
这是对所有向量对的@eq:orth-orthonormal。如果$k = m$，则向量$\mathbf{v}$在列向量构成的基下的坐标是$\mathbf{c} = (\mathbf{q}_1 \cdot \mathbf{v}, \dots, \mathbf{q}_m \cdot \mathbf{v}) = Q^{\mathsf T}\mathbf{v}$。在第五章中，这些坐标是$\mathbf{c} = Q^{-1}\mathbf{v}$，因此这类$Q$的逆就是其转置。@sec:orthogonal-matrices研究这些矩阵。

::: example ex:orth-coordinates-matrix (用一个矩阵乘法求出坐标)
设$Q$的列向量为$(1, 1, 1)/\sqrt3$、$(1, -1, 0)/\sqrt2$和$(1, 1, -2)/\sqrt6$，且设$\mathbf{v} = (1, 2, 3)$。则
$$ Q^{\mathsf T}\mathbf{v} = \left( \frac{6}{\sqrt3}, \frac{-1}{\sqrt2}, \frac{-3}{\sqrt6} \right) = \left( 2\sqrt3, -\frac{\sqrt2}{2}, -\frac{\sqrt6}{2} \right) . $$
这些是在该标准正交基下的坐标。它们与开头的数$2, -\tfrac12, -\tfrac12$相差因子$\sqrt3$、$\sqrt2$、$\sqrt6$，这些因子是向量缩放前的长度。它们的平方和是$12 + \tfrac12 + \tfrac32 = 14 = \lVert \mathbf{v} \rVert^2$，正如@prop:orth-parseval所述。
:::

::: pitfall pit:orth-formula-needs-orthogonal
公式$c_j = \langle \mathbf{v}, \mathbf{u}_j \rangle / \langle \mathbf{u}_j, \mathbf{u}_j \rangle$只对正交基成立。在基$\mathbf{u}_1 = (1, 0)$、$\mathbf{u}_2 = (1, 1)$中，它对$\mathbf{v} = (0, 1)$给出的数是$0$和$\tfrac12$，以及$0\mathbf{u}_1 + \tfrac12\mathbf{u}_2 = (\tfrac12, \tfrac12) \neq \mathbf{v}$。真正的坐标是$-1$和$1$。如果基不正交，就解方程组，或者先用@sec:gram-schmidt把基正交化。
:::

::: check chk:orthonormal-bases
1. 证明$(1, 2, 2)/3$、$(2, 1, -2)/3$和$(2, -2, 1)/3$构成$\mathbb{R}^3$的一个标准正交基，并求出$(3, 0, 3)$在该基下的坐标。
2. 对于哪些数$a$和$b$，$(a, b)$是与$(\tfrac35, \tfrac45)$垂直的单位向量？
3. 一个$4 \times 2$矩阵$Q$满足$Q^{\mathsf T}Q = I_2$。对于$\mathbf{x} = (3, 4)$，$\lVert Q\mathbf{x} \rVert$是什么？
:::
