---
title: 零测集与完备化
---

零测集不会影响积分，本书中的许多定理都表述为“除了在零测集上”。本节为任意测度定义了此类集合，并提出一个看似无害的问题：一个零测集的子集是否可测？答案可能是否定的，而测度的完备化则解决了这个问题。

## 零测集

N3 把一个实数集称为零测集，如果它能被总长度任意小的区间之并覆盖（@def:leb-measure-zero）。对一般测度，我们直接用测度本身来定义。

::: definition def:salg-null-set (测度的空集)
设 $(X, \mathcal{A}, \mu)$ 为一个测度空间。一个集合 $Z \in \mathcal{A}$ 包含 $\mu(Z) = 0$ 称为测度 $\mu$ 的**零测集**，或简称 $\mu$-零集。若某性质在集合 $X$ 的点上成立，除了一个 $\mu$-零集外都成立，则称该性质在 $\mu$ 意义下几乎处处成立，记作 $\mu$-a.e.。
:::

以勒贝格测度而言，这是 N3 几乎处处成立（@def:leb-almost-everywhere）。根据@prop:salg-subadditive的第3部分，可数个零测集的并仍是零测集，因此可数多个各自几乎处处成立的性质，整体上也几乎处处成立。对于狄拉克测度$\delta_a$，一个集合是零测集当且仅当它不包含$a$，一个性质几乎处处成立（$\delta_a$）当且仅当它在$a$处成立。对于计数测度，仅有空集是零测集。

定义说“位于一个零测集内”，因为性质不成立的集合不必是可测的。下一个例子说明了这一点，以三个点为例。

## 完备测度

::: definition def:salg-complete (完备测度)
一个测度空间 $(X, \mathcal{A}, \mu)$ 和测度 $\mu$ 构成一个**完备测度**，当且仅当每个 $\mu$-零集的子集都属于 $\mathcal{A}$。
:::

一个子集$N$属于空集$Z$，因此也具有测度$0$，因为$\mu(N) \le \mu(Z) = 0$。每一个定义在幂集上的测度都是完备的，因为每一个集合都是可测的。

::: example ex:salg-not-complete (不完全的测度)
设$X = \{1, 2, 3\}$，σ-代数为$\mathcal{A} = \{\emptyset, \{1\}, \{2, 3\}, X\}$，即由集合$\{1\}$和$\{2, 3\}$的并组成的集合族，并设$\mu = \delta_1$。集合$\{2, 3\}$是零测集，但它的子集$\{2\}$不在$\mathcal{A}$中。所以$\mu$不完备。函数$f$满足$f(1) = f(2) = 0$和$f(3) = 1$，几乎处处等于$0$，但集合$\{f = 0\} = \{1, 2\}$仍不可测。
:::

问题就在这里。在第四章中，若函数的所有集合$\{f > t\}$都可测，则称该函数可测。若$f$可测且$g = f$几乎处处成立，我们希望$g$也可测。这对完备测度成立，但对上面的$\mu$不成立。

## 完备化

修补方法是：把所有零测集的子集都加入，并把与某个可测集只差这样一个子集的集合也加入，如@fig:salg-completion所示。

::: figure fig:salg-completion {fig=n6-salg-completion width=0.7}
一个可测集$A$和一个零测集$Z$，画成一条细曲线。曲线上的标记部分$N$不一定可测。完备化增加了集合$A \cup N$，并赋予它测度$\mu(A)$。
:::

::: theorem thm:salg-completion (测度的完成)
设$(X, \mathcal{A}, \mu)$为一个测度空间。设$\overline{\mathcal{A}}$为所有满足$A \cup N$且$A \in \mathcal{A}$与$N \subseteq Z$对某个$\mu$-零集$Z$成立的集合构成的族。则

1. $\overline{\mathcal{A}}$是包含$\mathcal{A}$的一个σ-代数；
2. $\bar\mu(A \cup N) = \mu(A)$在$\overline{\mathcal{A}}$上定义了一个函数，即函数值不依赖于$A$和$N$的选择；
3. $\bar\mu$是$\overline{\mathcal{A}}$上的一个完备测度，等于$\mu$在$\mathcal{A}$上的值；
4. 若$\nu$是σ-代数$\mathcal{B} \supseteq \mathcal{A}$上的完备测度，且等于$\mu$在$\mathcal{A}$上，则$\overline{\mathcal{A}} \subseteq \mathcal{B}$与$\nu = \bar\mu$在$\overline{\mathcal{A}}$上成立。
:::

::: proof
1. 每一个$A \in \mathcal{A}$都是$A \cup \emptyset$，所以$\mathcal{A} \subseteq \overline{\mathcal{A}}$，并且$X \in \overline{\mathcal{A}}$。设$E = A \cup N$与$N \subseteq Z$。那么
$$ E^c = A^c \cap N^c = (A^c \cap Z^c) \cup (A^c \cap Z \cap N^c) . $$
第一个集合在$\mathcal{A}$中，第二个在$Z$中，所以$E^c \in \overline{\mathcal{A}}$。令$E_n = A_n \cup N_n$，其中$N_n \subseteq Z_n$且$\mu(Z_n) = 0$。于是$\bigcup_n E_n = \bigcup_n A_n \cup \bigcup_n N_n$，而$\bigcup_n N_n$在$\bigcup_n Z_n$中，由@prop:salg-subadditive的第3部分可知它为零测集。因此$\bigcup_n E_n \in \overline{\mathcal{A}}$。
2. 设 $A \cup N = A' \cup N'$，其空集为 $Z \supseteq N$ 和 $Z' \supseteq N'$。则 $A \subseteq A' \cup N' \subseteq A' \cup Z'$，因此 $\mu(A) \le \mu(A') + \mu(Z') = \mu(A')$。同样地，$\mu(A') \le \mu(A)$。
3. 我们有 $\bar\mu(\emptyset) = \mu(\emptyset) = 0$ 和 $\bar\mu = \mu$ 在 $\mathcal{A}$ 上。设 $E_n = A_n \cup N_n$ 互不相交。则 $A_n$ 互不相交，且由第2部分，
$$ \bar\mu\left(\bigcup_n E_n\right) = \mu\left(\bigcup_n A_n\right) = \sum_n \mu(A_n) = \sum_n \bar\mu(E_n) . $$
所以$\bar\mu$是一个测度。对于完备性，设$S \subseteq E = A \cup N$且$\bar\mu(E) = 0$，并且$N \subseteq Z$。则$\mu(A) = 0$，所以$A \cup Z$是一个包含$S$的$\mu$-零测集。所以$S = \emptyset \cup S$属于$\overline{\mathcal{A}}$。
4. 设$A \cup N \in \overline{\mathcal{A}}$且$N \subseteq Z$。则$\nu(Z) = \mu(Z) = 0$，且$\nu$完备，所以$N \in \mathcal{B}$和$\nu(N) = 0$。因此$A \cup N \in \mathcal{B}$，且$\mu(A) = \nu(A) \le \nu(A \cup N) \le \nu(A) + \nu(N) = \mu(A)$。
:::

测度空间$(X, \overline{\mathcal{A}}, \bar\mu)$，以及测度$\bar\mu$，是**测度的完备化**$\mu$。由第4部分可知，它是扩展$\mu$的最小完备测度。在@ex:salg-not-complete中，完备化增加了$\{2\}$和$\{3\}$，因此$\overline{\mathcal{A}}$是$\{1, 2, 3\}$上所有子集的幂集，且包含$\bar\mu = \delta_1$。

完备性对我们要关注的测度有影响吗？第三章以$\mathbb{R}$中的博雷尔集为基础构建勒贝格测度$m$，并证明康托尔集$K$的测度为$0$，且其点的数量与$\mathbb{R}$相同。则$K$的子集数量多于$\mathbb{R}$的点数（@thm:cantor-power-set），而博雷尔集的总数仅为连续统个，如@sec:salg-generated所述。因此，$K$的某个子集不是博雷尔集，$m$在$\mathcal{B}(\mathbb{R})$上不完整。它的完备化是勒贝格可测集上的勒贝格测度，第三章以这种形式遇到它。

::: check chk:salg-complete
1. 设$\mu = \delta_0$定义在$\mathcal{B}(\mathbb{R})$上。哪些博雷尔集是零测集？$x^2 > 0$是否$\mu$-几乎处处成立？$x^2 \ge 0$是否成立？
2. 设 $X = \{1, 2, 3, 4\}$、$\mathcal{A} = \{\emptyset, \{1, 2\}, \{3, 4\}, X\}$ 和 $\mu(\{1, 2\}) = 0$、$\mu(\{3, 4\}) = 1$。列出 $\overline{\mathcal{A}}$。
3. 一个测度空间是完备的，当且仅当 $\overline{\mathcal{A}} = \mathcal{A}$。
:::
