---
title: 算子的模
---

设$V$是域$F$上的$n$维向量空间，$T$是$V$上的算子。第八章把$V$看成$F[x]$上的模（@ex:modh-examples）。我们先回顾这个定义，再列出第八、九章关于这个模的结论。

::: definition def:canf-module-of-operator (算子的模)
算子$T$的模是$F[x]$-模$V_T$，其元素是$V$中的向量，加法就是$V$的加法，乘法定义为
$$ f \cdot v = f(T)\,v \qquad (f \in F[x],\ v \in V) . $$
设$n \times n$是域$F$上的矩阵$A$，则$V_A$是$F^n$在$T(v) = Av$作用下的模$V_T$。
:::

::: lean def:canf-module-of-operator
:::

$F[x]$的常数作为$V$的标量，因此$V$关于$F$的基生成了$V_T$关于$F[x]$。所以$V_T$是有限生成的。模块$V_T$也记住了$T$，因为$x \cdot v = Tv$。由@ex:modh-homomorphisms可知，$V_A \cong V_B$当且仅当$A$和$B$相似。因此，矩阵在相似意义下的类等于模块$V_A$在同构意义下的类。

::: proposition prop:canf-submodules-invariant (子模与循环子模)
设$T$是作用于$V$的算子，具有$\dim V = n$。

1. $V_T$的子模是$V$中关于$T$不变子空间。
2. $V_T$的循环子模$F[x]\,v$是 A2 的循环子空间$Z(v) = \operatorname{span}(v, Tv, T^2 v, \dots)$。
3. $V_T$的每一个元素都是挠元素。因此$V_T$是关于$F[x]$的有限生成挠模，其秩为$0$。
:::

::: proof
1. 一个子模是对每个$f \in F[x]$的乘法封闭的子群。对常数的乘法封闭，意味着它是子空间；对$x$的乘法封闭，意味着它是$T$-不变的。于是它对每个多项式$f$的乘法封闭，因为$f(T)$是$T$的幂的组合。
2. $F[x]\,v = \{ f(T) v : f \in F[x] \}$，这就是向量$T^k v$的张成。
3. $n + 1$个向量$v, Tv, \dots, T^n v$线性相关，因此存在不全为零的$c_k \neq 0$，使得$\sum_{k=0}^{n} c_k T^k v = 0$。于是$f = \sum c_k x^k$是一个非零多项式，满足$f \cdot v = 0$。由@thm:snf-uniqueness中秩的唯一性可知，挠模的秩为$0$。
:::

::: lean prop:canf-submodules-invariant
:::

第3部分的证明不使用凯莱-哈密顿定理。@sec:canf-cayley-hamilton又从结构定理重新证明了该定理，所以该定理不应出现在工具列表中。

模的零化理想是环中能杀死每个元素的元素构成的理想（@sec:modh-torsion）。对于$V_T$来说，它是个老朋友。

::: proposition prop:canf-annihilator-minpoly (零化理想是最小多项式)
$\operatorname{Ann}(V_T) = (m_T)$，其中$m_T$是$T$的最小多项式。对于$v \in V$，$\operatorname{Ann}(v) = (m_{T,v})$。
:::

::: proof
一个多项式$f$属于$\operatorname{Ann}(V_T)$当且仅当$f(T) v = 0$对所有$v$成立，即$f(T) = 0$。由@thm:minp-minimal-polynomial可知，这些$f$都是$m_T$的倍数。同样地，$f \cdot v = 0$当且仅当$m_{T,v} \mid f$。
:::

::: lean prop:canf-annihilator-minpoly
:::

所以 A2 的最小多项式是第八章的零化理想，而向量的最小多项式是一个元素的零化理想。由@prop:modh-cyclic可知，循环子模$F[x]\,v$同构于$F[x]/(m_{T,v})$。由带余除法可知，$F[x]/(f)$在$F$上的维数为$\deg f$。所以$\dim Z(v) = \deg m_{T,v}$，如同@thm:rcf-cyclic-companion中那样。

::: example ex:canf-module (一个循环向量和一个非循环向量)
设
$$ A = \begin{pmatrix} 0 & 0 & 1 \\ -2 & 3 & 0 \\ -2 & 2 & 1 \end{pmatrix} $$
设兰兰是作用在$\mathbb{Q}^3$上的@fig:canf-opening所给出的矩阵。

1. 对于$v = e_3$、$Av = (1, 0, 1)$和$A^2 v = (1, -2, -1)$。这三个向量是线性无关的：由这些列构成的矩阵的行列式是$-2$。因此$Z(e_3) = \mathbb{Q}^3$，且$e_3$生成$V_A$。那么$V_A \cong \mathbb{Q}[x]/(m_{A,e_3})$是一个循环模。下一个向量是$A^3 v = (-1, -8, -7) = 4A^2 v - 5Av + 2v$，所以$m_{A,e_3} = x^3 - 4x^2 + 5x - 2 = (x - 1)^2 (x - 2)$。
2. 对于$u = e_1$、$Au = (0, -2, -2)$和$A^2 u = (-2, -6, -6) = 3Au - 2u$。所以$m_{A,e_1} = x^2 - 3x + 2 = (x - 1)(x - 2)$，而$Z(e_1)$是一个平面。它是$V_A$的一个子模，同构于$\mathbb{Q}[x]/((x - 1)(x - 2))$。

由于$V_A$是循环的，其零化式为$((x - 1)^2(x - 2))$，故$m_A = (x - 1)^2 (x - 2)$。@fig:canf-cyclic-vectors画出了两个序列。
:::

::: figure fig:canf-cyclic-vectors {fig=a4-canf-cyclic-vectors width=0.95}
矩阵$A$在@ex:canf-module中的向量$v$、$Av$和$A^2 v$。左：取$u = e_1$，它的三个向量位于同一平面内，即循环子空间$Z(e_1)$。右：取$v = e_3$，它的三个向量张成$\mathbb{Q}^3$。在基$v, Av, A^2 v$下，$A$的矩阵是$(x - 1)^2(x - 2)$的友矩阵。
:::

::: check chk:canf-module
1. 设 $A = \operatorname{diag}(1, 2)$。$V_A$是循环的吗？求 $\operatorname{Ann}(V_A)$ 和 $\operatorname{Ann}(e_1)$。
2. 设$A = I_2$。证明$V_A \cong F[x]/(x - 1) \oplus F[x]/(x - 1)$，并证明$V_A$不是循环模。
3. $\mathbb{R}^2$的哪些子空间是$V_A$中$A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$的子模？
:::
