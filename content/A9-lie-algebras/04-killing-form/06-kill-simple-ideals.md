---
title: 简单理想
---

李代数如果不是阿贝尔的，且除$0$和它自身外没有其他理想，就称为单李代数（@def:lalg-simple）。每个单代数都是半单的（@ex:nsol-semisimple-examples）。我们保留$k \subseteq \mathbb{C}$。

## 分离一个理想

::: lemma lem:kill-split (一个理想及其正交空间)
设$L$是半单李代数，$I$是$L$的理想。关于Killing型，有$L = I \oplus I^{\perp}$，且$[I, I^{\perp}] = 0$。$I$的每个理想都是$L$的理想，而$I$和$I^{\perp}$都或是$0$，或是半单的。
:::

::: proof
由@prop:kill-perp-ideal可知，$I^{\perp}$是理想，$J = I \cap I^{\perp}$也是理想。对于$x, y \in J$，有$\kappa(x, y) = 0$，因为$x \in I^{\perp}$和$y \in I$。由@prop:kill-ideal-restriction可知$\kappa_J = 0$，因此$J$可由@cor:kill-solvable-killing求解。由于$\operatorname{Rad} L = 0$，故有$J = 0$。形式$\kappa$由@thm:kill-cartan-semisimple可知是非退化的，所以$\dim I + \dim I^{\perp} = \dim L$（@exr:form-perp-dim）。因此$L = I \oplus I^{\perp}$成立。此外，$[I, I^{\perp}] \subseteq I \cap I^{\perp} = 0$也成立。

设$U$是$I$的理想。则$[L, U] \subseteq [I, U] + [I^{\perp}, U] \subseteq U$，因为$[I^{\perp}, U] \subseteq [I^{\perp}, I] = 0$。所以$U$是$L$的理想。特别地，$I$的阿贝尔理想是$L$的阿贝尔理想，因而是$0$。由@prop:nsol-no-abelian，$I$是$0$或半单的。对$I^{\perp}$同样成立，因为$(I^{\perp})^{\perp} = I$（@exr:form-perp-dim）。
:::

::: lean lem:kill-split
:::

::: theorem thm:kill-simple-ideals (半单代数的简单理想)
设$L$是定义在$k \subseteq \mathbb{C}$上的半单李代数。则存在$L$的理想$L_1, \dots, L_m$，每个理想都是一个单李代数，且
$$ L = L_1 \oplus \dots \oplus L_m . $$
$L$的每个单理想都是$L_i$之一。对$i \neq j$，有$[L_i, L_j] = 0$和$\kappa(L_i, L_j) = 0$。
:::

::: proof
*存在性。* 我们对$\dim L$作归纳。设$L_1$是$L$中维数最小的非零理想。由@lem:kill-split，$L_1$的每个理想都是$L$的理想，所以$L_1$除$0$和$L_1$外没有其他理想。它不是阿贝尔的，因为$L$没有非零阿贝尔理想。所以$L_1$是单的。若$L_1 = L$，则已证完。否则$L = L_1 \oplus L_1^{\perp}$，其中$L_1^{\perp}$是半单的，且维数更小。由归纳假设，$L_1^{\perp} = L_2 \oplus \dots \oplus L_m$，其中$L_i$是$L_1^{\perp}$的单理想。由@lem:kill-split，它们是$L$的理想（对理想$L_1^{\perp}$）。

*唯一性。* 设$S$是$L$的单理想。则$[S, L]$是$L$的理想，且包含在$S$中，并且包含$[S, S] \neq 0$。所以$[S, L] = S$。现在$[S, L] = [S, L_1] + \dots + [S, L_m]$，所以对某个$i$，有$[S, L_i] \neq 0$。理想$S \cap L_i$包含$[S, L_i]$，所以它不是$0$。它既是$S$的理想，也是$L_i$的理想，而二者都是单的。所以$S = S \cap L_i = L_i$。

*最后一个结论。* 对$i \neq j$，$[L_i, L_j] \subseteq L_i \cap L_j = 0$。所以对$x \in L_i$和$y \in L_j$，映射$\operatorname{ad} y$把$L$映入$L_j$，而$\operatorname{ad} x$把$L_j$映到$0$。因此$\operatorname{ad} x \operatorname{ad} y = 0$，且$\kappa(x, y) = 0$。
:::

::: lean thm:kill-simple-ideals
:::

反过来，设$L = L_1 \oplus \dots \oplus L_m$，其中$m \ge 1$，且$L_i$是单理想。正如证明最后一部分那样，对$i \neq j$，有$\kappa(L_i, L_j) = 0$。在$L_i$上，$\kappa$是$L_i$的Killing型，它是非退化的。所以$\kappa$是非退化的，且$L$是半单的。

## 所有理想与所有商代数

::: corollary cor:kill-ideals (理想、导出代数与商代数) {lean="none: needs Cartan's criterion for ideals and quotients, which Mathlib does not have"}
设$L = L_1 \oplus \dots \oplus L_m$是半单的，其单理想为$L_i$。

1. $L$的每个理想都是它所包含的$L_i$之和。因此$L$恰有$2^m$个理想。
2. $L = [L, L]$.
3. 对每个理想$I \neq L$，商代数$L/I$是半单的，且同构于$I^{\perp}$。
:::

::: proof
对第1部分，由@lem:kill-split，理想$I$是$0$或半单的。若它是半单的，则由@thm:kill-simple-ideals，它是其单理想的直和。由@lem:kill-split，这些单理想是$L$的理想，所以每个都是$L_i$之一。因此$I$是它所包含的$L_i$之和。每个这样的和都是理想。不同$\{1, \dots, m\}$子集给出不同的和，因为$L_i$的和是直和。

第二部分中，$[L_i, L_i]$是简单代数$L_i$的一个非零理想，因此$[L_i, L_i] = L_i$。所以$[L, L]$包含每一个$L_i$。

对第3部分，由@lem:kill-split，$L = I \oplus I^{\perp}$，所以商映射$L \to L/I$限制为双射同态$I^{\perp} \to L/I$。由于$I \neq L$，$I^{\perp} \neq 0$，并且它是半单的。
:::

第2部分的逆命题不成立：由@exr:kill-affine得到的代数$L$满足$[L, L] = L$，但它不是半单的。

::: example ex:kill-so4 ($\mathfrak{so}_4$的两个理想)
设$k = \mathbb{C}$。对$a \neq b$，令$M_{ab} = E_{ba} - E_{ab}$属于$\mathfrak{so}_4$，并且
$$ P_1 = M_{23}, \quad P_2 = M_{31}, \quad P_3 = M_{12}, \qquad Q_1 = M_{14}, \quad Q_2 = M_{24}, \quad Q_3 = M_{34} . $$
当$(i, j, l)$等于$(1, 2, 3)$，$(2, 3, 1)$或$(3, 1, 2)$时，矩阵相乘得到
$$ [P_i, P_j] = P_l, \qquad [P_i, Q_j] = [Q_i, P_j] = Q_l, \qquad [Q_i, Q_j] = P_l, \qquad [P_i, Q_i] = 0 . $$
令$X_i = \tfrac12(P_i + Q_i)$。则$[P_i, X_j] = \tfrac12(P_l + Q_l) = X_l$和$[Q_i, X_j] = \tfrac12(Q_l + P_l) = X_l$。同理$[P_j, X_i] = [Q_j, X_i] = -X_l$。又$[P_i, X_i] = [Q_i, X_i] = 0$。所以$X_1, X_2, X_3$的张成空间$I$是理想，且有$[X_1, X_2] = X_3$，$[X_2, X_3] = X_1$，$[X_3, X_1] = X_2$。这是$\mathfrak{so}_3$的乘法表，在$\mathbb{C}$上它就是$\mathfrak{sl}_2$（见@prop:lalg-so4，在@ex:kill-same-complexification中也再次出现）。

正交补空间给出了另一个理想，无须猜测。由@prop:kill-classical，$\kappa = 2\operatorname{tr}(xy)$，六个矩阵$P_i$、$Q_i$两两正交，各自满足$\kappa = -4$。对$x = \sum_i (p_iP_i + q_iQ_i)$，得到$\kappa(x, X_i) = -2(p_i + q_i)$。所以$x \in I^{\perp}$当且仅当对所有$i$有$q_i = -p_i$，而$I^{\perp}$是$Y_i = \tfrac12(P_i - Q_i)$的张成空间（@fig:kill-simple-ideals）。上面的括号给出$[Y_1, Y_2] = \tfrac14(P_3 - Q_3 - Q_3 + P_3) = Y_3$，循环情形同理。所以$I^{\perp}$是$\mathfrak{sl}_2$的又一个副本，并且
$$ \mathfrak{so}_4 = I \oplus I^{\perp} \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2 . $$
由@cor:kill-ideals可知，$\mathfrak{so}_4$的理想是$0$、$I$、$I^{\perp}$和$\mathfrak{so}_4$。
:::

::: figure fig:kill-simple-ideals {fig=a9-kill-simple-ideals width=0.9}
$\kappa$在$\mathfrak{so}_4$上关于基$X_1, X_2, X_3, Y_1, Y_2, Y_3$的矩阵。它是对角矩阵，六个对角元为$-2$。两个阴影的$3 \times 3$块是理想$I$和$I^{\perp}$，是$\mathfrak{sl}_2$的两个副本。右侧是$2X_1$和$2Y_1$的矩阵。
:::

代数$\mathfrak{gl}_n$不是半单的，但它也能分裂。在特征$0$下，$\mathfrak{gl}_n = \mathfrak{sl}_n \oplus kI$，是两个理想之和。第二个是$\kappa$的中心，也是它的根基。

::: check chk:kill-simple-ideals
1. 半单代数$L$的维数为$6$，有一个维数为$3$的理想。它有多少个单理想？有多少个理想？利用这一事实：半单代数的维数不能是$1$或$2$。
2. 证明：半单代数$L$若其每个非零理想都是$L$，则是单的。
3. 设$\varphi \colon L \to K$是从单李代数$L$到可解李代数$K$的李代数同态。证明$\varphi = 0$。
:::
