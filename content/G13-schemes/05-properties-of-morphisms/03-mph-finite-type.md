---
title: 有限型
---

## 有限个生成元，有限个关系

环$\mathbb{Z}[1/2]$由$\mathbb{Z}$上的一个元素生成，而$\mathbb{Q}$不能由有限个元素生成。设$A$是环。一个$A$-代数$B$称为*有限生成的*，或*有限型的*，如果存在$A$-代数满射$A[x_1, \dots, x_n] \to B$。如果存在这样的满射，且其核是有限生成理想，则称它*有限呈现的*。于是$B \cong A[x_1, \dots, x_n]/(f_1, \dots, f_r)$，即用有限个符号就能写出的环。

对于诺特环$A$，这两个概念一致，因为$A[x_1, \dots, x_n]$是诺特环。一般情形下二者不同。设$A = k[x_1, x_2, \dots]$和$B = A/(x_1, x_2, \dots) = k$。则$B$不能由任何元素生成，但$A \to B$的核不是有限生成的。换一种生成元能使其核有限生成吗？下一个命题说明不能。

::: proposition prop:mph-presentation (生成元的选取无关紧要) {lean="none: the proof is long and is left to a later pass"}
设$B$是$A$-代数，且是有限呈现的，设$\varphi : A[y_1, \dots, y_m] \to B$是$A$-代数的任一满射。则$\ker\varphi$是有限生成理想。
:::

::: proof
设 $B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$，记 $\bar{x}_i$为 $x_i$类。选取多项式 $P_i \in A[y_1, \dots, y_m]$，满足 $\varphi(P_i) = \bar{x}_i$，以及 $Q_j \in A[x_1, \dots, x_n]$，满足 $Q_j(\bar{x}) = \varphi(y_j)$。设 $J'$为 $A[y_1, \dots, y_m]$中由有限多个元素生成的理想。
$$ f_l(P_1, \dots, P_n) , \qquad y_j - Q_j(P_1, \dots, P_n) . $$ {#eq:mph-presentation}
然后$\varphi$将它们映射到$f_l(\bar{x}) = 0$和$\varphi(y_j) - Q_j(\bar{x}) = 0$。所以$J' \subseteq \ker\varphi$。

由第一类关系，$\bar{x}_i \mapsto P_i$定义了一个同态$\psi : B \to A[y_1, \dots, y_m]/J'$。复合映射$\psi \circ \varphi$将$y_j$映射到$Q_j(P_1, \dots, P_n)$，这正是由第二类关系所定义的$y_j$的类。因此$\psi \circ \varphi$是商映射。故$\ker\varphi$中的每一个元素都属于$J'$。
:::

::: lemma lem:mph-algebra-pieces (分段上的有限型) {lean="none: the proof is long and is left to a later pass"}
设$A \to B$是环同态。

1. 如果$B$是$A$上的有限型环，且$C$是$B$上的有限型环，则$C$是$A$上的有限型环。对于每一个$A \to A'$，环$B \otimes_A A'$是$A'$上的有限型环。环$A_a$是$A$上的有限型环。
2. 让$b_1, \dots, b_n$生成理想$B$。若所有$B_{b_i}$都是$A$上的有限型，那么$B$也是有限型。

两部分在将“有限型”替换为“有限呈现”时仍然成立。
:::

::: proof
1. 将$B$和$C$的生成元合并，也合并它们的关系。基变换具有相同的生成元和关系的像。且$A_a = A[x]/(ax - 1)$由@prop:lclz-away-quotient得出。
2. *有限型。* 写出 $1 = \sum_i c_i b_i$。环 $B_{b_i}$ 有有限多个生成元，我们可以取它们的形式为 $x/b_i^N$，其中 $x \in B$。令 $B'$ 为 $B$ 中由所有这些 $x$、$b_i$ 和 $c_i$ 生成的子代数。那么对每个 $i$，都有 $B'_{b_i} \to B_{b_i}$ 是同构，且 $b_i$ 生成理想 $B'$。因此，$B'$-模 $B/B'$ 在取倒数每个 $b_i$ 后变为 $0$，且 $B/B' = 0$。

   *有限呈现。* 由第一部分，存在一个满射 $\varphi : P = A[y_1, \dots, y_m] \to B$。设 $J$ 为其核，选取 $\beta_i, \gamma_i \in P$ 满足 $\varphi(\beta_i) = b_i$ 和 $\varphi(\gamma_i) = c_i$。则 $h = 1 - \sum_i \gamma_i\beta_i$ 属于 $J$。环 $P_{\beta_i}$ 是$m + 1$个变量的多项式环的商环。因此由 @prop:mph-presentation 知，映射 $P_{\beta_i} \to B_{b_i}$ 的核 $J_{\beta_i}$ 是有限生成的。设 $J' \subseteq J$ 由 $h$ 以及 $J$ 中有限多个生成整个 $J_{\beta_i}$ 的元素生成。在 $P/J'$ 中有 $\sum_i \gamma_i\beta_i = 1$。$P/J'$-模 $J/J'$ 在把每个 $\beta_i$ 取逆后变为 $0$。所以 $J = J'$。
:::

## 定义

::: definition def:mph-finite-type (有限型态射与有限呈现态射)
设 $f : X \to Y$ 是概形态射。若对所有仿射开集 $V \subseteq Y$ 和 $U \subseteq f^{-1}(V)$，$\mathcal{O}_X(U)$ 都是有限生成的 $\mathcal{O}_Y(V)$-代数，则称它 *局部有限型*。若它还是拟紧的，则称它为**有限型态射**。

若这些代数都是有限呈现的，则称它 *局部有限呈现*。若它还是拟紧且拟分离的，则称它为**有限呈现态射**。
:::

::: lean def:mph-finite-type
:::

::: proposition prop:mph-finite-type-test (一组覆盖就够了) {lean="none: the proof is long and is left to a later pass"}
设$Y = \bigcup_i V_i$为一个仿射开覆盖，对每个$i$，设$f^{-1}(V_i) = \bigcup_j U_{ij}$为一个仿射开覆盖。若每个$\mathcal{O}_X(U_{ij})$都是$\mathcal{O}_Y(V_i)$上的有限型的，则$f$是局部有限型的。对于有限呈现也成立。
:::

::: proof
设 $V \subseteq Y$ 和 $U \subseteq f^{-1}(V)$ 是仿射开集，且 $x \in U$。选取 $i$ 和 $j$，满足 $x \in U_{ij}$。由 @prop:schm-basis 的第 3 部分，存在包含 $f(x)$ 的开集 $V'$，它既是 $V$ 的基本开集，也是 $V_i$ 的基本开集。由同一命题，存在包含 $x$ 的开集 $W$，它既是 $U$ 的基本开集，也是 $U_{ij}$ 的基本开集。设 $U' = W \cap f^{-1}(V')$。$V'$ 在 $U$ 和 $U_{ij}$ 中的原像是一个基本开集，所以 $U'$ 同时是两者的基本开集。由 @lem:mph-algebra-pieces 的第 1 部分，$\mathcal{O}_X(U')$ 是 $\mathcal{O}_Y(V_i)$ 上的有限型。沿 $\mathcal{O}_Y(V_i) \to \mathcal{O}_Y(V')$ 作基变换不改变 $\mathcal{O}_X(U')$，因为 $V'$ 是 $V_i$ 的基本开集。所以 $\mathcal{O}_X(U')$ 是 $\mathcal{O}_Y(V')$ 上的有限型，从而是 $\mathcal{O}_Y(V)$ 上的有限型。有限多个集合 $U'$ 覆盖 $U$。现在用 @lem:mph-algebra-pieces 的第 2 部分。
:::

所以态射 $\operatorname{Spec} B \to \operatorname{Spec} A$ 是有限型的，当且仅当 $B$ 是有限生成的 $A$-代数。对于 $Y = \operatorname{Spec} k$，该命题说明：$k$-概形是 $k$ 上的有限型，当且仅当它是有限个仿射开集之并，且每个仿射开集上的 $k$-代数都是有限生成的。这正是 @sec:schm-varieties 中所说的意思。

::: proposition prop:mph-finite-type-permanence (有限型的规则)
1. “局部有限型”、“有限型”以及把“型”换成“呈现”后的相应概念，在目标上是局部的；它们在复合和基变换下保持不变。
2. 开浸入局部有限表示。闭浸入是有限型的。
3. 设 $f : X \to Y$ 和 $g : Y \to S$ 是态射。若 $g \circ f$ 是局部有限型的，则 $f$ 是局部有限型的。
4. 设 $Y$ 是局部诺特的，$f : X \to Y$ 是局部有限型的。则 $X$ 是局部诺特的，且 $f$ 是局部有限呈现的。若 $Y$ 是诺特的且 $f$ 是有限型的，则 $X$ 是诺特的。
:::

::: proof
1. 取仿射覆盖，并使用@prop:mph-finite-type-test、@lem:mph-algebra-pieces的第 1 部分及@prop:mph-permanence。对于到 $S'$ 的基变换，取 @thm:fpr-existence 的仿射开集 $U \times_V T$。
2. 对开浸入，仿射开集 $V$ 的原像由 $V$ 的基本开集 $V_a$ 覆盖，且 $\mathcal{O}_Y(V)_a = \mathcal{O}_Y(V)[x]/(ax - 1)$ 是有限呈现的。闭浸入在仿射部分上形如 $\operatorname{Spec} A/I \to \operatorname{Spec} A$，并且它是仿射的。
3. 取仿射开集 $W \subseteq S$、$V \subseteq g^{-1}(W)$ 和 $U \subseteq f^{-1}(V)$。若有限多个元素在 $\mathcal{O}_X(U)$ 上生成 $\mathcal{O}_S(W)$，则它们也在 $\mathcal{O}_Y(V)$ 上生成。
4. 一个诺特环上的有限生成代数是诺特的，并且具有有限呈现。如果$Y$是诺特的，则它可表示为有限个仿射开集的并$V_i$，且$f^{-1}(V_i)$是准紧的。因此$X$是若干个诺特环的谱的有限并。
:::

::: lean prop:mph-finite-type-permanence
:::

由第 3 和第 4 部分，诺特概形 $S$ 上有限型概形之间的每个 $S$-态射都是有限型的。

::: example ex:mph-finite-type (有限型且非)
1. $\mathbb{A}^n_S \to S$ 和 $\mathbb{P}^n_S \to S$ 是有限型的。所以对 $\mathbb{P}^n_S$ 的每个闭子概形 $Z$，态射 $Z \to S$ 都是有限型的。
2. $\operatorname{Spec}\mathbb{Z}[x]/(2x - 1) \to \operatorname{Spec}\mathbb{Z}$ 是有限型的，$\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ 不是。所以有限型概形 $X$（在 $\mathbb{Z}$ 上）的一般纤维在 $\mathbb{Q}$ 上是有限型的，但它只有在为空时才是 $\mathbb{Z}$ 上的有限型。一般纤维的闭点的剩余域包含 $\mathbb{Q}$，而作为环有限生成的域必为有限域（@prop:nlst-z-residue）。
3. 无限多个 $\operatorname{Spec} k$ 的不相交并是 $k$ 上的局部有限型概形，但不是有限型的。
:::

## Chevalley 定理

我们回到像的问题。在诺特空间 $X$ 中，可构造集是有限个局部闭集 $U \cap Z$ 的并。这是 @def:vdim-constructible，G7 对代数簇的空间给出了这个陈述。这类集合的有限并、有限交和补集仍是可构造的：$U \cap Z$ 的补集是 $(X \setminus U) \cup (X \setminus Z)$。

诺特概形之间的有限型态射把可构造集映为可构造集。这就是**Chevalley 像定理**。主要工具是一个关于代数的引理：在基的一个小开集上，有限型代数是一个多项式环的有限扩张。

::: lemma lem:mph-generic-structure (小开集上的结构) {lean="none: the proof is long and is left to a later pass"}
设 $A$ 是整环，其分式域为 $K$，设 $B$ 是有限型的 $A$-代数。

1. 若$B \otimes_A K = 0$，则存在一个非零$a \in A$，满足$B_a = 0$。
2. 若 $B \otimes_A K \ne 0$，则存在非零的 $a \in A$ 及元素 $t_1, \dots, t_e \in B_a$，它们在 $A_a$ 上代数无关，且 $B_a$ 是 $A_a[t_1, \dots, t_e]$ 上的有限代数。特别地，$\operatorname{Spec} B_a \to \operatorname{Spec} A_a$ 是满射。
:::

::: proof
$B$的一个元素在$B_K = B \otimes_A K$中映射到$0$当且仅当$A$中的非零元素将其“杀死”。若$B_K = 0$，则某个$a \ne 0$将其$1 \in B$“杀死”，且$B_a = 0$。这是第一部分。

设 $B_K \ne 0$。由 @prop:nlst-finite-field-normalization，存在 $t_1, \dots, t_e \in B_K$ 中的元素，它们在 $K$ 上代数无关，且 $B_K$ 在 $K[t_1, \dots, t_e]$ 上是有限的。我们可以把每个 $t_i$ 乘以 $A$ 中的一个非零元素。所以可设每个 $t_i$ 是 $B$ 中某个元素的像，并仍把它记作 $t_i$。设 $b_1, \dots, b_m$ 在 $A$ 上生成 $B$。每个 $b_j$ 满足 $K[t_1, \dots, t_e]$ 上一个首一方程，系数在 $B_K$ 中。其中只出现有限多个 $K$ 中的系数。所以存在非零的 $a \in A$，使这些系数都在 $A_a$ 中。再把 $a$ 乘以另一个非零元素后，方程在 $B_a$ 中成立，而不只是在 $B_K$ 中成立。所以 $B_a$ 由有限多个在 $A_a[t_1, \dots, t_e]$ 上整的元素生成，从而是有限的。$t_i$ 在 $A_a$ 上代数无关，因为它们在 $B_K$ 中于 $K$ 上代数无关。

*满射。* $A_a$ 的素理想 $\mathfrak{p}$ 是多项式环的素理想 $\mathfrak{p}A_a[t_1, \dots, t_e]$ 的收缩。由 @thm:intx-lying-over，这个素理想是 $B_a$ 中某个素理想的收缩。
:::

::: theorem thm:mph-chevalley (Chevalley 像定理)
设$Y$为诺特概形，$f : X \to Y$为有限型态射。若$C \subseteq X$是构造集，则$f(C)$在$Y$中也是构造集。特别地，$f(X)$是构造集。
:::

::: proof
*第一步：只需对仿射概形处理$f(X)$。* 集合$C$是集合$U \cap Z$的有限并。给每个$U \cap Z$赋予$U$的约化闭子概形结构（@prop:fpr-reduced）。概形$X$是诺特的，所以$U \cap Z \to X$是有限型态射。于是我们可以把$X$换成$U \cap Z$，并假设$C = X$。用有限多个仿射开集$V$覆盖$Y$，用有限多个仿射开集$U$覆盖每个$f^{-1}(V)$。在$V$中为构造集的$V$的子集，在$Y$中也是构造集。因此设$Y = \operatorname{Spec} A$，$X = \operatorname{Spec} B$。

*第二步：下降一步。* 设$Z$是$Y$的不可约闭子集。我们证明$Z$有一个非空开子集$W$，使得$W \subseteq f(X)$或$W \cap f(X) = \varnothing$成立。设$Z = V(\mathfrak{p})$，于是$A/\mathfrak{p}$是整环，且$f^{-1}(Z)$是$B/\mathfrak{p}B$的素理想之集。把@lem:mph-generic-structure应用于$A/\mathfrak{p}$上的代数$B/\mathfrak{p}B$。得到一个非零元$a \in A/\mathfrak{p}$。对于$W = D(a) \subseteq Z$，要么$W$中没有点在像中，要么所有点都在像中。

*步骤3. 约当归纳法.* 假设$f(X)$不可构造。在$Y$的所有闭集$Z$中，若$f(X) \cap Z$不可构造，则其中存在一个极小的集合，因为$Y$是诺特空间。空集是可构造的，所以$Z \ne \varnothing$。若$Z = Z_1 \cup Z_2$包含更小的闭集，则$f(X) \cap Z$是两个可构造集的并集。因此$Z$是不可约的。取$W$自步骤2。则
$$ f(X) \cap Z = \big( f(X) \cap W \big) \cup \big( f(X) \cap (Z \setminus W) \big) . $$ {#eq:mph-chevalley}
第一个集合是$W$或$\varnothing$。第二个是构造集，因为$Z \setminus W$是更小的闭集。所以$f(X) \cap Z$是构造集，矛盾。
:::

::: lean thm:mph-chevalley
:::

@fig:mph-chevalley的证明沿用@sec:mph-opening中映射的证明。

::: figure fig:mph-chevalley {fig=g13-mph-chevalley width=0.95}
$(x, y) \mapsto (x, xy)$的证明。每一步都考察剩下的闭集$Z$，并判定$Z$的一个开部分$W$上的情形。第一步：$Z$是平面，且$W = D(u)$在像中。第二步：$Z$是直线$u = 0$，且$W$不在像中，它是去掉原点的直线。第三步：$Z$是原点，它在像中。
:::

这些判定来自@lem:mph-generic-structure。首先，$k[x, y]_u = k[u, v]_u$，其中$e = 0$。然后，$v$消去$k[v]$上代数$k[x, y]/(x) = k[y]$的结构，因为它映入$xy = 0$。最后，$k[y]$在$k$上有$e = 1$。

该证明是构造性的，只是极小$Z$的选取除外。在@sec:mph-computing中，它成为一个算法。

::: corollary cor:mph-generic-image (一般点附近的像) {lean="none: the proof is long and is left to a later pass"}
设$Y$是不可约的诺特概形，其一般点为$\eta$，且设$f : X \to Y$为有限型。

1. 若一般纤维$X_\eta$非空，则$f(X)$包含$Y$的一个非空开集。
2. 若$X_\eta = \varnothing$，则存在$Y$的非空开集$V$，满足$f^{-1}(V) = \varnothing$。
:::

::: proof
设$C$是$Y$的构造集，且包含$\eta$。则存在开集$U$和闭集$Z$，使$\eta \in U \cap Z \subseteq C$。所以$Z = Y$，且$C$包含非空开集$U$。第一部分取$C = f(X)$，第二部分取$f(X)$的补集。
:::

一般纤维是单一域上的概形，却决定了某个开集上的情形。对$Y = \operatorname{Spec}\mathbb{Z}$来说，这意味着：整系数多项式方程组若在某个特征为$0$的域中有解，则对几乎所有$p$，在特征为$p$的域中都有解；若在特征为$0$的域中无解，则只有有限多个$p$使它有解。

::: pitfall pit:mph-not-finite-type (需要有限型)
对于$\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$，一般纤维非空，但像中不含任何非空开集。@cor:mph-generic-image的其他条件都成立。证明的哪一步不成立？在@lem:mph-generic-structure中，一个元素$a$必须消去所有生成元的分母，而这里有无穷多个生成元。
:::

该定理有一种不出现“诺特”的表述形式。有限呈现态射下构造集的像是构造集，其中构造集采用适当定义 [@grothendieck1964, 定理 1.8.4]。

::: check chk:mph-finite-type
1. 下列$\mathbb{Z}$-代数中哪些是有限型的：$\mathbb{Z}[1/10]$、$\mathbb{Z}_{(5)}$、$\mathbb{Z}[\sqrt{2}]$、$\mathbb{F}_2(t)$？
2. 第2部分中的包含$U \to Y$在@ex:mph-quasi-compact中是否局部有限呈现？它是否有限型？
3. 对态射$\operatorname{Spec}\mathbb{Z}[x]/(6x - 3) \to \operatorname{Spec}\mathbb{Z}$按照@thm:mph-chevalley的证明步骤进行。
4. 给出$\mathbb{A}^1_k$的一个既非开集也非闭集的构造集，或证明不存在。
:::
