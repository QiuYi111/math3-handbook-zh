---
title: R^m 中的紧集和序列空间中的紧集
---

@sec:cpt-equivalence的主要定理将紧性问题转化为两个问题：集合是否完备，以及是否完全有界？在$\mathbb{R}^m$中，这两个问题都有简单的答案。在$\ell^2$中，第二个问题才是难点，其答案取决于序列的尾部。

## 海涅-博雷尔定理

::: theorem thm:cpt-heine-borel (海涅-博雷尔定理)
$\mathbb{R}^m$的子集，在度量$d_1$、$d_2$或$d_\infty$中任选一个时，是紧的当且仅当它是闭的有界的。
:::

::: proof
由@prop:cpt-closed-bounded，紧集是闭的有界的。反之，设$K$闭且有界。空间$\mathbb{R}^m$完备（@prop:cmpl-rm-complete），所以由@thm:cmpl-closed-subspace，$K$完备。由@prop:cpt-rm-totally-bounded，它完全有界。由@thm:cpt-sequential-equivalence，它是紧的。
:::

::: lean thm:cpt-heine-borel
:::

这个证明通过序列进行，因为主定理也是。原始证明只处理覆盖，用二分法。下面就给出这样的证明。除了在康托尔交集定理内部，它不使用序列。

::: proof (第二种证明：二分法)
由@prop:cpt-closed-subset，只需证明立方体$Q_0 = [-R, R]^m$是紧的，因为每个有界闭集都落在这样一个立方体中。这三个度量有相同的开集，因而有相同的开覆盖，所以我们可以使用$d_\infty$。对它而言，立方体的直径就是它的边长。设$\mathcal{U}$是$Q_0$的一个开覆盖，并假设没有有限子族覆盖$Q_0$。

把$Q_0$的每条边二等分。这把$Q_0$分成$2^m$个边长为$R$的闭立方体。若每个都有有限子覆盖，合起来就得到$Q_0$的有限子覆盖。所以其中某个立方体$Q_1$没有有限子覆盖。如此重复，得到闭立方体串$Q_0 \supseteq Q_1 \supseteq Q_2 \supseteq \cdots$，其中$Q_k$的边长为$2R/2^k$，且没有有限子覆盖（@fig:cpt-bisection）。

由@thm:cmpl-cantor-intersection可知，这些立方体有一个公共点$x$。$\mathcal{U}$中的某个成员$U$包含$x$，且某个球$B(x, r)$包含于$U$中。选取$k$，使$2R/2^k < r$成立。每个点$y \in Q_k$都满足$d_\infty(y, x) \le 2R/2^k < r$，因为这两个点都位于$Q_k$中。因此$Q_k \subseteq U$，而$U$这一个集合是$Q_k$的一个有限子覆盖。这与$Q_k$的选取矛盾。
:::

::: figure fig:cpt-bisection {fig=n3-cpt-bisection width=0.75}
第二个证明中的二分法，以$m = 2$为例。正方形$Q_0$被分成四个正方形，其中$Q_1$是一个没有有限子覆盖的正方形。它再被分割，如此继续。阴影正方形逐渐缩小到一个点$x$，而覆盖中包含$x$的开集，会包含整个正方形$Q_k$。
:::

该定理使许多集合同时成为紧集。在$\mathbb{R}^m$中，闭球、球面、闭立方体以及它们的有限并集都是紧集。集合$\{ (x, y) : x^2 + y^4 \le 1 \}$也是紧集：它是闭集，因为其中的条件是连续函数之间的非严格不等式；它也是有界的，因为它位于正方形$[-1, 1]^2$内。集合$\{ (x, y) : xy = 1 \}$是闭集但无界，所以不是紧集。

## 闭且有界的集合不一定紧

在数列和函数构成的空间中，闭且有界不再足够。

::: proposition prop:cpt-l2-ball ($\ell^2$的闭单位球不是紧致的)
闭单位球$\{ x \in \ell^2 : d_2(x, 0) \le 1 \}$是闭集，也是有界的，但不是紧集。
:::

::: proof
它是一个闭球，所以是闭集，并且是有界的。由@ex:cpt-l2-ball-not-tb可知它不是完全有界的，所以由@thm:cpt-sequential-equivalence可知它不是紧集。直接来看，其中的单位向量序列$(e^{(n)})$没有收敛的子列。
:::

同样的结论适用于$\ell^1$和$\ell^\infty$的闭单位球（用单位向量说明），也适用于$C[0, 1]$的闭单位球（取一致距离，用@sec:cpt-sequential中的帐篷函数说明）。$\ell^1$的闭单位球是@exr:cpt-l1-ball的研究对象。第7章证明这不是偶然的：在赋范空间中，闭单位球是紧集，当且仅当该空间是有限维的。

## 希尔伯特立方体

在$\ell^2$中存在紧集，但它们在远处必须很“细”。标准例子中，第$n$项在一个区间内变化，这个区间的长度随$n$增大而缩小。

::: definition def:cpt-hilbert-cube (希尔伯特立方体)
**希尔伯特立方体**是集合
$$ H = \{ x \in \ell^2 : 0 \le x_n \le 1/n \text{ for each } n \ge 1 \} $$
度量为$\ell^2$中的$d_2$。
:::

::: lean def:cpt-hilbert-cube
:::

每一项都满足$0 \le x_n \le 1/n$的序列位于$\ell^2$中，因为$\sum 1/n^2$收敛。所以$H$是各区间$[0, 1/n]$的乘积，放在$\ell^2$内（@fig:cpt-hilbert-cube）。

::: figure fig:cpt-hilbert-cube {fig=n3-cpt-hilbert-cube width=1}
希尔伯特立方体的一个点$x$。灰色条带是区间$[0, 1/n]$（其中$n = 1, \dots, 14$），彩色圆点表示各项$x_n$，每个条带中有一个圆点。条带逐渐变窄，所以对立方体中的每个点，远处的项都很小。
:::

::: proposition prop:cpt-hilbert-cube (希尔伯特立方体是紧致的)
希尔伯特立方体$H$是$\ell^2$中的紧集。
:::

::: proof
集合$H$在$\ell^2$中是闭集。若$x^{(k)} \in H$且$x^{(k)} \to x$在$\ell^2$中，则$|x^{(k)}_n - x_n| \le d_2(x^{(k)}, x)$，所以每一项都收敛。取极限后不等式$0 \le x^{(k)}_n \le 1/n$仍成立，所以$x \in H$。空间$\ell^2$是完备的（@prop:cmpl-l2-complete），因此由@cor:cpt-closed-totally-bounded可知，只需证明$H$是完全有界的。

设$\varepsilon > 0$。选取$N$，使$\sum_{n > N} 1/n^2 < \varepsilon^2 / 4$，这是可能的，因为该级数收敛。对$x \in H$，令$P(x) = (x_1, \dots, x_N, 0, 0, \dots)$。于是
$$ d_2(x, P(x))^2 = \sum_{n > N} x_n^2 \le \sum_{n > N} \frac{1}{n^2} < \frac{\varepsilon^2}{4} . $$
在第$N$项之后全为零的序列，构成$\mathbb{R}^N$的一个副本，度量为$d_2$。在其中，集合$P(H)$有界，因此由@prop:cpt-rm-totally-bounded可知，它有一个有限$(\varepsilon/2)$网$G$。对$x \in H$，选取$g \in G$，使$d_2(P(x), g) < \varepsilon/2$。于是$d_2(x, g) \le d_2(x, P(x)) + d_2(P(x), g) < \varepsilon$。所以$G$是$H$的一个有限$\varepsilon$网。
:::

证明只用到一点：对$x \in H$中所有点同时成立时，尾部$\sum_{n > N} x_n^2$很小。@exr:cpt-l2-tails表明，这一条件连同闭性和有界性，刻画了$\ell^2$中的紧集。由所有满足$0 \le x_n \le 1$的序列构成的立方体不在$\ell^2$中。满足$0 \le x_n \le 1$的$x \in \ell^2$构成的集合在其中，它包含单位向量，但不是紧集。

::: check chk:cpt-heine-borel
1. 下列哪些集合是紧集：$\mathbb{R}^5$中的闭单位球（度量为$d_1$），集合$\{ x \in \mathbb{R}^2 : 1 \le d_2(x, 0) < 2 \}$，以及图像$\{ (x, \sin(1/x)) : 0 < x \le 1 \}$？
2. 证明集合$\{ x \in \ell^2 : |x_n| \le 2^{-n} \text{ for each } n \}$是紧集。
3. 在@thm:cpt-heine-borel的第二个证明中，哪里用到了立方体$Q_k$是闭集这一性质？
:::

## R^n 中的紧集再论 {#sec:cpt-link-n2 link=N2}

N2第2章用序列（@def:compact-rn）定义了$\mathbb{R}^n$中的紧集，即序列紧集。该章证明了这类集合正是闭有界集（@thm:heine-borel），依据是$\mathbb{R}^n$中的Bolzano–Weierstrass定理（@thm:bolzano-weierstrass-rn）。该处还有一条注记（@rem:top-open-covers）用开覆盖描述紧性，@exr:top-lebesgue-number证明了$\mathbb{R}^n$中的Lebesgue数引理，并由它推出有限子覆盖。

本章把这些结果放到每个度量空间中。由@thm:cpt-sequential-equivalence可知，N2中的序列定义和这里用覆盖给出的定义，在每个度量空间中一致。序列紧集是紧集的证明，就是@exr:top-lebesgue-number中的论证，只是用有限$\delta$网代替$\mathbb{R}^n$中的立方体。不能照搬的是从有界推出紧的那一步。在$\mathbb{R}^n$中，有界集是完全有界的；而在$\ell^2$、$\ell^\infty$和$C[0, 1]$中，有界集不一定完全有界。所以这些空间里，闭且有界要换成闭且完全有界；对于序列的集合，则要换成闭、有界且尾部一致地小。
