---
title: 链条件的平方
---

两个闭偏序集的乘积是闭的。两个ccc偏序集的乘积是否仍是ccc？$\mathbb{P} \times \mathbb{Q}$中的反链是一组有序对，其中任意两个有序对在第一坐标或第二坐标上不相容。因此，第一坐标和第二坐标都不必构成反链。我们先考察一个更强的、安全的性质，再考察一个失败的乘积。

::: definition def:pcar-knaster (Knaster性质)
如果$\mathbb{P}$的每个不可数子集都有一个由两两相容的元素构成的不可数子集，则说强制偏序集$\mathbb{P}$具有**Knaster性质**。
:::

这推出ccc：不可数反链中没有两个相容的元素。该定义也适用于族。设$(p_i)_{i \in I}$是一个族，其指标集$I$不可数。如果对不可数多个$i$，某个条件都出现，则这些$i$就够了。若不是，则集合$\{p_i : i \in I\}$不可数，我们对一个由两两相容的元素构成的不可数子集，为它的每个元素选取一个$i$。因此存在不可数的$K \subseteq I$，使得任意两个满足$i, j \in K$的$p_i, p_j$都相容。

::: proposition prop:pcar-knaster (乘积与Knaster性质)
设$\mathbb{P}$和$\mathbb{Q}$为强制偏序集，且设$\mathbb{P}$具有Knaster性质。

1. 如果$\mathbb{Q}$具有ccc，则$\mathbb{P} \times \mathbb{Q}$具有ccc。
2. 如果$\mathbb{Q}$具有Knaster性质，则$\mathbb{P} \times \mathbb{Q}$也具有。因此，具有Knaster性质的偏序集的有限乘积也具有Knaster性质。
3. 对所有集合$I$和所有非空可数集合$J \ne \emptyset$，偏序集$\operatorname{Fn}(I, J)$具有Knaster性质。
:::

::: proof
设$((p_i, q_i))_{i < \omega_1}$是乘积的条件族。取一个不可数$K \subseteq \omega_1$，使得对$i \in K$中的$p_i$两两相容。

*第一部分.* 假设有序对$(p_i, q_i)$两两不相容。对$K$中的$i \ne j$，条件$p_i$和$p_j$相容，所以$q_i \perp q_j$。于是$\{q_i : i \in K\}$是$\mathbb{Q}$中的不可数反链。这是矛盾。

*第二部分.* 取一个不可数$K' \subseteq K$，使得对$i \in K'$中的$q_i$两两相容。那么对$i \in K'$中的$(p_i, q_i)$两两相容。一般情形由对因子个数的归纳得出。

*第三部分.* 设$X$是一个不可数条件集。由@lem:cnch-delta-system，某个不可数$X' \subseteq X$的定义域构成一个以有限根$R$为根的Δ-系统。从$R$到$J$的函数只有可数多个。因此对某个$s: R \to J$，满足$p \restriction R = s$的$p \in X'$的集合是不可数的。其中任意两个都相容。这正是@rem:cnch-pairwise-compatible所说的。
:::

所以柯恩的偏序集是安全的：$\operatorname{Fn}(I, 2)$与任何ccc偏序集的乘积都具有ccc。

## 树作为偏序集

现在我们要一个没有Knaster性质的ccc偏序集。Suslin树是个好候选，因为它高度为$\omega_1$，且没有不可数反链。设$T$是正规Suslin树（@def:gchl-normal-tree）。把它倒过来：$\mathbb{P}_T$是集合$T$，其中$s \le t$当且仅当$t \le_T s$。因此，节点在树中越高，条件越强。根是最大元。

在 $\mathbb{P}_T$ 中，节点 $s$ 和 $t$ 是兼容的，当且仅当它们在 $T$ 中是可比较的。如果 $s \le_T t$，则 $t$ 是一个公共扩展。反之，如果 $r$ 同时位于两者之上，则 $s$ 和 $t$ 属于 $r$ 及其下方或等于它的良序节点集合。因此，“反链”在树和偏序集中具有相同的含义。

::: proposition prop:pcar-suslin-square (一棵Suslin树及其平方)
设$T$是正规Suslin树。

1. $\mathbb{P}_T$是无原子的ccc偏序集，但不具有Knaster性质。
2. $\mathbb{P}_T \times \mathbb{P}_T$不具有ccc。
3. 设$T \in M$是$M$中的正规Suslin树，设$G$是$M$上的$\mathbb{P}_T$的泛滤子。则$\omega_1^{M[G]} = \omega_1^M$，且$G$是$T$的不可数分支。所以$T$在$M[G]$中不是Suslin树。
:::

::: proof
*第二部分.* 每个$t \in T$有两个不同的直接后继$t_0$和$t_1$。它们在同一层，所以不可比。我们证明：对$t \in T$中的$(t_0, t_1)$两两不相容，如@fig:pcar-suslin-square所示。设$t \ne u$，并假设$(t_0, t_1)$和$(u_0, u_1)$相容。则$t_0$和$u_0$可比，且$t_1$和$u_1$可比。

*情形1：$t$和$u$不可比。* $t_0, u_0$中的一个大于或等于另一个。它同时大于$t$和$u$。因此$t$和$u$可比，矛盾。

*情形2：$t <_T u$。* 节点$t_0$和$t_1$不可比，所以$u$不能同时大于或等于两者。取$i \in \{0, 1\}$，使得$t_i \not\le_T u$。节点$t_i$和$u_i$可比，其中较大者$r$大于或等于$t_i$，同时大于$u$。所以$t_i$和$u$可比，从而$u <_T t_i$。于是$t <_T u <_T t_i$。但$t_i$是$t$的直接后继，矛盾。情形$u <_T t$交换名称后同理。

这些有序对彼此不同，构成反链。由于$T$不可数，它们共有$\aleph_1$个。

*第一部分.* 两个直接后继表明$\mathbb{P}_T$是无原子的。$\mathbb{P}_T$中的反链是$T$中的反链，因此可数。若$\mathbb{P}_T$具有Knaster性质，则由@prop:pcar-knaster，它的平方具有ccc。

*第三部分.* 由第一部分和@thm:cnch-ccc-cardinals可知，$\omega_1$得以保持。滤子$G$中的任意两个元素是相容的，因此在$T$中可比较。对于$\alpha < \omega_1$，高度至少为$\alpha$的节点集合是稠密的，因为$T$是正常的。所以$G$包含一个高度至少为$\alpha$的节点。它包含该节点的所有下方节点，因此$G$与每一层都相交。故$G$是一个不可数链，且与每一层都相交。
:::

::: figure fig:pcar-suslin-square {fig=f9-pcar-suslin-square width=0.9}
一棵正规树的一部分，根在底部。左图：一个节点$t$，一个更高的节点$u$，以及它们各自的直接后继。节点$u$不在节点$t_1$之上，因此$t_1$和$u_1$不可比。右图：粗线是一条分支，它由泛型滤子给出。在这条分支的每个节点处，各标出一个不在分支上的后继；被标出的节点构成一个反链。
:::

::: example ex:pcar-suslin-tree (一棵树，一条枝，一个反链)
还有另一种方式来看第2部分。用第一个$\mathbb{P}_T$的力得到一个分支$G$，如@fig:pcar-suslin-square右边所示。对每个$t \in G$，取$t$的一个直接后继$t'$，且该后继不在$G$中。节点$t'$带有$t \in G$是两两不可比较的：如果$t <_T u$在$G$中，则$t$在$u'$下的直接后继在$G$中，因此它不是$t'$。故$t'$不在$u'$之下。而$u'$也不在$t'$之下，因为它更高。所以在$M[G]$中，偏序集$\mathbb{P}_T$有一个不可数的反链。ccc在$M$中成立，在$M[G]$中不成立。

由@thm:pcar-product可知，用平方作力迫，就是指先由$M$对$\mathbb{P}_T$作力迫，再由$M[G]$对$\mathbb{P}_T$作力迫。第二步已经不再是ccc力迫了。这是一般的原因：链条件依赖于模型。
:::

若$\Diamond$成立，则存在一个Suslin树（@thm:gchl-suslin-tree），因而也存在一个正规的Suslin树（@lem:gchl-normal-tree）。因此，有些两个ccc偏序集的乘积不具有ccc性质。特别地，这对于$\mathbf{L}$也是如此。如果ZFC相容，那么ZFC不能证明ccc偏序集的乘积具有ccc性质，也不能证明其反面。【9.4】节表明，在$\aleph_1$的马丁公理下，每个ccc偏序集都具有Knaster性质。在这样的模型中，任意两个ccc偏序集的乘积都具有ccc性质，并且不存在Suslin树。

::: check chk:pcar-knaster
1. 证明每一个可数偏序集都具有Knaster性质。
2. 在证明的第2种情形中，设$u = t_0$。证明取的是哪一个$i$？为什么$(t_0, t_1)$和$(u_0, u_1)$不行？
3. $\mathbb{P}_T \times \operatorname{Fn}(\omega, 2)$是否有ccc？
4. 在第3部分的$M[G]$中，$\omega_2$和$M$相同吗？
:::
