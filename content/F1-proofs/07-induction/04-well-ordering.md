---
title: 良序原理
---

取任意一个至少包含一个元素的自然数集合，例如上面大于1000的偶数集合。该集合有一个最小元素。这似乎无需证明，但在其他数系中却不成立：正有理数集合没有最小元素，因为$q / 2$比$q$小。本节证明：每一个非空的自然数集合都有一个最小元素，并表明这一事实是归纳法的另一种形式。

## 最小元素

::: definition def:least-element
设$S$是$\mathbb{N}$的子集。元素$m \in S$是$S$的**最小元**，如果对每个$s \in S$都有$m \leq s$。
:::

一个集合至多有一个最小元素：如果$m$和$m'$都是最小元素，则$m \leq m'$和$m' \leq m$，所以$m = m'$。当最小元素存在时，我们记为$\min S$。

::: example ex:ind-least-elements
1. 集合$\{14, 9, 3, 10, 6, 5\}$的最小元素是3。
2. 质数集合的最小元素是 2。
3. 集合$\{n \in \mathbb{N} : n^2 > 50\}$的最小元素是8，因为$7^2 = 49$和$8^2 = 64$。
4. 空集没有最小元素，因为它根本没有元素。
:::

@fig:least-element展示了一个具有最小元素的集合，以及一个没有最小元素的有理数集合。

::: figure fig:least-element {fig=f1-least-element width=1.0}
(a) 任何非空的自然数集合都有最小元。(b) 有理数集合$\{1, \tfrac12, \tfrac13, \dots\}$没有最小元：其中的数越来越接近 0，但 0 不在该集合中。
:::

在@fig:least-element(b)的集合中，对每个元素$1/n$，元素$1/(n + 1)$都比它小。整数$\mathbb{Z}$也没有最小元素，因为$z - 1 < z$。

::: theorem thm:well-ordering (良序原理)
每个非空子集$\mathbb{N}$都有最小元。
:::

::: proof
设 $S \subseteq \mathbb{N}$，且假设 $S$ 没有最小元素。我们证明 $S$ 为空集。设 $P(n)$ 为命题“$n \notin S$”。我们对每个 $n$ 用强归纳法证明 $P(n)$（@thm:strong-induction）。

基础情形。若$0 \in S$，则0是$S$的最小元，因为对每个$s \in \mathbb{N}$都有$0 \leq s$。所以$0 \notin S$。

归纳步骤。设 $k \in \mathbb{N}$，且假设 $0, 1, \dots, k$ 不在 $S$ 中。若 $k + 1 \in S$，则 $S$ 的每个元素至少为 $k + 1$，所以 $k + 1$ 是 $S$ 的最小元。这不可能，因此 $k + 1 \notin S$。

所以没有自然数属于$S$，且$S$是空集。这是定理的逆否命题。
:::

::: lean thm:well-ordering
:::

这个定理的名称来自序理论：一个序叫做良序，如果它的每个非空子集都有最小元素。**良序原理**说的是：$\mathbb{N}$上的$\leq$是一个良序。

## 良序性给出归纳法

我们用归纳法证明了良序性。这个证明也可以反过来推，所以这两个原理关于$\mathbb{N}$说的是同一件事。

::: proposition prop:well-ordering-gives-induction (良序性给出归纳法)
假设$\mathbb{N}$的每个非空子集都有最小元。设$P(n)$是一个命题，$P(0)$成立，并且对每个$k \in \mathbb{N}$都有$P(k) \Rightarrow P(k + 1)$。那么对每个$n \in \mathbb{N}$，$P(n)$都成立。
:::

::: proof
设$C = \{n \in \mathbb{N} : P(n) \text{ is false}\}$，反例集合。假设$C$非空。则$C$有最小元素$m$。由于$P(0)$成立，故$m \neq 0$，因此存在$k \in \mathbb{N}$使得$m = k + 1$成立。由于$k < m$且$m$是最小反例，故$k \notin C$，所以$P(k)$成立。于是$P(k + 1) = P(m)$成立，故$m \notin C$。这产生矛盾，因此$C$为空集。
:::

## 最小反例

@prop:well-ordering-gives-induction的证明给出了一种证明方法。要证明$P(n)$对每个$n$都成立，先假设它不成立，取它不成立的最小$n$，再找一个更小的$n$也使它不成立。这个矛盾说明不存在反例。这就是最小反例法。它是换了一种说法的强归纳法，有些证明用它来写更自然。

::: example ex:ind-sqrt-two (2 的平方根)
我们证明$\sqrt{2}$不是有理数。假设它是有理数，则该集合
$$ D = \{ b \in \mathbb{N} : b \geq 1 \text{ and } b\sqrt{2} \in \mathbb{N} \} $$
可能的分母集合非空。设$b$为其最小元素，且设$a = b\sqrt{2}$，使得$\sqrt{2} = a / b$与$a \in \mathbb{N}$。

由于 $1 < \sqrt{2} < 2$，我们有 $b < a < 2b$。设 $b' = a - b$。则 $0 < b' < b$。我们计算
$$ b' \sqrt{2} = a\sqrt{2} - b\sqrt{2} = \frac{a^2}{b} - a = 2b - a , $$
因为$a^2 = 2b^2$。数$2b - a$是正整数，因为$a < 2b$。所以$b' \in D$且$b' < b$，这与$b$是$D$的最小元素相矛盾。所以$\sqrt{2}$不是有理数。
:::

第三章中@thm:no-rational-square-two的证明用了奇数和偶数。它还写出$\sqrt{2} = p/q$，其中$p$和$q$不全是偶数，办法是不断约去因数2，直到不能再约；良序原理正是这个约去过程会停止的原因。这里的证明对$\sqrt{2}$取一个分数，再构造一个分母更小的分数，良序原理保证这个过程不会无限进行下去。@exr:ind-sqrt-three对$\sqrt{3}$用了同样的想法。

::: example ex:ind-prime-divisor (一个质因数)
我们证明每个$n \geq 2$都有一个质因数。假设不是这样，并设$n$是最小的反例。那么$n$不是质数，因为质数能整除它自己。所以$n = ab$，其中$2 \leq a < n$。由于$a < n$，数$a$不是反例，因此$a$有一个质因数$p$。于是$p$整除$a$，$a$整除$n$，所以$p$整除$n$。这与$n$的选择矛盾。
:::

::: pitfall pit:ind-not-well-ordered
良序原理是关于$\mathbb{N}$的事实，也适用于有下界的整数集合，例如$\{n \in \mathbb{Z} : n \geq -5\}$。它对$\mathbb{Z}$不成立，对正有理数和正实数也不成立。在这些集合上做最小反例论证是无效的，因为最小反例可能不存在。在写出“设$n$为最小反例”之前，先确认这些反例构成一个非空的自然数集，或者构成一个大于某个固定界限的整数集。
:::

::: check chk:ind-well-ordering
1. 求$\{n \in \mathbb{N} : 2^n > 1000\}$的最小元素。
2. 集合$\{x \in \mathbb{R} : x > 0\}$是否有最小元素？集合$\{x \in \mathbb{R} : x \geq 0\}$呢？
3. 在@ex:ind-sqrt-two中，取$\sqrt{2} \approx 1.4 = 7/5$。$b'$和$2b - a$是什么？为什么它们不与证明相矛盾？
:::
