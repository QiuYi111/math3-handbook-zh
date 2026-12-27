---
title: 基上的层
---

## 具有环值的层

拓扑空间$X$上的预层$\mathcal{F}$对每个开集$U$指定一个*截面*集合$\mathcal{F}(U)$，并对$V \subseteq U$指定限制映射$s \mapsto s|_V$。若一个开覆盖的各开集上的截面在交集上一致时，恰好来自并集上的一个截面，则它是层（@def:shv-sheaf）。我们也用$\Gamma(U, \mathcal{F})$表示$\mathcal{F}(U)$。

在*阿贝尔群层*中，每个$\mathcal{F}(U)$是阿贝尔群；在*环层*中，它是含$1$的交换环；限制映射和态射都由同态组成。未说明所指取值的陈述，对三者都成立。

空集有一个不含任何集合的覆盖。因此层条件说明，$\mathcal{F}(\varnothing)$恰有一个元素。对环层来说，它是零环，其中$0 = 1$。

茎$\mathcal{F}_x$由$x$处的芽组成（@def:shv-stalk），截面$s$的芽记作$s_x$。环层的茎是环。一个截面为$0$当且仅当它的所有芽都是$0$（@prop:shv-germs-equal）。层态射是同构，当且仅当它在每个茎上是双射（@thm:shv-stalks-iso）。

## 基上层的定义

在第二章中，我们将知道环$A$的谱上某些开集上的函数：在$D(f)$上，它们是分式$a/f^n$。其他开集没有这样的公式。集合$D(f)$构成一个基，且$D(f) \cap D(g) = D(fg)$。

::: definition def:lrs-basis-sheaf (基上的层) {lean="none: the definition uses sheaves on a basis together with their extension to all open sets, which this library has not stated yet"}
设$\mathcal{B}$为$X$拓扑的基础，且在有限交下封闭：若$U, V \in \mathcal{B}$，则$U \cap V \in \mathcal{B}$。一个关于基础$\mathcal{B}$的**层**给出对每个$U \in \mathcal{B}$的一个集合$\mathcal{F}(U)$，以及对每个$\mathcal{B}$中成员的包含关系$V \subseteq U$的一个限制映射$\mathcal{F}(U) \to \mathcal{F}(V)$。对$U$本身的限制是恒等映射，限制映射可组合，且满足以下条件。

对每个覆盖$U = \bigcup_i U_i$，其中$U, U_i \in \mathcal{B}$，以及每个族$s_i \in \mathcal{F}(U_i)$，其中对所有$i, j$有$s_i|_{U_i \cap U_j} = s_j|_{U_i \cap U_j}$，恰有一个$s \in \mathcal{F}(U)$使得对所有$i$都有$s|_{U_i} = s_i$。

如果集合$\mathcal{F}(U)$是阿贝尔群或环，且限制映射是同态，则称其为基上的阿贝尔群层或环层。
:::

空间$X$本身不必在$\mathcal{B}$中。只要有两个成员互不相交，空集就属于$\mathcal{B}$，然后$\mathcal{F}(\varnothing)$有一个元素。

::: example ex:lrs-interval-basis (区间上的常数)
设$\mathcal{B}$由空集和$X = \mathbb{R}$中的有界开区间构成，设$A$为一个集合。对每个区间$I \ne \varnothing$，定义$\mathcal{F}(I) = A$，其限制映射为恒等映射，设$\mathcal{F}(\varnothing)$为一点。这是在$\mathcal{B}$上的层。确实，设非空区间$I_i$覆盖$I$，且元素$a_i \in A$满足$a_i = a_j$，若$I_i$与$I_j$相交。对固定索引$l$，$I_i$与$a_i = a_l$的并集以及其余区间的并集是开集且互不相交。由于$I$是连通的，后者为空集。

一个关于$W = (0, 1) \cup (2, 3)$的部分应为每个区间对应一个元素，因此我们希望在该处取值$A \times A$。在$X$上的层具有这些值的是常数层$\underline{A}$（@def:shv-constant）。
:::

## 扩展到所有开集

$W$上的截面是$W$内基本集合上的一组截面，它们彼此相容，如@fig:lrs-basis所示。

::: figure fig:lrs-basis {fig=g13-lrs-basis width=0.9}
一个开集$W$，它是三个基本集合的并集。一个关于$W$的截面是关于基本集合的一族截面$s_i$。在每一个交集中，该交集本身又是基本集合，其限制是相等的。
:::

::: theorem thm:lrs-basis (在基上定义的层可扩展为一个层。) {lean="none: the statement uses sheaves on a basis, which this library has not stated yet"}
设$\mathcal{F}$是集合、阿贝尔群或环的层，定义在$X$的一个对有限交封闭的基$\mathcal{B}$上。

1. 存在$X$上的层$\mathcal{F}'$，且对$U \in \mathcal{B}$有同构$\iota_U : \mathcal{F}(U) \to \mathcal{F}'(U)$，这些同构与限制映射可交换。
2. 茎 $\mathcal{F}'_x$是$\mathcal{F}(U)$在$U \in \mathcal{B}$上的$x \in U$的余极限。
3. 设$\mathcal{G}$是$X$上的层，并设$U \in \mathcal{B}$的映射$\alpha_U : \mathcal{F}(U) \to \mathcal{G}(U)$（群或环的情形为同态）与限制映射可交换。对每个$U \in \mathcal{B}$，恰有一个态射$\varphi : \mathcal{F}' \to \mathcal{G}$满足$\varphi_U \circ \iota_U = \alpha_U$。
4. 这对$(\mathcal{F}', \iota)$在唯一同构的意义下是唯一的。
:::

::: proof
*构造。* 对开集$W$，令$\mathcal{F}'(W)$为所有族$(s_U)$的集合，其中对每个满足$U \subseteq W$的$U \in \mathcal{B}$指定一个$s_U \in \mathcal{F}(U)$，使得每当$V \subseteq U$时都有$s_U|_V = s_V$。对$W' \subseteq W$，限制映射保留满足$U \subseteq W'$的项。对阿贝尔群或环，$\mathcal{F}'(W)$是乘积的子群或子环。

*基上的取值。* 设$W \in \mathcal{B}$且$\iota_W(s) = (s|_U)_{U \subseteq W}$。相容族由它在$U = W$处的项决定，而这一项可以是$\mathcal{F}(W)$中任意元素。因此$\iota_W$是双射，且与限制映射可交换。

*层条件。* 设$W = \bigcup_i W_i$为一个开覆盖，设$\sigma_i \in \mathcal{F}'(W_i)$为在所有$W_i \cap W_j$上一致的族。称$V \in \mathcal{B}$为*小*的，如果$V \subseteq W_i$对某个$i$成立。对于一个小的$V$，令$t_V$为$\sigma_i$在$V$处的条目。若也满足$V \subseteq W_j$，则$\sigma_j$在$V$处的条目相同，因为$V \subseteq W_i \cap W_j$。所以$t_V$与$i$无关，且$t_V|_{V'} = t_{V'}$对$V' \subseteq V$成立。

设 $U \in \mathcal{B}$与$U \subseteq W$。每个$x \in U$位于$\mathcal{B}$中的某个成员内，且该成员在某个开集$U \cap W_i$中。因此，小集$V \subseteq U$覆盖了$U$。对于其中的两个，$V \cap V'$是$\mathcal{B}$中的一个小集，且$t_V$与$t_{V'}$都限制为$t_{V \cap V'}$。由于$\mathcal{F}$是$\mathcal{B}$上的层，存在唯一的$s_U \in \mathcal{F}(U)$，使得对所有小集$V \subseteq U$都有$s_U|_V = t_V$。

对于$\mathcal{B}$中的$U' \subseteq U$，截面$s_U|_{U'}$限制为每个小集$V \subseteq U'$上的$t_V$，所以它就是$s_{U'}$。因此$s = (s_U)$属于$\mathcal{F}'(W)$。若$U \subseteq W_i$，则$U$是小集且$s_U = t_U$，所以$s|_{W_i} = \sigma_i$。任何具有这些限制的其他截面，其条目都限制为$t_V$，因此它等于$s$。这一论证也涵盖$W = \varnothing$由空覆盖覆盖的情形，因为此时$\mathcal{F}(\varnothing)$有一个元素，若$\varnothing \in \mathcal{B}$。

*茎。* 围绕$x$的每个开集都包含某个围绕$x$的$U \in \mathcal{B}$。因此$x$处的每个芽都来自这样一个$U$上的截面。若在$\mathcal{B}$中，$U$和$V$上的两个截面有相同的芽，则它们在$U \cap V$内的某个围绕$x$的$\mathcal{B}$的成员上一致。这就是@prop:lim-filtered-set中余极限的描述。

*态射。* 设$s \in \mathcal{F}'(W)$的条目为$s_U$。对于$U \in \mathcal{B}$、$U \subseteq W$，截面$\alpha_U(s_U) \in \mathcal{G}(U)$在交集上一致，因为这些交集属于$\mathcal{B}$。集合$U$覆盖了$W$。因此存在唯一的$\varphi_W(s) \in \mathcal{G}(W)$限制为这些截面，且具有所需性质的态射必须取此值。对于$W \in \mathcal{B}$，截面$\alpha_W(s_W)$具有这些限制，所以$\varphi_W \circ \iota_W = \alpha_W$。对基本集合有相同限制的$\mathcal{G}$的截面相等。因此映射$\varphi_W$与限制相容，并且当$\alpha_U$时，它们是同态。

*唯一性。* 设$(\mathcal{F}'', \iota'')$是第1部分中的另一组配对。最后一段只用到$\mathcal{F}'$是一个层，且在基上取值为$\mathcal{F}(U)$。因此第3部分给出了态射$\mathcal{F}' \to \mathcal{F}''$和$\mathcal{F}'' \to \mathcal{F}'$，它们与同构$\iota$相容。这两个复合也与之相容，所以由第3部分的唯一性可知，它们是恒等映射。
:::

从现在开始，我们把扩展层也写作$\mathcal{F}$。@exr:lrs-basis-morphisms讨论的基不必对交集封闭，而@exr:lrs-basis-stalks将扩展与层化比较。

::: example ex:lrs-two-point (有两个点、其中一个为开点的空间)
设 $X = \{s, \eta\}$，其开集为 $\varnothing$、$\{\eta\}$ 和 $X$。点 $\eta$ 是开点。点 $s$ 是闭点，其唯一的开邻域是 $X$。集合 $X$ 和 $\{\eta\}$ 构成一个基，且该基在交运算下封闭。每个由该基成员覆盖其中一个集合时都包含该集合本身，因此条件 @def:lrs-basis-sheaf 恒成立。故在 $X$ 上的环层等同于一个环同态。
$$ \mathcal{F}(X) = R \longrightarrow K = \mathcal{F}(\{\eta\}) . $$
茎是$\mathcal{F}_s = R$和$\mathcal{F}_\eta = K$。（F6 对@prop:shv-sierpinski中的集合做此操作。）

取一个离散赋值环 $R$，其分式域为 $K$，例如 $\mathbb{Z}_{(p)}$ 在 $\mathbb{Q}$ 中，或所有形如 $g/h$ 在 $K = k(t)$ 中的分数环，其中包含 $h(0) \ne 0$。在第二种情形下，将 $s$ 看作点 $0$，将 $\eta$ 看作点 $0$ 附近的一个微小邻域，且不含 $0$。有理函数是定义在 $\{\eta\}$ 上的截面，当它在 $0$ 处无极点时，可延拓到 $s$。
:::

## 由有限个集合构成的覆盖

在第二章中，每个基本集合$D(f)$的每个覆盖都有有限子覆盖（@exr:prsp-basic-open）。

::: proposition prop:lrs-finite-covers (有限覆盖就足够了) {lean="none: the proof is long and is left to a later pass"}
设$\mathcal{B}$为一个在有限交下封闭的基。假设每个由$\mathcal{B}$中元素对$\mathcal{B}$中成员的覆盖都有有限子覆盖。若一个带限制映射的规则$\mathcal{F}$对所有有限覆盖都满足@def:lrs-basis-sheaf的条件，则它是$\mathcal{B}$上的层。
:::

::: proof
设$U = \bigcup_{i \in I} U_i$是$\mathcal{B}$中的一个覆盖，其截面$s_i$在重叠处一致。选取一个有限集$J \subseteq I$，使得$j \in J$的$U_j$覆盖$U$。存在唯一的$s \in \mathcal{F}(U)$，满足对所有$j \in J$有$s|_{U_j} = s_j$。我们须证明对每个$i \in I$有$s|_{U_i} = s_i$。集合$U_i \cap U_j$对这些$j \in J$构成$U_i$在$\mathcal{B}$中的有限覆盖，且在它们上$s$限制为$s_j|_{U_i \cap U_j} = s_i|_{U_i \cap U_j}$。因此$s|_{U_i}$与$s_i$在这个有限覆盖上有相同的限制，所以它们相等。
:::

::: check chk:lrs-basis
1. 在@thm:lrs-basis的证明中，找出两个地方使用了$\mathcal{B}$对交集封闭这一性质。
2. 设$\mathcal{F}$为@ex:lrs-interval-basis关于$A = \mathbb{Z}$的层，设$W$为所有非整数的实数集合。$\mathcal{F}(W)$是什么？
3. 在@ex:lrs-two-point的空间上，对于哪些环同态$R \to K$，层是常值层$\underline{A}$？
4. sheaf 的环 $\mathcal{F}(X)$能否是零环当且仅当 $X \ne \varnothing$？此时的茎（stalks）是什么？
:::
