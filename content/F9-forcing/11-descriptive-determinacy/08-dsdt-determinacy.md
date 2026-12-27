---
title: 确定性带来了什么
---

为什么研究实数集的人要关心游戏？对于集合$A$的许多性质，都存在一种游戏，其中有获胜策略*就是*证明$A$具有该性质的证明。本节介绍两种这样的游戏。它在带实数集可数选择公理的 ZF 中成立。

## 完美集合的游戏

设$A \subseteq \mathcal{C}$。在*完美集游戏*中，玩家 I 写下一个有限的比特序列$s_0$，它可以是空的。玩家 II 写下一个比特$b_0$。然后 I 再写下一个有限比特序列$s_1$，II 再写下一个比特$b_1$，如此继续。结果是

$$ x = s_0{}^\frown b_0{}^\frown s_1{}^\frown b_1{}^\frown s_2{}^\frown \cdots \in \mathcal{C} , $$ {#eq:dsdt-perfect-play}

I 在$x \in A$时获胜。因此，是 II 一次又一次决定路径的走向。

::: theorem thm:dsdt-perfect-set-game (完美集合游戏)
1. 玩家 I 有获胜策略，当且仅当$A$有完美子集。
2. 玩家 II 有获胜策略，当且仅当$A$是可数的。
:::

::: proof
1. 设$\tau$是 I 的获胜策略。对每个$z \in \mathcal{C}$，让 II 按$z$的各位来走，设结果为$f(z)$。则$f(z) \in A$。如果$z$和$z'$第一次在第$n$位不同，那么它们的前$s_n$位相同，之后才不同。所以$f$是单射，而且是连续的。因此$f(\mathcal{C})$是$A$的完美子集。反过来，设$P \subseteq A$是完美集。玩家 I 会保证：每次她走完一步后，两种回应$0$和$1$都会得到一个有限序列$p$，满足$[p] \cap P \ne \emptyset$。她能这样做：如果$[p] \cap P \ne \emptyset$，那么这个集合有两个点，她就走到它们第一次不同的位置为止。最终$x$是闭集$P$中点的极限，所以$x \in P \subseteq A$。

2. 设 $A = \{a_0, a_1, \dots\}$。在第 $b_n$ 步，玩家 II 写下 $a_n$ 在该位置所没有的比特。因此，对所有 $n$ 成立 $x \ne a_n$。反之，设 $\rho$ 是玩家 II 的一个获胜策略。考虑在 $\rho$ 之后、由玩家 I 行动的位置 $p$。若 $p$ 中写入的比特构成 $x$ 的一个前缀，则称 $p$ 为 $x$ 的 *good* 位置。空位置对每个 $x$ 都是 good 的。假设每个对 $x$ 为 good 的位置，都存在一个更长的位置，它通过一轮扩展得到，并且对 $x$ 也是 good 的。那么 $x$ 是遵循 $\rho$ 的一场博弈的结果，因此 $x \notin A$。因此，对每个 $x \in A$，存在一个 $p$ 对 $x$ 为 good，且其任何通过一轮扩展得到的位置对 $x$ 都不是 good 的。

   这样的$p$决定了$x$。设$n$是在$p$中写下的比特数。对每个$i \ge 0$，玩家 I 都可以写下$x_n, \dots, x_{n + i - 1}$。$\rho$的回答$b$不是$x_{n + i}$，否则新局面对$x$就是好的。所以$x_{n + i} = 1 - b$。这样就从$p$和$\rho$逐一计算出$x_n, x_{n + 1}, \dots$。局面$p$只有可数多个，因此$A$是可数的。
:::

## Banach 与 Mazur 的游戏

设$A \subseteq \mathcal{N}$。在 **Banach-Mazur 游戏**中，两位玩家轮流写下一个*非空*有限数序列$s_0, s_1, s_2, \dots$。玩家 I 先开始。若$x = s_0{}^\frown s_1{}^\frown s_2{}^\frown \cdots$属于$A$，她就获胜。换句话说：两位玩家依次选择基本开集，每一个都在上一个之内，而 I 希望公共点在$A$中（@fig:dsdt-banach-mazur）。

::: figure fig:dsdt-banach-mazur {fig=f9-dsdt-banach-mazur width=0.95}
直线上的 Banach 与 Mazur 游戏。区间缩小到一个点。II 在自己的每一步中都避开一个无处稠密集$F_n$（打叉标记），所以这个点在$\bigcup_n F_n$之外。
:::

::: example ex:dsdt-bm-strategy (贫集的策略)
设$A$为$x \in \mathcal{N}$中$0$仅有限次出现的集合。则$A = \bigcup_n F_n$，其中$F_n$是$x$的闭集，且对所有$i \ge n$满足$x_i \ne 0$。每个$F_n$都是处处稀疏的，因此$A$是微小集。玩家II始终写出序列$(0)$。则$x$包含无限多个零，因此II获胜。
:::

::: theorem thm:dsdt-banach-mazur (巴拿赫与马祖尔)
1. 玩家 II 有获胜策略，当且仅当$A$是贫集。
2. 玩家 I 有获胜策略，当且仅当对某个有限序列$s$，$[s] \setminus A$是贫集。
:::

::: proof
1. 设$A \subseteq \bigcup_n F_n$，其中$F_n$是闭的无处稠密集。在玩家 II 的第$n$步中，他把局面$p$延长为满足$[p'] \cap F_n = \emptyset$的更长序列$p'$。所以$x \notin A$。反过来，设$\rho$是 II 的获胜策略。和上一个证明一样，对每个$x \in A$，都存在一个对$x$好的局面$p$，并且它延长一轮后的局面都不对$x$好。令$K_p$为所有对$p$具有这一性质的$x$组成的集合。所以$A \subseteq \bigcup_p K_p$，这是可数并。我们证明$K_p$是无处稠密集。设$q$是在$p$中写下的序列。那么$K_p \subseteq [q]$。设$t$是$q$的任一真扩充。如果 I 写下$t$剩余的部分，那么$\rho$会用某个$u$来回应。新局面对每个$x \in [t^\frown u]$都是好的。所以$[t^\frown u] \cap K_p = \emptyset$。因此，每个开集都包含一个与$K_p$不相交的开集。

2. 设$\tau$是 I 的获胜策略，$s$是她的第一步。从那以后由 II 先走，I 用$\tau$回应，并且总能得到$A$中的一个点。所以，在$[s]$内的游戏中，如果 II 先走并且想得到$[s] \setminus A$中的一个点，那么另一方有获胜策略。根据第 1 部分，这个集合是贫集。反过来，设$[s] \setminus A$是贫集。我们可以把$s$取得更长一些，所以$s \ne \emptyset$。玩家 I 写下$s$。此后她用第 1 部分的策略避开$[s] \setminus A$。
:::

这两个游戏都是在$\omega$上的游戏。我们给有限序列编号，玩家报出编号。如果 II 必须写一个比特，他就报出任意一个数，只有它的奇偶性起作用。所以，$A$的完美集游戏是一个游戏$G(B)$，其中$B$是$A$在某个连续映射下的原像。另一个游戏也是如此。这给出了一种方法：

::: corollary cor:dsdt-regularity-from-games (确定性带来规律性)
设$\Gamma$是类$\boldsymbol{\Sigma}^1_n$或$\boldsymbol{\Pi}^1_n$（其中$n \ge 1$），或者是所有实数集构成的类。如果对每个$B \in \Gamma$而言$G(B)$都是确定的，那么$\Gamma$中的每个集合都具有完美集性质和 Baire 性质。
:::

::: proof
*完美子集。* 对于$A \subseteq \mathcal{C}$，这由@thm:dsdt-perfect-set-game给出。我们通过映射$e$将集合$A \subseteq \mathcal{N}$移入$\mathcal{C}$，该映射把$x$写成$x_0$个1、一个0、$x_1$个1、一个0，如此继续。这个$e$是从$\mathcal{N}$到含无穷多个0的二进制序列集合的同胚。由@prop:dsdt-closure可知，$e(A)$属于$\Gamma$。$e(A)$的完美子集都是紧集的，因此它在$e$下的原像是$A$的完美子集。

*巴拿赫-马祖尔游戏的性质。* 设$A \in \Gamma$，并设$U$为所有满足$[s] \setminus A$是稀疏集的$[s]$的并集。那么$U \setminus A$是稀疏集，因为它是可数个稀疏集的并。我们玩关于$A \setminus U$的巴拿赫-马祖尔游戏。如果玩家一有获胜策略，那么对某个$s$，$[s] \setminus (A \setminus U)$会是稀疏集。于是$[s] \setminus A$是稀疏集，所以$[s] \subseteq U$，而$[s] \setminus (A \setminus U) = [s]$是稀疏集，这是错误的。因此玩家二有获胜策略，且$A \setminus U$是稀疏集。所以$A \mathbin{\triangle} U$是稀疏集。
:::

::: definition def:dsdt-ad (确定性公理)
**确定性公理**，$\mathsf{AD}$，指出对每个集合$A \subseteq \mathcal{N}$，游戏$G(A)$都是确定的。
:::

::: theorem thm:dsdt-ad (确定性的推论)
ZF 加上 $\mathsf{AD}$可证：

1. 每一族可数多个非空实数集都有选择函数；
2. 每个实数集都具有完美集性质和巴拿赫-马祖尔游戏的性质；
3. 每个集合$A \subseteq \mathcal{C}$都是可测的；
4. 实数集不存在良序，因此选择公理是错误的。
:::

::: proof
第一部分是@exr:dsdt-ad-choice。所以在$\mathsf{AD}$下，本节用到的可数选择成立，第二部分是@cor:dsdt-regularity-from-games。第三部分是@exr:dsdt-covering-game：在其中，玩家一试图下棋走出$A$中的一个点，而玩家二用测度很小的开集覆盖这些点。对于第四部分，假设实数集有良序。那么@prop:dsdt-undetermined证明中的递归可行，因为策略可以由实数编码，并且每一步选择都取最小的玩法。所以存在某个游戏不是确定的。直接论证见@exr:dsdt-ad-no-wellorder。
:::

第二部分对基数有影响。在$\mathsf{AD}$下，不存在从$\omega_1$到实数集的单射：它的像会不可数，因而含有完美子集，于是所有实数就会有良序。所以$\omega_1$和$2^\omega$是两个无法比较的不可数基数。

那么$\mathsf{AD}$是一个好公理吗？如果把它作为适用于所有集合的公理，就要牺牲选择公理，代价很高。因此，Mycielski 和 Steinhaus@mycielskisteinhaus1962的提议如今有了另一种用法。我们以 ZFC 作为论域的公理，只对实数的*可定义*集合要求确定性。对于射影集，我们在$\mathbf{V}$中理解这一点。我们也问$\mathsf{AD}$是否在内模型$\mathbf{L}(\mathbb{R})$（@def:cstr-relative）中成立。它包含所有实数，以及一切能由实数构造出的集合。如果$\mathsf{AD}$在那里成立，那么其中就没有这些实数的良序。

## 索洛维模型

所有实数集合的正则性无需博弈即可实现。强迫法能提供它。

::: theorem thm:dsdt-solovay (索洛维)
假设 ZFC 有一个包含不可达基数的可数传递模型。那么：

1. 存在 ZFC 的可数传递模型，其中每个射影实数集都可测、具有巴拿赫-马祖尔游戏的性质并且具有完美集性质；
2. 存在满足依赖选择的 ZF 的可数传递模型，其中*每个*实数集都具有这三个性质。
:::

这里我们只陈述这个定理@solovay1970。第一个模型是用一个偏序集作力迫扩张得到的，该偏序集把小于不可达基数的所有序数都变成可数的，做法如第7.7节所述。第二个模型是它的内模型。不可达基数不能去掉：从每个实数集都可测、且满足 ZF 与依赖选择的模型出发，可以得到带有不可达基数的 ZFC 模型。但对于巴拿赫-马祖尔游戏的性质（即贝尔性质），不需要大基数。这两个结果都出自 Saharon Shelah@shelah1984。

::: check chk:dsdt-determinacy
1. 在$A = \mathcal{C}$的完美集合游戏中，描述玩家一的所有获胜策略。
2. 在巴拿赫-马祖尔游戏中，为什么这些序列必须非空？
3. 设$A$是使巴拿赫-马祖尔游戏不确定的集合。关于$A$的贝尔性质，你知道些什么？
4. $\mathsf{AD}$是否说对每个集合$X$，$G_X(A)$都是确定的？请给出一个集合$X$，使得关于$X$的游戏是一个选择陈述。
:::
