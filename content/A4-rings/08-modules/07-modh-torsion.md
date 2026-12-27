---
title: 挠元与零化子
---

## 零化子

在向量空间中，$cv = 0$与$c \neq 0$会迫使$v = 0$。在模中这不成立：$3 \cdot 2 = 0$在$\mathbb{Z}/6$中。使某个元素为零的标量构成一个理想。

对于$R$-模$M$中的元素$m$，它的*零化子*是
$$ \operatorname{Ann}(m) = \{ r \in R : rm = 0 \} , $$
而$M$的零化子是$\operatorname{Ann}(M) = \{ r \in R : rm = 0 \text{ for all } m \in M \}$。两者都是$R$的理想：若$rm = sm = 0$，则对所有$a \in R$都有$(ar + s)m = a(rm) + sm = 0$。这不是 A2 第3章对偶空间中子空间的零化子，后者是一组线性形式。

::: proposition prop:modh-cyclic (循环模)
设$m$是$R$-模的一个元素。则$Rm \cong R / \operatorname{Ann}(m)$。因此，循环模同构于$R/I$，其中$I$是理想，$I$是它的零化子。
:::

::: proof
映射$\varphi: R \to Rm$，$\varphi(r) = rm$，是满同态，其核为$\operatorname{Ann}(m)$。应用第一同构定理。模$R/I$的零化子是$I$，因为$r(a + I) = I$对所有$a$成立，当且仅当$r \cdot 1 \in I$。
:::

::: lean prop:modh-cyclic
:::

对于$R = \mathbb{Z}$，这是A3的陈述：循环群是$\mathbb{Z}/n$或$\mathbb{Z}$。对于一个算子$T$和一个向量$v$，它说明由$v, Tv, T^2 v, \dots$张成的循环子空间同构于$F[x]/(p)$，其中$p$是关于$p(T)v = 0$的首一多项式，且次数最小。

## 挠

从本节的这里开始，$R$是一个整环。

::: definition def:modh-torsion (挠)
设$R$为整环，$M$为$R$-模。当$rm = 0$对某个$r \neq 0$∈$R$成立时，即当$\operatorname{Ann}(m) \neq 0$时，称元素$m \in M$为**模的挠元素**。模$M$的所有挠元素组成的集合记作$M_{\mathrm{tors}}$。当$M_{\mathrm{tors}} = M$时，称模$M$为**挠模**；当$M_{\mathrm{tors}} = 0$时，称它为*无挠的*。
:::

::: lean def:modh-torsion
:::

对于$R = \mathbb{Z}$这些是阿贝尔群（A3，@def:fab-torsion）的挠元素及其挠子群。

::: proposition prop:modh-torsion-submodule (挠子模)
设$R$为整环，$M$为$R$-模。则$M_{\mathrm{tors}}$是$M$的子模，且$M / M_{\mathrm{tors}}$是无挠的。
:::

::: proof
元素$0$是挠元素，因为$1 \cdot 0 = 0$。设$m, n$是挠元素，满足$am = 0$且$bn = 0$，其中$a, b \in R$非零。则$ab \neq 0$，因为$R$是整环，对每个$r \in R$，
$$ ab(rm + n) = rb(am) + a(bn) = 0 . $$
所以$rm + n$是挠元素，而$M_{\mathrm{tors}}$通过了子模检验。

设$m + M_{\mathrm{tors}}$是商模中的挠元素，满足$r(m + M_{\mathrm{tors}}) = 0$，$r \neq 0$。则$rm$是挠元素：对某个$s \neq 0$有$s(rm) = 0$。因此$(sr)m = 0$，且$sr \neq 0$，于是$m$是挠元素。所以$m + M_{\mathrm{tors}}$在商模中是$0$。
:::

::: lean prop:modh-torsion-submodule
:::

::: pitfall pit:modh-torsion-domain (含零因子的环上的挠)
证明需要$ab \neq 0$。在$R = \mathbb{Z}/6$上取$M = R$。元素$2$和$3$是挠元素，因为$3 \cdot 2 = 0$和$2 \cdot 3 = 0$。它们的和$5$不是挠元素：它是单位元，且$r \cdot 5 = 0$迫使$r = 0$。因此，$M$的挠元素不构成一个子模。
:::

::: example ex:modh-torsion (挠子模)
1. 在$\mathbb{Z} \oplus \mathbb{Z}/4$中，元素$(a, b)$是挠元当且仅当$a = 0$。因此，挠子模是$0 \oplus \mathbb{Z}/4$，商模是$\mathbb{Z}$。
2. $\mathbb{Q}/\mathbb{Z}$的每一个元素都是挠元素：$b \cdot (a/b + \mathbb{Z}) = 0$。因此$\mathbb{Q}/\mathbb{Z}$是一个挠$\mathbb{Z}$-模，尽管它是无限的。
3. 设$V$是$F$上维数为$n$的向量空间，$T$是$V$上的算子。每个$v$在$V_T$中都是挠元素：$n + 1$个向量$v, Tv, \dots, T^n v$线性相关，从而得到一个次数至多为$n$的非零$f$，满足$f \cdot v = 0$。因此，$V_T$是挠$F[x]$-模。它的零化子是由$T$的最小多项式生成的理想。
4. 整环上的自由模是无挠的。若$r \sum_i r_i e_i = \sum_i (r r_i) e_i = 0$且$r \neq 0$，则所有$r r_i = 0$，因此所有$r_i = 0$。
:::

第4部分的逆命题不成立：$\mathbb{Q}$是无挠的$\mathbb{Z}$-模，但不是自由模（@prop:modh-q-not-free）。第九章说明，对于主理想整环上的有限生成模，该命题成立。在此情况下，每一个有限生成模都是其挠子模与一个自由模的直和。例题的第一部分是一个小规模的情况。

::: check chk:modh-torsion
1. 求$\mathbb{Z}/6 \oplus \mathbb{Z}^2$的扭子模，作为$\mathbb{Z}$-模。
2. 求$\operatorname{Ann}(\mathbb{Z}/4 \oplus \mathbb{Z}/6)$作为$\mathbb{Z}$的理想。
3. 设$T(a, b) = (b, 0)$在$\mathbb{R}^2$上。求$\operatorname{Ann}((1, 0))$和$\operatorname{Ann}((0, 1))$在$\mathbb{R}[x]$中的值。
:::
