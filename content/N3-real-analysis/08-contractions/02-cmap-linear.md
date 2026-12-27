---
title: 线性方程与诺伊曼级数
---

设$V$为巴拿赫空间，$T \in L(V)$为有界线性映射。我们来解方程
$$ x - Tx = y $$ {#eq:cmap-linear}
其中$y \in V$给定。将其写成$x = Tx + y$，就是求映射$F(x) = Tx + y$的不动点。由于$F(x) - F(x') = T(x - x')$，映射$F$是利普希茨常数为$\lVert T \rVert$的利普希茨映射。因此若$\lVert T \rVert < 1$，则对每个$y$，@thm:cmap-banach给出唯一解。

$F$ 从 $x_0 = 0$ 出发的迭代是 $x_1 = y$、$x_2 = Ty + y$，一般地
$$ x_n = y + Ty + T^2 y + \cdots + T^{n-1} y . $$
因此解是级数$\sum_k T^k y$的和。下一个命题在巴拿赫空间$L(V)$中对算子级数求和，并求出$I - T$的逆，其中$I$是$V$上的恒等映射。

::: proposition prop:cmap-neumann (诺伊曼级数)
设$V$为巴拿赫空间，设$T \in L(V)$满足$\sum_{k \ge 0} \lVert T^k \rVert < \infty$。当$\lVert T \rVert < 1$成立时，$I - T$是$V$上的双射，其逆算子有界。
$$ (I - T)^{-1} = \sum_{k = 0}^\infty T^k \quad \text{in } L(V) . $$
若$\lVert T \rVert < 1$，则$\lVert (I - T)^{-1} \rVert \le 1/(1 - \lVert T \rVert)$。
:::

::: proof
若$\lVert T \rVert < 1$，则由@thm:nsp-bounded-continuous得$\lVert T^k \rVert \le \lVert T \rVert^k$，因此范数级数可与几何级数比较而收敛。空间$L(V)$由同一定理可知是巴拿赫空间。所以由@thm:nsp-absolute-series知级数$\sum_k T^k$在$L(V)$中收敛到一个算子$S$，且满足$\lVert S \rVert \le \sum_k \lVert T^k \rVert$。对于$\lVert T \rVert < 1$，其值至多为$\sum_k \lVert T \rVert^k = 1/(1 - \lVert T \rVert)$。

设$S_n = \sum_{k=0}^{n} T^k$。求和可相消：
$$ (I - T) S_n = S_n (I - T) = I - T^{n+1} . $$
收敛级数的项趋于$0$，所以$\lVert T^{n+1} \rVert \to 0$。乘以固定算子$I - T$是$L(V)$上的有界线性映射，因此连续，且$(I - T) S_n \to (I - T) S$。取极限得$(I - T) S = S (I - T) = I$。所以$I - T$是双射，其逆为$S$。
:::

::: lean prop:cmap-neumann
:::

级数$\sum_k T^k$是$T$的**奈曼级数**。它是几何级数$1/(1 - t) = \sum t^k$，只是把数$t$换成了一个算子。它的部分和就是上面的迭代结果，所以@prop:cmap-a-posteriori为它们给出了误差界。条件$\sum \lVert T^k \rVert < \infty$比条件$\lVert T \rVert < 1$更弱。@sec:cmap-integral-equations把它用于这样一类算子：它们的幂很快变小，而算子本身并不小。

第11章在逆函数定理的证明中使用了下一个推论。

::: corollary cor:cmap-invertible-open (微小的变化不改变可逆性)
设 $V$ 是一个巴拿赫空间，且 $A \in L(V)$ 具有有界逆。如果 $B \in L(V)$ 满足 $\lVert B - A \rVert < 1/\lVert A^{-1} \rVert$，则 $B$ 也具有有界逆。
:::

::: proof
将$B = A(I - T)$写成$T = A^{-1}(A - B)$。于是$\lVert T \rVert \le \lVert A^{-1} \rVert \, \lVert A - B \rVert < 1$，所以由@prop:cmap-neumann，$I - T$有有界逆。因此$B$有有界逆$(I - T)^{-1} A^{-1}$。
:::

::: lean cor:cmap-invertible-open
:::

## 雅可比迭代法

设$A$为一个$n \times n$矩阵，其元素为$a_{ij}$，且设$b \in \mathbb{R}^n$。方程组$Ax = b$可解出对角线上的未知数。若所有$a_{ii} \ne 0$成立，则第$i$个方程为
$$ x_i = \frac{1}{a_{ii}} \Big( b_i - \sum_{j \ne i} a_{ij} x_j \Big) . $$
雅可比迭代法把所有未知量的旧值代入右边，算出新值。写成矩阵形式，记$A = D + R$，其中$D$是$A$的对角部分。于是迭代步为$x \mapsto Tx + D^{-1} b$，其中$T = -D^{-1} R$。矩阵$T$的非对角线元素为$-a_{ij}/a_{ii}$，对角线元素为$0$。

矩阵$A$按行严格对角占优，当且仅当$|a_{ii}| > \sum_{j \ne i} |a_{ij}|$对每个$i$成立。在$\mathbb{R}^n$上的最大范数下，矩阵的范数等于其最大的行和（@ex:nsp-operators）。所以
$$ \lVert T \rVert_\infty = \max_i \frac{1}{|a_{ii}|} \sum_{j \ne i} |a_{ij}| < 1 , $$
且@thm:cmap-banach给出如下结论：若$A$按行严格对角占优，则$Ax = b$有且仅有一个解，雅可比迭代法从任意初值出发均收敛于该解，且误差界中的常数为$L = \lVert T \rVert_\infty$。

::: example ex:cmap-jacobi (一个雅可比迭代法)
取方程组$4x + y = 9$、$2x + 5y = 9$，其解为$(2, 1)$。系数矩阵按行严格对角占优，$L = \max(\tfrac14, \tfrac25) = \tfrac25$。这一步是
$$ (x, y) \mapsto \big( \tfrac14 (9 - y), \ \tfrac15 (9 - 2x) \big) . $$
从$(0, 0)$出发，各次迭代为$(2.25, 1.8)$、$(1.8, 0.9)$、$(2.025, 1.08)$、$(1.98, 0.99)$、$(2.0025, 1.008)$。@fig:cmap-jacobi画出了这些点。最后一步的大小为$0.0225$，所以后验误差界为$\tfrac{0.4}{0.6} \cdot 0.0225 = 0.015$。真实误差为$0.008$。
:::

::: figure fig:cmap-jacobi {fig=n3-cmap-jacobi width=0.6}
从原点出发，系统$4x + y = 9$、$2x + 5y = 9$的雅可比迭代。两条直线分别是两个方程的解集，它们交于$(2, 1)$。迭代点在解的两侧交替跳跃，每一步到解的距离至多缩小为原来的$\tfrac25$倍。
:::

对于每行中非零元素很少的大型系统，迭代法的每一步远比高斯消元法便宜。高斯-赛德尔方法在获得新值后立即使用。该方法对严格对角占优矩阵也收敛（@exr:cmap-jacobi-practice）。

::: check chk:cmap-linear
1. 求以$(0, a)$和$(0, 0)$为行的矩阵$T$的诺伊曼级数，以及$I - T$的逆。对哪些$a$，该级数收敛？
2. 以$(3, 1, 1)$、$(1, 3, 1)$、$(1, 1, 3)$为行的矩阵是否按行严格对角占优？求其雅可比迭代的$L$。
3. 设 $\lVert T \rVert = \tfrac12$。估计$\lVert (I - T)^{-1} - (I + T) \rVert$的上界。
:::
