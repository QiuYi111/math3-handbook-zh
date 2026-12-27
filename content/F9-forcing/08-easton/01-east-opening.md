---
title: 幂可以是什么？
---

对每个无穷基数$\kappa$，存在一个基数$2^\kappa$，即$\mathcal{P}(\kappa)$的大小。把每个无穷基数$\kappa$映到$2^\kappa$的类函数称为**连续统函数**。GCH（@def:cof-gch）说它把每个基数映到其后继。不用GCH，我们知道什么？

## 一个包含四个数值的游戏

玩这个游戏。选择四个无穷基数。然后尝试找到一个ZFC理论的模型，在该模型中它们是这些值。
$$ 2^{\aleph_0}, \quad 2^{\aleph_1}, \quad 2^{\aleph_2}, \quad 2^{\aleph_3} . $$
我们把一个选择写成四个下标组成的列表。列表$(1, 2, 3, 4)$表示$2^{\aleph_0} = \aleph_1$、$2^{\aleph_1} = \aleph_2$，依此类推。所以它是GCH对应的列表。列表$(3, 5, 5, 7)$表示$2^{\aleph_0} = \aleph_3$、$2^{\aleph_1} = 2^{\aleph_2} = \aleph_5$和$2^{\aleph_3} = \aleph_7$。

有些列表立刻不成立。对于$(4, 3, 4, 5)$，需要$2^{\aleph_1} < 2^{\aleph_0}$，但$\omega$的每个子集都是$\omega_1$的子集。对于$(2, 2, 2, 4)$，需要$2^{\aleph_2} = \aleph_2$，这与Cantor定理矛盾。这类理由全部包含在两条定律中。

::: proposition prop:east-laws (两条定律)
设$\kappa$和$\lambda$为无穷基数。

1. 如果 $\kappa \le \lambda$，那么 $2^\kappa \le 2^\lambda$。
2. $\operatorname{cf}(2^\kappa) > \kappa$.
:::

::: proof
*第一部分* 如果 $\kappa \le \lambda$，那么 $\mathcal{P}(\kappa) \subseteq \mathcal{P}(\lambda)$。*第二部分* 是 @cor:cof-cof-power。
:::

我们称它们为序律和共尾律，即共尾性定律。它们对所有无穷基数都成立，无论正则还是奇异。共尾律包含Cantor定理：若$\mu$是无穷基数，则$\operatorname{cf}(\mu) \le \mu$，因此由$\operatorname{cf}(\mu) > \kappa$得$\mu > \kappa$。

第二条定律对下标说明什么？由@prop:cof-aleph-omega，对极限序数$\alpha$有$\operatorname{cf}(\aleph_\alpha) = \operatorname{cf}(\alpha)$。对$\alpha = 0$以及对后继序数$\alpha$，基数$\aleph_\alpha$是正则的（@thm:cof-successor-regular）。所以我们可以读出该定律在$\aleph_n$处允许哪些取值（@fig:east-laws）。

| 值 | 其余共尾性 | 在以下条件下允许 $2^{\aleph_n}$ |
|---|---|---|
| $\aleph_m$ | $\aleph_m$ | $m > n$ |
| $\aleph_\omega$ | $\aleph_0$ | 从不 |
| $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | 总是 |
| $\aleph_{\omega_1}$ | $\aleph_1$ | $n = 0$ |
| $\aleph_{\omega_2}$ | $\aleph_2$ | $n \le 1$ |
| $\aleph_{\omega_1 + \omega}$ | $\aleph_0$ | 从不 |

::: figure fig:east-laws {fig=f9-east-laws width=0.9}
$2^{\aleph_n}$可以取哪些值？每一列对应一个固定的$n$。带叉号的格子被共尾性定律禁止。点号显示列表$(3, 5, 5, 7)$。一旦知道前一列的点号，阴影格子就被序律禁止。
:::

::: example ex:east-lists (四个列表)
我们用两条定律检验四个列表。@fig:east-laws展示的是第一个。

- $(3, 5, 5, 7)$。这些指标不递减。在位置$n$，共尾性定律要求该指标大于 $n$；$3 > 0$、$5 > 1$、$5 > 2$、$7 > 3$均成立。两条定律都满足。
- $(\omega + 1, \omega + 1, \omega + 1, \omega + 1)$。四个值相等，所以序律成立。基数 $\aleph_{\omega + 1}$ 是正则的，并且大于 $\aleph_3$，所以共尾性定律成立。
- $(\omega, 5, 5, 7)$。这个列表同时违反两条定律。因为 $\operatorname{cf}(\aleph_\omega) = \aleph_0$，所以 $\aleph_\omega$ 不能是 $2^{\aleph_0}$。另外 $\aleph_\omega > \aleph_5$，所以数值减小。
- $(\omega_1, \omega_1, \omega_1 + 1, \omega_1 + 1)$。第一个值被允许，因为 $\operatorname{cf}(\aleph_{\omega_1}) = \aleph_1 > \aleph_0$。第二个值不允许，因为定律要求共尾性大于 $\aleph_1$。列表 $(\omega_1, \omega_1 + 1, \omega_1 + 1, \omega_1 + 1)$ 满足两条定律。
:::

如果四个指标都是有限的，检验时就无需考虑共尾性。列表必须不递减，并且位置 $n$ 处的指标必须大于 $n$。在@exr:east-count-lists中，数出指标取 1 到 6 的好列表的个数。

## 我们要问什么

违反定律的列表在每个 ZFC 模型中都不可能存在。如果一个列表同时满足两条定律，是否存在容纳它的模型？这两条定律没有说明这一点。可能还有第三条尚未被发现的定律，例如“如果 $2^{\aleph_0} = 2^{\aleph_1}$，那么 $2^{\aleph_1} = 2^{\aleph_2}$”。

如果 ZFC 一致，那么这样的模型不存在；无论只考虑四个基数，还是同时考虑所有正则基数，都不存在。这是本章的主要定理。正则基数的方案是一个函数 $E$，而模型来自一个依赖于 $E$ 的偏序集。我们先从一个值开始，然后再处理两个值。

对奇异基数来说，这两条定律并不完整。对于共尾性不可数的奇异基数，ZFC 证明了第三条定律，即第 8.8 节中的 Silver 定理。

## 约定

本章中 $M$ 是 ZFC 的可数传递模型。和以前一样，较小的条件更强，而 $\mathbb{1}$ 是最大的条件。我们常在 $M$ 中假设 GCH。只要存在 ZFC 的可数传递模型，这样的 $M$ 就存在，因为由$M$构成的类$\mathbf{L}$就是一个（@thm:gchl-gch）。像“基数”“正则”和 $2^\kappa$ 这样的词随模型而异，所以我们给模型命名。当 $M$ 与 $M[G]$ 有相同的基数和共尾性时，前两个词在两者中含义相同，我们可以省略模型名。

广义连续统假设（GCH）的一个后果在每一节中都被使用。如果$\kappa$是正则的，则$2^{<\kappa} = \kappa$成立，其中$2^{<\kappa}$是$\mu < \kappa$类基数的$2^\mu$的上确界，如@eq:pcar-weak-power所示。对于$\kappa = \omega$，这在没有GCH的情况下也成立。对于$\kappa > \omega$，每个具有无限$\mu < \kappa$的$2^\mu = \mu^+$至多为$\kappa$，且基数$\mu^+$的上确界是$\kappa$。

::: check chk:east-opening
1. 下面四个列表中，哪些满足两条定律：$(2, 2, 3, 4)$、$(1, 3, 2, 5)$、$(1, 2, \omega, \omega + 1)$和$(1, \omega_2, \omega_2 + 1, \omega_2 + 1)$？
2. 两条定律能否排除 $2^{\aleph_0} = \aleph_{\omega_1 \cdot 2}$？能否排除 $2^{\aleph_1} = \aleph_{\omega_1 \cdot 2}$？
3. 设 $2^{\aleph_4} = \aleph_5$。$2^{\aleph_0}$ 可能是什么？
4. 求无限基数 $\kappa < \lambda$，使得在 $\lambda$ 处应用共尾性定律得到的信息，比在 $\kappa$ 处应用该定律得到的关于值 $2^\kappa = 2^\lambda$ 的信息更多。
:::
