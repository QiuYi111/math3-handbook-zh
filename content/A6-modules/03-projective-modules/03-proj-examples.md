---
title: 不是自由的射影模
---

## 环的直和项

设$e$是$R$中的幂等元。则$1 - e$也是幂等元，且每个$r \in R$都可写成$re + r(1 - e)$。若$re = s(1 - e)$，则在右边乘以$e$得$re = re^2 = s(1 - e)e = 0$。所以
$$ R = Re \oplus R(1 - e) $$ {#eq:proj-ring-split}
作为左$R$-模，且$Re$与$R(1 - e)$由@thm:proj-equivalent知是投射模。它们仅在特殊情况下是自由模。两个环的乘积具有幂等元$(1, 0)$和$(0, 1)$，中国剩余定理（@thm:rcrt-crt）使得$\mathbb{Z}/6$成为这样的乘积。

::: proposition prop:proj-crt-summands (Z/6 的直和项)
作为$R = \mathbb{Z}/6$的模，子模$3R = \{0, 3\} \cong \mathbb{Z}/2$和$4R = \{0, 2, 4\} \cong \mathbb{Z}/3$都是投射模，但都不是自由模，且$R = 3R \oplus 4R$。
:::

::: proof
在$R$中，$3^2 = 9 = 3$，$4^2 = 16 = 4$，$3 + 4 = 1$，$3 \cdot 4 = 0$。所以$3$是一个幂等元，$4 = 1 - 3$，而@eq:proj-ring-split给出$R = 3R \oplus 4R$，两个直和项都是投射模。秩为$n$的自由$R$-模有$6^n$个元素，而$3R$和$4R$分别有$2$个和$3$个。所以它们不是自由模。
:::

::: lean prop:proj-crt-summands
:::

@fig:proj-crt展示了这两个幂等元。对任意两个非零环的乘积$R = R_1 \times R_2$同样成立：左理想$R_1 \times 0$是投射模；当$R_1$和$R_2$都有限时，它不是自由模，这可通过像上面那样数元素个数看出。

::: figure fig:proj-crt {fig=a6-proj-crt width=0.9}
映射$n \mapsto (n \bmod 2, n \bmod 3)$将$\mathbb{Z}/6$与$\mathbb{Z}/2 \times \mathbb{Z}/3$关联起来。幂等元$e = 3$和$1 - e = 4$分别映射到$(1, 0)$和$(0, 1)$，对应$3 + 4 = 1$和$3 \cdot 4 = 0$。因此$\mathbb{Z}/6 = 3\,\mathbb{Z}/6 \oplus 4\,\mathbb{Z}/6$，这两个直和分量是项目性$\mathbb{Z}/6$-模，但不是自由模。
:::

## 矩阵环的列

设$S = M_n(k)$，其中$k$为一个域，$n \geq 2$，且令$e_{ii}$为对角线上的矩阵单位。它们是幂等元，满足$e_{11} + \cdots + e_{nn} = 1$和$e_{ii}e_{jj} = 0$，对$i \neq j$成立。对于矩阵$a$，乘积$ae_{jj}$保持$a$的第$j$列，并使其他列变为$0$。

::: proposition prop:proj-columns (矩阵环的列) {lean="none: the proof needs a rank count for modules over a matrix ring, a long argument that is not in Lean yet"}
左$S$-模$V = k^n$（列向量模）是投射的，但它在$S = M_n(k)$上不是自由模，并且$S \cong V^n$。
:::

::: proof
每个矩阵都是其各列之和，即$a = ae_{11} + \cdots + ae_{nn}$。这个和是直和，因为$ae_{jj}$在列$j$之外为$0$。所以，作为左$S$-模，有$S = Se_{11} \oplus \cdots \oplus Se_{nn}$。模$Se_{jj}$由在列$j$之外为$0$的矩阵组成。映射$ae_{jj} \mapsto ae_j$把矩阵送到它的第$j$列，它是左$S$-模之间的同构$Se_{jj} \to V$，因为$b(ae_{jj})e_j = b(ae_j)$。所以$S \cong V^n$，且$V$是自由模$S$的直和因子。由@thm:proj-equivalent可知它是投射的。秩为$m$的自由$S$-模在$k$上的维数为$mn^2$，而$V$的维数为$n$，后者不是$n^2$的倍数。所以$V$不是自由模。
:::

@fig:proj-columns画出了情形$n = 2$。第10章证明，每个$M_n(k)$上的模都是$V$的若干份直和的拷贝。第14章表明，$M_n(k)$-模与$k$-模的行为方式相同，只需用$V$代替$k$；自由性是这种替换中少数会失去的性质之一。

::: figure fig:proj-columns {fig=a6-proj-columns width=0.9}
每个矩阵都是其两列之和，即$A = Ae_{11} + Ae_{22}$。所以，作为左模，有$M_2(k) = M_2(k)e_{11} \oplus M_2(k)e_{22}$。每个直和分量都是列向量构成的模$k^2$，它在$M_2(k)$上是投射的，但不是自由模。
:::

## 在主理想整环上

::: theorem thm:proj-pid-free (主理想整环上的投射模)
设$R$是一个主理想整环。每一个有限生成的投射$R$-模都是自由模。
:::

::: proof
设$P$是有限生成且投射的。由@thm:proj-equivalent可知，$P$是某个$R^n$的直和因子，因此它是$R^n$的一个子模。一个主理想整环上的$R^n$的子模是自由模（@thm:snf-submodule-free）。
:::

::: lean thm:proj-pid-free
:::

所以，在$\mathbb{Z}$上、在$k[x]$上以及在域上，有限生成的投射模都是自由模。像$\mathbb{Z}/n$这样的模，当$n \geq 2$时不是投射模。该定理不要求“有限生成”这一条件，因为主理想整环上任意自由模的子模都是自由模；但A4只证明了有限生成的情形。上面的例子表明，当$R$含有除$0$和$1$之外的幂等元时，该定理可能失效，例如在环的乘积或矩阵环中。下一节将说明，对于一个不是主理想整环的整域，该定理也会失效。

::: check chk:proj-examples
1. 列出$\mathbb{Z}/10$中的幂等元，并把$\mathbb{Z}/10$写成两个投射模的直和，这两个模都不是自由模。
2. 在$S = M_3(k)$上，求$Se_{11} \oplus Se_{22}$对$k$的维数。它是否是自由的？
3. $\mathbb{Q}$是投射$\mathbb{Q}[x]$-模吗？其中$x$的作用是$0$。
:::
