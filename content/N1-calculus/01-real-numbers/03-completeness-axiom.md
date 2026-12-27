---
title: 完备性公理
---

有理数满足@def:reals-ordered-field中的所有规则，但仍然有@prop:reals-rationals-gap所说的空隙。所以这个空隙不是算术问题，也不是顺序问题，而是集合问题：一个有上界的理数集合，可能没有最小上界。完备性公理说，在$\mathbb{R}$中这种情况永远不会发生。

## 上界与上确界

F1 第6章在任何有序集中定义上界和最小上界。我们针对有序域$F$回顾这些定义，并补充另一侧的说法。

::: definition def:reals-bounded (有界集合)
设 $A$ 是有序域 $F$ 的一个子集。数 $b$ 是 $A$ 的上界，意思是对每个 $a \in A$ 都有 $a \le b$。它是 $A$ 的下界，意思是对每个 $a \in A$ 都有 $a \ge b$。集合 $A$ 有上界就叫**上有界**，有下界就叫**下有界**，既有上界又有下界就叫**有界集**。
:::

::: definition def:reals-supremum (上确界)
设$A$是有序域的一个子集。如果$s$是$A$的上界，并且对$A$的每个上界$b$都有$s \le b$，那么数$s$是$A$的**上确界**。记作$s = \sup A$。
:::

所以上确界就是最小上界。一个集合至多有一个上确界：如果$s$和$s'$都是上确界，那么因为$s'$是上界，有$s \le s'$；同理，有$s' \le s$，所以$s = s'$。当上确界属于$A$时，它就是$A$的最大元素，即最大值$\max A$。

::: definition def:reals-infimum (下确界)
如果$t$是$A$的下界，并且对$A$的每个下界$b$都有$t \ge b$，那么数$t$是$A$的**下确界**。记作$t = \inf A$。如果$\inf A$属于$A$，那么它就是最小值$\min A$。
:::

::: example ex:reals-sup-examples (上确界与下确界)
1. 一个有限非空集合有最大值和最小值，它们就是该集合的上确界和下确界。对于$A = \{3, -1, 7, 2\}$、$\sup A = 7$和$\inf A = -1$。
2. 设$A = \{ 1 - 1/n : n = 1, 2, 3, \dots \} = \{ 0, \tfrac{1}{2}, \tfrac{2}{3}, \tfrac{3}{4}, \dots \}$。每个元素都小于1，所以1是上界。任何数$b < 1$都不是上界：一旦$1/n < 1 - b$，元素$1 - 1/n$就大于$b$。所以$\sup A = 1$，而1不在$A$中，所以$A$没有最大值。它的下确界是$0 = \min A$。@fig:reals-sup-inf画出了这样的一个集合。
3. 集合$\{x \in \mathbb{Q} : x < 5\}$的上确界是5，且无下界，因此它没有下确界。
4. 每一个数都是空集的上界，因此空集没有上确界。
:::

::: figure fig:reals-sup-inf {fig=n1-sup-inf width=1}
数轴上的一个有界集合$A$，以点表示。它的上界填满向右的射线，下界填满向左的射线。上确界是上界射线的左端点，下确界是下界射线的右端点。此处$\sup A$不在$A$中，而$\inf A$在$A$中。
:::

第2项的论证用到了一个事实，我们只在@sec:archimedean中证明它：对每个正数$\varepsilon$，都存在$n$，使得$1/n < \varepsilon$。这里我们用这个例子来说明图示，而@cor:reals-one-over-n使它成为证明。

## 公理

::: definition def:reals-complete-field (完备有序域)
如果一个有序域$F$中，$F$的每个非空有上界子集在$F$中都有上确界，那么这个有序域就是**完备有序域**。
:::

::: lean def:reals-complete-field
:::

由@prop:reals-rationals-gap可知，$\mathbb{Q}$不是完备有序域。我们以完备有序域的存在性作为本书的出发点。

::: definition def:reals-real-numbers (实数)
**实数**系统$\mathbb{R}$是完备有序域。其元素是实数。
:::

这个定义要求两个我们本章不证明的事实：存在一个完备有序域，且任意两个完备有序域在元素重命名后是相同的。@sec:constructions-of-r基于$\mathbb{Q}$构建了一个完备有序域，并将第二个事实表述为@prop:reals-unique-field。从现在起，我们关于$\mathbb{R}$所使用的仅是公理A1到O4以及完备性。本卷中所有关于实数的命题都是由此公理体系推导出的定理。

完备性针对上界作出说明，但对下界是免费提供的。将直线绕 0 点翻转。

::: proposition prop:reals-inf-exists (下确界存在)
每个从下方有界的非空子集$A$（$\mathbb{R}$的子集）都有下确界，并且$\inf A = -\sup(-A)$，其中$-A = \{ -a : a \in A \}$。
:::

::: proof
由@prop:reals-order-rules的第2部分，$b$是$A$的下界，当且仅当$-b$是$-A$的上界。所以$-A$非空且有上界，因此它有上确界$s$。那么$-s$是$A$的下界。如果$b$是$A$的任意一个下界，那么$-b$是$-A$的上界，所以$s \le -b$，从而$-s \ge b$。因此$-s$是最小下界。
:::

## 接近上确界

上确界是一个不能再往下推的上界。如果把它向左移任意量$\varepsilon > 0$，新位置就不再是上界，因此集合中会有元素超过它。本卷的证明就是用这种形式来使用上确界的。@fig:reals-sup-approx画出了一个集合的情况。

::: proposition prop:reals-sup-approx (逼近性质)
设$A$是$\mathbb{R}$的一个非空子集，设$s$是$A$的上界。则$s = \sup A$当且仅当对每个$\varepsilon > 0$，存在一个$a \in A$，使得$a > s - \varepsilon$成立。
:::

::: proof
设$s = \sup A$和$\varepsilon > 0$。数$s - \varepsilon$小于$s$，所以它不是$A$的上界。因此存在一个$a \in A$，使得$a > s - \varepsilon$成立。

反过来，假设该条件成立，设$b$是$A$的一个上界。若$b < s$，取$\varepsilon = s - b$。某个$a \in A$有$a > s - \varepsilon = b$，这与$b$的选择矛盾。所以$b \ge s$，且$s$是最小上界。
:::

::: figure fig:reals-sup-approx {fig=n1-sup-approx width=1}
$A = \{1 - 1/n\}$的逼近性质，其中$\sup A = 1$。对每个$\varepsilon$，$A$中都有元素落在从$1 - \varepsilon$到1的区间内。(a) $\varepsilon = 0.3$：元素$3/4$在这个区间内。(b) $\varepsilon = 0.1$：区间更窄，其中的第一个元素是$10/11$。
:::

::: example ex:reals-sup-approx-numbers (用数字来看这个性质)
对于$A = \{1 - 1/n\}$和$\varepsilon = 0.1$，我们需要$1 - 1/n > 0.9$，即$n > 10$。元素$1 - 1/11 = 10/11 \approx 0.909$是带中的第一个元素。对于$\varepsilon = 0.001$，我们需要$n > 1000$。无论$\varepsilon$多么小，$A$中总有一个元素距离1在$\varepsilon$以内，且没有元素大于1。
:::

下确界也有对应的性质：对下界$t$有$t = \inf A$，当且仅当对每个$\varepsilon > 0$，都存在$a \in A$使得$a < t + \varepsilon$。

::: pitfall pit:reals-sup-not-max
上确界不必在集合中，有上界的集合也不一定有最大元素。“设$a$是$A$的最大元素”这种说法是错误的，除非$A$是有限集，或者你已经证明了$\sup A \in A$。正确的说法是逼近性质：它给出离$\sup A$任意近的元素。
:::

::: check chk:completeness-axiom
1. 求$\{ (-1)^n / n : n = 1, 2, 3, \dots \}$的$\sup$和$\inf$。其中哪一个在集合中？
2. $\mathbb{N}$有下界吗？有上界吗？
3. 设$A = \{ x \in \mathbb{R} : 0 < x < 1 \}$和$\varepsilon = 0.01$。求一个$a \in A$，满足$a > \sup A - \varepsilon$。
:::
