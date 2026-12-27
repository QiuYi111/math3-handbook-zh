---
title: 解集
---

空间中两个不平行的平面相交于一条直线。取平面$x + y + z = 3$和$x - y + 3z = 1$，对它们的增广矩阵作行化简。步骤$R_2 \to R_2 - R_1$得到行$(0, -2, 2, -2)$，步骤$R_2 \to -\frac{1}{2}R_2$把它变成$(0, 1, -1, 1)$，而$R_1 \to R_1 - R_2$消去第2列：

$$ \left[\begin{array}{rrr|r} 1 & 1 & 1 & 3 \\ 1 & -1 & 3 & 1 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 1 & 1 & 3 \\ 0 & -2 & 2 & -2 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 0 & 2 & 2 \\ 0 & 1 & -1 & 1 \end{array}\right]. $$

主元变量是$x$和$y$，$z$是自由变量。各行表示$x = 2 - 2z$和$y = 1 + z$，所以解是这些点：

$$ \begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} 2 - 2z \\ 1 + z \\ z \end{bmatrix} = \begin{bmatrix} 2 \\ 1 \\ 0 \end{bmatrix} + z \begin{bmatrix} -2 \\ 1 \\ 1 \end{bmatrix}, \qquad z \in \mathbb{R}. $$ {#eq:line-of-solutions}

这是直线的参数形式，自由变量就是参数。@fig:free-variable-line画出了这两个平面，并标出了直线上的几个点。点$(2, 1, 0)$来自$z = 0$，向量$(-2, 1, 1)$沿直线方向。这个向量是齐次方程组$x + y + z = 0$、$x - y + 3z = 0$的特解。本节说明，每个解集都具有@eq:line-of-solutions的形式：一个特解，加上齐次方程组的所有解。

::: figure fig:free-variable-line {fig=a1-free-variable-line width=0.5}
平面$x + y + z = 3$和$x - y + 3z = 1$的交线由点$(2 - 2z, 1 + z, z)$组成。自由变量$z$的每个值都给出直线上的一个点。
:::

## 何时有解

线性方程组如果至少有一个解，就叫做**相容的**；如果没有解，就叫做不相容的。通过行化简可以判断。把@eq:free-example的最后一个右端常数从5改成6，再重复@ex:gauss-jordan中的步骤：

$$ \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 2 & 6 & 1 & 7 & 4 \\ 1 & 3 & 2 & 8 & 6 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 2 & 6 & 5 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 0 & 0 & 1 \end{array}\right]. $$

最后一行是方程$0x_1 + 0x_2 + 0x_3 + 0x_4 = 1$，即$0 = 1$。无论未知数取什么值，这个方程都不成立，所以最后的方程组无解，由@thm:row-operations-preserve可知，原来的方程组也无解。在几何图像中，第三个平面不经过前两个平面相交的那条直线。高斯-约旦消元法会继续用这一行消去它上方各行的最后一列元素，但结论已经确定了：增广矩阵的最后一列有主元。

形如$(0, \dots, 0 \mid c)$且满足$c \neq 0$的行，是方程组无解的唯一原因。形如$(0, \dots, 0 \mid 0)$的零行不会影响解；它表示方程$0 = 0$。

::: corollary cor:consistency (一致性)
方程组$A\mathbf{x} = \mathbf{b}$有解，当且仅当$\operatorname{rank} [A \mid \mathbf{b}] = \operatorname{rank} A$。
:::

::: proof
设$A$是$m \times n$矩阵，并设$[R \mid \mathbf{c}] = \operatorname{rref}([A \mid \mathbf{b}])$。删去简化阶梯形矩阵的最后一列，剩下的矩阵仍是简化阶梯形；把$[A \mid \mathbf{b}]$化为$[R \mid \mathbf{c}]$的行变换，也把$A$化为$R$。由@thm:rref-unique可知，$R = \operatorname{rref}(A)$。所以$[A \mid \mathbf{b}]$的主元就是$A$的主元；如果最后一列是主元列，就再多一个主元。

如果最后一列是主元列，那么它的主元是第$(0, \dots, 0 \mid 1)$行的首个非零元素，方程组$R\mathbf{x} = \mathbf{c}$含有方程$0 = 1$，并且无解，且$\operatorname{rank} [A \mid \mathbf{b}] = \operatorname{rank} A + 1$。如果不是主元列，那么两个秩相等。此时$R$在$1$到$r$行、第$p_1, \dots, p_r$列有主元。又因为$c_{r+1}, \dots, c_m$都为零；否则，它们中非零的那个会成为最后一列的主元。把每个自由变量都设为 0，并对$i = 1, \dots, r$设$x_{p_i} = c_i$。于是$R\mathbf{x}$的第$i \le r$行是$x_{p_i} = c_i$，其余各行是$0 = 0$，所以$\mathbf{x}$满足$R\mathbf{x} = \mathbf{c}$。无论哪种情况，@thm:row-operations-preserve都能把答案带回到$A\mathbf{x} = \mathbf{b}$。
:::

列图从另一个角度说明同一件事。$A\mathbf{x}$是$A$的列向量的组合，所以方程组有解，当且仅当$\mathbf{b}$是这些列向量的组合。取$A = \left[\begin{smallmatrix} 1 & 2 \\ 2 & 4 \end{smallmatrix}\right]$。它的列$\mathbf{a}_1 = (1, 2)$和$\mathbf{a}_2 = (2, 4)$在同一条过原点的直线上，二者的任意组合也都在这条直线上，如@fig:consistency-column所示。右端$\mathbf{b} = (3, 6)$在这条直线上，$[A \mid \mathbf{b}]$化简为$\left[\begin{smallmatrix} 1 & 2 & 3 \\ 0 & 0 & 0 \end{smallmatrix}\right]$：秩为 1，等于$A$的秩。右端$\mathbf{b}' = (4, 3)$不在直线上，$R_2 \to R_2 - 2R_1$将$[A \mid \mathbf{b}']$化为$\left[\begin{smallmatrix} 1 & 2 & 4 \\ 0 & 0 & -5 \end{smallmatrix}\right]$：秩为 2。

::: figure fig:consistency-column {fig=a1-consistency-column width=0.5}
同一个矩阵下，相容方程组和不相容方程组的列图。列$\mathbf{a}_1 = (1, 2)$和$\mathbf{a}_2 = (2, 4)$在同一条直线上，它们的任意组合也在这条直线上。$A\mathbf{x} = \mathbf{b}$对位于直线上的$\mathbf{b} = (3, 6)$有解，对不在直线上的$\mathbf{b}' = (4, 3)$无解。
:::

## 一个特解加上齐次解

方程组一旦已知有解，它的任意一个解都叫**特解**，通常记作$\mathbf{x}_p$。@cor:consistency的证明是构造出这样一个解：把自由变量设为 0，再从最后一列读出主元变量的值。对@eq:line-of-solutions，这样得到$\mathbf{x}_p = (2, 1, 0)$。但这个解并不比其他解特殊：$(0, 2, 1)$也是同一方程组的特解，代入两个方程即可验证。

::: theorem thm:solution-structure (解集的结构)
设$\mathbf{x}_p$是$A\mathbf{x} = \mathbf{b}$的一个解。则$A\mathbf{x} = \mathbf{b}$的解恰好是向量$\mathbf{x}_p + \mathbf{x}_h$，其中$\mathbf{x}_h$是$A\mathbf{x} = \mathbf{0}$的解。
:::

::: proof
若$A\mathbf{x}_h = \mathbf{0}$，则由@prop:mulvec-linear得$A(\mathbf{x}_p + \mathbf{x}_h) = A\mathbf{x}_p + A\mathbf{x}_h = \mathbf{b} + \mathbf{0} = \mathbf{b}$，所以$\mathbf{x}_p + \mathbf{x}_h$是解。反过来，若$A\mathbf{x} = \mathbf{b}$，令$\mathbf{x}_h = \mathbf{x} - \mathbf{x}_p$。则$A\mathbf{x}_h = A\mathbf{x} - A\mathbf{x}_p = \mathbf{b} - \mathbf{b} = \mathbf{0}$，且$\mathbf{x} = \mathbf{x}_p + \mathbf{x}_h$。
:::

结合@thm:rank-nullity，这就给出相容方程组的**通解**：一个特解加上特殊解的任意组合，

$$ \mathbf{x} = \mathbf{x}_p + c_1\mathbf{s}_1 + \dots + c_k\mathbf{s}_k, \qquad c_1, \dots, c_k \in \mathbb{R}, $$ {#eq:general-solution}

其中$k = n - \operatorname{rank} A$。对@eq:free-example，令自由变量为 0 得到的特解是$\mathbf{x}_p = (1, 0, 2, 0)$，特殊解在@sec:row-reduction中已经求出：

$$ \mathbf{x} = \begin{bmatrix} 1 \\ 0 \\ 2 \\ 0 \end{bmatrix} + x_2 \begin{bmatrix} -3 \\ 1 \\ 0 \\ 0 \end{bmatrix} + x_4 \begin{bmatrix} -2 \\ 0 \\ -3 \\ 1 \end{bmatrix}. $$

逐项读回去，就能得到$x_1 = 1 - 3x_2 - 2x_4$和$x_3 = 2 - 3x_4$。通解与化简后的形式含有同样的信息，只是通解把排列得更有形状：通解的解集，是齐次方程组的解集平移$\mathbf{x}_p$得到的。

@fig:particular-plus-null展示了最简单的情况：一个方程，两个未知数。$x + 2y = 0$的解构成一条过原点的直线，就是$\mathbf{s} = (-2, 1)$的所有组合。$x + 2y = 4$的解构成一条与之平行的直线，经过$\mathbf{x}_p = (4, 0)$。这条直线上的每个点都是$\mathbf{x}_p + c\mathbf{s}$的形式；点$(0, 2)$是$\mathbf{x}_p + 2\mathbf{s}$。

::: figure fig:particular-plus-null {fig=a1-particular-plus-null width=0.5}
$x + 2y = 4$的解，就是把$x + 2y = 0$的解平移特解$\mathbf{x}_p = (4, 0)$得到的。每个解都形如$\mathbf{x}_p + c\mathbf{s}$，其中$\mathbf{s} = (-2, 1)$；点$(0, 2)$对应$c = 2$。
:::

## 三种情况

@fig:lines-three-cases中的直线和@fig:planes-meet中的平面表明：方程组的解可能是无解、一个解或无穷多个解，而不会是两个或五个。现在我们可以证明这一点。

::: corollary cor:three-cases (无解、一个解还是无穷多个)
在实数范围内，线性方程组的解只有三种情况：无解、恰有一个解或有无穷多个解。
:::

::: proof
设方程组为$A\mathbf{x} = \mathbf{b}$，有$n$个未知数，并假设它有解$\mathbf{x}_p$。若$A$的秩为$n$，则没有自由变量，也没有特殊解，因此由@thm:rank-nullity，$A\mathbf{x} = \mathbf{0}$唯一的解是$\mathbf{0}$；再由@thm:solution-structure，$A\mathbf{x} = \mathbf{b}$唯一的解是$\mathbf{x}_p$。若秩小于$n$，则存在一个特殊解$\mathbf{s}$，而$\mathbf{x}_p + c\mathbf{s}$对每个实数$c$都是解。两个不同的数$c$会给出不同的向量，因为$\mathbf{s}$中有一个分量为 1，所以当$c \ne c'$时，$c\mathbf{s} \ne c'\mathbf{s}$。实数有无穷多个，因此有无穷多个解。
:::

这个证明也说明了属于哪种情况。对于有$n$个未知数的方程组：当$\operatorname{rank}[A \mid \mathbf{b}] > \operatorname{rank} A$时无解；当两个秩都等于$n$时恰有一个解；当两个秩相等且小于$n$时有无穷多个解。因此，如果一个方阵方程组的矩阵秩为$n$，那么它对每个右端项$\mathbf{b}$都恰有一个解，这正是@sec:elimination中的情形。

“在实数范围内”这句话很重要。本章的方法对任何可以做加法、减法、乘法和除法的数都适用，只要求除数不为 0；代数中把这样的数集称为域。在只含 0 和 1 两个元素、满足$1 + 1 = 0$的域中，一个自由变量只有两个取值，而不是无穷多个；有$k$个自由变量的方程组恰有$2^k$个解。@exr:lights-out就用这种方法解了一个谜题。

::: lean thm:solution-structure
:::

::: pitfall pit:zero-row
化简后末尾出现零行，并不能说明方程组无解还是有无穷多个解。形如$(0, \dots, 0 \mid 0)$的行表示$0 = 0$；真正的警示是$(0, \dots, 0 \mid c)$且$c \ne 0$。数一数自由变量的个数，就能判断是只有一个解还是有无穷多个解。
:::

::: check chk:solution-sets
1. 方程组行化简后得到$\left[\begin{smallmatrix} 1 & 0 & 4 & 2 \\ 0 & 1 & -1 & 3 \\ 0 & 0 & 0 & 0 \end{smallmatrix}\right]$。写出通解。
2. 当$h$取什么值时，方程组$x + 2y = 3$、$2x + 4y = h$相容？
3. $(4, 0, -1)$是方程组@eq:line-of-solutions的一个特解吗？如果是，$z$取什么值能得到它？
4. 一个含 4 个方程、6 个未知数的方程组相容，且其矩阵的秩为 4。它有多少个解？它的齐次方程组有多少个特殊解？
:::
