---
title: 态射的性质
---

## 关于一个性质的三个问题

设$f : X \to S$是态射。对开集$V \subseteq S$，把$f$的限制记作$f^{-1}(V) \to V$。它是$f$到$V$的基变换（@lem:fpr-open）。设$\mathbf{P}$是态射的一个性质。我们问三个问题。

1. $\mathbf{P}$在目标上是局部的吗？这意味着：对于每一个开覆盖$S = \bigcup_i V_i$，态射$f$具有$\mathbf{P}$当且仅当所有$f^{-1}(V_i) \to V_i$都具有$\mathbf{P}$。
2. $\mathbf{P}$是否被保持在复合运算中？如果$f : X \to Y$和$g : Y \to S$具有$\mathbf{P}$，那么$g \circ f$必须具有$\mathbf{P}$。
3. $\mathbf{P}$在基变换下是否保持，如同@sec:fpr-base-change？

@fig:mph-permanence展示了最后两个问题。

::: figure fig:mph-permanence {fig=g13-mph-permanence width=0.95}
第2和第3题以图示呈现。左图：两个具有性质$\mathbf{P}$的态射及其复合。右图：一个具有性质$\mathbf{P}$的态射，以及它对$S'$的底变换。虚线箭头也必须具有性质$\mathbf{P}$。
:::

“满射”这一性质对三个问题的回答都是肯定的（第三个问题见@exr:fpr-surjective）。“单射”这一性质在目标上是局部的，并且在复合下保持，但不在基变换下保持（@exr:fpr-universally-injective）。

如果一个性质在复合和基变换下保持不变，那么它也在积中保持不变：当$X \to X'$和$Y \to Y'$具有该性质时，$X \times_S Y \to X' \times_S Y'$（@exr:fpr-pasting）也具有该性质。

## 由一个仿射覆盖到所有仿射开集

$f : X \to Y$的许多性质是针对$f^{-1}(V)$在$Y$的所有仿射开集$V$上的条件。我们希望在一个仿射覆盖上检验这些性质。对于环来说，这是@lem:schm-communication。同样的论证也适用于对开集的条件。

::: lemma lem:mph-communication (关于目标的传递) {lean="none: the proof is long and is left to a later pass"}
设$Y$为一个方案，$\mathbf{Q}$是$Y$的仿射开集上的一个条件，且具有两个性质。

1. *向下。* 如果$V$满足$\mathbf{Q}$，那么$V_a$满足$\mathbf{Q}$对每一个$a \in \mathcal{O}_Y(V)$都成立。
2. *向上。* 让 $a_1, \dots, a_n$ 生成理想 $\mathcal{O}_Y(V)$。如果所有 $V_{a_i}$ 满足 $\mathbf{Q}$，则 $V$ 满足 $\mathbf{Q}$。

如果$Y$有一个由满足$\mathbf{Q}$的仿射开集$V_i$构成的覆盖，那么$Y$的每个仿射开集都满足$\mathbf{Q}$。
:::

::: proof
设$V$是仿射的，且$y \in V$。选取$i$，使$y \in V_i$。由@prop:schm-basis的第3部分，存在一个包含$y$的开集$W$，它既是$V$的基本开集，也是$V_i$的基本开集。由$V_i$的“向下”性质，$W$满足$\mathbf{Q}$。所以$V$被满足$\mathbf{Q}$的基本开集$V_a$覆盖。其中有限多个覆盖$V$，它们的函数$a$生成理想$\mathcal{O}_Y(V)$。现在使用“向上”性质。
:::

## 拟紧致与拟分离态射

::: definition def:mph-quasi-compact (拟紧态射)
一个态射$f : X \to Y$称为**拟紧态射**，如果对$Y$的每个仿射开集$V$，$f^{-1}(V)$都是拟紧的。它称为*拟分离态射*，如果每个$f^{-1}(V)$都是拟分离方案（@def:schm-qcqs）。
:::

::: lean def:mph-quasi-compact
:::

这是@prop:fpr-image所必需的条件。如果$X$是诺特方案，那么$X$的每一个子集都是准紧的，因此从$X$出发的每一个态射都是准紧且准分离的。所以，这些条件仅在非诺特世界或无限并的情况下可能失效。

::: example ex:mph-quasi-compact (两个不是准紧的态射)
1. 设$X$是无穷多个$\operatorname{Spec} k$的无交并。则$X \to \operatorname{Spec} k$不是拟紧的。它是拟分离的，因为$X$的拟紧开子集是有限的。
2. 设$Y = \operatorname{Spec} k[x_1, x_2, \dots]$有无穷多个变量，设$U$为某些$x_i$不为 0 的点构成的开集。包含映射$U \to Y$不是拟紧的。$Y$的原像是$U$，且任何有限个集合$D(x_i)$都不能覆盖$U$：满足$x_{n + 1} = 1$且其余坐标全为$0$的点不在$D(x_1) \cup \dots \cup D(x_n)$中。
:::

## 仿射态射

::: definition def:mph-affine (仿射态射)
一个态射$f : X \to Y$是**仿射态射**，当且仅当对$Y$的每一个仿射开集$V$，$f^{-1}(V)$都是仿射的。
:::

::: lean def:mph-affine
:::

每个态射$\operatorname{Spec} B \to \operatorname{Spec} A$都是仿射的，因为仿射开集$V$的原像是仿射方案$\operatorname{Spec} B \times_{\operatorname{Spec} A} V$（@lem:fpr-affine）。闭浸入是仿射的，由@cor:fpr-closed-pieces可知。投影$\mathbb{A}^n_S \to S$是仿射的。

将不含原点的平面包含到平面上，并非仿射映射。整个平面的原像就是不含原点的平面，它本身也不是仿射的（@prop:aff-punctured）。

::: theorem thm:mph-affine-local (一个仿射覆盖已足够) {lean="none: the proof is long and is left to a later pass"}
设$f : X \to Y$是一个态射，$Y = \bigcup_i V_i$是仿射开集的覆盖。

1. 如果所有$f^{-1}(V_i)$都是准紧的，则$f$是准紧的。如果所有$f^{-1}(V_i)$都是准分离的，则$f$是准分离的。
2. 如果所有$f^{-1}(V_i)$都是仿射的，则$f$是仿射的。
:::

::: proof
我们检验@lem:mph-communication的两个条件。设$V = \operatorname{Spec} A$是$Y$的仿射开集，设$W = f^{-1}(V)$，再对$a \in A$设$a' = f^\flat(a) \in \Gamma(W, \mathcal{O}_X)$。由@eq:aff-preimage得$f^{-1}(V_a) = W_{a'}$。若$U$是$W$的仿射开集，则$U \cap W_{a'}$是$U$的基本开集。所以它是仿射的，特别是拟紧的。

*准紧致的*。如果$W$是有限个仿射开集$U_j$的有限并，则$W_{a'}$是有限个仿射集$U_j \cap W_{a'}$的有限并。这是“下”性质。如果$V$是$V_{a_1}, \dots, V_{a_n}$的并，则$W$是有限个集合$W_{a_i'}$的有限并。这是“上”性质。

*拟分离。* 拟分离方案的开子方案是拟分离的。这是“向下”。对于“向上”，设$W$是拟分离集合$W_i = W_{a_i'}$的并，其中$i = 1, \dots, n$。设$U$和$U'$是$W$的拟紧开集。它们各自都是有限个仿射开集的并，所以可以取$U$和$U'$为仿射开集。于是$U \cap W_i$和$U' \cap W_i$是$W_i$的拟紧开集，所以$U \cap U' \cap W_i$是拟紧的。集合$U \cap U'$是这些$n$个集合的并。

*仿射。* 若$W = \operatorname{Spec} B$，则$W_{a'} = \operatorname{Spec} B_{a'}$。这是“向下”。对于“向上”，设$a_1, \dots, a_n$生成理想$A$，并设所有$W_{a_i'}$都是仿射的。由$1 = \sum_i c_i a_i$在$A$中得到$1 = \sum_i c_i' a_i'$在$\Gamma(W, \mathcal{O}_X)$中。所以函数$a_i'$生成理想$\Gamma(W, \mathcal{O}_X)$，且集合$W_{a_i'}$是仿射的。由@thm:schm-affine-criterion，方案$W$是仿射的。
:::

所以这三个性质在目标上是局部的。要验证这一点，设$Y = \bigcup_i V_i$是任一开覆盖，使所有$f^{-1}(V_i) \to V_i$都具有该性质。位于某个$V_i$中的仿射开集覆盖$Y$，定理即可适用。

::: proposition prop:mph-permanence (组合与基变换)
拟紧、拟分离和仿射这三条性质在复合下和在基变换下保持不变。
:::

::: proof
*复合。* 设$f : X \to Y$和$g : Y \to S$是态射，$V \subseteq S$是仿射开集。若$f$和$g$是仿射的，则$g^{-1}(V)$和$f^{-1}(g^{-1}(V))$也是仿射的。若$f$和$g$是拟紧的，则$g^{-1}(V)$是有限个仿射开集$V_j$的并。所以$f^{-1}(g^{-1}(V))$是有限个拟紧集$f^{-1}(V_j)$的并。对于拟分离态射，@exr:mph-quasi-compact-base-change的第2部分处理复合与基变换。

*基变换。* 设$X \to S$具有该性质，设$S' \to S$是态射。用仿射开集$T_i$覆盖$S'$，使它们的像落在$S$的仿射开集$V_i$中。$T_i$在$X_{S'}$中的原像是$X_i \times_{V_i} T_i$，其中$X_i$是$V_i$在$X$中的原像。由@thm:mph-affine-local，只需考察一个$i$。于是设$S = \operatorname{Spec} A$和$S' = \operatorname{Spec} A'$。若$X = \operatorname{Spec} B$，则$X_{S'} = \operatorname{Spec}(B \otimes_A A')$是仿射的。拟紧的情形是@exr:mph-quasi-compact-base-change的第1部分。
:::

::: lean prop:mph-permanence
:::

::: check chk:mph-permanence
1. 证明“单射”在复合下保持，并且在目标上是局部的。“纤维都是有限集”在复合下保持吗？
2. 投影 $\mathbb{P}^1_{\mathbb{Z}} \to \operatorname{Spec}\mathbb{Z}$ 是一个仿射态射吗？它是准紧的吗？
3. 设$f : X \to Y$是仿射态射。证明：若$Y$是拟紧的，则$X$是拟紧的。
4. 具有两个原点的直线到直线的态射在两部分上都是恒等映射。这个态射是仿射的吗？使用@thm:mph-affine-local。
:::
