---
title: Zariski 层
---

## 点可以粘合

设 $F$ 是从 $S$-概形到集合的反变函子。对于态射 $g : T' \to T$ 和 $\xi \in F(T)$，记 $g^\ast\xi \in F(T')$ 为 $\xi$ 的像；当 $g$ 是开子概形的包含时，记 $\xi|_{T'}$。哪些 $F$ 具有 $h_X$ 的形式？有一个条件很容易看出。态射可以粘合，因此 $F(T)$ 中的元素也必须能粘合（@fig:fop-sheaf）。

::: definition def:fop-sheaf (Zariski 层)
若以下条件对每个 $S$-概形 $T$ 和每个开覆盖 $T = \bigcup_i T_i$ 成立，则函子 $F$ 是一个 **Zariski 层**：对每一族 $\xi_i \in F(T_i)$，若对所有 $i, j$ 都有 $\xi_i|_{T_i \cap T_j} = \xi_j|_{T_i \cap T_j}$，则存在唯一的 $\xi \in F(T)$，使得对所有 $i$ 都有 $\xi|_{T_i} = \xi_i$。

一个在$k$-代数上的协变函子$G$是*扎里斯基层*，如果对所有生成$k$-代数$A$单位理想的$a_1, \dots, a_r$，映射$G(A) \to \prod_i G(A_{a_i})$是单射。其像集是所有满足$\xi_i = \xi_j$在$G(A_{a_ia_j})$中的族的集合，对所有$i, j$成立。
:::

::: lean def:fop-sheaf
:::

因此，$F$ 在每个概形 $T$ 上都是层，且这些层彼此相容。对于空概形和空覆盖，该条件说明 $F(\varnothing)$ 只有一个元素。对于零环，我们取 $r = 0$。

::: figure fig:fop-sheaf {fig=g13-fop-sheaf width=0.95}
$F$ 在 $T$ 的三个开集上的元素，它们在重叠处一致。各块画在不同高度，以便彼此分开。若 $F$ 是 Zariski 层，则它们恰好是 $T$ 上某个元素的限制。
:::

::: proposition prop:fop-sheaf (点粘合) {lean="none: this library has part 1 only for schemes over the integers, and not part 2"}
1. 对于 $S$-概形 $X$，函子 $h_X$ 是 Zariski 层。若 $S = \operatorname{Spec} k$，则 $A \mapsto X(A)$ 是 $k$-代数上的 Zariski 层。
2. 设 $u : F \to G$ 是 $S$-概形上 Zariski 层之间的自然变换。若 $u$ 对所有仿射概形 $T$ 在每个 $T$ 上都是双射，则它对所有 $T$ 都是双射。
:::

::: proof
1. 第一个命题是@prop:lrs-glue-morphisms：态射$T_i \to X$恰好粘合为唯一的态射$T \to X$，并且它与到$S$的态射相容。第二个命题取$T = \operatorname{Spec} A$和$T_i = D(a_i)$。当$a_i$生成单位理想时，这些集合恰好覆盖$T$，并且$D(a_i) \cap D(a_j) = D(a_ia_j)$。
2. *单射。* 设$\xi, \xi' \in F(T)$具有相同的像。在$T$的每个仿射开集上，它们相等，而这些集合覆盖$T$。所以$\xi = \xi'$。*满射。* 设$\eta \in G(T)$。对每个仿射开集$V \subseteq T$，存在唯一的$\xi_V \in F(V)$满足$u(\xi_V) = \eta|_V$。由唯一性，对仿射$W \subseteq V$，有$\xi_V|_W = \xi_W$。仿射开集$W \subseteq V \cap V'$覆盖$V \cap V'$，所以$\xi_V$和$\xi_{V'}$在这些开集上一致。因此这些$\xi_V$粘合为某个$\xi \in F(T)$。元素$u(\xi)$和$\eta$在每个$V$上一致，所以它们相等。
:::

由第2部分的论证，仿射概形上 Zariski 层的同构可以推广到所有$S$-概形。因此，这样的层由它在仿射概形上的取值及其上的态射决定。我们可以在所有概形上定义函子，并借助环进行计算。

::: example ex:fop-not-sheaf (相差一个单位的向量不能粘合)
对概形$T$，设$P(T)$为$\Gamma(T, \mathcal{O}_T)^2$中满足以下条件的对$(a, b)$的集合：在$T$的每一点，$a, b$中有一个是单位；并按$\Gamma(T, \mathcal{O}_T)$的单位倍相认同。这看起来像射影直线。令$B = \mathbb{Z}[\sqrt{-5}]$，$w = 1 + \sqrt{-5}$，$\bar{w} = 1 - \sqrt{-5}$。由@exr:schm-class-group，$(2, w)$在$D(2)$上的类和$(\bar{w}, 3)$在$D(3)$上的类在$D(6)$上一致，但$P(\operatorname{Spec} B)$中没有任何元素同时限制到这两者。所以$P$不是 Zariski 层，也不是某个概形的函子。
:::

## 开部分

第二个条件是说，$F$被概形的函子覆盖。为此，我们需要开子函子，而无需事先知道一个空间。

::: definition def:fop-open-subfunctor (开子函子) {lean="none: the definition is left to a later pass, with the results that use it"}
*子函子*$F' \subseteq F$对每个$T$给出子集$F'(T) \subseteq F(T)$，使得对每个$g : T' \to T$，$g^\ast$把$F'(T)$映到$F'(T')$中。如果对每个$T$和每个$\xi \in F(T)$，存在开集$T_\xi \subseteq T$具有下述性质，则称它是 **开子函子**：对每个$S$-态射$g : T' \to T$
$$ g^\ast\xi \in F'(T') \iff g(T') \subseteq T_\xi . $$ {#eq:fop-open-subfunctor}
开放子函子$F_i$*覆盖*$F$，如果对每一个$T$和$\xi \in F(T)$，属于$F_i$的开集覆盖$T$。
:::

所以$T_\xi$是使$\xi$属于$F'$的最大开集，它还检验所有映入$T$的态射。对于$F = h_X$和开子概形$U \subseteq X$，函子$h_U$是一个开子函子。这里$\xi$是一个态射$T \to X$，并且$T_\xi = \xi^{-1}(U)$。

::: lemma lem:fop-field-test (用域检验覆盖) {lean="none: the proof is long and is left to a later pass"}
设$F_i$是$F$的开子函子。它们覆盖$F$，当且仅当对每个域$K$及态射$\operatorname{Spec} K \to S$，有$F(K) = \bigcup_i F_i(K)$。
:::

::: proof
假设域上的条件成立。设$\xi \in F(T)$和$t \in T$。$\xi$沿$\operatorname{Spec}\kappa(t) \to T$（@prop:schm-points）的拉回属于某个$F_i(\kappa(t))$，其中$i$。由@eq:fop-open-subfunctor，点$t$属于$F_i$的开集。反之，若$F_i$覆盖$F$，取$T = \operatorname{Spec} K$。它只有一个点，所以其中一个开集就是$T$。
:::

这与@pit:fop-fields并不矛盾。$F_i$是开的，只有在这种情况下，才能由域来判断。

## 定理

如同 F6 中所述，如果$F$同构于某个$S$-概形$X$的$h_X$，就称它是可表示的。等价地，存在一个泛元素$\xi \in F(X)$：对每个$T$和$\eta \in F(T)$，存在唯一的$g : T \to X$使得$g^\ast\xi = \eta$（@prop:yon-universal）。@fig:fop-open-cover展示了下一个定理的证明。

::: theorem thm:fop-representable (可由概形覆盖的函子) {lean="none: this library has it only for schemes over the integers, not over a general base"}
设$F$是$S$-概形上的 Zariski 层，且$F_i$（$i \in I$）是覆盖$F$的开子函子。若每个$F_i$都由一个$S$-概形$X_i$表示，则$F$由一个$S$-概形$X$表示。各$X_i$是$X$的开子概形，并覆盖$X$，而$X_i \cap X_j$表示子函子$F_i \cap F_j$。
:::

::: figure fig:fop-open-cover {fig=g13-fop-open-cover width=0.95}
证明的两部分。左：各片段$X_i$沿表示$F_i \cap F_j$的开集$U_{ij}$粘合。右：元素$\eta$在$T$上把$T$分成开集$T_i$，每个开集都有到$X_i$的态射。
:::

::: proof
*粘合数据。* 令$\xi_i \in F_i(X_i)$为通用的，并令$U_{ij} \subseteq X_i$为属于$\xi_i$的那个开集，以及$F_j$的开子函子。态射$g : T \to X_i$对应于$F_i(T)$的元素$g^\ast\xi_i$，并且由@eq:fop-open-subfunctor，满足$g(T) \subseteq U_{ij}$的那些态射对应于$F_i(T) \cap F_j(T)$。所以$U_{ij}$连同$\xi_i|_{U_{ij}}$表示$F_i \cap F_j$，$U_{ji}$连同$\xi_j|_{U_{ji}}$也是如此。由唯一性（@thm:yon-unique），恰好存在一个同构
$$ \varphi_{ij} : U_{ij} \to U_{ji} \quad\text{with}\quad \varphi_{ij}^\ast\xi_j = \xi_i|_{U_{ij}} . $$ {#eq:fop-transition}
态射$g : T \to U_{ij}$映入$U_{il}$当且仅当$g^\ast\xi_i = (\varphi_{ij} \circ g)^\ast\xi_j$属于$F_l(T)$，也当且仅当$\varphi_{ij} \circ g$映入$U_{jl}$。所以$\varphi_{ij}$把$U_{ij} \cap U_{il}$映到$U_{ji} \cap U_{jl}$上。在这个集合上，$\varphi_{jl} \circ \varphi_{ij}$和$\varphi_{il}$都把$\xi_l$拉回为$\xi_i$，而到$X_l$的态射由此确定。所以它们相等。此外，$\varphi_{ii}$是$U_{ii} = X_i$的恒等态射。由@thm:schm-glue，各$X_i$粘合为概形$X$，满足$X_i \cap X_j = U_{ij}$属于$X$，并且态射$X_i \to S$也粘合。

*从元素到态射。* 设$\eta \in F(T)$，设$T_i \subseteq T$是属于$\eta$和$F_i$的开集。各$T_i$覆盖$T$。存在唯一的$g_i : T_i \to X_i$满足$g_i^\ast\xi_i = \eta|_{T_i}$。在$T_i \cap T_j$上，态射$g_i$映入$U_{ij}$，且$\varphi_{ij} \circ g_i$和$g_j$都把$\xi_j$拉回为$\eta$。所以它们相等，$g_i$和$g_j$作为到$X$的态射也一致。它们粘合为态射$\Psi(\eta) : T \to X$。对$T' \to T$，各$T_i$的原像就是$\eta$的拉回的开集，所以$\Psi$关于$T$是自然的。

*$X_i$的原像。* 设$g = \Psi(\eta)$和$t \in T$满足$g(t) \in X_i$，并设$t \in T_j$。则$g_j(t) \in U_{ji}$，所以$\xi_j$在$\operatorname{Spec}\kappa(t)$上的拉回属于$F_i$。它也是$\eta$的拉回。因此$t \in T_i$，且$g^{-1}(X_i) = T_i$。

*$\Psi$是双射。* 设$g : T \to X$为任意态射，令$T_i = g^{-1}(X_i)$，并记$g_i : T_i \to X_i$为限制。我们断言
$$ \Psi(\eta) = g \iff \eta|_{T_i} = g_i^\ast\xi_i \ \text{ for all } i . $$ {#eq:fop-glue-element}
若$\Psi(\eta) = g$，则由最后一步，$\eta$的开集是各$T_i$，而右边正是$\Psi(\eta)$的定义。若右边成立，则$\eta|_{T_i} \in F_i(T_i)$。所以$T_i$包含在$\eta$和$F_i$的开集内，且在那里$\Psi(\eta)$是到$X_i$的态射，把$\xi_i$拉回为$\eta$。这正是$g_i$。

各元素$g_i^\ast\xi_i$在重叠部分一致。在那里$g_j = \varphi_{ij} \circ g_i$，所以由@eq:fop-transition，$g_j^\ast\xi_j = g_i^\ast\varphi_{ij}^\ast\xi_j = g_i^\ast\xi_i$。由于$F$是 Zariski 层，存在唯一的$\eta$满足@eq:fop-glue-element。所以$\Psi : F \to h_X$是同构。
:::

层性质只在最后几行用到。没有它，我们仍能得到概形$X$和映射$\Psi$。对@ex:fop-not-sheaf的函子$P$，条件“$a$是单位”和“$b$是单位”给出两个覆盖$P$的开子函子。它们分别由$\mathbb{A}^1$表示，坐标为$b/a$或$a/b$。粘合所得概形是$\mathbb{P}^1$，但$\Psi : P(\operatorname{Spec} B) \to \mathbb{P}^1(B)$不是满射。

::: corollary cor:fop-local-base (在底部的各部分上可表示) {lean="none: the proof is long and is left to a later pass"}
设$F$是$S$-概形上的 Zariski 层，$S = \bigcup_i S_i$是开覆盖。若$F$在$S_i$-概形上的限制对每个$i$都可表示，则$F$可表示。
:::

::: proof
定义$F_i(T) = F(T)$：若$T \to S$映入$S_i$；否则定义$F_i(T) = \varnothing$。对$\xi \in F(T)$，$F_i$的开集是$S_i$在$T$中的原像。所以各$F_i$是覆盖$F$的开子函子。一个表示$F$的限制的$S_i$-概形，作为$S$-概形表示$F_i$。现在应用@thm:fop-representable。
:::

::: check chk:fop-zariski
1. 设$F(T)$是从空间$T$到$\{ 0, 1 \}$的常值映射的集合。用哪个覆盖可以说明$F$不是 Zariski 层？
2. 设$F = \mathbb{A}^1$，令$F'(T)$为$\Gamma(T, \mathcal{O}_T)$中单位的集合。对$\xi \in \Gamma(T, \mathcal{O}_T)$，$T_\xi$是什么？
3. 设$F'' \subseteq \mathbb{A}^1$是满足$F''(T) = \{ 0 \}$的子函子。证明对每个域$K$，有$F'(K) \cup F''(K) = F(K)$。为什么$F'$和$F''$不覆盖$F$？
:::
