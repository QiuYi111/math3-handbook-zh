---
title: 平展态射
---

## 茎上的定义

设$f : X \to S$是 schemes 之间的态射，且$x \in X$与$s = f(x)$。同态$f^\flat_x : \mathcal{O}_{S,s} \to \mathcal{O}_{X,x}$使每个$\mathcal{O}_X$-模在$x$处的局部化成为$\mathcal{O}_{S,s}$上的模。

::: definition def:flm-flat (平展态射)
若$\mathcal{F}_x$是$\mathcal{O}_{S,f(x)}$上的平坦模，则称$\mathcal{O}_X$-模的层$\mathcal{F}$在$x$处*关于$S$平坦*。若这对每个$x \in X$都成立，则称它*关于$S$平坦*。若$\mathcal{O}_X$关于$S$平坦，则称态射$f$是**平坦态射**。在这种情况下，也把纤维$X_s$（$s \in S$）称为$S$上的**平坦族**。
:::

::: lean def:flm-flat
:::

计算时我们需要仿射开集构成的环。

::: proposition prop:flm-affine (仿射检验) {lean="none: Mathlib has the statement only for the structure sheaf, not for a quasi-coherent sheaf"}
设$f : X \to S$是一个态射，$\mathcal{F}$是定义在$X$上的准相干层。下列条件等价。

1. $\mathcal{F}$对$S$是平坦的。
2. 对于所有仿射开集 $U \subseteq X$ 和 $V \subseteq S$，且满足 $f(U) \subseteq V$ 的情形，模 $\mathcal{F}(U)$ 关于 $\mathcal{O}_S(V)$ 是平的。
3. 存在仿射开集$U_i$覆盖$X$，以及仿射开集$V_i \supseteq f(U_i)$属于$S$，使得每个$\mathcal{F}(U_i)$都是$\mathcal{O}_S(V_i)$上的平坦的。
:::

::: proof
设$U = \operatorname{Spec} B$和$V = \operatorname{Spec} A$满足$f(U) \subseteq V$，且$M = \mathcal{F}(U)$。点$x \in U$是$B$的一个素$\mathfrak{q}$。它覆盖了$A$的一个素$\mathfrak{p}$，且$\mathcal{F}_x = M_{\mathfrak{q}}$。我们证明$M$对$A$平坦当且仅当对所有$\mathfrak{q}$，$M_{\mathfrak{q}}$对$A_{\mathfrak{p}}$平坦。这证明了命题，因为条件1仅涉及点。

设$N' \to N$是$A$-模的单同态，并设$K$是$N' \otimes_A M \to N \otimes_A M$的核。它是$B$-模的同态，所以$K$是$B$-模。局部化是正合的，所以$K_{\mathfrak{q}}$是
$$ N' \otimes_A M_{\mathfrak{q}} \to N \otimes_A M_{\mathfrak{q}} . $$ {#eq:flm-stalk-kernel}
$A \setminus \mathfrak{p}$的元素作用于$M_{\mathfrak{q}}$作为单位。因此@eq:flm-stalk-kernel也是映射$N'_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{q}} \to N_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{q}}$。

若所有$M_{\mathfrak{q}}$关于$A_{\mathfrak{p}}$是平坦的，则所有$K_{\mathfrak{q}}$都是$0$，因为$N'_{\mathfrak{p}} \to N_{\mathfrak{p}}$是单射。所以$K = 0$（@prop:lclz-exact-local），且$M$是平坦的。反之，设$M$关于$A$是平坦的，设$N' \to N$是$A_{\mathfrak{p}}$-模上的单射同态。则$N'_{\mathfrak{p}} = N'$且$N_{\mathfrak{p}} = N$。对于$N' \to N$作为$A$-模的同态，有$K = 0$，所以$K_{\mathfrak{q}} = 0$。因此$M_{\mathfrak{q}}$关于$A_{\mathfrak{p}}$是平坦的。
:::

对于$X = \operatorname{Spec} B$和$S = \operatorname{Spec} A$，态射是平展的，当且仅当$A \to B$是平展环同态（@def:flt-flat-hom）。因此，所有A7的例子都是此类例子。仿射空间$\mathbb{A}^n_S$和射影空间$\mathbb{P}^n_S$在$S$上是平展的，因为多项式环是自由的。指向域谱的每一个态射都是平展的。

## 组合与基变换

::: proposition prop:flm-permanence (组合与基变换)
1. 浸入态是平坦的。如果$f : X \to Y$在$x$处平坦，且$g : Y \to S$在$f(x)$处平坦，则$g \circ f$在$x$处平坦。
2. 设$X \to S$是一个态射，$\mathcal{F}$是定义在$X$上的准相干层，且在$S$上是平展的。对于每一个态射$T \to S$，$\mathcal{F}$在$X_T = X \times_S T$上的拉回是在$T$上平展的。特别地，若$X \to S$是平展的，则$X_T \to T$也是平展的。
:::

::: proof
1. 一个开嵌入在茎上给出同构。第二个结论是@prop:flt-base-change中第2部分在茎上的情形$\mathcal{O}_{S,g(f(x))} \to \mathcal{O}_{Y,f(x)} \to \mathcal{O}_{X,x}$。
2. 该方案$X_T$包含在仿射集$\operatorname{Spec} B \otimes_A A'$之中，其中$\operatorname{Spec} B \subseteq X$和$\operatorname{Spec} A' \subseteq T$被映射到$\operatorname{Spec} A \subseteq S$。在此集合上，拉回属于模$M \otimes_B (B \otimes_A A') = M \otimes_A A'$，且具有$M = \mathcal{F}(\operatorname{Spec} B)$。它对$A'$是平坦的，依据@prop:flt-base-change的第一部分。
:::

::: lean prop:flm-permanence
:::

平展态射未必覆盖基的每一个点。

::: definition def:flm-faithfully-flat (忠实平坦态射)
一个方案的态射称为**忠实平坦态射**，如果它是平坦且满射的。
:::

::: lean def:flm-faithfully-flat
:::

由@thm:flt-faithful可知，$\operatorname{Spec} B \to \operatorname{Spec} A$忠实平坦当且仅当$B$是忠实平坦的$A$-模。满射态射在基变换下保持满射（@exr:fpr-surjective），因此忠实平坦态射也保持这一性质。

::: example ex:flm-half (平坦且不忠实平坦)
映射$\operatorname{Spec}\mathbb{Z}[1/2] \to \operatorname{Spec}\mathbb{Z}$是平坦的，但它遗漏了点$(2)$。因此它不是忠实平坦的。模$N = \mathbb{Z}/2$变为$N \otimes \mathbb{Z}[1/2] = 0$，我们无法在上面看到它。现在考虑$B = \mathbb{Z}[1/2] \times \mathbb{Z}[1/3]$。它的谱是开集$D(2)$和$D(3)$的不交并，它们覆盖了$\operatorname{Spec}\mathbb{Z}$。所以$\mathbb{Z} \to B$是忠实平坦的。同样地，每个方案的开覆盖都会给出其成员的不交并到一个忠实平坦的映射。
:::

## 曲线上的族

在曲线上，我们能看清平坦性。设$C$为整的、维数为$1$的正则诺特方案（@def:smo-regular），其泛点为$\eta$。例子有$\mathbb{A}^1_k$、$\mathbb{P}^1_k$、$\operatorname{Spec}\mathbb{Z}$以及离散赋值环的谱。$C$的每个非空仿射开集都是$\operatorname{Spec} A$，其中$A$是 Dedekind 整环：$A$的局部环是域或离散赋值环（@prop:rlr-dimension-one），因此$A$是整闭的（@prop:intx-normal-local）。

::: proposition prop:flm-curve (正则曲线上的平坦态射) {lean="none: the proof is long and is left to a later pass"}
设$f : X \to C$是到方案$C$的态射，如上所述。

1. 设$X$为整的。则$f$平坦，当且仅当$f(X)$在$C$中稠密。
2. 设$X$是局部诺特的。则$f$平坦，当且仅当对$X$的每个仿射开集$\operatorname{Spec} B$，$B$的所有相伴素理想都映到$\eta$。
3. 设$X$局部诺特且约化。则$f$平坦，当且仅当$X$的每个不可约分量在$C$中的像都是稠密的。
:::

::: proof
由@prop:flm-affine可知，我们可以只考虑$X$中映到$\operatorname{Spec} A \subseteq C$里的仿射开集$\operatorname{Spec} B \ne \varnothing$。由@prop:flt-dedekind知，$B$在$A$上平坦，当且仅当没有非零的$a \in A$在$B$中是零因子。这里，$B$的一个素理想映到$\eta$，当且仅当它不包含任何非零$a \in A$的像。

1. 现在$B$是整环，所以这个条件说明$A \to B$是单射。这意味着$B$的素理想$(0)$，即$X$的泛点$\xi$，映到$\eta$。由于$f(X) \subseteq \overline{\{f(\xi)\}}$，这恰好等价于$f(X)$稠密。
2. $B$上的零因子是相伴素理想（@thm:pdec-zero-divisors）中的元素。因此该条件表示：没有相伴素理想包含非零$a$的像。相伴素理想与局部化相容（@prop:pdec-ass-exact），所以只需检验一个仿射覆盖中的成员即可。
3. 在约化Noether环$B$中，极小素理想$\mathfrak{q}_1, \dots, \mathfrak{q}_r$的交是$0$。所以$B$是$\prod_i B/\mathfrak{q}_i$的子模，而相伴素理想是极小素理想（@prop:pdec-ass-exact）。它们是相交于$\operatorname{Spec} B$的诸分支的一般点。与第一部分一样，一个分支的像稠密，当且仅当它的一般点被映到$\eta$。
:::

@fig:flm-curve展示了第 3 部分为何不成立：位于某一个纤维中的分量，并不在其他纤维的极限中。

::: figure fig:flm-curve {fig=g13-flm-curve width=0.95}
两个曲面在$t$线上方。左图：曲面$xy = t$不可约，且在该线上平坦。右图：曲面$ty = 0$有两个分量。平面$t = 0$位于一个纤维中，所以这个曲面在该线上不平坦。粗线表示纤维。
:::

::: example ex:flm-embedded (看不见的分量)
设$B = k[t, y]/(ty, y^2)$。$B$的谱包含$t$线上的点，且$B_{\mathrm{red}} = k[t]$在$k[t]$上平坦。但$y \neq 0$且$ty = 0$，所以$B$不平坦。$B$的相伴素理想是$(y)$和$(t, y)$，其中第二个是$t = 0$上的嵌入点。
:::

该命题需要一条正则曲线。节点曲线的正规化是整曲线之间的态射，它是有限且满射的，但不平坦（@exr:flm-node）。该命题还需要维数为$1$，正如吹胀所示。

::: check chk:flm-flat
1. 一个闭浸入$\operatorname{Spec} A/I \to \operatorname{Spec} A$对$A = \mathbb{Z}$和$I = (6)$是平坦的吗？以及对$A = \mathbb{Z} \times \mathbb{Z}$和$I = 0 \times \mathbb{Z}$呢？
2. 对于哪些$n \ge 0$，$\operatorname{Spec}\mathbb{Z}[x]/(nx - 1) \to \operatorname{Spec}\mathbb{Z}$是平坦的？对于哪些$n$，它是忠实平坦的？
3. $\operatorname{Spec} k[t, x, y]/(txy)$有哪些分量？它在$t$线上平坦吗？
4. 设$X \to S$为平坦的，$T \to S$为闭浸入。$X_T \to X$是否平坦？
:::
