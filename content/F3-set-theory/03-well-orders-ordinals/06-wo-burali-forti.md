---
title: 后继、极限与布尔巴基-福尔蒂悖论
---

每一个自然数都有一个后继数。每一个序数也有一个后继，因此序数的序列永远不会终止。但这条序列中也存在一些点，例如$\omega$，没有任何序数能立即在其前面。本节将序数分为三类，并说明序数的数量太多，无法构成一个集合。

## 后继数

::: definition def:wo-successor (后继序数)
一个序数 $\alpha$ 的后继是 $\alpha + 1 = \alpha \cup \{\alpha\}$。一个序数 $\beta$ 是一个**后继序数**，当且仅当 $\beta = \alpha + 1$ 对某个序数 $\alpha$ 成立。
:::

::: lean def:wo-successor
:::

::: proposition prop:wo-successor-least (后继是下一个序数)
对于每个序数$\alpha$，集合$\alpha + 1$是一个序数，$\alpha < \alpha + 1$，且不存在序数$\beta$满足$\alpha < \beta < \alpha + 1$。
:::

::: proof
集合$\alpha \cup \{\alpha\}$是序数集。它具有传递性：$\alpha$的元素都在$\alpha$中，而$\alpha$的元素都在$\alpha \cup \{\alpha\}$中。因此，由@prop:wo-sup，它是一个序数。它包含$\alpha$，所以$\alpha < \alpha + 1$。若$\beta \in \alpha + 1$，则$\beta \in \alpha$或$\beta = \alpha$，即$\beta \le \alpha$。所以没有$\beta$严格夹在它们之间。
:::

::: lean prop:wo-successor-least
:::

对自然数$n$，其后继$n \cup \{n\}$是$n + 1$，如第二章所述。$\omega$的后继是$\omega + 1$，即@ex:wo-order-types中的序数。映射$\alpha \mapsto \alpha + 1$是单射：$\alpha + 1$的最大元素是$\alpha$，所以能从$\alpha + 1$反推出来。

## 极限

::: definition def:wo-limit (极限序数)
**极限序数**是指既不是$0$也不是后继序数的序数。
:::

::: lean def:wo-limit
:::

::: proposition prop:wo-three-kinds (零、后继与极限)
每个序数$\alpha$恰好属于以下三类之一：$0$、后继序数、极限序数。此外：

1. $\alpha$是后继序数，当且仅当$\alpha$有最大元素$\beta$，此时$\alpha = \beta + 1$；
2. $\alpha$是极限序数，当且仅当$\alpha = \sup \alpha$且$\alpha \ne 0$，即对每个$\beta < \alpha$，也有$\beta + 1 < \alpha$。
:::

::: proof
三类互不重叠：$0$不是后继序数，因为$\alpha + 1$包含$\alpha$；极限序数则定义为其余的情形。

1. $\beta + 1$的最大元素是$\beta$。反之，设$\beta$是$\alpha$的最大元素。则$\alpha$的每个元素都$\le \beta$，所以$\alpha \subseteq \beta + 1$。又有$\beta + 1 \subseteq \alpha$，因为$\beta \in \alpha$且$\beta \subseteq \alpha$。因此$\alpha = \beta + 1$。
2. 设$\alpha \ne 0$。由@prop:wo-sup，并集$\sup \alpha = \bigcup \alpha$是$\alpha$中各元素的最小上界。若$\alpha$有最大元素$\beta$，则$\sup \alpha = \beta \ne \alpha$。若没有，则每个$\beta < \alpha$都有某个$\gamma$，满足$\beta < \gamma < \alpha$，因此$\beta + 1 \le \gamma < \alpha$；$\alpha$的元素在$\alpha$之下没有上界，所以$\sup \alpha = \alpha$。
:::

::: lean prop:wo-three-kinds
:::

::: example ex:wo-limits (极限序数)
1. 最小的极限序数是$\omega$。每个自然数都是$0$或后继序数，而$\omega$没有最大元素。这就是需要无穷公理的原因：没有它，就可能根本不存在极限序数。
2. @ex:wo-order-types中的序数$\omega \cdot 2$是极限序数，它是$\omega$之后的下一个极限序数。它们之间是后继序数$\omega + 1, \omega + 2, \dots$。
3. 序数$\omega^2$是极限序数；对于低于它的、满足$m \ge 1$的序数$\omega \cdot m$，它们也是极限序数。它们是@fig:wo-lex-plane中的点$(m, 0)$。
:::

@fig:wo-successor-limit画出了这三种情形。这三种情形在第四章再次出现：对序数做归纳或递归时，把$0$、后继和极限作为三种情形分别处理。在极限$\lambda$处，值由所有低于$\lambda$的值构造，通常取这些值的上确界。

::: figure fig:wo-successor-limit {fig=f3-wo-successor-limit width=0.95}
到$\omega \cdot 2 + 3$为止的序数。小点是$0$和后继序数。圆环是极限序数$\omega$和$\omega \cdot 2$：每个$\omega$的副本都向一个圆环聚集，且没有点紧挨在圆环之前。
:::

## 布拉利-福尔蒂悖论

每个序数集合$S$都有上确界$\sup S$，由@prop:wo-sup可知；于是$\sup S + 1$是位于$S$中每个元素之上的序数。因此，不存在包含所有序数的序数集合。

::: theorem thm:wo-burali-forti (布拉利-福尔蒂)
不存在元素恰好是全部序数的集合。更强地说，没有任何集合包含所有序数。
:::

::: proof
假设$\Omega$是包含所有序数的集合。由分离公理，集合$\mathrm{On} = \{x \in \Omega : x \text{ is an ordinal}\}$存在，且它是所有序数的集合。它具有传递性，因为每个序数的元素都是序数（@prop:wo-ordinal-elements）。由@prop:wo-sup可知，它本身也是一个序数。所以$\mathrm{On} \in \mathrm{On}$，且没有序数是其自身的元素。
:::

::: lean thm:wo-burali-forti
:::

导致这一矛盾的论证是**布拉利-福尔蒂悖论**：序数构成良序，因此有一个序型，这个序型本身是序数。这个序数是最大的，却仍有后继序数。在朴素集合论中，每个性质都定义一个集合，于是这一论证成了矛盾。在ZFC中，它是一个定理：性质“$x$是序数”不定义一个集合，而定义一个类（@def:zfc-class），即所有序数的类。我们把它记作$\mathbf{Ord}$，@fig:wo-burali-forti画出了它。

::: figure fig:wo-burali-forti {fig=f3-wo-burali-forti width=0.95}
所有序数构成的类$\mathbf{Ord}$，画成一条没有右端的直线。用颜色标记的序数集合$S$有上确界$\sup S$，而序数$\sup S + 1$位于$S$中每个元素的上方。这条直线在每个集合之外继续延伸。
:::

这个悖论以切萨雷·布拉利-福尔蒂命名，他1897年的论文中有这类论证。本章末尾的注释说明该论文证明了什么，以及这个论证如何成为现在的形式。

::: proposition prop:wo-bounded (序数集合有界)
一个序数类是一个集合，当且仅当它在序数中有一个上界。
:::

::: proof
若序数类$C$是集合，则由@prop:wo-sup，$\sup C$是它的上界。若$C$有上界$\beta$，则$C$的每个元素都在$\beta + 1$中；由分离公理，$C = \{x \in \beta + 1 : x \in C\}$是集合。
:::

::: lean prop:wo-bounded
:::

在@sec:wo-countable中，我们用这个命题证明可数序数构成一个集合。第六章以此为起点，构造出第一个不可数序数。

::: check chk:wo-burali-forti
1. $\omega + 3$是后继序数还是极限序数？$\omega \cdot 2$和$0$呢？
2. 给出一个大于$S = \{\omega + n : n \in \omega\}$中每个元素的序数。$\sup S$在$S$中吗？
3. @thm:wo-burali-forti的证明在哪里用到了分离公理？
:::
