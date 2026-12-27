---
title: 东斯定理
---

我们在满足 GCH 的模型上用 Easton 乘积进行力迫。对每个正则基数$\lambda$，把它切成两部分，并应用伊斯顿引理。首先，我们写出前两节合起来得到的结论。

::: corollary cor:east-low (λ 上的函数来自下半部分)
设$M$中 GCH 成立，设$E \in M$是$M$中的 Easton 函数，设$G$是$\mathbb{P} = \mathbb{P}_E^M$上关于$M$的泛型滤子。设$\lambda$是$M$中的无穷正则基数，并设$G^{\le \lambda} = G \cap \mathbb{P}^{\le \lambda}$。那么在$M[G]$中从$\lambda$到序数的每个函数都属于$M[G^{\le \lambda}]$。
:::

::: proof
由@lem:east-split的第一部分可知，可将$G$写为$G^{\le \lambda} \times G^{> \lambda}$。该滤波器在$\mathbb{P}^{\le \lambda} \times \mathbb{P}^{> \lambda}$上关于$M$是通用的。由第2和第3部分可知，这两个因子满足@lem:east-easton的假设条件。该引理的第二部分即为此结论。
:::

该定理回答了第 8.1 节的问题。它还给出了$E$没有说明的正则基数处的取值。

::: theorem thm:east-easton (东顿)
设$M$中 GCH 成立，设$E \in M$是$M$中的 Easton 函数，设$G$是$\mathbb{P} = \mathbb{P}_E^M$上关于$M$的泛型滤子。

1. $M$和$M[G]$有相同的基数，也有相同的共尾数。
2. 对每一个$\kappa \in \operatorname{dom}(E)$，在$M[G]$中都有$2^\kappa = E(\kappa)$。
3. 设$\kappa$是无穷正则基数，且不在$\operatorname{dom}(E)$中。则在$M[G]$中，$2^\kappa$是满足$\operatorname{cf}(\nu) > \kappa$以及$\nu \ge E(\mu)$（对所有满足$\mu < \kappa$的$\mu \in \operatorname{dom}(E)$）的最小基数$\nu > \kappa$。
:::

**东斯顿定理**用于这个定理，也用于下一节中关于基数类的形式。

::: proof
*第一部分.* 只需证明：$M$中每个不可数的正则基数$\delta$，在$M[G]$中也是正则的。那么$M$的所有后继基数都被保留，并且基数的极限仍是基数。若$\operatorname{cf}^M(\gamma) = \delta$，则$\gamma$在$M[G]$中与$\delta$的共尾数相同，而这个共尾数是$\delta$。

假设$\delta$在$M[G]$中不是正则的，设$\lambda = \operatorname{cf}^{M[G]}(\delta) < \delta$。那么$\lambda$是$M[G]$中的无穷正则基数，因而在较小的模型$M$中也是。设$f : \lambda \to \delta$是$M[G]$中值域无界的函数。由@cor:east-low得$f \in M[G^{\le \lambda}]$。由@lem:east-split知，偏序集$\mathbb{P}^{\le \lambda}$在$M$中具有$\lambda^+$-链条件。基数$\delta$在$M$中是正则的，且$\delta \ge \lambda^+$。所以由@thm:pcar-cc知，$\delta$在$M[G^{\le \lambda}]$中是正则的。这与$f$矛盾。

*第二、三部分。* 让$\kappa$是一个无限正则基数。在$M$中，让$\nu$是具有
$$ \nu > \kappa, \qquad \operatorname{cf}(\nu) > \kappa, \qquad \nu \ge E(\mu) \text{ for all } \mu \in \operatorname{dom}(E) \text{ with } \mu \le \kappa . $$ {#eq:east-next}
存在这样的基数，因为某个足够大的基数的后继就是其中之一。若$\kappa \in \operatorname{dom}(E)$，则$\nu = E(\kappa)$：基数$E(\kappa)$具有三个性质，其中第三个性质给出$\nu \ge E(\kappa)$。若$\kappa \notin \operatorname{dom}(E)$，则$\nu$是第3部分中的基数。因此我们必须证明$2^\kappa = \nu$在$M[G]$中成立。由第1部分可知，$\nu$的性质在$M$和$M[G]$中意义相同。

*上界。* 由@cor:east-low知，$M[G]$中$\kappa$的所有子集都在$M[G^{\le \kappa}]$中。我们在那里数它们。若$\operatorname{dom}(E)$不含元素$\mu \le \kappa$，则下部分是平凡的，且$M[G^{\le \kappa}] = M$。此时$\nu = \kappa^+$，这正是$M$中的$2^\kappa$。

在另一种情况下，我们在$M$中工作，并计算$\mathbb{P}^{\le \kappa}$的条件。如同@lem:east-split的证明一样，一个条件$p$对应一个大小小于$\kappa$的函数$\hat p$。该函数的定义域是集合$I$的一部分，其中包含三元组$(\mu, \alpha, \xi)$满足$\mu \in \operatorname{dom}(E)$、$\mu \le \kappa$、$\alpha < E(\mu)$和$\xi < \mu$。由于所有$E(\mu)$都不超过$\nu$，因此有$|I| \le \nu$。由@prop:cof-gch-powers和$\operatorname{cf}(\nu) > \kappa$可得$\nu^\kappa = \nu$。所以至多存在$\nu$个函数$\hat p$。条件$p$由$\hat p$和$\operatorname{dom}(p)$决定，且至多有$2^\kappa = \kappa^+ \le \nu$个定义域。因此有$|\mathbb{P}^{\le \kappa}| \le \nu$。这个偏序集具有$\kappa^+$-链条件。由@prop:pcar-power-bound可知，$M[G^{\le \kappa}]$满足$2^\kappa \le |\nu^\kappa| = \nu$。因此在$M[G]$中也是如此。

*下界。* 设$\mu \in \operatorname{dom}(E)$满足$\mu \le \kappa$。设$g_\mu$为所有满足$p(\mu)$且$p \in G$的$\mu \in \operatorname{dom}(p)$的并集。设$\alpha < \beta < E(\mu)$。一段$p(\mu)$的元素少于$\mu$个，所以我们可以把它延拓到新位置$\xi < \mu$：在$(\alpha, \xi)$处取值 0，在$(\beta, \xi)$处取值 1。因此，使行$\alpha$和行$\beta$不同的条件是稠密的，且$g_\mu$有$E(\mu)$个不同的行。同样地，$g_\mu$在整个$E(\mu) \times \mu$上都有定义。由第 1 部分知，序数$E(\mu)$是$M[G]$中的基数。所以$2^\kappa \ge 2^\mu \ge E(\mu)$在$M[G]$中成立。由康托尔定理和共尾律知，$2^\kappa$在@eq:east-next中具有这三个性质。因此$2^\kappa \ge \nu$。
:::

注意，第1部分涵盖了奇异基数的后继。例如，$\aleph_{\omega + 1}$被保留，尽管在$\aleph_\omega$处没有下部分。如果它的共尾数变成$\aleph_n$，那么在$\aleph_n$处的分割就会导致矛盾。

::: example ex:east-lists-true (8.1节的列表)
设$M$是GCH的一个模型。

- 列表 $(3, 5, 5, 7)$。该定理给出 $2^{\aleph_0} = \aleph_3$、$2^{\aleph_1} = 2^{\aleph_2} = \aleph_5$ 和 $2^{\aleph_3} = \aleph_7$。由第3部分我们还得到 $2^{\aleph_n} = \aleph_7$ 对于 $n = 4, 5, 6$，以及 $2^{\aleph_n} = \aleph_{n + 1}$ 对于 $n \ge 7$。
- 第8.3节的两个值。对于$E(\aleph_0) = \aleph_3$和$E(\aleph_1) = \aleph_5$，$\aleph_0, \dots, \aleph_5$的幂是$\aleph_3, \aleph_5, \aleph_5, \aleph_5, \aleph_5, \aleph_6$。这与@prop:east-order一致。
- 列表 $(\omega_1, \omega_1 + 1, \omega_1 + 1, \omega_1 + 1)$。我们也可以从更小的值开始。设 $E$的定义域为 $\{\aleph_0\}$，取值为 $E(\aleph_0) = \aleph_{\omega_1}$。由第3部分可知，值 $2^{\aleph_1}$是满足 $\operatorname{cf}(\nu) > \aleph_1$的最小 $\nu \ge \aleph_{\omega_1}$。这就是 $\aleph_{\omega_1 + 1}$。
:::

## GCH 首先在何处失效？

::: example ex:east-first-failure (四个模型中GCH的首次失效)
在每个这样的模型中，我们寻找满足$2^\kappa \ne \kappa^+$的最小无穷基数$\kappa$。我们在GCH模型上做力迫。

| 东斯顿函数 | GCH 首次失效 |
|---|---|
| $E(\aleph_0) = \aleph_3$, $E(\aleph_1) = \aleph_5$ | $\aleph_0$ |
| $E(\aleph_3) = \aleph_5$ | $\aleph_3$ |
| $E(\aleph_{\omega + 1}) = \aleph_{\omega + 3}$ | $\aleph_{\omega + 1}$ |
| $E(\aleph_1) = \aleph_2$, $E(\aleph_2) = \aleph_{\omega_1 + 1}$ | $\aleph_2$ |

第三行中，幂$2^{\aleph_n} = \aleph_{n + 1}$以及$2^{\aleph_\omega} = \aleph_{\omega + 1}$都如GCH中那样。这个偏序集只有一个坐标，且是$\aleph_{\omega + 1}$-闭的。因此由@thm:pcar-closed知，不超过$\aleph_\omega$的基数都不会得到新的子集。
:::

首次失效可以是奇异基数吗？在东斯顿模型中不能，因为如果$\kappa$以下GCH成立，@prop:east-singular会在奇异基数$\kappa$处给出$2^\kappa = \kappa^+$。对其他模型，这个问题难得多。8.8节会再讨论它。

## 该定理作为关于一致性的结果

@thm:east-easton从一个可数的传递模型出发。如同第6章所述，我们希望有一个命题，其前提仅是ZFC一致。那么$E$必须由一个公式给出。一个公式在不同的模型中可以定义不同的集合。我们在$\mathbf{L}$中阅读它，因为$\mathbf{L}$在进行强迫时不会改变。

::: corollary cor:east-consistency (一致性形式)
设$\varepsilon(x, y)$是一个公式，使得ZFC和$\mathbf{V} = \mathbf{L}$推出：“$(x, y)$满足$\varepsilon(x, y)$的配对构成一个集合，并且这个集合是东斯顿函数”。如果ZFC一致，那么ZFC也与下面两个句子一起一致。

- $\mathbf{L}$和$\mathbf{V}$有相同的基数。
- 若$\varepsilon(\kappa, \nu)$在$\mathbf{L}$中成立，则$2^\kappa = \nu$。
:::

::: proof
我们对基础理论ZFC加$\mathbf{V} = \mathbf{L}$采用@thm:fnam-consistency中的形式，如证明之后的正文所述。由@thm:gchl-consistency知，如果ZFC一致，那么这个理论也一致，并且它证明GCH。设$M$是这个理论的一个足够长的有限部分的可数传递模型。公式$\varepsilon$在$M$中定义了一个东斯顿函数$E \in M$。设$G$是$\mathbb{P}_E^M$在$M$上的泛型。

模型$M$和$M[G]$具有相同的序数。因此它们具有相同的可构造集合（@prop:cstr-l-absolute），且$\mathbf{L}$在$M[G]$的意义下是$M$。由@thm:east-easton可知，模型$M[G]$与$M$具有相同的基数，且$2^\kappa = E(\kappa)$在其中对$\kappa \in \operatorname{dom}(E)$成立。所以这两个句子在$M[G]$中都为真。
:::

如果$\varepsilon$谈到像$(3, 5, 5, 7)$这样的索引列表，我们可以在结果中忽略$\mathbf{L}$。两个模型具有相同的基数，因此$\aleph_n$在两者中是相同的基数。所以，如果ZFC一致，那么$2^{\aleph_0} = \aleph_3$、$2^{\aleph_1} = 2^{\aleph_2} = \aleph_5$和$2^{\aleph_3} = \aleph_7$也是一致的。对于满足两个规律的每组四个自然数，以及对于所有$n \in \omega$成立的规则如$2^{\aleph_n} = \aleph_{n + 2}$，也是如此。

所以，如果ZFC一致，那么这两个定律就是ZFC为$\aleph_0$到$\aleph_3$之间的有限指标所证明的唯一限制。这就是卷F3中承诺的关于正则基数集合的@rem:cof-easton的证明。该注记也谈到了所有正则基数同时的情形，下一节也是如此。

::: check chk:east-theorem
1. 设 $E(\aleph_0) = \aleph_2$ 和 $E(\aleph_2) = \aleph_{\omega_3}$。求 $2^{\aleph_1}$、$2^{\aleph_3}$ 和 $2^{\aleph_4}$ 在 $M[G]$ 中的值。
2. 证明中哪一部分使用了$E$的值不会减少？
3. $\mathbb{P}_E$是否是一个具有$\theta$-链条件的偏序集，对于某个基数$\theta$？从偏序集的大小出发找出一个例子。
4. 让$E(\aleph_{\omega + 1}) = \aleph_{\omega + 3}$为唯一值。为何所有$2^{\aleph_n}$都如$M$所示？
:::
