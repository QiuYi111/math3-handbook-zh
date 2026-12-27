---
title: 答案与解法
---

## 自我检测

::: answer chk:dsdt-opening
1. 玩家 I 获胜。她写$1$，并在 II 写一位时写相反的位。这样就有两个 1。
2. 玩家 II 获胜。他用相反的位回应，所以四位之后有两个 1。最后一位写完后有$2$个或$3$个 1。
3. 玩家 II 总是写$0$。这样就不会有两个连续的位都是$1$。
4. 玩家 II 在游戏开始前选定一个$A$的列表并保持不变。他不必告诉 I。但列表在游戏过程中不能改变。否则，$A$中的某个元素可能一次又一次地在列表中往回移，II 就永远处理不到它。
:::

::: answer chk:dsdt-classes
1. 对每个$m$，都存在$n$，使得对一切$k > n$有$x_k \ne m$。对固定的$m$和$n$，这是一个闭条件。所以该集合是可数个$\boldsymbol{\Sigma}^0_2$集的交，其层次是$\boldsymbol{\Pi}^0_3$。
2. 单点集是闭集，可数集是这类集合的可数并。
3. 有实数时：存在$p \in \mathcal{N}$，它是$\omega$的一个排列，且对一切$n$都有$y_n = x_{p(n)}$。没有实数时：对一切$m$和$k$，$m$在$x$中至少出现$k$次，当且仅当它在$y$中至少出现$k$次。“至少$k$次”是对有限位置集合的量化，而这些集合在$\omega$中有编码。所以该关系是算术的。
4. 集合$D$是一个截面，即对某个$a$有$D = U_a$。于是$a \in D \iff (a, a) \in U \iff a \in U_a$。这只说明$a \in D \iff a \in D$。
:::

::: answer chk:dsdt-trees
1. 节点是形如$0 \cdots 0 1 \cdots 1$的序列。长度为$n$的节点有$0, 1, \dots, n$个 1，所以第$n$层有$n + 1$个节点。
2. $(0, 2, 7) <_{\mathrm{KB}} (0, 5) <_{\mathrm{KB}} (0) <_{\mathrm{KB}} (1) <_{\mathrm{KB}} \emptyset$.
3. 第一步。共解析集没有这样的树：它的组成部分$A_{s, u}$越来越小，并通向一条分支。因此，我们找不到点$x$和$x'$。
4. 对于集合$N$，它是所有可数部分的并集。如果$N$可能是不可数的，我们就找不到点$x, x' \in A_{s, u} \setminus N$。
:::

::: answer chk:dsdt-regularity
1. 集合$O = \mathcal{C}$。$P$的补集是可数的，因此它是第一范畴集。
2. 性质2．对于$z \in \mathcal{C}$，设$B_z$为所有满足$x$且对任意$n$都有$x_{2n} = z_n$的集合。这些集合是闭集、互不相交且不可数的，且这样的集合有不可数多个。性质1成立，因为可数集是博雷尔集。
3. 由于$A^*$是包含$A$的博雷尔集，包络的$\hat{A}$性质给出$\hat{A} \setminus A^* \in \mathcal{I}$。同理可得$A^* \setminus \hat{A} \in \mathcal{I}$。
4. 在以下两处。集合$B_{t^\frown n}$的并集必须是博雷尔集，误差集合$N_t$的并集$N$必须属于$\mathcal{I}$。这两处都需要节点$t$只有可数多个。
:::

::: answer chk:dsdt-absoluteness
1. 是的。它说：存在一个程序，对每个输入$n$，经过有限步后停止，并输出$x(n)$。这是算术的。
2. @thm:dsdt-mostowski，一次用于$M$，一次用于$M[G]$。“集合$B$是空集”意味着每个实数$x$都在$B$之外。由于$B$是某个编码$a$的$\Delta^1_1(a)$，这是$\Pi^1_1(a)$。
3. $N$的最小不可数序数可能大于$M$的，甚至可能不是$M$的元素。因此“$\omega_1$”会指不同的树。该证明使用一个固定的序数$\delta \in M$。
4. 不成立。假设ZFC证明CH等价于一个$\Pi^1_2$句$\psi$。ZFC加上$\mathbf{V} = \mathbf{L}$能证明CH，所以它能证明$\psi$。由@cor:dsdt-arithmetic，ZF证明$\psi$，所以ZFC证明CH。如果ZFC一致，这是错误的。同样的证明对一个$\Sigma^1_2$句$\psi$也成立。
:::

::: answer chk:dsdt-reals-of-l
1. 这些条件不再必要。没有阶段$L_\kappa$包含$x$，因此没有编码$z$。这些条件仍然是充分的：如果有编码，那么$x \in L_\delta$。
2. 每类都是可数的。如果$A$是可数的，那么$\mathcal{C}$将是可数个可数集的并。
3. 是的。对于$z \in \mathcal{C}$，令$f(z)$为把所有初始段依次连接所得的序列$z_0, \ z_0, z_1, \ z_0, z_1, z_2, \ \dots$。若$z \ne z'$，则$f(z)$与$f(z')$在无穷多个位置上不同。映射$f$是连续且单射的，因此$f(\mathcal{C})$是一个完美集。
4. 不成立。这是集合$\mathcal{N} \cap \mathbf{L}^{M[c]} = \mathcal{N} \cap M$的一个良序。实数$c$不在这个集合中。
:::

::: answer chk:dsdt-games
1. 玩家二获胜：他写出任何$x_1 \ne x_0 + 1$。因此$\emptyset \notin W$，空位置没有等级。
2. 玩家II获胜$G(\{a\})$。他的第一步是$x_1 = a(1) + 1$，其余各步不受限制。
3. 在情形2的结尾：由$x \in A$可得一个$n$满足$[x \restriction n] \subseteq A$。对于含无穷多个1的序列，任何有限位置都不能保证获胜。所有位置都在$W$之外，我仍然能获胜。
4. 是的。一局结束后，让玩家继续随意落子。我获胜的无限对的集合是开的，因为实际对局结束时胜负已定。可能的走子需要良序。于是@thm:dsdt-gale-stewart适用。对于每一局，胜负在有限步后即可确定，所以该集合也是闭的。
:::

::: answer chk:dsdt-determinacy
1. 玩家一的每种策略都是获胜策略，因为每个结果都在$\mathcal{C}$中。
2. 没有这条规则，两位玩家都可能从某一步起写出空序列。这样就没有无穷序列$x$，也没有胜者。
3. 集合$A$不具有贝尔性质。否则对某个开集$O$，$A \mathbin{\triangle} O$是第一范畴集。若$O = \emptyset$，则$A$是第一范畴集，玩家II获胜。否则，对某个$s$，$[s] \subseteq O$，集合$[s] \setminus A$是第一范畴集，玩家I获胜。
4. 不成立。令$X$由所有实数及所有非空实数集组成。玩家I必须选一个非空实数集，接着玩家II必须选其中的一个元素。玩家I没有获胜策略，因为她的集合有元素。玩家II的获胜策略是所有非空实数集的一个选择函数。借助它，我们可以良序实数。所以在$\mathsf{AD}$下，这个博弈是不确定的。
:::

::: answer chk:dsdt-large-cardinals
1. 齐次集$H$。对于$\omega_1$，10.3节的定理不适用。由于$\omega_1 \le 2^{\aleph_0}$，用$2^{\aleph_0}$种颜色可以使$\omega_1$的每个有限子集颜色互不相同。于是没有二元集是齐次的。
2. 对每个序数$\kappa$。从$T_x$到任意序数的保序映射证明$T_x$的序是良序。但对较小的$\kappa$，玩家II赢得$G^*$的次数更少，情形2出现得更频繁。
3. “ZFC”位于“博雷尔”行与“完美集性质”列的交叉处。博雷尔集是解析集，因此@thm:dsdt-perfect-set证明了它。
4. 存在策略$\tau$，使得对玩家II的任意走子序列$y$，对局都在$A$中。策略由实数编码，而“对局在$A$中”对$\tau$、$y$和$A$的树是算术的。因此该命题是$\Sigma^1_2$，带一个属于$M$的参数。由@thm:dsdt-shoenfield，$M$与$M[G]$一致。
:::

## 练习题

::: solution exr:dsdt-six-moves
玩家II获胜。他对玩家I的每一比特都用相反的比特回应。这样恰好有三个1，而$3$不能被$4$整除。

让玩家II先走。他仍能获胜，但采用另一个方案。他写$0$，然后对玩家I的每一比特都用相反的比特回应。五比特后有两个1。玩家I写下最后一比特，所以最后有两个或三个1。
:::

::: solution exr:dsdt-rationals
每个集合$\{q\}$都是闭集，而$\mathbb{Q}$是这类集合的可数并。因此$\mathbb{Q}$属于$\boldsymbol{\Sigma}^0_2$。

假设 $\mathbb{Q}$ 是 $\boldsymbol{\Pi}^0_2$。则 $\mathbb{R} \setminus \mathbb{Q} = \bigcup_i F_i$ 包含闭集 $F_i$。没有 $F_i$ 包含一个区间，因为每个区间都包含一个有理数。所以每个 $F_i$ 都是处处稀疏的。加上集合 $\{q\}$，集合 $F_i$ 覆盖了 $\mathbb{R}$。因此 $\mathbb{R}$ 是可数个处处稀疏集合的并。这与 @thm:baire-category 相矛盾。
:::

::: solution exr:dsdt-finite-win
令$A = \{a_0, \dots, a_{k - 1}\}$。一步足够：玩家II走出一个$x_1$，它大于$a_0(1), \dots, a_{k - 1}(1)$。玩家II的其他走法不受限制。

令$A = \{a_0, a_1, \dots\}$。在第$n$手，玩家II走出$x_{2n + 1} = a_n(2n + 1) + 1$。因此对每个$n$，$x \ne a_n$，玩家II获胜。通常每一步都很重要。如果集合$A$与每个$[s]$相交，那么在有限步之后，仍不能确定玩家II会获胜。
:::

::: solution exr:dsdt-singletons
令$x \ne a$，并令$n$是一个满足$x_n \ne a_n$的位置。那么开集$[x \restriction (n + 1)]$包含$x$但不包含$a$。所以$\{a\}$的补集是开的。

这棵树是$\{a \restriction n : n \in \omega\}$。它每个长度恰有一个节点。

这也是一般答案：$[T]$恰有一个元素，当且仅当$T$每个长度恰有一个节点。若$T$具有此性质，则各节点互相延伸，因为长度为$m$的初始段是唯一长度为$m$的节点。所以它们的并是唯一的分支。反之，设$T$恰有一个分支$x$。每个节点都是某个分支的初始段，所以它是某个$x \restriction n$，而这些都在$T$中。
:::

::: solution exr:dsdt-countable-operations
对于$y \in \mathcal{N}$设$y' = (y_1, y_2, y_3, \dots)$。设
$$ F = \{(x, y) : (x, y') \in F_{y_0}\} , \qquad K = \{(x, y) : (x, (y)_i) \in F_i \text{ for all } i \in \omega\} . $$
*并集。* 集合$F$是闭的。若$(x, y) \notin F$，则所有靠近$(x, y)$的点$(\tilde{x}, \tilde{y})$都有相同的首项$\tilde{y}_0 = y_0$，且$(\tilde{x}, \tilde{y}')$在$F_{y_0}$的开补集中。实数$x$在$F$的投影中，当且仅当存在$i$和$z$满足$(x, z) \in F_i$。因此投影是$\bigcup_i A_i$。

*交集。* 映射$(x, y) \mapsto (x, (y)_i)$是连续的。所以$K$是闭集的交。若$x$在其投影中，则对所有$i$，$x \in A_i$。反之，设对所有$i$，$x \in A_i$。对每个$i$，我们选取一个$y^i$使$(x, y^i) \in F_i$成立。这里正需要可数选择。实数$y$对所有$i$满足$(y)_i = y^i$，是$x$的见证。（如果只给出集合$A_i$，我们还需要对集合$F_i$使用可数选择，两部分都是如此。）
:::

::: solution exr:dsdt-no-universal-borel
假设$U$是这样的集合。映射$x \mapsto (x, x)$连续，所以$\{x : (x, x) \in U\}$是博雷尔集。它的补集$E$也是博雷尔集，所以对某个$a$，$E = U_a$。于是$a \in E \iff (a, a) \in U \iff a \notin E$，矛盾。

@prop:dsdt-borel-strict对每个单一层次给出一个全集$U^\alpha$。没有可数层次包含所有博雷尔集。要把所有$U^\alpha$放在一起，我们需要$\omega_1$步，而该练习表明没有博雷尔集能做到。
:::

::: solution exr:dsdt-borel-continuum
由@prop:dsdt-closure，集合$B$是解析集。由@thm:dsdt-perfect-set，它有完美子集，而这个子集包含一个单射映射$\mathcal{C} \to \mathcal{N}$的像。因此从$\mathcal{C}$到$B$有单射。从$\mathcal{N}$到$\mathcal{C}$也有单射：把$x$写成$x_0$个1、一个0、$x_1$个1、一个0，等等。所以$\mathcal{N}$单射到$B$，$B \subseteq \mathcal{N}$。由康托、施罗德和伯恩斯坦定理，存在双射。

*Borel集的数目。* 每个解析集都是某个树$T$（定义在$\omega \times \omega$上）的$[T]$的投影。这样的树是可数集的子集，所以解析集至多有$2^{\aleph_0}$个，Borel集也至多有这么多。单元素集表明至少有$2^{\aleph_0}$个。所有实数集的数目是$2^{|\mathcal{N}|} = 2^{2^{\aleph_0}}$。由Cantor定理，它更大。所以大多数实数集不是Borel集。
:::

::: solution exr:dsdt-cantor-bendixson
1. 我们有$S' \subseteq S$，所以树$T_\alpha$递减。假设对所有$\alpha < \omega_1$都有$T_\alpha \ne T_{\alpha + 1}$。设$s_\alpha$是固定列表$\omega^{<\omega}$中第一个属于$T_\alpha \setminus T_{\alpha + 1}$的节点。对$\alpha < \beta$，有$s_\beta \in T_\beta \subseteq T_{\alpha + 1}$，所以$s_\alpha \ne s_\beta$。于是$\alpha \mapsto s_\alpha$是从$\omega_1$到可数集的单射，矛盾。

2. 设$x \in [T_\alpha] \setminus [T_{\alpha + 1}]$。则某个节点$s = x \restriction n$属于$T_\alpha \setminus T_{\alpha + 1}$。所以$s$在$T_\alpha$中的任意两个扩展都是可比较的，且$x$是$T_\alpha$中唯一扩展$s$的分支。因此$s$决定了$x$，而这样的$s$只有可数多个。

3. 因为$F$是闭集，所以$F = [T]$。设$\gamma < \omega_1$满足$T_\gamma = T_\infty$。

   *情形$T_\infty = \emptyset$。* 设$x \in [T]$，并设$\alpha$是满足$x \notin [T_\alpha]$的最小序数。则$\alpha \ne 0$。对极限序数$\lambda$，有$[T_\lambda] = \bigcap_{\alpha < \lambda} [T_\alpha]$，所以$\alpha$不是极限序数。因此$\alpha = \beta + 1$且$x \in [T_\beta] \setminus [T_{\beta + 1}]$。所以$F$是可数多个可数集的并。

   *情形$T_\infty \ne \emptyset$。* 我们有$(T_\infty)' = T_\infty$，所以每个节点$s \in T_\infty$在$T_\infty$中有两个扩展，二者互不包含。因此每个节点都有真扩展，且是某条分支的初始段。集合$[T_\infty] \subseteq F$是非空闭集。设$x \in [T_\infty]$和$n \in \omega$。$x \restriction n$的两个扩展中，有一个不是$x$的初始段。穿过它的分支是$[T_\infty]$中满足$y \restriction n = x \restriction n$的点$y \ne x$。所以$x$不是孤立点。

   *例子。* $T$的节点是$0^n$（这是$n$个零）和$0^n 1 0^k$。节点$0^n$有扩展$0^n 1$和$0^{n + 1}$，所以它在$T_1$中。$0^n 1 0^k$的所有扩展都是可比较的，所以该节点不在$T_1$中。因此$T_1 = \{0^n : n \in \omega\}$，且$T_2 = \emptyset$。该集合是可数的：它由零序列和恰含一个$1$的序列组成。
:::

::: solution exr:dsdt-codes-of-omega
无限集$\omega$的线性序具有序型$\omega$，当且仅当每个元素只有有限多个前驱。因此$x \in W$当且仅当$<_x$是$\omega$上的线性序，并且
$$ \text{for all } n \text{ there is an } m \text{ such that for all } k : \ \text{if } k <_x n, \text{ then } k \le m . $$
“关系$<_x$是线性序”涉及所有数的数对和三元组，并且对每个数对和三元组都只考察$x$的有限多个项。所以这是闭集。对固定的$n$和$m$，条件“对所有$k$”也是闭的。对$m$取并，得到$\boldsymbol{\Sigma}^0_2$；对$n$取交，得到$\boldsymbol{\Pi}^0_3$。所以$W$是$\boldsymbol{\Pi}^0_3$集。

集合$\mathrm{WO}$不是Borel集。要识别一个固定的序型，用数就够了。要识别$<_x$是*某个*序型的良序，就需要对实数作量词。
:::

::: solution exr:dsdt-other-first
在$G(A^+)$中，I的第一步$x_0$没有意义。设$y = (x_1, x_2, x_3, \dots)$。在接下来的对局中，II写$y_0, y_2, \dots$，I写$y_1, y_3, \dots$。若$y \in A$，则II获胜。所以在第一步之后，II扮演了$G(A)$中先手的角色。

- 若$\tau$是I在$G(A)$中的获胜策略，则II以如下方式赢得$G(A^+)$：他忽略$x_0$，并走$y_{2k} = \tau(y \restriction 2k)$。
- 若$\rho$是II在$G(A)$中的获胜策略，则I以如下方式赢得$G(A^+)$：她先走$x_0 = 0$，然后走$y_{2k + 1} = \rho(y \restriction (2k + 1))$。
- 若$\rho^+$是II在$G(A^+)$中的获胜策略，则I在$G(A)$中以$\tau(p) = \rho^+(0^\frown p)$获胜。
- 若$\tau^+$是I在$G(A^+)$中以第一步$c$获胜的策略，则II在$G(A)$中以$\rho(p) = \tau^+(c^\frown p)$获胜。

因此，一个游戏被决定当且仅当另一个游戏也被决定，并且赢家互换。

对于最后的问题，设$A = \{x : x_0 = 0\}$。玩家I以第一步$x_0 = 0$赢得$G(A)$，并以第一步$x_0 = 1$赢得$G(\mathcal{N} \setminus A)$。所以仅取补集是不够的。玩家还必须互换角色。
:::

::: solution exr:dsdt-ad-no-wellorder
假设实数有一个良序，并设$\kappa$是与$\mathcal{C}$等势的最小序数。一个完美集$P \subseteq \mathcal{C}$形如$[T]$，而树$T$可以用一个实数编码。所以存在一个列举$\mathcal{C}$的所有完美子集的列表$(P_\alpha)_{\alpha < \kappa}$。每个$P_\alpha$都包含$\mathcal{C}$的一个单射像，因此与$\kappa$等势。

按$\alpha < \kappa$递归，令$a_\alpha$为$P_\alpha$中在给定良序下不同于所有$a_\beta$和所有满足$\beta < \alpha$的$b_\beta$的最小元素。令$b_\alpha$为$P_\alpha$中不同于$a_\alpha$和所有满足$\beta < \alpha$的$a_\beta$和$b_\beta$的最小元素。这是可能的，因为我们避开不到$\kappa$个点。令$A = \{a_\alpha : \alpha < \kappa\}$。没有$b_\alpha$属于$A$。

每个完美集$P_\alpha$都包含点$b_\alpha \notin A$和点$a_\alpha \in A$。所以$A$和$\mathcal{C} \setminus A$都没有完美子集。由@thm:dsdt-perfect-set-game的第1部分，I在$A$和$\mathcal{C} \setminus A$的完美集游戏中都没有获胜策略。由$\mathsf{AD}$，II在两个游戏中都有获胜策略。由第2部分，两个集合都可数。所以$\mathcal{C}$可数，矛盾。
:::

::: solution exr:dsdt-ad-choice
在第一步中，I走一个数$n = x_0$。他以后的走法没有意义。若他走法所成的实数$(x_1, x_3, x_5, \dots)$属于$A_n$，则II获胜。

玩家I没有获胜策略。假设$\tau$是一个获胜策略，并设$n$是它的第一步。集合$A_n$有元素$y$。若II依次走$y$中的各项，则他战胜$\tau$，矛盾。由$\mathsf{AD}$，II有获胜策略$\rho$。设$f(n)$是当I走$n, 0, 0, 0, \dots$时，$\rho$让II走出的实数。则$f(n) \in A_n$。这就定义了$f$，无需再做选择。

对于以实数为索引的集族，I必须用无穷多步依次走完实数$x$。于是II在只知道$x$的有限多项时，就必须给出他回应的前几项。而I可以根据II的回应调整$x$的后继项。所以“I没有获胜策略”这一步失效：I的策略在II走之前并不固定$x$。若集合$A_n$不由实数组成，则II无法用可数多个数来命名$A_n$中的一个元素。
:::

::: solution exr:dsdt-real-in-l
由@thm:dsdt-l-wellorder，集合$\mathcal{N} \cap \mathbf{L}$是$\Sigma^1_2$。所以“$x \notin \mathbf{L}$”是关于$x$的$\Pi^1_2$陈述，而“存在实数$x$满足$x \notin \mathbf{L}$”是$\Sigma^1_3$。句子“每个实数都在$\mathbf{L}$中”是它的否定，所以是$\Pi^1_3$。

假设ZFC证明了句子$\varphi$等价于一个$\Sigma^1_2$或$\Pi^1_2$句子$\psi$。再假设ZFC有可数传递模型$N$。则$M = \mathbf{L}^N$是ZFC的可数传递模型，且$\mathbf{V} = \mathbf{L}$（由@thm:cstr-minimal和@thm:gchl-choice）。设$M[G]$是@ex:dsdt-changes的扩张。它是ZFC的模型。所以$\varphi$和$\psi$在$M$中与在$M[G]$中等价。由@ex:dsdt-changes，$\varphi$在$M$中为真，在$M[G]$中为假。但$M$和$M[G]$有相同的序数，所以由@thm:dsdt-shoenfield，它们对$\psi$的看法一致。这是矛盾。
:::

::: solution exr:dsdt-coanalytic-thin
1. 假设$t_\delta = t_\varepsilon$。因此在$L_\delta$和$L_\varepsilon$中为真的句子相同。把$\varphi$在$L_\delta$中定义的元素映到$\varphi$在$L_\varepsilon$中定义的元素。“存在唯一的$v$满足$\varphi(v)$”、“$\varphi$和$\psi$定义同一个元素”、“$\varphi$的元素是$\psi$的元素”都是句子。所以这个映射是良定义的，并且是从$(L_\delta, \in)$到$(L_\varepsilon, \in)$的同构。同构的传递集相等。所以$L_\delta = L_\varepsilon$，且$\delta = \varepsilon$。

2. 假设$D$以$\omega_1$为下界，并设$\gamma < \omega_1$是大于$D$中所有成员的最小序数。阶段$L_{\omega_2}$满足$\sigma^+$以及不含幂集公理的ZF公理，并包含所有可数阶段、所有实数和$\omega_1$。所以它正确地定义了集合$D$。序数$\gamma$在$L_{\omega_2}$中可以无参数地定义。

   设$K$为$L_{\omega_2}$中所有无需参数即可定义的元素组成的集合。若“存在一个$v$满足$\varphi(v, a_1, \dots, a_n)$”在$L_{\omega_2}$中、参数取$a_1, \dots, a_n \in K$时为真，则$<_{\mathbf{L}}$-最小的这样的$v$是可定义的，因为各$a_i$都是可定义的。所以它属于$K$。由塔斯基—沃特判别法，$K$是初等子模型。它是可数的，因为公式只有可数多个。由@thm:gchl-condensation，其坍缩映射$\pi$把它映射到某个$L_\eta$上，且$\eta < \omega_1$。句子$\sigma^+$在$L_\eta$中为真。某元素若在$L_{\omega_2}$中由$\varphi$定义，它在映射下的像就是在$L_\eta$中由$\varphi$定义的元素。所以$L_\eta$中每个元素都在$L_\eta$中可定义，且$\eta \in D$。

   我们有 $\gamma \in K$。从 $\omega$ 到 $\gamma$ 的最小满射（若 $\gamma > 0$）以及每个数都属于 $K$，所以 $\gamma \subseteq K$。因此 $\pi(\gamma) = \gamma$，且 $\gamma < \eta$。但 $\eta \in D$ 推出 $\eta < \gamma$，矛盾。

3. 设$t \in \mathcal{C}$。若句子在其编号处的$t$取值为$1$，就称它是*$t$-真的*。考虑以下条件：

   - (a) $t$在每个不是句子编号的数上取值为$0$。$t$-真句子的集合对证明封闭，并且对每个句子$\varphi$，恰好包含$\varphi$和$\neg \varphi$中的一个。它包含$\sigma^+$和外延公理；
   - (b) 对于每个公式$\varphi(v)$，句子“如果存在一个$v$满足$\varphi(v)$，那么存在唯一一个$\vartheta$-最小的$v$满足$\varphi(v)$”是$t$-真的。

   设$t$满足这些条件。取公式$\varphi(v)$，要求“恰有一个$v$满足$\varphi(v)$”是$t$-真的。若“两个公式定义同一个元素”是$t$-真的，就称它们相等；从每一类中取编号最小的公式。令$\varphi \mathrel{E} \psi$成立，当且仅当“$\varphi$定义的元素是$\psi$定义的元素”是$t$-真的。这样得到一个结构$H_t$。它的域是无限的，因为每个自然数都可定义。给域编号，就得到$\omega$上的一个结构，它在$t$中是算术的。对公式作归纳可得：关于某些元素的陈述在$H_t$中为真，当且仅当谈论其定义公式的句子是$t$-真的。在“存在”这一步，条件(b)给出了一个可定义的元素。所以$H_t$中为真的句子正是$t$-真的句子，并且$H_t$中每个元素都在$H_t$中可定义。

   我们断言：$t \in A$当且仅当（a）、（b）和
   - (c) $H_t$是良基的。

   设$t = t_\delta$，其中$\delta \in D$。则（a）成立。条件（b）也成立，因为$<_{\mathbf{L}}$良序化$L_\delta$，且$\vartheta$在其中定义了它。又$H_t$同构于$L_\delta$，所以它是良基的。反之，若（a）、（b）、（c）都成立，则$H_t$的坍缩是一个传递集，$\sigma$在其中为真。由@thm:cstr-recognition，它是某个$\delta$的$L_\delta$形式。它是可数的，所以$\delta < \omega_1$。它的每个元素都可定义，且$\sigma^+$在其中为真。因此$\delta \in D$，且$t = t_\delta$。

   条件（a）和（b）是算术的。条件（c）是说：对每个实数$w$，存在一个$n$，使得$w(n + 1) \mathrel{E} w(n)$为假。所以$A$是$\Pi^1_1$的。

4. 完美集不可数。对每个$\beta < \omega_1$，满足$\delta < \beta$的$t_\delta$只有可数多个。所以满足$t_\delta \in P$的序数$\delta$在$\omega_1$之下无界。设$x$为实数，使$<_x$是$\omega$上的线性序。我们断言：$x \in \mathrm{WO}$当且仅当存在某个$t \in P$和某个实数$h$，满足以下性质：$h$把$\omega$映射到$H_t$的序数中，并且$m <_x n$蕴含$h(m) \mathrel{E} h(n)$。

   设有这样的$t$和$h$。由$t \in A$，结构$H_t$是良基的。所以$<_x$没有无穷递减序列。反之，设$x \in \mathrm{WO}$，令$\varepsilon < \omega_1$为$<_x$的序型。存在$t_\delta \in P$，使$\delta > \varepsilon$。而$L_\delta$中的序数恰是各$\xi < \delta$。所以从$<_x$到$\varepsilon$的同构给出映射$h$，映入$H_t$的序数中。

   集合$P$是闭集，其他条件关于$x$、$t$、$h$都是算术的。这样$\mathrm{WO}$就会是解析集。这与@prop:dsdt-wo矛盾。所以$A$不含完美子集；又由第1和第2部分，它是不可数的。
:::

::: solution exr:dsdt-covering-game
1. 给基本集的有限并编号。玩家 I 任意报一个数，其奇偶性就是一位比特。玩家 II 报$O_n$的编号。若这个编号对应的集合超出了允许的大小，II 就输。所以 I 在某个集合$B \subseteq \mathcal{N}$上获胜，这是一个游戏$G(B)$。

2. 设$\rho$是 II 的获胜策略。对长度为$n + 1$的比特序列$s$，令$O_s$是 I 走了$s$的比特后，$\rho$在第$n$步的应答。令$O$为所有$O_s$（$s \ne \emptyset$）的并。它是开集，且长度为$n + 1$的序列共有$2^{n + 1}$个。所以
   $$ \mu(O) \le \sum_{n = 0}^{\infty} 2^{n + 1} \cdot \frac{\varepsilon}{4^{n + 1}} = \sum_{n = 0}^{\infty} \frac{\varepsilon}{2^{n + 1}} = \varepsilon . $$
   设$x \in A$。若 I 走$x$的各位比特，则 II 用$\rho$获胜。所以对某个$n$有$x \in O_{x \restriction (n + 1)}$。因此$A \subseteq O$，且$\mu^*(A) \le \varepsilon$。

3. 设$\tau$是 I 的获胜策略。令$Z$为所有这样的$x \in \mathcal{C}$组成的集合：它是在遵循$\tau$的对局中得到的结果，且其中 II 的每一步都允许。则$Z \subseteq A$。有$x \in Z$当且仅当存在实数$y$（它列出 II 的所有走法），使得这些走法都允许，且$\tau$用$x$的比特来应答它们。允许的走法可用一个实数编码。所以由@prop:dsdt-closure，$Z$是解析的。

   假设$Z$是零测集。则$Z$包含在开集$V$中，且$\mu(V) \le \varepsilon / 4$。把$V$写成互不相交的基本集$[s_0], [s_1], \dots$的并。它们的测度之和为$\mu(V)$。对每个$n \ge 0$，存在$k_n$，使得编号不小于$k_n$的基本集的总测度至多为$\varepsilon / 4^{n + 1}$，其中$k_0 = 0$且$k_n \le k_{n + 1}$。在第$n$步，令 II 取$O_n$，即编号满足$k_n \le i < k_{n + 1}$的$[s_i]$的并，其中我们取$k_{n + 1} > k_n$。这一步是允许的，且$V = \bigcup_n O_n$。令 I 按$\tau$走。结果$x$属于$Z \subseteq V$，所以 II 获胜。矛盾。（若$V$只是有限多个基本集的并，II 先取全部这些基本集，之后都取空集。）

4. 对每个$n \ge 1$，取开集$V_n \supseteq A$，使$\mu(V_n) \le \mu^*(A) + 1/n$。开集可用实数编码，所以@exr:dsdt-ad-choice允许这些选择。令$B = \bigcap_n V_n$。则$B \supseteq A$是博雷尔集，且$\mu(B) = \mu^*(A)$。

   每个博雷尔集$B' \supseteq A$都满足$\mu(B') \ge \mu^*(A)$，因为可以用测度几乎相同的开集覆盖$B'$。所以如@lem:dsdt-envelope中那样，$B$是$A$在零测集意义下的包络。我们没用佐恩引理就得到了它。所以在$\mathsf{AD}$下，关于测度的@thm:dsdt-baire-property证明成立，从而解析集可测。

   假设$Z \subseteq B \setminus A$是解析集，且不是零测集。则$Z$可测，并且它包含博雷尔集$C$，满足$\mu(C) > 0$。博雷尔集$B \setminus C$包含$A$，其测度小于$\mu^*(A)$，矛盾。

   现在考虑覆盖集合$B \setminus A$的游戏，以及任意有理数$\varepsilon > 0$。由第3部分，I 没有获胜策略。由$\mathsf{AD}$，II 有获胜策略，且由第2部分，$\mu^*(B \setminus A) \le \varepsilon$。所以$B \setminus A$是零测集，$A$可测。
:::

::: solution exr:dsdt-delta-two
1. 空局面属于$S$，因为$G(A)$不是决定性的。属于$S$的局面的每个初段都属于$S$。设$p \in S$，轮到 I 走。若对某个$m$，I 在$G(A, p^\frown m)$中有获胜策略，则她在$G(A, p)$中也有。若对所有$m$，II 在$G(A, p^\frown m)$中有获胜策略，则他在$G(A, p)$中也有。这两者都不成立。所以对某个$m$，游戏$G(A, p^\frown m)$不是决定性的，且$p^\frown m \in S$。若$p^\frown m \notin S$，则在$p^\frown m$处的游戏是决定性的，且 I 不能赢，所以 II 赢。同样，若轮到 II 走$p \in S$，且$p^\frown m \notin S$，则 I 在$p^\frown m$处获胜。

2. 集合$[S]$在$\mathcal{N}$中闭，且非空，所以它是完备度量空间。因为$A$是$\boldsymbol{\Delta}^0_2$的，$A$及其补集都是可数个闭集的并。所以$[S]$是可数个闭集的并，每个这样的闭集都包含于$A$或$A$的补集中。由@thm:baire-category，其中某个闭集包含$[S]$的一个非空开子集。这个子集包含某个$[S] \cap [p]$，其中$p \in S$。

3. 当局面$S$且由 I 走时，她下出满足$p'^\frown m \in S$的最小$m$。如果走法始终留在$S$中，则结果属于$[S] \cap [p] \subseteq A$，I 获胜。如果 II 走一步离开$S$，则按步骤 1，I 在新局面$q$上有必胜策略；此后她一直使用该策略。（这样的局面$q$只有可数多个；我们在对局开始前为每个局面选定一个必胜策略。）因此 I 在游戏$G(A, p)$中获胜。但$p \in S$说明这个游戏不确定。

4. 若$[S] \cap [p] \cap A = \emptyset$，则交换角色用同样的论证可知 II 在$G(A, p)$中获胜。因此第 2 步的两种情况都不可能，故$G(A)$是确定的。

   对$\boldsymbol{\Sigma}^0_2$集$A$来说，其补集只是一个可数个开集的交，因此步骤 2 失效。例如，$[S]$可以是$\mathcal{C}$，$A \cap [S]$可取只有有限个 1 的序列组成的集合。于是没有$[S] \cap [p]$包含于$A$或其补集中。对$\boldsymbol{\Sigma}^0_2$集的证明则在树中删去更多局面，用一个超限长的递归进行。
:::

::: solution exr:dsdt-ones-program
函数`OnesWinner(n, m, 0)`给出胜者。I 获胜的长度$n$满足$1 \le n \le 20$：

| $m$ | $n$ |
| --- | --- |
| $1$ | 所有 $n$ |
| $2$ | 所有奇数$n$ |
| $3$ | $1, 5, 7, 11, 13, 17, 19$ |
| $4$ | $1, 7, 9, 15, 17$ |
| $5$ | $1, 9, 11, 19$ |
| $6$ | $1, 11, 13$ |
| $7$ | $1, 13, 15$ |
| $8$ | $1, 15, 17$ |

*规则。* 设$m \ge 2$。I 获胜当且仅当$n = 2k + 1$为奇数，且$m$整除$k$或$k + 1$。

*奇数长度。* 设$n = 2k + 1$。若$m$整除$k + b$且余数为$b \in \{0, 1\}$，则 I 先写$b$，然后每步写相反的比特。共有$k + b$个 1，因此她获胜。若$m$既不整除$k$也不整除$k + 1$，则 II 每步写相反的比特。在$2k$个比特之后有$k$个 1，最后共有$k$或$k + 1$个 1。因此 II 获胜。

*偶数长度。* 设$n = 2k \ge 2$。若$m$不整除$k$，则 II 总是写相反的比特，共有$k$个 1。若$m$整除$k$，则 II 在前$k - 1$对中写相反的比特，最后一比特照抄 I。共有$k - 1$或$k + 1$个 1。由于$m \ge 2$，这两个数都不能被$m$整除。因此 II 获胜。

测试包会把这条规则与程序在$m \le 8$和$n \le 20$下所有余数上的结果进行比较。
:::

::: solution exr:dsdt-lean
```lean
import Mathlib

/-- A finite game tree. At a leaf, `true` means that player I wins. -/
inductive GameTree
  | leaf (win : Bool)
  | node (n : Nat) (next : Fin (n + 1) → GameTree)

namespace GameTree

/-- Player I can force a win. The first argument says if I is to move. -/
def WinsI : Bool → GameTree → Prop
  | _, leaf w => w = true
  | true, node _ next => ∃ m, WinsI false (next m)
  | false, node _ next => ∀ m, WinsI true (next m)

/-- Player II can force a win. -/
def WinsII : Bool → GameTree → Prop
  | _, leaf w => w = false
  | true, node _ next => ∀ m, WinsII false (next m)
  | false, node _ next => ∃ m, WinsII true (next m)

theorem not_winsI (t : GameTree) : ∀ b, ¬ WinsI b t ↔ WinsII b t := by
  induction t with
  | leaf w => intro b; cases b <;> simp [WinsI, WinsII]
  | node n next ih => intro b; cases b <;> simp [WinsI, WinsII, ih]

/-- Exactly one of the two players can force a win. -/
theorem determined (b : Bool) (t : GameTree) :
    (WinsI b t ∨ WinsII b t) ∧ ¬ (WinsI b t ∧ WinsII b t) := by
  rw [← not_winsI t b]
  exact ⟨Classical.em _, fun h => h.2 h.1⟩

end GameTree
```

类型`Fin (n + 1)`至少有一个元素，因此每个节点都有一个下一棵树。`WinsI`和`WinsII`的第一个参数表示是否轮到玩家 I 走。“I 不能强制获胜”与“II 可以强制获胜”是同一个命题，可用对树的归纳来证明。“存在一步”的否定是“所有步都不”，而归纳假设处理下一棵树。最后由排中律得到结论。

考虑一个无限游戏：对局一旦离开一棵有限树，胜者就已确定。I 获胜的对局集合既是开集又是闭集。在@thm:dsdt-gale-stewart的证明中，所有秩都是有限的，集合$W_\alpha$的递归也就是树上的递归。
:::
