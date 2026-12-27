---
title: 类群是有限的
---

第五章在每个理想中都找到了一个小元素：每个非零理想$\mathfrak{a}$的$\mathcal{O}_K$都包含$\alpha \neq 0$，满足$\lvert\operatorname{N}(\alpha)\rvert \leq M_K\operatorname{N}\mathfrak{a}$（@thm:geon-small-element）。这里，$K$是次数为$n$的数域，有$r_2$对复嵌入，并且
$$ M_K = \Bigl( \frac4\pi \Bigr)^{r_2}\frac{n!}{n^n}\sqrt{\lvert d_K \rvert} $$
是其闵可夫斯基界（@eq:geon-mk）。在本节中，我们把每个类中的小元素转化为小理想。

## 每类中的小理想

$\alpha$是$\mathfrak{a}$的元素，它给出了第二个理想。因为$(\alpha) \subseteq \mathfrak{a}$，理想$\mathfrak{a}$整除$(\alpha)$（@prop:idfn-divides），所以$(\alpha) = \mathfrak{a}\mathfrak{c}$，其中$\mathfrak{c}$是$\mathcal{O}_K$的理想。范数是乘性的（@thm:idfn-norm-multiplicative），而$(\alpha)$的范数是$\lvert\operatorname{N}(\alpha)\rvert$（@prop:idfn-norm-principal）。所以
$$ \operatorname{N}\mathfrak{c} = \frac{\lvert\operatorname{N}(\alpha)\rvert}{\operatorname{N}\mathfrak{a}} \leq M_K . $$
新的理想$\mathfrak{c}$很小，但它属于类$[\mathfrak{c}] = [\mathfrak{a}]^{-1}$，而不是$\mathfrak{a}$的类。因此，要在一个给定的类$c$中找到小理想，我们对逆类$c^{-1}$中的一个理想应用该定理。

::: theorem thm:fcls-finite (类群是有限的)
设$K$为一个数域。每个$\operatorname{Cl}(K)$类中都包含一个$\mathcal{O}_K$中的理想$\mathfrak{c}$，且满足$\operatorname{N}\mathfrak{c} \leq M_K$。因此$\operatorname{Cl}(K)$是一个有限群。
:::

::: proof
设$c$为一个类。每个类都包含一个$\mathcal{O}_K$中的理想，因为对分式理想$\mathfrak{b}$和适当的正整数$m$，有$m\mathfrak{b} \subseteq \mathcal{O}_K$。在类$c^{-1}$中选取这样的理想$\mathfrak{a}$。由@thm:geon-small-element可知，存在$\mathfrak{a}$中的非零元$\alpha \neq 0$，满足$\lvert\operatorname{N}(\alpha)\rvert \leq M_K\operatorname{N}\mathfrak{a}$。同上，$(\alpha) = \mathfrak{a}\mathfrak{c}$对$\mathcal{O}_K$的某个理想$\mathfrak{c}$成立，且满足$\operatorname{N}\mathfrak{c} \leq M_K$。在$\operatorname{Cl}(K)$中，$(\alpha)$的类是$1$，所以$[\mathfrak{c}] = [\mathfrak{a}]^{-1} = c$。

每个类包含一个范数至多为$M_K$的理想。这样的理想只有有限多个（@prop:idfn-finite），且每个理想属于一个类。因此，类的总数是有限的。
:::

::: lean thm:fcls-finite
:::

这个结果是**类群的有限性**。它实现了第三章的承诺，该章只证明了虚二次域的情形（@prop:idfn-class-bound）。这个证明也给出了计算方法。范数不超过$M_K$的理想构成一个有限列表，每个类都在列表中有成员。但该定理没有说明列表中的哪些理想属于同一个类。这是接下来两节要做的工作。

::: definition def:fcls-class-number (类数)
$\operatorname{Cl}(K)$的阶称为$K$的**类数**，记作$h_K$。
:::

::: lean def:fcls-class-number
:::

所以$h_K = 1$当且仅当$\mathcal{O}_K$中的每一个理想都是主理想，此时$\mathcal{O}_K$具有唯一分解性（@prop:dede-class-trivial）。对于实二次域，$h_K$是第三章类群的阶，而非第八章窄类群的阶。

## 首先得到的推论

有限群中元素的阶整除群的阶。所以对每个非零分式理想$\mathfrak{a}$，$\mathfrak{a}^{h_K}$都是主理想。由@lem:idfn-power-principal可得第三章对单个域用过的规则：如果$\mathfrak{a}^m$是主理想，且$m$与$h_K$互素，那么$\mathfrak{a}$是主理想。@sec:fcls-equations以$m = 3$应用了它。

若$M_K < 2$，则$h_K = 1$。事实上，范数为$1$的理想只有$\mathcal{O}_K$，所以每个类都包含$\mathcal{O}_K$，因而只有一个类。这解决了八个二次域。其中六个在此给出，$\mathbb{Q}(\sqrt{-7})$和$\mathbb{Q}(\sqrt{13})$留给读者，分别在习题和检验部分。实域$\mathbb{Q}(\sqrt2)$、$\mathbb{Q}(\sqrt3)$和$\mathbb{Q}(\sqrt5)$满足$r_2 = 0$，其上界分别为$\frac12\sqrt{d_K}$：
$$ \tfrac12\sqrt8 = 1.414\ldots, \qquad \tfrac12\sqrt{12} = 1.732\ldots, \qquad \tfrac12\sqrt5 = 1.118\ldots . $$
虚二次域$\mathbb{Q}(i)$、$\mathbb{Q}(\sqrt{-2})$和$\mathbb{Q}(\sqrt{-3})$满足$r_2 = 1$，上界$\frac2\pi\sqrt{\lvert d_K\rvert}$分别为$1.273\ldots$、$1.800\ldots$和$1.102\ldots$。因此这六个整数环都是主理想整环，并且都有唯一分解。对于$\mathbb{Z}[i]$和$\mathbb{Z}[\sqrt{-2}]$，T1 的理论用带余除法证明了这一点。

::: example ex:fcls-minus-5 (再谈域$\mathbb{Q}(\sqrt{-5})$)
这里$d_K = -20$，且$M_K = \frac2\pi\sqrt{20} = 2.847\ldots$。范数不超过$2$的理想是$\mathcal{O}_K$以及范数为$2$的理想。由于$2$分歧，有$(2) = \mathfrak{p}_2^2$，其中$\mathfrak{p}_2 = (2, 1 + \sqrt{-5})$，而$\mathfrak{p}_2$是范数为$2$的唯一理想。所以$h_K \leq 2$。若存在范数为$2$的元素$a + b\sqrt{-5}$，就会解出$a^2 + 5b^2 = 2$，但这个方程没有整数解。所以$\mathfrak{p}_2$不是主理想，且$h_K = 2$。这与 A7（@prop:dede-class-z-sqrt-5）一致，那里用更多的工作证明了这个结论。
:::

@prop:idfn-class-bound对虚二次域给出的上界是$\sqrt{\lvert d_K\rvert/3} = 0.577\ldots\sqrt{\lvert d_K\rvert}$。它比$M_K = 0.636\ldots\sqrt{\lvert d_K\rvert}$小，因为平面格点的最短向量是比凸体更精确的工具。计算时，较小的上界更方便。@thm:fcls-finite的意义在于它适用于任意次数。

## 界限有多大？

对于固定的次数$n$和符号差，$M_K$是$\sqrt{\lvert d_K\rvert}$的常数倍。常数$\frac{n!}{n^n}(\frac4\pi)^{r_2}$下降得很快：对$n = 2, 3, 4, 6$以及全复域（或$n = 3$时的$r_2 = 1$），它分别是$0.637$、$0.283$、$0.152$和$0.032$。但判别式增长得更快。对于次数为$6$的分圆域$\mathbb{Q}(\zeta_7)$，有$\lvert d_K \rvert = 7^5$和$M_K = 4.13$。对于次数为$10$的$\mathbb{Q}(\zeta_{11})$，有$\lvert d_K \rvert = 11^9$和$M_K = 58.96$。对于次数为$22$的$\mathbb{Q}(\zeta_{23})$，上界约为$9.3 \cdot 10^6$，第9章用其他方法在那里找到了一个阶为$3$的类。所以这个上界是处理小域的工具。上界以下的理想个数只是$h_K$的一个上界，而且通常偏弱。

::: check chk:fcls-finite
1. 计算$M_K$对于$\mathbb{Q}(\sqrt{-11})$和$\mathbb{Q}(\sqrt{13})$的值，并得出这两个类数都是$1$。
2. 在证明中，如果我们把@thm:geon-small-element应用于类$c$本身的一个理想，那么小理想$\mathfrak{c}$属于哪个类？为什么这个论证仍能说明每个类都有一个小理想？
3. 设$h_K = 4$，且设$\mathfrak{a}^6$为主群。$[\mathfrak{a}]$的可能阶数是多少？
:::
