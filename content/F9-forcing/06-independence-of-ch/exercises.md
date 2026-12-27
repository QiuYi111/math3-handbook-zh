---
title: 练习
---

在这些练习中，$M$是ZFC的一个可数传递模型。

::: exercise exr:cnch-chain {level=1}
在集合$\{1, 2\}, \{2, 3\}, \{3, 4\}, \{4, 5\}, \{5, 6\}, \{6, 7\}, \{7, 8\}$中找一个含三个成员的Δ-系统。它的根可以非空吗？这个族中一个Δ-系统最多可以有多少个成员？
:::

::: exercise exr:cnch-countable-family {level=1}
1. 证明族$\{0\}, \{0, 1\}, \{0, 1, 2\}, \dots$中不含由三个成员组成的Δ-系统，因此也不含无限的Δ-系统。
2. 设$n \in \omega$，设$(A_i)_{i \in I}$是至多含$n$个元素的无限集族。证明存在无限的$J \subseteq I$，使$(A_i)_{i \in J}$是Δ-系统。你的证明在哪里用到了界$n$？
:::

::: exercise exr:cnch-collapse-antichain {level=1}
在$\operatorname{Fn}(\omega, \omega_1)$中找一个大小为$\aleph_1$的反链。然后找一个这个大小、且每个条件恰有两个元素的*极大*反链。为什么不存在大小为$\aleph_2$的反链？
:::

::: exercise exr:cnch-aleph-three {level=1}
设 GCH 在$M$中成立，并设$G$在$M$上是关于$\operatorname{Fn}(\omega_3^M \times \omega, 2)$的脱殊集。$M[G]$中的$2^{\aleph_0}$是什么？在$M[G]$中，$M$里有多少个实数，又有多少个不属于它？
:::

::: exercise exr:cnch-power-omega-one {level=2}
设 GCH 在 $M$中成立，且 $G$在 $\operatorname{Fn}(\omega_2^M \times \omega, 2)$上关于 $M$为通用。证明 $2^{\aleph_1} = \aleph_2$在 $M[G]$中成立。因此 $\omega$与 $\omega_1$在其中具有同样多的子集。$2^{\aleph_2}$在 $M[G]$中是什么？
:::

::: exercise exr:cnch-aleph-omega-rows {level=2}
设$\kappa$是$M$的一个无限基数，并设$G$在$M$上是关于$\operatorname{Fn}(\kappa \times \omega, 2)$的脱殊集。没有其他假设。

1. 证明$M[G]$中的$2^{\aleph_0}$是$M$称为$\kappa^{\aleph_0}$的那个基数。
2. 设$2^{\aleph_0} = \aleph_{\omega + 5}$在$M$中成立，并设$\kappa = \omega_\omega^M$。$M[G]$中的$2^{\aleph_0}$是什么？
:::

::: exercise exr:cnch-perfect-set {level=2}
设$c$是$M$上的一个 Cohen 实数。树$T \subseteq 2^{< \omega}$是*完美的*，如果它非空，且$T$中的每个元素在$T$中都有两个不相容的延拓。证明$M[c]$中含有一棵完美树$T$，使得每个$x \in [T]$都是$M$上的 Cohen 实数。
:::

::: exercise exr:cnch-null-sets {level=2}
设$c$是$M$上的一个 Cohen 实数。

1. 证明：如果树$T \in M$且$[T]$的测度为零，则$c \notin [T]$；因此$c$不属于任何代码在$M$中的零测闭集。
2. 找出一个测度为零、包含$c \in H$、并且在$M$中有编码的集合$H$。该编码是$M$中由有限词序列组成的序列$s$。它指明了哪些集合$N_s$覆盖$H$。
:::

::: exercise exr:cnch-ch-stays {level=2}
设$c$是$M$上的一个科恩实数。证明$2^{\aleph_0}$在$M$和$M[c]$中是同一个基数。因此，若连续统假设在$M$中成立，则它在$M[c]$中也成立。在这种情况下，证明$M[c]$有一个大小为$2^{\aleph_0}$且测度为零的实数集合，它包含$M$中的所有实数。
:::

::: exercise exr:cnch-stationary {level=2}
设$\mathbb{P}$在$M$中满足 ccc，且设$G$在$\mathbb{P}$上关于$M$是通用的。

1. 设$C \in M[G]$是$\omega_1$中的闭无界集。证明存在$\omega_1$中的闭无界集$D \in M$，满足$D \subseteq C$。
2. 设$S \in M$是$\omega_1$在$M$中的驻留子集。证明$S$在$M[G]$中是驻留的。
:::

::: exercise exr:cnch-diamond {level=2}
设$\mathbb{P} = \operatorname{Fn}(\omega_1, 2, \omega_1)^M$，设$G$在$\mathbb{P}$上关于$M$是通用的，且设$g = \bigcup G$。对于$\alpha < \omega_1$，设$A_\alpha = \{\xi < \alpha : g(\alpha + \xi) = 1\}$。证明$(A_\alpha : \alpha < \omega_1)$是$M[G]$中的钻石序列。因此$\Diamond$在$M[G]$中成立，且由@thm:gchl-suslin-tree可知$M[G]$中存在一个Suslin树。
:::

::: exercise exr:cnch-no-list {level=2}
设$N$和$A = \{a_n : n \in \omega\}$如@sec:cnch-symmetric所述。

1. 直接证明：@ex:cnch-list-name中的名称$\dot{\ell}$没有支撑。为什么这还不能证明列表$n \mapsto a_n$不在$N$中？
2. 证明$A \in N$，且$N$中每个函数$f: \omega \to A$的值域有限。
3. 证明在$N$中，集合$A$不是一列有限集$(F_n)_{n \in \omega}$的并。
:::

::: exercise exr:cnch-continuity {level=3}
证明在$N$中存在一个点$b \in \mathbb{R}$和一个函数$f: \mathbb{R} \to \mathbb{R}$，具有以下两个性质：$f(x_n) \to f(b)$对每个满足$x_n \to b$的序列都成立；$f$在$b$处不连续。通常用来证明这不可能的那个证明，在哪里用到了选择公理？
:::

::: exercise exr:cnch-one-real {level=3}
设 $\kappa$ 是 $M$ 的一个无穷基数，且 $G$ 关于 $M$ 在 $\operatorname{Fn}(\kappa \times \omega, 2)$ 上是广义的。证明每个 $x \subseteq \omega$ 属于 $M[G]$ 时，也属于某个关于 $M$ 的 Cohen 实 $c \in M[G]$ 所生成的 $M[c]$。
:::

::: exercise exr:cnch-aleph-omega-one {level=3}
设 GCH 在$M$中成立，并设$\kappa = \omega_{\omega_1}^M$为所有满足$\alpha < \omega_1^M$的$\omega_\alpha^M$的上确界。

1. 在$M$中证明$\kappa^{\aleph_0} = \kappa$。不要对$\kappa$使用@prop:cof-gch-powers。想一想：函数$\omega \to \kappa$的值域可能在哪里？
2. 结论：若ZF一致，则ZFC加上$2^{\aleph_0} = \aleph_{\omega_1}$也一致。因此连续统可以是一个奇异基数。
3. 证明在 $M[G]$ 中，$2^{\aleph_1} = \aleph_{\omega_1 + 1}$ 成立，且 $G$ 在 $\operatorname{Fn}(\kappa \times \omega, 2)$ 上为一般情形。
:::

::: exercise exr:cnch-linear-order {level=4 source=halpernlevy1971}
Halpern 和 Lévy 证明了在$N$中每个布尔代数都有一个素理想。他们的证明较长，我们不予给出。在 ZF 中，素理想定理蕴涵每个集合都有一个线性序。本题直接证明$N$中的最后一条结论。我们使用@sec:cnch-symmetric中的记号。对有限集$E \subseteq \omega$，令$p \restriction E$为条件$p$在$E$的各行中的部分。

1. 设$E$为$\bar{\tau}$中所有名称的支撑。证明$p \Vdash_N \varphi(\bar{\tau})$蕴含$p \restriction E \Vdash_N \varphi(\bar{\tau})$。
2. 设$x \in N$是$\mathrm{HS}$中一个带支撑$E_1$的名称的值，也是一个带支撑$E_2$的名称的值。证明$x$是$\mathrm{HS}$中一个带支撑$E_1 \cap E_2$的名称的值。因此，存在一个最小的有限集$e(x)$，它能支撑一个以$x$为值的名称。
3. 设$X \in N$。找出一个序数$\alpha$和一个函数$K \in N$，具有以下两个性质。函数$K$的自变量是数对$(s, \xi)$，其中$s$是$A$中互不相同的元素组成的有限序列，且$\xi < \alpha$。对每个$x \in X$以及$x$的每个名称的每个支撑$E$，都存在自变量$(s, \xi)$，满足$K(s, \xi) = x$，使得$s$的各项恰为满足$n \in E$的$a_n$。
4. 在$N$中，存在从$X$到$A^{< \omega} \times \alpha$的一一对应函数，其中$A^{< \omega}$是$A$中有限序列的集合。由此可得，$X$在$N$中具有线性序。
5. 为何这不与@thm:cnch-no-choice相矛盾？
:::

::: exercise exr:cnch-largest {level=2 compute=true}
使用程序包`examples/F9/cohen`，或自己编写程序。

1. 求$3, 4, 5, 6$和$7$个点上的最大两元素集族（不含三个成员组成 Δ-系统）的大小；并求$4$、$5$和$6$个点上的三元素集族的同样结果。
2. $6$个点上的三元素集族，其个数小于$20$。解释原因。然后检查@ex:cnch-twenty中由$20$个三元组组成的集族，并验证：其$12$个点上的任何其他三元组，都与其中两个成员组成 Δ-系统。
:::

::: exercise exr:cnch-lean {level=2 lean=true}
在 Lean 中证明两元素集的有限 Δ-系统引理：若`F : Finset (Finset ℕ)`至少有七个成员，且每个成员有两个元素，则`F`有三个不同的成员`A`、`B`、`C`，满足`A ∩ B = A ∩ C`和`A ∩ B = B ∩ C`。按@sec:cnch-delta-system开头的证明来做。
:::

## 谈谈它

- *向朋友解释。*一个可数集合$M[G]$里含有“$\aleph_2$个实数”。请不用“力迫”这个词，解释这句话是什么意思。
- CH 现在是已解决、未解决，还是个坏问题？为每种答案收集一个论据。
- *讲一讲。*在每张卡片上写$1$到$6$中两个不同的数，同一对不许写两张卡片。需要多少张卡片，才能保证有三张卡片要么有一个公共的数，要么两两不相交？请让小组找出这两个三角形。
- 项目：画一个$4$行$20$列的表格。用抛硬币的结果填满它，并在每一对行中标记第一个不同的位置。要看出所有行都不同，你需要查看多少个表项？
