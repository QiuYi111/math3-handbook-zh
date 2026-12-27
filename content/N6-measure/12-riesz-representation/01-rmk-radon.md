---
title: 雷诺测度
---

本章中$X$是一个局部紧豪斯多夫空间（@def:tcpt-locally-compact）。例子包括$\mathbb{R}^n$、$\mathbb{R}^n$的开集与闭集、离散空间，以及紧豪斯多夫空间。$X$上的博雷尔测度是定义在由$X$的开集生成的$\sigma$-代数$\mathcal{B}(X)$上的测度。

@def:omeas-regular称$\mathbb{R}^n$上的测度在集合$E$上是外正则的，如果$\mu(E)$是对所有满足$U \supseteq E$的开集$\mu(U)$的下确界；称该测度在$E$上是内正则的，如果$\mu(E)$是对所有满足$K \subseteq E$的紧集$\mu(K)$的上确界。我们对$X$上的博雷尔测度也使用同样的说法。$\mathbb{R}$上的勒贝格测度与狄拉克测度$\delta_0$在紧集上都是有限的，并同时具有这两种正则性。

::: definition def:rmk-radon (拉东测度)
$X$上的博雷尔测度$\mu$称为**拉东测度**，如果

1. $\mu(K) < \infty$对每个紧集$K$成立，
2. $\mu$在每个博雷尔集上是外正则的，且
3. $\mu$在每一个开集上都是内正则的。
:::

::: example ex:rmk-radon-examples (拉东测度)
1. $\mathbb{R}^n$的博雷尔集上的勒贝格测度$m_n$。紧集是有界的，因此测度有限。外正则性即@thm:omeas-regularity的第2部分，它在$\mathbb{R}^n$中成立（@sec:omeas-rn）。对开集$U$，第4部分给出闭集$F \subseteq U$，使$m_n(U \setminus F)$很小，而紧集$F \cap [-k, k]^n$递增到$F$。
2. 在点$x \in X$处的狄拉克测度$\delta_x$：若$x \in E$，则$\delta_x(E) = 1$；否则$\delta_x(E) = 0$。若$x \notin E$，则集合$X \setminus \{x\}$是开的（因为豪斯多夫空间中单点是闭集），它包含$E$且测度为$0$。若$x \in U$，则紧集$\{x\} \subseteq U$的测度为$1$。
3. $\mathbb{Z}$上的计数测度。紧集是有限集。每个集合都是开集，且每个集合都是其有限子集的并。
:::

::: proposition prop:rmk-counting-not-radon (直线上的计数测度)
$\mathbb{R}$上的计数测度在每个集合上都是内正则的，但它在紧集上不有限，并且对$\{0\}$不是外正则的。
:::

::: proof
它给出了$[0, 1]$的测度$\infty$。每一个包含$0$的开集都是无限的，而$\{0\}$的测度是$1$。有限集是紧集，每个集合都是其有限子集的并集。
:::

所以@def:rmk-radon中的三个条件表示不同的含义。

定义只要求在开集上是内正则的。这是@sec:rmk-theorem能为每个正泛函证明的正则性。在某些空间上，拉东测度并非在每个博雷尔集上都是内正则的[@folland1999，第7章]。但它在测度有限的集合上是内正则的。

::: proposition prop:rmk-inner-finite (有限测度集上的内正则性)
拉东测度$\mu$在每个满足$\mu(E) < \infty$的博雷尔集$E$上是内正则的。
:::

::: proof
设$\varepsilon > 0$。外正则性给出开集$U \supseteq E$，满足$\mu(U) < \mu(E) + \varepsilon$。在$U$上的内正则性给出紧集$F \subseteq U$，满足$\mu(F) > \mu(U) - \varepsilon$。由于$\mu(E) < \infty$，有$\mu(U \setminus E) = \mu(U) - \mu(E) < \varepsilon$，故存在开集$V \supseteq U \setminus E$，满足$\mu(V) < \varepsilon$。集合$K = F \setminus V$是$F$中的闭集，因此由@thm:tcpt-closed-subset知它紧，且$K \subseteq U \setminus (U \setminus E) = E$。由于$F \subseteq K \cup V$，
$$ \mu(K) \ge \mu(F) - \mu(V) > \mu(U) - 2 \varepsilon \ge \mu(E) - 2 \varepsilon . $$
:::

::: check chk:rmk-radon
1. 设 $\mu = 2 \delta_0 + \delta_1$ 在 $\mathbb{R}$ 上。求 $\mu((0, 1])$ 及一个开集 $U \supseteq (0, 1]$，满足 $\mu(U) = \mu((0, 1])$。
2. 为什么计数测度在$\mathbb{Z}$上对每集都是内正则的？
3. @prop:rmk-inner-finite的证明在哪里用到了$\mu(E) < \infty$？
:::
