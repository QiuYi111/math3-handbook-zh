---
title: 答案与解法
---

## 自我检测

::: answer chk:cnch-opening
1. 恰好一个：加上配对$((1, 1), 1)$。在第$0$列，两行都已确定并且一致。在第$2$列，两个位置都为空，而一个新配对在那里并不显示出差别。
2. 设$s$是一个有限序列。条件$p$的集合（其中某个$\alpha < \kappa$对所有$i < |s|$都满足$p(\alpha, i) = s(i)$）属于$M$。它是稠密的，因为我们可以把$s$写进给定条件中为空的一行里。所以$G$与它相交。
3. 例如，“配对$(g(0, 0), g(0, 1))$是什么？”四个条件是$\{((0, 0), i), ((0, 1), j)\}$，其中$i, j \in \{0, 1\}$。
4. 第一个和第三个成立。对于第一个，在$M$中可数的序数在$M[G]$中也可数，所以$\omega_1^{M[G]}$不会更小。对于第三个，$\omega_2^M$是可数集$M$的子集。第二个对$\operatorname{Fn}(\omega, \omega_1^M)$不成立。
:::

::: answer chk:cnch-delta-system
1. 集合$\{1, 2, 3\}, \{1, 5, 6\}, \{1, 7, 8\}$构成一个以$\{1\}$为根的Δ-系统。在$\{1, 2, 3\}$的位置上，也可以取$\{1, 2, 4\}$或$\{1, 3, 4\}$。
2. 取形如$\alpha = \omega^2 \cdot \gamma$的集合，其中$\gamma < \omega_1$。如果$\alpha < \beta$是其中两个，那么$\alpha + \omega < \beta$，所以$B_\alpha \cap B_\beta = \emptyset$。根是空集。这个族中没有非空根的不可数Δ-系统，因为每个点只出现在可数多个集合中。
3. 在句子“从$R$到$J$的函数只有可数多个”中。
4. 第一个具有这一性质，因为$J = \omega$是可数的。第二个不具有这一性质，由命题的第2部分可知。$I = 3$是有限的也无济于事。
:::

::: answer chk:cnch-cardinals
1. $F(2) = \{1\}$，因为$p$决定了第$2$行的前两个元素。$F(5) = \{0, 1, 2, 3\}$，因为第一个$1$位于第$3$列或更靠前的位置。
2. 在条件的选择$q_b$中。定理中我们还使用了可数个可数集的并仍然是可数集这一事实。
3. 集合$F(a)$在$M$中至多有$\aleph_1$个元素。对于$\kappa = \omega_1^M$，第1步不成立，因为大小为$\aleph_1$的$\omega_1$子集可以无界。对于$\kappa = \omega_2^M$，它成立：大小为$\aleph_1$的集合在正则基数$\omega_2$中有界。因此这个偏序集保持$\omega_2^M$以及所有更大的基数。
4. 不。设$X \in M[G]$是函数$f: \omega \to \beta$对某个序数$\beta \in M$的值域。由引理，$X \subseteq \bigcup_n F(n)$。这个集合属于$M$，并且在$M$中是可数的。
:::

::: answer chk:cnch-theorem
1. $M[G]$是ZFC的模型，其基数与$M$相同，并且$2^{\aleph_0} \ge \aleph_2$在其中成立。甚至$2^{\aleph_0} \ge \aleph_7$也成立，因为$M$的$\aleph_7$个实数仍然存在。所以CH在$M[G]$中不成立，正如它在$M$中不成立一样。
2. 它需要相对化与绝对性（第1.2至1.5节），可数传递模型（第1.7节），以及偏序集和通用滤子（第4章）。它还需要名字、forcing定理和走向一致性的一步（第5章），以及第6.1至6.3节。它不需要第2章和第3章。模型$\mathbf{L}$只用于另一半内容。
3. $M[G]$的实数对我们来说是可数的，因为我们有一份$M[G]$之外的实数列表。句子$2^{\aleph_0} \ge \aleph_2$说的是，$M[G]$本身不包含其长度为$\omega_1$的实数列表。
4. 它们并不相同。第二个成立，因为“CH或$\neg$CH”是逻辑真理。如果ZF是一致的，那么由@thm:cnch-independence可知第一个不成立。
:::

::: answer chk:cnch-value
1. 我们取$\kappa = \omega_9^M$行。在$M$中，我们有$\aleph_5^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = \aleph_5$。Hausdorff公式给出$\aleph_6^{\aleph_0} = \aleph_6 \cdot \aleph_5 = \aleph_6$，再经过三步得到$\aleph_9^{\aleph_0} = \aleph_9$。
2. 这个偏序集是可数的，所以它至多有$2^{\aleph_0} = \aleph_1$个反链，并且至多有$\aleph_1^{\aleph_0} = \aleph_1$个好名字。恰好有$\aleph_1$个，因为对$M$中的$x \subseteq \omega$，名字$\check{x}$是好名字。所以在扩张中$2^{\aleph_0} = \aleph_1$成立。
3. $\aleph_{\omega_1}$的共尾度是$\omega_1$，而$\aleph_{\omega_1 + 1}$是正则的。两者都可能。$\aleph_{\omega + \omega}$和$\aleph_{\omega_1 + \omega}$的共尾度是$\omega$，而它们是不可能的。
4. 在反链的计数中：可数子集$\mathbb{P}$是函数$\omega \to \mathbb{P}$的值域。没有ccc时，我们只知道反链至多有$2^\kappa$个，从而得到连续统的界$2^\kappa$。这比$\kappa$大。
:::

::: answer chk:cnch-force-ch
1. 函数$g_\alpha$是$M[G]$的实数，所以由第1部分它是$M$中的元素。直接来看：决定所有满足$n \in \omega$的位置$\omega \cdot \alpha + n$的条件构成的集合是稠密的，并且$G$与它相交。这样的条件在这些位置上的部分属于$M$。
2. 对每个$\beta < \omega_1$，设$p_\beta$是$\beta$上取常值$0$的函数。一个公共扩张的定义域会是$\omega_1$，而它在$M$中不是可数的。
3. 一个条件是从$\omega_1$的可数子集到$2$的函数。它是$\omega_1 \times 2$的可数子集。所以条件至多有$\aleph_1^{\aleph_0} = \aleph_1$个，且恰好有$\aleph_1$个。
4. 我们可以选择序列$(p_n)$和值$a_n$。但并集$\bigcup_n p_n$的定义域可能是无限的，那时它就不是一个条件。
:::

::: answer chk:cnch-cohen-reals
1. 第一棵和第三棵是细树：从$s$可以走到$s1111$，或走到$s11$。第二棵是树，但不是细树，因为它包含$0$的所有扩张。
2. 对于$c'$是。设$T \in M$是细的。一个条件决定$c'$的有限多个项。我们把这些项扩展成一个序列$t \notin T$，并在偶数位置写上$t$。所以由稠密性，$c' \notin [T]$。对于$c''$否：在所有奇数位置都取$0$的序列构成$M$中的一棵细树，而$c''$是它的一条分支。
3. 测度是$2^{-6}$。在$I_5$之前有$0 + 1 + 2 + 3 + 4 + 5 = 15$个位置，所以证明使用$2^{15} = 32768$个集合$N_s$，其中$|s| = 21$。
4. 设$h(n) = \max(h_1(n), h_2(n))$。这个函数属于$M[c]$。由@prop:cnch-no-dominating的第2部分，它不支配$M$中的所有函数。所以某个$f \in M$对无穷多个$n$满足$f(n) > h(n)$。
:::

::: answer chk:cnch-symmetric
1. $\pi(q) = \{((1, 0), 1), ((0, 0), 0), ((2, 5), 1)\}$。这两个条件不相容，因为它们在位置$(0, 0)$处不同。这个证明只与满足$n'$且使$q$中对应位置为*空*的行交换$n$。
2. $\{2, 7\}$和$\{0, 1, 2\}$。对于第二个名字：把$\{0, 1, 2\}$作为集合保持不变的置换把该名字映到自身，而把$0$映到$3$的置换则不会。支撑$E$必须使得每个$\pi \in \operatorname{fix}(E)$都保持集合$\{0, 1, 2\}$。设$i \in \{0, 1, 2\}$是不在$E$中的数，并取不在$E$中的$k \ge 3$。交换$i$和$k$属于$\operatorname{fix}(E)$，并且它移动了这个名字。所以$E$包含这三个元素。
3. 这个值属于这个集合。名称没有支撑：对于每一个有限的$E$，集合外有偶数个和奇数个元素$E$，它们的交换会改变名称。
4. 不。$\dot{a}_n \in \operatorname{dom}(\dot{A})$ 这些名称没有支撑 $\emptyset$。所以 $\dot{A}$ 有支撑，但它不是*遗传*对称的。
:::

::: answer chk:cnch-computing
1. 在第一对 $\{1, 2\}, \{1, 3\}$ 中。根是 $\{1\}$，列表 $F_R$ 包含 $\{1, 2\}, \{1, 3\}, \{1, 4\}$。它们的余部互不相交。
2. 三元组 $035, 045, 125, 145, 235$ 的余部是 $03, 04, 12, 14, 23$。它们构成循环 $0 - 3 - 2 - 1 - 4 - 0$。
3. $(9^2 - 7^2) \cdot 3^2 = 32 \cdot 9 = 288$.
4. $2^m$。这样的条件决定每一列的两个条目，且这两个条目相等。如果一列中缺少一个条目，那么我们可以选取它，使得各行不同。
:::

## 练习题

::: solution exr:cnch-chain
集合 $\{1, 2\}, \{3, 4\}, \{5, 6\}$ 两两不相交。因此它们构成一个根为空的 Δ-系统。

含三个成员的系统，根不可能是非空的：根中的点属于每个成员，而每个点最多属于这七个集合中的两个。因此，这种系统的各成员两两不相交，$k$ 个成员需要 $2k$ 个点。一共有 $8$ 个点，所以 $k \le 4$。集合 $\{1, 2\}, \{3, 4\}, \{5, 6\}, \{7, 8\}$ 表明 $4$ 是可能的。
:::

::: solution exr:cnch-countable-family
1. 设 $B_n = \{0, \dots, n\}$，并设 $i < j < k$。那么 $B_i \cap B_j = B_i$ 且 $B_j \cap B_k = B_j$。这些集合互不相同，所以这三个集合不构成 Δ-系统。
2. 我们用“无限”代替“不可数”，用“有限”代替“可数”，来证明 @lem:cnch-delta-system。可能的大小只有 $n + 1$ 种。所以有无穷多个集合大小相同，我们可以假设它们的大小都是 $n$。我们对 $n$ 归纳。当 $n = 0$ 时，取 $J = I$。

   设 $n > 0$。如果某个点 $x$ 属于无穷多个 $A_i$，就从这些集合中去掉 $x$，用归纳假设，并把 $x$ 放入根中。如果每个点只属于有限多个 $A_i$，就依次选取 $i_0, i_1, i_2, \dots$。集合 $A_{i_0} \cup \dots \cup A_{i_{k - 1}}$ 是有限的，所以只有有限多个 $A_i$ 与它相交。因此存在一个 $i_k$，使得 $A_{i_k}$ 与它不相交。集合 $A_{i_k}$ 两两不相交且非空，并且 $J = \{i_k : k \in \omega\}$ 是无限的。

   这个上界用在第一步。有限多个有限集合的并集是有限的。如果所有大小都能出现，那么每个大小最多出现一次，如第1部分所示。
:::

::: solution exr:cnch-collapse-antichain
条件 $\{(0, \alpha)\}$ 两两不相容，且它们都满足 $\alpha < \omega_1$；这样的条件有 $\aleph_1$ 个。

对于第二个反链，取所有从 $\{0, 1\}$ 到 $\omega_1$ 的函数，即满足 $\alpha, \beta < \omega_1$ 的条件 $\{(0, \alpha), (1, \beta)\}$。两个不同的函数在 $0$ 或 $1$ 处不同，所以它们不相容。这样的函数有 $\aleph_1 \cdot \aleph_1 = \aleph_1$ 个。这个反链是极大的：每个条件 $p$ 都可以扩张成一个满足 $\{0, 1\} \subseteq \operatorname{dom}(q)$ 的条件 $q$，且 $q$ 扩张了 $q \restriction \{0, 1\}$。所以 $p$ 与某个成员相容。

一个条件是$\omega \times \omega_1$的一个有限子集。这个集合的大小为$\aleph_1$，它有$\aleph_1$个有限子集。因此整个偏序集的大小为$\aleph_1$。
:::

::: solution exr:cnch-aleph-three
基数 $\omega_3^M$ 在 $M$ 中是正则的，所以它的共尾性是不可数的；在 $M$ 中，GCH 给出 $\aleph_3^{\aleph_0} = \aleph_3$（@prop:cof-gch-powers 的第3部分）。由 @thm:cnch-continuum 可知，在 $M[G]$ 中 $2^{\aleph_0} = \aleph_3$。

在$M$中，$\omega_1$与实数集$M$之间存在双射关系。它出现在$M[G]$中，且$\omega_1$在那里也相同。因此，恰好$\aleph_1$个实数属于$M[G]$中的$M$。如果仅有$\aleph_2$个或更少的实数不在$M$中，那么$M[G]$将至多包含$\aleph_1 + \aleph_2 = \aleph_2$个实数。所以有$\aleph_3$个实数不在$M$中。
:::

::: solution exr:cnch-power-omega-one
$M$ 和 $M[G]$ 的基数相同。由 @thm:cnch-continuum 可知，在 $M[G]$ 中 $2^{\aleph_0} = \aleph_2$ 成立，所以 $2^{\aleph_1} \ge \aleph_2$。

另一个方向，我们数 $\omega_1$ 的子集在 $M$ 中的好名称。共有 $\aleph_2$ 个条件，每个反链都是可数的，所以反链至多有 $\aleph_2^{\aleph_0} = \aleph_2$ 个。$\omega_1$ 的一个子集的好名称，是长度为 $\omega_1$ 的反链序列。所以好名称至多有 $\aleph_2^{\aleph_1}$ 个；因为 $\aleph_1 < \operatorname{cf} \aleph_2$，由 @prop:cof-gch-powers 的第3部分，这就是 $\aleph_2$。由 @prop:fnam-nice-names 可知，$M[G]$ 中 $\omega_1$ 的每个子集都是这些名称中某一个的值。这些名称的列表在 $M$ 中，所以在 $M[G]$ 中有一个从 $\omega_2$ 到 $\mathcal{P}(\omega_1)$ 的满射。

*$2^{\aleph_2}$ 的值。* 同样，在 $M$ 中由 GCH，$\omega_2$ 的子集至多有 $\aleph_2^{\aleph_2} = \aleph_3$ 个好名称。所以在 $M[G]$ 中 $2^{\aleph_2} \le \aleph_3$，由康托尔定理得 $2^{\aleph_2} = \aleph_3$。
:::

::: hint exr:cnch-aleph-omega-rows
在 $M[G]$ 中，我们有 $2^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} \ge \kappa^{\aleph_0}$。
:::

::: solution exr:cnch-aleph-omega-rows
1. 设$\mu$是$M$所称的$\kappa^{\aleph_0}$。在$M$和$M[G]$中，基数是相同的。

   *至多 $\mu$。* 在 $M$ 中，有 $\kappa$ 个条件，至多 $\mu$ 个反链，以及至多 $\mu^{\aleph_0} = \mu$ 个 $\omega$ 的子集的好名称。如同 @thm:cnch-continuum 的证明中一样，在 $M[G]$ 中 $2^{\aleph_0} \le \mu$。

   *至少 $\mu$。* 我们在 $M[G]$ 中工作。由 @thm:cnch-not-ch 得 $2^{\aleph_0} \ge \kappa$。所以 $2^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} \ge \kappa^{\aleph_0}$，其中最后一个幂是 $M[G]$ 中的幂。从 $\omega$ 到 $\kappa$ 的所有函数的集合，包含在 $M$ 中的那些函数，而这些函数有 $\mu$ 个。所以 $\kappa^{\aleph_0} \ge \mu$。
2. 由第1部分，我们计算 $\aleph_\omega^{\aleph_0}$ 在 $M$ 中的值。它至少是 $2^{\aleph_0} = \aleph_{\omega + 5}$。它至多是 $\aleph_{\omega + 5}^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = \aleph_{\omega + 5}$。所以在 $M[G]$ 中 $2^{\aleph_0} = \aleph_{\omega + 5}$：新加的行不改变连续统。
:::

::: hint exr:cnch-perfect-set
条件 $\operatorname{Fn}(2^{< \omega}, 2^{< \omega})$ 给出一个函数 $d$，它在树 $2^{< \omega}$ 的每个节点上写下一个有限词。沿分支 $y$ 读出这些词，并在它们之间写下 $y$ 的数字。
:::

::: solution exr:cnch-perfect-set
*一个脱殊函数 $d$。* 设 $\mathbb{Q} = \operatorname{Fn}(2^{< \omega}, 2^{< \omega})$。这个偏序集和 $\operatorname{Fn}(\omega, 2)$ 在 $M$ 中可数，并且在两者中，每个条件都有两个不相容的扩张。在 $M$ 中应用 @thm:fpos-countable-atomless，得到从 $\omega^{< \omega}$ 到这两个偏序集的稠密嵌入。两次使用 @prop:fnam-dense-embedding，存在 $\mathbb{Q}$ 上的滤子 $H$，它在 $M$ 上是脱殊的，且 $M[H] = M[c]$。设 $d = \bigcup H$。它是从 $2^{< \omega}$ 到 $2^{< \omega}$ 的函数。

*这棵树。* 对 $s \in 2^n$，令 $w(s)$ 为有限词
$$ w(s) = d(\emptyset)\; s(0)\; d(s \restriction 1)\; s(1)\; d(s \restriction 2) \dots s(n - 1)\; d(s) . $$
如果 $s \subseteq s'$，那么 $w(s) \subseteq w(s')$。词 $w(s0)$ 和 $w(s1)$ 分别以 $w(s)0$ 和 $w(s)1$ 开头，所以它们不相容。设 $T \in M[c]$ 为词 $w(s)$ 的所有初始段组成的集合。它是一棵树，并且它的每个元素都是某个 $w(s)$ 的初始段，所以它在 $T$ 中有不相容的扩张 $w(s0)$ 和 $w(s1)$。因此 $T$ 是完美的。

*分支。* 设 $x \in [T]$。对每个 $n$，对 $s \in 2^n$ 的词 $w(s)$ 是 $x$ 的初始段。为看出这一点，对 $n$ 归纳。$n = 0$ 的情形成立，因为 $T$ 的每个长元素都以 $d(\emptyset)$ 开头。如果 $w(s) \subseteq x$ 且 $s \in 2^n$，那么 $x$ 的下一个数字 $i$ 给出 $w(si) \subseteq x$，因为 $T$ 的每个以 $w(s)i$ 开头的长元素都以 $w(si)$ 开头。

*每条分支都是科恩实数。* 设 $S \in M$ 是稀疏树。设 $D$ 是满足以下条件的 $p \in \mathbb{Q}$ 组成的集合：存在 $n$ 具有两条性质。条件 $p$ 决定 $d$ 在所有长度至多为 $n$ 的序列上的值，并且 $p$ 对 $s \in 2^n$ 给出的词 $w(s)$ 全都在 $S$ 之外。集合 $D$ 属于 $M$。我们证明它是稠密的。设 $p$ 是条件。选 $n$ 大于 $\operatorname{dom}(p)$ 中每个序列的长度。将 $p$ 用值 $\emptyset$ 扩张到所有长度小于 $n$ 且未定义的序列上。现在，对每个 $s \in 2^n$ 序列 $2^n$，词 $w(s)$ 除最后一部分 $d(s)$ 外都已知。因为 $S$ 是稀疏的，我们可以选 $d(s)$，使得 $w(s) \notin S$。新条件属于 $D$。

所以 $H$ 与 $D$ 相交。设 $n$ 为这个条件对应的数。每个 $x \in [T]$ 都以某个 $s \in 2^n$ 的 $w(s)$ 开头，并且 $w(s) \notin S$。所以 $x \notin [S]$。这对每个 $S \in M$ 都成立；由 @thm:cnch-cohen-real 可知，$x$ 是 $M$ 上的科恩实数。
:::

::: solution exr:cnch-null-sets
1. 我们证明 $T$ 是稀疏的。如果不是，那么某个 $s$ 的所有扩张都在 $T$ 中，并且由 @lem:cnch-nowhere-dense 的证明得 $N_s \subseteq [T]$。于是 $N_s$ 的测度为零。映射 $x \mapsto \sum_n x(n) 2^{-n-1}$ 把 $N_s$ 映到长度为 $2^{-|s|}$ 的闭区间，并且把零测集映到零测集。这与 @thm:leb-interval-not-null 矛盾。所以 $T$ 是稀疏的；由 @thm:cnch-cohen-real 得 $c \notin [T]$。
2. 设$I_n$为@prop:cnch-ground-null证明中的方块。设$Z_n$为所有具有$x(k) = 0$性质的$x \in 2^\omega$的集合，且对所有$k \in I_n$成立，以及
   $$ H = \bigcap_m \bigcup_{n \ge m} Z_n . $$
   集合 $Z_n$ 是若干个集合 $N_s$ 的有限并集，这些集合的测度之和为 $2^{-(n + 1)}$。因此，$\bigcup_{n \ge m} Z_n$ 被测度和为 $2^{-m}$ 的集合 $N_s$ 所覆盖，且 $H$ 的测度为零。由这些有限词 $s$ 构成的序列 $m$ 属于 $M$，因为它在其中被定义。这就是编码。现在 $c \in H$：对于每个 $m$，满足条件 $p$ 且对所有 $k \in I_n$ 有 $p(k) = 0$，对某个 $n \ge m$ 成立的条件集合，在 $M$ 中是稠密的。

   因此，“不含编码属于$M$的空集的成员”对科恩实数不成立。具有这种性质的实数称为$M$上的*随机实数*。它们来自另一个偏序集。
:::

::: solution exr:cnch-ch-stays
一个双射 $\omega \times \omega \to \omega$ 在 $M$ 中，给出了 $\operatorname{Fn}(\omega \times \omega, 2)$ 与 $\operatorname{Fn}(\omega, 2)$ 在 $M$ 中的同构。因此，$M[c]$ 是如 @exr:cnch-aleph-omega-rows 所示的扩张，具有 $\kappa = \omega$。根据该题目的第1部分，$2^{\aleph_0}$ 为 $M[c]$ 的基数，被 $M$ 称为 $\aleph_0^{\aleph_0}$，这就是 $2^{\aleph_0}$ 与 $M$ 的基数。

若$M$成立，则$2^{\aleph_0} = \aleph_1$在$M$及$M[c]$中成立，且$\aleph_1$在两者中具有相同的基数。集合$2^\omega \cap M$在$M[c]$中具有大小$\aleph_1 = 2^{\aleph_0}$，由$M$中的双射可知。它具有测度零，依据@prop:cnch-ground-null。旧实数的个数与所有实数相同，且构成一个测度为零的集合。
:::

::: hint exr:cnch-stationary
近似求出将$\alpha$映射到$C$上方$\alpha$的最小元素的函数。
:::

::: solution exr:cnch-stationary
由@thm:cnch-ccc-cardinals可知，$\omega_1$在$M$与$M[G]$中是相同的序数。

1. 在$M[G]$中，对$\alpha < \omega_1$，设$f(\alpha)$为$C$中大于$\alpha$的最小元素。由@lem:cnch-approximation可知，存在一个$F \in M$，使得$f(\alpha) \in F(\alpha) \subseteq \omega_1$且$F(\alpha)$在$M$中可数。我们在$M$中工作。$\omega_1$的可数子集有上界，因此存在一个$h(\alpha) < \omega_1$，大于$F(\alpha)$的所有元素。令
   $$ D = \{\delta < \omega_1 : \delta > 0 \text{ is a limit ordinal, and } h(\alpha) < \delta \text{ for each } \alpha < \delta\} . $$
   小于$\omega_1$的$D$中元素的上确界属于$D$。因此$D$是闭的。为说明$D$无界，设$\delta_0 < \omega_1$。选取$\delta_{n + 1} > \delta_n$，使其大于所有满足$\alpha \le \delta_n$的$h(\alpha)$。这是可行的，因为这样的序数只有可数多个。于是$\sup_n \delta_n \in D$。所以$D$是$M$中的俱乐部。它也是$M[G]$中的俱乐部，因为“在$\omega_1$中闭且无界”是$D$和$\omega_1$的一个$\Delta_0$性质。

   设 $\delta \in D$。对于 $\alpha < \delta$，我们有 $\alpha < f(\alpha) < h(\alpha) < \delta$，且 $f(\alpha) \in C$。所以 $C$在 $\delta$中无界，且 $\delta \in C$因为 $C$是闭集。因此 $D \subseteq C$。
2. 设$C \in M[G]$是$\omega_1$中的一个俱乐部。取部分1中的$D$。由于$S$在$M$中是平稳的，集合$S \cap D$非空。因此$S \cap C$非空。
:::

::: hint exr:cnch-diamond
给定一个集合$A \subseteq \omega_1$和一个俱乐部$C$的名称，构造$p_0 \ge p_1 \ge \dots$，使得$q = \bigcup_n p_n$知道$A \cap \delta$，并且迫使$\delta \in C$，其中$\delta$是满足$\operatorname{dom}(q) \subseteq \delta$的极限序数。你还能向$q$添加什么？
:::

::: solution exr:cnch-diamond
由@thm:cnch-force-ch的第一部分可知，$\omega_1$在$M$和$M[G]$中相同。序列$(A_\alpha)$由$g$定义，因此它属于$M[G]$且属于$A_\alpha \subseteq \alpha$。设$A \subseteq \omega_1$，设$C$为$\omega_1$中的一个俱乐部，二者均在$M[G]$中。我们寻找一个$\delta \in C$，使其满足$A \cap \delta = A_\delta$。

设$\dot{A}$和$\dot{C}$是两个集合的名称，并设$p \in G$迫使$\dot{A} \subseteq \check{\omega}_1$且$\dot{C}$是$\check{\omega}_1$中的俱乐部。设$r \le p$。我们在$r$之下构造一个条件。

两小步。我们在$M$中工作。设$q \le p$和$\beta < \omega_1$。

- 存在$q' \le q$和$a \in M$，使$q' \Vdash \dot{A} \cap \check{\beta} = \check{a}$成立。设$H$是包含$q \in H$的脱殊滤子。集合$\dot{A}_H \cap \beta$是可数序数的子集。因此，$M$中的一个双射把它变成从$\omega$或从自然数到$2$的函数；由定理的第1部分，它属于$M$。所以某个条件$q' \in H$迫使对某个$a \in M$有$\dot{A} \cap \check{\beta} = \check{a}$，并且我们可以取它在$q$之下。
- 存在$q' \le q$和$\gamma$，使$\beta < \gamma < \omega_1$和$q' \Vdash \check{\gamma} \in \dot{C}$成立。这是因为$p$迫使$\dot{C}$无界。

*序列。* 设$p_0 = r$，并设$\delta_0 < \omega_1$满足$\operatorname{dom}(r) \subseteq \delta_0$。若给定$p_n$和$\delta_n$，就使用这两个步骤。我们得到$p_{n + 1} \le p_n$、一个集合$a_n$和一个序数$\gamma_n > \delta_n$，满足
$$ p_{n + 1} \Vdash \dot{A} \cap \check{\delta}_n = \check{a}_n \wedge \check{\gamma}_n \in \dot{C} . $$
设$\delta_{n + 1} < \omega_1$大于$\gamma_n$和$\operatorname{dom}(p_{n + 1})$的所有元素。在$M$中使用选择公理，整个序列属于$M$。

设$q = \bigcup_n p_n$，设$\delta = \sup_n \delta_n = \sup_n \gamma_n$，并设$a = \bigcup_n a_n$。由@lem:cnch-union-condition可知，$q$是$p_n$中每个元素之下的条件。它迫使$\dot{A} \cap \check{\delta} = \check{a}$。它迫使$\dot{C}$在$\check{\delta}$中无界，所以$q \Vdash \check{\delta} \in \dot{C}$。又$\operatorname{dom}(q) \subseteq \delta$，因此$q$在$\delta + \xi$处、对所有$\xi < \delta$都不作决定。我们在那里写$a$：令
$$ q^* = q \cup \{(\delta + \xi, 1) : \xi \in a\} \cup \{(\delta + \xi, 0) : \xi \in \delta \setminus a\} . $$
这是一个条件，因为$\delta$是可数的。如果$q^* \in G$，那么$A_\delta = a = A \cap \delta$和$\delta \in C$。

我们已证明，在每一个$r \le p$之下都有这样的$q^*$。所以这些条件的集合在$p$之下稠密。由@thm:fnam-definability可知它在$M$中，由@prop:fpos-dense-below可知$G$与它相交。所以$\{\alpha < \omega_1 : A \cap \alpha = A_\alpha\}$与$M[G]$中的每个俱乐部$C$相交，因此在那里是平稳的。这对$M[G]$中的每个$A \subseteq \omega_1$都成立，所以$(A_\alpha)$是一个钻石序列。
:::

::: solution exr:cnch-no-list
1. 设$E \subseteq \omega$有限。取不同的$n, n' \notin E$，并设$\pi$交换它们。则$\pi \in \operatorname{fix}(E)$。名称$\pi \dot{\ell}$有一个条目$(\operatorname{op}(\check{n}, \dot{a}_{n'}), \mathbb{1})$。名称$\dot{\ell}$只有一个条目，其第一部分是$\check{n}$，而该条目是$(\operatorname{op}(\check{n}, \dot{a}_n), \mathbb{1})$。所以$\pi \dot{\ell} \ne \dot{\ell}$，而$E$不是支撑。

   这表明列表中的一个名称不在$\mathrm{HS}$中。该列表有许多其他名称，其中可能有一个是对称的。@thm:cnch-no-choice的证明一次性排除了所有这些名称。
2. 由@lem:cnch-hs可得$A \in N$。假设$f: \omega \to A$属于$N$且值域无限。在$N$中，对满足$f(m) \notin \{h(0), \dots, h(k - 1)\}$的最小$m$，定义$h(k)$为值$f(m)$。则$h$是从$\omega$到$A$的单射，且属于$N$，因为$N$是 ZF 的模型。这与@thm:cnch-no-choice矛盾。
3. 假设这样的序列属于$N$。两个不同的子集$a, b$ of $\omega$可以比较：如果它们首次不同的最小数属于$b$，就令$a < b$。这是$\mathcal{P}(\omega)$的一个不借助选择公理定义的线性序。因此$N$可以把有限集$F_0$的元素按递增顺序写出，接着写$F_1$的元素，依此类推。结果是一个从$\omega$的某个子集到$A$上的函数。由于$A$是无限的，我们得到$A$中的一个从$\omega$出发且值域无限的函数。这与第2部分矛盾。
:::

::: hint exr:cnch-continuity
把$a \subseteq \omega$映到数$\sum_{n \in a} 2 \cdot 3^{-n-1}$。$A$的像是实数的一个无限有界集合，它没有单射序列。
:::

::: solution exr:cnch-continuity
我们在$N$中工作。对于$a \subseteq \omega$，设$r(a) = \sum_{n \in a} 2 \cdot 3^{-n-1}$。这是$[0, 1]$中的一个点，函数$r$是一一对应的：若$n$是$a$与$a'$首次不同的最小数，则$r(a)$与$r(a')$至少相差$2 \cdot 3^{-n-1} - \sum_{k > n} 2 \cdot 3^{-k-1} = 3^{-n-1}$。因此$B = r[A]$是$[0, 1]$的一个无限子集，且不存在从$\omega$到$B$的一一对应函数。

*聚点。* 令$J_0 = [0, 1]$。如果$J_n$是含有$B$的无穷多个点的闭区间，就把它分成两个半区间。至少有一个半区间含有$B$的无穷多个点。若左半区间如此，就令$J_{n + 1}$为左半区间，否则令其为右半区间。这不需要选择公理。令$b$为所有$J_n$的公共点。那么以$b$为中心的每个开区间都含有某个$J_n$，因此含有$B$的无穷多个点。

*函数。* 设 $B' = B \setminus \{b\}$。设 $f(x) = 1$当 $x \in B'$时，且 $f(x) = 0$对所有其他 $x$成立。则 $f(b) = 0$，且在 $b$的每一个邻域内都存在一个 $x$，使得 $f(x) = 1$。所以 $f$在 $b$处不连续。

*序列。* 设$x_n \to b$。假设$x_n \in B'$对无穷多个$n$成立。这些$x_n$构成$B'$中的一个序列，其极限为$b \notin B'$。如果它只有有限个值，那么某个值会无限次出现，而这个值就是极限。所以它有无穷多个值。去掉重复项后，它是从$\omega$到$B$的单射，但这样的函数不存在。所以$x_n \notin B'$对几乎所有$n$成立，且$f(x_n) \to 0 = f(b)$。

*选择的使用。* 通常的证明考虑一个在$b$处不连续的函数。因此，对于某个$\varepsilon > 0$，以及对每个$n$，点集$x$满足$|x - b| < 1 / (n + 1)$且$|f(x) - f(b)| \ge \varepsilon$是非空的。然后从中为每个这样的集合*选择*一个$x_n$。这就是实数集上的可数选择。在$N$中，我们的函数表明它不成立。
:::

::: hint exr:cnch-one-real
一个好名字需要多少行来表示$x$？
:::

::: solution exr:cnch-one-real
设 $\mathbb{P} = \operatorname{Fn}(\kappa \times \omega, 2)$，且设 $\nu = \bigcup_n \{\check{n}\} \times C_n$为一个良好名称，具有 $\nu_G = x$（@prop:fnam-nice-names）。我们在 $M$中工作。每个 $C_n$都是一个反链，因此是可数的。每个条件都是有限的。所以，在 $\bigcup_n C_n$的条件中仅出现可数多个行。设 $S \subseteq \kappa$是 $M$中的一个可数无限集，包含所有这些行。

$G$在$S$中的部分。设$\mathbb{P}_S = \operatorname{Fn}(S \times \omega, 2)$和$G_S = G \cap \mathbb{P}_S$。这是对$\mathbb{P}_S$的一个滤子，因为两个成员的并集是有限的且包含于$\bigcup G$。它在$M$上是通用的：设$D \in M$是$\mathbb{P}_S$中的稠密集，设$D'$为那些在$S \times \omega$中部分属于$D$的$p \in \mathbb{P}$的集合。则$D' \in M$成立。对于$p \in \mathbb{P}$，取$q \in D$，它位于$p$在$S \times \omega$中的部分之下。则$p \cup q$是一个函数，且它属于$D'$。因此$D'$是稠密的，并且存在一个$p \in G \cap D'$。它的在$S \times \omega$中的部分弱于$p$，所以它属于$G$，并且它也属于$G_S \cap D$。

*实数。* 我们有 $n \in x$ 当且仅当 $C_n \cap G \ne \emptyset$，且这等价于 $C_n \cap G_S \ne \emptyset$，因为 $C_n \subseteq \mathbb{P}_S$。所以 $x \in M[G_S]$。

*一个科恩实数。* 设$e: \omega \to S \times \omega$是$M$中的一个双射。它给出了$\operatorname{Fn}(\omega, 2)$与$\mathbb{P}_S$在$M$中的同构。因此$c = (\bigcup G_S) \circ e$是$M$上的一个科恩实数，且$M[c] = M[G_S]$。故$x \in M[c]$。
:::

::: solution exr:cnch-aleph-omega-one
1. 我们在$M$中工作。设$f: \omega \to \kappa$。对每个$n$，取最小的$\alpha_n < \omega_1$满足$f(n) < \omega_{\alpha_n}$。可数多个可数序数的上确界是可数的。因此它是某个$\alpha < \omega_1$，且$f$是从$\omega$到$\omega_\alpha$的函数。所以每个从$\omega$到$\kappa$的函数都属于所有函数$\omega \to \omega_\alpha$中的某一个$\aleph_1$集合，且满足$\alpha < \omega_1$。由GCH，每个这样的集合至多有$\aleph_\alpha^{\aleph_\alpha} = 2^{\aleph_\alpha} = \aleph_{\alpha + 1} < \kappa$个元素。由并集界限（@thm:crd-union-bound），得$\kappa^{\aleph_0} \le \aleph_1 \cdot \kappa = \kappa$。
2. 由@thm:cnch-continuum，对$\operatorname{Fn}(\kappa \times \omega, 2)$上关于$M$通用的$G$，$2^{\aleph_0} = \kappa$在$M[G]$中成立。两个模型中的基数和$\omega_1$都相同，所以$\kappa = \omega_{\omega_1}$在$M[G]$中成立。现在像@cor:cnch-values的证明那样，从模型转到一致性：由@thm:gchl-consistency，带 GCH 的 ZFC 是一致的，我们对此基础理论使用@thm:fnam-consistency的形式。基数$\aleph_{\omega_1}$是奇异的，因为它的共尾数是$\omega_1$。
3. *至少。* 在$M[G]$中有$2^{\aleph_1} \ge 2^{\aleph_0} = \aleph_{\omega_1}$。由@cor:cof-cof-power、$\operatorname{cf} 2^{\aleph_1} > \aleph_1$和$\operatorname{cf} \aleph_{\omega_1} = \omega_1$，得$2^{\aleph_1} \ne \aleph_{\omega_1}$，且$2^{\aleph_1} \ge \aleph_{\omega_1 + 1}$。

   *至多。* 我们数一数$M$中$\omega_1$的子集的良名。反链至多有$\kappa^{\aleph_0} = \kappa$个，因此良名至多有$\kappa^{\aleph_1} \le \kappa^\kappa = 2^\kappa$个。由 GCH，这等于$\kappa^+ = \aleph_{\omega_1 + 1}$。
:::

::: hint exr:cnch-linear-order
对第 2 部分，令$p$迫使两个名称相等，并且只使用$E_1 \cup E_2$中的行。假设$\pi, \pi' \in \operatorname{fix}(E_1 \cap E_2)$和$\pi(p), \pi'(p) \in G$。证明$\pi \sigma_1$和$\pi' \sigma_1$有相同的值：把$E_2 \setminus E_1$移到新的行。对第 3 部分，对$(\sigma, t)$各对的轨道编号，其中$t$是由数组成的有限序列，其值域支撑$\sigma$。
:::

::: solution exr:cnch-linear-order
1. 假设$p \restriction E$不迫使$\varphi(\bar{\tau})$。那么由@lem:cnch-truth-n对$\neg \varphi$的第 1 部分，存在$q \le p \restriction E$满足$q \Vdash_N \neg \varphi(\bar{\tau})$。令$F$是$p$中出现的、位于$E$之外的有限行集。选取$E \cup F$之外的足够多的数，使其行在$q$中为空。令$\pi \in \operatorname{fix}(E)$把$F$与这些数组成的集合互换。由引理的第 3 部分，$\pi(p) \Vdash_N \varphi(\bar{\tau})$。条件$\pi(p)$和$q$相容：在$E$的各行中，条件$\pi(p)$是$p \restriction E \subseteq q$，而在其他行中$q$为空。一个公共扩张迫使$\varphi(\bar{\tau})$和$\neg \varphi(\bar{\tau})$，这是不可能的。
2. 设$\sigma_1, \sigma_2 \in \mathrm{HS}$的支撑为$E_1$和$E_2$，且二者的值都是$x$。设$E = E_1 \cap E_2$、$F_1 = E_1 \setminus E$和$F_2 = E_2 \setminus E$。某个$p \in G$迫使$\sigma_1 = \sigma_2$。由第 1 部分，我们可以假设$p$中只出现$E_1 \cup E_2$的行。

   *断言。* 若$\pi, \pi' \in \operatorname{fix}(E)$且$\pi(p), \pi'(p) \in G$，则$(\pi \sigma_1)_G = (\pi' \sigma_1)_G$。为证明它，我们寻找从$F_2$到$\omega \setminus (E \cup \pi[F_1] \cup \pi'[F_1])$的单射$h$，使得对每个$n \in F_2$，$p$的第$n$行是$g$的第$h(n)$行的一部分。这样的$h$存在，因为在给定有限集之外的某些行中具有这种模式的条件是稠密的。令$\rho \in \mathcal{G}$在$E$上是恒等，在$F_1$上等于$\pi$，在$F_2$上等于$h$。令$\eta \in \mathcal{G}$在$E$上是恒等，在$F_1$上等于$\pi'$，在$F_2$上等于$h$。有限集上的单射可延拓为$\mathcal{G}$中的元素，所以$\rho$和$\eta$存在。现在$\rho(p) \in G$：在$E$和$\pi[F_1]$的各行中它等于$\pi(p)$，而$h(n)$这些行正是这样选的。同理$\eta(p) \in G$。

   由@lem:cnch-truth-n的第 3 部分，得$\rho(p) \Vdash_N \rho \sigma_1 = \rho \sigma_2$和$\eta(p) \Vdash_N \eta \sigma_1 = \eta \sigma_2$。置换$\pi$和$\rho$在$E_1$上一致。所以$\rho^{-1} \pi \in \operatorname{fix}(E_1)$，且$\pi \sigma_1 = \rho \sigma_1$。同理$\pi' \sigma_1 = \eta \sigma_1$，且$\rho \sigma_2 = \eta \sigma_2$，因为$\rho$和$\eta$在$E_2$上一致。合起来
   $$ (\pi \sigma_1)_G = (\rho \sigma_1)_G = (\rho \sigma_2)_G = (\eta \sigma_2)_G = (\eta \sigma_1)_G = (\pi' \sigma_1)_G . $$
   这证明了该断言。取$\pi'$为恒等，我们看到对每个满足$\pi(p) \in G$的$\pi \in \operatorname{fix}(E)$，都有$(\pi \sigma_1)_G = x$。

   *名称。* 令$\mu$是所有对$(\theta, r)$的集合，其中存在$\pi \in \operatorname{fix}(E)$和$t \in \mathbb{P}$满足$(\theta, t) \in \pi \sigma_1$、$r \le t$和$r \le \pi(p)$。这是$M$中的名称，其定义域包含于$\mathrm{HS}$。若$\rho \in \operatorname{fix}(E)$，则$\rho \mu = \mu$，因为当$\pi$时，$\rho \pi$也在$\operatorname{fix}(E)$中。所以$E$是$\mu$的支撑，且$\mu \in \mathrm{HS}$。值$\mu_G$是各集合$(\pi \sigma_1)_G$的并，其中$\pi \in \operatorname{fix}(E)$满足$\pi(p) \in G$。它们都是$x$，且$\pi$可以取恒等。所以$\mu_G = x$。

   *最小支撑。* 设$e(x)$是$x$的某个名称的支撑，且元素个数最少。若$E'$支撑$x$的某个名称，则$e(x) \cap E'$也支撑。这个集合的元素不比$e(x)$少。所以$e(x) \subseteq E'$。
3. 设$X = \tau_G$且$\tau \in \mathrm{HS}$。由$M$中的替换，存在$\mathrm{HS}$中具有该性质的名称组成的集合$S_0 \in M$。设$\sigma \in \operatorname{dom}(\tau)$和$p \in \mathbb{P}$，并设$E \subseteq \omega$有限。若对某个支撑为$E$的$\mu \in \mathrm{HS}$有$p \Vdash_N \sigma = \mu$，则对某个支撑为$E$的$\mu \in S_0$也有。设$S = \{\pi \mu : \pi \in \mathcal{G},\ \mu \in S_0\}$。那么由@lem:cnch-truth-n的第 1 部分，每个$x \in X$对$x$的任一名称的每个支撑$E$，也都有$S$中支撑为$E$的名称。

   设$Q \in M$是由对$(\sigma, t)$组成的集合，其中$\sigma \in S$，且$t$是互不相同的数构成的有限序列，其值域是$\sigma$的支撑。由@lem:cnch-hs的第 1 部分，群$\mathcal{G}$通过$\pi(\sigma, t) = (\pi \sigma, \pi \circ t)$作用在$Q$上。在$M$中，我们用小于某个$\alpha$的序数$\xi$给轨道编号。令$O_\xi$是编号为$\xi$的轨道。

   *轨道是$t$的函数。* 设$(\sigma, t)$和$(\sigma', t)$在同一轨道中。则对某个$\pi$有$\sigma' = \pi \sigma$和$\pi \circ t = t$。所以$\pi$固定$t$的值域，而该值域是$\sigma$的支撑，且$\sigma' = \sigma$。

   对于长度为$k$的$t$，设$a_t = (a_{t(0)}, \dots, a_{t(k - 1)})$，并设$\dot{a}_t = \{(\operatorname{op}(\check{\imath}, \dot{a}_{t(i)}), \mathbb{1}) : i < k\}$。这是$a_t$在$\mathrm{HS}$中的一个名称，且$\pi \dot{a}_t = \dot{a}_{\pi \circ t}$。设
   $$ \dot{K} = \{(\operatorname{op}(\operatorname{op}(\dot{a}_t, \check{\xi}), \sigma), \mathbb{1}) : \xi < \alpha,\ (\sigma, t) \in O_\xi\} . $$
   每个 $\pi \in \mathcal{G}$ 映射 $\dot{K}$ 到自身，因为它将每个轨道映射到自身。所以 $\dot{K} \in \mathrm{HS}$。令 $K = \dot{K}_G \in N$。则 $K(a_t, \xi) = \sigma_G$ 对应于 $(\sigma, t) \in O_\xi$。这是一个函数：各行互不相同，因此 $a_t$ 决定 $t$，且 $t$ 和 $\xi$ 决定 $\sigma$。如果 $E$ 是 $x \in X$ 名称的一个支撑，则取具有该支撑和值 $x$ 的 $\sigma \in S$，并令 $t$ 为 $E$ 的列表。有序对 $(\sigma, t)$ 位于某个轨道 $O_\xi$ 中，且 $K(a_t, \xi) = x$。
4. 我们在$N$中工作。对于$x \in X$，考虑满足$K(s, \xi) = x$的数对$(s, \xi)$。$s$的项的集合，是$x$的某个名称在支撑为$E$时的取值，即$\{a_n : n \in E\}$。由第2部分，这些有限集合中有一个最小的，即$u(x) = \{a_n : n \in e(x)\}$；由第3部分，它确实出现。设$\xi(x)$为最小的$\xi$，使得对$u(x)$的某个列表$s$，有$K(s, \xi) = x$。集合$u(x)$只有有限多个不含重复项的列表。集合$A$具有来自@exr:cnch-no-list的解的线性序。所以有限集合$u(x)$的列表有字典序。设$s(x)$为满足$K(s, \xi(x)) = x$的第一个列表$s$。

   函数$x \mapsto (s(x), \xi(x))$在$N$中由$K$和$X$定义，所以它属于$N$。它是单射，因为$x = K(s(x), \xi(x))$。

   集合$A^{< \omega} \times \alpha$具有线性序：先比较序数，再比较序列的长度，再按第一个不同的项比较序列。所以$X$在$N$中具有线性序。
5. 线性序比良序弱。集合$A$作为实数集具有线性序，但在$N$中没有良序。我们用到的那些最小元是存在的，因为它们取自有限集或序数集。要从$A$的任意非空子集中选出一个元素，线性序不提供规则。
:::

::: solution exr:cnch-largest
1. 函数`Largest`给出这些大小。

   | 点数 | 3 | 4 | 5 | 6 | 7 |
   |---|---:|---:|---:|---:|---:|
   | 数对 | 3 | 4 | 5 | 6 | 6 |
   | 三元组 | | 4 | 6 | 10 | |

   对于$3$，当有$6$个点时，最大的数对族是一个三角形或两个三角形。根据@sec:cnch-delta-system的开头，无论有多少个点，都不可能超过$6$个数对。
2. 点数少的集合族可选的集合更少。$20$个三元组需要在不同点上各有一份副本：只有$6$个点时，容纳不下第二份副本。$6$个点时的值$10$由@eq:cnch-ten中的十个三元组达到。

   查验时，`Delta(Twenty(), 3)`给出的答案是“无”。共有$\binom{12}{3} = 220$组三点，其中$200$组不在该族中。对于每一组这样的三点，`Delta`都在族中找出三个成员，与这组新三点一起构成Δ-系统。我们也可以手算验证。这组新三点分布在两个副本中，所以其中两点在同一个副本内。每个副本中的每一对点，都恰好出现在两个成员中。这两个成员与这组新三点构成一个Δ-系统，其根就是这对点。

   所以不能再加入三元组了。这并不能说明$20$是最大的数：不能扩展的集合族未必是最大的。这个上界是 Abbott 与 Gardner 的定理。
:::

::: solution exr:cnch-lean
```lean
import Mathlib.Data.Finset.Card

example (F : Finset (Finset ℕ)) (h2 : ∀ A ∈ F, A.card = 2) (h7 : 7 ≤ F.card) :
    ∃ A ∈ F, ∃ B ∈ F, ∃ C ∈ F, A ≠ B ∧ A ≠ C ∧ B ≠ C ∧
      A ∩ B = A ∩ C ∧ A ∩ B = B ∩ C := by
  by_cases h : ∃ x, 2 < (F.filter (x ∈ ·)).card
  · -- three pairs with a common point
    obtain ⟨x, hx⟩ := h
    have key : ∀ A ∈ F, ∀ B ∈ F, x ∈ A → x ∈ B → A ≠ B → A ∩ B = {x} := by
      intro A hA B hB hxA hxB hne
      refine (Finset.eq_of_subset_of_card_le (by simp [hxA, hxB]) ?_).symm
      by_contra hc
      rw [Finset.card_singleton, not_le] at hc
      have hAB := Finset.eq_of_subset_of_card_le
        (Finset.inter_subset_left (s₁ := A) (s₂ := B)) (by rw [h2 A hA]; omega)
      have hBA := Finset.eq_of_subset_of_card_le
        (Finset.inter_subset_right (s₁ := A) (s₂ := B)) (by rw [h2 B hB]; omega)
      exact hne (hAB.symm.trans hBA)
    obtain ⟨A, B, C, hA, hB, hC, hAB, hAC, hBC⟩ := Finset.two_lt_card_iff.mp hx
    rw [Finset.mem_filter] at hA hB hC
    have e1 := key A hA.1 B hB.1 hA.2 hB.2 hAB
    have e2 := key A hA.1 C hC.1 hA.2 hC.2 hAC
    have e3 := key B hB.1 C hC.1 hB.2 hC.2 hBC
    exact ⟨A, hA.1, B, hB.1, C, hC.1, hAB, hAC, hBC, e1.trans e2.symm, e1.trans e3.symm⟩
  · -- each pair meets at most three pairs, with itself
    simp only [not_exists, not_lt] at h
    have meet : ∀ A ∈ F, (F.filter (fun B => ¬ Disjoint A B)).card ≤ 3 := by
      intro A hA
      obtain ⟨a, b, -, hab⟩ := Finset.card_eq_two.mp (h2 A hA)
      have ha : a ∈ A := by simp [hab]
      have hb : b ∈ A := by simp [hab]
      have hsub : F.filter (fun B => ¬ Disjoint A B) ⊆
          F.filter (a ∈ ·) ∪ F.filter (b ∈ ·) := by
        intro B hB
        simp only [hab, Finset.mem_filter, Finset.mem_union, Finset.disjoint_insert_left,
          Finset.disjoint_singleton_left] at hB ⊢
        tauto
      have hboth : 0 < (F.filter (a ∈ ·) ∩ F.filter (b ∈ ·)).card :=
        Finset.card_pos.mpr ⟨A, by simp [hA, ha, hb]⟩
      have := Finset.card_le_card hsub
      have := Finset.card_union_add_card_inter (F.filter (a ∈ ·)) (F.filter (b ∈ ·))
      have := h a
      have := h b
      omega
    have ne : ∀ A ∈ F, ∀ B, Disjoint A B → A ≠ B := by
      rintro A hA B hAB rfl
      have := h2 A hA
      simp_all
    obtain ⟨A, hA⟩ := Finset.card_pos.mp (show 0 < F.card by omega)
    obtain ⟨B, hB, hB'⟩ := Finset.exists_mem_notMem_of_card_lt_card
      ((meet A hA).trans_lt (show 3 < F.card by omega))
    have hAB : Disjoint A B := by simpa [hB] using hB'
    obtain ⟨C, hC, hC'⟩ := Finset.exists_mem_notMem_of_card_lt_card
      (((Finset.card_union_le _ _).trans (Nat.add_le_add (meet A hA) (meet B hB))).trans_lt
        (show 3 + 3 < F.card by omega))
    have hABC : Disjoint A C ∧ Disjoint B C := by simpa [hC] using hC'
    refine ⟨A, hA, B, hB, C, hC, ne A hA B hAB, ne A hA C hABC.1, ne B hB C hABC.2, ?_, ?_⟩
    · rw [Finset.disjoint_iff_inter_eq_empty.mp hAB, Finset.disjoint_iff_inter_eq_empty.mp hABC.1]
    · rw [Finset.disjoint_iff_inter_eq_empty.mp hAB, Finset.disjoint_iff_inter_eq_empty.mp hABC.2]
```

证明分文中两种情形。如果某点$x$属于两个以上的成员，就取其中三个成员。根据`key`，其中任意两个的交集都是$\{x\}$：如果交集有两个元素，它就会等于这两个集合。如果每个点至多属于两个成员，那么由`meet`，与成员`A`相交的`F`中成员至多有三个，且`A`本身也包括在内。对于$A = \{a, b\}$，这些成员包含$a$或$b$，而`A`在两份列表中都算了一次。所以$2 + 2 - 1 = 3$。这个列表之外还有一个`B`，因为$3 < 7$。在`A`和`B`的列表之外还有一个`C`，因为$3 + 3 < 7$。这三个集合两两不交，所有交集都是空的。
:::
