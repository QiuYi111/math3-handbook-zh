---
title: 齐次系统
---

齐次方程组$A\mathbf{x} = \mathbf{0}$总有解：$\mathbf{x} = \mathbf{0}$，因为$A\mathbf{0} = \mathbf{0}$。这就是**平凡解**。所以，对其次方程组来说，从来不需要问它是否相容；要问的是，它有没有不同于$\mathbf{0}$的解。第 4 章和第 5 章都建立在这个问题上。$A\mathbf{x} = \mathbf{0}$的非零解，是$A$的列向量的一种组合：权重不全为零，加起来却是零；这说明某些列可以由其他列组合出来。化学家在配平化学反应（@sec:networks）时会遇到这个问题，第 5 章正是在此基础上建立维数的概念。

先看一个方程、三个未知数：$x + 2y - z = 0$。它的解构成一个过原点的平面。这个矩阵$[1 \;\; 2 \;\; {-1}]$不用再化简，已经是简化阶梯形：$x$是主元变量，$y$和$z$是自由变量。特殊解是

$$ \mathbf{s}_1 = \begin{bmatrix} -2 \\ 1 \\ 0 \end{bmatrix} \ (y = 1, z = 0), \qquad \mathbf{s}_2 = \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} \ (y = 0, z = 1), $$

由@thm:rank-nullity，它的解是组合$c_1\mathbf{s}_1 + c_2\mathbf{s}_2$。@fig:null-plane画出了这个平面以及其中的两个特殊解。它们的和$(-1, 1, 1)$在同一个平面内，任一特殊解的任意倍数也在这个平面内：你可以验证$-1 + 2 - 1 = 0$。

::: figure fig:null-plane {fig=a1-null-plane width=0.5}
$x + 2y - z = 0$的解构成一个通过原点的平面。特殊解$\mathbf{s}_1 = (-2, 1, 0)$和$\mathbf{s}_2 = (1, 0, 1)$位于该平面内，它们的和也位于该平面内：该平面在加法和倍数运算下封闭。
:::

## 解的和与数乘

该图对一个平面所展示的内容，对每一个齐次系统都成立。

::: proposition prop:homogeneous-closed (齐次方程组的解)
如果$\mathbf{x}$和$\mathbf{y}$解$A\mathbf{x} = \mathbf{0}$，那么$\mathbf{x} + \mathbf{y}$和$c\mathbf{x}$对每个数$c$也都是解。
:::

::: proof
由@prop:mulvec-linear，有$A(\mathbf{x} + \mathbf{y}) = A\mathbf{x} + A\mathbf{y} = \mathbf{0} + \mathbf{0} = \mathbf{0}$和$A(c\mathbf{x}) = c(A\mathbf{x}) = c\mathbf{0} = \mathbf{0}$。
:::

所以，齐次方程组的解构成一个集合：它包含$\mathbf{0}$，并且对加法和数乘封闭。第 4 章把这样的集合称为子空间，并把这个集合称为$A$的零空间。右端不为零的方程组没有这种性质。$x + 2y = 4$在@fig:particular-plus-null中的解不包含$\mathbf{0}$；解$(4, 0)$与解$(0, 2)$的和是$(4, 2)$，而它不是解。

## 未知数比方程多

齐次方程组什么时候有非零解？当且仅当它有自由变量。若存在自由变量，它的特殊解中有一个分量为 1，所以不是$\mathbf{0}$。若没有自由变量，@thm:rank-nullity说明唯一的解是空组合，即$\mathbf{0}$。因此，$A\mathbf{x} = \mathbf{0}$只有平凡解，当且仅当$\operatorname{rank} A = n$，也就是未知数的个数。因为秩不大于行数，所以一个行少列多的矩阵不可能达到这个秩。

::: corollary cor:more-unknowns (未知数比方程多)
当齐次系统的未知数个数多于方程个数时，它有除$\mathbf{0}$以外的解。
:::

::: proof
设该系统为$A\mathbf{x} = \mathbf{0}$，包含$m$个方程和$n > m$个未知数。$\operatorname{rref}(A)$的每个主元都位于单独的一行，因此$\operatorname{rank} A \le m < n$。至少有一列没有主元，所以存在自由变量，它的特解中有一个分量为1。
:::

这个推论只计数，不计算：它告诉我们非零解存在，却不求出这个解。正是因此，$\mathbb{R}^2$中的三个向量或$\mathbb{R}^4$中的五个向量永远不可能线性无关。第五章用它来证明：同一空间的任意两组基所含的向量个数相同。

## 特殊解说明了列向量的什么

回到@eq:free-example的矩阵，它的列向量是$\mathbf{a}_1 = (1, 2, 1)$、$\mathbf{a}_2 = (3, 6, 3)$、$\mathbf{a}_3 = (0, 1, 2)$和$\mathbf{a}_4 = (2, 7, 8)$。它有3行4列，所以@cor:more-unknowns保证$A\mathbf{x} = \mathbf{0}$有非零解，而@sec:row-reduction找到了两个，即特殊解$\mathbf{s}_1 = (-3, 1, 0, 0)$和$\mathbf{s}_2 = (-2, 0, -3, 1)$。用列图来验证它们。$A\mathbf{s}_1 = -3\mathbf{a}_1 + \mathbf{a}_2$，并且

$$ -3 \begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix} + \begin{bmatrix} 3 \\ 6 \\ 3 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}, \qquad -2 \begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix} - 3 \begin{bmatrix} 0 \\ 1 \\ 2 \end{bmatrix} + \begin{bmatrix} 2 \\ 7 \\ 8 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}. $$

把这两个特殊解看作关于列向量的陈述，它们表示$\mathbf{a}_2 = 3\mathbf{a}_1$和$\mathbf{a}_4 = 2\mathbf{a}_1 + 3\mathbf{a}_3$。每个自由列都是它前面主元列的线性组合，特解记录的是线性组合的系数。主元列$\mathbf{a}_1$和$\mathbf{a}_3$是无法由前面各列组合而成的列。四个列向量的任意线性组合，都已经是$\mathbf{a}_1$和$\mathbf{a}_3$的线性组合。因此在这个系统的列图中，四个列向量只张成$\mathbb{R}^3$中的一个平面，这就是$\mathbf{b} = (1, 4, 6)$在@sec:general-solution中可能落在该平面之外的原因。

第五章把这一点提升为定理：$A$的主元列是其列向量所张成空间的一组基，而秩等于这个空间的维数。

方阵是最常见的情形。对于$n \times n$矩阵$A$，下面四个陈述说的是同一回事。第一，$A\mathbf{x} = \mathbf{0}$只有平凡解。第二，$\operatorname{rank} A = n$。第三，$\operatorname{rref}(A)$是主对角线上全为1、其余位置全为0的矩阵。第四，$A\mathbf{x} = \mathbf{b}$对每个$\mathbf{b}$都有唯一解。前三个陈述由已证明的结论知彼此等价，第四个陈述由@cor:consistency推出，因为$[A \mid \mathbf{b}]$只有$n$行，所以至多有$n$个主元。第三章把这样的矩阵称为可逆矩阵。

::: lean cor:more-unknowns
:::

::: pitfall pit:homogeneous-only
@cor:more-unknowns是关于齐次系统的。当未知数多于方程个数，且右端非零时，系统可能根本没有解：$x + y + z = 1$，$x + y + z = 2$。这个推论给出的是：如果这样的系统有解，那么它有无穷多个解。
:::

::: pitfall pit:more-equations
方程个数多于未知数，并不强制只有平凡解。三个方程$x + y = 0$、$2x + 2y = 0$、$3x + 3y = 0$有解$(1, -1)$。起作用的是秩。
:::

::: check chk:homogeneous
1. 求$x_1 - x_2 + 2x_3 - x_4 = 0$的特殊解。
2. $\left[\begin{smallmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{smallmatrix}\right]\mathbf{x} = \mathbf{0}$有非零解吗？先不计算直接回答，再找出一个。
3. 如果$\mathbf{x}$解$A\mathbf{x} = \mathbf{0}$，$\mathbf{y}$解$A\mathbf{y} = \mathbf{b}$，那么$\mathbf{x} + \mathbf{y}$解什么？
4. 对于哪些数$k$，$x + ky = 0$$kx + 4y = 0$有非零解？
:::
