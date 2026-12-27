---
title: 泰特方法
---

本节证明：无论每一步收缩哪一个红化子，任何带类型的项的归约都会终止。@sec:stlc-weak的证明并不能说明这一点，因为它仅遵循一种策略。该方法是塔伊（Tait）提出的：为每种类型定义一个项的集合，即该类型的可归约项，并证明这些项是强归约化的，且每一个带类型的项都是可归约的。本节首先给出一个计划和一张性质对照表。

本节中的项是纯λ项，其类型系统采用 Curry 风格。Church 风格项的约化与其擦除后的约化步骤一致，因此这些结论也适用于 Church 风格项。SN 是强归约的纯项集合，$\nu(M)$表示$M \in \mathrm{SN}$的最长约化步数（$M$（@def:ulc-normalizing））。

## 为什么对项进行归纳失败

一个通过归纳法证明每个类型项都具有正常化（SN）性质的证明，在处理应用时会失效。如果$M$和$N$都具有正常化性质，那么$M N$未必具有：$\lambda x.x x$处于正常形式，而$(\lambda x.x x)(\lambda x.x x) = \Omega$没有正常形式。类型必须进入归纳过程，并且必须对函数类型的项做出比“处于正常化”更强的断言。它必须说明：该项在应用于一个具有适当类型的强正常化论元时，会产生一个强正常化的结果。泰特（Tait）的想法是，将这一性质作为定义，通过类型进行归纳。

::: definition def:stlc-reducible (可约项)
对每种类型$A$，通过$A$上的归纳法定义纯项集合$\mathrm{Red}_A$：

1. $\mathrm{Red}_A = \mathrm{SN}$对于一个原子 $A$；
2. $\mathrm{Red}_{A \to B}$是满足$M N \in \mathrm{Red}_B$的所有$M$项组成的集合，对每一个$N \in \mathrm{Red}_A$都成立。

$\mathrm{Red}_A$中的一个项是类型为$A$的**可约项**。若一个项不是抽象项，则称为中性项，即它是一个变量或一个应用。
:::

::: lean def:stlc-reducible
:::

$\mathrm{Red}_A$包含纯项，无论是否带类型。中性项$M$具有如下性质：将其置于一个论元前不会产生可约式；$M N$的可约式是$M$和$N$的可约式，因为$M$不是$\lambda$。

## 计划

证明分为四个步骤。

1. 证明每个集合$\mathrm{Red}_A$的三个性质，对$A$（@prop:stlc-reducible-sn）进行归纳。其一说明可约项是强归约的；其余两个性质是归纳过程所需的条件。
2. 证明：当将任一可约项代入抽象的变量后，其体（body）可约时，该抽象是可约的（@lem:stlc-abstraction）。
3. 证明：将自由变量替换为可归约项后，一个带类型的项也是可归约的（@thm:stlc-tait），通过类型推导的归纳法来完成。第二步是${\to}\mathrm{I}$的情况。
4. 将自由变量本身代入（@thm:stlc-strong-normalization）。变量可通过第1步归约，因此每个类型项都是可归约的，并且是强归约的。

表格列出了谓词。每行都是通过类型上的归纳法来定义或证明的。

| 谓词 | 对一个原子 $A$ | 对 $A \to B$ |
| --- | --- | --- |
| $M \in \mathrm{Red}_A$ | $M \in \mathrm{SN}$ | $M N \in \mathrm{Red}_B$ 对所有 $N \in \mathrm{Red}_A$ |
| CR1: $\mathrm{Red}_A \subseteq \mathrm{SN}$ | 定义 | 由 CR1 得 $B$，由 CR3 得 $A$ |
| CR2：对 $\to_\beta$ 闭合 | 一个 SN 中项的约简项仍在 SN | 由 $B$ 的 CR2 得出 |
| CR3：$\mathrm{Red}_A$中所有一步归约项均为$\mathrm{Red}_A$中的项 | 无限归约会经过一个一步归约 | 由$A$的CR1和CR2以及$B$的CR3得出 |

@fig:stlc-reducibility画出这些集合。

::: figure fig:stlc-reducibility {fig=f7-stlc-reducibility width=1.0}
三种类型的可约项。对于每种类型$A$，最外层方框表示所有纯项，中间方框是 SN，内层方框是$\mathrm{Red}_A$；项$\Omega$在 SN 之外。对原子类型$o$，内层方框就是整个 SN。对$o \to o$，内层方框更小：$\lambda x.x x$属于 SN，但不属于$\mathrm{Red}_{o \to o}$，因为它作用于属于 SN 的$\lambda x.x x$时，会得到$\Omega$。对$(o \to o) \to o$，当$\omega = \lambda x.x x$时，项$\lambda f.f\,\omega\,\omega$属于 SN，但不属于$\mathrm{Red}_{(o \to o) \to o}$，因为它作用于属于$\mathrm{Red}_{o \to o}$的$\lambda a.a$时，会归约为$\Omega$。但$\lambda x.x x$属于$\mathrm{Red}_{(o \to o) \to o}$，因为对每个$N \in \mathrm{Red}_{o \to o}$都有$N N \in \mathrm{SN}$。变量$y : o$、项$\lambda x.x$和项$\lambda f.f y$分别是这三种类型的带类型项，且都在内层方框中。DONE
:::

## 第一步：三个性质

::: proposition prop:stlc-reducible-sn (可约项的性质)
对于每种类型 $A$：

1. (CR1) $\mathrm{Red}_A \subseteq \mathrm{SN}$。
2. （CR2）如果$M \in \mathrm{Red}_A$和$M \to_\beta M'$，那么$M' \in \mathrm{Red}_A$。
3. （CR3）如果$M$是中性且每一个$M'$带有$M \to_\beta M'$都属于$\mathrm{Red}_A$，那么$M \in \mathrm{Red}_A$。

特别地，由CR3可知，每个变量都出现在$\mathrm{Red}_A$中，因为变量是中性元且没有一步约化。
:::

::: proof
由$A$进行归纳，证明三个性质。

设$A$为一个原子，因此$\mathrm{Red}_A = \mathrm{SN}$成立。CR1由定义成立。对于CR2，$M'$的无限归约将得到$M$中的某一项，且步骤$M \to_\beta M'$位于其前。对于CR3，$M$的无限归约始于步骤$M \to_\beta M'$，之后变为$M'$的无限归约；因此，若每一个这样的$M'$均属于SN，则$M$也属于SN。

设该类型为$A \to B$，其对$A$和$B$具有三个已知性质。

对于CR1，设$M \in \mathrm{Red}_{A \to B}$，设$x$为一个变量。则由CR3对$A$得$x \in \mathrm{Red}_A$，所以$M x \in \mathrm{Red}_B$，再由CR1对$B$得$M x \in \mathrm{SN}$。无限归约$M \to_\beta M_1 \to_\beta M_2 \to_\beta \cdots$将得到无限归约$M x \to_\beta M_1 x \to_\beta M_2 x \to_\beta \cdots$，因此不存在这样的归约，且$M \in \mathrm{SN}$。

对于CR2，设$M \in \mathrm{Red}_{A \to B}$，$M \to_\beta M'$和$N \in \mathrm{Red}_A$。则$M N \in \mathrm{Red}_B$和$M N \to_\beta M' N$，所以$M' N \in \mathrm{Red}_B$由CR2对$B$得出。因此$M' \in \mathrm{Red}_{A \to B}$。

对于CR3，其蕴含思想，设$M$在$\mathrm{Red}_{A \to B}$中所有一步归约项均为中性，且设$N \in \mathrm{Red}_A$。我们必须证明$M N \in \mathrm{Red}_B$。由CR1对$A$、$N \in \mathrm{SN}$，我们通过$\nu(N)$上的归纳法证明该命题。项$M N$是中性的，因此由CR3对$B$可知，只需证明$M N$的每一个一步归约项均在$\mathrm{Red}_B$中。由于$M$不是抽象项，$M N$不是归约式，故$M N$的一步归约要么发生在$M$内部，要么发生在$N$内部。一步归约$M N \to_\beta M' N$根据假设得到$M' \in \mathrm{Red}_{A \to B}$，所以$M' N \in \mathrm{Red}_B$。一步归约$M N \to_\beta M N'$由CR2对$A$得到$N' \in \mathrm{Red}_A$，并有$\nu(N') < \nu(N)$，因此由归纳假设得$M N' \in \mathrm{Red}_B$。
:::

::: lean prop:stlc-reducible-sn
:::

CR3 是需要中性术语的地方。如果 $M$ 是一个抽象 $\lambda x.P$，那么 $M N$ 在根节点处将具有步骤 $(\lambda x.P) N \to_\beta P[x := N]$，而这一步骤既不在 $M$ 中，也不在 $N$ 中。关于 $M$ 的约简的假设不会涉及这一步骤。步骤 2 处理这种情况。

## 步骤2：抽象化

这一步使用了关于代入与约简的一个事实。

::: lemma lem:stlc-subst-step (代入保持步骤)
若$P \to_\beta P'$，则对每一个项$N$和变量$x$都有$P[x := N] \to_\beta P'[x := N]$。
:::

::: proof
对$\to_\beta$的定义作归纳。根部的归约步中，$P = (\lambda y.Q) R$，$P' = Q[y := R]$，并重新命名$y$，使$y \ne x$且$y \notin \operatorname{FV}(N)$。于是$P[x := N] = (\lambda y.Q[x := N])(R[x := N])$，它归约到$Q[x := N][y := R[x := N]]$，由替换引理（@thm:ulc-substitution-lemma）可知它属于$Q[y := R][x := N] = P'[x := N]$。在$P$某部分的归约步，由归纳假设，成为$P[x := N]$同一部分的归约步。
:::

::: lean lem:stlc-subst-step
:::

::: lemma lem:stlc-abstraction (可约抽象)
如果 $P[x := N] \in \mathrm{Red}_B$ 对于每一个 $N \in \mathrm{Red}_A$，那么 $\lambda x.P \in \mathrm{Red}_{A \to B}$。
:::

::: proof
设 $N \in \mathrm{Red}_A$；我们必须证明 $(\lambda x.P) N \in \mathrm{Red}_B$。变量 $x$出现在 $\mathrm{Red}_A$中，因此 $P = P[x := x] \in \mathrm{Red}_B$，且由CR1得 $P \in \mathrm{SN}$；另外 $N \in \mathrm{SN}$。我们对 $\nu(P) + \nu(N)$进行归纳证明，对所有具有该引理性质的 $P$以及所有 $N \in \mathrm{Red}_A$成立。

$(\lambda x.P) N$项是中性项，因此由$B$的CR3可知，只需证明其每一个一步约化都属于$\mathrm{Red}_B$。共有三种类型。

1. 根部的步骤得到$P[x := N]$，根据$P$的性质，它等于$\mathrm{Red}_B$。
2. 一步之内得到$P$，得到$(\lambda x.P') N$与$P \to_\beta P'$。对每一个$N'' \in \mathrm{Red}_A$，$P[x := N''] \to_\beta P'[x := N'']$由@lem:stlc-subst-step得出，因此$P'[x := N''] \in \mathrm{Red}_B$由CR2得出。所以$P'$具有引理的性质，且$\nu(P') < \nu(P)$；归纳假设给出$(\lambda x.P') N \in \mathrm{Red}_B$。
3. 一步内得到$N$得出$(\lambda x.P) N'$与$N \to_\beta N'$。然后由CR2和$\nu(N') < \nu(N)$得到$N' \in \mathrm{Red}_A$，因此归纳假设给出$(\lambda x.P) N' \in \mathrm{Red}_B$。
:::

::: lean lem:stlc-abstraction
:::

## 步骤3：每一个输入的项都是可归约的

第三步的归纳将所有自由变量的项同时处理。对于不同的变量$x_1, \dots, x_n$和项$N_1, \dots, N_n$，同时代换$M[x_1 := N_1, \dots, x_n := N_n]$由@def:ulc-substitution中的条款以所有变量一起的方式定义。变量$x_i$变为$N_i$，另一个变量保持不变，而应用则逐部分进行。对于一个抽象，$(\lambda y.P)[x_1 := N_1, \dots, x_n := N_n] = \lambda y.P[x_1 := N_1, \dots, x_n := N_n]$在$y$之后被重命名，使其与每一个$x_i$以及每一个$N_i$的自由变量不同。写出$\vec{x} := \vec{N}$作为列表。在这样重命名$y$之后，
$$ P[\vec{x} := \vec{N}][y := N] = P[\vec{x} := \vec{N}, y := N] $$ {#eq:stlc-simultaneous}
对每一个项$N$，通过关于$P$的归纳法。两边将$N_i$代入$x_i$，并将$N$代入$y$，由于$y$在任何$N_i$中均不自由，因此第二次代换不会改变$N_i$中的内容。

::: theorem thm:stlc-tait (带类型的项是可归约的)
设 $x_1 : A_1, \dots, x_n : A_n \vdash M : B$，且设 $N_i \in \mathrm{Red}_{A_i}$ 对于 $i = 1, \dots, n$。则 $M[x_1 := N_1, \dots, x_n := N_n] \in \mathrm{Red}_B$。
:::

::: proof
由$\Gamma \vdash M : B$的推导过程进行归纳，结合$\Gamma = x_1 : A_1, \dots, x_n : A_n$，对所有列表$\vec{N}$同时成立。

如果最后一条规则是 var，则存在$M = x_i$和$B = A_i$对于某个$i$，且$M[\vec{x} := \vec{N}] = N_i \in \mathrm{Red}_{A_i}$。

如果最后一条规则是${\to}\mathrm{E}$，则$M = P Q$结合$\Gamma \vdash P : C \to B$和$\Gamma \vdash Q : C$。由归纳假设可知$P[\vec{x} := \vec{N}] \in \mathrm{Red}_{C \to B}$和$Q[\vec{x} := \vec{N}] \in \mathrm{Red}_C$，因此根据$\mathrm{Red}_{C \to B}$的定义，其应用即为$M[\vec{x} := \vec{N}]$，属于$\mathrm{Red}_B$。

如果最后一条规则是${\to}\mathrm{I}$，则$M = \lambda y.P$和$B = C \to D$结合$\Gamma, y : C \vdash P : D$。将$y$在项和推导中重命名，如同在@prop:stlc-weakening的证明中所示，使得$y$与每一个$x_i$不同，并且在任何$N_i$中均不自由。然后$M[\vec{x} := \vec{N}] = \lambda y.P[\vec{x} := \vec{N}]$。令$N \in \mathrm{Red}_C$。由@eq:stlc-simultaneous、$P[\vec{x} := \vec{N}][y := N] = P[\vec{x} := \vec{N}, y := N]$以及$\Gamma, y : C \vdash P : D$推导的归纳假设，结合列表$\vec{N}, N$可知，该项属于$\mathrm{Red}_D$。因此@lem:stlc-abstraction给出$\lambda y.P[\vec{x} := \vec{N}] \in \mathrm{Red}_{C \to D}$。
:::

::: lean thm:stlc-tait
:::

归纳是对推导作的，结论同时对所有替换成立。这正是需要替换的原因：若只陈述“若$\Gamma \vdash M : B$则$M \in \mathrm{Red}_B$”，${\to}\mathrm{I}$的情形需要$P[y := N] \in \mathrm{Red}_D$，而它并不关于$P$本身，归纳假设就不适用。

## 第4步：强归约

::: theorem thm:stlc-strong-normalization (强归约)
在Church风格或Curry风格的简单类型λ演算中，每一个可类型的项都是强归约的。
:::

::: proof
设 $x_1 : A_1, \dots, x_n : A_n \vdash M : B$。每个变量 $x_i$都在 $\mathrm{Red}_{A_i}$中，由 @prop:stlc-reducible-sn所决定。因此 @thm:stlc-tait，结合 $N_i = x_i$，得到 $M = M[x_1 := x_1, \dots, x_n := x_n] \in \mathrm{Red}_B$，且由 CR1 得到 $M \in \mathrm{SN}$。一个 Church 风格项具有强归约的消去，且其每一次归约都消去为相同长度的归约，因此它本身也是强归约的。
:::

::: lean thm:stlc-strong-normalization
:::

弱归约性（@thm:stlc-weak-normalization）再次成立，而且还有更多结论：每一个策略都能达到正常形式，并且根据第一章的丘奇-罗瑟定理，其结果是相同的正常形式。因此，两个带类型的项在β-可转换的意义上等价，当且仅当它们具有相同的正常形式，这可以通过对两者进行归约来判定。Lean通过归约来检查其定义相等性，其规则更为丰富，尽管这种检查在一般情况下并非一个决策过程，第12章将再次涉及这一问题。

`ExampleLongest_typed`检验了大小不超过$10$的$6376$类型闭合项的定理。对于每一项，第一章的`Longest`搜索整个归约图，并发现其是有限的；最大的$\nu$为$3$，对应类型为$\alpha \to \alpha$的项$\lambda x.(\lambda y.y(y x))(\lambda y.y)$。该测试验证了这些项的定理，且证明涵盖了其余所有情况。

这种方法是后来归一化证明的方法。塔伊于1967年首次将其应用于哥德尔的系统T，该系统在单纯类型演算基础上增加了自然数及其递归子句 [@tait1967]；@sec:stlc-expressive说明了为何需要递归子句，@exr:stlc-tait1967则遵循塔伊的证明。吉拉德将其推广到系统F，在系统F中，类型可以是量化类型 $\forall \alpha.A$，而类型归纳不再像原来那样直接成立。他的可约性候选替代了集合 $\mathrm{Red}_A$，取所有满足CR1至CR3的集合 [@girard1989]；第六章给出了该证明。CR1、CR2和CR3这三个性质名称源自吉拉德的表述。

::: check chk:stlc-tait
1. 由定义可知，$\lambda x.x$属于$\mathrm{Red}_{o \to o}$，无需引用@thm:stlc-tait。
2. $\lambda x.x x$是否在$\mathrm{Red}_o$中？是否在$\mathrm{Red}_{o \to o}$中？
3. 在证明$A \to B$的CR3时，$A$的哪个性质使得对$\nu(N)$进行归纳成为可能？$A$的哪个性质给出了$N' \in \mathrm{Red}_A$？
:::
