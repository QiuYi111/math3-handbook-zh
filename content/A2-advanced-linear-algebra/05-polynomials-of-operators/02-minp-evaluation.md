---
title: 在算子上求值
---

从现在起，$V$是$F$上的有限维向量空间，维数为$n \geq 1$，$T$是$V$上的算子。算子可以相加，可以乘以标量，也可以复合。因此，可以把$T$代入多项式。

::: definition def:minp-evaluation (算子的多项式)
设$p(x) = a_0 + a_1 x + \dots + a_m x^m$是$F$上的多项式。算子
$$ p(T) = a_0 I + a_1 T + a_2 T^2 + \dots + a_m T^m $$
**算子的多项式** $T$ 由 $p$ 给出。这里 $T^k$ 是 $T$ 与自身复合 $k$ 次，且 $T^0 = I$。对于一个 $n \times n$ 矩阵 $A$，矩阵 $p(A)$ 的定义方式相同。
:::

::: lean def:minp-evaluation
:::

常数项变为$a_0 I$，而不是$a_0$。对于$p(x) = x^2 - 5x - 2$以及开头的矩阵$A$，有$p(A) = A^2 - 5A - 2I = 0$。如果$[T]$是$T$在某一基下的矩阵，那么$p(T)$的矩阵是$p([T])$，因为算子的和、数量倍和乘积会对应到其矩阵上的相同运算。

::: proposition prop:minp-evaluation (求值保持和与积)
对$F$上的多项式$p$和$q$以及标量$c$：
$$ (p + q)(T) = p(T) + q(T), \qquad (cp)(T) = c\,p(T), \qquad (pq)(T) = p(T)\,q(T). $$
特别是，$p(T)$和$q(T)$可交换。
:::

::: proof
前两条规则成立，因为$p + q$和$cp$的系数分别是$a_i + b_i$和$c a_i$。对于乘积，由前两条规则，两边关于$p$和$q$都是线性的。因此只需验证$p = x^i$和$q = x^j$，此时两边都是$T^{i+j}$。由于$pq = qp$，得到$p(T) q(T) = (pq)(T) = (qp)(T) = q(T) p(T)$。
:::

::: lean prop:minp-evaluation
:::

这个命题让我们能像对数字那样进行因式分解，例如$T^2 - 5T + 6I = (T - 2I)(T - 3I) = (T - 3I)(T - 2I)$。但一般的算子不交换：对于两个算子$S$和$T$，$p(S, T)$没有这样的运算规则。证明只用到同一个算子的幂，而它们彼此可交换。

::: corollary cor:minp-kernel-invariant (T 的多项式核)
对于每个多项式$p$，子空间$\ker p(T)$和$\operatorname{im} p(T)$在$T$下不变，也在与$T$可交换的每个算子作用下不变。
:::

::: proof
若$ST = TS$，则$S$与$T$的每个幂都可交换，因此也与$p(T)$可交换。由第 4 章（@prop:inv-commuting-eigenspaces），若一个算子与另一个算子可交换，它就保持后者的核与像。
:::

::: lean cor:minp-kernel-invariant
:::

特征子空间$E_\lambda = \ker(T - \lambda I)$对应情形$p = x - \lambda$。本书这一部分的不变子空间，大多是$T$的多项式的核。

## 特征向量与多项式

在特征向量上，关于$T$的多项式表现为一个数。

::: proposition prop:minp-eigen-poly (特征向量上的多项式)
若$Tv = \lambda v$，则对每个多项式$p$都有$p(T)v = p(\lambda) v$。
:::

::: proof
由归纳法，$T^k v = \lambda^k v$：$T^{k+1} v = T(\lambda^k v) = \lambda^k Tv = \lambda^{k+1} v$。于是$p(T)v = \sum a_k T^k v = \sum a_k \lambda^k v = p(\lambda) v$。
:::

::: lean prop:minp-eigen-poly
:::

所以，若$T$有由特征向量$v_1, \dots, v_n$构成的基，对应特征值为$\lambda_1, \dots, \lambda_n$，则$p(T)$有相同的特征向量，对应的特征值为$p(\lambda_1), \dots, p(\lambda_n)$（@fig:minp-functional-calculus）。用矩阵表示，$A = SDS^{-1}$，其中$D$是对角矩阵：
$$ p(A) = S\,p(D)\,S^{-1}, \qquad p(D) = \operatorname{diag}(p(\lambda_1), \dots, p(\lambda_n)). $$
第一个恒等式对每个可逆的$S$和每个$D$都成立，因为$(SDS^{-1})^k = SD^kS^{-1}$。

::: figure fig:minp-functional-calculus {fig=a2-minp-functional-calculus width=0.9}
矩阵$A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$的特征向量为$(1, 1)$和$(1, -1)$，对应的特征值分别为$3$和$1$。对于$p(x) = x^2 - 3x + 1$，矩阵$p(A)$具有相同的特征向量，对应的特征值为$p(3) = 1$和$p(1) = -1$。左图：一个圆及其在$A$作用下的像。右图：同一个圆及其在$p(A)$作用下的像。
:::

同样的结论适用于三角矩阵。上三角矩阵的乘积的对角线元素是各个对角线元素的乘积。因此，若$A$是上三角矩阵，其对角线为$\lambda_1, \dots, \lambda_n$，则$p(A)$是上三角矩阵，其对角线为$p(\lambda_1), \dots, p(\lambda_n)$。结合第四章的三角形式（@thm:inv-triangularization），可得以下结果。

::: proposition prop:minp-spectral-mapping (\(p(T)\) 的特征值 {lean="none: 对于代数闭域上的多项式，Mathlib 有谱映射定理，但没有 \(p(T)\) 的特征多项式")"}
设$T$的特征多项式分解为$\chi_T = (x - \lambda_1) \cdots (x - \lambda_n)$。则$p(T)$的特征多项式为$(x - p(\lambda_1)) \cdots (x - p(\lambda_n))$。特别地，$p(T)$的特征值是$p(\lambda)$，对应于$T$的特征值$\lambda$。
:::

::: proof
选取一组基，使$T$的矩阵$A$为上三角矩阵，其对角线上的元素为$\lambda_1, \dots, \lambda_n$。那么$p(A)$也是上三角矩阵，对角线上的元素为$p(\lambda_1), \dots, p(\lambda_n)$。三角矩阵的特征多项式是各因子$x - a_{ii}$的乘积。
:::

::: example ex:minp-nilpotent-shift (导数与移位)
1. 设$D$是次数至多为$n - 1$的多项式空间$\mathcal{P}_{n-1}$上的求导算子。每求导一次，次数就降低，所以$D^n = 0$，但$D^{n-1} x^{n-1} = (n-1)!$。因此$0$在$\mathbb{Q}$上不成立，在$\mathbb{R}$和$\mathbb{C}$上也不成立。于是，对$p = x^n$有$p(D) = 0$；而对任何次数为$k < n$的多项式$x^k$，该等式都不成立。
2. 设$N$是$F^n$上的移位算子，满足$Ne_1 = 0$，并且当$j \geq 2$时$Ne_j = e_{j-1}$成立。它的矩阵中，紧挨对角线上方的元素全为1。那么当$j > k$时$N^k e_j = e_{j-k}$成立，否则$N^k e_j = 0$。因此$N^n = 0$，且$N^{n-1} e_n = e_1 \neq 0$。
:::

::: check chk:minp-evaluation
设$A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$，$p(x) = x^2 - 3x$。用两种方法计算$p(A)$：一种是由$A^2$得到，另一种是写成$A(A - 3I)$。
:::
