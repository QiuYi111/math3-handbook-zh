---
title: 嵌套量词及其顺序
---

开启的卡片与门中有两个量词连续出现。设$P(c, d)$为谓词“卡片$c$打开门$d$”。经理说$\forall d \, \exists c \, P(c, d)$：对每扇门，都存在一张能打开它的卡片。清洁工说$\exists c \, \forall d \, P(c, d)$：存在一张卡片，能打开每扇门。本节你将学习如何阅读这类陈述，判断其真假，并理解顺序的重要性。

## 从左往右读

从左到右逐个阅读带有嵌套量词的陈述，每次处理一个量词。每个量词对它右侧的谓词做出陈述，而该谓词仍保留更右侧量词的字母。

::: example ex:quant-order-integers (两个整数上的序关系)
设$P(x, y)$是作用在整数对上的“$x < y$”。

1. $\forall x \in \mathbb{Z}, \; \exists y \in \mathbb{Z}, \; x < y$。对每个整数$x$，陈述$\exists y, \; x < y$为真，见证元是$y = x + 1$。因此整个陈述为真：每个整数都有一个比它大的整数。
2. $\exists y \in \mathbb{Z}, \; \forall x \in \mathbb{Z}, \; x < y$。这说的是：存在某个整数$y$，它比每个整数都大。这是假的。对每个$y$，陈述$\forall x, \; x < y$都不成立，反例是$x = y$。
:::

两个陈述具有相同的量词和相同的谓词，仅顺序不同，其中一个为真，另一个为假。在第1项中，证人$y = x + 1$依赖于$x$：每一个$x$都有自己的$y$。在第2项中，一个$y$必须同时服务于所有的$x$。这就是管理者与清洁工之间的区别。

## 网格上的图片

在一个小范围内，你可以看到差异。让两个字母依次取 1 到 5 的数值，并在网格的点 $(x, y)$ 处画一个点，当 $P(x, y)$ 成立时。然后 $\forall x \, \exists y \, P(x, y)$ 表示每一列至少有一个点。陈述 $\exists y \, \forall x \, P(x, y)$ 表示某一行全是点。@fig:quant-quantifier-grid 展示了两种模式。

::: figure fig:quant-quantifier-grid {fig=f1-quantifier-grid width=0.9}
两个关于从1到5的数对的谓词，当谓词为真时用一个点表示。（a）对于$x + y = 6$，每列有一个点，因此$\forall x \, \exists y$成立，但没有一行是满的，因此$\exists y \, \forall x$不成立。（b）对于$x \le y$，顶行是满的，因此$\exists y \, \forall x$成立，其证例为$y = 5$，并且此时每一列也有一个点。
:::

一行填满时，每列都有一个点。因此，“存在一行是填满的”意味着“每一列都有一个点”。这一结论适用于每个谓词，不仅限于网格。

::: proposition prop:exists-forall-implies-forall-exists ($\exists\forall$蕴含$\forall\exists$)
设$P(x, y)$为一个关于两个变量的谓词。若$\exists y \, \forall x \, P(x, y)$成立，则$\forall x \, \exists y \, P(x, y)$成立。
:::

::: proof
假设$\exists y \, \forall x \, P(x, y)$为真。那么存在一个对象$b$，使$P(x, b)$对每个$x$都为真。现在任取$x$的论域中的一个$a$。于是$P(a, b)$为真，所以$b$是$\exists y \, P(a, y)$的一个见证元。由于$a$是任取的，$\forall x \, \exists y \, P(x, y)$为真。
:::

::: lean prop:exists-forall-implies-forall-exists
:::

逆命题不成立。$x + y = 6$是@fig:quant-quantifier-grid的反例，$x < y$在$\mathbb{Z}$上的@ex:quant-order-integers也是反例。一家酒店可以为每扇门配备一张卡片，而没有主卡。

::: remark rem:quant-same-kind (同一类型的两个量词)
相同类型的两个量词可以交换位置。陈述$\forall x \, \forall y \, P(x, y)$和$\forall y \, \forall x \, P(x, y)$都表示$P(a, b)$对所有数对成立，因此它们的真值相同。同样地，$\exists x \, \exists y \, P(x, y)$和$\exists y \, \exists x \, P(x, y)$都表示$P(a, b)$对至少一对成立。只有$\forall$和$\exists$并列出现时必须保持顺序。我们把$\forall x, y$写成$\forall x \, \forall y$，把$\exists x, y$写成$\exists x \, \exists y$。
:::

## 命题作为游戏

有一种方法可以判断嵌套语句的真假，尤其适用于三个或更多量词的情况。可以把该语句看作是两位玩家之间的游戏。证明者希望证明该语句为真，怀疑者则希望证明它为假。他们从左到右阅读量词。在每个$\exists$处，证明者选择该字母的取值；在每个$\forall$处，怀疑者选择取值。每位玩家都能看到前面的选择。最终，谓词成为一个陈述句，当这个陈述句为真时，证明者获胜。该语句为真，当且仅当证明者能针对怀疑者的所有应对策略而获胜。

::: example ex:quant-game-integers (一个关于整数的游戏)
取 $\forall x \in \mathbb{Z}, \; \exists y \in \mathbb{Z}, \; x + y = 0$。怀疑者先手，选择 $x$，比如 $x = 17$。证明者随后选择 $y = -17$，于是 $17 + (-17) = 0$为真。证明者有一条始终获胜的规则：回答 $y = -x$。因此该命题为真。

现在交换顺序：$\exists y \in \mathbb{Z}, \; \forall x \in \mathbb{Z}, \; x + y = 0$。证明者先手，并选择$y$，比如$y = 5$。怀疑者看到后选择$x = 0$，于是$0 + 5 = 0$为假。对于每一个$y$，怀疑者都有答案$x = 1 - y$，从而得到$x + y = 1$。因此该命题为假。
:::

移动的顺序就是量词的顺序。后行动的玩家看得更多，因此具有优势。在$\forall x \, \exists y$中，证明者在选择$y$之前看到$x$。在$\exists y \, \forall x$中，证明者必须在不知情的情况下选择$y$。这就是@prop:exists-forall-implies-forall-exists的原因。@fig:quant-quantifier-game使得两个游戏平局。

::: figure fig:quant-quantifier-game {fig=f1-quantifier-game width=1}
把$\mathbb{Z}$上的陈述$\forall x \, \exists y, \; x + y = 0$和$\exists y \, \forall x, \; x + y = 0$看作游戏。怀疑者在$\forall$处选择，证明者在$\exists$处选择。(a) 证明者看到$x$，回答$-x$，并获胜。(b) 证明者必须先选$y$，怀疑者再回答一个$x$，使和为 1。
:::

游戏也提供否定。一个命题的否定是玩家角色互换后的相同游戏。这是@sec:negating-quantifiers的交换规则：每个$\forall$变为$\exists$，每个$\exists$变为$\forall$。

## 极限的预览

本书中最重要的一条陈述包含三个量词。观察数列$a_n = \tfrac1n$中对应$n = 1, 2, 3, \dots$的项，即$1, \tfrac12, \tfrac13, \tfrac14, \dots$。这些数越来越接近0。要精确地说，我们说：对于每一个允许的误差$\varepsilon > 0$，从某个序号$N$开始，每一项$a_n$都与0的距离小于$\varepsilon$：
$$ \forall \varepsilon > 0, \; \exists N \in \mathbb{N}, \; \forall n \ge N, \; |a_n - 0| < \varepsilon . $$
这就是“$a_n$趋于 0”的定义，N1 将完整地给出。把它看作一个有三步的游戏。怀疑者选一个误差$\varepsilon > 0$，想多小就多小。证明者选一个指标$N$。然后怀疑者任选$n \ge N$，当$|a_n| < \varepsilon$时，证明者获胜。

::: example ex:quant-limit-game (证明者获胜条件为 $1/n$)
让怀疑者选择$\varepsilon = \tfrac{1}{100}$。证明者选择$N = 101$。对于每一个$n \ge 101$，我们得到$\tfrac1n \le \tfrac{1}{101} < \tfrac{1}{100}$，因此证明者获胜。对于任意一个$\varepsilon > 0$，证明者选择一个自然数$N > \tfrac1\varepsilon$。然后对于每一个$n \ge N$，我们得到$n > \tfrac1\varepsilon$，所以$\tfrac1n < \varepsilon$。证明者有一个规则，能够战胜每一种应对，因此该命题为真。
:::

在游戏里，索引$N$取决于$\varepsilon$：误差越小，所需的索引越晚。@fig:quant-limit-preview显示了以0为中心、宽度为$\varepsilon$的带状区域，以及索引$N$之后所有点都保持在该带内的现象。

::: figure fig:quant-limit-preview {fig=f1-limit-preview width=0.9}
$a_n = 1/n$作为$n = 1, 2, \dots, 20$上的点。阴影区域包含距离0在$\varepsilon = 0.15$以内的数。从索引$N = 7$开始，每个点都位于该区域内。较小的$\varepsilon$需要较大的$N$。
:::

现在交换法则告诉你，数字$b_n$不趋于0意味着什么：
$$ \exists \varepsilon > 0, \; \forall N \in \mathbb{N}, \; \exists n \ge N, \; |b_n| \ge \varepsilon . $$
存在一个误差$\varepsilon$，使得无论你何时开始，总会有某个后续项距离0至少为$\varepsilon$。对于$b_n = (-1)^n$而言，误差$\varepsilon = \tfrac12$是成立的：每一项都满足$|b_n| = 1 \ge \tfrac12$。

::: pitfall pit:quant-order-limit (定义中交换顺序)
交换极限定义中的前两个量词，就得到$\exists N, \; \forall \varepsilon > 0, \; \forall n \ge N, \; |a_n| < \varepsilon$。这说明一个索引$N$可以同时适用于所有误差，因此对每个$\varepsilon > 0$都有$|a_n| < \varepsilon$，从而对所有$n \ge N$都有$a_n = 0$。数值$\tfrac1n$不具备这一性质。永远不要在定义中改变一个$\forall$和一个$\exists$的顺序。
:::

::: check chk:quant-nested
1. 判断下列各命题在$\mathbb{N}$上的真假值：(a) $\exists x \, \forall y, \; x \le y$。(b) $\forall y \, \exists x, \; x < y$。(c) $\forall x \, \exists y, \; y = x^2$。(d) $\exists y \, \forall x, \; y = x^2$。
2. 在$a_n = \tfrac1n$的极限游戏中，怀疑者选择$\varepsilon = 0.003$。给一个索引$N$，使证明者获胜。
3. 否定 $\forall x \in \mathbb{R}, \; \exists y \in \mathbb{R}, \; y^2 = x$。哪一个为真，该命题还是其否定？
:::
