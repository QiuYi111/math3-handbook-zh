---
title: 豪斯多夫测度
---

设$\delta > 0$。集合$E \subseteq X$的一个 δ-覆盖是有限或可数的集合族$U_j$，满足$E \subseteq \bigcup_j U_j$，且对每个$j$有$\operatorname{diam} U_j \le \delta$。

::: definition def:haus-measure (豪斯多夫测度)
设 $s \ge 0$ 和 $E \subseteq X$。对于 $\delta > 0$，设
$$ \mathcal{H}^s_\delta(E) = \inf \Big\{ \sum_j (\operatorname{diam} U_j)^s : \{U_j\} \text{ a } \delta\text{-cover of } E \Big\} , $$
其中只计入非空的$U_j$，对非空$U$有$(\operatorname{diam} U)^0 = 1$，且有$\inf \varnothing = \infty$。$E$的$s$维**豪斯多夫测度**为
$$ \mathcal{H}^s(E) = \lim_{\delta \to 0} \mathcal{H}^s_\delta(E) = \sup_{\delta > 0} \mathcal{H}^s_\delta(E) . $$
:::

更小的$\delta$允许的覆盖更少，所以$\mathcal{H}^s_\delta(E)$随$\delta$减小而增大，且极限在$[0, \infty]$中存在。与@falconer2014和 Mathlib 一样，我们不在和式前加常数。有些书会乘一个常数，使得$\mathcal{H}^n$是$\mathbb{R}^n$上的勒贝格测度。@prop:haus-lebesgue-line给出了这个常数的界；其确切值需要等直径不等式，我们只陈述而不证明。

为何$\delta$必须趋近于$0$？一个大的集合可以穿过曲线的弯曲部分，如@fig:haus-delta所示。小的集合必须遵循每一个弯曲，因此总和会趋向于长度。

::: figure fig:haus-delta {fig=n6-haus-delta width=0.95}
$g(x) = 0.25 \sin 3x + 0.08 \sin 11x$的图形在$[0, 3]$上，长度约为$3.737$。左图：将曲线切成若干段，每段直径不超过$\delta = 0.5$，从左到右排列，每段尽可能长。右图：此类分段的直径之和随$\delta$变化，从$\delta = 1$到$\delta = 0.01$。这是曲线$\mathcal{H}^1_\delta$的一个上界。它从$3.04$上升至$3.736$，接近长度（虚线）。
:::

::: theorem thm:haus-properties (豪斯多夫测度是博雷尔测度)
设$X$为一个度量空间，$s \ge 0$。

1. 对于每一个 $\delta > 0$，$\mathcal{H}^s_\delta$ 是 $X$ 上的外测度，$\mathcal{H}^s$ 也是。
2. $\mathcal{H}^s$是度量外测度。所以它是$X$的博雷尔集上的测度。
3. 如果只允许闭集$U_j$，$\mathcal{H}^s_\delta$和$\mathcal{H}^s$的值不变。
:::

::: proof
(1) 空族覆盖$\varnothing$，而$B$的覆盖也覆盖每个$A \subseteq B$。设$E = \bigcup_i E_i$和$\varepsilon > 0$。对每个$E_i$取一个 δ-覆盖，其和不大于$\mathcal{H}^s_\delta(E_i) + \varepsilon 2^{-i}$。合起来它们构成$E$的 δ-覆盖，所以$\mathcal{H}^s_\delta(E) \le \sum_i \mathcal{H}^s_\delta(E_i) + \varepsilon \le \sum_i \mathcal{H}^s(E_i) + \varepsilon$。令$\varepsilon \to 0$，然后$\delta \to 0$。

(2) 设 $\operatorname{dist}(A, B) > \delta$。直径至多为 $\delta$的集合不能同时包含 $A$ 和 $B$。因此，$A \cup B$的每一个δ-覆盖可分解为 $A$ 的一个δ-覆盖和 $B$ 的一个δ-覆盖，并且 $\mathcal{H}^s_\delta(A \cup B) \ge \mathcal{H}^s_\delta(A) + \mathcal{H}^s_\delta(B)$。设 $\delta \to 0$，并使用 @thm:haus-metric-borel。

(3) 集合的闭包$\overline{U}$与集合$U$的直径相同。
:::

对于平面上的$s = 1$，$\mathcal{H}^1$是@exr:omeas-caratheodory-linear的线长度量。外测度$\mathcal{H}^s_\delta$在相距较远的集合上不一定可加（@exr:haus-delta-not-metric），因此 (2) 中需要取极限。

::: proposition prop:haus-counting
$\mathcal{H}^0(E)$是$E$的点的数量，如果$E$是有限的，且为$\infty$，如果$E$是无限的。
:::

::: proof
$\mathcal{H}^0_\delta(E)$是覆盖$E$的、直径至多为$\delta$的集合的最少个数。若$E$有$k$个点，且$\delta$小于其中任意两点间的最小距离，则每个这样的集合至多包含一个点。因此$\mathcal{H}^0_\delta(E) = k$，且以这$k$个点为覆盖。一个无限的$E$含有由$k$个点组成的子集，这对每个$k$都成立，因此对每个$k$都有$\mathcal{H}^0(E) \ge k$。
:::

从$E \subseteq X$到度量空间$Y$的映射$f$若对所有$x, y \in E$满足$d(f(x), f(y)) \le L \, d(x, y)$，则称它是利普希茨常数为$L > 0$的利普希茨映射。若$d(f(x), f(y)) = d(x, y)$，则它是等距映射；若$d(f(x), f(y)) = r \, d(x, y)$，则它是相似比为$r > 0$的相似映射。

::: proposition prop:haus-lipschitz
设$f : E \to Y$是利普希茨常数为$L$的利普希茨映射，且$s \ge 0$。则$\mathcal{H}^s(f(E)) \le L^s \, \mathcal{H}^s(E)$。若$f$是等距映射，则$\mathcal{H}^s(f(E)) = \mathcal{H}^s(E)$。
:::

::: proof
若$\{U_j\}$是$E$的 δ-覆盖，则集合$f(U_j \cap E)$构成$f(E)$的一个$L\delta$-覆盖，且$\operatorname{diam} f(U_j \cap E) \le L \operatorname{diam} U_j$。因此$\mathcal{H}^s_{L\delta}(f(E)) \le L^s \sum_j (\operatorname{diam} U_j)^s$，所以$\mathcal{H}^s_{L\delta}(f(E)) \le L^s \mathcal{H}^s_\delta(E)$。令$\delta \to 0$。等距映射有逆映射$f(E) \to E$，它也是等距映射，由此得到另一个不等式。
:::

::: proposition prop:haus-scaling
若$f : E \to Y$是相似比为$r$的相似映射，则$\mathcal{H}^s(f(E)) = r^s \, \mathcal{H}^s(E)$。特别地，对$E \subseteq \mathbb{R}^n$、$r > 0$和$x \in \mathbb{R}^n$，有$\mathcal{H}^s(rE + x) = r^s \, \mathcal{H}^s(E)$。
:::

::: proof
用@prop:haus-lipschitz表示$f$与$L = r$的组合，以及其反函数与$L = 1/r$的组合。
:::

现在我们将$\mathcal{H}^n$与勒贝格测度$m_n$进行比较。设$\alpha_n = \pi^{n/2}/\Gamma(\frac n2 + 1)$为$\mathbb{R}^n$中单位球的体积（$\Gamma$是欧拉伽马函数），因此有$\alpha_1 = 2$和$\alpha_2 = \pi$。

::: proposition prop:haus-lebesgue-line
1. 在$\mathbb{R}$上，对每个集合$E$都有$\mathcal{H}^1(E) = m^*(E)$。
2. 在$\mathbb{R}^n$上，赋予欧几里得距离，则$\mathcal{H}^n = \kappa_n m_n$对博雷尔集成立，其中$\kappa_n = \mathcal{H}^n((0, 1]^n)$是满足$1 \le \kappa_n \le n^{n/2}$的常数。
:::

::: proof
(1) 集合$U \subseteq \mathbb{R}$位于长度为$\operatorname{diam} U$的区间内，因此$m^*(U) \le \operatorname{diam} U$。对$E$的每个 δ-覆盖，都有$m^*(E) \le \sum_j m^*(U_j) \le \sum_j \operatorname{diam} U_j$，所以$m^*(E) \le \mathcal{H}^1_\delta(E)$。反之，取覆盖$E$的开区间$I_k$，使$\sum_k \ell(I_k) \le m^*(E) + \varepsilon$（@eq:omeas-outer）。将每个$I_k$切成有限个长度不超过$\delta$的区间。这些区间构成一个 δ-覆盖，且和不变，因此$\mathcal{H}^1_\delta(E) \le m^*(E) + \varepsilon$。

(2) 平移是等距映射，因此由@thm:haus-properties和@prop:haus-lipschitz，$\mathcal{H}^n$是平移不变的博雷尔测度。设$Q = (0, 1]^n$。将$Q$分割成$k^n$个边长为$1/k$、直径为$\sqrt n/k$的小立方体。由此得$\mathcal{H}^n_{\sqrt n/k}(Q) \le k^n (\sqrt n/k)^n = n^{n/2}$，所以$\kappa_n \le n^{n/2}$。直径为$d$的集合$U$包含在一个边长为$d$的闭立方体中，所以$m_n^*(U) \le d^n$。对$Q$的每个覆盖$1 = m_n(Q) \le \sum_j (\operatorname{diam} U_j)^n$，有$\kappa_n \ge 1$。现在由@thm:omeas-translation-unique得出$\mathcal{H}^n = \kappa_n m_n$。
:::

精确常数是$\kappa_n = 2^n/\alpha_n$，因此$\kappa_1 = 1$和$\kappa_2 = 4/\pi \approx 1.273$。我们不加证明地陈述这一结论。其中一半来自等直径不等式，这个不等式我们也只陈述而不证明[@mattila1995，第4章]：Borel 集$U \subseteq \mathbb{R}^n$满足$m_n(U) \le \alpha_n (\operatorname{diam} U/2)^n$，即与它同直径的球的体积。对由闭集$U_j$构成的覆盖，该不等式给出$\sum_j (\operatorname{diam} U_j)^n \ge \frac{2^n}{\alpha_n} \sum_j m_n(U_j)$，所以$\kappa_n \ge 2^n/\alpha_n$。另一半需要用到第10章所证明的那类覆盖定理。想要在$\mathbb{R}^n$上得到$\mathcal{H}^n = m_n$的书会把@def:haus-measure乘以$\alpha_n/2^n$，[@mattila1995] 就是这样做的。

这个常数取决于所选的距离。在$\mathbb{R}^n$上取$d_\infty(x, y) = \max_i |x_i - y_i|$时，直径为$t$的集合仍包含在边长为$t$的立方体中，而边长为$1/k$的立方体直径为$1/k$。于是 (2) 的证明给出$1 \le \kappa_n \le 1$，所以$\mathcal{H}^n = m_n$恰好成立。这正是 Mathlib 所证明的情形（见注释）。

::: example ex:haus-segment
线段$S$长为$\ell$，位于$\mathbb{R}^n$中，是$[0, \ell]$在等距变换下的像。由@prop:haus-lipschitz和@prop:haus-lebesgue-line可知，$\mathcal{H}^1(S) = m([0, \ell]) = \ell$。
:::

::: check chk:haus-measure
1. 求$\mathcal{H}^0(\{0, \frac12, 1\})$和$\mathcal{H}^1(\{0, \frac12, 1\})$。
2. 求$\mathbb{R}^2$中单位正方形边界的$\mathcal{H}^1$。
3. 在欧几里得距离下，利用$\kappa_2 = 4/\pi$求单位圆盘的$\mathcal{H}^2$。
:::
