---
title: 公理的推论
---

一台机器有50个部件。每个部件在一年内发生故障的概率为$0.001$，我们对这些故障如何相互影响一无所知。关于至少有一个部件发生故障的概率，我们能说什么？答案是：无论它们如何相互影响，这个概率最多为$50 \cdot 0.001 = 0.05$。本节只从公理出发、不借助其他内容，证明这个上界以及你用骰子时用过的其他规则。

## 基本规则

::: theorem thm:probability-properties (概率规则)
设$(\Omega, \mathcal{F}, \mathbb{P})$为一个概率空间，设$A, B \in \mathcal{F}$。

1. （补集）$\mathbb{P}(A^c) = 1 - \mathbb{P}(A)$.
2. （差）若$A \subseteq B$，则$\mathbb{P}(B \setminus A) = \mathbb{P}(B) - \mathbb{P}(A)$。
3. （单调性）若$A \subseteq B$，则$\mathbb{P}(A) \le \mathbb{P}(B)$。
4. （容斥原理）$\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B)$。
:::

::: proof
1. 集合$A$和$A^c$互不相交，且$A \cup A^c = \Omega$。由有限可加性（@prop:ps-finite-additivity），得$\mathbb{P}(A) + \mathbb{P}(A^c) = \mathbb{P}(\Omega) = 1$。
2. 由于$A \subseteq B$，集合$B$是$A$与$B \setminus A$的不相交并。因此$\mathbb{P}(B) = \mathbb{P}(A) + \mathbb{P}(B \setminus A)$，再减去$\mathbb{P}(A)$，它是一个有限数。
3. 由第2部分可知，$\mathbb{P}(B) - \mathbb{P}(A) = \mathbb{P}(B \setminus A) \ge 0$。
4. 集合$A \cup B$是$A$与$B \setminus A$的不相交并，且$B \setminus A = B \setminus (A \cap B)$，其中$A \cap B \subseteq B$。由有限可加性和第2部分可知，
$$ \mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B \setminus (A \cap B)) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B) . $$
:::

::: lean thm:probability-properties
:::

由定义，$\mathbb{P}$的取值在$[0, 1]$中。单调性再次表明$\mathbb{P}(A) \le \mathbb{P}(\Omega) = 1$，所以定义的这一部分可以去掉：只要知道$\mathbb{P}(A) \ge 0$，它就能由其他部分推出。

::: example ex:ps-at-least-one-six (至少一个六)
掷骰子四次，共有1296个等可能的长度为4的序列。设$A$为“至少出现一个6”。它的补集“没有6”有$5^4 = 625$个序列。因此$\mathbb{P}(A) = 1 - \frac{625}{1296} = \frac{671}{1296} \approx 0.518$。补集规则把困难的计数——含一个、两个、三个或四个6的序列——变成了容易的计数。
:::

对于三个事件，两次应用第4部分。记$A \cup B \cup C = (A \cup B) \cup C$和$(A \cup B) \cap C = (A \cap C) \cup (B \cap C)$。则
$$ \mathbb{P}(A \cup B \cup C) = \mathbb{P}(A) + \mathbb{P}(B) + \mathbb{P}(C) - \mathbb{P}(A \cap B) - \mathbb{P}(A \cap C) - \mathbb{P}(B \cap C) + \mathbb{P}(A \cap B \cap C) . $$
@exr:ps-inclusion-exclusion-three要求你填出各步。这个模式对$n$个事件也成立，符号交替出现，与容斥计数原理相同。

## 并集上界

容斥原理需要所有交集的概率。通常我们并不知道这些概率。此时一个界限就很有帮助：忽略所有的修正项，概率之和会过大，但绝不会过小。@fig:ps-union-bound说明了原因：在求和中，事件重叠的部分被计算了两次或三次。

::: figure fig:ps-union-bound {fig=p1-union-bound width=1.0}
并集上界。（a）三个重叠的事件$A_1$、$A_2$和$A_3$，面积约为$0.18$、$0.15$和$0.13$；它们的并集用阴影表示，面积为$0.35$。（b）三个概率相加得到$0.46$，大于并集的概率$0.35$，因为重叠部分被重复计算了。
:::

::: theorem thm:union-bound (并集上界)
设$(\Omega, \mathcal{F}, \mathbb{P})$为一个概率空间，设$A_1, A_2, A_3, \ldots \in \mathcal{F}$。则
$$ \mathbb{P}\left(\bigcup_{n=1}^{\infty} A_n\right) \le \sum_{n=1}^{\infty} \mathbb{P}(A_n) . $$
同样的结论也适用于有限多个事件：$\mathbb{P}(A_1 \cup \cdots \cup A_n) \le \mathbb{P}(A_1) + \cdots + \mathbb{P}(A_n)$。
:::

::: proof
我们在不改变并集的情况下，使这些事件互不相交。令$B_1 = A_1$，并令
$$ B_n = A_n \setminus (A_1 \cup \cdots \cup A_{n-1}) \quad \text{for } n \ge 2 . $$
所以$B_n$是$A_n$中不属于任何更早事件的部分。由@prop:ps-sigma-closed，每个$B_n$都属于$\mathcal{F}$。

集合$B_n$两两不相交。设$m < n$。则$B_m \subseteq A_m$，且$B_n$不含$A_m$中的点，所以$B_m \cap B_n = \varnothing$。

集合$B_n$与集合$A_n$的并集相同。每个$B_n \subseteq A_n$，所以$\bigcup_n B_n \subseteq \bigcup_n A_n$。反之，设$\omega \in \bigcup_n A_n$，并设$n$是满足$\omega \in A_n$的最小下标。则$\omega$不在任何更早的$A_m$中，所以$\omega \in B_n$。

现在，可数可加性和单调性（@thm:probability-properties第3部分，结合$B_n \subseteq A_n$）给出
$$ \mathbb{P}\left(\bigcup_{n} A_n\right) = \mathbb{P}\left(\bigcup_{n} B_n\right) = \sum_{n} \mathbb{P}(B_n) \le \sum_{n} \mathbb{P}(A_n) . $$
对于有限个事件，令最后一个事件之后的索引都满足$A_k = \varnothing$。
:::

::: lean thm:union-bound
:::

证明的方法，即用相同并集但互不相交的部分替代事件，是本章的主要工具。我们再次用它来证明@sec:ps-continuity中的连续性。

::: example ex:ps-machine (有50个部件的机器)
设事件$A_k$为“部件$k$失效”，其中对$k = 1, \ldots, 50$，$\mathbb{P}(A_k) = 0.001$。事件“某个部件失效”为$A_1 \cup \cdots \cup A_{50}$。由并集上界，其概率至多为$50 \cdot 0.001 = 0.05$，所以机器能正常工作的概率至少为$0.95$。若各部件独立失效，精确值为$1 - 0.999^{50} \approx 0.0488$，接近这个上界。若部件1恰好在其他所有部件都失效时才失效，该值为$0.001$。无论哪种情况，这个上界都成立。
:::

::: example ex:ps-birthday-bound (生日相同)
房间里有$n$个人，假设每人的生日是365天中的一天，各天等可能且相互独立。对任意两个人，他们生日相同的概率是$\frac{1}{365}$。共有$\binom{n}{2}$对人，所以由并集上界，
$$ \mathbb{P}(\text{some pair shares a birthday}) \le \binom{n}{2} \frac{1}{365} . $$
当$n = 10$时，这给出至多$\frac{45}{365} \approx 0.123$；精确值约为$0.117$。当这个上界很小时，它是一个好的估计。当$n = 30$时，它给出$\frac{435}{365} > 1$，正确但没用。
:::

::: pitfall pit:ps-union-bound-equality (并集上界不一定是等式)
只有当所有重叠部分的概率都为0时，并集上界才取等号。一个常见错误是把不互不相交的事件的概率相加，例如“掷6次，至少出现一个6的概率是$6 \cdot \frac16 = 1$”。正确值是$1 - (5/6)^6 \approx 0.665$。概率之和大于1，就说明这些事件有重叠。
:::

::: check chk:ps-rules
1. 若$\mathbb{P}(A) = 0.6$、$\mathbb{P}(B) = 0.5$和$\mathbb{P}(A \cup B) = 0.8$，求$\mathbb{P}(A \cap B)$和$\mathbb{P}(A \setminus B)$。
2. 是否存在满足$\mathbb{P}(A) = 0.7$、$\mathbb{P}(B) = 0.6$和$\mathbb{P}(A \cap B) = 0.2$的事件？给出理由。
3. 证明对所有事件$A$和$B$，有$\mathbb{P}(A \cap B) \ge \mathbb{P}(A) + \mathbb{P}(B) - 1$。
:::
