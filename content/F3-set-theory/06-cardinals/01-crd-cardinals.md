---
title: 初始序数与基数
---

F1第10章比较集合的大小，但没有给大小命名。两个集合之间存在双射时，称它们等势（@def:equinumerous）；当$A$可以单射到$B$时，记作$A \preceq B$（@def:card-at-most）。本节从每一类等势的可良序集中选出一个集合，即一个序数，并称之为该类的基数。

## F1 证明了什么

F1的三个事实无需改变即可推广到ZF中，因为它们的证明仅依赖于已给的映射。

1. 等数性是自反的、对称的且传递的。
2. 若$A \preceq B$且$B \preceq A$，则$A$与$B$等势。这是施罗德-伯恩斯坦定理，@thm:schroeder-bernstein。
3. 任何集合都不与其幂集等势，且$A \preceq \mathcal{P}(A)$。因此$A \prec \mathcal{P}(A)$。这是康托尔定理，@thm:cantor-power-set。

关系$A \approx B$不是某个集合上的关系，因为每个等势的非空集合类都是一个真类。

## 初始序数

每个无穷序数都与许多更大的序数等势。将$\omega$映射到$0$，并将每个$n < \omega$映射到$n + 1$的映射，是从$\omega + 1$到$\omega$的双射。同样地，$\omega \cdot 2$和$\omega^2$是可数的。那些不与更小的序数等势的序数才是我们想要的。

::: definition def:crd-initial-ordinal (初始序数)
一个序数$\kappa$是**初始序数**，当没有任何序数$\alpha < \kappa$与$\kappa$等势时。
:::

::: lean def:crd-initial-ordinal
:::

每个自然数$n$都是初始序数，因为由F1的鸽笼原理，有限集不与自身的任何真子集等势。序数$\omega$是初始序数，因为每个$n < \omega$都是有限的，而$\omega$不是。序数$\omega + 1$不是，由上述双射可知。

::: proposition prop:crd-initial-limit (无穷初始序数都是极限序数)
每个无穷初始序数都是极限序数。
:::

::: proof
设$\alpha$为无穷序数。则$\omega \subseteq \alpha$。映射$f$定义在$\alpha + 1$上：$f(\alpha) = 0$，$f(n) = n + 1$对每个$n < \omega$，以及$f(\beta) = \beta$对每个$\omega \le \beta < \alpha$。它是从$\alpha + 1$到$\alpha$的双射。因此后继$\alpha + 1$与较小的序数$\alpha$等势，所以它不是初始序数。无穷序数不是$0$，因此由@prop:wo-three-kinds，无穷初始序数是极限序数。
:::

::: lean prop:crd-initial-limit
:::

逆命题不成立：$\omega \cdot 2$是极限序数，但它是可数的。

## 一个集合的基数

::: proposition prop:crd-unique-initial (每种大小恰好对应一个初始序数)
设$A$是具有良序的集合。则恰好有一个初始序数与$A$等势。它是与$A$等势的最小序数。
:::

::: proof
$A$上的良序具有序型$\alpha$（@thm:wo-ordinal-type），其同构是从$A$到$\alpha$的双射。因此，与$A$等势的序数类非空，由于序数是良序的，它有最小元素$\kappa$。若$\beta < \kappa$与$\kappa$等势，则它也与$A$等势，与$\kappa$的选择矛盾。所以$\kappa$是初始序数。

设有两个初始序数$\kappa < \kappa'$都与$A$等势。则$\kappa$与$\kappa'$等势，所以$\kappa'$不是初始序数。因此只有一个。
:::

::: lean prop:crd-unique-initial
:::

::: definition def:crd-cardinal (基数)
**基数**是初始序数。对具有良序的集合$A$，$A$的基数记作$|A|$，是与$A$等势的最小序数。
:::

::: lean def:crd-cardinal
:::

在没有选择公理的ZF中，有些集合可能没有良序，这时$|A|$在我们的意义下没有定义。第7章证明，选择公理保证每个集合都有良序。从@sec:crd-exponentiation起我们使用选择公理，因此每个集合都有基数。在这之前，获得基数的集合都是我们能够命名其良序的集合。

对有限集，$|A|$就是F1中集合的元素个数：$|A| = n$当且仅当$A$与$n = \{0, 1, \dots, n - 1\}$等势。作为基数，$\omega$写作$\aleph_0$，即每个可数无穷集的大小。本章中$\kappa$、$\lambda$和$\mu$表示基数。当基数是无穷基数时，$\kappa$与$\aleph_\alpha$表示与$\omega_\alpha$相同的集合，选用哪个字母取决于我们如何看待它。

::: proposition prop:crd-compare (基数比较大小)
设$A$和$B$为带有良序的集合。

1. $|A| = |B|$当且仅当$A$与$B$等势。
2. $|A| \le |B|$ 当且仅当 $A \preceq B$。
3. 对于任意两个这样的集合，$A \preceq B$或$B \preceq A$。
:::

::: proof
1. 若$A \approx B$，则$|A|$与$|B|$都是与$A$等势的初始序数，由@prop:crd-unique-initial它们相等。若$|A| = |B|$，则$A \approx |A| = |B| \approx B$。

2. 若$|A| \le |B|$，则$|A| \subseteq |B|$，且由$A \approx |A| \subseteq |B| \approx B$得到从$A$到$B$的单射。设$A \preceq B$，并假设$|B| < |A|$。则$|B| \subseteq |A|$，因此$|B| \preceq |A|$。又由$A \preceq B$得$|A| \preceq |B|$。由@thm:schroeder-bernstein知，$|A|$与较小的序数$|B|$等势，因此它不是初始序数。这与假设矛盾，所以$|A| \le |B|$。

3. 由@thm:wo-comparison，任意两个序数都可比较，因此$|A| \le |B|$或$|B| \le |A|$。第2部分完成了证明。
:::

::: lean prop:crd-compare
:::

第3部分需要良序。没有良序时，“任意两个集合可比较”等价于选择公理。哈托格于1915年用下一节的定理证明了这一点。F1在@rem:card-axiom-of-choice中陈述了它。

::: pitfall
序数$\omega + 1$与基数$|\omega + 1|$是不同的集合。序数$\omega + 1$是$\omega \cup \{\omega\}$，而$|\omega + 1| = \omega = \aleph_0$。只有当序数是初始序数时，它才是基数，而大多数无穷序数都不是。
:::

::: check chk:crd-cardinals
1. 下列序数中哪些是基数：$7$，$\omega$，$\omega + 7$，$\omega \cdot 2$，$\omega^\omega$？
2. 给出$|\omega^2 + 3|$和$|\{0, 2, 4, 6\}|$。
3. 写出从$\omega \cdot 2$到$\omega$的双射。
:::
