---
title: 答案与解法
---

## 自我检测

::: answer chk:ury-metric
1. 这里$g(x) = |x|/(|x| + |x - 1|)$。在$[0, 1]$上它是$x$。对$x < 0$，它是$-x/(1 - 2x) < \tfrac12$；对$x > 1$，它是$x/(2x - 1) > \tfrac12$。所以$U_r = \{ x < 0 : -x < r(1 - 2x) \} \cup [0, r)$。对$r < \tfrac12$，条件$-x(1 - 2r) < r$给出$U_r = (-r/(1 - 2r), r)$，并且$U_{1/2} = (-\infty, \tfrac12)$。对$\tfrac12 < r < 1$，满足$x < r(2x - 1)$的点$x > 1$就是满足$x > r/(2r - 1)$的点，所以$U_r = (-\infty, r) \cup (r/(2r - 1), \infty)$，并且$U_1 = \mathbb{R} \setminus \{ 1 \}$。
2. 点$x < 1$属于$U_r$当且仅当$r > x$，所以当$x < 1$时$f(x) = \max(x, 0)$，当$x \ge 1$时$f(x) = 1$。闭包条件$\overline{U_r} = (-\infty, r] \subseteq U_s$对$r < s$成立。
3. 点$s$给出$x \notin U_s$。点$r$是使得开集$X \setminus \overline{U_r}$成立$x$的条件：条件$\overline{U_r} \subseteq U_s$将$x \notin U_s$变为$x \notin \overline{U_r}$。仅有一个点我们只能知道$x \notin U_s$，而$U_s$的补集不必是开集。
:::

::: answer chk:ury-lemma
1. 集合$U_{1/4}$和$U_{3/4}$，带有$\overline{U_0} \subseteq U_{1/4} \subseteq \overline{U_{1/4}} \subseteq U_{1/2}$和$\overline{U_{1/2}} \subseteq U_{3/4} \subseteq \overline{U_{3/4}} \subseteq U_1$。
2. 取$U_r = [0, \tfrac54 + \tfrac34 r)$。则$U_0 = [0, \tfrac54)$包含$A$和$U_1 = [0, 2) = X \setminus B$，且当$r < s$时，$\overline{U_r} = [0, \tfrac54 + \tfrac34 r]$属于$U_s$。它们在$[0, \tfrac54]$上定义$f = 0$，在$[\tfrac54, 2]$上定义$f(x) = (4x - 5)/3$，在$[2, 3]$上定义$f = 1$。
3. 每个$U_{k+1}$都包含$U_k$的闭包，因此当$U_k$不是整个网格时，它至少比$U_k$多一个像素。从$U_0$到$U_{2^n}$的$2^n$步，要在$A$和$B$之间至少留出$2^n$个像素，而有限网格只有有限个像素。
:::

::: answer chk:ury-tietze
1. 在$(-\infty, 0]$上函数$F = 1$，在$[0, 1]$上$F(x) = 1 - 2x$，在$[1, \infty)$上$F = -1$。
2. 在这一步：集合$A_-$和$A_+$在$A$中是闭集；要使@thm:ury-urysohn适用，它们必须在$X$中也是闭集。
3. 在$A$上，误差$|f - S_N|$至多为$(\tfrac23)^N$，不必为$0$。和$F$是$S_N$的极限，而在$A$上误差趋于$0$，所以那里$F = f$。
:::

::: answer chk:ury-partitions
1. 函数不为$0$的集合是$(0, \pi)$，所以支撑集是$[0, \pi]$。
2. 集合$W_1, \dots, W_n$覆盖$X$，所以点$x$属于某个$W_i$。在该集合上$\psi_i(x) = 1$，而其他各项至少为$0$。
3. 商映射在每个$\mathbb{R}$的副本上是单射，而且是开映射，因此它把每个副本同胚地映到一个开集上，而这两个开集覆盖了有两个原点的直线。
:::

::: answer chk:ury-completely-regular
1. 要把@thm:ury-urysohn用于$\{ x \}$和$F$，集合$\{ x \}$必须是闭集。
2. 不是。它不满足@ex:sax-k-line中的正则性，而完全正则空间由@prop:ury-hierarchy可知是正则的。
3. 集合$\{ y \}$是闭集，且不含$x$，所以存在连续函数$f \colon X \to [0, 1]$，满足$f(x) = 0$和$f(y) = 1$。$e(x)$的坐标$f$是$0$，$e(y)$的坐标是$1$。
:::

## 练习题

::: solution exr:ury-metric-formula
这些距离是$d(x, A) = \max(x, 0)$；当$x \le 2$时$d(x, B) = 2 - x$，在$[2, 3]$上$0$，当$x \ge 3$时$x - 3$。所以在$(-\infty, 0]$上$g = 0$，在$[0, 2]$上$g(x) = x/2$，在$[2, 3]$上$g = 1$，当$x \ge 3$时$g(x) = x/(2x - 3)$。在$[3, \infty)$上，函数从$1$向$\tfrac12$下降，并始终高于$\tfrac12$。所以$\{ g < \tfrac14 \} = (-\infty, \tfrac12)$和$\{ g < \tfrac12 \} = (-\infty, 1)$。对$x > 3$，$x/(2x - 3) < \tfrac34$当且仅当$x > \tfrac92$，所以$\{ g < \tfrac34 \} = (-\infty, \tfrac32) \cup (\tfrac92, \infty)$。
:::

::: solution exr:ury-partition-03
设$\varphi_1 = 1$在$[0, \tfrac54]$上，$\varphi_1(x) = \tfrac72 - 2x$在$[\tfrac54, \tfrac74]$上，$\varphi_1 = 0$在$[\tfrac74, 3]$上，并设$\varphi_2 = 1 - \varphi_1$。两者都是取值于$[0, 1]$的连续函数。$\varphi_1$的支撑集是$[0, \tfrac74] \subseteq [0, 2)$，$\varphi_2$的支撑集是$[\tfrac54, 3] \subseteq (1, 3]$。
:::

::: solution exr:ury-supports
1. 函数恰好在不等于$0$的$(-1, 1)$上，所以支撑集是$[-1, 1]$。
2. 该函数在$0$处为$0$，并在点$1/(k\pi)$处为$k$个非零整数。它在$\mathbb{R}$中不为$0$的集合是稠密的，因此其支撑集为$\mathbb{R}$。
3. 函数恰好在不等于$0$的$(0, \infty)$上，所以支撑集是$[0, \infty)$。
:::

::: solution exr:ury-converse-proof
设$A$和$B$是不相交的闭集，$f$如题述。集合$U = f^{-1}([0, \tfrac12))$和$V = f^{-1}((\tfrac12, 1])$是开集，因为$f$连续。它们不相交；因为$A$上$f = 0$，所以$A \subseteq U$；因为$B$上$f = 1$，所以$B \subseteq V$。结合$T_1$性质，$X$是正规的。
:::

::: solution exr:ury-cr-regular
设$X$是完全正则空间，$F$是闭集，且$x \notin F$。取$f$，它在$F$上满足$f(x) = 0$和$f = 1$。则$f^{-1}([0, \tfrac12))$和$f^{-1}((\tfrac12, 1])$是互不相交的开集，分别包含$x$和$F$。结合$T_1$性质，$X$是正则的。
:::

::: solution exr:ury-extend-gap
缺口是$(-\infty, 0)$、$(0, 1)$、$(1, 2)$和$(3, \infty)$。该方法在$F = 1$上给出$(-\infty, 0]$，在$F(x) = 1 - 2x$上给出$[0, 1]$，在$F = -1$上给出$[1, 2]$，因为$f(2) = -1$，所以得到$F(x) = 2x - 5$在$[2, 3]$，以及$F = 1$在$[3, \infty)$。各部分在端点处一致，因此$F$由@thm:tmap-pasting连续，且$|F| \le 1$。第二次延拓将$1 - 2x$在$[0, 1]$上的部分替换为$\cos \pi x$，它也从$1$延伸到$-1$，并保持在$[-1, 1]$内。
:::

::: solution exr:ury-tietze-normal
设$A$和$B$是不相交的闭集。函数$f$在$A$上取值为$f = 0$，在$B$上取值为$f = 1$，由@thm:tmap-pasting知它在闭集$A \cup B$上连续，因为$A$和$B$在$A \cup B$中都是闭集。由假设，它可以延拓为连续的$F \colon X \to [0, 1]$。于是由@prop:ury-converse知$X$是正规的。
:::

::: solution exr:ury-sorgenfrey-cr
张伯伦线是一个$T_1$空间，因为它是正则的。设$F$为闭集且$x \notin F$。基本集$[x, b)$包含在开集$X \setminus F$中。定义$f = 0$在$[x, b)$上，其余地方为$f = 1$。集合$[x, b)$是开集，且它是闭集，因为其补集$(-\infty, x) \cup [b, \infty)$是开集。因此，$f$的每一个集合的原像都是$\varnothing$、$[x, b)$、其补集或$\mathbb{R}$之一，均为开集，故$f$是连续的。在$\mathbb{R}$上，集合$[x, b)$不是开集，所以$f$在该处不连续：它在$x$处跳跃。
:::

::: solution exr:ury-dyadic-compute
1. 两个集合是整列的并集。列的并集的闭包和步长仍是列的并集，因此每个$U_k$都是列的并集，该函数仅依赖于$x$。在深度$3$处，值在列$7, 20, 33, 46, 60, 73, 87$和$100$处发生变化，间隔约$13$列，在深度$6$处，每约$1.7$列发生变化。
2. 集合$U_0$是$A$的闭包，即列空间$x \le 6$。集合$U_{128}$是集合$B$的补集，即列空间$x \le 113$的补集。每一步$128$都至少增加一列，但从$7$到$113$的列数仅有$107$列。
3. 在条带之间，$d(x, A) = x - 5$和$d(x, B) = 114 - x$逐步变化，因此度量函数为$(x - 5)/109$。在深度$6$处，两函数在每一列的差值小于$0.03$，在深度$3$处约为$0.13$。这种差异来自对$1/2^n$的倍数的四舍五入，以及构造中取闭包的做法。
:::

::: solution exr:ury-lean
在乌里松函数下，$(-\infty, \tfrac12)$和$(\tfrac12, \infty)$的原像是开集。

```lean
example {X : Type*} [TopologicalSpace X] [NormalSpace X] {s t : Set X}
    (hs : IsClosed s) (ht : IsClosed t) (hd : Disjoint s t) :
    ∃ U V : Set X, IsOpen U ∧ IsOpen V ∧ s ⊆ U ∧ t ⊆ V ∧ Disjoint U V := by
  obtain ⟨f, hfs, hft, -⟩ := exists_continuous_zero_one_of_isClosed hs ht hd
  refine ⟨f ⁻¹' Set.Iio (1 / 2), f ⁻¹' Set.Ioi (1 / 2),
    isOpen_Iio.preimage f.continuous, isOpen_Ioi.preimage f.continuous, ?_, ?_, ?_⟩
  · intro x hx
    have h0 : f x = 0 := by simpa using hfs hx
    show f x < 1 / 2
    rw [h0]
    norm_num
  · intro x hx
    have h1 : f x = 1 := by simpa using hft hx
    show (1 : ℝ) / 2 < f x
    rw [h1]
    norm_num
  · rw [Set.disjoint_left]
    intro x hx hx'
    exact lt_asymm (show f x < 1 / 2 from hx) (show (1 : ℝ) / 2 < f x from hx')
```
:::

::: solution exr:ury-manifold-proof
1. 令$g_i = \varphi_i h_i$在$U_i$上，$g_i = 0$在$X \setminus \operatorname{supp} \varphi_i$上。在重叠部分$\varphi_i = 0$上，两个规则一致。这两个集合是开集，并且覆盖$X$，因为$\operatorname{supp} \varphi_i \subseteq U_i$。每个规则在其集合上连续，所以由@thm:tmap-pasting可知$g_i$连续。
2. 设$F(x) = F(y)$。由$\sum_i \varphi_i(x) = 1$可知，存在$\varphi_i(x) > 0$使得$\varphi_i(y) = \varphi_i(x) > 0$，于是$x$和$y$都在$\operatorname{supp} \varphi_i \subseteq U_i$中，由$\varphi_i(x) h_i(x) = \varphi_i(y) h_i(y)$得$h_i(x) = h_i(y)$。图卡$h_i$是单射，所以$x = y$。
3. 映射$F$是从紧空间$X$到其像集的连续双射，而像集是豪斯多夫空间。由@thm:tcpt-homeomorphism可知，它在其像集上是同胚，因此是嵌入。
:::

::: solution exr:ury-cube-proof
1. 区间$[0, 1]$是度量空间，因此由@thm:sax-metric-normal可知它是正规的，由@prop:ury-hierarchy可知它是完全正则的。乘积$[0, 1]^J$及其每一个子空间都由命题第3部分可知是完全正则的。与它们相等的拓扑空间也是如此。
2. 设$x \ne y$。集合$\{ y \}$是闭集，所以存在$f \in J$使得$f(x) = 0$且$f(y) = 1$。于是$e(x)$和$e(y)$在坐标$f$处不同。
3. 设 $y \in X$含 $p_f(e(y)) = f(y) < 1$。则 $y \in U$，因为 $f = 1$在 $U$上成立。所以 $e(U)$包含集合 $e(X) \cap p_f^{-1}([0, 1))$，该集合在 $e(X)$中是开集且包含 $e(x)$。因此 $e(U)$在 $e(X)$中是开集。映射 $e$是连续的、单射且将其像集映为开集，故它是嵌入映射。
:::

::: solution exr:ury-moore-cr
摩尔平面是$T_1$空间，因为它是正则的。圆盘$D$是满足$(u - a)^2 + (v - \varepsilon)^2 < \varepsilon^2$的点的集合，即$(u - a)^2 + v^2 < 2 \varepsilon v$。所以对$v > 0$，商$q(u, v) = ((u - a)^2 + v^2)/(2 \varepsilon v)$小于$1$的点恰好是$D$，而$f < 1$恰好发生在$\{ p \} \cup D$上。

该函数在满足$v > 0$的点处连续：那里$q$连续，且拓扑就是通常拓扑。在$p$处：以$p$为中心、半径为$\delta$的基本集是满足$(u - a)^2 + v^2 < 2 \delta v$的点的集合，在那里$q < \delta/\varepsilon$。所以在其上$f < \delta/\varepsilon$，从而$f$在$p$处连续。在轴上的另一点$(b, 0)$处，取$\delta = |b - a|/2$。在以$(b, 0)$为中心、半径为$\delta$的基本集上，有$|u - a| > \delta$和$v < 2\delta$，所以$q > \delta^2/(4 \varepsilon \delta) = \delta/(4\varepsilon)$。把半径缩小到$\eta \le \delta$：这时$v < 2\eta$且$q > \delta^2/(4 \varepsilon \eta)$，当$\eta \le \delta^2/(4\varepsilon)$时它至少为$1$。所以$f = 1$在$(b, 0)$附近成立。

因此对每个闭集$F$，只要$p \notin F$，就有基本集$\{ p \} \cup D$不含$F$，而$f$在$p$处取$0$，在$F$上取$1$。对位于轴上方的点$x$和闭集$F \not\ni x$，取一个位于轴上方且不含$F$的圆盘$B(x, s)$，并令$f(y) = \min(1, |y - x|/s)$。它关于闭半平面的通常拓扑连续，因此关于更细的摩尔拓扑也连续，并且在$F$上取$1$。
:::

::: solution exr:ury-urysohn-paper
1. 设$f$是闭集$\{ x \}$与$\{ y \}$的乌里索恩函数。像$f(X)$是连通的，并满足$0$和$1$，因此是$[0, 1]$。在每一个$t \in [0, 1]$上选取$X$中的一个点。这些点互不相同，所以$|X| \ge \mathfrak{c}$。
2. 可数空间$X$是林德勒夫空间：从开覆盖中为每个点选取一个集合。由@thm:sax-lindelof-normal可知，正则的林德勒夫空间是正规的。如果$X$连通且有两个点，则第1部分会给出$\mathfrak{c}$个点。
3. 乌里松空间是豪斯多夫空间，但不是正则的。豪斯多夫空间未必有乌里松函数，第1部分需要正规性。
:::

::: solution exr:ury-tietze-paper
1. 对于$a \in A$我们有$d(x, a) \ge d(x, A) > 0$和$f(a) \ge 1$，因此每一项至少为$1$，且$F(x) \ge 1$。每一项最多为$2 d(x, a)/d(x, A)$，而$d(x, a)$在$a \in A$上的下确界是$d(x, A)$，所以$F(x) \le 2$。
2. 设$x_0 \notin A$和$\rho = d(x_0, A) > 0$，并设$d(x, x_0) < \delta \le \rho/4$。那么对每个$a$，$d(x, a)$与$d(x_0, a)$的距离在$\delta$以内，而$d(x, A)$与$\rho$的距离在$\delta$以内，所以$d(x, A) \ge \tfrac34 \rho$。若$d(x_0, a) > 3\rho$，则称$a \in A$是远的。对远点$a$，$x$处的项至少为$(3\rho - \delta)/(\rho + \delta) > 2$，$x_0$处的项也是如此。由于两点处都有$F \le 2$，两点处的下确界就是对其余$a$取的下确界。对于这些$a$，
$$ \Big| \frac{d(x, a)}{d(x, A)} - \frac{d(x_0, a)}{d(x_0, A)} \Big| \le \frac{|d(x, a) - d(x_0, a)|}{d(x, A)} + d(x_0, a) \frac{|d(x_0, A) - d(x, A)|}{d(x, A)\, d(x_0, A)} \le \frac{4\delta}{3\rho} + \frac{4\delta}{\rho} , $$
所以$x$和$x_0$处的项之差至多为$C\delta$，其中$C = 32/(3\rho)$，因为$f \le 2$。两族函数若对应项之差至多为$C\delta$，则它们的下确界之差至多为$C\delta$。所以$|F(x) - F(x_0)| \le C\delta$，且$F$在$x_0$处连续。
3. 取$\eta > 0$，使对满足$a \in A$的$|f(a) - f(a_0)| < \varepsilon/2$有$d(a, a_0) < \eta$，并令$\delta \le \eta/3$。满足$d(x, a_0) < \delta$的点$x \in A$都满足$|F(x) - f(a_0)| < \varepsilon/2$。取$x \notin A$，使$d(x, a_0) < \delta$成立，从而$d(x, A) < \delta$。下界：满足$d(a, a_0) < \eta$的项至少为$f(a) > f(a_0) - \varepsilon/2$；满足$d(a, a_0) \ge \eta$的项有$d(x, a) \ge \eta - \delta \ge 2\delta$，所以它至少为$2 \ge f(a_0)$。因此$F(x) \ge f(a_0) - \varepsilon/2$。上界：取$a \in A$使$d(x, a) < (1 + \varepsilon/8)\, d(x, A)$成立，当$\varepsilon < 8$时它小于$2\delta$。于是$d(a, a_0) < 3\delta \le \eta$，所以$f(a) < f(a_0) + \varepsilon/2$，而$a$处的项小于$(f(a_0) + \varepsilon/2)(1 + \varepsilon/8) \le f(a_0) + \varepsilon/2 + \varepsilon/4 + \varepsilon^2/16$，当$\varepsilon < 4$时它小于$f(a_0) + \varepsilon$。因此$|F(x) - F(a_0)| < \varepsilon$。
:::
