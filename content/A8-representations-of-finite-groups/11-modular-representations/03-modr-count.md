---
title: 布劳尔计数
---

在$\mathbb{C}$上，不可约表示的个数等于共轭类的个数（@thm:chor-basis）。在特征$p$时，部分共轭类会从计数中消失。

## p-正则类

::: definition def:modr-p-regular (p-正则元素)
设 $p$ 为素数。若 $p$ 不整除其阶，则元素 $g \in G$ 称为 **p-正则元素**。若其所有元素均为 p-正则元素，则称该类为 $p$-正则类。
:::

::: lean def:modr-p-regular
:::

每一个$g$都是$g = g_pg_{p'}$的乘积，由$g$的可交换幂构成，其中$g_p$的阶是$p$的幂，且$g_{p'}$是$p$-正则的。确实，设$g$的阶为$p^bc$，满足$p \nmid c$，取整数$u, v$满足$up^b + vc = 1$。令$g_{p'} = g^{up^b}$和$g_p = g^{vc}$。

$S_4$类是$1$、$(1\,2)$、$(1\,2)(3\,4)$、$(1\,2\,3)$和$(1\,2\,3\,4)$类。对于$p = 2$，$p$-正则类是$1$和$(1\,2\,3)$类。对于$p = 3$，除$(1\,2\,3)$类外，其余都是$p$-正则（@fig:modr-regular-classes）。

::: figure fig:modr-regular-classes {fig=a8-modr-regular-classes width=0.9}
$S_4$的五个类及其大小，当它们是$p$-正则类时涂色。对于$p = 2$，有两个类涂色；对于$p = 3$，有四个类涂色。
:::

## 计数

::: theorem thm:modr-number-simples (Brauer 对简单模的计数) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
设$k$是特征为$p$的代数闭域。则简单$k[G]$-模的个数（至同构）等于$G$的$p$-正则类的个数。
:::

证明比较两个空间。对于代数$A$，令$[A, A]$为元素$ab - ba$的张成空间，并令$T(A)$为满足$a^{p^n} \in [A, A]$的$a \in A$组成的集合，其中$n \ge 0$为某个元素。

::: proof
第 1 步。设$a, b \in A$。将$(a + b)^p$展开为在$a$和$b$中长度为$p$的$2^p$个词。旋转一个词得到模$[A, A]$同像的词，因为$xy \equiv yx$。不是$a^p$或$b^p$的词有$p$个不同的旋转，因为$p$是素数。所以这些词分成各组，每组有$p$个同余的项，每组之和为$0$，因为在$k$中$p = 0$。所以
$$ (a + b)^p \equiv a^p + b^p \pmod{[A, A]} . $$
又由$(ab)^p = a\bigl(b(ab)^{p-1}\bigr) \equiv \bigl(b(ab)^{p-1}\bigr)a = (ba)^p$，利用$(-1)^p \equiv -1$得$(ab - ba)^p \equiv (ab)^p - (ba)^p \equiv 0$。所以对$c \in [A, A]$有$c^p \in [A, A]$，而由$x \equiv y$得$x^p \equiv y^p$。如果$a^{p^n}$在$[A, A]$中，那么对每个$N \ge n$，$a^{p^N}$也在其中。所以$T(A)$是包含$[A, A]$的子空间。它包含每个幂零元素，所以包含$J(A)$。

第 2 步。设$A = k[G]$和$B = A/J \cong M_{n_1}(k) \times \dots \times M_{n_l}(k)$，如@sec:modr-indecomposable所示。设$\pi: A \to B$为商映射。则$\pi(T(A)) \subseteq T(B)$。反之，如果$\pi(a)^{p^n} \in [B, B] = \pi([A, A])$，则$a^{p^n} = c + j$，其中$c \in [A, A]$且$j \in J$。当$N$足够大时，$j^{p^N} = 0$，所以由第 1 步得$a^{p^{n+N}} \equiv c^{p^N} \equiv 0$。因此$T(A) = \pi^{-1}(T(B))$，且$A/T(A) \cong B/T(B)$。

第 3 步。对于$M = M_n(k)$，交换子$E_{ij} = E_{ij}E_{jj} - E_{jj}E_{ij}$（其中$i \ne j$，$E_{ii} - E_{jj} = E_{ij}E_{ji} - E_{ji}E_{ij}$）张成迹为$0$的矩阵。迹消去$[M, M]$，所以$[M, M]$是迹为$0$的空间。如果$a$的特征值为$\lambda_i$，则$\operatorname{tr}(a^p) = \sum \lambda_i^p = (\operatorname{tr} a)^p$。所以$a \in T(M)$当且仅当$\operatorname{tr} a = 0$，且$T(M)$的余维数为$1$。由于$T(B)$是空间$T(M_{n_i}(k))$，$\dim B/T(B) = l$的乘积，即简单模的个数。

第4步。在$A = k[G]$中，将$gh - hg = x - hxh^{-1}$代入$x = gh$。因此$[A, A]$是共轭元素差的张成空间，且这些类构成$A/[A, A]$的一个基。令$g = g_pg_{p'}$，其中$g_p$的阶为$p^b$。则$(g - g_{p'})^{p^b} \equiv g^{p^b} - g_{p'}^{p^b} = 0$，所以$g \equiv g_{p'} \pmod{T(A)}$。因此，$p$-正则类张成$A/T(A)$。令$x_1, \dots, x_l$表示它们，且令$a = \sum \lambda_ix_i \in T(A)$。则对所有充分大的$n$，有$a^{p^n} \in [A, A]$。取这样的$n$，使得对每个$p$-正则的$x$，都有$x^{p^n} = x$。由第1步知$a^{p^n} \equiv \sum \lambda_i^{p^n}x_i$，所以每个$\lambda_i^{p^n} = 0$。因此，$p$-正则类构成$A/T(A)$的一个基，第2步和第3步完成证明。
:::

当$k$包含原始$m$次单位根时，该定理也成立，其中$m$是$|G|$的与$p$互素的最大因数[@serre1977，第 III 部分]。我们不证明这一形式。

## 例子

对于$S_3$和$p = 2$，$p$-正则类是$1$和$(1\,2\,3)$：简单模是平凡模和$V_0$。对于$p = 3$，它们是$1$和$(1\,2)$：平凡模和符号模。对于$S_4$和$p = 2$，有两个：平凡模和由$V_0$经$S_4 \to S_3$得到的模，如@sec:modr-indecomposable所示。

对于$S_4$和$p = 3$，共有四个。其中两个是平凡模和符号模。设$W \subset k^4$为和$0$的空间。由于在$k$中$4 \ne 0$，向量$(1, 1, 1, 1)$不在$W$中。群$V_4$作用在$k^4$上如同作用在自身上。所以$k^4$是四条直线的和，$V_4$在其上按取值于$\pm 1$的四个特征作用，而$W$是其中三个非平凡直线之和。$W$的子模是其中若干直线的和，而$3$-循环将它们置换为一个轨道。所以$W$是维数为$3$的简单模，$W \otimes \operatorname{sgn}$也是。它们不同，因为$(1\,2)$在$W$上的迹为$1$，在$W \otimes \operatorname{sgn}$上的迹为$-1$。维数$1, 1, 3, 3$是@alg:modr-brauer在@sec:modr-decomposition中的维数。

对于$A_4$和$p = 2$，$2$-正则类是$1$、$(1\,2\,3)$和$(1\,3\,2)$的类。由@prop:modr-p-group，$V_4$作为恒等元作用，所以简单模是$C_3$的模。在$\mathbb{F}_4$上有三个，维数都为$1$，$(1\,2\,3)$分别按$1$、$\omega$和$\omega^2$作用，其中$\omega^2 + \omega + 1 = 0$。在$\mathbb{F}_2$上只有两个，因为$\omega \notin \mathbb{F}_2$。

::: check chk:modr-count
1. 列出$A_4$的$3$-正则类。
2. 在$S_5$中把$g = (1\,2\,3)(4\,5)$写成$g_pg_{p'}$，分别对$p = 2$和$p = 3$。
3. 有多少个简单$\overline{\mathbb{F}}_5[S_5]$-模？
:::
