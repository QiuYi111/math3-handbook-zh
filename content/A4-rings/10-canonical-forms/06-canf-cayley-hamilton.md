---
title: 凯利-哈密顿定理与最小多项式
---

A2 第5章中的两个多项式可由不变因子读出。特征多项式是它们的乘积，最小多项式是最后一个。凯利-哈密顿定理随之成立。

::: theorem thm:canf-cayley-hamilton (从不变因子看凯利-哈密顿定理)
设$A$是域$F$上的$n \times n$矩阵，其不变因子为$d_1 \mid \dots \mid d_s$。则

1. $\chi_A = d_1 d_2 \cdots d_s$;
2. $m_A = d_s$;
3. $\chi_A(A) = 0$.
:::

::: proof
1. 设$P(xI - A)Q = \operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$，其中$P$和$Q$在$F[x]$上可逆。$P$和$Q$的行列式都是$F[x]$的单位，即非零常数。所以$\chi_A = \det(xI - A)$是$d_1 \cdots d_s$的非零常数倍。两个多项式都是首一的，因此这个常数是$1$。

2. 由@prop:canf-annihilator-minpoly可知，$\operatorname{Ann}(V_A) = (m_A)$。由@thm:canf-rational可知，$V_A$是有不变因子$d_1, \dots, d_s$的挠模，因此由@prop:snf-annihilator得$\operatorname{Ann}(V_A) = (d_s)$。同一理想的两个首一生成元相等，所以$m_A = d_s$。

3. 由第1和第2部分可知，$m_A$整除$\chi_A$。由于$m_A(A) = 0$，因此$\chi_A(A) = 0$也成立。
:::

这是A2的凯利-哈密顿定理（@thm:minp-cayley-hamilton）。证明不使用以矩阵为元素的矩阵的行列式，也不使用三角形式。它使用结构定理，以及$\det(xI - A)$是史密斯标准形对角线元素的乘积这一事实。@prop:snf-annihilator还给出一个零化子为$(d_s)$的元素，因此存在某个向量$v$满足$m_{A,v} = m_A$。这就是@exr:rcf-max-vector中的向量。

不变因子提供了两个多项式以外的信息。每个$d_i$整除$d_s$，且$d_1$不是单位。

::: corollary cor:canf-char-min (特征多项式与最小多项式)
设$A$是$F$上的$n \times n$矩阵，有$s$个不变因子。则
$$ m_A \mid \chi_A \mid m_A^{\,s}, \qquad s \leq n . $$
所以$\chi_A$和$m_A$有相同的不可约因式，且$\chi_A = m_A$当且仅当$s = 1$，即当且仅当$V_A$是循环的。
:::

::: proof
$m_A = d_s$是$\chi_A = d_1 \cdots d_s$的一个因式。每个$d_i$整除$d_s$，所以乘积整除$d_s^{\,s}$。每个$d_i$的次数至少为$1$，且次数之和为$n$，因此$s \leq n$。$\chi_A$的一个不可约因式整除$m_A^{\,s}$，所以它整除$m_A$。最后$\chi_A = m_A$当且仅当$d_1 \cdots d_{s-1} = 1$，即当且仅当$s = 1$。由@thm:canf-rational可知，$s = 1$意味着$V_A \cong F[x]/(d_1)$，这是一个循环模。
:::

最后一部分是A2的循环检验（@cor:rcf-cyclic-test）。$A$的初等因子也表明$A$何时可以对角化。

::: proposition prop:canf-diagonalizable (可对角化的矩阵)
$F$上的$n \times n$矩阵$A$在$F$上可对角化，当且仅当$m_A$是互不相同的因式$x - \lambda$的乘积，其中$\lambda \in F$。
:::

::: proof
设$A$与$\operatorname{diag}(\lambda_1, \dots, \lambda_n)$相似。则$V_A \cong \bigoplus_i F[x]/(x - \lambda_i)$，所以$A$的初等因子是$x - \lambda_i$（@thm:snf-uniqueness）。由@thm:snf-elementary第 2 部分，$d_s$中$x - \lambda$的指数是初等因子中为$x - \lambda$的幂的那些因子的最大指数。所以$m_A = d_s$中的每个指数都是$1$。

反之，设$m_A = (x - \lambda_1) \cdots (x - \lambda_k)$，其中$\lambda_j$互不相同。每个初等因子都是某个$d_i$的不可约因式的幂，且$d_i \mid m_A$。因此每个初等因子是某个$x - \lambda_j$的$1$次幂。由@thm:snf-elementary可知，$V_A$是若干模$F[x]/(x - \lambda_j)$的直和，每个模的维数为$1$，其中$x$的作用为$\lambda_j$。从每个直和项中各取一个基向量，就得到由特征向量组成的基。
:::

这是A2的@thm:minp-diagonalizable，现在可以从初等因子的角度再理解一次。用若尔当标准形的语言来说，$A$可对角化，当且仅当$\chi_A$完全分裂，且每个若尔当块的大小为$1$。

::: example ex:canf-cayley-hamilton (从多项式看)
1. 矩阵$B$的@ex:canf-rational的不变因子为$x - 1$和$(x - 1)(x^2 + 1)$。因此$\chi_B = (x - 1)^2 (x^2 + 1)$和$m_B = (x - 1)(x^2 + 1)$。在$\mathbb{Q}$和$\mathbb{R}$上，$m_B$有不可约因子$x^2 + 1$，所以$B$不可对角化。在$\mathbb{C}$上，$m_B = (x - 1)(x - i)(x + i)$有互异的根，所以$B$在那里可对角化。
2. 矩阵$A$的@ex:canf-module的单一不变因子是$(x - 1)^2(x - 2)$。因此$\chi_A = m_A$，且$V_A$是循环的，正如$e_3$所指出的。因子$(x - 1)^2$使得$A$在任意域上不可对角化。
3. 矩阵@ex:canf-ranks具有$s = 2$和$\chi = (x - 2)^3(x + 1)$，它能整除$m^2 = (x - 2)^4(x + 1)^2$。
:::

::: check chk:canf-cayley-hamilton
1. 一个$6 \times 6$矩阵有$m_A = (x - 1)^2$。列出所有可能的不变因子列表。
2. 一个$3 \times 3$矩阵能否有$\chi_A = x^3$和$m_A = x^3 - x$？
3. 用@prop:canf-diagonalizable证明一个具有$A^2 = A$的矩阵是可对角化的。
:::
