---
title: 度量外测度
---

从现在起，$(X, d)$是一个度量空间。非空集合$U \subseteq X$的集合直径为$\operatorname{diam} U = \sup\{ d(x, y) : x, y \in U \}$，且$\operatorname{diam} \varnothing = 0$。两个非空集合的距离为$\operatorname{dist}(A, B) = \inf\{ d(a, b) : a \in A, b \in B \}$，且$\operatorname{dist}(x, B) = \operatorname{dist}(\{x\}, B)$。

第3章分两步建立勒贝格测度：先在所有子集上定义外测度（@def:omeas-outer-measure），再做卡拉泰奥多里检验（@def:omeas-caratheodory）。我们对@sec:haus-thin中的和做同样的事。对度量空间中的集合而言，测度只有在其博雷尔集都通过此检验时才有用。下一个性质保证这一点。

::: definition def:haus-metric-outer (度量外测度)
度量空间$X$上的外测度$\mu^*$如果对所有满足$\operatorname{dist}(A, B) > 0$的非空$A, B \subseteq X$都有$\mu^*(A \cup B) = \mu^*(A) + \mu^*(B)$，就称为**度量外测度**。
:::

计数测度是一个度量外测度，因为它在所有不交集上可加。在至少有两个点的集合$X$上，对非空$E$令$\mu^*(E) = 1$，并令$\mu^*(\varnothing) = 0$。这是一个外测度，但不是度量外测度：两个点$a \ne b$给出$\mu^*(\{a, b\}) = 1 \ne 2$。对测试集$\{a, b\}$，没有集合$A$在满足$a \in A$且$b \notin A$时通过卡拉泰奥多里检验。所以只有$\varnothing$和$X$可测。

::: theorem thm:haus-metric-borel (卡拉泰奥多里)
设$\mu^*$是度量空间$X$上的度量外测度。则$X$的每个博雷尔集都是$\mu^*$-可测的，且$\mu^*$是博雷尔集上的测度。
:::

::: proof
由@thm:omeas-caratheodory可知，可测集构成一个σ-代数，而$\mu^*$是其上的一个测度。因此，只需证明每个闭集$A$都是可测的。如同@fig:omeas-split所述，取一个测试集$E$，满足$\mu^*(E) < \infty$。令$E_k = \{ x \in E : \operatorname{dist}(x, A) \ge 1/k \}$。它与$E \cap A$的距离至少为$1/k$，所以
$$ \mu^*(E \cap A) + \mu^*(E_k) = \mu^*\big( (E \cap A) \cup E_k \big) \le \mu^*(E) . $$
还需证明$\mu^*(E_k) \to \mu^*(E \setminus A)$。由于$A$是闭集，对$x \notin A$有$\operatorname{dist}(x, A) > 0$，所以$E \setminus A = E_k \cup \bigcup_{j \ge k} R_j$成立，其中$R_j = \{ x \in E \setminus A : \frac{1}{j+1} \le \operatorname{dist}(x, A) < \frac1j \}$。若$j \ge i + 2$，则$x \in R_i$且$y \in R_j$，于是$d(x, y) \ge \operatorname{dist}(x, A) - \operatorname{dist}(y, A) \ge \frac{1}{i+1} - \frac{1}{i+2} > 0$。因此，偶数下标的环彼此保持正距离，故$\sum_{i \le N} \mu^*(R_{2i}) = \mu^*(\bigcup_{i \le N} R_{2i}) \le \mu^*(E)$。奇数下标同理，故$\sum_j \mu^*(R_j) \le 2 \mu^*(E) < \infty$。然后$\mu^*(E \setminus A) \le \mu^*(E_k) + \sum_{j \ge k} \mu^*(R_j)$，而尾部趋于$0$。
:::

这就是@exr:omeas-metric-outer的证明，它只用了距离。@exr:haus-metric-converse证明了逆命题：如果所有闭集都可测，则$\mu^*$是度量外测度。

::: check chk:haus-metric-outer
1. 求单位正方形在$\mathbb{R}^2$中的直径，以及在$\mathbb{R}$中$[0, 1]$与$[2, 3]$之间的距离。
2. 集合$(0, 1)$和$(1, 2)$互不相交。@def:haus-metric-outer对它们有什么说法吗？
3. @thm:haus-metric-borel 的证明中何时使用了 $A$ 的封闭性？
:::
