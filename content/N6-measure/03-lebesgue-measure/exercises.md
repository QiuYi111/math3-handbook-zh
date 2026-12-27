---
title: 练习
---

::: exercise exr:omeas-rationals-cover {level=1}
设$q_1, q_2, \dots$列出$[0, 1]$中的所有有理数。

1. 用总长度不超过$0.01$的区间覆盖前十个有理数，并说明如何继续，使所有区间的总长度始终不超过$0.01$。
2. 证明$[0, 1]$中的无理数具有外测度$1$。
:::

::: exercise exr:omeas-floor {level=1}
设$F(x) = \lfloor x \rfloor$。求$\mu_F((0, \frac52])$、$\mu_F([0, 1))$和$\mu_F(\{3\})$。证明：对每个博雷尔集$B$，$\mu_F(B)$等于$B$中整数的个数。
:::

::: exercise exr:omeas-simple-outer {level=2}
设$X = \{1, 2, 3\}$。对下面的每个集合函数，检验它是否为外测度，并求出它的所有卡拉泰奥多里可测集。

1. $\mu^*(\emptyset) = 0$，且对$E \ne \emptyset$有$\mu^*(E) = 1$。
2. $\mu^*(\emptyset) = 0$；若$E$有一个或两个元素，则$\mu^*(E) = 1$；且$\mu^*(X) = 2$。
3. 若$1 \in E$，则$\mu^*(E) = 1$；否则$\mu^*(E) = 0$。
:::

::: exercise exr:omeas-stieltjes-points {level=2}
设$F$递增且右连续，记$F(a-)$为当$x$递增到$a$时$F(x)$的极限。

1. 证明 $\mu_F(\{a\}) = F(a) - F(a-)$、$\mu_F((a, b)) = F(b-) - F(a)$ 和 $\mu_F([a, b]) = F(b) - F(a-)$。
2. 证明：$\mu_F$没有原子，当且仅当$F$连续。
3. 证明$\mu_F$至多有可数个原子。
:::

::: exercise exr:omeas-left-continuous {level=2}
令$F(x) = 0$（其中$x \le 0$），令$F(x) = 1$（其中$x > 0$）。这个$F$递增，但不右连续。按@def:omeas-stieltjes中的方式在区间上定义$\mu_0((a, b]) = F(b) - F(a)$。

1. 把$(0, 1]$写成互不相交的区间$(a_j, b_j]$的并，使得$\sum_j \mu_0((a_j, b_j]) \ne \mu_0((0, 1])$。所以$\mu_0$不是预测度。
2. 设$\tilde F$是右连续函数，且在$0$处之外都等于$F$。测度$\mu_{\tilde F}$是什么？
:::

::: exercise exr:omeas-finite-union {level=2}
设$E \subseteq \mathbb{R}$勒贝格可测，且$m(E) < \infty$，并设$\varepsilon > 0$。证明存在有限个开区间的并$J$，使得$m(E \triangle J) < \varepsilon$。利用@thm:omeas-regularity以及$\mathbb{R}$的开子集是可数个互不相交开区间的并这一事实。
:::

::: exercise exr:omeas-quantile-examples {level=2}
求@prop:omeas-quantile的分位数函数$G$，并对每种情况选一个集合$B$检验@eq:omeas-quantile。

1. $F$是一枚公平骰子的分布函数，在$1, 2, \dots, 6$处各有大小为$\frac16$的跳跃。
2. $F$是$[0, 1]$上的康托函数，当$x < 0$时$F = 0$，当$x > 1$时$F = 1$。求$G(\frac12)$和$G(\frac14)$，并证明对每个$u \in (0, 1)$都有$G(u)$属于康托集。
:::

::: exercise exr:omeas-dyadic-counts {level=2 compute=true}
设$A_k(K)$为集合$K \subseteq \mathbb{R}^2$的外二进面积，如@alg:omeas-dyadic所示。

1. 证明对每个紧集$K$都有$A_k(K) \to m(K)$。与@prop:omeas-jordan比较，后者还需要内层计数。
2. 对单位圆盘运行`DyadicCounts`，起点为`examples/N6/outer`。当$k$为何值时，外层面积与内层面积之差首次降到$0.01$以下？
3. 对$S \times [0, 1]$中的胖康托带状区域@sec:omeas-rn运行该程序，取$k \le 10$。当$k$增加$2$时，误差$A_k - \frac12$如何变化？与圆盘比较。
:::

::: exercise exr:omeas-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，`volume`是`ℝ`上的勒贝格测度。证明：

1. `volume (Set.Icc (1 : ℝ) 3) = 2`;
2. 对每个`a : ℝ`都有`volume ({a} : Set ℝ) = 0`。
3. `volume (Set.Ioc (0 : ℝ) 1 ∪ Set.Ioc 2 4) = 3`.

使用`Real.volume_Icc`、`Real.volume_Ioc`、`MeasureTheory.measure_singleton`和`MeasureTheory.measure_union`。
:::

::: exercise exr:omeas-lebesgue-original {level=3}
设$A \subseteq [a, b]$。证明$A$是勒贝格可测的，当且仅当@eq:omeas-lebesgue-original成立。对较难的方向，取$[a, b]$内的博雷尔集$G \supseteq A$和$H \supseteq [a, b] \setminus A$，满足$m(G) = m^*(A)$和$m(H) = m^*([a, b] \setminus A)$，并考察$G \cap H$。
:::

::: exercise exr:omeas-completion {level=3}
设$\mu_0$是$X$的子集构成的代数$\mathcal{A}$上的$\sigma$-有限预测度，$\mu^*$是它的外测度@eq:omeas-induced-outer，$\mu$是@thm:omeas-extension在$\mathcal{M}_{\mu^*}$上的测度。

1. 设$E \in \mathcal{M}_{\mu^*}$，且$\mu(E) < \infty$。证明存在$B \in \sigma(\mathcal{A})$，使得$E \subseteq B$且$\mu(B \setminus E) = 0$。
2. 证明每一个$E \in \mathcal{M}_{\mu^*}$都具有形式$B \setminus N$，其中$B \in \sigma(\mathcal{A})$和$N$是集合$Z \in \sigma(\mathcal{A})$的一个子集，且$\mu(Z) = 0$。
3. 这对$\mathcal{L}$和博雷尔集意味着什么？
:::

::: exercise exr:omeas-non-borel {level=3}
设$c$为康托函数，$\varphi(x) = x + c(x)$为$x \in [0, 1]$。

1. 证明$\varphi$是将$[0, 1]$连续、严格递增地映射到$[0, 2]$的映射，并且对于康托集$C$有$m(\varphi(C)) = 1$。
2. 证明：若集合$P$满足$m^*(P) > 0$，则它包含一个勒贝格不可测的集合。利用一个维塔利集$V$以及集合$P \cap (V + q)$。
3. 设$W \subseteq \varphi(C)$不可测，且$A = \varphi^{-1}(W)$。证明$A$是勒贝格可测的，但不是博雷尔集。
:::

::: exercise exr:omeas-steinhaus {level=3}
设$E \subseteq \mathbb{R}$为勒贝格可测集，且$m(E) > 0$成立。证明集合$E - E = \{ x - y : x, y \in E \}$包含一个区间$(-\delta, \delta)$。先从一个紧致集$K \subseteq E$和一个开集$U \supseteq K$出发，它们满足$0 < m(K)$和$m(U) < 2 m(K)$。
:::

::: exercise exr:omeas-metric-outer {level=4}
外测度$\mu^*$在$\mathbb{R}^n$上称为*度量外测度*，如果只要$A$与$B$之间的距离为正，就有$\mu^*(A \cup B) = \mu^*(A) + \mu^*(B)$成立。证明：对度量外测度而言，每个闭集、从而每个博雷尔集都是卡拉泰奥多里可测的。设$F$为闭集、$E$为测试集，使用集合$R_j = \{ x \in E \setminus F : \frac{1}{j+1} \le d(x, F) < \frac1j \}$。
:::

::: exercise exr:omeas-caratheodory-linear {level=4}
对于$E \subseteq \mathbb{R}^2$和$\delta > 0$，设$\Lambda_\delta(E)$为$\sum_j \operatorname{diam} U_j$在$E$的所有可数覆盖中的下确界，这些覆盖由直径小于$\delta$的集合$U_j$组成；并设$\Lambda(E) = \lim_{\delta \to 0} \Lambda_\delta(E)$。这是卡拉泰奥多里 [@caratheodory1914] 的线性测度。

1. 证明$\Lambda$是度量外测度，因此由@exr:omeas-metric-outer可知，它的可测集包含所有博雷尔集。
2. 证明线段$[0, 1] \times \{0\}$的$\Lambda$等于$1$。
3. 证明单位正方形的$\Lambda$等于$\infty$。
:::
