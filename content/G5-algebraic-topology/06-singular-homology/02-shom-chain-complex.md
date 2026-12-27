---
title: 链复形
---

@sec:shom-examples中的环面给出一列自由阿贝尔群，每个维度对应一个群，并且每个群到下一个低维群都有一个边界映射。两个边界映射接连复合，结果为零。本节把这些序列作为代数的对象来研究，不涉及任何空间。它们的同调是核模去像所得的商群；对于有限生成的自由群，可以由整数矩阵的 Smith 标准形读出。

## 复形及其同调

::: definition def:shom-chain-complex (链复形)
一个**阿贝尔群的链复形**$C$是一族阿贝尔群$C_n$，对每一个$n \in \mathbb{Z}$对应一个，带有同态$\partial_n \colon C_n \to C_{n-1}$，使得
$$ \partial_{n-1} \circ \partial_n = 0 \qquad \text{for each } n . $$ {#eq:shom-dd-zero}
映射$\partial_n$是度数为$n$的**边界同态**。$Z_n(C) = \ker \partial_n$中的元素是$n$-圈，$B_n(C) = \operatorname{im} \partial_{n+1}$中的元素是$n$-边缘。度数为$n$的**同调群**是商群
$$ H_n(C) = Z_n(C) / B_n(C) . $$
:::

条件@eq:shom-dd-zero说明$B_n(C) \subseteq Z_n(C)$，因此商群是有定义的。同类中的两个圈是同调的：它们相差一个边缘。我们常常省略下标，写作$\partial \partial = 0$。在我们的所有例子中，当$n < 0$时都有$C_n = 0$；在有限例子中，当$n$足够大时也是如此。我们把这样的复形写成从左到右的一串映射，
$$ \cdots \to C_2 \xrightarrow{\partial_2} C_1 \xrightarrow{\partial_1} C_0 \to 0 . $$

当$\ker \partial_n = \operatorname{im} \partial_{n+1}$时（按@def:quo-exact-sequence的意义），称复形在$C_n$处正合。所以$H_n(C) = 0$说明$C$在$C_n$处正合，而同调衡量的是复形偏离正合的程度。

例如，设$C_1 = C_0 = \mathbb{Z}$，$\partial_1$为乘以$2$的映射，其余群都取$0$。那么$Z_1 = \ker \partial_1 = 0$、$Z_0 = \mathbb{Z}$，且$B_0 = 2 \mathbb{Z}$。所以$H_1(C) = 0$，$H_0(C) = \mathbb{Z}/2$。自由复形也可以有带挠元的同调，$\mathbb{R}P^2$中的@sec:shom-simplicial就是这样的例子。

## 链映射

::: definition def:shom-chain-map (链映射)
设$C$和$D$为链复形。一个**链映射**$f \colon C \to D$是一族同态$f_n \colon C_n \to D_n$，使得
$$ \partial_n \circ f_n = f_{n-1} \circ \partial_n \qquad \text{for each } n . $$
:::

从$C_n$到$D_{n-1}$的映射方块可交换：我们可以先作用$f$，再取$D$的边界；也可以先取$C$的边界，再作用$f$。恒等映射是链映射，链映射的复合也是链映射。

::: proposition prop:shom-chain-map-homology (链映射在同调上的作用)
链映射$f \colon C \to D$把圈映成圈，把边缘映成边缘。因此它诱导出同态
$$ f_* \colon H_n(C) \to H_n(D) , \qquad f_*[z] = [f_n(z)] . $$
对链映射$f \colon C \to D$和$g \colon D \to E$，有$(g \circ f)_* = g_* \circ f_*$；$C$的恒等映射诱导出$H_n(C)$的恒等映射。
:::

::: proof
若$\partial z = 0$，则$\partial f(z) = f(\partial z) = 0$。若$z = \partial c$，则$f(z) = f(\partial c) = \partial f(c)$。因此$f_n$将$Z_n(C)$映射到$Z_n(D)$，并将$B_n(C)$映射到$B_n(D)$，且诱导了商群的同态。两个复合式的公式在代表元上成立：$(g \circ f)_*[z] = [g(f(z))] = g_* f_* [z]$。
:::

## 链同伦

两个链映射可以在同调上诱导相同的映射，但本身并不相等。其代数原因是链同伦。第6.5节从空间之间映射的同伦构造出相应的链同伦。

::: definition def:shom-chain-homotopy (链同伦)
设$f, g \colon C \to D$为链映射。从$f$到$g$的**链同伦**是一族同态$s_n \colon C_n \to D_{n+1}$，满足
$$ \partial_{n+1} \circ s_n + s_{n-1} \circ \partial_n = g_n - f_n \qquad \text{for each } n . $$ {#eq:shom-chain-homotopy}
存在链同伦时，称$f$和$g$是链同伦的。
:::

映射$s_n$升高一个次数，所以它们不是链映射。@eq:shom-chain-homotopy中的每一项都是复合映射$C_n \to D_n$。

::: proposition prop:shom-chain-homotopy (链同伦的映射在同调上相同)
如果$f, g \colon C \to D$链同伦，那么对每个$n$都有$f_* = g_* \colon H_n(C) \to H_n(D)$。
:::

::: proof
设$z$是一个$n$-圈。则$\partial z = 0$，所以由@eq:shom-chain-homotopy得$g(z) - f(z) = \partial s(z) + s(\partial z) = \partial s(z)$。这是一个边缘，因此$[g(z)] = [f(z)]$。
:::

链同伦是从$C$到$D$的链映射之间的一种等价关系。称链映射$f \colon C \to D$是链同伦等价，如果存在链映射$g \colon D \to C$满足两条性质：映射$g \circ f$与$C$的恒等映射链同伦，且$f \circ g$与$D$的恒等映射链同伦。那么由@prop:shom-chain-map-homology和@prop:shom-chain-homotopy，$g_* f_*$和$f_* g_*$都是恒等映射。所以$f_*$在每个次数上都是同构。

例如，设$C$具有$C_1 = C_0 = \mathbb{Z}$和$\partial_1 = 1$。零映射$C \to C$与$C$的恒等映射通过$s_0 = 1 \colon C_0 \to C_1$和$s_1 = 0$链同伦。事实上，在次数$0$有$\partial_1 s_0 = 1$，在次数$1$有$s_0 \partial_1 = 1$。所以对一切$n$有$H_n(C) = 0$，这也可以手工验证。

## 从矩阵求同调

设$C$为一个具有$C_n = \mathbb{Z}^{c_n}$的复合结构，对$n < 0$和$n > N$满足$c_n = 0$。则每个$\partial_n$都是乘以一个整数矩阵$D_n$，该矩阵有$c_{n-1}$行和$c_n$列。其秩$r_n$是相对于$\mathbb{Q}$的秩。由@thm:fab-smith可知，存在可逆矩阵$U$和$V$，使得$U D_n V$处于Smith标准形，其对角线上的项为$d_1 \mid d_2 \mid \cdots \mid d_{r_n}$，且均为正数，其余位置为零。这些$d_i$是$D_n$的不变因子，且$U D_n V$与$D_n$具有相同的秩$r_n$。A4证明了在每个主理想整环（@thm:snf-smith）上矩阵也具有相同形式。这就是A4的承诺：Smith标准形用于计算同调。

::: theorem thm:shom-snf-homology (利用史密斯标准形求同调) {lean="none: Mathlib has the Smith normal form, but not the homology of a chain complex of free groups by it"}
设$C$为一个链复形，具有$C_n = \mathbb{Z}^{c_n}$，且$\partial_n$的秩为$r_n$。设$d_1, \ldots, d_{r_{n+1}}$为$\partial_{n+1}$的正不变因子。则
$$ H_n(C) \cong \mathbb{Z}^{c_n - r_n - r_{n+1}} \oplus \mathbb{Z}/d_1 \oplus \cdots \oplus \mathbb{Z}/d_{r_{n+1}} . $$ {#eq:shom-snf-homology}
:::

因为$\mathbb{Z}/1 = 0$，所以$H_n(C)$的挠部分来自$\partial_{n+1}$中大于$1$的不变因子。

::: proof
设$U D_{n+1} V$为Smith标准形，其中$U$和$V$是单模矩阵。$U^{-1}$的各列构成$\mathbb{Z}^{c_n}$的基$e_1, \ldots, e_{c_n}$。$D_{n+1} V$的各列是$d_1 e_1, \ldots, d_r e_r$后接零，其中$r = r_{n+1}$。这些列张成$B_n = \operatorname{im} \partial_{n+1}$，因为$V$可逆。因此$B_n$的基为$d_1 e_1, \ldots, d_r e_r$。

向量$e_1, \ldots, e_r$都是循环。事实上，$d_i e_i$是边界，从而是循环，所以$d_i \, \partial_n(e_i) = 0$，又由$\mathbb{Z}^{c_{n-1}}$无挠得到$\partial_n(e_i) = 0$。设$A$是$e_1, \ldots, e_r$所张成的子空间与$W = Z_n \cap \langle e_{r+1}, \ldots, e_{c_n} \rangle$的交。每个循环$z$都具有$a + w$的形式，其中$a \in A$，而$w$在其余基向量的张成中，并且$w = z - a$是循环。因此$Z_n = A \oplus W$。

群$Z_n$是$D_n$的核。由@thm:fab-subgroup-free，它是自由群。它的秩等于$D_n$的核在$\mathbb{Q}$上的维数$c_n - r_n$。事实上，$Z_n$的一组基在$\mathbb{Q}$上仍线性无关。它在$\mathbb{Q}$上也张成这个核：核中的一个有理向量，乘以它各分量的公分母后，就属于$Z_n$。因此$W$是秩为$c_n - r_n - r$的自由群。现在$B_n \subseteq A$，并且
$$ H_n = \frac{A \oplus W}{B_n} \cong \frac{A}{B_n} \oplus W \cong \mathbb{Z}/d_1 \oplus \cdots \oplus \mathbb{Z}/d_r \oplus \mathbb{Z}^{c_n - r_n - r} . $$
:::

对于上面的例子$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$，有$c_1 = c_0 = 1$、$r_1 = 1$，而$\partial_1$的不变因子是$2$。该定理给出$H_0 \cong \mathbb{Z}^{1 - 0 - 1} \oplus \mathbb{Z}/2$和$H_1 \cong \mathbb{Z}^{1 - 1 - 0} = 0$，与前面一致。

证明确实给出了比群更多的东西：满足$d_i > 1$的向量$e_i$是循环，它们的类生成挠部分；而$W$的一组基给出的循环的类构成自由部分的一组基。这些可以用计算机从$U$和$V$求出。

## 算法

计算分两步：求每个边界矩阵的Smith标准形，以及计算@thm:shom-snf-homology的个数。在@thm:fab-smith的证明中，第一步就是按行、列化简。

::: algorithm alg:shom-snf (整数矩阵的Smith标准形)
1. 输入：一个整数矩阵$A$，有$m$行和$n$列；令$t = 0$
2. 如果块$A[t..m, t..n]$为零，返回元素$a_{00}, \ldots, a_{t-1, t-1}$和秩$t$
3. 借助交换两行、交换两列，把块中绝对值最小的非零元移到位置$(t, t)$
4. 对每一行$i > t$，其中$q = \lfloor a_{it} / a_{tt} \rfloor$，执行：第$i$行减去第$t$行的$q$倍；对列$j > t$做同样的操作。如果第$t$行或第$t$列中仍存在非零元，则回到第3步
5. 如果某个元$a_{ij}$（其中$i, j > t$）不能被$a_{tt}$整除，就把第$i$行加到第$t$行上，并回到第4步
6. 若$a_{tt} < 0$，将第$t$行乘以$-1$；设$t = t + 1$，转至步骤2
:::

每次经过步骤3都会使块中的最小绝对值减小，因此循环会终止。这些操作在$\mathbb{Z}$上是可逆的，因此保持不变量因子。结果为$a_{00} \mid a_{11} \mid \cdots$，因为步骤5使得$a_{tt}$整除所有后续项。

::: algorithm alg:shom-homology (从边界矩阵出发的同调)
1. 输入：秩$c_0, \ldots, c_N$与边界矩阵$D_1, \ldots, D_N$，其中$D_n$的大小为$c_{n-1} \times c_n$
2. 对每个$n$从$1$到$N$，通过@alg:shom-snf求$D_n$的不变因子，并令$r_n$为其个数；置$r_0 = r_{N+1} = 0$
3. 对每个$n$从$0$到$N$，令$b_n = c_n - r_n - r_{n+1}$
4. 设$T_n$为大于$1$的$D_{n+1}$的不变因子列表。
5. 对每个$n$返回$H_n \cong \mathbb{Z}^{b_n} \oplus \bigoplus_{d \in T_n} \mathbb{Z}/d$
:::

`examples/G5/homology/homology.go`中的函数`SNF`和`Homology`实现上述两个算法。复形中各矩阵的元素只有$0$和$\pm 1$，但@alg:shom-snf的中间结果可能变得很大。程序使用`math/big`整数，因此不会溢出。

::: example ex:shom-triangle (三角形的边界)
设$C_1 = \mathbb{Z}^3$的基为$[0, 1]$、$[0, 2]$、$[1, 2]$，$C_0 = \mathbb{Z}^3$的基为$0$、$1$、$2$。令$\partial [i, j] = j - i$。则
$$ D_1 = \begin{pmatrix} -1 & -1 & 0 \\ 1 & 0 & -1 \\ 0 & 1 & 1 \end{pmatrix} . $$
第三列是第二列减去第一列，且前两列线性无关，所以$r_1 = 2$。由@alg:shom-snf可将$D_1$化为$\operatorname{diag}(1, 1, 0)$。取$r_0 = r_2 = 0$，得到$H_0 \cong \mathbb{Z}^{3 - 0 - 2} = \mathbb{Z}$和$H_1 \cong \mathbb{Z}^{3 - 2 - 0} = \mathbb{Z}$。循环$[0, 1] - [0, 2] + [1, 2]$生成$H_1$：它沿三角形绕行一周。
:::

::: check chk:shom-chain-complex
1. 设 $C_2 = \mathbb{Z}$、$C_1 = \mathbb{Z}^2$ 和 $C_0 = \mathbb{Z}$，以及 $\partial_2(x) = (3x, 0)$ 和 $\partial_1(x, y) = 0$。求 $H_0$、$H_1$ 和 $H_2$。
2. 证明链映射$f \colon C \to D$在所有$n$上满足$f_n = 0$，诱导出零映射，并且它与$f' = 0$链同伦，由$s = 0$实现。
3. 一个复形有$c_0 = 4$、$c_1 = 6$、$c_2 = 4$、$r_1 = 3$和$r_2 = 3$，且所有不变因子都等于$1$。求它的同调。
:::
