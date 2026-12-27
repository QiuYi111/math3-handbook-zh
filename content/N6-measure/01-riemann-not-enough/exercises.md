---
title: 练习
---

::: exercise exr:riem-step-sums {level=1}
设$\varphi$在$[0, 5]$上取值$3$、$1$、$4$、$1$、$2$，分别对应区间$[0, 1)$、$[1, 2)$、$[2, 3)$、$[3, 4)$、$[4, 5]$。

1. 分别把$\int_0^5 \varphi$作为黎曼和以及取水平$0, 1, 2, 3, 4, 5$的勒贝格和来计算。
2. 计算水平 $0, 2.5, 5$的下勒贝格和与上勒贝格和，并验证 @prop:riem-slicing-step。
:::

::: exercise exr:riem-square-slices {level=1}
设$f(x) = x^2$，定义在$[-1, 2]$上。求$t = -1$、$0$、$\frac14$、$1$和$4$时的集合$\{f > t\}$及其长度。
:::

::: exercise exr:riem-dirichlet-double-limit {level=1}
设 $g_{m,n}(x) = (\cos(m! \, \pi x))^{2n}$。

1. 对于固定的$m$，求$\lim_{n \to \infty} g_{m,n}(x)$。
2. 证明对任意的 $x \in [0, 1]$，都有 $\lim_{m \to \infty} \lim_{n \to \infty} g_{m,n}(x) = D(x)$ 成立，其中 $D$ 是狄利克雷函数。
:::

::: exercise exr:riem-monotone-limits {level=2}
设$S$是 N3 中的胖康托集（@prop:leb-fat-cantor），并在$[0, 1]$上定义$\psi_k(x) = \max(0, 1 - k \operatorname{dist}(x, S))$。证明$\psi_k$连续，$\psi_k$单调递减趋于$\mathbf{1}_S$，且$\mathbf{1}_S$不是黎曼可积的。
:::

::: exercise exr:riem-countable-null {level=2}
设$x_1, x_2, \dots$为任意实数序列，$\varepsilon > 0$。证明以$x_n$为中心、长度为$\varepsilon 2^{-n-1}$的区间总长度为$\varepsilon / 2$，并由此得出可数集的测度为零。当$\varepsilon = \frac1{10}$时，按顺序$0, 1, \frac12, \frac13, \frac23$列出@alg:riem-rationals的前五个区间。
:::

::: exercise exr:riem-thomae-slices {level=2}
设$T$为$[0, 1]$上的托梅函数：当$T(p/q) = 1/q$（最简分数）时，当$x$为无理数时$T(x) = 0$。证明对$t > 0$，$\{T \ge t\}$是有限的。计算水平$k/m$、$k = 0, \dots, m + 1$的下勒贝格和与上勒贝格和，并证明它们趋于$\int_0^1 T = 0$。
:::

::: exercise exr:riem-finite-unions {level=2}
设$\mathcal{E}$为有限个有界区间的并集的集合。对于写成区间不相交并的形式$I_1, \dots, I_n$的$E \in \mathcal{E}$，令$|E| = \sum_j |I_j|$。

1. 证明$|E|$与区间的选择无关。（提示：$|E| = \int \mathbf{1}_E$。）
2. 证明$|\cdot|$在$\mathcal{E}$上是有限可加且关于平移不变的。
3. 证明 $\mathcal{E}$ 不对可数并运算封闭。
:::

::: exercise exr:riem-compute {level=2 compute=true}
使用@alg:riem-lebesgue-sum的`examples/N6/slices`包，或自行编写程序。对于$[0, 1]$上的$f(x) = x^2$和水平$k/m$、$k = 0, \dots, m + 1$：

1. 计算$m = 10$、$100$、$1000$的下勒贝格和与上勒贝格和，以及用$m$个子区间求得的左黎曼和与中点黎曼和。
2. 证明精确的下勒贝格和为$\frac1m \sum_{j=1}^{m-1} \left(1 - \sqrt{j/m}\right)$，并将其误差与左黎曼和的误差进行比较。
:::

::: exercise exr:riem-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，`volume`是`ℝ`上的勒贝格测度。证明：

1. 可数集的测度为零；
2. 对每个集合`s`和实数`a`，都有`volume ((fun x => x + a) ⁻¹' s) = volume s`；
3. 在`Icc 0 1`上的有理数指示函数的积分是`0`。
:::

::: exercise exr:riem-vitali-weaker {level=3}
用 L1 替换为较弱的条件 $0 < m([0, 1)) < \infty$来证明 @thm:riem-vitali。然后说明，当 L2 和 L3 结合 $m([0,1)) = 1$时，已能对端点为有理数的区间推出 $m(I) = |I|$。
:::

::: exercise exr:riem-not-complete-direct {level=3}
设$S_k$是胖康托集$S$的各阶段，令$\varphi_k = \mathbf{1}_{S_k}$。

1. 证明 $(\varphi_k)$ 是 $d_1$ 的柯西序列。
2. 设$g$在$d_1(\varphi_k, g) \to 0$上可积。证明：在$g$连续的每一点$x$处，有$g(x) = 0$。（在$x \in S$处，取一个从$S$中去掉、靠近$x$的区间。）
3. 由此得出@thm:leb-criterion和@prop:leb-ae-zero-integral，可知不存在这样的$g$。
:::

::: exercise exr:riem-vitali-inner {level=3}
设$\mathcal{A}$是$\mathbb{R}$的子集族，包含区间，且对平移、差集和可数不交并封闭；设$m$在$\mathcal{A}$上满足 L1 至 L3。设$V$是一个维塔利集。证明：对每个满足$A \subseteq V$的$A \in \mathcal{A}$，都有$m(A) = 0$；并且$V \notin \mathcal{A}$。
:::

::: exercise exr:riem-lebesgue-sums-converge {level=3}
设函数$f$在$[a, b]$上连续，且取值水平$y_0 < \dots < y_m$与$y_0 \le f < y_m$满足每个$E_k$均为若干区间的有限并。证明下黎曼和与上黎曼和分别小于等于且大于等于$\int_a^b f$，且两者之差至多为$\max_k (y_k - y_{k-1}) (b - a)$。给出一个在$[0, 1]$上的连续函数$f$，使得$\{f = 0\}$不是若干区间的有限并。
:::

::: exercise exr:riem-vitali-note {level=4 source=vitali1905}
维塔利1905年的注记证明了线段上点集的定理，其中平移是绕线段像圆一样进行的。用@fig:riem-vitali-circle中的记号重构他的论证，并说明他用@sec:riem-length中的哪条规则代替了 L1。
:::

::: exercise exr:riem-lebesgue-problem {level=4 source=lebesgue1902}
勒贝格提出测度问题：给每个有界集$E \subseteq \mathbb{R}$一个数$m(E) \ge 0$，使得全等的集合测度相等，可数不交并的测度等于各部分测度之和，且$m([0, 1]) = 1$。证明这些条件对$[0, 1/n)$蕴含 L1，然后对端点为有理数的区间蕴含 L1，最后对所有区间成立。然后说明勒贝格把集合限制在什么范围以避免@thm:riem-vitali。
:::
