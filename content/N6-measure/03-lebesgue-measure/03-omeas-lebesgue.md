---
title: 直线上的勒贝格测度
---

我们把卡拉泰奥多里定理用于区间外测度，并证明可测集包含第2章的博雷尔集。

::: definition def:omeas-lebesgue-measure (勒贝格测度)
如果集合$E \subseteq \mathbb{R}$对勒贝格外测度$m^*$是卡拉泰奥多里可测的，就称它是**勒贝格可测的**。我们用$\mathcal{L}$表示全体勒贝格可测集。$m^*$限制在$\mathcal{L}$上得到的$m$称为**勒贝格测度**。
:::

由@thm:omeas-caratheodory，$\mathcal{L}$是一个$\sigma$-代数，且$m$是它上面的完备测度。由@prop:omeas-null-measurable，外测度为$0$的集合都在$\mathcal{L}$中，所以由@prop:omeas-countable-null，每个可数集也都在其中。问题是，区间是否属于$\mathcal{L}$。

## 半直线通过检验

证明按@fig:omeas-split右图所示，将覆盖中的每个区间切开。

::: lemma lem:omeas-half-line
对每个$a \in \mathbb{R}$，半直线$(a, \infty)$都是勒贝格可测的。
:::

::: proof
设$A = (a, \infty)$，设$E$为测试集，且$m^*(E) < \infty$。由@eq:omeas-caratheodory-half，我们须证明$m^*(E \cap A) + m^*(E \setminus A) \le m^*(E)$。固定$\varepsilon > 0$，取$E$的一个覆盖，由开区间$I_k$构成，且$\sum_k \ell(I_k) \le m^*(E) + \varepsilon$。

将每个$I_k$在$a$处切开：$I_k' = I_k \cap (a, \infty)$和$I_k'' = I_k \cap (-\infty, a]$。二者都是区间（可能为空），且$\ell(I_k) = \ell(I_k') + \ell(I_k'')$。$I_k'$覆盖$E \cap A$，$I_k''$覆盖$E \setminus A$。它们不必是开区间，但由@thm:omeas-interval，对每个区间都有$m^*(I) = \ell(I)$，所以由次可加性得
$$ m^*(E \cap A) + m^*(E \setminus A) \le \sum_k \ell(I_k') + \sum_k \ell(I_k'') = \sum_k \ell(I_k) \le m^*(E) + \varepsilon. $$
令$\varepsilon \to 0$。
:::

::: proposition prop:omeas-borel-measurable
$\mathbb{R}$的每个博雷尔子集都是勒贝格可测的，且对每个区间$I$都有$m(I) = \ell(I)$。
:::

::: proof
$\mathcal{L}$是一个$\sigma$-代数，由@lem:omeas-half-line可知它包含每个半直线$(a, \infty)$。因此它包含补集$(-\infty, a]$、区间$(a, b] = (a, \infty) \cap (-\infty, b]$和开区间$(a, b) = \bigcup_{n} (a, b - \frac1n]$。每个开集$U \subseteq \mathbb{R}$都是可数多个开区间的并：每个$x \in U$都落在某个端点为有理数、且包含在$U$内的区间中，而这样的区间只有可数多个。所以$\mathcal{L}$包含每个开集，因而也包含它们生成的$\sigma$-代数，即博雷尔$\sigma$-代数。区间的测度由@thm:omeas-interval给出，为$m(I) = m^*(I) = \ell(I)$。
:::

这是第一章问题解答的一半：许多集合都有长度，但并非所有集合都有。它是唯一这样的测度，这一点见@sec:omeas-extension。

::: example ex:omeas-first-measures
1. $m(\mathbb{Q} \cap [0, 1]) = 0$，所以$[0, 1]$中的无理数测度为$m([0, 1]) - 0 = 1$。
2. 开集$U \subseteq \mathbb{R}$是它各连通分支的并，这些分支是互不相交的开区间，至多可数多个。因此$m(U)$是它们长度之和。例如$m\big(\bigcup_{n \ge 1} (n, n + 2^{-n})\big) = \sum_n 2^{-n} = 1$。
3. 令$r_1, r_2, \dots$按@fig:omeas-rationals所示列出$[0, 1]$中的有理数，令$U$为以$r_n$为中心、长度为$\varepsilon 2^{-n}$的开区间的并。则$U$是$[0, 1]$中的开稠密集，但$m(U) \le \varepsilon$。它的补集$[0, 1] \setminus U$是闭集，不含任何有理数，因而不含任何区间，且测度至少为$1 - \varepsilon$。
:::

一个稠密的开集可以很小，一个没有内点的集合也可以很大。

## 平移与伸缩变换

外测度的等式@eq:omeas-translate也适用于可测集。

::: proposition prop:omeas-translate-line
如果$E \in \mathcal{L}$、$x \in \mathbb{R}$且$r \ne 0$，那么$E + x$和$rE$都在$\mathcal{L}$中，且$m(E + x) = m(E)$、$m(rE) = |r| \, m(E)$。
:::

::: proof
设$\phi(y) = ry + x$。由@eq:omeas-translate，它是$\mathbb{R}$上的双射，且对每个集合$S$都有$m^*(\phi(S)) = |r| \, m^*(S)$。设$F$为测试集。则$F = \phi(S)$，且$S = \phi^{-1}(F)$，而$\phi$把$S \cap E$映到$F \cap \phi(E)$上，把$S \setminus E$映到$F \setminus \phi(E)$上。所以
$$ m^*(F \cap \phi(E)) + m^*(F \setminus \phi(E)) = |r| \big( m^*(S \cap E) + m^*(S \setminus E) \big) = |r| \, m^*(S) = m^*(F). $$
所以$\phi(E)$通过了检验。
:::

## 康托集

N3中的康托尔集（@def:cpt-cantor-set）是@fig:omeas-cantor中集合$C_n$的交。每个$C_n$是$2^n$个长度为$3^{-n}$的闭区间的并，$C_{n+1}$由$C_n$去掉每个区间的开中间三分之一得到。

::: figure fig:omeas-cantor {fig=n6-omeas-cantor width=0.9}
康托尔集的各阶段$C_0, \dots, C_4$。第$n$行中的虚线段是第$n$阶段去掉的$2^{n-1}$个开中间三分之一，总长为$2^{n-1}/3^n$。在右侧，这些长度加起来为$1$。
:::

::: proposition prop:omeas-cantor
康托尔集$C$是紧集，其点数与$\mathbb{R}$一样多，且$m(C) = 0$。$C$的每个子集都勒贝格可测，测度为$0$。
:::

::: proof
由@thm:cpt-cantor-set，$C$是紧集，且其点数与$\mathbb{R}$一样多。它是闭集，所以是博雷尔集，从而可测。对每个$n$，$C \subseteq C_n$且$m(C_n) = 2^n 3^{-n} = (2/3)^n$，所以对每个$n$都有$m(C) \le (2/3)^n$，且$m(C) = 0$。$C$的子集外测度为$0$，所以由@prop:omeas-null-measurable它们可测。
:::

所以测度为$0$的集合不必是可数的。$C$的所有子集都在$\mathcal{L}$中，所以$\mathcal{L}$的元素数与$\mathbb{R}$的全部子集组成的族一样多，而博雷尔集只与实数一样多。因此$C$的大多数子集不是博雷尔集；@exr:omeas-non-borel构造了这样一个例子。

N3中的胖康托尔集$S$（@prop:leb-fat-cantor）在第$k$阶段从$2^{k-1}$个区间中的每一个只去掉一个长为$4^{-k}$的中间区间。去掉的长度之和为$\sum_k 2^{k-1} 4^{-k} = \frac12$，所以$m(S) = \frac12$。集合$S$是闭集，不含任何区间，但有正测度。

::: remark rem:omeas-l-not-all
并非每一个集合都是勒贝格可测的：一个维塔利集是不可测的（@rem:omeas-vitali-fails）。因此存在严格的包含关系。
$$ \mathcal{B}(\mathbb{R}) \subsetneq \mathcal{L} \subsetneq \mathcal{P}(\mathbb{R}). $$
事实上，每个勒贝格可测集都与一个博雷尔集相差一个博雷尔集的子集，该博雷尔集的测度为$0$，所以$\mathcal{L}$是博雷尔$\sigma$-代数在$m$下的完备化。我们将在@sec:omeas-regularity中证明这一点。
:::

::: check chk:omeas-lebesgue
1. 求 $m\big(\bigcup_{n \ge 1} [n, n + \frac{1}{n^2}]\big)$。
2. $[0, 1]$中那些小数展开只用到数字$0$和$9$的数构成的集合是可数的吗？它的测度是多少？
3. 在证明@lem:omeas-half-line时，为何对非开区间需要@thm:omeas-interval？
:::
