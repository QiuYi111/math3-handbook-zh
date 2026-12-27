---
title: 答案与解法
---

## 自测

::: answer chk:rv-random-variables
1. $\{X = 1\} = \{\mathrm{HTT}, \mathrm{THT}, \mathrm{TTH}\}$和$\{Y = 2\} = \{\mathrm{THH}, \mathrm{THT}\}$。事件$\{X = Y\}$是$\{\mathrm{TTT}, \mathrm{HTT}, \mathrm{THH}\}$，共同取值为0、1和2，所以$\mathbb{P}(X = Y) = \frac38$。
2. $X$不是随机变量，因为$\{X \le 1\} = \{1\}$不在$\mathcal{F}$中。$Y$在$\{1, 2\}$上取值为1，在$\{3, 4\}$上取值为2，所以每个集合$\{Y \le y\}$都是$\varnothing$、$\{1, 2\}$或$\Omega$，因此$Y$是随机变量。常数$Z$是随机变量，因为$\{Z \le z\}$是$\varnothing$或$\Omega$。
3. 单点集$\{x\} = [x, x]$是闭区间，所以是博雷尔集，且$\{X = x\} = X^{-1}(\{x\})$。不用博雷尔集：$\{X = x\} = \{X \le x\} \setminus \bigcup_n \{X \le x - \frac1n\}$。
:::

::: answer chk:rv-distributions
1. $\mu_S(\{2, 3, 12\}) = \frac{1 + 2 + 1}{36} = \frac19$，以及$\mu_S([0, 4.5]) = \mathbb{P}(S \le 4) = \frac{1 + 2 + 3}{36} = \frac16$。
2. $\mu_X([0.5, 1]) = \mathbb{P}(\frac14 \le \omega \le \frac12) = \frac14$和$\mu_X([1, 5]) = \mathbb{P}(\omega \ge \frac12) = \frac12$。是的：对每个区间$I$，$\mu_X(I)$是$I \cap [0, 2]$长度的一半。所以$\mu_X$与$[0, 2]$上的均匀概率有相同的分布函数，由@thm:cdf-determines-distribution可知二者相等。
3. 例如$X(\omega) = \omega$和$Y(\omega) = 7 - \omega$。二者都在$\{1, \ldots, 6\}$上均匀分布，但$X(1) = 1$和$Y(1) = 6$。
:::

::: answer chk:rv-distribution-functions
1. $F$在$(-\infty, 1)$上为0，在$[1, 2)$上为$\frac12$，在$[2, 4)$上为$\frac56$，在$[4, \infty)$上为1。因此$F(3) = \frac56$、$F(4) = 1$和$F(4-) = \frac56$。
2. $\mathbb{P}(1 < T \le 2) = F(2) - F(1) = e^{-1} - e^{-2} \approx 0.233$。由$e^{-t} = \frac12$可得$t = \ln 2 \approx 0.693$。
3. $G$是其中之一：它连续且递增，极限为0和1。$H$不是，因为它在$[\frac{\pi}{2}, \frac{3\pi}{2}]$上递减，并且在$\pm \infty$处无极限。
:::

::: answer chk:rv-discrete
1. $\sum_{k \ge 0} 3^{-k} = \frac32$，所以$c = \frac23$。于是$\mathbb{P}(X \ge 2) = \frac23 \sum_{k \ge 2} 3^{-k} = \frac23 \cdot \frac19 \cdot \frac32 = \frac19$。
2. $\mathbb{P}(X \in \{0, 2, 4\}) = \frac{1 + 6 + 1}{16} = \frac12$.
3. $\max(X, \frac12)$不是离散的。它取$\frac12$的概率为$\frac12$，但每个可数集$S$的$\mathbb{P}(X \in S \cap (\frac12, 1]) = 0$都为零，所以$\mathbb{P}(\max(X, \frac12) \in S) \le \frac12$。整数部分$\lfloor 10X \rfloor$是离散的，取值为$0, 1, \ldots, 10$。
:::

::: answer chk:rv-densities
1. $\int_{-\infty}^{\infty} e^{-2\lvert x \rvert} \, dx = 2 \cdot \frac12 = 1$，所以$c = 1$。于是$\mathbb{P}(X > 1) = \int_1^\infty e^{-2x} \, dx = \frac{e^{-2}}{2} \approx 0.068$。
2. $f(x) = 3x^2$在$[0, 1]$上成立，其他地方$f = 0$。$\mathbb{P}(\frac12 < X < 1) = 1 - \frac18 = \frac78$。
3. 不是。$\mathbb{P}(\min(T, 1) = 1) = \mathbb{P}(T \ge 1) = e^{-1} > 0$，而有密度的随机变量对每个点都给出概率0。
:::

::: answer chk:rv-transformations
1. $Y$在$[2, 5]$上是均匀分布的，密度为$\frac13$，其余地方为0。
2. 当$y \ge 0$时，$\mathbb{P}(\sqrt{X} \le y) = \mathbb{P}(X \le y^2) = 1 - e^{-y^2}$。当$y < 0$时，结果为0。
3. $p(0) = 0.2$，$p(1) = 0.1 + 0.3 = 0.4$和$p(2) = 0.4$。
:::

::: answer chk:rv-quantiles
1. 当$0 < u < 1$时，$F^{-1}(u) = a + (b - a) u$。
2. 当$0 < u \le \frac12$时$F_X^{-1}(u) = 1$，当$\frac12 < u \le \frac56$时$F_X^{-1}(u) = 2$，当$\frac56 < u < 1$时$F_X^{-1}(u) = 4$。每个$m \in [1, 2]$都是中位数：$\mathbb{P}(X \le m) \ge \frac12$和$\mathbb{P}(X \ge m) \ge \frac12$。大于2的数满足$\mathbb{P}(X \ge m) \le \frac16$。
3. $2n = 8$。该数在$0.1$处为$0.25 - 0.1$和$0.1 - 0$，在$0.5$处为$0.5 - 0.5$和$0.5 - 0.25$，在$0.6$处为$0.75 - 0.6$和$0.6 - 0.5$，在$0.9$处为$1 - 0.9$和$0.9 - 0.75$。最大的是$D_4 = 0.25$，它紧邻$0.5$的左边。
:::

## 练习题

::: solution exr:rv-cdf-die
1. 当$x < 1$时$F_X(x) = 0$，当$1 \le x < 6$时$F_X(x) = \frac{\lfloor x \rfloor}{6}$，当$x \ge 6$时$F_X(x) = 1$。图像是一条有六个台阶的阶梯图，每个台阶高度为$\frac16$。
2. $\mathbb{P}(2 < X \le 4) = F(4) - F(2) = \frac13$。$\mathbb{P}(X < 3.5) = F(3.5) = \frac12$，因为3.5处没有跳跃。$\mathbb{P}(X \ge 5) = 1 - F(5-) = 1 - \frac46 = \frac13$。
3. $Y$对应$X = 1, \ldots, 6$取值2、1、0、1、2、3。因此$p_Y(0) = \frac16$、$p_Y(1) = \frac26$、$p_Y(2) = \frac26$和$p_Y(3) = \frac16$。$F_Y$在$(-\infty, 0)$上为0，在$[0, 1)$上为$\frac16$，在$[1, 2)$上为$\frac12$，在$[2, 3)$上为$\frac56$，在$[3, \infty)$上为1。
:::

::: solution exr:rv-density-constant
1. $\int_0^2 x^2 \, dx = \frac83$，所以$c = \frac38$。
2. 当$x < 0$时$F(x) = 0$，当$0 \le x \le 2$时$F(x) = \frac{x^3}{8}$，当$x > 2$时$F(x) = 1$。
3. $\mathbb{P}(X > 1) = 1 - \frac18 = \frac78$。因为对每个点都有$\mathbb{P}(X = 1) = 0$。中位数满足$\frac{m^3}{8} = \frac12$，所以$m = 4^{1/3} \approx 1.587$。
:::

::: solution exr:rv-events-preimage
1. 对$\omega = 1, \ldots, 6$而言，取值是4, 1, 0, 1, 4, 9。所以$p_X(0) = \frac16$、$p_X(1) = \frac13$、$p_X(4) = \frac13$和$p_X(9) = \frac16$。
2. $\{X \le 1\} = \{2, 3, 4\}$，概率为$\frac12$。$\{X = 4\} = \{1, 5\}$，概率为$\frac13$。$\{X \in (0.5, 5)\} = \{1, 2, 4, 5\}$，概率为$\frac23$。
3. $B = \{4\}$成立。不存在博雷尔集，也不存在任何集合，使$\{X \in B\} = \{1\}$成立：如果$\{X \in B\}$包含1，那么$4 \in B$，所以它也包含5。形如$\{X \in B\}$的集合是集合$\{3\}$、$\{2, 4\}$、$\{1, 5\}$和$\{6\}$的并集。
:::

::: solution exr:rv-cdf-check
1. 是的。它连续且递增，极限为0和1。它没有跳跃，其导数$\frac{e^{-x}}{(1 + e^{-x})^2}$是一个密度。
2. 不是。它在0处不是右连续的：$F(0) = 0$，但对所有$x > 0$有$F(x) = 1$。若令$F(0) = 1$，它将是常数0的分布函数。
3. 是的。它没有跳跃，且$\frac{1}{\pi(1 + x^2)}$是一个密度。
4. 是的。它非递减且右连续，极限为0和1。它在0处跃变$\frac14$，在1处跃变$1 - \frac12 = \frac12$。因为存在跳跃，所以它没有密度。
5. 是的。当$x \to -\infty$时，$e^{-x} \to \infty$且$F(x) \to 0$；当$x \to \infty$时，$F(x) \to e^0 = 1$。它递增且连续，而$e^{-x} e^{-e^{-x}}$是一个密度。
:::

::: solution exr:rv-pmf-constant
1. 部分和相互抵消，呈现望远镜效应：$\sum_{k=1}^{n} \big(\frac1k - \frac{1}{k+1}\big) = 1 - \frac{1}{n+1} \to 1$。所以$c = 1$。
2. 同样地，$\mathbb{P}(X \ge n) = \sum_{k \ge n} \big(\frac1k - \frac{1}{k+1}\big) = \frac1n$。
3. 当$n + 1 \ge 100$时，$\mathbb{P}(X \le n) = 1 - \frac{1}{n+1} \ge 0.99$成立，所以$n = 99$。
:::

::: solution exr:rv-linear-density
1. 由于$a < 0$，除以$a$会使不等号方向反转：$\{aX + b \le y\} = \{X \ge \frac{y - b}{a}\}$。所以由@thm:cdf-properties的第4部分得$F_Y(y) = 1 - \mathbb{P}(X < \frac{y - b}{a}) = 1 - F_X\big(\frac{y - b}{a} -\big)$。
2. 对$a > 0$，这给出@ex:rv-linear。对$a < 0$，$F_X$连续，所以$F_Y(y) = 1 - F_X(\frac{y - b}{a})$。由@prop:rv-density-facts的第3部分及链式法则，$F_Y$处处有连续导数$-\frac1a f_X(\frac{y - b}{a}) = \frac{1}{\lvert a \rvert} f_X(\frac{y - b}{a})$，再由@prop:rv-density-facts中的逆命题可知它是密度。
3. 由第1部分取$a = -1$和$b = 0$，且由于$F$连续，得$F_{-X}(y) = 1 - F(-y) = \int_{-y}^{\infty} f(t) \, dt$。作代换$t = -s$后变为$\int_{-\infty}^{y} f(-s) \, ds = \int_{-\infty}^{y} f(s) \, ds = F(y)$。因此$-X$的分布函数是$F$，由@thm:cdf-determines-distribution可知它与$X$同分布。
:::

::: solution exr:rv-square-density
1. 由$y \ge 0$、$\{X^2 \le y\} = \{-\sqrt y \le X \le \sqrt y\}$和$\mathbb{P}(-\sqrt y \le X \le \sqrt y) = F_X(\sqrt y) - F_X(-\sqrt y)$可得，因为$\mathbb{P}(X = -\sqrt y) = 0$。
2. 由$y > 0$、链式法则和@prop:rv-density-facts的第3部分可得
$$ F_Y'(y) = f_X(\sqrt y) \cdot \frac{1}{2\sqrt y} - f_X(-\sqrt y) \cdot \Big( -\frac{1}{2\sqrt y} \Big) = \frac{f_X(\sqrt y) + f_X(-\sqrt y)}{2\sqrt y} , $$
并且它在$(0, \infty)$上连续。$F_Y$连续，在$(-\infty, 0]$上为0。由@prop:rv-density-facts中的逆定理，除例外点0之外，该公式是密度函数。当$X$在$[-1, 1]$上服从均匀分布且在该处$f_X = \frac12$时，它给出$\frac{1}{2\sqrt y}$（适用于$0 < y < 1$），并对$y > 1$给出0，如@ex:rv-square所示。$f_X$仅在$\pm 1$处有跳跃，这只会增加例外点$y = 1$。
3. 由于$y > 0$，$f_T(\sqrt y) = e^{-\sqrt y}$且$f_T(-\sqrt y) = 0$，所以$f_{T^2}(y) = \frac{e^{-\sqrt y}}{2\sqrt y}$。$F_Y$在$y > 0$处的导数仅在$\pm \sqrt y$附近用到$f_T$，而这些值都不为0，且$f_T$在该处连续。
:::

::: solution exr:rv-max-uniforms
1. 最大值至多为$x$，当且仅当每个$U_i$至多为$x$。由独立性，$F_M(x) = \mathbb{P}(U_1 \le x) \cdots \mathbb{P}(U_n \le x) = x^n$对$0 \le x \le 1$成立，其中$F_M = 0$在左侧，$F_M = 1$在右侧。密度在$[0, 1]$上为$n x^{n-1}$。
2. $\{L > x\} = \{U_1 > x\} \cap \cdots \cap \{U_n > x\}$。独立事件的补事件也相互独立（@prop:cp-independent-complements），所以在$[0, 1]$上$\mathbb{P}(L > x) = (1 - x)^n$且$F_L(x) = 1 - (1 - x)^n$。密度在$[0, 1]$上为$n (1 - x)^{n-1}$。
3. $\mathbb{P}(M > 0.9) = 1 - 0.9^{10} \approx 0.651$ 和 $\mathbb{P}(L > 0.1) = 0.9^{10} \approx 0.349$。
4. 密度$1$、$2x$和$5x^4$使概率越来越集中于1附近。许多均匀分布点中的最大值以高概率接近1。
:::

::: solution exr:rv-products
1. 当$y < 0$时，$\{X^2 \le y\} = \varnothing$。当$y \ge 0$时，$\{X^2 \le y\} = \{X \le \sqrt y\} \setminus \{X < -\sqrt y\}$，且$\{X < x\} = \bigcup_n \{X \le x - \frac1n\}$是一个事件。所以由@prop:rv-halflines可知，$X^2$是随机变量。
2. 由@prop:rv-sums，$X + Y$和$X - Y = X + (-1) Y$都是随机变量。由第1部分可知，它们的平方也是随机变量，而@prop:rv-sums再次给出随机变量$\frac14 \big( (X + Y)^2 - (X - Y)^2 \big) = XY$。
3. 设$g(t) = \frac1t$，其中$t \ne 0$且$g(0) = 0$。它除一点外连续，所以由@prop:rv-function-of-rv之后的说明可知，$g(Y)$是随机变量。然后由第2部分可知，$X / Y = X \cdot g(Y)$是随机变量。
:::

::: solution exr:rv-broken-stick
1. 较短的一段是$S = \min(U, 1 - U)$。对$0 \le s \le \frac12$，$\{S \le s\} = \{U \le s\} \cup \{U \ge 1 - s\}$，其概率为$2s$。所以$S$在$[0, \frac12]$上服从均匀分布。对$\frac12 \le x \le 1$，$\mathbb{P}(L \le x) = \mathbb{P}(S \ge 1 - x) = 1 - 2(1 - x) = 2x - 1$，所以$L$在$[\frac12, 1]$上服从均匀分布。
2. 映射$s \mapsto \frac{s}{1 - s}$在$[0, \frac12]$上是递增的，且$\frac{s}{1 - s} \le r$表示$s \le \frac{r}{1 + r}$。因此对于$0 \le r \le 1$，
$$ F_R(r) = \mathbb{P}\Big(S \le \frac{r}{1 + r}\Big) = \frac{2r}{1 + r} , $$
其中$F_R = 0$适用于$r < 0$，$F_R = 1$适用于$r > 1$。密度在$[0, 1]$上为$\frac{2}{(1 + r)^2}$。
3. 由$\frac{2r}{1 + r} = \frac12$可得$r = \frac13$。$S$和$L$的中位数分别为$\frac14$和$\frac34$，此处的比值$\frac13$是如此。原因在于$R$、$S$和$L$都是同一个随机变量$S$的单调函数。一般来说，比值的中位数不等于中位数的比值。
:::

::: solution exr:rv-lean-cdf-limits
第一个命题是两个Mathlib定理的组合。在文件`Mathlib/Probability/CDF.lean`中，测度是一个显式参数。对于第二个命题，在$\infty$处的极限说明：由于$(\frac12, \infty)$是1的一个邻域，对所有足够大的$x$，$\frac12 < F(x)$成立；而若一个性质对所有足够大的$x$成立，则它对某个$x$成立。

```lean
open MeasureTheory ProbabilityTheory Filter Topology

example (μ : Measure ℝ) [IsProbabilityMeasure μ] :
    Tendsto (cdf μ) atTop (𝓝 1) ∧ Tendsto (cdf μ) atBot (𝓝 0) :=
  ⟨tendsto_cdf_atTop μ, tendsto_cdf_atBot μ⟩

example (μ : Measure ℝ) [IsProbabilityMeasure μ] :
    ∃ x : ℝ, 1 / 2 < cdf μ x :=
  ((tendsto_cdf_atTop μ).eventually (lt_mem_nhds (by norm_num : (1 / 2 : ℝ) < 1))).exists
```

这里`lt_mem_nhds`说明：在$\frac12$上方的点构成1的一个邻域；`Filter.Eventually.exists`从“对所有足够大的$x$”中取一个点。由@prop:rv-quantile-switch（取$u = \frac12$）可知，任何$x$只要满足$\frac12 \le F(x)$，就有$F^{-1}(\frac12) \le x$。
:::

::: solution exr:rv-ecdf-compute
@sec:rv-quantiles中的包里的两个区域起关键作用。

1. 这些检验给出@sec:rv-quantiles的表格：$D_n$以大约$\frac{1}{\sqrt n}$的速度趋于0。其他随机种子给出大小相同的其他数值。
2. 取$-\frac12 \ln(1 - u)$时，由@thm:quantile-transform可知，这些点的分布函数为$G(x) = 1 - e^{-2x}$。于是$F_n$接近$G$而非$F$，且$D_n$趋于$\sup_x (G(x) - F(x)) = \sup_x (e^{-x} - e^{-2x})$。令$t = e^{-x}$，这是$t - t^2$的最大值，该最大值在$t = \frac12$处为$\frac14$。检验`TestWrongQuantile`测得：当$n = 1000$时$D_n = 0.2762$，当$n = 10^5$时$D_n = 0.2502$。
3. 在两个相邻的排序样本点之间，$F_n$为常数，$F$非减。所以$F_n - F$在左端最大，此处$F_n$刚刚跳升；而$F - F_n$在右端最大，即在下一跳之前。$F_n = 0$与$F_n = 1$的情形下，首点左侧和末点右侧的结论也同样成立。
:::

::: hint exr:rv-cdf-determines
1. 每个区间的概率是$F(b) - F(a)$、$F(b) - F(a-)$、$F(b-) - F(a)$或$F(b-) - F(a-)$之一，允许$a = -\infty$或$b = \infty$的情形，且所有这些数只依赖于$F$。
2. 有限个区间的并是有限个互不相交区间的并。利用可加性。
3. 开集是可数个端点有理的开区间之并。将它们列为$I_1, I_2, \ldots$，令$A_n = I_1 \cup \cdots \cup I_n$，并利用下连续性。
:::

::: hint exr:rv-probability-integral
1. 由介值定理，$\{F = u\}$非空；因$F$连续，它闭；且由$F \to 1$可知它有上界。设$x$为其最大点。则$F(X) \le u$当且仅当$X \le x$，因为$F$非减，且在$x$右侧有$F > u$。
2. 用同样的论证（取小的$u$）也可得$\mathbb{P}(F(X) \le 0) = \mathbb{P}(F(X) = 0) = 0$，且$F(X) \le 1$恒成立。
3. 由于$F(0) = \frac12$且$F(1) = 1$，所以$F(X)$取$\frac12$和1两个值，各以概率$\frac12$。
:::

::: hint exr:rv-jumps-countable
1. 若有$x_1 < \cdots < x_m$处的跳跃大小都大于$\frac1n$，则这些跳跃之和至多为$F(x_m) - F(x_1 -) \le 1$，所以$\frac{m}{n} < 1$。
2. 所有跳跃构成的集合是对$n$取并，各项是第1部分中的有限集。
3. 把有理数列为$q_1, q_2, \ldots$，并令$F(x) = \sum_{n \,:\, q_n \le x} 2^{-n}$。这是某个随机变量的分布函数，且具有性质$\mathbb{P}(X = q_n) = 2^{-n}$。
:::

::: hint exr:rv-halflines-other
1. 在@prop:rv-halflines的证明中，把半直线族换成下面的集合。由$\{X < x\}$可得$\{X \le x\} = \bigcap_n \{X < x + \frac1n\}$。
2. $\{X > x\}$是$\{X \le x\}$的补集。
3. 对每个实数$x$，若有理数$q_n \downarrow x$，则$\{X \le x\} = \bigcap_n \{X \le q_n\}$。
:::

::: hint exr:rv-quantile-properties
1. 当$u \le v$时，集合$\{F \ge v\}$包含于$\{F \ge u\}$。为证左连续，令$u_n \uparrow u$，$q = \lim F^{-1}(u_n)$。由切换规则，对所有$n$都有$u_n \le F(q)$，所以$u \le F(q)$且$F^{-1}(u) \le q$。
2. 将@prop:rv-quantile-switch应用于$u = F(x)$。对于严格不等式，取@fig:rv-quantile中的$x = 3$：$F^{-1}(F(3)) = F^{-1}(0.8) = 2$。
3. 若$F$在$x$处从$a$跳到$b$，则每个$u \in (a, b)$满足$F^{-1}(u) = x$和$F(F^{-1}(u)) = b > u$。若$F$连续，则$q = F^{-1}(u)$在$y < q$时满足$F(y) < u$，所以$F(q) = F(q -) \le u$。
4. $F^{-1}(F(x)) < x$仅在$F$在满足$y < x$的区间$[y, x]$上为常数时发生。这样的区间取到最大时互不相交，所以可数多个，且每个的概率为0。
:::

::: hint exr:rv-cantor
1. 部分和$X_n$是随机变量，它们递增到$X$，且$\{X \le x\} = \bigcap_n \{X_n \le x\}$。
2. 给定前$n$次抛掷，$X$落在区间$[x, x + 3^{-n}]$上，其中$x = \sum_{k \le n} 2 B_k 3^{-k}$，因为剩余部分之和至多为$\sum_{k > n} 2 \cdot 3^{-k} = 3^{-n}$。这些是$C_n$中的$2^n$个区间。
3. 对每个$n$，$X = x$迫使前$n$次抛掷确定，其概率为$2^{-n}$。
4. 若$f$是密度，且在$C_n$附近以$K$为界，则$1 = \mathbb{P}(X \in C_n) = \int_{C_n} f \le K (\frac23)^n \to 0$。若$f$在有限个点附近无界，先挖去这些点附近的小区间。
5. 命题$X \le x$成立，其条件是抛掷序列在字典序中位于$(b_k)$之前；这一条件至多在一个概率为0的集合上不成立。用@thm:cp-coin-tossing计数。其来源是康托尔的构造[@cantor1884]，康托集的概率视角则可追溯到勒贝格[@lebesgue1904]。
:::
