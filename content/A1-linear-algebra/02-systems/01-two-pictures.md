---
title: 两幅图
---

这里有两个方程、两个未知数：

$$ \begin{aligned} x - 2y &= 1 \\ 3x + 2y &= 11 \end{aligned} $$ {#eq:two-by-two}

你在学校可能用代入法解过这样的方程组。第一个方程给出$x = 1 + 2y$；把它代入第二个方程，得到$3 + 6y + 2y = 11$，所以$y = 1$，进而$x = 3$。代入法适用于两个方程，但五个方程时代数运算会很繁琐。在建立一种不会陷入繁琐运算的方法之前，我们先从两个角度看看这个小方程组。每种角度都是一幅图，每幅图都说明了另一幅图看不到的东西。

## 行图

一次看一个方程。$(x, y)$与$x - 2y = 1$构成平面上的一条直线；$(1, 0)$、$(3, 1)$和$(5, 2)$是它上面的三个点。$3x + 2y = 11$所对应的点构成第二条直线，经过$(1, 4)$和$(3, 1)$。方程组的解要同时满足两个方程，所以它是两条直线的交点。@fig:row-picture-2d画出了这两条直线。它们在$(3, 1)$处相交，你可以把它代入两个方程验证：$3 - 2 = 1$和$9 + 2 = 11$。

::: figure fig:row-picture-2d {fig=a1-row-picture-2d width=0.55}
@eq:two-by-two的行图。每个方程都是一条直线，解$(3, 1)$是同时位于两条直线上的那个点。
:::

这种看法就是**行图**。把方程组中的每个方程单独画出来，平面中的直线或空间中的平面，再找同时落在所有这些图形上的点。这是中学代数的图，对两个未知数很适用。三个未知数时要在空间中画平面，更难；四个未知数时根本画不出来。

## 列图像

现在沿列而不是沿行来阅读同一个方程组。乘以$x$的数构成一个向量，乘以$y$的数构成第二个向量，右边的数构成第三个向量：

$$ x \begin{bmatrix} 1 \\ 3 \end{bmatrix} + y \begin{bmatrix} -2 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}. $$ {#eq:two-by-two-columns}

这个向量之间的方程和@eq:two-by-two中的两个方程说的是同一件事。它的第一个分量说的是$x - 2y = 1$，第二个分量说的是$3x + 2y = 11$。但现在问题听起来不同了。它问：向量$\mathbf{a}_1 = (1, 3)$和$\mathbf{a}_2 = (-2, 2)$的哪个线性组合等于向量$\mathbf{b} = (1, 11)$？答案还是同一对数字：$x = 3$和$y = 1$：

$$ 3 \begin{bmatrix} 1 \\ 3 \end{bmatrix} + 1 \begin{bmatrix} -2 \\ 2 \end{bmatrix} = \begin{bmatrix} 3 - 2 \\ 9 + 2 \end{bmatrix} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}. $$

@fig:column-picture-2d画出了这个和。三个$\mathbf{a}_1$和一个$\mathbf{a}_2$首尾相接，终点落在点$\mathbf{b}$。

::: figure fig:column-picture-2d {fig=a1-column-picture-2d width=0.55}
同一个方程组的列图。列$\mathbf{a}_1$和$\mathbf{a}_2$是向量，且$3\mathbf{a}_1 + \mathbf{a}_2 = \mathbf{b}$：解$x = 3$、$y = 1$说明每列各要取多少个。
:::

这就是**列图**：方程组的列是向量，未知数是权重。解就是一组权重，使各列按这些权重相加后得到右边的向量。两种图看到的东西不同。在行图中，解是直线相交的点；在列图中，解是一组权重，你看的点是$\mathbf{b}$。行图解释了方程组为什么可能无解，或者有一整条直线上的解。列图把问题变成向量组合的问题。从第4章起，这个问题将引领全书。当且仅当$\mathbf{b}$在列的张成空间里时，方程组才有精确解。

## 线性系统及其矩阵

现在一般地说明什么是方程组。@eq:two-by-two的形式是：每个方程把若干数乘上未知数再相加，并让和等于一个数。

::: definition def:linear-system (线性系统)
设$m$和$n$是正整数。$m$个方程、$n$个未知数$x_1, \dots, x_n$的**线性方程组**是下面这样一组方程

$$ \begin{aligned} a_{11}x_1 + a_{12}x_2 + \dots + a_{1n}x_n &= b_1 \\ a_{21}x_1 + a_{22}x_2 + \dots + a_{2n}x_n &= b_2 \\ &\;\;\vdots \\ a_{m1}x_1 + a_{m2}x_2 + \dots + a_{mn}x_n &= b_m \end{aligned} $$

其中系数$a_{ij}$和右端项$b_i$均为给定实数。一个方程组的解是向量$\mathbf{x} = (x_1, \dots, x_n)$，它属于$\mathbb{R}^n$，且满足所有$m$个方程。该方程组的解集是其所有解组成的集合。
:::

“线性”这个词说明了能出现什么：每个未知数乘上一个数，再把这些乘积相加。像$x^2 + y = 1$这样的方程不是线性的，$xy = 2$和$\sin x = y$也不是。$a_{ij}$的第一个下标表示第几个方程，第二个下标表示第几个未知数，所以$a_{23}$是第二个方程中$x_3$的系数。

系数填入一个具有 $m$ 行和 $n$ 列的表格中，构成方程组的 **系数矩阵** $A$。其第 $i$ 行第 $j$ 列的元素是 $a_{ij}$。第 $i$ 行包含方程 $i$ 的系数，第 $j$ 列包含所有方程中未知数 $x_j$ 的系数。对于 @eq:two-by-two，

$$ A = \begin{bmatrix} 1 & -2 \\ 3 & 2 \end{bmatrix}, \qquad \mathbf{b} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}. $$

第 3 章专门研究矩阵本身。在这里，矩阵是一种写出方程组的方法，不必一遍又一遍地写未知量。列图像告诉我们，矩阵应当怎样作用于向量。设$A$是一个矩阵，有$m$行、$n$列$\mathbf{a}_1, \dots, \mathbf{a}_n$，这些列都是$\mathbb{R}^m$中的向量；再设$\mathbf{x}$属于$\mathbb{R}^n$。**$A$与$\mathbf{x}$的矩阵-向量乘积**，就是以$\mathbf{x}$的各分量为权重，对各列作线性组合所得的向量：

$$ A\mathbf{x} = x_1 \mathbf{a}_1 + x_2 \mathbf{a}_2 + \dots + x_n \mathbf{a}_n. $$ {#eq:matrix-vector}

积是一个位于$\mathbb{R}^m$中的向量，仅当$\mathbf{x}$的项数等于$A$的列数时才有定义。使用这种乘积，整个系统@def:linear-system化为一个方程：

$$ A\mathbf{x} = \mathbf{b}. $$ {#eq:system}

还有另一种方法可以计算$A\mathbf{x}$，即按行计算。矩阵$x_1 \mathbf{a}_1 + \dots + x_n \mathbf{a}_n$的第$i$个元素是$a_{i1}x_1 + \dots + a_{in}x_n$，它是矩阵$A$的第$i$行与$\mathbf{x}$的点积。因此，@eq:system同时表达了两个意思。按列来说，它说明列的线性组合是$\mathbf{b}$。按行来说，它说明每一行与$\mathbf{x}$的点积等于矩阵$\mathbf{b}$中对应的元素，这些就是行图的$m$个方程。

::: example ex:matrix-vector (乘法的两种方法)
设$A$为@eq:two-by-two和$\mathbf{x} = (3, 1)$的矩阵，按列而言，

$$ A\mathbf{x} = 3 \begin{bmatrix} 1 \\ 3 \end{bmatrix} + 1 \begin{bmatrix} -2 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}. $$

按行来看，第一个数是$(1, -2) \cdot (3, 1) = 3 - 2 = 1$，第二个数是$(3, 2) \cdot (3, 1) = 9 + 2 = 11$。两种方法都得到$\mathbf{b}$，所以$\mathbf{x} = (3, 1)$解了$A\mathbf{x} = \mathbf{b}$。手算时按行更快；理解时，按列能告诉你更多。
:::

该产品有两个规则，我们反复使用它们。它们说明$A$以数字对待数量和向量的倍数的方式，来处理向量的和与倍数。

::: proposition prop:mulvec-linear (乘积是线性的)
对于一个矩阵$A$，向量$\mathbf{x}$、$\mathbf{y}$以及一个数$c$：$A(\mathbf{x} + \mathbf{y}) = A\mathbf{x} + A\mathbf{y}$和$A(c\mathbf{x}) = c(A\mathbf{x})$。
:::

::: proof
设$A$的列向量为$\mathbf{a}_1, \dots, \mathbf{a}_n$。由@eq:matrix-vector得$A(\mathbf{x} + \mathbf{y}) = (x_1 + y_1)\mathbf{a}_1 + \dots + (x_n + y_n)\mathbf{a}_n$。将每一项展开，并合并含有$x$的项与含有$y$的项；结果为$(x_1\mathbf{a}_1 + \dots + x_n\mathbf{a}_n) + (y_1\mathbf{a}_1 + \dots + y_n\mathbf{a}_n) = A\mathbf{x} + A\mathbf{y}$。同样地，$A(c\mathbf{x}) = (cx_1)\mathbf{a}_1 + \dots + (cx_n)\mathbf{a}_n = c(x_1\mathbf{a}_1 + \dots + x_n\mathbf{a}_n) = c(A\mathbf{x})$。这两步仅使用了第一章中关于向量和与向量倍数的规则。
:::

兰兰将两条规则表述为一个陈述，用“和”符号$\land$连接：

::: lean prop:mulvec-linear
:::

有一种系统如此常见，以至于有了自己的名称。

::: definition def:homogeneous-system (齐次系统)
一个线性系统$A\mathbf{x} = \mathbf{b}$是**齐次的**，当且仅当它的所有右边项都为零，即$\mathbf{b} = \mathbf{0}$。
:::

一个齐次系统$A\mathbf{x} = \mathbf{0}$总是至少有一个解，即零向量，因为$A\mathbf{0}$是所有权重为零的列的线性组合。在行图中，这些直线或平面都经过原点。@sec:homogeneous询问它在什么情况下有其他解。

## 三个方程，三个未知数

本章的运行例子是

$$ \begin{aligned} x + y + z &= 6 \\ 2x + y - z &= 1 \\ x - y + 2z &= 5 \end{aligned} $$ {#eq:three-by-three}

在行图中，每个方程都表示空间中的一个平面，其法向量分别为$(1, 1, 1)$、$(2, 1, -1)$或$(1, -1, 2)$，如第一章所述。其中两个平面相交于一条直线，第三个平面则与这条直线相交于一点。本章的开篇图@fig:systems-opening绘制了这三个平面以及它们相交的点$(1, 2, 3)$。验证一下：$1 + 2 + 3 = 6$、$2 + 2 - 3 = 1$和$1 - 2 + 6 = 5$。

在柱状图中，$\mathbb{R}^3$有三个列，这三个列的权重相同：

$$ 1 \begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix} + 2 \begin{bmatrix} 1 \\ 1 \\ -1 \end{bmatrix} + 3 \begin{bmatrix} 1 \\ -1 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 + 2 + 3 \\ 2 + 2 - 3 \\ 1 - 2 + 6 \end{bmatrix} = \begin{bmatrix} 6 \\ 1 \\ 5 \end{bmatrix}. $$

在空间中画出行图很困难，三个平面的相交方式也难以直观看出。而列图仍然是三个箭头和一个和。当未知数达到四个时，两种图像都无法手绘，但列图依然有意义：是四个向量在$\mathbb{R}^4$中的组合。

## 有多少个解

行图立刻显示，一个方程组未必有唯一解。@fig:lines-three-cases展示了两条直线在平面上可能出现的三种情况。

::: figure fig:lines-three-cases {fig=a1-lines-three-cases width=0.85}
两个未知数的两个方程。(a) $x + y = 3$和$x - y = 1$相交于唯一的点$(2, 1)$。(b) $x + y = 3$和$x + y = 1$平行：没有任何点同时在这两条直线上。(c) $x + y = 3$和$2x + 2y = 6$是同一条直线，直线上的每个点都是解。
:::

在（b）中，左边相等而右边不等，因此解会使得$3 = 1$成立。在（c）中，第二个方程是第一个方程的两倍，因此它不提供新信息，解集是一整条直线。在空间中，三个平面相交的方式有更多可能。@fig:planes-meet展示了这三种情况。情况（c）值得再看一遍：三个平面中没有两个平行，但没有任何一点同时位于三个平面上。前两个方程$z = 3$和$x = 1$迫使$x + z = 4$成立，而第三个方程要求$x + z = 5$。

::: figure fig:planes-meet {fig=a1-planes-meet width=0.9}
空间中的三个平面。(a) @eq:three-by-three的这三个平面交于一点。(b) 平面$z = 3$、$x = 1$和$x + z = 4$共有一条直线。(c) 平面$z = 3$、$x = 1$和$x + z = 5$两两相交于三条平行直线，且没有任何点同时在这三个平面上。
:::

到目前为止，每幅图中的解集要么是空集，要么是一个点，要么是无穷多个解。它永远不会是两个点或五个点。@sec:general-solution证明了这对任何方程个数和未知数个数的线性方程组都成立。

::: pitfall pit:rows-and-columns
一行$A$包含一个方程的系数；一列包含所有方程中某个未知数的系数。对于@eq:two-by-two，第一列是$(1, 3)$，不是$(1, -2)$。如果你将各行写成列图中的向量，就解出一个不同的系统。
:::

::: pitfall pit:counting-equations
方程个数与未知数个数并不决定解的个数。三个方程三个未知数可能无解，例如@fig:planes-meet(c)；两个方程两个未知数可能有无穷多解，例如@fig:lines-three-cases(c)。
:::

::: check chk:two-pictures
1. 将系统 $2x + y = 5$、$x - y = 1$表示为两个列向量的组合，并求出达到右侧的权重。
2. 画出$x + 2y = 3$、$2x + 4y = 5$的行图。有多少个解？
3. 按列计算$A\mathbf{x}$，并针对$A = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \end{bmatrix}$和$\mathbf{x} = (1, 1, 1)$按行计算。
4. 下列哪些方程关于$x$和$y$是线性的：$3x - y = 0$、$xy = 1$、$x + 2 = y$、$x + 1/y = 2$？
:::
