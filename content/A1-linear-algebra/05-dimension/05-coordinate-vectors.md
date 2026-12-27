---
title: 坐标
---

一组基用一组数来标记每个向量。由@prop:unique-combination，每个向量$\mathbf{x}$都是基向量的一种组合，所以这种组合的系数确定了$\mathbf{x}$。有了这些系数，任何$n$维空间中的计算都变成了$\mathbb{R}^n$中的计算，或在域$\mathbb{F}$上的$\mathbb{F}^n$中的计算。

::: definition def:coordinates (坐标向量)
设$\mathcal{B} = (\mathbf{v}_1, \dots, \mathbf{v}_n)$为$V$的一个基，且设$\mathbf{x} = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$。向量$\mathbf{x}$在基$\mathcal{B}$下的**坐标向量**是
$$ [\mathbf{x}]_{\mathcal{B}} = (c_1, \dots, c_n) . $$
$c_i$是$\mathbf{x}$在$\mathcal{B}$中的坐标。
:::

坐标依赖于基的顺序：如果交换$\mathbf{v}_1$和$\mathbf{v}_2$，那么$c_1$和$c_2$就会互换位置。在$\mathbb{R}^n$的标准基中，$\mathbf{x}$的坐标就是它的各分量，即$[\mathbf{x}]_{\mathcal{E}} = \mathbf{x}$，其中$\mathcal{E} = (\mathbf{e}_1, \dots, \mathbf{e}_n)$。在$\mathcal{P}_n$中取基$1, x, \dots, x^n$时，多项式的坐标就是它的系数。

## 平面上的坐标

取$\mathbb{R}^2$的基$\mathbf{b}_1 = (2, 1)$、$\mathbf{b}_2 = (1, 2)$，以及向量$\mathbf{x} = (4, 5)$。那么$\mathbf{x} = \mathbf{b}_1 + 2\mathbf{b}_2$，所以$[\mathbf{x}]_{\mathcal{B}} = (1, 2)$。@fig:basis-grid画出了$c_1$为整数的直线和$c_2$为整数的直线。这些直线构成平行四边形的网格，$\mathbf{x}$的坐标就是从$\mathbf{0}$沿网格走到$\mathbf{x}$所需的步数。

::: figure fig:basis-grid {fig=a1-basis-grid width=0.9}
基$\mathbf{b}_1 = (2, 1)$、$\mathbf{b}_2 = (1, 2)$的网格，画在标准基的网格上。（a）向量$\mathbf{x} = (4, 5)$沿$\mathbf{b}_1$走一步，沿$\mathbf{b}_2$走两步，所以$[\mathbf{x}]_{\mathcal{B}} = (1, 2)$。（b）在标准基中，同一个向量的坐标是$(4, 5)$。
:::

求向量$\mathbb{R}^n$的坐标，需解一个线性方程组。设$B$为由列向量$\mathbf{b}_1, \dots, \mathbf{b}_n$构成的$n \times n$矩阵。则$c_1\mathbf{b}_1 + \dots + c_n\mathbf{b}_n = B\mathbf{c}$，因此坐标是方程组$B\mathbf{c} = \mathbf{x}$的解。$B$的列向量线性无关，所以$B$可逆，依据@thm:invertible-elementary。
$$ [\mathbf{x}]_{\mathcal{B}} = B^{-1}\mathbf{x} , \qquad \mathbf{x} = B\,[\mathbf{x}]_{\mathcal{B}} . $$ {#eq:coordinates-inverse}
对于图中的这组基，
$$ B^{-1}\mathbf{x} = \frac{1}{3}\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}\begin{bmatrix} 4 \\ 5 \end{bmatrix} = \frac{1}{3}\begin{bmatrix} 3 \\ 6 \end{bmatrix} = \begin{bmatrix} 1 \\ 2 \end{bmatrix} . $$
实际上，我们通过消元法求解$B\mathbf{c} = \mathbf{x}$，而不计算$B^{-1}$。对于$\mathbb{R}^n$的两组基$\mathcal{B}$和$\mathcal{C}$，设对应的矩阵为$B$和$C$，由@eq:coordinates-inverse可得$C[\mathbf{x}]_{\mathcal{C}} = B[\mathbf{x}]_{\mathcal{B}}$，因此$[\mathbf{x}]_{\mathcal{C}} = C^{-1}B\,[\mathbf{x}]_{\mathcal{B}}$。第六章将研究这种基变换。

## 坐标是线性的

向量和的坐标等于坐标的和。正是这一事实使我们能在$\mathbb{F}^n$中代替$V$进行计算。

::: proposition prop:coordinates-linear (坐标保持运算)
设$\mathcal{B}$为$V$的一个基。对$V$中的任意向量$\mathbf{x}$、$\mathbf{y}$及任一标量$c$，
$$ [\mathbf{x} + \mathbf{y}]_{\mathcal{B}} = [\mathbf{x}]_{\mathcal{B}} + [\mathbf{y}]_{\mathcal{B}} , \qquad [c\mathbf{x}]_{\mathcal{B}} = c\,[\mathbf{x}]_{\mathcal{B}} . $$
每个列表$(c_1, \dots, c_n)$都是$V$中唯一一个向量的坐标向量，该列表在$\mathbb{F}^n$中。
:::

::: proof
设$\mathbf{x} = \sum a_i\mathbf{v}_i$，$\mathbf{y} = \sum b_i\mathbf{v}_i$。那么由向量空间的运算规则，$\mathbf{x} + \mathbf{y} = \sum (a_i + b_i)\mathbf{v}_i$，$c\mathbf{x} = \sum (ca_i)\mathbf{v}_i$。由@prop:unique-combination，这些就是给出坐标的组合，所以$\mathbf{x} + \mathbf{y}$的坐标是$a_i + b_i$，$c\mathbf{x}$的坐标是$ca_i$。再由@prop:unique-combination，列表$(c_1, \dots, c_n)$是$\sum c_i\mathbf{v}_i$的坐标向量，且不是其他任何向量的坐标向量。
:::

所以$\mathbf{x} \mapsto [\mathbf{x}]_{\mathcal{B}}$是$V$与$\mathbb{F}^n$之间的一个一一对应，并且保持和与标量乘法。把$V$中的向量换成它们的坐标向量后，组合方式不变；$\mathbf{0}$对应到$\mathbf{0}$。所以，$V$中的向量线性无关，当且仅当它们的坐标向量线性无关；一个向量属于其他向量的张成，当且仅当它的坐标向量属于那些向量的坐标向量的张成。本章中关于$n$维空间的每个问题，都变成了关于$\mathbb{F}^n$的问题，并可用消元法解答。第六章把这样的对应称为同构。

::: example ex:polynomials-by-coordinates (用消元法处理多项式)
$p_1 = 1 + 2x + x^2$、$p_2 = 2 + 5x + 3x^2$和$p_3 = x + x^2$是否为$\mathcal{P}_2$的一个基？在基$1, x, x^2$下，坐标向量为$(1, 2, 1)$、$(2, 5, 3)$和$(0, 1, 1)$。将它们作为列向量并进行化简：
$$ \begin{bmatrix} 1 & 2 & 0 \\ 2 & 5 & 1 \\ 1 & 3 & 1 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \\ 0 & 1 & 1 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 0 & -2 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{bmatrix} . $$
秩为2，所以这三个多项式线性相关，不构成一组基。化简后矩阵的第三列给出了线性关系$p_3 = -2p_1 + p_2$，验证可得$-2 - 4x - 2x^2 + 2 + 5x + 3x^2 = x + x^2$。
:::

## 另一组多项式基

单项式并不总是$\mathcal{P}_2$的最佳基。取三个点$0$、$1$、$2$，以及多项式
$$ L_0 = \tfrac{1}{2}(x - 1)(x - 2), \qquad L_1 = -x(x - 2), \qquad L_2 = \tfrac{1}{2}x(x - 1) . $$
每个$L_j$在点$j$处取值为1，在其他两个点处取值为0，如@fig:polynomial-basis所示。它们相互独立：若$a L_0 + b L_1 + c L_2 = 0$，则在$0$、$1$、$2$处的值分别给出$a = 0$、$b = 0$、$c = 0$。因此由@cor:n-vectors-basis可知，它们构成$\mathcal{P}_2$的一组基，即这些点的拉格朗日基。

::: figure fig:polynomial-basis {fig=a1-polynomial-basis width=0.95}
$\mathcal{P}_2$的两个基。（a）单项式$1$、$x$、$x^2$。（b）点$0$、$1$、$2$的拉格朗日基$L_0$、$L_1$、$L_2$：每个$L_j$在点$j$处的值为1，在其余两个点处的值为0。
:::

拉格朗日基中的坐标是数值。对于$p$在$\mathcal{P}_2$中，多项式$p(0)L_0 + p(1)L_1 + p(2)L_2$在三个点上的值与$p$相同。两者的差至多是二次多项式且有三个根，因此它是零多项式。所以
$$ [p]_{\mathcal{L}} = \bigl( p(0), p(1), p(2) \bigr) . $$
对于$p = 1 + x + x^2$，单项式坐标是$(1, 1, 1)$，拉格朗日坐标是$(1, 3, 7)$。关于值的问题，例如“求通过三个给定点的次数不超过2的多项式”，其答案立刻出现在拉格朗日基中。关于系数的问题，其答案则出现在单项式基中。第二章的@exr:interpolation通过线性方程组找到了这样的抛物线。拉格朗日基给出答案时无需解方程组。

本书的Lean库为Mathlib基础`b`到`b.repr`定义了$[\mathbf{x}]_{\mathcal{B}}$，即Mathlib为每个基础所附带的映射。它证明坐标可以重建$\mathbf{x}$，且它们是唯一能实现重建的权重，以及@prop:coordinates-linear。

::: lean def:coordinates
:::

::: check chk:coordinates
1. 求$(3, 3)$在$(2, 1)$、$(1, 2)$构成的$\mathbb{R}^2$的基下的坐标。
2. 求$x^2$在$\mathcal{P}_2$的基$1$$1 + x$$(1 + x)^2$下的坐标。
3. $L_1$在单项式基下的坐标是什么？
:::
