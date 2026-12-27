---
title: 特征空间
---

取矩阵
$$ B = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix} . $$
每一行加起来都等于4，所以$B(1, 1, 1) = (4, 4, 4)$，而$(1, 1, 1)$是对应特征值4的特征向量。现在任取满足$x + y + z = 0$的$\mathbf{x} = (x, y, z)$。$B\mathbf{x}$的第1行是$2x + y + z = x + (x + y + z) = x$，同样，第2行和第3行分别给出$y$和$z$。所以，平面$x + y + z = 0$上的每个向量都满足$B\mathbf{x} = \mathbf{x}$。特征值1有一整个平面的特征向量，特征值4只有一条直线。本节为这些集合命名，并说明它们是怎样配合的。

## 定义

对于固定的特征值$\lambda$，特征向量是方程$(A - \lambda I)\mathbf{v} = \mathbf{0}$的非零解。齐次方程组的解构成零空间，这是一个子空间。零向量属于其中，尽管它不是特征向量。

::: definition def:eigenspace (特征空间)
设$\lambda$是$n \times n$矩阵$A$的一个特征值。$A$对应于$\lambda$的**特征空间**是
$$ E_\lambda(A) = N(A - \lambda I) = \{ \mathbf{v} \in \mathbb{R}^n : A\mathbf{v} = \lambda\mathbf{v} \} . $$ {#eq:eig-eigenspace}
它是$\lambda$的特征向量再加上$\mathbf{0}$。当矩阵已经明确时，我们写作$E_\lambda$。
:::

由于$E_\lambda$是零空间，它是$\mathbb{R}^n$的子空间，可以用第五章的方法求出一组基。把$A - \lambda I$化为简化行阶梯形，对每个自由变量读出一个特解。它的维数等于自由变量的个数，也就是$n - \operatorname{rank}(A - \lambda I)$；这是由@thm:rank-nullity得到的。因为$\lambda$是特征值，所以维数至少为1。

::: example ex:eig-eigenspaces-b ($B$的特征子空间)
对于上面的矩阵$B$，@prop:eig-charpoly-coefficients给出$\operatorname{tr} B = 6$，二阶主子式等于$3, 3, 3$，它们的和是9，并且$\det B = 4$。所以$p_B(\lambda) = \lambda^3 - 6\lambda^2 + 9\lambda - 4 = (\lambda - 1)^2(\lambda - 4)$，特征值为1和4。

对于$\lambda = 1$，矩阵$B - I$的三行都是$(1, 1, 1)$。它的简化行阶梯形有一个主元，而且第$(1, 1, 1)$行是零行，所以$y$和$z$是自由变量。特解是$(-1, 1, 0)$和$(-1, 0, 1)$，并且
$$ E_1 = \operatorname{span}\{(-1, 1, 0), (-1, 0, 1)\} , $$
平面$x + y + z = 0$，它的维数是2。

对于$\lambda = 4$，
$$ B - 4I = \begin{bmatrix} -2 & 1 & 1 \\ 1 & -2 & 1 \\ 1 & 1 & -2 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 0 & -1 \\ 0 & 1 & -1 \\ 0 & 0 & 0 \end{bmatrix} . $$
这里$z$是自由变量，特解是$(1, 1, 1)$，$E_4$是过原点和$(1, 1, 1)$的直线。这条直线与平面垂直，如@fig:eigenspace-plane所示。平面上的每个向量都保持不动，直线上的每个向量都被拉长为4倍。
:::

::: figure fig:eigenspace-plane {fig=a1-eigenspace-plane width=0.65}
$B$的两个特征空间。阴影平面$x + y + z = 0$是$E_1$，在这个平面内，$B$固定每个向量。过原点和$(1, 1, 1)$的直线是$E_4$，在这里$B$把每个向量拉长为4倍。箭头表示平面上的一个向量$\mathbf{u}$，它保持不变；还表示向量$\mathbf{w} = (1, 1, 1)/2$及其像$B\mathbf{w} = 4\mathbf{w}$。
:::

::: example ex:eig-eigenspaces-shear (一个较小的特征空间)
对于剪切矩阵$S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$，唯一的特征值是1，它是$p_S(\lambda) = (\lambda - 1)^2$的二重根。但$S - I = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$的秩为1，所以$E_1$的维数是$2 - 1 = 1$。它是$x$轴。二重根并不保证有整个平面的特征向量。@sec:multiplicities将研究这种差距。
:::

::: example ex:eig-not-eigenspace (一个反例)
所有属于$B$的特征向量，加上$\mathbf{0}$后，不构成子空间。它是平面$E_1$与直线$E_4$的并集。向量$(-1, 1, 0)$和$(1, 1, 1)$都在其中，但它们的和$(0, 2, 1)$不在其中，因为$B(0, 2, 1) = (3, 5, 4)$不是$(0, 2, 1)$的倍数。每个特征子空间都是子空间，它们的并集则不是。
:::

## 不同特征值的特征向量

$B$的平面$E_1$和直线$E_4$只在$\mathbf{0}$处相交。这一点普遍成立：非零向量$\mathbf{v}$不可能同时在$E_\lambda$和$E_\mu$中（当$\lambda \neq \mu$时），否则就有$\lambda\mathbf{v} = A\mathbf{v} = \mu\mathbf{v}$且$(\lambda - \mu)\mathbf{v} = \mathbf{0}$。下一个定理说得更多。不同特征值对应的特征向量指向不同的方向，彼此无关。

::: theorem thm:eigenvectors-independent (不同特征值的特征向量线性无关)
设$\mathbf{v}_1, \dots, \mathbf{v}_k$为$A$对应特征值$\lambda_1, \dots, \lambda_k$的特征向量，且这些特征值互不相同，则$\mathbf{v}_1, \dots, \mathbf{v}_k$线性无关。
:::

::: proof
我们对$k$进行归纳。对于$k = 1$，$\mathbf{v}_1$线性无关，因为$\mathbf{v}_1 \neq \mathbf{0}$。

设 $k \ge 2$，且该命题对 $k - 1$ 个特征向量成立。假设
$$ c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \dots + c_k\mathbf{v}_k = \mathbf{0} . $$ {#eq:eig-indep-1}
乘以 $A$。由于 $A\mathbf{v}_i = \lambda_i\mathbf{v}_i$，
$$ c_1\lambda_1\mathbf{v}_1 + c_2\lambda_2\mathbf{v}_2 + \dots + c_k\lambda_k\mathbf{v}_k = \mathbf{0} . $$
减去$\lambda_k$乘以@eq:eig-indep-1，末项抵消：
$$ c_1(\lambda_1 - \lambda_k)\mathbf{v}_1 + \dots + c_{k-1}(\lambda_{k-1} - \lambda_k)\mathbf{v}_{k-1} = \mathbf{0} . $$
由归纳假设，$\mathbf{v}_1, \dots, \mathbf{v}_{k-1}$线性无关，所以每个系数$c_i(\lambda_i - \lambda_k)$都是0。特征值互不相同，所以对每个$i < k$，都有$\lambda_i - \lambda_k \neq 0$和$c_i = 0$。于是@eq:eig-indep-1变成$c_k\mathbf{v}_k = \mathbf{0}$，又因为$\mathbf{v}_k \neq \mathbf{0}$，所以$c_k = 0$。所有系数都是0。
:::

::: lean thm:eigenvectors-independent
:::

这个定理讨论的是每个特征值取一个特征向量。当一个特征空间的维数是2或更高时，我们想用它的整个基。下一个命题允许这样做。

::: proposition prop:eig-union-independent (特征空间的基组合)
设$\lambda_1, \dots, \lambda_k$是$A$的互异特征值，对每个$i$，令$\mathcal{B}_i$为$E_{\lambda_i}$的一个基。则$\mathcal{B}_1, \dots, \mathcal{B}_k$中所有向量的列表线性无关。所以$\dim E_{\lambda_1} + \dots + \dim E_{\lambda_k} \le n$。
:::

::: proof
取所有向量的线性组合等于 $\mathbf{0}$。按特征子空间分组：令 $\mathbf{w}_i$为使用属于 $\mathcal{B}_i$的向量部分的组合。则 $\mathbf{w}_i$在 $E_{\lambda_i}$中，且
$$ \mathbf{w}_1 + \mathbf{w}_2 + \dots + \mathbf{w}_k = \mathbf{0} . $$
假设有些$\mathbf{w}_i$不为零。它们每一个都是$\lambda_i$的特征向量，而且它们的和是$\mathbf{0}$。这是不同特征值的特征向量之间的一个线性关系，所有系数都等于1，而@thm:eigenvectors-independent说明这不可能。所以每个$\mathbf{w}_i = \mathbf{0}$都成立。现在$\mathbf{w}_i$是基$\mathcal{B}_i$的一个线性组合，它等于$\mathbf{0}$，所以它的系数都是0。所有系数都是0。

$\mathbb{R}^n$中线性无关的向量最多有$n$个，由此得到这个不等式。
:::

对于矩阵$B$，基$\{(-1, 1, 0), (-1, 0, 1)\}$和$\{(1, 1, 1)\}$合起来是三个线性无关的向量，构成$\mathbb{R}^3$的一组基。用第五章的话说，和$E_{\lambda_1} + \dots + E_{\lambda_k}$是直和。当各维数相加等于$n$时（例如$B$），该矩阵有一组由特征向量构成的基，@sec:diagonalization说明了这组基有什么用处。

## 方法

求一个小$A$矩阵的所有特征空间：

1. 计算$p_A(\lambda)$，例如用@eq:eig-charpoly-small，再求它的根。这些根就是特征值。
2. 对于每个特征值$\lambda$，将$A - \lambda I$化为简化行阶梯形。它必须至少有一个自由变量。如果没有任何自由变量，说明根是错误的。
3. 为每个自由变量读出一个特解。它们构成$E_\lambda$的一个基。
4. 检查每个基中的一个向量：$A\mathbf{v}$必须等于$\lambda\mathbf{v}$。

::: example ex:eig-method ($3 \times 3$矩阵的方法)
设 $C = \begin{bmatrix} 3 & 0 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}$。它是下三角矩阵，因此由 @prop:eig-triangular可知其特征值为 3、2 和 2，且 $p_C(\lambda) = (\lambda - 3)(\lambda - 2)^2$。

对于$\lambda = 3$：$C - 3I = \begin{bmatrix} 0 & 0 & 0 \\ 1 & -1 & 0 \\ 0 & 0 & -1 \end{bmatrix}$。各行给出$x = y$和$z = 0$，所以$E_3$是经过$(1, 1, 0)$的直线。验证：$C(1, 1, 0) = (3, 3, 0)$。

对于$\lambda = 2$：$C - 2I = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$的秩为1。它给出$x = 0$，其中$y$和$z$是自由变量，因此$E_2$是由$(0, 1, 0)$和$(0, 0, 1)$张成的平面。验证：$C(0, 1, 0) = (0, 2, 0)$。

向量$(1, 1, 0)$、$(0, 1, 0)$和$(0, 0, 1)$是$\mathbb{R}^3$的一组基。
:::

::: pitfall pit:eig-eigenspace-basis
基$E_\lambda$不是唯一的。对于$B$的$E_1$，向量$(1, -1, 0)$和$(0, 1, -1)$构成同一平面的另一组基。两个人找到不同的特征向量，可能都是对的。比较张成空间，而不是列表。
:::

::: pitfall pit:eig-wrong-root
若$A - \lambda I$化为$I$，则$\lambda$不是特征值，$E_\lambda$不是“零空间”。$p_A$的计算有误，或求根有误。回到步骤1。
:::

::: check chk:eig-eigenspaces
1. 求$\begin{bmatrix} 5 & 0 \\ 0 & 5 \end{bmatrix}$和$\begin{bmatrix} 5 & 1 \\ 0 & 5 \end{bmatrix}$的特征子空间。
2. 一个$3 \times 3$矩阵能否有三个维度为2的特征子空间？理由是什么？
3. 向量$\mathbf{u}$和$\mathbf{v}$是$A$对应特征值2和7的特征向量。$\mathbf{u} + \mathbf{v}$是特征向量吗？
:::
