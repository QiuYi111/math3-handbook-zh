---
title: 练习
---

::: exercise exr:eig-find-two {level=1}
求特征值，并为每个特征值求一个特征向量。

1. $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$
2. $\begin{bmatrix} 5 & -2 \\ 6 & -2 \end{bmatrix}$
3. $\begin{bmatrix} 0 & 1 \\ -2 & 3 \end{bmatrix}$

用$A\mathbf{v} = \lambda\mathbf{v}$检验每个答案，并用迹和行列式检验特征值的和与积。
:::

::: exercise exr:eig-test-vectors {level=1}
设 $A = \begin{bmatrix} 1 & 2 & 0 \\ 2 & 1 & 0 \\ 0 & 0 & 3 \end{bmatrix}$。下列向量 $(1, 1, 0)$、$(1, -1, 0)$、$(0, 0, 1)$ 和 $(1, 0, 0)$ 中哪些是 $A$ 的特征向量，对应的特征值是什么？求特征子空间 $E_3$ 的一组基及其维数。
:::

::: exercise exr:eig-charpoly-three {level=1}
求每个矩阵的特征多项式和特征值。第二个矩阵用@eq:eig-charpoly-small。

1. $\begin{bmatrix} 1 & 2 & 3 \\ 0 & 4 & 5 \\ 0 & 0 & 6 \end{bmatrix}$
2. $\begin{bmatrix} 0 & 0 & 6 \\ 1 & 0 & -11 \\ 0 & 1 & 6 \end{bmatrix}$
:::

::: exercise exr:eig-from-trace-det {level=1}
1. 一个$2 \times 2$矩阵的迹为5，行列式为6。求它的特征值。
2. 找出一个特征值为3和$-1$、但形状不是三角形的$2 \times 2$矩阵。
3. 一个矩阵$3 \times 3$的特征值为 2、2 和 $-1$。求 $\operatorname{tr} A$ 和 $\det A$。$A$可逆吗？
:::

::: exercise exr:eig-diagonalize-two {level=1}
将$A = \begin{bmatrix} 1 & 4 \\ 1 & 1 \end{bmatrix}$对角化。利用分解求$A^k$的公式，并用两个乘积算出$A^3$来检验。
:::

::: exercise exr:eig-complex-two {level=1}
求复特征值$A = \begin{bmatrix} 1 & -2 \\ 1 & 3 \end{bmatrix}$及其模。求属于特征值$2 - i$的特征向量，并将$A = PCP^{-1}$写成@prop:eig-real-form的形式。验证$AP = PC$。
:::

::: exercise exr:eig-polynomial {level=2}
设 $A\mathbf{v} = \lambda\mathbf{v}$，设 $q(t) = c_0 + c_1 t + \dots + c_m t^m$为一个多项式。写出 $q(A) = c_0 I + c_1 A + \dots + c_m A^m$。

1. 证明 $q(A)\mathbf{v} = q(\lambda)\mathbf{v}$。
2. 求 $A^3 - 2A + I$ 对于 $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ 的特征值。
3. 证明：若$A^2 = A$，则$A$的每个特征值为0或1。
:::

::: exercise exr:eig-transpose {level=2}
1. 证明$A$与$A^{\mathsf T}$具有相同的特征多项式。
2. 求 $A^{\mathsf T}$ 对应 $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ 的特征向量，并与 $A$ 的特征向量进行比较。
3. 证明 5 对应的 $A^{\mathsf T}$ 的每一个特征向量，都与 2 对应的 $A$ 的每一个特征向量垂直。
:::

::: exercise exr:eig-nilpotent {level=2}
一个方阵$N$若满足$N^k = 0$对于某个$k \ge 1$，则称为幂零矩阵。

1. 证明零是幂零矩阵的唯一特征值。
2. 证明：非零的幂零矩阵不可对角化。
3. 求$N = \begin{bmatrix} 0 & 1 & 2 \\ 0 & 0 & 3 \\ 0 & 0 & 0 \end{bmatrix}$的$p_N$，并验证$N^3 = 0$。
:::

::: exercise exr:eig-projection {level=2}
设$P$是一个满足$P^2 = P$的$n \times n$矩阵。

1. 证明：每个向量$\mathbf{x}$都是$P\mathbf{x}$与$\mathbf{x} - P\mathbf{x}$的和；当$P\mathbf{x}$不为零时，它属于$E_1$；当$\mathbf{x} - P\mathbf{x}$不为零时，它属于$E_0$。
2. 推出$P$是可对角化的，且$\operatorname{tr} P = \operatorname{rank} P$。
3. 对@ex:eig-gallery中的投影$\frac{1}{5}\begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}$验证第2部分。
:::

::: exercise exr:eig-double-root {level=2}
设方程 $\lambda^2 - p\lambda - q = 0$ 有重根 $r \neq 0$，因此得 $p = 2r$ 和 $q = -r^2$。

1. 证明$a_k = r^k$和$a_k = k\,r^k$都满足$a_{k+2} = p\,a_{k+1} + q\,a_k$。
2. 证明每一个解都具有形式 $a_k = (c_1 + c_2 k)\,r^k$。
3. 用$a_0 = 0$和$a_1 = 1$解$a_{k+2} = 4a_{k+1} - 4a_k$，并与@ex:eig-repeated-root比较。
:::

::: exercise exr:eig-two-state {level=2}
设$0 < a, b < 1$，并设$M = \begin{bmatrix} 1 - a & b \\ a & 1 - b \end{bmatrix}$。矩阵$M$各列的元素之和都是1。

1. 证明$M$的特征值为 1 和 $1 - a - b$，并为每个特征值找出一个特征向量。
2. 证明$|1 - a - b| < 1$，并求当$k \to \infty$时，对$\mathbf{x} = (1, 0)$求$M^k\mathbf{x}$的极限。
3. 对$a = 0.1$和$b = 0.3$计算极限。第9章把这样的矩阵称为马尔可夫矩阵。
:::

::: exercise exr:eig-defective-family {level=3}
对于哪些数$a$、$b$、$c$，矩阵$A = \begin{bmatrix} 1 & a & b \\ 0 & 1 & c \\ 0 & 0 & 2 \end{bmatrix}$是可对角化的？在每种情况下，给出每个特征值的代数重数和几何重数。
:::

::: exercise exr:eig-commuting {level=3 lean=true}
设$A$和$B$是满足$AB = BA$的$n \times n$矩阵，并设$A$有$n$个不同的实特征值。

1. 证明$B$将$A$的每一个特征子空间映射到自身。
2. 证明$A$的每一个特征向量也是$B$的特征向量。
3. 由此得：一个矩阵$P$能同时对角化$A$和$B$。
:::

::: exercise exr:eig-shifted-power {level=3 compute=true}
设$G = \begin{bmatrix} 0.95 & 0.05 \\ 0.05 & 0.95 \end{bmatrix}$，其特征值为1和0.9。

1. 编写一个幂法程序，或使用@sec:power-method中的程序。从$\mathbf{x}_0 = (1, 0)$开始计数步骤，直到$\mathbf{x}_k$的第二项与1的差值小于$10^{-8}$。
2. 在$G - 0.85I$上运行该方法。说明为何步骤更少，并根据特征值的比值预测该数值。
3. $G - 0.95I$的情况是什么？用特征值来解释。
:::

::: exercise exr:eig-cayley-hamilton {level=3 lean=true}
1. 证明每个$2 \times 2$矩阵都满足$A^2 - (\operatorname{tr} A)A + (\det A)I = 0$。
2. 利用第1部分，当$\det A \neq 0$成立时，将$A^{-1}$表示为$A$与$I$的组合，并对$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$进行验证。
3. 设$A$是可对角化的$n \times n$矩阵。证明$p_A(A) = 0$，符号沿用@exr:eig-polynomial。
:::

::: exercise exr:eig-gershgorin {level=4 source=gershgorin1931}
1931年，塞米恩·格尔施戈林提出一个矩阵特征值必须位于的区域。对于一个$n \times n$矩阵$A$，设$R_i = \sum_{j \neq i} |a_{ij}|$为第$i$行对角线外所有元素绝对值之和。设$D_i$为在$\mathbb{C}$中的圆盘，其圆心为$a_{ii}$，半径为$R_i$。

1. 设$A\mathbf{v} = \lambda\mathbf{v}$，其中$\mathbf{v} \neq \mathbf{0}$，并设$v_i$是$\mathbf{v}$中绝对值最大的分量。利用$A\mathbf{v} = \lambda\mathbf{v}$的第$i$行证明$|\lambda - a_{ii}| \le R_i$。因此，每个特征值都位于圆盘$D_1, \dots, D_n$中的某一个内。
2. 画出$\begin{bmatrix} 10 & 1 & 0 \\ 1 & 5 & 1 \\ 0 & 1 & 1 \end{bmatrix}$所示的圆盘。它们如何说明特征值？与幂法及反迭代的计算结果比较。
3. 若对每个$i$都有$|a_{ii}| > R_i$，则称该矩阵为严格对角占优矩阵。证明这样的矩阵可逆。
:::

::: exercise exr:eig-ab-ba {level=4 source=hornjohnson2013}
设$A$为一个$m \times n$矩阵，$B$为一个$n \times m$矩阵，且$m \le n$。

1. 验证分块矩阵的恒等式
$$ \begin{bmatrix} AB & 0 \\ B & 0 \end{bmatrix}\begin{bmatrix} I_m & A \\ 0 & I_n \end{bmatrix} = \begin{bmatrix} I_m & A \\ 0 & I_n \end{bmatrix}\begin{bmatrix} 0 & 0 \\ B & BA \end{bmatrix} . $$
2. 由@prop:similar-charpoly和@exr:block-triangular可得$p_{BA}(t) = t^{n-m}\,p_{AB}(t)$。因此$AB$和$BA$具有相同的非零特征值，且代数重数相同。
3. 设$\mathbf{u}$和$\mathbf{w}$是$\mathbb{R}^n$中的向量。求$n \times n$矩阵$\mathbf{u}\mathbf{w}^{\mathsf T}$的特征值，并证明$\det(I + \mathbf{u}\mathbf{w}^{\mathsf T}) = 1 + \mathbf{w} \cdot \mathbf{u}$。

该恒等式见[@hornjohnson2013，第1.3节]，在那里用于求乘积的特征值。
:::

## 说一说

- 给朋友讲讲什么是特征向量。配一张图，不用公式。可以用朝一个方向拉长的橡皮筋，或在屏幕上拉伸的照片，找出那些方向不变的直线。
- 和同伴讨论：“典型”的$2 \times 2$矩阵可对角化吗？利用@fig:trace-det-plane和@ex:eig-family，并说明“典型”应该指什么。
- 矩阵$I$和$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$具有相同的特征值、相同的迹和相同的行列式。讨论你可以计算哪些数值或性质来区分它们。
- 小项目：考虑一个由幼年和成年动物组成的种群。每只成年动物每年平均产生$f$只幼崽；$s$比例的幼崽存活并长成成年动物；$a$比例的成年动物能活过这一年。把模型写成$\mathbf{u}_{k+1} = A\mathbf{u}_k$，以最大特征值作为增长率，并求出使种群增长的$f$值。
