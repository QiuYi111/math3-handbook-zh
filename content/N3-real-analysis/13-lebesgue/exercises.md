---
title: 练习
---

::: exercise exr:leb-covers {level=1}
1. 用总长度小于 $0.01$ 的开区间覆盖集合 $\{0, \frac12, 1\}$。
2. 设$A$是$[0, 1]$中形如$k / 2^n$的数所成的集合，其中$n \ge 0$且$0 \le k \le 2^n$。把$A$排成一个序列，并用总长度小于$\varepsilon$的开区间覆盖它。
3. 证明所有具有整数系数的多项式的所有实根的集合测度为零。利用该集合是可数的这一事实。
:::

::: exercise exr:leb-oscillations-practice {level=1}
在每一点求振荡$\omega_f(x)$$x$。

1. $f(x) = \lfloor x \rfloor$在$[0, 3]$上。
2. $f(x) = x \sin(1/x)$，定义在$[-1, 1]$上，其中$f(0) = 0$。
3. $f(x) = x$，当$x$是有理数时；$f(x) = 0$，当$x$是无理数时；定义在$[-1, 1]$上。
4. $f(x) = x$，当$x$是有理数时；$f(x) = 1 - x$，当$x$是无理数时；定义在$[0, 1]$上。
:::

::: exercise exr:leb-integrable-or-not {level=1}
使用@thm:leb-criterion判断下列函数中哪些在$[0, 1]$上是黎曼可积的。

1. @exr:leb-oscillations-practice中第三部分的函数。
2. 若$\sin(1/x) > 0$，则$f(x) = 1$；否则$f(x) = 0$。其中$f(0) = 0$。
3. 康托集的指示函数。
4. 脂肪康托集的指示函数。
5. 当$p/q$是最简分数时取$f(p/q) = 1/q$，当$x$是无理数时取$f(x) = 1$。
:::

::: exercise exr:leb-interval-kinds {level=2}
1. 假设对每个$\varepsilon > 0$，集合$A$都能被可数多个总长度小于$\varepsilon$的闭区间覆盖。证明$A$的测度为零。
2. 对半开区间$[c, d)$证明同样的结论。
3. 证明：在@def:leb-measure-zero中，如果$A$的每一点可以落在这些区间之并的闭包中而不必落在并中，那么可以只要求使用形如$(k 2^{-n}, (k + 1) 2^{-n})$的区间，其中$k$和$n$为整数。
:::

::: exercise exr:leb-digit-seven {level=2}
设$A$为$[0, 1]$中十进制展开不含数字$7$的所有数的集合。

1. 证明：对每个$n$，$A$包含在$9^n$个长度各为$10^{-n}$的闭区间之并中。
2. 推导出$A$的测度为零。
3. 证明$A$是不可数的。提示：使用对角线论证，或与康托尔集比较。
:::

::: exercise exr:leb-monotone-jumps {level=2}
设$f$在$[a, b]$上是递增的。

1. 证明$f$至多有$n (f(b) - f(a))$个大小至少为$\frac1n$的跳跃。由此推出$f$至多有可列个不连续点，并且$f$可积。
2. 设 $r_1, r_2, \dots$ 列出 $(0, 1]$ 中的有理数，且设 $f(x) = \sum_{k \colon r_k \le x} 2^{-k}$。证明 $f$ 是递增的，并在 $(0, 1]$ 的每个有理点处不连续。为什么它仍然可积？
:::

::: exercise exr:leb-ae-examples {level=2}
证明或反驳每个关于定义在$[0, 1]$上的函数的命题。

1. 如果$f = g$几乎处处成立且$g = h$几乎处处成立，那么$f = h$几乎处处成立。
2. 若对每个 $n$ 几乎处处成立 $f_n = g_n$，且在每一点上 $f_n \to f$ 和 $g_n \to g$ 成立，则几乎处处成立 $f = g$。
3. 若$f$连续且$f = 0$几乎处处成立，则$f = 0$在每一点成立。
4. 如果$f$是递增的且$f = 0$几乎处处成立，则$f = 0$在每一点上成立。
5. 如果$f$几乎处处连续，且$g$连续，则$g \circ f$几乎处处连续。
:::

::: exercise exr:leb-compute {level=2 compute=true}
使用程序`oscillation`的@alg:leb-bad-intervals，或编写你的程序。

1. 计算托马斯函数在$n = 10^3, 10^4, 10^5$处的坏长度$\beta_n(0.1)$。解释为什么$n \beta_n(0.1) = 48$。提示：$[0, 1]$中分母不超过$10$的分数有$33$个，其中有些是小区间的端点。
2. 对$n = 4^k$个小区间（$k = 2, \dots, 8$）计算胖康托集指示函数的$\beta_n(\frac12)$。用数值说明$\beta_n(\frac12) - \frac12$接近$2 / \sqrt n$。
3. 在$[0, 1]$上，用`Sampled`和$s = 4$来估计$\beta_n(0.5)$在$\sin(1/x)$处的值（其中$0$是它在$0$处的取值），$n = 10^2, \dots, 10^5$。用数值说明$\sqrt n \, \beta_n(0.5)$保持接近$1.1$，并解释因子$\sqrt n$。为什么这个估计值永远不会大于精确值？
:::

::: exercise exr:leb-lean {level=2 lean=true}
在 Mathlib 中，子集 $\mathbb{R}$ 的长度就是测度 `volume`。按 @def:leb-measure-zero 的意义，零测集是满足 `volume s = 0` 的集合 `s`。用 Lean 表述并证明：

1. 有理数集作为映射`((↑) : ℚ → ℝ)`的值域，测度为零；
2. $[0, 1]$中无理数的集合测度为$1$。

使用`Set.countable_range`、`Set.Countable.measure_zero`、`MeasureTheory.measure_sdiff_null`和`Real.volume_Icc`。
:::

::: lean exr:leb-lean
:::

::: exercise exr:leb-bad-length {level=3}
设$\beta_n(\varepsilon)$为@prop:leb-bad-length在$[0, 1]$的单元格中的坏长度。

1. 对于托马斯函数，设$N(\varepsilon)$为满足$1/q \ge \varepsilon$的分式$p/q \in [0, 1]$的个数。证明$\beta_n(\varepsilon) \le 2 N(\varepsilon) / n$。
2. 对于胖康托集指示函数，证明对每个$\beta_n(\varepsilon) \ge \frac12$和每个$n$，都有$\varepsilon \le 1$。
3. 设$f$有有限个间断点。由定义直接证明$\beta_n(\varepsilon) \to 0$对每个$\varepsilon > 0$成立，无需@thm:leb-criterion。
:::

::: exercise exr:leb-fat-cantor-general {level=3}
设$r_1, r_2, \dots > 0$满足$c = \sum_k 2^{k-1} r_k < 1$。按@sec:leb-consequences的方式构造$S$，在第$k$阶段删去长度为$r_k$的中间区间。

1. 证明每一阶段都是可能的，$S$是闭集且不包含任何区间，且$S$的测度不为零。
2. 证明$\lambda(S) = 1 - c$在@sec:leb-next的意义下成立。
3. 对$m = 2, 3, \dots$使用这样的集合，取$c = 1/m$，找出没有内点的闭集$F_1, F_2, \dots$，使其并集的补集在$[0, 1]$中测度为零。与@thm:baire-category比较：一个集合可以在贝尔意义下小，而在测度意义下大。
:::

::: exercise exr:leb-composition-fails {level=3}
1. 设$f(0) = 0$，且对$y \ne 0$有$f(y) = 1$，并设$T$为托马斯函数。证明$f$和$T$在$[0, 1]$上可积，但$f \circ T$不可积。
2. 设$g(x)$为$x$到胖康托集$S$的距离。证明$g$连续，而$f \circ g$不可积。因此，即使$g$连续，$f$只有一个间断点，$f \circ g$仍可能不可积。
:::

::: exercise exr:leb-zero-integral {level=3}
1. 设$f \ge 0$在$[a, b]$上黎曼可积，且$\int_a^b f = 0$。证明在$f$连续的每一点处$f = 0$，因此$f = 0$几乎处处成立。
2. 由此推出：对黎曼可积的$f$和$g$，$d_1(f, g) = 0$当且仅当$f = g$几乎处处成立。
3. 设函数$f$在$[a, b]$上定义，除一个测度为零的集合外满足$f = 0$。证明$f$是勒贝格可积的，其勒贝格积分值为$0$，即使$f$无界。
:::

::: exercise exr:leb-upper-not-symmetric {level=3}
设$G = [0, 1] \setminus S$，其中$S$是胖康托集。@sec:leb-riesz-integral已证明$\mathbf 1_G$是上函数。

1. 设$\varphi$为阶梯函数，且$\varphi \le -\mathbf 1_G$几乎处处成立。证明除有限个点外$\varphi \le -1$成立。
2. 推导出$-\mathbf 1_G$不是上函数。
3. $\mathbf 1_S$是上函数吗？
:::

::: exercise exr:leb-improper {level=3}
设$0 < s$，并对$0 < x \le 1$令$f(x) = x^{-s}$，且$f(0) = 0$。

1. 对$s < 1$，按@ex:leb-unbounded的方法证明$f$是上函数，且$\int_0^1 f = 1/(1 - s)$。
2. 对$s \ge 1$，证明$f$不可勒贝格积。提示：将$f$与$\min(f, N)$比较，并利用：若$f \ge g$几乎处处成立，则$\int f \ge \int g$。
3. 设$f$在$[0, 1]$上勒贝格可积，且在$(0, 1]$上连续。利用@thm:leb-dominated-convergence证明：当$\delta \to 0$时，$\int_\delta^1 f \to \int_0^1 f$。
:::

::: exercise exr:leb-volterra {level=4 source=volterra1881}
本题构造函数$V$，见@rem:leb-volterra。设$h(x) = x^2 \sin(1/x)$（$x > 0$），且$h(0) = 0$。

1. 证明$h$在$[0, \infty)$上可导，且$h'(0) = 0$，当$0 \le x \le 1$时$|h'(x)| \le 3$，并证明$h'$在$0$处的振幅为$2$。
2. 对长度为$\ell \le 1$的区间$[\alpha, \beta]$，设$c$为$(0, \ell/2]$中满足$h'(c) = 0$的最大点。在$[\alpha, \alpha + c]$上设$\psi(x) = h(x - \alpha)$，在$[\alpha + c, \beta - c]$上设$\psi(x) = h(c)$，在$[\beta - c, \beta]$上设$\psi(x) = h(\beta - x)$。证明$\psi$可导，且$|\psi'| \le 3$、$|\psi(x)| \le \min(x - \alpha, \beta - x)^2$。
3. 在胖康托集$S$的每个被删去的区间上，令$V = \psi$为该区间所构造的函数，在$S$上令$V = 0$。证明$V$在每个$x \in S$处可导，且$V'(x) = 0$。提示：$|V(y)| \le |y - x|^2$。
4. 证明$V'$在每个被删去区间的两个端点处的振幅至少为$2$。利用@prop:leb-oscillation-closed证明$S$的每一点处也如此。由此推出$V'$有界，但不可黎曼积分。
:::

::: exercise exr:leb-l1-complete {level=4 source=riesznagy1955}
本题利用收敛定理证明@thm:leb-l1-complete。

1. 设$(f_n)$关于$d_1$是柯西序列。选取$n_1 < n_2 < \dots$满足$d_1(f_{n_k}, f_{n_{k+1}}) < 2^{-k}$。
2. 设$g_m = |f_{n_1}| + \sum_{k < m} |f_{n_{k+1}} - f_{n_k}|$。利用@thm:leb-monotone-convergence证明$g_m \to g$几乎处处成立，其中$g$为勒贝格可积函数。
3. 由此推出$f_{n_k}$几乎处处收敛于一个函数$f$，且$|f| \le g$。利用@thm:leb-dominated-convergence和界$|f_{n_k} - f| \le 2 g$证明$f$可积，且$d_1(f_{n_k}, f) \to 0$。
4. 证明整个序列满足$d_1(f_n, f) \to 0$。
5. 设$u$为上函数，阶梯函数$\varphi_n \uparrow u$。证明$d_1(\varphi_n, u) \to 0$。由此推出阶梯函数在$L^1[a, b]$中稠密。
:::
