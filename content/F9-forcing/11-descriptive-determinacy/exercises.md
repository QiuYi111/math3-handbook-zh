---
title: 练习
---

实数是$\mathcal{N}$的元素。习题中若未指明其他理论，则使用ZFC。

::: exercise exr:dsdt-six-moves {level=1}
两位玩家轮流写六个比特，I 先开始。如果 1 的个数能被$4$整除，则 I 获胜。谁有必胜策略？请给出。若 II 先开始，情况如何变化？
:::

::: exercise exr:dsdt-rationals {level=1}
证明有理数集$\mathbb{Q}$是$\mathbb{R}$的$\boldsymbol{\Sigma}^0_2$子集，且它不是$\boldsymbol{\Pi}^0_2$。（$\mathbb{R}$中各类的定义相同。）
:::

::: exercise exr:dsdt-finite-win {level=1}
设$A \subseteq \mathcal{N}$为有限集。给出 II 在$G(A)$中的必胜策略。II 的哪些步是关键的？对带元素列表的可数集$A$做同样的事。
:::

::: exercise exr:dsdt-singletons {level=1}
设$a \in \mathcal{N}$。证明$\{a\}$是闭集。描述它的树，即所有满足$x \restriction n$且$x \in \{a\}$的集合。若树$T$的每个节点都是某个分支的初始段，那么对$\omega$上的哪些树$T$，$[T]$恰好有一个元素？
:::

::: exercise exr:dsdt-countable-operations {level=2}
设$A_0, A_1, \dots$为实数上的解析集，其闭集$F_i$如@def:dsdt-projective所述。给出投影分别为$\bigcup_i A_i$和$\bigcap_i A_i$的闭集。不要使用程序或编码。你在哪里用到了可数选择？
:::

::: exercise exr:dsdt-no-universal-borel {level=2}
证明不存在博雷尔集$U \subseteq \mathcal{N}^2$，使每个实数上的博雷尔集都是它的截面$U_a$。为什么这不与@prop:dsdt-borel-strict矛盾？
:::

::: exercise exr:dsdt-borel-continuum {level=2}
设$B$是实数上的一个不可数的博雷尔集。在ZF加上可数选择的条件下，证明$B$与$\mathcal{N}$之间存在双射。然后在ZFC中证明博雷尔集仅有$2^{\aleph_0}$个，实数上的集合仅有$2^{2^{\aleph_0}}$个。
:::

::: exercise exr:dsdt-cantor-bendixson {level=2}
设$F \subseteq \mathcal{N}$为闭集，令$T$为所有满足$x \in F$的$x \restriction n$组成的集合。对树$S$，令$S'$为$S$中具有两个互不包含的延拓的节点$s \in S$所成的集合。对极限序数$\lambda$，令$T_0 = T$、$T_{\alpha + 1} = (T_\alpha)'$、$T_\lambda = \bigcap_{\alpha < \lambda} T_\alpha$。

1. 证明对某个$\alpha < \omega_1$有$T_\alpha = T_{\alpha + 1}$。称这棵树为$T_\infty$。
2. 证明对每个$\alpha$，$[T_\alpha] \setminus [T_{\alpha + 1}]$是可数的。
3. 证明：若$T_\infty = \emptyset$，则$F$是可数的；若$T_\infty \ne \emptyset$，则$[T_\infty]$是$F$的完美子集。求至多含一个$1$的$x \in \mathcal{C}$所成集合的$T_1$和$T_2$。
:::

::: exercise exr:dsdt-codes-of-omega {level=2}
设$W$是所有使$(\omega, <_x)$具有序型$\omega$的$x \in \mathrm{WO}$所成的集合。只用关于数的量词写出$W$的定义，并找出包含$W$的博雷尔层次。将其与@prop:dsdt-wo比较。
:::

::: exercise exr:dsdt-other-first {level=2}
对$A \subseteq \mathcal{N}$令$A^+ = \{x \in \mathcal{N} : (x_1, x_2, x_3, \dots) \notin A\}$。证明$G(A)$是可确定的当且仅当$G(A^+)$是可确定的，并说明谁在哪个博弈中获胜。然后找出集合$A$，使 I 在$G(A)$和$G(\mathcal{N} \setminus A)$中都获胜。
:::

::: exercise exr:dsdt-ad-no-wellorder {level=2}
在 ZF 加$\mathsf{AD}$中工作，只使用@thm:dsdt-perfect-set-game。假设实数有一个良序。构造集合$A \subseteq \mathcal{C}$，使$A$和$\mathcal{C} \setminus A$都没有完美子集，并得出矛盾。
:::

::: exercise exr:dsdt-ad-choice {level=2 source=mycielski1964}
在 ZF 加$\mathsf{AD}$中工作。设$A_0, A_1, A_2, \dots$为非空的实数集。找出一个博弈，其中 II 的必胜策略给出函数$f$，对所有$n$都有$f(n) \in A_n$。为什么该证明对一族$(A_x)_{x \in \mathcal{N}}$或不只含实数的集合不成立？
:::

::: exercise exr:dsdt-real-in-l {level=3}
证明句子“每个实数都在$\mathbf{L}$中”是$\Pi^1_3$。然后在 ZFC 中证明：若它在 ZFC 中分别等价于一个$\Sigma^1_2$或$\Pi^1_2$句子，那么 ZFC 没有可数传递模型。
:::

::: exercise exr:dsdt-coanalytic-thin {level=3 source=moschovakis2009}
本题证明@prop:dsdt-l-thin-set。假设$\mathbf{V} = \mathbf{L}$。设$D$为所有$\delta < \omega_1$的集合，使得$\sigma^+$在$L_\delta$中为真，且$L_\delta$的每个元素都能在$(L_\delta, \in)$中用不含参数的公式定义。对$\delta \in D$，令$t_\delta \in \mathcal{C}$为在$L_\delta$中为真的句子的编号所成集合的特征函数。令$A = \{t_\delta : \delta \in D\}$。

1. 证明$\delta \mapsto t_\delta$是单射的。
2. 证明$D$是不可数的。假设$D$的所有元素都小于某个可数序数，令$\gamma$为这样的最小序数，并考察$L_{\omega_2}$的可定义元素。
3. 对$t \in \mathcal{C}$，用根据$t$定义元素的公式，在$\omega$上构造结构$H_t$。证明$A$是$\Pi^1_1$。
4. 设$P \subseteq A$是完美的。证明满足$t_\delta \in P$的序数$\delta$在$\omega_1$之下无界。从而推出$\mathrm{WO}$是解析的，矛盾。
:::

::: exercise exr:dsdt-covering-game {level=3 source=mycielskiswierczkowski1964}
在 ZF 加$\mathsf{AD}$中工作。对$A \subseteq \mathcal{C}$，令$\mu^*(A)$为$\mu(O)$在开集$O \supseteq A$上的下确界。设$\varepsilon > 0$为有理数。在*覆盖博弈*中，玩家 I 下棋子$x_0, x_1, \dots$。在第$n$步，玩家 II 下一个集合$O_n$，它是若干个基集$[s]$的有限并，且满足$\mu(O_n) \le \varepsilon / 4^{n + 1}$。若$x = (x_0, x_1, \dots) \in A$且$x \notin \bigcup_n O_n$，则玩家 I 获胜。

1. 将其编码为$\omega$上的博弈。
2. 证明：若 II 有必胜策略，则$\mu^*(A) \le \varepsilon$。
3. 证明：若 I 有必胜策略，则$A$包含一个不是零测集的解析集。
4. 设$A \subseteq \mathcal{C}$为任意集合。找出博雷尔集$B \supseteq A$，使$B \setminus A$不包含任何正测度的解析集，并证明$A$是可测的。
:::

::: exercise exr:dsdt-delta-two {level=4 source=moschovakis2009}
本题分步证明：若$A \subseteq \mathcal{N}$是$\boldsymbol{\Delta}^0_2$，则可确定$G(A)$。对位置$p$，令$G(A, p)$为从$p$开始的游戏。假设$G(A)$不可确定，令$S$为所有位置$p$构成的集合，使得每个满足$i \le \operatorname{len}(p)$的游戏$G(A, p \restriction i)$都不可确定。

1. 证明$S$是一棵树，其中每个节点都能延长。若轮到 I 在$p \in S$中走步，那么关于满足$p^\frown m \notin S$的走步$p^\frown m$，你知道什么？
2. 在空间$[S]$中运用贝尔纲定理，找出一个$p \in S$，使得$[S] \cap [p] \subseteq A$或$[S] \cap [p] \cap A = \emptyset$。
3. 设$[S] \cap [p] \subseteq A$。证明 I 在$G(A, p)$中有获胜策略。只要 II 留在$S$中，她就留在其中。当 II 离开$S$时，她怎么做？
4. 完成证明。对于$\boldsymbol{\Sigma}^0_2$集合$A$，证明在哪里失效？
:::

::: exercise exr:dsdt-ones-program {level=2 compute=true}
玩家一获胜当且仅当$n$位中1的个数能被$m$整除。使用包`examples/F9/games`，或编写自己的程序，求出所有$m \le 8$和$n \le 20$情况下的胜者。给出一个规则并加以证明。（对于$m \ge 2$，分别考虑偶数和奇数$n$的情况。）
:::

::: exercise exr:dsdt-lean {level=2 lean=true}
有限游戏树或者是一个标明胜者的叶子，或者是一个节点，其下有有限多个（至少一个）下一层子树。在 Lean 中定义这种类型。定义玩家 I 或玩家 II 能强制获胜的含义，其中双方轮流走步。证明两者中恰有一个能强制获胜。为什么这正是有限树上开游戏的定理？
:::

## 讨论一下

- *向朋友解释。* 用@fig:dsdt-opening说明 II 为什么在五比特游戏中会输。然后改变游戏，使 II 能赢，并让你的朋友找出他的计划。
- 有人说：“选择公理为真，决定性公理为假，所以决定性没什么意思。”你怎么回答？使用类$\mathbf{L}(\mathbb{R})$。
- *讲出来。* 在一条画好的直线上用区间玩巴拿赫-马祖尔游戏。玩家 II 想要避开所有有理数。哪句话描述了他的计划？
- 力迫不能决定黎曼猜想，但能从两个方向决定 CH。那么 CH 是不是一个关于现实的问题？收集一个支持“是”的论证和一个支持“否”的论证。
- 项目：扩展该包，使之适用于胜者取决于 1 的*最长连续段*的游戏。在哪些长度下 I 获胜？你的哪些发现能够证明？
