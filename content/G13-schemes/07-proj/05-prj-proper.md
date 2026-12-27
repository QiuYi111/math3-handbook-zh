---
title: 射影空间是紧合
---

## 动点法的证明

::: theorem thm:prj-space-proper (射影空间是紧合) {lean="none: Mathlib has no projective space over a scheme"}
设$S$为概形，$n \ge 0$。态射$\mathbb{P}^n_S \to S$是紧合的。
:::

::: proof
这是@ex:vlc-projective-space的论点。在那处，我们可以假设$S = \operatorname{Spec}\mathbb{Z}$，且该态射是有限型的。它满足@prop:prj-separated。由@thm:vlc-proper可知，必须将$\mathbb{P}^n_{\mathbb{Z}}$中的点$(a_0 : \dots : a_n)$从赋值环$R$的分式域中扩展到恰好一个点，其值在$R$中。至多存在一个，因为该态射是分离的。

设$a_i$是一个取值最小的元素。那么$a_i \ne 0$，且所有$b_j = a_j/a_i$都落在$R$中。由于$b_i = 1$，向量$b$是本原的。映射$[b]$把给定的点延拓到@lem:schm-vector-map上。
:::

这是@sec:prj-opening的规则，现在适用于所有赋值环（@fig:prj-proper）。当$\mathbb{A}^n$时，点$(a_1, \dots, a_n)$是固定的，我们不能作除法，且含有$v(a_i) < 0$的元素没有极限。

::: figure fig:prj-proper {fig=g13-prj-proper width=0.95}
点$(2/3 : 5/7 : 6)$在$\mathbb{Z}_{(3)}$上的提升。条形图表示各元素的$3$-进值$-1$、$0$和$1$。除以取值最小的元素，所有条形图都向上移动$1$。此时没有负值，且有一个元素是单位元。
:::

## 消去法证明

第二种证明不使用赋值环。它直接证明闭集的像是闭集，并把它计算出来。其思想是：在域上，齐次方程组在$\mathbb{P}^n$中没有公共零点，当且仅当这些方程生成了某个次数的所有齐次式。这是一个关于矩阵秩的命题。

设$A$是一个环，$S_\bullet = A[x_0, \dots, x_n]$，$I$是一个齐次理想。对$m \ge 0$，令$N_m$为次数为$m$的单项式的个数，于是$S_m$是秩为$N_m$的自由$A$-模。选取$I$的一组齐次生成元$F_\lambda$，可以是有限多个，也可以是无限多个。次数为$m$的乘积$x^\alpha F_\lambda$与单项式$x^\alpha$生成$A$-模$I \cap S_m$。它们的系数是矩阵$M_m$的各列，该矩阵有$N_m$行。设$J_m \subseteq A$是由$M_m$的所有大小为$N_m$的子式生成的理想。

::: theorem thm:prj-elimination (闭集的像) {lean="none: the proof is long and is left to a later pass"}
设$\pi : \mathbb{P}^n_A \to \operatorname{Spec} A$为投影。$V_+(I)$的像为闭集，且
$$ \pi(V_+(I)) = V\Big( \sum_m J_m \Big) = V(I^{\mathrm{sat}} \cap A) . $$ {#eq:prj-image}
:::

::: proof
设$\mathfrak{p}$是$A$中的一个素理想，且$\kappa = \kappa(\mathfrak{p})$。由@prop:prj-base-change知，$V_+(I)$在$\mathfrak{p}$上的纤维是$\operatorname{Proj} T_\bullet$，其中$T_\bullet = (S_\bullet/I) \otimes_A \kappa$。该纤维为空，当且仅当每个$x_i$在$T_\bullet$中都是幂零的（即@lem:prj-radical，其中$I = 0$）。由于$x_i$只有有限多个且生成$T_\bullet$，这意味着对某个$m$有$T_m = 0$。

*余子式。* 我们有 $T_m = \kappa^{N_m}/(\text{columns of } M_m)$。所以 $T_m = 0$ 当且仅当 $M_m$ 在 $\kappa$ 上的秩为 $N_m$，即当某个大小为 $N_m$ 的余子式不在 $\mathfrak{p}$ 中时成立。因此 $\mathfrak{p}$ 在像中当且仅当所有 $J_m$ 都包含于 $\mathfrak{p}$。

*消元子.* 设 $Q_m = S_m/(I \cap S_m)$，是一个有限生成的 $A$-模，其消元子为 $\mathfrak{c}_m \subseteq A$。由纳卡雅马引理可知，$T_m = Q_m \otimes_A \kappa$等于 $0$当且仅当 $(Q_m)_{\mathfrak{p}} = 0$。由于 $Q_m$是有限生成的，这等价于某个 $c \in A \setminus \mathfrak{p}$使 $Q_m$为零，即当且仅当 $\mathfrak{c}_m \not\subseteq \mathfrak{p}$。$x_i$生成 $Q_{m + 1}$来自 $Q_m$，因此 $\mathfrak{c}_m \subseteq \mathfrak{c}_{m + 1}$成立。这些理想之并集包含所有满足 $c \in A$且对某个 $m$有 $c\,S_m \subseteq I$的元素。这等于 $I^{\mathrm{sat}} \cap A$，因为 $S_m$生成 $S_+^m$。所以像集是 $V(I^{\mathrm{sat}} \cap A)$。
:::

*@thm:prj-space-proper的第二种证明。* 这个态射是分离的且有限型的，如前所述。设$S' \to S$是一个态射，$Z$是$\mathbb{P}^n_{S'}$的一个闭子集。$S'$的子集是闭的，当且仅当它与一个仿射开覆盖的每一成员$\operatorname{Spec} A$的交集都是闭的。在$\operatorname{Spec} A$上，集合$Z$的形式为$V_+(I)$，其像由@thm:prj-elimination可知是闭的。因此，该态射是普遍闭的。$\square$

理想$I^{\mathrm{sat}} \cap A$比点集说得更多。元素$c \in A$在闭子概形$\operatorname{Proj} S_\bullet/I$上的值为$0$，当且仅当它满足$c/1 \in I_{(i)}$，对所有$i$都成立；也就是当$c \in I^{\mathrm{sat}}$成立时（@eq:prj-sat-test）。所以它就是概形论像的理想（@prop:fpr-image）。对簇而言，借助矩阵的证明见@thm:mrat-complete。

::: example ex:prj-image (两张图片)
1. 令$A = k[a, b, c, d]$和$I = (ax + by, cx + dy)$在$A[x, y]$中成立。对于$m = 1$，矩阵$M_1$是$2 \times 2$，且$J_1$由$ad - bc$生成。若$ad - bc$在域$\kappa(\mathfrak{p})$中是$0$，则两个形式在$\mathbb{P}^1$中有公共零点。因此像为$V(ad - bc)$，即无逆的矩阵。
2. 设$A = \mathbb{Z}$和$I = (x^2 + y^2, x - 3y)$。在度数$2$时，各项的乘积为$x^2 + y^2$、$x^2 - 3xy$和$xy - 3y^2$，且
$$ \det \begin{pmatrix} 1 & 1 & 0 \\ 0 & -3 & 1 \\ 1 & 0 & -3 \end{pmatrix} = 9 + 1 = 10 . $$ {#eq:prj-determinant}
所以像包含于$\{ (2), (5) \}$中。在两个素数处，$(3 : 1)$都是零点，因为$3^2 + 1 = 10$。在仿射线上，闭子概形$3u = 1$在$\mathbb{Z}$上的像是$\operatorname{Spec}\mathbb{Z} \setminus \{ (3) \}$，它不是闭的。它在$\mathbb{P}^1$中的闭包有一个位于无穷远处、在$3$上的点。
:::

::: check chk:prj-proper
1. 将点$(4 : 6 : 10)$提升到$\mathbb{Z}_{(2)}$上，再提升到$\mathbb{Z}_{(3)}$上。是否存在一个向量能同时完成这两个提升？
2. 设 $I = (tx, y) \subseteq k[t][x, y]$。求 $J_1$、$I^{\mathrm{sat}} \cap k[t]$以及 $V_+(I)$的像。
3. 为什么模 $S_m/(I \cap S_m)$ 是有限生成的，即使 $I$ 不是？
4. 设$I = (ax^2 + bxy + cy^2, 2ax + by, bx + 2cy)$定义在$\mathbb{Z}[a, b, c]$上。对于$\operatorname{Spec}\mathbb{Z}[a, b, c]$中的哪些点，$V_+(I)$的纤维不是空的？分别考察剩余特征$2$。
:::
