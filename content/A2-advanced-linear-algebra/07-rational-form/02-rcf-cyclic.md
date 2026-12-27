---
title: 循环子空间与友矩阵
---

最简单的模是由一个向量生成的模。第 4 章找到了包含向量$v$的最小不变子空间（@prop:inv-smallest-invariant），第 5 章找到了多项式$m_{T,v}$，它说明 Krylov 序列$v, Tv, T^2 v, \dots$何时停止。

::: definition def:rcf-cyclic-subspace (循环子空间)
$v$在$T$下的**循环子空间**是
$$ Z(v) = \{ p(T)v : p \in F[x] \} = \operatorname{span}(v, Tv, T^2 v, \dots). $$
如果存在某个$v$使得$Z(v) = V$，则算子$T$是循环的；这样的$v$叫做$T$的一个[循环向量]{.idx}。
:::

::: lean def:rcf-cyclic-subspace
:::

由@prop:rcf-dictionary的第 5 部分，$Z(v)$是$V_T$中由$v$生成的子模。在@ex:rcf-module-diagonal中，$v = (1, 1)$是$\operatorname{diag}(2, 3)$的一个循环向量。$F^2$上的恒等算子$I$不是循环的：对每个$v$，$Z(v)$都是$v$所在的那条直线。

::: definition def:rcf-companion (友矩阵)
设$p = x^d + a_{d-1} x^{d-1} + \dots + a_1 x + a_0$是首一的，次数为$d \geq 1$。$p$的**友矩阵**是$d \times d$矩阵
$$ C(p) = \begin{bmatrix} 0 & 0 & \cdots & 0 & -a_0 \\ 1 & 0 & \cdots & 0 & -a_1 \\ 0 & 1 & \cdots & 0 & -a_2 \\ \vdots & & \ddots & & \vdots \\ 0 & 0 & \cdots & 1 & -a_{d-1} \end{bmatrix}. $$
:::

::: lean def:rcf-companion
:::

它在对角线正下方都是 1，最后一列是$p$的系数的相反数，其余位置都是 0。当$d = 1$时，$C(x - a) = [a]$。@fig:rcf-companion-shape画出了它的形状。有些书把系数放在最后一行，或者用转置。本章的结论对这些约定都成立。

::: figure fig:rcf-companion-shape {fig=a2-rcf-companion-shape width=0.75}
$p = x^4 + a_3 x^3 + a_2 x^2 + a_1 x + a_0$的友矩阵。对角线下方的 1 使$e_1 \to e_2 \to e_3 \to e_4$。最后一列把$e_4$送到$-a_0 e_1 - a_1 e_2 - a_2 e_3 - a_3 e_4$。
:::

::: theorem thm:rcf-cyclic-companion (循环子空间与友矩阵) {lean="none: Mathlib has no companion matrix of a polynomial"}
设$v \neq 0$，并设$d = \deg m_{T,v}$。

1. 向量$v, Tv, \dots, T^{d-1} v$是$Z(v)$的一组基，所以$\dim Z(v) = d$。
2. 在这组基下，$T$限制在$Z(v)$上的矩阵是$C(m_{T,v})$。
3. 对每个次数为$d \geq 1$的首一多项式$p$，$C(p)$的特征多项式和最小多项式都是$p$。
:::

::: proof
1. 这是由@prop:inv-smallest-invariant得出的：第一个使$T^d v$落在前面各向量张成空间中的下标是$d$，并且由定义，$m_{T,v}$的次数是$d$。
2. 写出$m_{T,v} = x^d + a_{d-1} x^{d-1} + \dots + a_0$和$b_i = T^{i-1} v$。那么当$i < d$时，有$T b_i = b_{i+1}$，这就给出了对角线以下的那些 1。对于最后一个向量，$m_{T,v}(T) v = 0$给出
$$ T b_d = T^d v = -a_0 b_1 - a_1 b_2 - \dots - a_{d-1} b_d , $$
这就是$C(m_{T,v})$的最后一列。
3. 设$C = C(p)$。在$xI - C$中，对$i = 2, \dots, d$，把第$i$行的$x^{i-1}$倍加到第$1$行。在第$j < d$列，第$j$行给出$x^{j-1} \cdot x$，第$j + 1$行给出$x^j \cdot (-1)$，所以新元素是$0$。在第$d$列，新元素是$a_0 + a_1 x + \dots + a_{d-1} x^{d-1} + x^d = p(x)$。沿新的第一行展开行列式。$(1, d)$处的元素的余子式，对角线上都是$-1$，对角线下方全为零，所以
$$ \det(xI - C) = (-1)^{1+d} \, p(x) \, (-1)^{d-1} = p(x). $$
这些行变换不改变行列式（A1，@thm:det-elimination），所以 $\chi_C = p$。再看 $i < d$ 的情形，此时 $C e_i = e_{i+1}$，因此 $e_1, Ce_1, \dots, C^{d-1} e_1$ 线性无关。于是 $m_{C, e_1}$ 的次数为 $d$，而且它整除 $m_C$，后者又整除 $\chi_C = p$（@thm:minp-cayley-hamilton）。三者都是 $d$ 次首一多项式，所以 $m_C = p$。
:::

所以$T$是循环的，当且仅当$V$有一组基，使得$T$在这组基下的矩阵是友矩阵。此时由第 3 部分，$m_T = \chi_T$。反过来也成立：如果$m_T = \chi_T$，则$T$是循环的（见 7.5 节中的@cor:rcf-cyclic-test）。

::: example ex:rcf-cyclic-three (R^3 中的一个循环向量)
设$A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$，这是第 5 章中@fig:minp-krylov的矩阵。在那里，用$v = (1, 1, 0)$得到$m_{A,v} = (x - 2)^2$，所以$Z(v)$是一个平面。现在取$v = (1, 1, 1)$：
$$ v = (1, 1, 1), \quad Av = (3, 2, 3), \quad A^2 v = (8, 4, 9), \quad A^3 v = (20, 8, 27). $$
前三个向量线性无关：它们的行列式是$-1$。所以$Z(v) = \mathbb{R}^3$，并且$v$是循环向量。第四个向量是$A^3 v = 7A^2 v - 16 Av + 12 v$。因此$m_{A,v} = x^3 - 7x^2 + 16x - 12 = (x - 2)^2 (x - 3)$。以$v, Av, A^2 v$为基，作矩阵$S$的列，
$$ S^{-1} A S = C\big((x - 2)^2 (x - 3)\big) = \begin{bmatrix} 0 & 0 & 12 \\ 1 & 0 & -16 \\ 0 & 1 & 7 \end{bmatrix}. $$
@fig:rcf-cyclic-krylov画出了这两条序列。
:::

::: figure fig:rcf-cyclic-krylov {fig=a2-rcf-cyclic-krylov width=1.0}
两个用于$A$的@ex:rcf-cyclic-three的克罗诺夫序列。（a）$(1, 1, 0)$的序列停留在平面$z = 0$内，因此$Z(v)$就是该平面。（b）$(1, 1, 1)$的序列在三步之后离开每一个通过$0$的平面，因此$Z(v) = \mathbb{R}^3$。
:::

伴随矩阵易于存储：$d$个数代替$d^2$个数。它不适合作为数值计算的矩阵。其特征值是$p$的根，且在系数发生微小变化时，这些根可能大幅移动。在精确算术中，对于$\mathbb{Q}$或有限域，它不会出现此类问题。

::: check chk:rcf-cyclic
1. 写出$C(x^3 - 2x + 5)$，并通过证明中的行变换验证$\chi = x^3 - 2x + 5$。
2. $e_1$是$A = \operatorname{diag}(1, 1, 2)$的循环向量吗？是否存在某个向量是$A$的循环向量？
:::
