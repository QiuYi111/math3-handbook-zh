---
title: 升链条件
---

本章中的环是具有$1$的可交换环。模块是指这样的环上的模，如第8章所述。

## 三个条件

设$M$是$R$-模。子模的递增链是$M$的子模组成的序列$N_1 \subseteq N_2 \subseteq N_3 \subseteq \cdots$。当存在一个$n$使得对所有$m \geq n$都有$N_m = N_n$时，称该链停止。对于环$R$作为其自身的模，其子模就是理想，因此$R$的子模的递增链就是理想的递增链。

::: definition def:noeth-acc (升链条件)
当$M$的每一条子模递增链都停止时，称$R$-模$M$满足**升链条件**。当$R$作为$R$-模满足该条件时，称环$R$满足升链条件，也就是说，$R$的每一条理想递增链都停止。
:::

::: lean def:noeth-acc
:::

第四章证明了主理想整环的条件（@lem:ufd-ascending-principal）。证明采用了链的并集，并利用了其生成元。当每个子模都是有限生成的时，同样的思想也适用，且逆命题同样成立。第三种形式的条件涉及极大元素：集合$\mathcal{S}$中的成员$N$在$\mathcal{S}$中是*极大的*，当且仅当$\mathcal{S}$中没有成员严格包含$N$。

::: theorem thm:noeth-equivalent (链条件的三种形式)
对于一个$R$-模$M$，下列条件等价。

1. $M$满足升链条件。
2. $M$的任意非空子模集合都有极大元。
3. $M$的每一个子模都是有限生成的。
:::

::: proof
1 蕴含 2。设$\mathcal{S}$为一个非空的子模集合，且没有极大元。选取$N_1 \in \mathcal{S}$。由于$N_1$不是极大的，存在某个$N_2 \in \mathcal{S}$严格包含$N_1$。由于$N_2$不是极大的，存在某个$N_3 \in \mathcal{S}$严格包含$N_2$，依此类推。由此得到一条永不终止的链$N_1 \subsetneq N_2 \subsetneq N_3 \subsetneq \cdots$。

2 蕴含 3。设 $N$ 为一个子模，设 $\mathcal{S}$ 为 $N$ 的所有有限生成子模的集合。它包含 $0$，因此非空。设 $N_0$ 为一个极大元。若 $N_0 \neq N$，则选取 $m \in N$ 不在 $N_0$ 中。于是 $N_0 + Rm$ 是有限生成的，位于 $N$ 内，且严格包含 $N_0$。这与 $N_0$ 的选择矛盾。因此 $N = N_0$ 是有限生成的。

3 推出 1。设 $N_1 \subseteq N_2 \subseteq \cdots$ 是一条链，并设 $N$ 为其并。它是一个子模： $N$ 中的两个元素分别属于某个 $N_k$ 和某个 $N_l$，因此二者都属于 $N_{\max(k, l)}$，它们的和与倍数亦然。由 3，$N$ 由有限多个元素 $m_1, \dots, m_r$ 生成。每个 $m_i$ 都落在某个 $N_{k_i}$ 中。设 $n$ 为最大的 $k_i$。于是所有 $m_i$ 都属于 $N_n$，故对 $m \geq n$ 有 $N \subseteq N_n \subseteq N_m \subseteq N$，且该链终止于 $n$。
:::

::: lean thm:noeth-equivalent
:::

第一步依次选择$N_2, N_3, \dots$，形成一个无限序列的选择。这使用了F3中的依赖选择公理，书中将其作为已知前提。第三步是证明@lem:ufd-ascending-principal，用$r$个生成元代替一个生成元。

::: definition def:noeth-noetherian-module (诺特模)
一个$R$-模是**诺特模**，当它满足@thm:noeth-equivalent中的三个条件。
:::

::: lean def:noeth-noetherian-module
:::

::: definition def:noeth-noetherian-ring (诺特环)
一个环$R$是**诺特环**，当它自身作为诺特模。等价地，$R$的理想链最终会终止，或每一个非空理想集合都有一个极大元，或$R$的每一个理想都是有限生成的。
:::

::: lean def:noeth-noetherian-ring
:::

第三种形式是我们最常检验的形式。第二种形式是我们在证明中最常使用的形式。它代替归纳法：要证明每个理想都具有某性质，就取不具有该性质的理想中极大的一个，并推出矛盾。这种论证称为*诺特归纳法*。

## 初步例子

::: proposition prop:noeth-pid (主理想整环是诺特环)
每个域和每个主理想整环都是诺特环。$\mathbb{Z}$、$F[x]$（其中$F$是域）、高斯整数环$\mathbb{Z}[i]$以及环$\mathbb{Z}/n$也都是诺特环。
:::

::: proof
在主理想整环中，每个理想只有一个生成元，所以第3种形式成立。一个域只有理想$0$和$(1)$，因此它是主理想整环。$\mathbb{Z}$、$F[x]$和$\mathbb{Z}[i]$都是欧几里得环（第四章），所以它们都是主理想整环（@thm:ufd-euclidean-pid）。环$\mathbb{Z}/n$只有有限多个理想，所以每条链都停止。
:::

::: lean prop:noeth-pid
:::

环$\mathbb{Z}/n$在$n$不是素数时不是整环，但它仍然是诺特环。每一个有限环都是诺特环，理由相同。

::: example ex:noeth-infinitely-many (无穷多个变量)
设$R = \mathbb{Z}[x_1, x_2, x_3, \dots]$为可数多个变量的多项式环。每个元素都是有限个变量的多项式。链
$$ (x_1) \subseteq (x_1, x_2) \subseteq (x_1, x_2, x_3) \subseteq \cdots $$
永不停止。事实上，将$x_1, \dots, x_n$映射到$0$且固定其他变量的同态$R \to R$把$(x_1, \dots, x_n)$映为0，却不把$x_{n+1}$映为0。因此$x_{n+1} \notin (x_1, \dots, x_n)$，且每一步都是真包含。环$R$不是诺特环，而这条链的并集，即理想$(x_1, x_2, \dots)$，不是有限生成的。@fig:noeth-chain把这条链与一条会停止的$\mathbb{Z}$中的链并排画出。
:::

::: figure fig:noeth-chain {fig=a4-noeth-chain width=0.85}
两条递增的理想链。左图：在$\mathbb{Z}$中，每一步增加一个生成元，$(12) \subseteq (12, 18) = (6) \subseteq (6, 15) = (3) \subseteq (3, 10) = (1)$，链在$(1)$处停止。右图：在$\mathbb{Z}[x_1, x_2, \dots]$中，每一步增加一个新变量，链永不停止。
:::

::: pitfall pit:noeth-subring (诺特环的子环)
诺特环的子环不一定是诺特环。由@ex:noeth-infinitely-many构成的环$\mathbb{Z}[x_1, x_2, \dots]$是一个整环，因此它包含在其分式域中（第三章）。域是诺特环，但这个子环不是。下一节将表明，商环的行为比子环好。
:::

非诺特环也出现在分析中。在连续函数环$\mathbb{R} \to \mathbb{R}$中，设$I_n$为在$[n, \infty)$上消失的函数集合。$I_n$是理想，且$I_1 \subsetneq I_2 \subsetneq \cdots$，因为一个在$[n + 1, \infty)$上消失但不在$n$处消失的函数属于$I_{n+1}$而不属于$I_n$。因此这个环不是诺特环。

::: check chk:noeth-acc
1. 找一个由$\mathbb{Z}$构成的理想递增链，包含四个严格步骤，且从$(90)$开始。为什么从$(90)$出发的理想链不可能有超过四个严格步骤？
2. 下列环中哪些是诺特环：$\mathbb{Q}$，$\mathbb{Z}/12$，$\mathbb{Z}[x_1, x_2, \dots]$，$\mathbb{R}[x]$？
3. 在@thm:noeth-equivalent中，取$M = \mathbb{Z}$和$\mathcal{S}$理想集合$(n)$中满足$n \geq 2$的元素。找出$\mathcal{S}$的最大元。
:::
