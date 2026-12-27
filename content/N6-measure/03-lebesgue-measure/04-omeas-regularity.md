---
title: 正则性
---

勒贝格可测集可能很复杂，但除一个小误差外，它是规整的。在@fig:omeas-regularity中，集合$E$夹在紧集$K$与开集$U$之间，且环带$U \setminus K$的测度很小。本节证明，每个可测集都能这样被夹住。

::: figure fig:omeas-regularity {fig=n6-omeas-regularity width=0.5}
集合$E$（浅色，实线边界）夹在紧集$K$（深色）与开集$U$（虚线边界）之间。这里$E$是$r = 1 + 0.25\cos 3t + 0.1\sin 5t$内部的区域，$K$和$U$分别是$r - 0.12$和$r + 0.12$内部的区域。环带$U \setminus K$的面积为$0.24 \cdot 2\pi \approx 1.51$，把两条曲线向$E$移近，可使它任意小。
:::

图是在平面上画的，其中@sec:omeas-rn给出勒贝格测度。下面的证明在直线上进行，但也可在$\mathbb{R}^n$中成立，只需用长方体代替区间。

::: definition def:omeas-regular (正则测度)
设$\mu$是$\mathbb{R}^n$的子集构成的$\sigma$-代数上的测度，该代数包含所有博雷尔集。设$E$属于该$\sigma$-代数。测度$\mu$在$E$上是**外正则**的，如果
$$ \mu(E) = \inf \{ \mu(U) : U \supseteq E, \ U \text{ open} \}, $$
并且在$E$上是**内正则**的，如果
$$ \mu(E) = \sup \{ \mu(K) : K \subseteq E, \ K \text{ compact} \}. $$
如果测度在其$\sigma$-代数的每个集合上都是外正则的（或内正则的），则称该测度是外正则的（或内正则的）。
:::

## 外正则性

外正则性几乎就是$m^*$的定义，因为$E$的开区间覆盖的并有开集$U \supseteq E$。

::: example ex:omeas-regular-rationals
设$E = \mathbb{Q} \cap [0, 1]$。包含@ex:omeas-first-measures的开集$U \supseteq E$满足$m(U) \le \varepsilon$，所以$m$在$E$上是外正则的。$E$内的紧集测度为$0$，所以$m$在$E$上也是内正则的。
:::

::: lemma lem:omeas-outer-regular
对于每一个集合$E \subseteq \mathbb{R}$，无论是否可测，
$$ m^*(E) = \inf \{ m(U) : U \supseteq E, \ U \text{ open} \}. $$ {#eq:omeas-outer-regular}
:::

::: proof
如果$U \supseteq E$，则由单调性有$m^*(E) \le m(U)$。对另一个不等式，可设$m^*(E) < \infty$。给定$\varepsilon > 0$，取$E$的开区间覆盖$I_k$，且$\sum_k \ell(I_k) \le m^*(E) + \varepsilon$。则$U = \bigcup_k I_k$是开集，包含$E$，且$m(U) \le \sum_k m(I_k) \le m^*(E) + \varepsilon$。
:::

## 主要定理

对可测集还有更多结论：开集不仅在大小上接近$E$，在测度上也接近。

::: theorem thm:omeas-regularity (勒贝格测度的正则性)
对一个集合$E \subseteq \mathbb{R}$，下列命题等价。

1. $E$是勒贝格可测的。
2. 对于每一个$\varepsilon > 0$，都存在一个开集$U \supseteq E$，满足$m^*(U \setminus E) < \varepsilon$。
3. 存在$G_\delta$集$G \supseteq E$，满足$m^*(G \setminus E) = 0$。
4. 对于每一个$\varepsilon > 0$，都存在一个闭集$F \subseteq E$，满足$m^*(E \setminus F) < \varepsilon$。
5. 存在$F_\sigma$集$H \subseteq E$，满足$m^*(E \setminus H) = 0$。

如果$E$可测，则$m(E) = \sup \{ m(K) : K \subseteq E \text{ compact} \}$。因此勒贝格测度是外正则且内正则的。
:::

::: proof
*1 推出 2。* 先设$m(E) < \infty$。由@lem:omeas-outer-regular，存在开集$U \supseteq E$满足$m(U) < m(E) + \varepsilon$。这两个集合都可测，且$m(E)$有限，所以$m(U \setminus E) = m(U) - m(E) < \varepsilon$。若$m(E) = \infty$，把$E$切成$E_k$，分别落在区间$[j, j + 1)$和$j \in \mathbb{Z}$中，并按$k = 1, 2, \dots$编号。选开集$U_k \supseteq E_k$满足$m(U_k \setminus E_k) < \varepsilon 2^{-k}$。则$U = \bigcup_k U_k$是开集，且$m(U \setminus E) < \sum_k \varepsilon 2^{-k} = \varepsilon$。

*2 推出 3。* 选开集$U_k \supseteq E$满足$m^*(U_k \setminus E) < \frac1k$，令$G = \bigcap_k U_k$，它是一个$G_\delta$集。则对每个$k$有$G \setminus E \subseteq U_k \setminus E$，所以对每个$k$有$m^*(G \setminus E) < \frac1k$，且它等于$0$。

*3 推出 1.* $E = G \setminus (G \setminus E)$。集合 $G$是博雷尔集，因此可测，而 $G \setminus E$的外测度为 $0$，所以由 @prop:omeas-null-measurable可知它是可测的。因此 $E$是可测的。

*1 推出 4 和 5。* 如果 $E$是可测的，那么它的补集也是可测的。将 2 应用于 $\mathbb{R} \setminus E$：存在一个开集 $U \supseteq \mathbb{R} \setminus E$，使得 $m(U \setminus (\mathbb{R} \setminus E)) < \varepsilon$成立。那么 $F = \mathbb{R} \setminus U$是闭集，包含于 $E$，且满足 $E \setminus F = U \cap E = U \setminus (\mathbb{R} \setminus E)$。这就是 4。同样地，对补集应用 3 可得 5。

*5 推出 1。* 由$E = H \cup (E \setminus H)$可得一个博雷尔集，加上一个外测度为$0$的集合。而 4 推出 5，如同 2 推出 3。

*内正则性。* 设$E$可测且$t < m(E)$。集合$E \cap [-n, n]$递增到$E$，因此由测度从下方的连续性得$m(E \cap [-n, n]) > t$对某个$n$成立。集合$E' = E \cap [-n, n]$是可测的且测度有限，又由4可知存在闭集$F \subseteq E'$使得$m(E' \setminus F) < m(E') - t$，所以$m(F) > t$。集合$F$是闭且有界的，因此是紧集。
:::

第3和第5条陈述说明，一个勒贝格可测集与一个博雷尔集相差一个测度为$0$的集合。这正是@rem:omeas-l-not-all所承诺的。

::: corollary cor:omeas-borel-modulo-null
一个集合$E \subseteq \mathbb{R}$是勒贝格可测的，当且仅当$E = B \cup N$，其中$B$是博雷尔集，且$N$包含在一个测度为$0$的博雷尔集中。
:::

::: proof
如果$E$是可测的，取陈述 5 中的$B = H$，并取$N = E \setminus H$。根据陈述 3，$N$的外测度为$0$，故存在一个$G_\delta$集$G \supseteq N$满足$m(G) = 0$。反之也成立，因为$\mathcal{L}$包含所有博雷尔集以及零测集的子集。
:::

## 几乎是有限个区间的并

测度为有限的开集是可数个互不相交的开区间的并，且这些区间的长度之和的尾部很小。因此，测度为有限的集合几乎是有限个区间的并，这是 J. E. Littlewood 三个原则中的第一条。

::: example ex:omeas-fat-cantor-intervals
胖康托集$S$的测度为$\frac12$。第$S_k$阶段是$2^k$个闭区间的并，这些区间的总长度为$\frac12 + 2^{-k-1}$，且$S \subseteq S_k$。因此$m(S_k \triangle S) = m(S_k \setminus S) = 2^{-k-1}$，而$S$与$2^k$个区间的并相差不到$2^{-k-1}$。要使误差小于$0.001$，需要$k = 9$，即$512$个区间。
:::

一般形式为@exr:omeas-finite-union。在第八章中，同样的思想表明，阶梯函数在可积函数中是稠密的。

内正则性需要紧集，而不是开集：胖康托集$S$具有$m(S) = \frac12$，但它不包含任何区间，因此其中唯一的开集是空集。

::: check chk:omeas-regularity
1. 给出开集$U \supseteq [0, 1]$满足$m(U \setminus [0, 1]) < 0.01$，并给出紧集$K \subseteq (0, 1)$满足$m((0, 1) \setminus K) < 0.01$。
2. 设$E$为$[0, 1]$中的无理数集合。求闭集$F \subseteq E$满足$m(F) > 0.99$。
3. 在证明「1 推出 2」时，在哪里用到$m(E)$有限？
:::
