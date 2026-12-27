---
title: 答案与解法
---

## 自我检测

::: answer chk:leb-measure-zero
1. 区间$(0, \varepsilon/2)$包含所有满足$n > 2/\varepsilon$的点$\frac1n$。其余的点是有限个，设为$m$个。每个点用长度为$\varepsilon / (2m + 2)$的开区间覆盖。总长度小于$\varepsilon$。
2. 两个集合都是可数的：$\mathbb{Z}$是可数的，第二个集合是正有理数可数集合在$q \mapsto \sqrt q$作用下的像。使用@prop:leb-countable-union。
3. 如果$A$的测度为零，则其每个子集的测度也为零。反之，$A$是集合$A \cap [-n, n]$的并集，且@prop:leb-countable-union成立。
:::

::: answer chk:leb-oscillation
1. 对于$\lfloor x \rfloor$，每个包含$0$的区间都包含值$-1$和$0$，所以$\omega_f(0) = 1$。对于$x \sin(1/x)$，我们有$|f(x)| \le |x|$，所以$f$在$0$和$\omega_f(0) = 0$处连续。
2. 该函数在每一点都连续，除了$\frac12$，在该点处有跳跃$1$。因此$D_\varepsilon = \{ \frac12 \}$适用于$0 < \varepsilon \le 1$。
3. 由@ex:leb-oscillations的第3部分可知，$\omega_T = T$。因此，$D_{1/3}$是分母不超过$3$的分数集合：$\{0, \frac13, \frac12, \frac23, 1\}$。
:::

::: answer chk:leb-criterion
1. 该函数有界，并且在每个点连续，除了$0$和点$\frac1n$。这个集合是可数的，因此测度为零，该函数可积。
2. 该函数在康托集$C$之外的每一点处连续，康托集是闭的；而在$C$的每一点处不连续，因为$C$不含任何区间。集合$C$的测度为零（@ex:leb-cantor-null），因此该函数可积。分划的每一段都含有$C$之外的点，因此下和为$0$，积分为$0$。
3. 与@eq:leb-gap的论点仅计算那些内部包含$D_{1/n}$中某点的片段。$P$中的某点$x_i$可能具有振幅$\frac1n$，而它相邻的两个片段各自振幅更小。例如，一个函数在$x_i$左侧为$0$，在$x_i$处为$\frac{1}{2n}$，右侧为$\frac1n$。这些有限个点需要各自独立的区间。
:::

::: answer chk:leb-consequences
1. 是的，平方根在$[0, 1]$上连续，因此$\sqrt T$可由@prop:leb-compositions积分。每个划分的子区间都包含一个无理数点，所以下和为$0$，积分值为$0$。
2. 较大集合的覆盖也是其子集的覆盖。
3. 不。如果$\mathbf 1_G = 1 - \mathbf 1_S$可积，那么$\mathbf 1_S = 1 - \mathbf 1_G$也可积，依据@prop:leb-fat-cantor。
:::

::: answer chk:leb-almost-everywhere
1. 不。设$g$在$[0, 1]$上连续，且在$g = f$几乎处处成立。设$x \in (0, 1]$。集合$g \ne f$中不含任何区间，因此存在点$y_k \to x$使得$g(y_k) = f(y_k)$。两个函数都在$x$处连续，所以$g(x) = f(x)$。于是$g = \sin(1/x)$在$(0, 1]$上成立，而该函数在$0$处无极限，故$g$在$0$处不连续。
2. 设$\varphi = c_i$在开区域$(x_{i-1}, x_i)$上。则$c_i \ge 0$且$\sum_i c_i (x_i - x_{i-1}) = 0$，所以每个$c_i = 0$。因此$\varphi = 0$，除了在点$x_i$处。
3. 我们有$\varphi_0 = 1$和$\varphi_k \le 1$，所以$d_1(\varphi_0, \varphi_k) = 1 - (\frac12 + 2^{-k-1}) = \frac12 - 2^{-k-1}$。
:::

::: answer chk:leb-riesz-integral
1. 该函数几乎处处等于 $0$，因为有理数的测度为零。因此它是一个上函数，以 $\varphi_n = 0$ 为上函数，其积分值为 $0$。
2. 是的。如果$\varphi_n \uparrow f$几乎处处成立且积分有界，则$\varphi_n - \varphi \uparrow f - \varphi$几乎处处成立，且积分$\int \varphi_n - \int \varphi$有界。
3. 一个点$x = (2j + 1)/2^{n+1}$属于$P_{n+1}$但不属于$P_n$。在分区的点上取值为$0$，$s_{n+1}(x) = 0$，但$s_n(x)$是某一段上$f$的下确界，且为正数。因此$s_n \le s_{n+1}$在这些点上失效。
:::

::: answer chk:leb-next
1. 我们有 $x^n \to 0$ 对于 $0 \le x < 1$，几乎处处成立，且 $|x^n| \le 1$。常数 $1$ 是可积的，因此 @thm:leb-dominated-convergence 推出 $\int_0^1 x^n \, dx \to 0$。
2. 这样的$g$在每个$n$上几乎处处满足$g \ge f_n$。对于$0 < x < 1$，令$n$为满足$x < \frac1n$的最大整数。则$f_n(x) = n \ge \frac1x - 1$。因此$g + 1 \ge \frac1x$几乎处处成立，且$g + 1$，故$g$不可积，由@exr:leb-improper的第2部分及$s = 1$可得。
3. 在$[0, 1]$中，无理数的指示函数等于$1$几乎处处。所以$\lambda = \int_0^1 1 = 1$。
:::

## 练习题

::: solution exr:leb-covers
1. 区间$(-0.001, 0.001)$、$(0.499, 0.501)$和$(0.999, 1.001)$的总长度为$0.006$。
2. 按$n$列出数字，再按$k$列出，跳过已列出的数字：$0, 1, \frac12, \frac14, \frac34, \frac18, \frac38, \dots$。用长度为$\varepsilon / 2^{j+1}$的开区间覆盖第$j$个数字。总长度是$\varepsilon / 2$。
3. 一个不是$0$的多项式仅有有限个根。具有整数系数的多项式有可数多个，可数个有限集的并仍是可数集。因此根的集合是可数的，并且由@prop:leb-countable-union可知其测度为零。
:::

::: solution exr:leb-oscillations-practice
1. 该函数在$1$处跃变，于$1$和$2$处跳跃。在区间结尾$3$时，区间$J_\delta = (3 - \delta, 3]$包含值$2$和$3$，因此$\omega_f(3) = 1$。在其他所有点上，$\omega_f = 0$。
2. 该函数在每一个$x \ne 0$处连续，且$|f(x)| \le |x|$表明在$0$处连续。因此，$\omega_f = 0$处处成立。
3. 在$x$附近，有理数给出接近$x$的值，无理数给出值$0$。所以$\omega_f(x) = |x|$。
4. 在$x$附近，有理数给出接近$x$的值，无理数给出接近$1 - x$的值。因此$\omega_f(x) = |2x - 1|$，且$f$仅在$\frac12$处连续。
:::

::: solution exr:leb-integrable-or-not
1. 该函数在$(0, 1]$的每一点都不连续。这个集合不是零测集（@thm:leb-interval-not-null），所以该函数不可积。
2. 该函数有界，且在$0$以及点$1/(k\pi)$处不连续，除此之外都连续。这个集合是可数的，因此该函数可积。
3. 它是可积的，如同@chk:leb-criterion所示。
4. 由@prop:leb-fat-cantor可知，它不可积。
5. 每个区间都包含分母较大的有理数，在这些点$f$很小；也包含无理数，在这些点$f = 1$。因此$f$在每一点都不连续：在无理点处，其附近的取值接近$0$；在有理点处，$p/q$且$q \ge 2$，其附近的取值包含$1$。在$0$和$1$处，函数值为$1$，其附近的取值接近$0$。该函数不可积。
:::

::: solution exr:leb-interval-kinds
1. 设 $[c_k, d_k]$ 覆盖 $A$，且总长度小于 $\varepsilon$。开区间 $(c_k - \varepsilon 2^{-k-1}, d_k + \varepsilon 2^{-k-1})$ 覆盖 $A$，且总长度小于 $2 \varepsilon$。
2. 同样的放大对$[c_k, d_k)$也成立。
3. 开区间$(c, d)$是落在其中的闭二进区间$[k 2^{-n}, (k + 1) 2^{-n}]$的并，这些区间不包含在更大的这类区间中。这些区间的内部互不相交，总长度为$d - c$。除二进区间的端点外，这些区间的内部覆盖$(c, d)$；二进区间的端点属于闭包。对$A$的覆盖中的每个区间都这样处理，且覆盖的总长度小于$\varepsilon$。
:::

::: solution exr:leb-digit-seven
1. 对每一种选择$n$个数字$d_1, \dots, d_n$且都不是$7$的方式，取展开式以$0.d_1 \dots d_n$开头的那些数构成的区间。它等于$[0.d_1 \dots d_n, 0.d_1 \dots d_n + 10^{-n}]$。这样的选择共有$9^n$种，它们覆盖了$A$。
2. 总长度是 $(9/10)^n$，它趋近于 $0$。由 @exr:leb-interval-kinds可知，允许使用闭区间。
3. 将数字序列$0$和$2$映射为具有这些小数位的数。两个不同的序列对应不同的数，因为不用数字$9$的展开是唯一的。由对角线论证，由$0$和$2$组成的序列构成不可数集，所以$A$是不可数的。
:::

::: solution exr:leb-monotone-jumps
1. 设 $x_1 < \dots < x_m$ 为 $f$ 的跳变幅度至少为 $\frac1n$ 的点。这些跳变 $f(x_j^+) - f(x_j^-)$ 之和至多为 $f(b) - f(a)$，因此 $m / n \le f(b) - f(a)$。在递增函数的间断点处，$f(x^-) < f(x^+)$（@prop:cont-monotone-one-sided）。因此，间断点构成可数个有限集的并集。间断点集是可数的，且 @thm:leb-criterion 表明 $f$ 可积。
2. 每一项$2^{-k} \mathbf 1_{[r_k, 1]}$是递增的，所以$f$是递增的。对于$y < r_k$，我们有$f(r_k) - f(y) \ge 2^{-k}$，所以$f$在$r_k$处不从左连续。它可积，因为它单调，且其间断点是可数的。
:::

::: solution exr:leb-ae-examples
1. 对。$f \ne h$所在的集合包含在$f \ne g$所在的集合与$g \ne h$所在的集合的并集中。
2. 对。若$f(x) \ne g(x)$，则对某个$n$有$f_n(x) \ne g_n(x)$。因此，$f \ne g$所在的集合是可数个零测集的并。
3. 对。$f \ne 0$在$[0, 1]$中的集合是开集。如果它非空，则包含一个正长度的区间，该区间不是零测集。
4. 错误。函数$f = \mathbf 1_{\{1\}}$递增，且在几乎处处$0$，但$f(1) = 1$。
5. 对。在$f$连续的每一点，函数$g \circ f$都连续。
:::

::: solution exr:leb-compute
1. 程序给出$\beta_n(0.1) = 0.048$、$0.0048$和$0.00048$。若一个单元格包含分母满足$q \le 10$的分数$p/q$，就称它为坏单元格。当$n = 10^k$且$k \ge 3$时，没有一个单元格包含两个这样的分数。两端$0$和$1$各落在一个单元格中。$(0, 1)$中分母属于$q \in \{2, 4, 5, 8, 10\}$的$15$个分数是两个单元格的公共端点。其余$16$个分数各自落在一个单元格内部。这共给出$2 + 30 + 16 = 48$个坏单元格。
2. 坏长度如下。

| $n$ | $16$ | $64$ | $256$ | $1024$ | $4096$ | $16384$ | $65536$ |
|---|---|---|---|---|---|---|---|
| $\beta_n(\frac12)$ | $0.875$ | $0.71875$ | $0.61719$ | $0.56055$ | $0.53076$ | $0.51550$ | $0.50778$ |

它们恰好符合$\beta_n(\frac12) = \frac12 + 2/\sqrt n - 2/n$。

3. 当$n = 10^2, \dots, 10^5$时，估计值为$0.11$、$0.034$、$0.0108$和$0.00346$；当取这四组值时，$\sqrt n \, \beta_n(0.5)$分别为$1.10$、$1.08$、$1.08$和$1.09$。若在单元格$[x, x + h]$（其中$x > 0$）上，$1/x$约变化$1$或更多，即$h / x^2$至少约为$1$，则该单元格的振幅较大。所以坏单元格包含在$[0, c\sqrt h]$中，其中$c$为常数，且$\beta_n$的量级为$1/\sqrt n$。该估计值是$f$在单元格内某些取值的最大者与最小者之差，因此至多等于振幅。当$n = 10^5$时，精确值为$0.00354$。
:::

::: solution exr:leb-lean
有理数集是某个可数类型上的映射的值域，因此它可数。对于无理数，去掉一个零测集不改变测度。

```lean
import Mathlib

open Set MeasureTheory

theorem rationals_null : volume (range ((↑) : ℚ → ℝ)) = 0 :=
  (countable_range _).measure_zero volume

theorem irrationals_unit :
    volume (Icc (0 : ℝ) 1 \ range ((↑) : ℚ → ℝ)) = 1 := by
  rw [measure_sdiff_null rationals_null, Real.volume_Icc]
  simp
```
:::

::: solution exr:leb-bad-length
1. 在单元格$J$上，$T$的下确界是$0$，上确界是$1/q$，其中$q$是$J$中分数的最小分母。因此$J$是坏的，当且仅当它包含分母满足$1/q \ge \varepsilon$的分数。每个这样的分数至多落在两个单元格中，所以坏单元格至多有$2 N(\varepsilon)$个，每个长度为$1/n$。
2. 与$S$相交的单元格不在$S$的内部，因此$\mathbf 1_S$在其上的振幅是$1 \ge \varepsilon$。坏单元格覆盖了$S$。把它们稍微扩大为开区间，总长度增加$\eta$。它们与被移除的区间一起覆盖$[0, 1]$，所以由@thm:leb-interval-not-null得$\beta_n + \eta + \frac12 \ge 1$。令$\eta \to 0$。
3. 设$c_1, \dots, c_m$为间断点，设$|f| \le B$，并设$\eta > 0$。设$G$为区间$(c_j - \eta, c_j + \eta)$的并集，并设$K = [a, b] \setminus G$。对每个$x \in K$，存在某个$\delta_x$，使得$\operatorname{osc}(f, J_{\delta_x}) < \varepsilon$。设$\delta$为此覆盖$K$的勒贝格数，如同@thm:leb-criterion的证明中一样。当$h < \delta$时，一个坏单元格与$G$相交，与$G$相交的单元格总长度至多为$m (2\eta + 2h)$。所以对每个$\eta$有$\limsup \beta_n(\varepsilon) \le 2 m \eta$。
:::

::: solution exr:leb-fat-cantor-general
1. 经过$k - 1$个阶段，每个区间长度为$L_{k-1} = \big( 1 - \sum_{j < k} 2^{j-1} r_j \big) / 2^{k-1}$。这是$\big( 1 - c + \sum_{j \ge k} 2^{j-1} r_j \big) / 2^{k-1} > r_k$，因此第$k$阶段是可能的。其余部分是@prop:leb-fat-cantor的证明，使用$L_k \le 2^{-k}$，并将$\frac12$替换为$c$和$1 - c$。
2. 被移除区间的并集$G$的指示函数是上函数，其积分值为$c$，如@sec:leb-riesz-integral所示。因此$\lambda(S) = \int_0^1 (1 - \mathbf 1_G) = 1 - c$。
3. 设$F_m$为对应于$c = 1/m$的集合，并设$E = \bigcup_m F_m$。对每个$m$，集合$[0, 1] \setminus E$包含在$F_m$的补集中，而该补集被移除的开区间覆盖，这些开区间的总长度为$1/m$。所以$[0, 1] \setminus E$的测度为零。每个$F_m$都是闭集且没有内点，所以$E$是可数个无处稠密集的并集，按第9章的意义属于第一类。
:::

::: solution exr:leb-composition-fails
1. 函数$f$有一个间断点，且$T$可由@sec:leb-consequences积分。由于$T > 0$恰好在有理数上成立，$f \circ T$在有理数上为$1$，在无理数上为$0$。这是狄利克雷函数，它不可积。
2. 到一个集合的距离是$1$-Lipschitz 的，所以$g$连续。由于$S$是闭集，$g(x) = 0$当且仅当$x \in S$。因此$f \circ g = \mathbf 1_G = 1 - \mathbf 1_S$，由@chk:leb-consequences可知它不可积。
:::

::: solution exr:leb-zero-integral
1. 设$f$在$x$处连续，且$f(x) > 0$。则在长度为$\ell > 0$的区间$J \subseteq [a, b]$上有$f > f(x)/2$。由于$f \ge 0$，积分至少为$\ell f(x)/2 > 0$。所以每个连续点处都有$f(x) = 0$，而由@thm:leb-criterion可知，这些点构成一个零测集的补集。
2. 对可积的$|f - g|$应用题1。逆命题是@prop:leb-ae-zero-integral。
3. 该函数是上函数，满足$\varphi_n = 0$，其积分值为$0$。取$u = f$和$v = 0$。
:::

::: solution exr:leb-upper-not-symmetric
1. 设$\varphi = c_i$在开区间$(x_{i-1}, x_i)$上。该区间不在$S$内部，因此与开集$G$相交于一个正长度的开区间。此区间测度不为零，故包含一个点使得$\varphi \le -\mathbf 1_G = -1$成立。所以$c_i \le -1$。
2. 假设$\varphi_n \uparrow -\mathbf 1_G$几乎处处成立。一个递增序列位于其极限之下，因此$\varphi_n \le -\mathbf 1_G$几乎处处成立。由第1部分可知，$\varphi_n \le -1$除了在可数集$Q$上外成立。于是极限在$Q$之外且在测度为零的集合之外至多为$-1$。但$-\mathbf 1_G = 0$在$S$上成立，而$S$的测度不为零，因此该序列在测度不为零的集合上无法收敛到$-\mathbf 1_G$。
3. 不对。若$\varphi_n \uparrow \mathbf 1_S$，则$\varphi_n - 1 \uparrow -\mathbf 1_G$，与第二部分相矛盾。
:::

::: solution exr:leb-improper
1. 使用@ex:leb-unbounded中的阶梯函数$s_n$，把$k^{-1/2}$换成$k^{-s}$。取$N = 2^n$，与$\int t^{-s} \, dt$比较可得
$$ \frac{(N + 1)^{1 - s} - 1}{(1 - s) N^{1 - s}} \le \int_0^1 s_n = N^{s - 1} \sum_{k=1}^{N} k^{-s} \le \frac{1}{1 - s} , $$
左边趋于 $1/(1 - s)$。
2. 函数$\min(f, N)$有界，且除$0$外都连续，所以它是黎曼可积的。当$s = 1$时，其积分值为$1 + \ln N$；当$s > 1$时，其积分值为$N^{1 - 1/s} + (N^{1 - 1/s} - 1)/(s - 1)$。两者都趋于$\infty$。如果$f$是勒贝格可积的，那么对所有$N$都有$\int_0^1 f \ge \int_0^1 \min(f, N)$，这是不可能的。
3. 设 $\delta_n \to 0$。函数 $f_n = f \mathbf 1_{[\delta_n, 1]}$有界，因为 $f$在 $[\delta_n, 1]$上连续，且最多有一个间断点。因此它是黎曼可积的，积分值为 $\int_{\delta_n}^1 f$。此外，$f_n \to f$在 $(0, 1]$上成立，且 $|f_n| \le |f|$成立。由 @thm:leb-dominated-convergence得 $\int_{\delta_n}^1 f \to \int_0^1 f$。
:::

::: solution exr:leb-volterra
1. 对于$x > 0$，$h'(x) = 2x \sin(1/x) - \cos(1/x)$，所以$|h'(x)| \le 2x + 1 \le 3$在$(0, 1]$上成立。在$0$处，$h(x)/x = x \sin(1/x) \to 0$，所以$h'(0) = 0$。在点$1/(k\pi)$处，$h'$的值为$\mp 1$，所以$0$处的振幅为$2$。
2. 函数$h'$在每个区间$[1/((k+1)\pi), 1/(k\pi)]$上变号，因此在$(0, \ell/2]$内有零点。这些零点的上确界$c$为正，且由连续性可知它是零点。在$\alpha + c$处，左导数为$h'(c) = 0$，等于常数部分的右导数；在$\beta - c$处也是如此。在$\alpha$和$\beta$处，单侧导数均为$h'(0) = 0$。对$\psi'$的界来自第1部分。由于$|h(t)| \le t^2$，对$\psi$的界在外部部分成立，而在中间部分有$|h(c)| \le c^2 \le \min(x - \alpha, \beta - x)^2$。
3. 设 $x \in S$ 和 $y \in [0, 1]$。若 $y \in S$，则 $V(y) = 0$。若 $y$ 位于被移除的区间 $(\alpha, \beta)$ 内，则 $x$ 不在其中，因此 $|y - x| \ge \min(y - \alpha, \beta - y)$，且第2部分给出 $|V(y)| \le |y - x|^2$。所以 $|V(y) - V(x)| / |y - x| \le |y - x| \to 0$。在被移除的区间内，$V$ 由第2部分可知是可导的。
4. 设$\alpha$是被移除区间的左端点。则$V'(\alpha) = 0$；且当$x$位于$\alpha$右侧一点时，$V'(x) = h'(x - \alpha)$，它取值接近$1$和$-1$。所以$\omega_{V'}(\alpha) \ge 2$，右端点也相同。围绕$S$中任一点的每个区间都与$G$相交，因此包含一个被移除区间的端点。所以这些端点在$S$中稠密，而$V'$的闭集$D_2$包含$S$（@prop:leb-oscillation-closed）。其导数以$3$为界，不连续点集包含$S$，该集合不具有零测度。由@thm:leb-criterion可知，$V'$不是黎曼可积的。
:::

::: solution exr:leb-l1-complete
1. 对于每个$k$，存在$N_k$，使得当$m, l \ge N_k$时，$d_1(f_m, f_l) < 2^{-k}$。取$n_k = \max(N_1, \dots, N_k) + k$。
2. $g_m$递增且是勒贝格可积的，并且$\int g_m \le \int |f_{n_1}| + \sum_k 2^{-k} \le \int |f_{n_1}| + 1$。因此@thm:leb-monotone-convergence适用。
3. 在$g(x)$有限的点上，级数$f_{n_1}(x) + \sum_k \big( f_{n_{k+1}}(x) - f_{n_k}(x) \big)$绝对收敛。其部分和为$f_{n_m}(x)$，因此收敛于极限$f(x)$，且$|f_{n_m}(x)| \le g_m(x) \le g(x)$。在$g = \infty$的零测集上，令$f = 0$。则$|f| \le g$；由@thm:leb-dominated-convergence可知$f$可积，而界$|f_{n_k} - f| \le 2g$在$|f_{n_k} - f| \to 0$几乎处处成立，从而得到$d_1(f_{n_k}, f) \to 0$。
4. 设 $\varepsilon > 0$。当 $n$ 和 $k$ 很大时，$d_1(f_n, f_{n_k}) < \varepsilon$ 和 $d_1(f_{n_k}, f) < \varepsilon$。因此 $d_1(f_n, f) < 2 \varepsilon$。
5. 由于$\varphi_n \le u$几乎处处成立，$d_1(\varphi_n, u) = \int (u - \varphi_n) = \int u - \int \varphi_n \to 0$。于是勒贝格可积函数$f = u - v$与$\varphi - \psi$之差不超过$\varepsilon$，其中阶梯函数$\varphi$和$\psi$分别与$u$和$v$之差不超过$\varepsilon/2$。
:::
