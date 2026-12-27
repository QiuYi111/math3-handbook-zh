---
title: 当两个偏序集做同样的工作时
---

两个偏序集看似不同，却可能给出相同的泛对象。

## 同样的四个端点

将$\operatorname{Fn}(2, 2)$与所有长度至多为2的0-1序列构成的树作比较。第一个偏序集有九个条件，第二个有七个。该树缺少条件${\cdot}0$和${\cdot}1$，因为它先判定位置0。但在两个偏序集的每个条件之下，都有$00$、$01$、$10$和$11$这四个条件之一。一个泛滤子包含这四个条件之一，于是我们就知道了整个滤子。@fig:fpos-embedding展示了公共部分。

::: figure fig:fpos-embedding {fig=f9-fpos-embedding width=0.98}
两个有相同稠密部分的偏序集（用颜色区分）。左：$\operatorname{Fn}(2, 2)$。右：所有长度至多为2的序列构成的树。
:::

## 两类映射

::: definition def:fpos-embedding (稠密嵌入与完备嵌入)
设$\mathbb{P}$和$\mathbb{Q}$为强迫偏序集。映射$i: \mathbb{P} \to \mathbb{Q}$是*完全嵌入*，当且仅当对所有$p, p' \in \mathbb{P}$和$q \in \mathbb{Q}$：

1. 如果 $p \le p'$，那么 $i(p) \le i(p')$；
2. 如果 $p \perp p'$，那么 $i(p) \perp i(p')$；
3. 存在一个条件$r \in \mathbb{P}$，使得$i(r')$对每个$r' \le r$与$q$相容。这样的$r$称为$q$到$\mathbb{P}$的一个*约化*。

映射$i$是一个**稠密嵌入**，如果它具有性质1和性质2，并且对每个$q \in \mathbb{Q}$都存在一个$r \in \mathbb{P}$使得$i(r) \le q$。
:::

性质1也给出性质2的逆命题：如果$r$是$p$和$p'$的公共扩张，那么$i(r)$是$i(p)$和$i(p')$的公共扩张。我们不要求$i$是一一对应的，也不要求$i(p) \le i(p')$能推出$p \le p'$。稠密嵌入是完备的：如果$i(r) \le q$，那么对所有$r' \le r$都有$i(r') \le i(r) \le q$。@thm:fpos-completion中的映射$e: \mathbb{P} \to \operatorname{RO}(\mathbb{P})^+$是一个稠密嵌入。

::: example ex:fpos-embeddings (稠密、完备，或都不是)
*稠密。* $2^{<\omega}$包含在$\operatorname{Fn}(\omega, 2)$中。一个有限部分函数可以不断扩张，直到其定义域成为一个数$n$。在树中不相容的两个序列，在某个公共位置处取值不同，所以它们在$\operatorname{Fn}(\omega, 2)$中也不相容。

*完备但不稠密。* $\operatorname{Fn}(E, 2)$ 包含于 $\operatorname{Fn}(\omega, 2)$ 中，其中 $E$ 是偶数的集合。任何定义域仅包含偶数的条件都位于 $\{(1, 0)\}$ 之下。但每个 $q \in \operatorname{Fn}(\omega, 2)$ 都具有约化 $r = q \restriction E$。若 $r' \in \operatorname{Fn}(E, 2)$ 且 $r' \supseteq r$，则 $r' \cup q$ 是一个条件。

*未完成。* 设 $p = \{(0, 0)\}$，并取 $\{\mathbb{1}, p\}$ 包含于 $\operatorname{Fn}(\omega, 2)$。条件 $q = \{(0, 1)\}$ 无法简化：$p$ 是 $\mathbb{1}$ 和 $p$ 的扩张，且 $p \perp q$。
:::

## 通用滤子沿路径移动

::: lemma lem:fpos-dense-embedding (嵌入与通用滤子)
设$\mathbb{P}$、$\mathbb{Q}$和映射$i: \mathbb{P} \to \mathbb{Q}$是$M$中的元素。对$G \subseteq \mathbb{P}$，令$G^* = \{q \in \mathbb{Q} : i(p) \le q \text{ for some } p \in G\}$。

1. 设$i$为一个完备嵌入。若$H$在$\mathbb{Q}$上关于$M$是广义的，则$i^{-1}[H]$在$\mathbb{P}$上关于$M$是广义的。
2. 设$i$为一个稠密嵌入。若$G$在$\mathbb{P}$上关于$M$是通用的，则$G^*$在$\mathbb{Q}$上关于$M$是通用的。
3. 设$i$为一个稠密嵌入。映射$G \mapsto G^*$和$H \mapsto i^{-1}[H]$将$\mathbb{P}$上的通用滤子分别映射到$\mathbb{Q}$上的通用滤子，且二者互为逆映射。一个包含$M$作为子集的ZF的传递模型，包含$G$当且仅当它包含$G^*$。
:::

::: proof
*第一部分.* 设 $G = i^{-1}[H]$。我们首先证明对每个稠密的 $D \in M$，有 $G \cap D \ne \emptyset$属于 $\mathbb{P}$。集合 $i[D]$属于 $M$，且在 $\mathbb{Q}$中是预稠密的：设 $q \in \mathbb{Q}$具有约化 $r$，设 $d \le r$满足 $d \in D$。则 $i(d)$与 $q$相容。由 @prop:fpos-equivalent知，$H$包含某个 $i(d)$，其满足 $d \in D$，且 $d \in G \cap D$。

现在我们证明$G$是一个滤子。它由$i$的性质1闭合向上。它不为空，因为它与稠密集$\mathbb{P}$相交，所以$\mathbb{1} \in G$。设$p, p' \in G$。集合
$$ D = \{r \in \mathbb{P} : r \perp p, \text{ or } r \perp p', \text{ or both } r \le p \text{ and } r \le p'\} $$
在 $M$ 中且稠密。取 $r \in G \cap D$。若 $r \perp p$，则 $i(r) \perp i(p)$，但两者均在 $H$ 中。因此这是不可能的，$r \perp p'$ 也不可能。故 $r$ 是 $p$ 和 $p'$ 在 $G$ 中的公共扩张。

*第二部分.* $G^*$向上闭合且包含$\mathbb{1}$。若$i(p) \le q$与$i(p') \le q'$满足$p, p' \in G$，则$i(r)$是$q$和$q'$在$G^*$中的公共延拓，其中$r \in G$是$p$和$p'$的公共延拓。现在设$D \in M$是$\mathbb{Q}$的一个开稠密集。由@prop:fpos-equivalent可知，只需考虑这样的集合。令$E = \{p \in \mathbb{P} : i(p) \in D\}$。我们证明$E$是稠密的。给定$p$，取$d \in D$满足$d \le i(p)$，以及$p'$满足$i(p') \le d$。则$i(p') \in D$，因为$D$是开集。条件$p$与$p'$相容，因为$i(p') \le i(p)$。一个公共延拓$r$具有$i(r) \le i(p')$，因此$r \in E$和$r \le p$成立。所以存在一个$p \in G \cap E$，且$i(p) \in G^* \cap D$。

*第三部分。* $G \subseteq i^{-1}[G^*]$，且两个集合由第1和第2部分分别是通用滤子。因此，由第3部分的@prop:fpos-dense-below可知二者相等。同样地，$(i^{-1}[H])^* \subseteq H$，由于$H$向上闭合，因此二者相等。每个$G$和$G^*$都可以通过映射$i \in M$从另一个计算得出。
:::

对于$2^{<\omega}$包含于$\operatorname{Fn}(\omega, 2)$的情况，我们可以为一个新的实数使用其中一个或另一个偏序集。树上的一个通用滤子是一个分支。

## 一个可数的偏序集

所有满足每个条件都有两个不相容扩展的可数偏序集，其作用相同。

::: theorem thm:fpos-countable-atomless (可数无原子偏序集)
设$\mathbb{P}$是一个可数的偏序集，其中每个条件都有两个不相容的扩张。则树$\omega^{<\omega}$存在到$\mathbb{P}$的稠密嵌入。
:::

这是本节最难的证明。你可以第一次阅读时跳过它。

::: proof
*第一步.* 设$D$是一个开稠密集合且$q \in \mathbb{P}$。我们断言存在一个无限集$A \subseteq D$，其中包含$q$的两两不相容的扩张，且每个$q$的扩张都与某个$a \in A$相容。

设$r_0, s_0$是$q$的不可兼容扩展，设$r_1, s_1$是$s_0$的不可兼容扩展，依此类推。则$r_0, r_1, r_2, \dots$两两不可兼容，因为$r_m \perp s_m$与$r_n \le s_m$对于$m < n$而言。选取$d_n \le r_n$满足$d_n \in D$。集合$\{d_0, d_1, \dots\}$是$D$中低于$q$的无限反链。将其扩展为一个反链$A$，该反链在$D$中低于$q$的所有反链中是最大的。若$r \le q$与所有$a \in A$均不可兼容，则可将一个满足$d \in D$的扩展$d \le r$加入$A$。因此$A$正是我们所需要的。

*第二步.* 设 $\mathbb{P} = \{p_0, p_1, p_2, \dots\}$，其中允许重复。集合 $D_n = \{q : q \le p_n \text{ or } q \perp p_n\}$是开且稠密的。我们通过长度递归定义 $j: \omega^{<\omega} \to \mathbb{P}$。设 $j(\emptyset) = \mathbb{1}$。若 $s$的长度为 $n$，且 $j(s)$已定义，则取 $q = j(s)$的集合 $A_s \subseteq D_n$如第二步所述，令 $j(s^\frown 0), j(s^\frown 1), \dots$为一个不含重复元素的 $A_s$列表。

*第3步.* 映射$j$是一个稠密嵌入。如果$t$扩展了$s$，那么$j(t) \le j(s)$由构造可知成立。如果$s$和$t$不相容，那么存在一个序列$u$和一些数$k \ne l$，使得$s$扩展了$u^\frown k$，且$t$扩展了$u^\frown l$。由于$j(u^\frown k) \perp j(u^\frown l)$，也必有$j(s) \perp j(t)$。

对于最后一个性质，我们通过关于$n$的归纳法证明：每个$p \in \mathbb{P}$都与某个$j(s)$相容，其中$s$的长度为$n$。对于$n = 0$，此结论成立，因为$j(\emptyset) = \mathbb{1}$。若$r$是$p$和$j(s)$的公共扩展，则$r$与$A_s$中的某元素相容，因此$p$与某个$j(s^\frown k)$相容。现在设$p = p_n$，取长度为$n + 1$的$s$，使得$j(s)$与$p_n$相容。由于$j(s) \in D_n$，我们得到$j(s) \le p_n$。
:::

如果$\mathbb{P} \in M$在$M$中是可数的，则该定理在$M$中成立，且$M$存在这样的映射$j$。由@lem:fpos-dense-embedding可知，每一个这样的偏序集都给出与$\omega^{<\omega}$相同的扩张。因此，定义在$\operatorname{Fn}(\omega, 2)$上的泛函也定义在$\operatorname{Fn}(\omega, \omega)$上，反之亦然。

::: example ex:fpos-tree-code (从自然数到比特)
对于$\mathbb{P} = 2^{<\omega}$，我们可以写出一个稠密嵌入。设$j(k_0, k_1, \dots, k_{m - 1}) = 0^{k_0}\, 1\, 0^{k_1}\, 1 \cdots 0^{k_{m - 1}}\, 1$，其中$0^k$表示$k$个零。例如，$j(2, 0, 3) = 00110001$。这些值是空序列以及所有以1结尾的序列。每个$s$都有这种类型的扩展$s^\frown 1$，因此像的像是稠密的。如果两个数列首次在第$m$位不同，那么其中一个值的下一个1出现在另一个值仍为0的位置。所以这些值是不相容的。
:::

::: pitfall
两个偏序集可能在没有从一个到另一个的稠密嵌入的情况下产生相同的泛对象。如果你找不到这样的嵌入，就比较它们的完备化。
:::

::: check chk:fpos-embeddings
1. 设$E$为偶数集合和$q = \{(0, 1), (1, 0), (4, 0)\}$。求$q$到$\operatorname{Fn}(E, 2)$的两个约化。
2. 在@ex:fpos-tree-code中，计算$j(0, 0, 2)$，并利用$j(s) = 0101$求出$s$。哪些无限位元序列不是由函数$\omega \to \omega$产生的？
3. 设$i: \mathbb{P} \to \mathbb{Q}$为稠密嵌入，且$\mathbb{P}$为无原子的。证明$\mathbb{Q}$为无原子的。
:::
