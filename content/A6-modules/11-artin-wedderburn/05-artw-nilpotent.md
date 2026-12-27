---
title: 没有幂零理想的阿廷环
---

## 布劳尔引理

韦德伯恩并未以第10章中半单环的意义来表述他的定理。他的条件是：代数中除$0$外没有幂零理想。本节证明，对左阿廷环而言，这两个条件等价。

左理想$I$称为*幂零*的，如果对某个$m$有$I^m = 0$，其中$I^m$是所有乘积$x_1 \cdots x_m$（其中$x_i \in I$）之和组成的集合。在上三角矩阵环$T_2(k)$中，$I = k E_{12}$是幂零左理想，因为$E_{12}^2 = 0$。半单环没有除$0$外的幂零左理想。每个左理想$I$有补$J$，且$1 = e + f$，其中$e \in I$、$f \in J$。对$x \in I$，元素$x - xe = xf$属于$I \cap J = 0$，所以$x = xe$。结合$x = e$得$e^2 = e$，且$I = Re$。因此对每个$m$有$e = e^m \in I^m$，而当$I \neq 0$时$I^m \neq 0$。

逆命题需要在每个极小左理想中包含一个幂等元。

::: lemma lem:artw-brauer (布劳尔引理) {lean="none: Brauer's lemma needs an annihilator and a minimality argument in several steps, a long argument that is not in Lean yet"}
设$L$是满足$L^2 \neq 0$的环$R$的一个极小左理想。则对某个幂等元$e \in L$有$L = Re$。
:::

::: proof
因为$L^2 \neq 0$，存在$a \in L$使$La \neq 0$。集合$La$是$L$内的左理想，所以由极小性得$La = L$。特别地，存在某个$e \in L$使$ea = a$。令$N = \{ x \in L : xa = 0 \}$。它是$L$内的左理想，且因$La \neq 0$而有$N \neq L$。所以$N = 0$。现在$e^2 - e \in L$且$(e^2 - e)a = e(ea) - ea = 0$，所以$e^2 - e \in N$且$e^2 = e$。因$ea = a \neq 0$，有$e \neq 0$。所以$Re$是$L$内的非零左理想，且$Re = L$。
:::

@fig:artw-brauer展示了$R = M_2(\mathbb{Q})$中的证明。设$L$是第二列为$0$的矩阵组成的左理想，画成由第一列$(u, v)$张成的平面。对第一列为$(2, 1)$的$a$，简单计算可得对每个$x \in L$有$xa = 2x$。因此$La = L$、$N = 0$和$e = \tfrac{1}{2} a$，且第一列为$(1, \tfrac{1}{2})$。于是$e^2 = e$，且对$x \in L$有$xe = x$，所以$Re = L$。

::: figure fig:artw-brauer {fig=a6-artw-brauer width=0.6}
$M_2(\mathbb{Q})$中的布劳尔引理。矩阵$L$画成它的第一列$(u, v)$。右乘$a$（其第一列为$(2, 1)$）使每个点加倍：它把$e = (1, \tfrac{1}{2})$映到$a$，把$x = (\tfrac{3}{2}, -1)$映到$(3, -2)$。满足$ea = a$的元素$e$就是该引理中的幂等元。
:::

条件$L^2 \neq 0$是必要的。在$T_2(k)$中，左理想$L = kE_{12}$是极小的，且$L^2 = 0$。如果$L = Re$满足$e^2 = e$，那么$e \in L^2 = 0$，于是$L = 0$，这是错的。

## 准则

::: theorem thm:artw-no-nilpotent (用幂零理想判定半单环)
一个左阿廷环，若除$0$外没有幂零左理想，则是半单的。所以一个左阿廷环是半单的，当且仅当它没有非零幂零左理想。
:::

::: proof
设$R$是左阿廷的，且没有非零幂零左理想。每个极小左理想$L$都满足$L^2 \neq 0$，否则$L$是幂零的。设$\mathcal{J}$是对某些左理想$J$成立的集合，
$$ R = L_1 \oplus \dots \oplus L_m \oplus J $$
对于某些最小左理想$L_1, \dots, L_m$，有$m \geq 0$。它包含$R$，因此具有一个最小元素$J$（@def:flen-artinian-module）。

假设$J \neq 0$。则$J$包含极小左理想$L$，即$J$内非零左理想的极小元。由@lem:artw-brauer得$L = Re$且$e^2 = e$。设$J' = J \cap R(1 - e)$。每个$x \in J$都可写成$x = xe + x(1 - e)$。这里$xe \in L \subseteq J$，所以$x(1 - e) \in J'$。若$y = re = s(1 - e)$属于$L \cap J'$，则$y = ye = s(1 - e)e = 0$。因此$J = L \oplus J'$且
$$ R = L_1 \oplus \dots \oplus L_m \oplus L \oplus J' . $$
于是$J' \in \mathcal{J}$，且因$L \neq 0$有$J' \subsetneq J$。这与$J$的选取矛盾。所以$J = 0$，且$R$是极小左理想的直和，这些极小左理想是单左模。因此$R$是半单的。第二个论断补上了上面已证的逆命题。
:::

::: lean thm:artw-no-nilpotent
:::

在任意环中，左理想版本和双边理想版本一致。如果$L$是满足$L^m = 0$的幂零左理想，那么$LR$是双边理想，且因$RL \subseteq L$有$(LR)^m \subseteq L^m R = 0$。因此对有限维代数，@thm:artw-no-nilpotent就是韦德伯恩条件。没有阿廷条件时定理不成立：$\mathbb{Z}$除$0$外没有幂零理想，但它不是半单的。第12章研究阿廷环的最大幂零理想，即雅各布森根。

该定理也给出了马斯克定理的逆命题。设$G$是有限群，$k$是域，且$\operatorname{char} k$整除$|G|$，$s = \sum_{g \in G} g \in k[G]$。则对每个$h \in G$有$hs = sh = s$，所以$ks$是双边理想。又有$s^2 = \sum_{h} hs = |G| \, s = 0$。因此$ks$是非零幂零理想，$k[G]$不是半单的。例如$\mathbb{F}_2[S_3]$和$\mathbb{F}_3[S_3]$不是半单的，而由马斯克定理，$\mathbb{F}_5[S_3]$是半单的。当$G = C_2$且$k = \mathbb{F}_2$时，$ks$是@prop:ssm-f2-c2中的直线$L = \{0, 1 + g\}$。

::: check chk:artw-nilpotent
1. 找出$\mathbb{Z}/12$的一个非零幂零理想。$\mathbb{Z}/30$是半单的吗？
2. 在$M_2(\mathbb{Q})$中，设$L$是第一列为$0$的矩阵，且$a = E_{12} + 3E_{22}$。$La = L$吗？求$e \in L$，使$ea = a$。
3. $\mathbb{Q}[x]$是否是半单的？它是否有非零幂零理想？
:::
