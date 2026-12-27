---
title: 矩阵作为从 R^n 到 R^m 的映射
---

在第二章中，矩阵是一个方程组的系数表。这里我们让矩阵有了自己的名字，也有了自己的作用。

::: definition def:matrix (矩阵)
设$m$和$n$是正整数。一个$m \times n$**矩阵**是$m$行$n$列、由$mn$个实数排成的表。矩阵$A$中第$i$行第$j$列的数叫做元素$a_{ij}$，我们记作$A = [a_{ij}]$。两个矩阵相等，当且仅当它们大小相同，并且每个位置上的数都相同。所有$m \times n$矩阵组成的集合记作$\mathbb{R}^{m \times n}$。
:::

在Lean中，一个$m \times n$矩阵是行位置与列位置的函数，其Mathlib类型为`Matrix`：

::: lean def:matrix
:::

一个$n \times n$矩阵是[方阵]{.idx}。$m \times n$矩阵的列$j$是一个位于$\mathbb{R}^m$中的向量$\mathbf{a}_j$，行$i$是一组$n$个数。相同大小的矩阵逐项相加，一个数乘以每个元素，如同向量运算一样。所有元素均为0的$m \times n$矩阵称为[零矩阵]{.idx}$0$。

## 一个矩阵移动向量

第2章的矩阵向量积是将列向量以$\mathbf{x}$中的元素为权重进行组合：

$$ A\mathbf{x} = x_1 \mathbf{a}_1 + x_2 \mathbf{a}_2 + \dots + x_n \mathbf{a}_n . $$

所以，一个$m \times n$矩阵$A$把$\mathbb{R}^n$中的每个向量$\mathbf{x}$变成$\mathbb{R}^m$中的向量$A\mathbf{x}$。我们把$\mathbf{x} \mapsto A\mathbf{x}$称为[矩阵的映射]{.idx}，也说$A$作用在$\mathbb{R}^n$上。取$\mathbf{x} = \mathbf{e}_j$，即第$j$个位置为1的标准单位向量。除了$\mathbf{a}_j$的权重外，其他权重都是0，所以

$$ A\mathbf{e}_j = \mathbf{a}_j . $$ {#eq:columns-images}

第$j$列的$A$是$A$发送$\mathbf{e}_j$的地方。这一事实让你能将矩阵看作一幅图像，并将图像写成矩阵。@fig:columns-image以一个$2 \times 2$矩阵为例展示了这一点。

::: figure fig:columns-image {fig=a1-columns-image width=0.95}
$A = \begin{bmatrix} 3 & 1 \\ 1 & 2 \end{bmatrix}$的各列分别是$\mathbf{e}_1$和$\mathbf{e}_2$的像。(a) 向量$\mathbf{x} = (1, 2)$在方格纸上为$\mathbf{e}_1 + 2\mathbf{e}_2$。(b) 它的像$A\mathbf{x} = (5, 5)$在这些列张成的网格上为$\mathbf{a}_1 + 2\mathbf{a}_2$。
:::

::: example ex:columns-image (一个点及其像点)
设$A = \begin{bmatrix} 3 & 1 \\ 1 & 2 \end{bmatrix}$和$\mathbf{x} = (1, 2)$。则$\mathbf{x} = 1\mathbf{e}_1 + 2\mathbf{e}_2$，且
$$ A\mathbf{x} = 1 \begin{bmatrix} 3 \\ 1 \end{bmatrix} + 2 \begin{bmatrix} 1 \\ 2 \end{bmatrix} = \begin{bmatrix} 5 \\ 5 \end{bmatrix}. $$
向量$\mathbf{x}$沿$\mathbf{e}_1$走一步，沿$\mathbf{e}_2$走两步。它的像沿$\mathbf{a}_1$走一步，沿$\mathbf{a}_2$走两步，如@fig:columns-image所示。这个映射保持权重，但改变箭头。
:::

矩阵的映射保持和与倍数：$A(\mathbf{x} + \mathbf{y}) = A\mathbf{x} + A\mathbf{y}$和$A(c\mathbf{x}) = cA\mathbf{x}$，由@prop:mulvec-linear。由此得到三个结论，可以在@fig:matrices-opening中看到。原点保持不动，因为$A\mathbf{0} = \mathbf{0}$。直线$\mathbf{p} + t\mathbf{d}$映射到点集$A\mathbf{p} + tA\mathbf{d}$：这个点集是一条直线，或者在$A\mathbf{d} = \mathbf{0}$时是一个点。直线上等距分布的点，如$\mathbf{p}$、$\mathbf{p} + \mathbf{d}$、$\mathbf{p} + 2\mathbf{d}$，映射后仍然等距分布。因此，正方形网格映射成由平行四边形组成的网格，或者发生坍缩。

## 平面的映射图集

下列平面的映射都保持和与倍数。由@eq:columns-images可知，它的矩阵第一列是$\mathbf{e}_1$的像，第二列是$\mathbf{e}_2$的像。@fig:map-gallery展示了每个映射作用在一座房子上的效果。

1. 绕原点旋转角度$\theta$的[旋转]{.idx}，把$\mathbf{e}_1$变为$(\cos\theta, \sin\theta)$，把$\mathbf{e}_2$变为$(-\sin\theta, \cos\theta)$。
2. 关于直线$y = x$的[反射]{.idx}交换$\mathbf{e}_1$和$\mathbf{e}_2$。
3. 剪切使$\mathbf{e}_1$保持不变，并将$\mathbf{e}_2$移动到$(1, 1)$。各点向右滑动，滑动距离与其高度成正比。
4. 沿$x$轴拉伸2倍会使$\mathbf{e}_1$加倍并保持$\mathbf{e}_2$。
5. 到$x$轴上的[投影]{.idx}保持$\mathbf{e}_1$不变，把$\mathbf{e}_2$送到$\mathbf{0}$。

$$ R_\theta = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}, \quad \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}, \quad \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}, \quad \begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}, \quad \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}. $$

::: figure fig:map-gallery {fig=a1-map-gallery width=1.0}
五张平面图作用于一座房子，图中灰色为作用前，彩色为作用后。（a）绕$90^\circ$旋转。（b）关于直线$y = x$的反射。（c）剪切。（d）沿$x$轴拉伸2倍。（e）投影到$x$轴上，将房子压成一条线段。
:::

::: example ex:rotation-matrix (旋转90度)
对于$\theta = 90^\circ$、$\cos\theta = 0$和$\sin\theta = 1$，所以
$$ R_{90} = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}, \qquad R_{90}\begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} -y \\ x \end{bmatrix}. $$
点$(2, 1)$映射到$(-1, 2)$。点积$(2, 1) \cdot (-1, 2) = 0$，因此像与该点垂直，且两者长度均为$\sqrt5$。
:::

投影会丢失信息：点$(3, 0)$和点$(3, 5)$有相同的像$(3, 0)$。其余四个映射不丢失信息，且@sec:inverses展示了如何恢复它们。

::: remark rem:every-linear-map
列表还可以继续。取任意从$\mathbb{R}^n$到$\mathbb{R}^m$的映射$T$，满足$T(\mathbf{x} + \mathbf{y}) = T\mathbf{x} + T\mathbf{y}$和$T(c\mathbf{x}) = cT\mathbf{x}$。设$A$是以$T\mathbf{e}_1, \dots, T\mathbf{e}_n$为各列的矩阵。则$T\mathbf{x} = T(x_1\mathbf{e}_1 + \dots + x_n\mathbf{e}_n) = x_1 T\mathbf{e}_1 + \dots + x_n T\mathbf{e}_n = A\mathbf{x}$。因此，每个这样的映射恰好是一个矩阵的映射。第6章把这些映射称为线性映射，并以此为基础继续展开。
:::

::: pitfall
每个点都由同一个向量$\mathbf{b} \neq \mathbf{0}$、$\mathbf{x} \mapsto \mathbf{x} + \mathbf{b}$移动，并不是矩阵所表示的变换。这种移动会改变原点的位置，而矩阵的变换永远不会改变原点。计算机图形学通过给坐标增加一个等于1的第三坐标，将这类移动转化为矩阵运算，这就是@exr:translation-trick的思想。
:::

::: check chk:matrices-as-maps
1. 写出$2 \times 3$矩阵$A$，其中$a_{ij} = i + j$，并计算$A(1, 0, -1)$。
2. 求平面映射的矩阵，该映射把$\mathbf{e}_1$送到$(1, 2)$，把$\mathbf{e}_2$送到$(0, -1)$。
3. 求关于$x$轴的反射矩阵，以及$(3, 4)$的像。
:::
