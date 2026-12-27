---
title: 答案与解法
---

## 自我检测

::: answer chk:mfn-measurable
1. 集合$\{f > \frac12\} = \{1\}$不在σ-代数中，因此$f$不可测。集合$\{g > t\}$是$X$、$\{3, 4\}$或$\emptyset$，所以$g$是可测的。集合$\{h > 1.5\} = \{2, 3, 4\}$不在σ-代数中，因此$h$不可测。
2. $\{x^2 > t\}$在$t < 0$时为$\mathbb{R}$，在$t = 0$时为$\mathbb{R} \setminus \{0\}$，在$t > 0$时为$(-\infty, -\sqrt t) \cup (\sqrt t, \infty)$。每一个都是开集，因此是博雷尔集。
3. 不，因为$\{\mathbf{1}_E > \frac12\} = E$。但$\mathbf{1}_E - \mathbf{1}_E = 0$是博雷尔可测的。当各项不可测时，其和仍可以是可测的。
:::

::: answer chk:mfn-operations
1. 当$x > 0$时，$\sup_n n x = \infty$和$\inf_n n x = x$。当$x = 0$时，两者都是$0$。当$x < 0$时，$\sup_n n x = x$和$\inf_n n x = -\infty$。
2. 如果$f(x) \ge 0$，则$\frac12(|f(x)| + f(x)) = f(x)$；如果$f(x) < 0$，则它是$0$。所以$f^+ = \frac12(|f| + f)$，由@thm:mfn-operations可知它可测。
3. 是。向下取整函数是递增的，因此由@prop:mfn-continuous-borel可知它是博雷尔可测的，且可用@prop:mfn-composition。
:::

::: answer chk:mfn-simple
1. $\varphi = 3 \cdot \mathbf{1}_{[0, 1)} + 2 \cdot \mathbf{1}_{[1, 2]} - \mathbf{1}_{(2, 4]} + 0 \cdot \mathbf{1}_{(-\infty, 0) \cup (4, \infty)}$.
2. $\varphi_1$在$[0, \frac12)$上为$0$，在$[\frac12, 1)$上为$\frac12$，在$[1, 3]$上为$1$。$\varphi_2$在$k = 0, \dots, 7$时于$[\frac{k}{4}, \frac{k + 1}{4})$上为$\frac{k}{4}$，在$[2, 3]$上为$2$。
3. 第五章把$f$的积分定义为$\varphi_n$的积分的极限。由于$\varphi_n$递增且始终不超过$f$，该极限不会超出。仅点态收敛是不够的：在每一点$n \mathbf{1}_{(0, 1/n)} \to 0$，但这些函数各自的面积都是$1$。
:::

::: answer chk:mfn-ae
1. $f \ne g$ 恰好等于 $(\mathbb{Q} \setminus [0, 1]) \cup \{\sqrt 2\}$，是一个可数集。因此 $f = g$ 几乎处处成立 Lebesgue 测度。但 $f(\sqrt 2) = 0 \ne 2 = g(\sqrt 2)$ 且 $\delta_{\sqrt 2}(\{\sqrt 2\}) = 1$，所以它们在 $\delta_{\sqrt 2}$ 意义下几乎处处不相等。
2. 常数为$0$。当$x < 1$时，$x^n \to 0$；例外$\{1\}$是零测集。
:::

::: answer chk:mfn-egorov
1. 我们需要$0.95^N < 0.01$，即$N > \ln 100 / \ln(1/0.95) \approx 89.8$。所以取$N = 90$：$0.95^{90} \approx 0.0099$，而$0.95^{89} \approx 0.0104$。
2. $f_n(0) = 0$；当$x > 0$时，只要$n \ge 1/x$，就有$f_n(x) = 0$。在$E = [0, \delta)$之外，对所有$n \ge 1/\delta$都有$f_n = 0$，所以那里收敛是一致的，且$m(E) = \delta$。
:::

::: answer chk:mfn-lusin
1. 设$F = \mathbb{R} \setminus \big((-0.002, 0.002) \cup (0.998, 1.002)\big)$，则$m(\mathbb{R} \setminus F) = 0.008$。在$F$上，$f$在$[0.002, 0.998]$上为$1$，在其余部分为$0$。这两段闭集彼此分离，因此$f$在$F$上连续。设$g$在$(-0.002, 1.002)$之外为$0$，在$[0.002, 0.998]$上为$1$，并在两个间隙上取线性。
2. 不能。闭集$F$若满足$m(\mathbb{R} \setminus F) = 0$，其开补集就是零测集，而唯一的零测开集是$\emptyset$。因此$F = \mathbb{R}$，且$f$会是连续的。但$\mathbf{1}_{[0, \infty)}$在$0$处有跳跃。
:::

::: answer chk:mfn-image
1. $T_*m([0, 1]) = m([0, \frac12]) = \frac12$ 和 $T_*m([1, 2]) = m([\frac12, 1]) = \frac12$。
2. $T(0) = T(1) = 0$，所以 $T_*\mu = 2 \delta_0$。
3. 当$0 \le t < 1$时$\lambda_f(t) = 4$，当$1 \le t < 2$时$\lambda_f(t) = 3$，当$t \ge 2$时$\lambda_f(t) = 0$。值$f(1) = 3$只在一点取到。
:::

::: answer chk:mfn-link-p1
1. $\mu_X = T_*m$，其中在$[0, 1]$上$T(x) = 2x$，且$\mu_X([0, 1]) = m([0, \frac12]) = \frac12$。
2. $\mu_X = \frac12 \delta_{-1} + \frac12 \delta_1$，而$X^2$的分布是它在$x \mapsto x^2$下的像，即$\delta_1$。
:::

## 练习题

::: solution exr:mfn-three-values
1. $\{f > t\}$是$\mathbb{R}$对于$t < -1$，$\mathbb{R} \setminus [1, 2)$对于$-1 \le t < 0$，$[0, 1)$对于$0 \le t < 2$，以及$\emptyset$对于$t \ge 2$。
2. 设$A = [0, 1)$，$B = [1, 2)$和$C = \mathbb{R} \setminus [0, 2)$。每个$f^{-1}(B')$是$A$、$B$、$C$中取值落在$B'$的那些的并。所以共有$8$个集合：$\emptyset$、$A$、$B$、$C$、$A \cup B$、$A \cup C$、$B \cup C$和$\mathbb{R}$。
:::

::: solution exr:mfn-cantor-indicator
$C$是闭集，因此是博雷尔集；$\{\mathbf{1}_C > t\}$是$\mathbb{R}$、$C$或$\emptyset$。由于$m(C) = 0$，$\mathbf{1}_C = 0$几乎处处成立。该函数在开集$\mathbb{R} \setminus C$中每个点的附近都等于$0$，因此在那里连续。测度为$0$的集合不含任何区间，所以$C$中每个点的邻域都与$\mathbb{R} \setminus C$相交，且$\mathbf{1}_C$在$C$的点处不连续。连续点集是$\mathbb{R} \setminus C$。
:::

::: solution exr:mfn-standard-form
该函数在$[0, 1)$上为$1$，在$[1, 2)$上为$0$，在$2$处为$2$，在$(2, 3]$上为$3$，在$(3, 4]$上为$2$，其余各处为$0$。所以
$$ \varphi = 0 \cdot \mathbf{1}_{(-\infty, 0) \cup [1, 2) \cup (4, \infty)} + 1 \cdot \mathbf{1}_{[0, 1)} + 2 \cdot \mathbf{1}_{\{2\} \cup (3, 4]} + 3 \cdot \mathbf{1}_{(2, 3]} . $$
:::

::: solution exr:mfn-rational-test
1. $f(x) > t$当且仅当对某个有理数$q > t$有$f(x) > q$。所以$\{f > t\} = \bigcup_{q > t} \{f > q\}$，这是可数并，且可用@prop:mfn-test-sets。
2. $\{f > t\} = \bigcup_{n \ge 1} \{f \ge t + \frac1n\}$.
:::

::: solution exr:mfn-abs-not-enough
$|f| = f^2 = 1$是常数，因此是博雷尔可测的。但$\{f > 0\} = A$不是勒贝格可测的，所以$f$也不是。
:::

::: solution exr:mfn-convergence-set
1. 设$g = \limsup_n f_n$和$h = \liminf_n f_n$，由@thm:mfn-limits可知它们可测。极限在$\mathbb{R}$中存在，当且仅当$g = h$且公共值有限。因此该集合为$\{h > -\infty\} \cap \{g < \infty\} \cap \{g \le h\}$。这里$\{g \le h\}$是$\{h < g\} = \bigcup_{q \in \mathbb{Q}} (\{h < q\} \cap \{q < g\})$的补集，所以这三个集合都可测。
2. 实数列收敛当且仅当它是柯西列：对每个$k$，存在$N$，使得对所有$m, n \ge N$都有$|f_m(x) - f_n(x)| \le \frac1k$。这就是公式。每个集合$\{|f_m - f_n| \le \frac1k\}$由@thm:mfn-operations可知可测，该公式只用可数次并和交。
:::

::: solution exr:mfn-exp-image
$T^{-1}([1, t]) = [0, \ln t]$，所以 $T_*m([1, t]) = \ln t$。然后 $T_*m([a, b]) = \ln b - \ln a = \int_a^b \frac{dy}{y}$，并在 $[1, e]$上 $h(y) = 1/y$。
:::

::: solution exr:mfn-distribution-jumps
当$n > 1/t$时，集合$\{|f| > t - \frac1n\}$递减到$\{|f| \ge t\}$。测度有限，所以由从上方的连续性（@thm:salg-continuity）得$\lambda_f(t - \frac1n) \to \mu\{|f| \ge t\}$。由于$\lambda_f$递减，该极限为$\lambda_f(t-)$。所以$\lambda_f(t-) - \lambda_f(t) = \mu\{|f| \ge t\} - \mu\{|f| > t\} = \mu\{|f| = t\}$。集合$\{|f| = t\}$两两不交，因此对每个$k$，至多有$k \mu(X)$个测度大于$\frac1k$。跳跃点集是可数个有限集的并。
:::

::: solution exr:mfn-egorov-sharp
1. 设$Z$为零测集。对每个$\delta > 0$，区间$(1 - \delta, 1)$的测度为正，所以其中有$Z$之外的点。因此存在点$x_j \notin Z$满足$x_j < 1$和$x_j \to 1$。在这些点处极限为$0$，且对每个$n$有$\sup_j x_j^n = 1$。所以对每个$n$有$\sup_{[0, 1] \setminus Z} |x^n - \mathbf{1}_{\{1\}}(x)| = 1$，收敛不是一致的。
2. 对每个$x$，只要$n > x$就有$f_n(x) = 0$。若$f_n \to 0$在$E$上一致成立，则对某个$n$有$f_n = 0$在$E$上成立，因此$E \cap [n, \infty) = \emptyset$且$m(\mathbb{R} \setminus E) \ge m([n, \infty)) = \infty$。
:::

::: solution exr:mfn-staircase-compute
1. `CheckStaircase`在`examples/N6/simple`中，于网格点上执行两项检查，并对$n \le 12$报告无失败。
2. 在$f < n$处，由$\varphi_n$的选取知有$f - \varphi_n < 2^{-n}$。在$f \ge n$处有$\varphi_n = n$，且$f - n > 2^{-n}$当且仅当$1/x > n + 2^{-n}$。所以该集合为$(0, 1/(n + 2^{-n}))$，测度为$1/(n + 2^{-n})$。这是$0.44444$在$n = 2$时，$0.24615$在$n = 4$时，$0.12494$在$n = 8$时。测试`TestStaircaseUniform`在$10^5$个中点处找到这些值，误差在$10^{-3}$以内。
:::

::: solution exr:mfn-lean
恒等函数的平方可测，正弦函数连续因而可测，可测函数之和可测。策略`fun_prop`给出同样的证明。

```lean
import Mathlib

open MeasureTheory

theorem measurable_sq_add_sin : Measurable (fun x : ℝ => x ^ 2 + Real.sin x) :=
  (measurable_id.pow_const 2).add Real.measurable_sin

theorem measurable_sq_add_sin' : Measurable (fun x : ℝ => x ^ 2 + Real.sin x) := by
  fun_prop
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

::: solution exr:mfn-composition-lebesgue
$A \subseteq C$的外测度为$0$，所以$A$是勒贝格可测的，$\mathbf{1}_A$也是勒贝格可测的。映射$\varphi$是从$[0, 1]$到$[0, 2]$的连续且严格递增的函数，因此其反函数$\psi$也是连续的。现在$\mathbf{1}_A(\psi(y)) = 1$当且仅当$\psi(y) \in A$，即$y \in \varphi(A) = W$。所以$\mathbf{1}_A \circ \psi = \mathbf{1}_W$，而$\{\mathbf{1}_W > \frac12\} = W$不可测。
:::

::: solution exr:mfn-incomplete-limit
设$A$为@exr:omeas-non-borel：康托尔集$C$中一个不是博雷尔集的子集。设$f_n = 0$和$f = \mathbf{1}_A$。则$f_n \to f$在博雷尔零测集$C$之外，即几乎处处成立。又因$\{f > \frac12\} = A$，$f$不是博雷尔可测的。
:::

::: solution exr:mfn-lusin-converse
对每个 $k$，取一个闭的 $F_k$，其上满足 $m(\mathbb{R} \setminus F_k) < \frac1k$，且 $f$ 在其上连续。固定 $t$。集合 $\{f > t\} \cap F_k$ 在 $F_k$ 中是开集，因此它是 $U_k \cap F_k$，对应一个开集 $U_k$，是一个 Borel 集。令 $Z = \bigcap_k (\mathbb{R} \setminus F_k)$ 为一个零测集。则
$$ \{f > t\} = \bigcup_k (U_k \cap F_k) \cup (\{f > t\} \cap Z) . $$
最后一个集合包含于零测集$Z$，所以它是勒贝格可测的，因为勒贝格测度是完备的。
:::

::: solution exr:mfn-egoroff-1911
$[a, b]$上的勒贝格测度有限，因此@thm:mfn-egorov给出一个可测集$E \subseteq [a, b]$，满足$m([a, b] \setminus E) < \frac{\varepsilon}{2}$，并且$f_n \to f$在其上一致成立。根据@thm:omeas-regularity的第4条，存在闭集$F \subseteq E$，满足$m(E \setminus F) < \frac{\varepsilon}{2}$。在$E$上一致收敛的序列在$F$上也一致收敛，并且$m([a, b] \setminus F) < \varepsilon$。
:::

::: solution exr:mfn-lusin-1912
1. 令$g_n(x) = d(x, \mathbb{R} \setminus U_n) / \big(d(x, \mathbb{R} \setminus U_n) + d(x, F_n)\big)$。$1$在$F_n$上连续，在$U_n$之外为$0$，所以$g_n \ne \mathbf{1}_A$只在$E_n = U_n \setminus F_n$上成立。属于无穷多个$E_n$的点，对每个$K$都属于$\bigcup_{n \ge K} E_n$，而这些点构成的集合测度小于$2^{1 - K}$。所以几乎每个点只属于有限多个$E_n$，并且在那些点上，对所有足够大的$n$都有$g_n = \mathbf{1}_A$。
2. 由第1部分和线性性质，每个简单函数$\psi$都是几乎处处意义下的连续函数极限。于是由@thm:mfn-egorov，对任意$\eta > 0$存在连续函数$h$，满足$m\{|h - \psi| \ge \eta\} < \eta$。在每一点取简单函数$\psi_k \to f$，使@thm:mfn-simple-approx分别在$f^+$和$f^-$上成立，并取连续函数$h_k$，满足$m\{|h_k - \psi_k| \ge 2^{-k}\} < 2^{-k}$。如同第1部分，几乎每个点只属于有限多个这些集合，因此几乎处处有$h_k - \psi_k \to 0$和$h_k \to f$。
3. 由@exr:mfn-egoroff-1911可知，存在闭集$F \subseteq [0, 1]$，满足$m([0, 1] \setminus F) < \varepsilon$，并且$h_k \to f$在其上一致收敛。连续函数序列的一致极限是连续的，因此$f$在$F$上连续。
:::
