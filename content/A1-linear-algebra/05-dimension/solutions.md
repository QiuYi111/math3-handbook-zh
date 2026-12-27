---
title: 答案与解法
---

## 自我检测

::: answer chk:independence
1. 它们线性相关：$(1, 2, 3) - 2(2, 3, 4) + (3, 4, 5) = \mathbf{0}$。
2. 以$(1, t)$和$(t, 4)$为列的矩阵化简后得到主元$1$和$4 - t^2$。因此，这些向量线性无关当且仅当$t^2 \neq 4$，即$t \neq 2$且$t \neq -2$。
3. 不对。$x(x - 1) = x^2 - x$，所以$x - x^2 + x(x - 1) = 0$是一个线性关系。
:::

::: answer chk:exchange
1. 否：$\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$张成$\mathbb{R}^3$，所以一个线性无关向量组最多有 3 个向量。否：$\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$线性无关，所以一个张成向量组至少有 3 个向量。
2. 两个向量张成的空间里的三个向量线性相关，因为$3 > 2$。
3. 是：在$\mathbf{u}_2 = 0\mathbf{u}_1 + \mathbf{e}_2 + \mathbf{e}_3$中，$\mathbf{e}_3$的权重是 1，且$\mathbf{u}_1, \mathbf{e}_2, \mathbf{u}_2$张成$\mathbb{R}^3$。否：$\mathbf{u}_1$的权重是 0，且$\mathbf{u}_2, \mathbf{e}_2, \mathbf{e}_3$只张成由$\mathbf{e}_2$和$\mathbf{e}_3$张成的平面。
:::

::: answer chk:bases
1. 否：$(2, 4) = 2(1, 2)$，所以这两个向量线性相关。否：$\mathbb{R}^2$中的三个向量线性相关。
2. 该方程给出$x = 2y - z$，自由变量为$y$和$z$。特解$(2, 1, 0)$和$(-1, 0, 1)$构成一组基。
3. 不。设$\mathbf{e}_k$是第$k$个位置为 1、其余位置为 0 的序列。对每个$n$，序列$\mathbf{e}_1, \dots, \mathbf{e}_{n+1}$线性无关，所以由交换引理，没有$n$个序列能张成这个空间。
:::

::: answer chk:dimension
1. 六个：满足$i \le j$的矩阵$E_{ij}$构成一组基。
2. 不对。空间$\mathbb{R}^4$的维数是4，少于4个向量无法张成它。
3. $W$成立$x^3 = (x^3 + x) - x$，因此它成立基础$1, x, x^2, x^3$，以及$W = \mathcal{P}_3$。
:::

::: answer chk:coordinates
1. $(3, 3) = (2, 1) + (1, 2)$，所以坐标是 $(1, 1)$。
2. $x^2 = 1 - 2(1 + x) + (1 + x)^2$，所以坐标是 $(1, -2, 1)$。
3. $L_1 = -x(x - 2) = 2x - x^2$，所以坐标是 $(0, 2, -1)$。
:::

::: answer chk:four-subspaces
1. 行空间的维数为 3，零空间的维数为$7 - 3 = 4$，两者都在$\mathbb{R}^7$中。列空间的维数为 3，左零空间的维数为$5 - 3 = 2$，两者都在$\mathbb{R}^5$中。
2. 这里 $R = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$ 和 $r = 1$。行空间：$(1, 1)$。零空间：$(-1, 1)$。列空间：$(1, 1)$。左零空间：$(-1, 1)$。
3. 否。行空间的维数为$r$，零空间的维数为$3 - r$。两者都等于 1 当且仅当$r = 1$和$r = 2$同时成立。
:::

::: answer chk:dimension-of-sum
1. 这个和的维数在 3 到 5 之间，所以$\dim (U \cap W) = 6 - \dim (U + W)$是 1、2 或 3。
2. 否：由@eq:intersection-bound，交集的维数至少为$4 + 4 - 6 = 2$。
3. 否：和的维数会是$2 + 3 - 0 = 5$，大于$\dim \mathbb{R}^4$。
:::

## 练习题

::: solution exr:independent-test
1. 线性无关。以这些向量为列的矩阵化简后有 3 个主元；它的行列式（第7章定义）是$-2$。
2. 线性相关：$(1, 2, 3, 4) - 2(2, 3, 4, 5) + (3, 4, 5, 6) = \mathbf{0}$。
3. 独立。$a(1 + x) + b(1 - x) + cx^2 = 0$给出$a + b = 0$、$a - b = 0$和$c = 0$。
4. 依赖：第一个矩阵减去第二个矩阵等于第三个矩阵。
:::

::: solution exr:bases-of-subspaces
1. $x = y - 2z$. 基 $(1, 1, 0)$, $(-2, 0, 1)$; 维数为 2。
2. $x_1 = -x_2$ 和 $x_3 = x_4$。基 $(-1, 1, 0, 0)$、$(0, 0, 1, 1)$；维数为 2。
3. 条件是对系数的$a_0 + a_1 + a_2 + a_3 = 0$，即关于四个未知数的一个方程。基为$x - 1$、$x^2 - 1$、$x^3 - 1$；维数为 3。
4. 以这四个向量为列的矩阵，主元列是第 1 列和第 3 列。基为$(1, 2, 1)$、$(1, 0, 1)$；维数为 2。
:::

::: solution exr:dimension-count
1. 错误：$\mathbb{R}^3$中超过 3 个向量一定线性相关，由@thm:exchange可知。
2. 错误：$\mathbb{R}^4$的张成向量组至少包含 4 个向量。
3. 正确，由@cor:n-vectors-basis的第2部分可知。
4. 对，由@prop:subspace-dimension可知。
5. 错误：$(1, 0)$和$(2, 0)$都不为零向量，但线性相关。
:::

::: solution exr:coordinates-r2
1. $(1, 0)$有$(\tfrac12, \tfrac12)$，$(0, 1)$有$(\tfrac12, -\tfrac12)$，且$(5, 1)$有$(3, 2)$。
2. $(1, 0)$有$(\tfrac23, -\tfrac13)$，$(0, 1)$有$(-\tfrac13, \tfrac23)$，且$(5, 1)$有$(3, -1)$。
3. $\mathbf{x} = 3(2, 1) - (1, 2) = (5, 1)$，与第 2 部分一致。
:::

::: solution exr:four-small
$R = \begin{bmatrix} 1 & 2 & 3 \\ 0 & 0 & 0 \end{bmatrix}$和$r = 1$。行空间：$(1, 2, 3)$，维数为1。零空间：$(-2, 1, 0)$和$(-3, 0, 1)$，维数为2。列空间：$(1, 2)$，维数为1。左零空间：$(-2, 1)$，维数为1。点积$(-2, 1, 0) \cdot (1, 2, 3)$和$(-3, 0, 1) \cdot (1, 2, 3)$为0。矩阵$A$的列向量是$(1, 2)$、$(2, 4)$、$(3, 6)$，每一个与$(-2, 1)$的点积均为0。
:::

::: solution exr:extend-small
以$(1, 2, 0, 0)$、$(0, 1, 1, 0)$、$\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3, \mathbf{e}_4$为列的矩阵，其主元列是第 1、2、3、6 列。所以基为$(1, 2, 0, 0)$、$(0, 1, 1, 0)$、$\mathbf{e}_1$、$\mathbf{e}_4$。
:::

::: solution exr:matrices-conditions
1. $n(n + 1)/2$. 对于 $n = 3$: $E_{11}$, $E_{22}$, $E_{33}$, $E_{12} + E_{21}$, $E_{13} + E_{31}$, $E_{23} + E_{32}$.
2. $n(n - 1)/2$，因为对角线是0。对于$n = 3$：$E_{12} - E_{21}$，$E_{13} - E_{31}$，$E_{23} - E_{32}$。
3. $n(n + 1)/2$. 对于 $n = 3$：六个 $E_{ij}$带有 $i \le j$。
4. $n^2 - 1$，即关于$n^2$个元素的一个方程。对于$n = 3$：满足$i \neq j$的六个$E_{ij}$，以及$E_{11} - E_{22}$、$E_{22} - E_{33}$。
5. 在$A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$下，$AJ = JA$给出$c = 0$和$a = d$。所以$A = aI + bE_{12}$，维数为 2。
:::

::: solution exr:polynomials-conditions
$\mathcal{P}_4$的维数是5，每一个独立的线性条件会使维数减少1。

1. 维数为 4：$x$，$x^2$，$x^3$，$x^4$。
2. 条件是$a_1 + a_3 = 0$。维数为 4：$1$，$x^2$，$x^4$，$x^3 - x$。
3. 维数为 3：$1$，$x^2$，$x^4$。
4. 维数为 3：$x^2$，$x^3$，$x^4$。
5. 条件是$2a_0 + \tfrac23 a_2 + \tfrac25 a_4 = 0$。维数为 4：$x$，$x^3$，$3x^2 - 1$，$5x^4 - 1$。
:::

::: solution exr:coordinates-lagrange
1. $L_{-1} = \tfrac12 x(x - 1)$, $L_0 = 1 - x^2$, $L_1 = \tfrac12 x(x + 1)$.
2. 坐标是在$-1$、$0$、$1$处的函数值：$[1]_{\mathcal{L}} = (1, 1, 1)$、$[x]_{\mathcal{L}} = (-1, 0, 1)$、$[x^2]_{\mathcal{L}} = (1, 0, 1)$。
3. $M = \begin{bmatrix} 0 & 1 & 0 \\ -\tfrac12 & 0 & \tfrac12 \\ \tfrac12 & -1 & \tfrac12 \end{bmatrix}$和$V = \begin{bmatrix} 1 & -1 & 1 \\ 1 & 0 & 0 \\ 1 & 1 & 1 \end{bmatrix}$，乘积是$I$。原因：$M$把拉格朗日坐标变为单项式坐标，$V$做相反的事，所以$MV$把单项式坐标变回自身。
:::

::: solution exr:four-subspaces-3x4
1. $[\,A \mid I\,]$化简为$\left[\begin{array}{cccc|ccc} 1 & 0 & -2 & 1 & 0 & -3 & 1 \\ 0 & 1 & 1 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 1 & 1 & -1 \end{array}\right]$，秩为 2。
2. 行空间：$(1, 0, -2, 1)$，$(0, 1, 1, 0)$。零空间：$(2, -1, 1, 0)$，$(-1, 0, 0, 1)$。列空间：$(1, 0, 1)$，$(2, 1, 3)$。左零空间：$(1, 1, -1)$。维数分别是$2 = r$，$2 = n - r$，$2 = r$和$1 = m - r$。
3. $b_1 + b_2 - b_3 = 0$，即$\mathbf{b}$与$N(A^{\mathsf T})$的基$(1, 1, -1)$正交。$A$的第 3 行是第 1 行加第 2 行。
:::

::: solution exr:sum-dimension-r4
以这四个向量为列的矩阵秩为 3，零空间由$(-1, -1, 1, 0)$张成：$(1, 1, 0, 0) + (0, 1, 1, 0) = (1, 2, 1, 0)$。所以$\dim (U + W) = 3$，且$U \cap W$的基为$(1, 2, 1, 0)$。验证：$3 + 1 = 2 + 2$。
:::

::: solution exr:independent-functions
1. 独立。由$t = e^x$可知，$ae^x + be^{2x} + ce^{3x} = at + bt^2 + ct^3$对所有$t > 0$都为0。具有无穷多个根的多项式恒为0，因此$a = b = c = 0$。
2. 线性无关。如果$a + bx + c\lvert x \rvert = 0$对所有$x$成立，那么取$x = 0$得到$a = 0$，取$x = \pm 1$得到$b + c = 0$和$-b + c = 0$。
3. 线性相关。由$\sin(x + k) = \cos k \sin x + \sin k \cos x$，这三个函数都在$\sin x$和$\cos x$的张成空间里，而两个向量的张成空间中若有三个向量，则它们线性相关。
4. 线性相关：$\cos 2x = 2\cos^2 x - 1$。
:::

::: solution exr:three-lines
设$U$、$W$、$X$是$\mathbb{R}^2$中过$\mathbf{0}$点的三条不同直线。每两条只在$\mathbf{0}$处相交，并且$U + W + X = \mathbb{R}^2$。公式左边是$\dim \mathbb{R}^2 = 2$，右边是$1 + 1 + 1 - 0 - 0 - 0 + 0 = 3$。
:::

::: hint exr:dimension-of-sum-proof
第 2 部分：$[\,A \ B\,](\mathbf{x}, \mathbf{z}) = \mathbf{0}$表示$A\mathbf{x} = -B\mathbf{z}$，这个向量同时属于$U$和$W$。如果零空间中的两个向量得到相同的$A\mathbf{x}$，那么它们的差满足$A\mathbf{x} = \mathbf{0}$，所以由$A$的列线性无关得$\mathbf{x} = \mathbf{0}$，再由$B\mathbf{z} = \mathbf{0}$得$\mathbf{z} = \mathbf{0}$。第 3 部分同样用@prop:coordinates-linear。Lean 库根据 Mathlib 的`Submodule.finrank_sup_add_finrank_inf_eq`证明了该定理。
:::

::: hint exr:rank-of-sum
$(A + B)\mathbf{x} = A\mathbf{x} + B\mathbf{x}$。然后使用@prop:subspace-dimension和@thm:dimension-of-sum：$\dim (C(A) + C(B)) \le \dim C(A) + \dim C(B)$。第 3 部分可试$A = E_{11}$，$B = E_{22}$，$B = -A$。
:::

::: hint exr:sines-independent
对于整数$j, k \ge 1$，$\int_0^{\pi} \sin jx \sin kx \, dx$在$j \neq k$时为0，而在$\pi/2$时为$j = k$。将依赖项$\sum c_j \sin jx = 0$乘以$\sin kx$并积分。
:::

::: hint exr:hyperplanes
第 1 部分：一个非零行的秩为 1。反之，把超空间的一组基作为$(n - 1) \times n$矩阵的行，并在其零空间中取一个非零的$\mathbf{a}$。第 2 部分使用@eq:intersection-bound和归纳法：子空间$X$与一个超平面的交集，维数至少为$\dim X - 1$。
:::

::: hint exr:oddtown
在$\mathbb{F}_2$上，$\mathbf{v}_i \cdot \mathbf{v}_i$是俱乐部$i$的大小，$\mathbf{v}_i \cdot \mathbf{v}_j$是公共部分的大小，两者都在$\mathbb{F}_2$中计算。因此，对$i \neq j$，有$\mathbf{v}_i \cdot \mathbf{v}_i = 1$和$\mathbf{v}_i \cdot \mathbf{v}_j = 0$。将线性相关关系与$\mathbf{v}_j$取点积。每个元素恰属于$n$个集合的集合系达到这个界。对于大小为偶数的集合，将元素两两配对，并取所有配对的并集。
:::

::: hint exr:equal-sum-squares
这些条件是10个未知量的8个方程，秩为7，因此$\dim \mathcal{M} = 3$。一组基为：全1矩阵、$\begin{bmatrix} 1 & -1 & 0 \\ -1 & 0 & 1 \\ 0 & 1 & -1 \end{bmatrix}$和$\begin{bmatrix} 0 & 1 & -1 \\ -1 & 0 & 1 \\ 1 & -1 & 0 \end{bmatrix}$。对于第4部分，加上中间行、中间列和两条对角线。行和与列和相等的方阵构成一个5维空间。
:::
