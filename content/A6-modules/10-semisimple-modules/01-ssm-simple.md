---
title: 简单模组
---

## 定义

第九章以简单模作为复合级数的因式（@def:flen-composition-series）。本章将聚焦于此。它们是那些无法再分解为更小部分的模，正如素数是那些没有更小因子的整数。

::: definition def:ssm-simple-module (简单模组)
一个左 $R$-模 $S$ 是一个 **简单模**，当且仅当 $S \neq 0$，且它的唯一子模是 $0$ 和 $S$。
:::

::: lean def:ssm-simple-module
:::

一个简单模由其中每一个非零元素生成。如果$s \in S$和$s \neq 0$，则$Rs$是包含$s = 1s$的一个子模，所以$Rs = S$。特别地，简单模是循环的。下一个结果找出所有既是循环又是简单的模。

::: proposition prop:ssm-simple-cyclic (简单模是环的商。)
一个左 $R$-模 $S$ 是单模，当且仅当 $S \cong R/\mathfrak{m}$ 对于 $R$ 的一个极大左理想 $\mathfrak{m}$ 成立。如果 $S$ 是单模且 $s \neq 0$ 在 $S$ 中，则 $\operatorname{Ann}(s) = \{ r \in R : rs = 0 \}$ 是这样的理想，且 $r \mapsto rs$ 给出 $R/\operatorname{Ann}(s) \cong S$。
:::

::: proof
对于左理想$I$，根据@thm:modh-isomorphism-theorems的对应关系，$R/I$的子模是形如$L/I$的子模，其中$L$是左理想且$I \subseteq L \subseteq R$。因此，$R/I$是单模，当且仅当$I \neq R$成立且没有左理想严格位于$I$与$R$之间，也就是当且仅当$I$是极大左理想。

设$S$为单模且$s \neq 0$。映射$R \to S$，$r \mapsto rs$，是$R$-线性的，它的像$Rs$为$S$。它的核为$\operatorname{Ann}(s)$。因此$R/\operatorname{Ann}(s) \cong S$，由第一段可知$\operatorname{Ann}(s)$是极大左理想。
:::

::: lean prop:ssm-simple-cyclic
:::

## 整数、多项式与矩阵

在$\mathbb{Z}$上，极大理想是$(p)$中$p$为素数的那些。因此，简单的$\mathbb{Z}$-模是阶为$\mathbb{Z}/p$的群，即素数阶群。在域$k$上，$k[x]$的极大理想是$(p)$中$p$不可约的（@prop:ufd-pid-irreducible-maximal）。因此，简单的$k[x]$-模是$k[x]/(p)$中$p$为首一且不可约的多项式，其维度为$\deg p$，以$k$为基域。对于$k = \mathbb{C}$，它们是直线$\mathbb{C}[x]/(x - \lambda)$，在这些直线上$x$作用为$\lambda$。对于$k = \mathbb{R}$，也存在平面$\mathbb{R}[x]/(x^2 + bx + c)$，其中$b^2 < 4c$成立。在$\mathbb{R}[x]/(x^2 + 1)$上，以基$1, x$表示时，变量的作用是绕右角旋转，且没有不变直线。

非交换环上的模可以是单模，并且它作为除环上的向量空间可以有大于$1$的维数。设$D$为除环，$R = M_n(D)$。通过矩阵与列向量的乘法，列模$D^n$是左$R$-模。

::: proposition prop:ssm-matrix-simple (矩阵环的列) {lean="none: this library has not stated that the column module is simple"}
设$D$为一个除环，$n \geq 1$。

1. 列模$D^n$是简单的左$M_n(D)$-模。
2. 每一个单左 $M_n(D)$-模都同构于 $D^n$。
:::

::: proof
1. 设$v \neq 0$和$w$为列向量。某个分量$v_j$不等于$0$。令$A$为第$j$列为$w v_j^{-1}$、其余各列均为$0$的矩阵。则$Av = w v_j^{-1} v_j = w$。所以对每个$v \neq 0$都有$M_n(D) v = D^n$。非零子模包含某个$v \neq 0$，所以它是$D^n$。

2. 设$C_j$为仅第$j$列非零的矩阵。每个$C_j$都是左理想，映射$A \mapsto A e_j$是同构$C_j \cong D^n$，且$M_n(D) = C_1 \oplus \dots \oplus C_n$。设$S$为单模且$s \neq 0$。映射$r \mapsto rs$是到$S$上的满射，因此在某个$C_j$上非零。它在$C_j$上的核是单模$C_j$的子模，且不等于$C_j$，所以是$0$。它的像是$S$的非零子模，所以是$S$。因此$S \cong C_j \cong D^n$。
:::

由@prop:ssm-simple-cyclic，对极大左理想$D^n \cong M_n(D)/\mathfrak{m}$成立。取$s = e_1$，理想$\mathfrak{m} = \operatorname{Ann}(e_1)$由第一列为$0$的矩阵组成。当$n \geq 2$时，这个极大左理想不是双边理想，因为$E_{1n}$在它里面，而$E_{1n} E_{n1} = E_{11}$不在。第11章表明，$M_n(D)$除了$0$和它自身外没有其他双边理想。

设$R$是域$k$上的有限维代数。每个单模都是商模$R/\mathfrak{m}$，所以它的维数至多为$\dim_k R$。取$R = T_2(k)$，即$2 \times 2$上三角矩阵，并令$N = kE_{12}$，它是双边理想且满足$N^2 = 0$。设$S$为单模。则$NS$是$S$的子模。若$NS = S$，则$S = N(NS) = N^2 S = 0$，这是不可能的。所以$NS = 0$，而矩阵$\begin{bmatrix} a & b \\ 0 & d \end{bmatrix}$在$S$上的作用为$\operatorname{diag}(a, d)$。对角矩阵构成环$k \times k$，所以$S$是在其上该矩阵作用为$a$或$d$的两条直线之一。这两种情形都会出现：分别是$k^2$的子模$ke_1$，以及商模$k^2/ke_1$。

## 单商模

@fig:ssm-simple将单模的子模格与$\mathbb{Z}/4$的子模格作了比较。群$\mathbb{Z}/4$不是单群，但它有一个单子模$2\mathbb{Z}/4$，也有一个单商群$(\mathbb{Z}/4)/(2\mathbb{Z}/4) \cong \mathbb{Z}/2$。

::: figure fig:ssm-simple {fig=a6-ssm-simple width=0.8}
左图：简单模的子模$S$，两端$0$和$S$。右图：$\mathbb{Z}/4$的子模，三个构成的链。中间子模$2\mathbb{Z}/4$是简单的，其商模也是简单的。斜体颜色标出简单步骤。
:::

::: corollary cor:ssm-simple-quotient (循环模有单商模)
设$M \neq 0$是循环左$R$-模。则$M$有一个子模$K$，使$M/K$为单模。
:::

::: proof
将$M \cong R/I$写成$I = \operatorname{Ann}(m)$的形式，其中$m$是生成元（@prop:modh-cyclic）。于是$I \neq R$，因为$M \neq 0$。设$P$为满足$I \subseteq L$且$1 \notin L$的左理想$L$的集合，按包含关系排序。它包含$I$。若$P$中一条链的并仍是左理想，并且包含$I$而不包含$1$，则它是$P$中的上界。由佐恩引理（@thm:fld-zorn），$P$有极大元$\mathfrak{m}$。包含$1$的左理想一定是$R$，所以$\mathfrak{m}$是极大左理想。于是$K = \mathfrak{m}/I$有$M/K \cong R/\mathfrak{m}$，由@prop:ssm-simple-cyclic知它是单模。
:::

::: lean cor:ssm-simple-quotient
:::

::: pitfall pit:ssm-no-simple-quotient (没有单商模的模)
这个推论要求模是循环的，或者至少是有限生成的。群$\mathbb{Q}$没有单商群。群$\mathbb{Q}$的任一商都是可除的：对每个$n \geq 1$，每个元素都是某个元素的$n$倍。单群$\mathbb{Z}/p$不可除，因为$p \cdot \mathbb{Z}/p = 0$。群$\mathbb{Z}$有另一个缺陷：它有单商群，但没有单子模，因为每个子群$n\mathbb{Z} \neq 0$都同构于$\mathbb{Z}$。
:::

::: check chk:ssm-simple
1. 下列哪些是单模：$\mathbb{Z}/6$作为$\mathbb{Z}$上的模，$\mathbb{Q}[x]/(x^2 - 2)$作为$\mathbb{Q}[x]$上的模，$\mathbb{C}[x]/(x^2 + 1)$作为$\mathbb{C}[x]$上的模？
2. 设$T_2(k)$是定义在域$k$上的上三角$2 \times 2$矩阵环。列模$k^2$在$T_2(k)$上是否为单模？
3. 求$M_2(k)$的极大左理想$\operatorname{Ann}(e_2)$。
:::
