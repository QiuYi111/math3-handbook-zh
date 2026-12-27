---
title: 练习
---

::: exercise exr:haus-middle-half {level=1}
中半康托集是 $x/4$ 和 $x/4 + \frac34$ 的吸引子。求它的相似维数和豪斯多夫维数。
:::

::: exercise exr:haus-finite {level=1}
设$E$是度量空间中的$k$个点。求$s > 0$的$\mathcal{H}^0(E)$、$\mathcal{H}^s(E)$，以及$\dim_H E$。
:::

::: exercise exr:haus-delta-not-metric {level=1}
证明 $\mathcal{H}^0_1$ 不是 $\mathbb{R}$ 上的度量外测度。使用 $A = \{0\}$ 和 $B = \{\frac12\}$。
:::

::: exercise exr:haus-heuristic {level=2}
设 $F$ 为 $\mathbb{R}^n$ 上相似变换 $f_1, \dots, f_q$ 的吸引子，相似比为 $r_i \in (0, 1)$。假设集合 $f_i(F)$ 两两不相交，并且对某个 $t$ 有 $0 < \mathcal{H}^t(F) < \infty$。证明 $t$ 是相似维数。
:::

::: exercise exr:haus-even-digits {level=2}
设 $E$ 是所有形如 $\sum_{k \ge 1} a_k 10^{-k}$ 的数构成的集合，其中每个 $a_k \in \{0, 2, 4, 6, 8\}$。证明 $E$ 是自相似的，并求出 $\dim_H E$。
:::

::: exercise exr:haus-carpet {level=2}
把单位正方形分成 $9$ 个边长为 $\frac13$ 的小正方形，去掉中间那个开正方形。在每个剩下的小正方形中重复此步骤。剩下的图形就是谢尔宾斯基地毯。证明它的豪斯多夫维数是 $\log 8/\log 3$。
:::

::: exercise exr:haus-one-over-n {level=2}
设 $E = \{1/n : n \ge 1\}$。证明 $\dim_H E = 0$，并且对 $0 < \delta < 1$ 有 $\lfloor \delta^{-1/2} \rfloor \le N_\delta(E) \le 2 \delta^{-1/2} + 1$，从而 $\dim_B E = \frac12$。
:::

::: exercise exr:haus-cantor-box {level=2}
证明康托尔集 $C$ 满足 $2^k \le N_{3^{-k}}(C) \le 2^{k+1}$，并推出 $\dim_B C = \log 2/\log 3$。
:::

::: exercise exr:haus-unequal {level=2}
设 $F$ 为 $\mathbb{R}$ 上 $x/2$ 和 $x/4 + \frac34$ 的吸引子。证明 $\dim_H F = \log\frac{1 + \sqrt5}{2} / \log 2$。
:::

::: exercise exr:haus-graph {level=2}
设 $f : [0, 1] \to \mathbb{R}$ 是利普希茨常数为 $L$ 的利普希茨函数，并令 $G = \{ (x, f(x)) : 0 \le x \le 1 \}$。证明 $1 \le \mathcal{H}^1(G) \le \sqrt{1 + L^2}$，因此 $\dim_H G = 1$。
:::

::: exercise exr:haus-metric-converse {level=3}
设$\mu^*$是度量空间$X$上的外测度，且每个闭集都是可测的。证明$\mu^*$是度量外测度。
:::

::: exercise exr:haus-content {level=3}
设 $\mathcal{H}^s_\infty(E)$为 $\sum_j (\operatorname{diam} U_j)^s$在 $E$的所有可数覆盖中的下确界，覆盖的直径无界。证明 $\mathcal{H}^s(E) = 0$当且仅当 $\mathcal{H}^s_\infty(E) = 0$。
:::

::: exercise exr:haus-hausdorff {level=4 source=hausdorff1918}
豪斯多夫的论文@hausdorff1918证明了康托尔集有阶数 $s = \log 2/\log 3$ 的一个有限正测度。按如下步骤证明：$\mathcal{H}^s(C) = 1$。

1. 用关于 $k$ 的数学归纳法，证明 $c(y) - c(x) \le (y - x)^s$ 对 $C_k$ 中各区间端点 $x \le y$ 成立。对于 $x \le \frac13$ 和 $y \ge \frac23$，令 $u = \frac13 - x$ 和 $v = y - \frac23$，并利用 $t^s$ 是凹函数，以及 $2^{1/s} = 3$。
2. 将其推广到所有 $0 \le x \le y \le 1$，并用 @thm:haus-mass-distribution 完成证明。
:::

::: exercise exr:haus-hutchinson {level=4 source=hutchinson1981}
Hutchinson 的论文@hutchinson1981在开集条件下证明了 @thm:haus-self-similar 中的第 (2) 部分。证明这个条件确实必要：对于 $\mathbb{R}$ 上的 $x/2$、$x/2 + \frac14$ 和 $x/2 + \frac12$，求出相似维数 $s$ 以及吸引子及其维数。然后直接证明开集条件不成立。
:::

::: exercise exr:haus-compute {level=2 compute=true}
用 @alg:haus-box-count 以 $x/2$ 和 $x/4 + \frac34$ 为规则进行混沌游戏，取 $10^6$ 个点，并对 $\delta = 2^{-k}$、$k = 4, \dots, 14$ 拟合斜率，再与 @exr:haus-unequal 比较。计数 $N_\delta$ 各是多少？
:::

::: exercise exr:haus-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，证明有理数在 $\mathbb{R}$ 中的集合的豪斯多夫维数为 $0$：`dimH (Set.range ((↑) : ℚ → ℝ)) = 0`。使用 `Set.Countable.dimH_zero`。
:::
