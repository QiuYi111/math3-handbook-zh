---
title: 答案与解法
---

## 自测

::: answer chk:expo-opening
1. 这里$\sqrt{n - 1} = \sqrt{399} \approx 19.97$，所以区间为$\mathbb{E}[\chi(G)] \pm 39.95$。它成立的概率至少为$1 - 2e^{-2} \approx 0.729$。
2. 均值为$\binom{400}{3} p^3$，其中$p = 400^{-0.9}$，约等于$0.998$。均值为此的泊松计数取值为0的概率约为$e^{-1} \approx 0.37$，因此大部分样本中不应有三角形。但全部1000个样本都有$\chi = 3$，所以其中许多样本必然含有比三角形更长的奇环。
3. 步骤$Y_i - Y_{i-1}$是：把$f$在两个仅顶点$i$处的边不同的图上的取值之差，对未暴露部分取平均。每个这样的差至多为1，因此它们的平均也至多为1。
:::

::: answer chk:expo-exposure
1. $X_0$是$X_1$两个值的平均，所以$X_1 = 2 \cdot 151/64 - 81/32 = 35/16$。
2. 两个答案都是“否”。两个孤立顶点之间的一条边会去掉这两个顶点。$v$与$k$个孤立顶点之间的边会去掉其中$k + 1$个。
3. 取$c_k = 1$和$C = 100$，则每条尾的概率至多为$e^{-2 \cdot 225/100} = e^{-4.5} \approx 0.0111$。
:::

::: answer chk:expo-chromatic
1. $Y(G) = 0$表示$G$本身可以用$u$种颜色着色，即$\chi(G) \le u$。
2. $\lambda = \sqrt{\ln(100)/2} \approx 1.517$，且$c = 2\lambda \approx 3.035$。
3. 当$p = 1/2$时，以高概率$G(n, 1/2)$包含不可3着色的$K_4$。
:::

::: answer chk:expo-applications
1. 由$2e^{-2\lambda^2} = 0.05$得$\lambda = \sqrt{\ln(40)/2} \approx 1.358$，窗宽为$\mathbb{E}\alpha(G) \pm 1.358 \sqrt{99} \approx \pm 13.5$。
2. 对$\varepsilon = 1$得到$\lambda = 0$和$w = 0$，但@thm:expo-bounded-differences要求$t > 0$，而证明中的严格不等式不成立。
3. $A$的测度约为$0.01216 \ge 0.01$，所以取$\varepsilon = 0.01$。半径为$\sqrt{800 \ln 100} \approx 60.70$。权重至少为238的点到$A$的距离至少为61，所以这些点的测度至多为$0.01$。它们的实际测度约为$8.5 \cdot 10^{-5}$。
:::

::: answer chk:expo-talagrand
1. $U_A(x)$只有一个向量$u(x, y)$，所以$V_A(x) = \{u(x, y)\}$，其长度等于其中1的个数的平方根。
2. 不行，因为$n \ge 3$。要取到值$f(y) \ge 1$，孤立顶点处的所有$n - 1$对都必须不存在，而满足$|I| \le 1$的集合$I$无法做到这一点。
3. 是的：$s$次正面试验可以证明$X \ge s$，且$X$是Lipschitz常数为1的Lipschitz函数。当$N$为偶数时，中位数为$m = N/2$，且$\mathbb{P}(X \le N/2 - t\sqrt{N/2}) \le 2e^{-t^2/4}$。对同一事件，Hoeffding不等式给出$e^{-t^2}$，所以这里该推论的量级正确，但常数较差。
:::

::: answer chk:expo-lis
1. $100^{40}/(40!)^2 \approx 1.50 \cdot 10^{-16}$，而较弱的形式给出$(e^2/16)^{40} \approx 3.79 \cdot 10^{-14}$。
2. 两条尾分别为$e^{-u^2/(4m)}$和$e^{-u^2/(4(m + u))}$。要得到与$m_n$无关的$s = u/n^{1/4}$的界，证明需要$m_n$的一个阶为$\sqrt{n}$的上界。
3. 由$4e^{-s^2/16} = 0.01$得$s = 4\sqrt{\ln 400} \approx 9.791$，它不超过$n^{1/4} = 10$。半宽为$s n^{1/4} \approx 97.91$。
:::

::: answer chk:expo-limits
1. $\sqrt{10^6} = 1000$，且$10^6/(2 \log_2 10^6) \approx 25086$。窗宽约为其值的4%，因此无法给出该值。
2. 一对顶点位于$n - 2$个$K_n$的三角形中，给定这对顶点时，每个三角形出现的概率为$p^2 = 1/n$。所以均值为$(n - 2)/n < 1$，但最坏情况为$n - 2$。
:::

## 解答与提示

::: solution exr:expo-triangles
一对顶点位于$n - 2$个$K_n$的三角形中，一个顶点位于$\binom{n - 1}{2}$个三角形中，所以$c = n - 2$且$c' = \binom{n - 1}{2}$。把$K_n$与去掉了$K_n$的一条边或去掉了一个顶点处所有边的图比较，可知两者都能取到。边暴露有$N = \binom{n}{2}$个坐标，给出大小为$(n - 2)\sqrt{N}$的窗口。顶点暴露有$n - 1$个坐标，即对$2 \le i \le n$的从顶点$i$到$[i - 1]$的对，给出$\binom{n - 1}{2} \sqrt{n - 1}$。后者与前者的比值是$(n - 1)/\sqrt{2n}$，当$n \ge 4$时大于1。所以当$n \ge 4$时边暴露给出的窗口较小，当$n = 3$时顶点暴露给出的窗口较小。
:::

::: solution exr:expo-independence-lipschitz
设$H'$是$H$再加一条边$\{a, b\}$。$H'$中的独立集在$H$中仍独立，所以$\alpha(H') \le \alpha(H)$。若$I$在$H$中独立，则$I \setminus \{a\}$在$H'$中独立，所以$\alpha(H') \ge \alpha(H) - 1$。对两个顶点，空图有$\alpha = 2$，而$K_2$有$\alpha = 1$。对$\chi$，把$H'$的一个着色看作$H$的着色，或在$a$处用一种新颜色把它扩展到$H$，就得到$H'$的着色，所以$\chi(H) \le \chi(H') \le \chi(H) + 1$。同样这两个图有$\chi = 1$和$\chi = 2$。
:::

::: solution exr:expo-azuma-hundred
@prop:mart-azuma的第1部分给出$e^{-s^2/200}$，并且当$s \ge \sqrt{200 \ln 100} \approx 30.35$时有$e^{-s^2/200} \le 0.01$。@thm:expo-bounded-differences结合$c_k = 1$给出$e^{-2s^2/100}$，当$s \ge \sqrt{50 \ln 100} \approx 15.17$时它至多为$0.01$，是前一个值的一半。
:::

::: solution exr:expo-clique-three
空图的团数为1，三角形为3，其余6个图为2，所以$X_0 = (1 + 12 + 3)/8 = 2$。若第一对顶点之间有边，则另外两对给出$2, 2, 2, 3$，所以$X_1 = 9/4$。否则它们给出$1, 2, 2, 2$，所以$X_1 = 7/4$。$9/4$与$7/4$的平均为2。
:::

::: solution exr:expo-which-lipschitz
设$n \ge 2$。边数恰好改变1。孤立顶点数至多改变2，两个孤立顶点之间的一条边可以达到2。每个顶点的度至多改变1，所以最大度也至多改变1，且空图与$K_2$相差1。一条边至多把两个连通分支合并成一个，所以连通分支数至多改变1，同样这两个图达到这一界。所以$c = 1, 2, 1, 1$。
:::

::: solution exr:expo-vertex-edges
设$G_i$是$G$在$[i]$上的诱导子图。给定$[i]$内的顶点对后，其余$N - \binom{i}{2}$个顶点对各以概率$p$是边，所以$Y_i = e(G_i) + (N - \binom{i}{2}) p$。于是$Y_i - Y_{i-1} = d_i - (i - 1)p$，其中$d_i$是从$i$到$[i - 1]$的边数。由于$0 \le d_i \le i - 1$，这一步落在区间$[-(i - 1)p, (i - 1)(1 - p)]$内，其长度为$i - 1$。在顶点坐标上使用@thm:expo-bounded-differences，取$c_i = i - 1$，得到$C = \sum_{i=1}^{n-1} i^2 = (n - 1) n (2n - 1)/6$，即大小为$n^{3/2}$的窗口。边暴露给出$\sqrt{N}$，大小为$n$，更好。
:::

::: solution exr:expo-from-azuma
步骤$M_k - M_{k-1}$是$x \in \Omega_k$上对$g_k(\xi_1, \dots, \xi_k) - g_k(\xi_1, \dots, \xi_{k-1}, x)$取的平均，每一项的绝对值至多为$c_k$。所以$|M_k - M_{k-1}| \le c_k$，且@prop:mart-azuma的第1部分给出$\mathbb{P}(Z - \mathbb{E}Z \ge t) \le e^{-t^2/(2C)}$。当$t = \lambda\sqrt{C}$时这等于$e^{-\lambda^2/2}$，而在@eq:expo-bounded-differences中是$e^{-2\lambda^2}$。对水平$\varepsilon$，前者需要$\lambda = \sqrt{2 \ln(1/\varepsilon)}$，后者需要$\sqrt{\ln(1/\varepsilon)/2}$，是前者的一半。
:::

::: solution exr:expo-clique-windows
团数关于边和关于顶点都是Lipschitz的。@cor:expo-graph-lipschitz的第1部分给出$\mathbb{P}(|\omega - \mathbb{E}\omega| \ge \lambda\sqrt{N}) \le 2e^{-2\lambda^2}$，这是一个大小为$n/\sqrt{2}$的窗口，当$\lambda > \sqrt{2}$时大于$n$，并且由于$\omega \le n$而毫无用处。第2部分给出$\lambda\sqrt{n - 1}$，仍远大于$\omega \approx 2\log_2 n$。@thm:smm-clique-two-point表明$\omega$以趋于1的概率只取两个值。这里二阶矩法胜出，因为它用到了团数的精确分布。
:::

::: solution exr:expo-distinct-values
若$X(y) \ge s$，选取$s$个$y$值互不相同的位置。任何在这些位置上与$y$一致的$z$至少有$s$个互不相同的值，所以$X$是可证明的。改变一个$\xi_i$至多删去一个值并增加一个值，所以$X$至多改变1。对于整数中位数$m \ge 1$，@cor:expo-median给出$\mathbb{P}(X \le m - t\sqrt{m}) \le 2e^{-t^2/4}$，并且当$b - t\sqrt{b} \ge m$时$\mathbb{P}(X \ge b) \le 2e^{-t^2/4}$。由于$X \le K$，尺度至多为$\sqrt{K}$，而@thm:expo-bounded-differences给出$\sqrt{N}$。当$K$远小于$N$时，前者更好。
:::

::: solution exr:expo-lis-compute
测验`TestScan`在`examples/D4/lis/lis_test.go`中用`Stats(n, 400, n)`做这项计算。样本$k$使用生成器`rand.NewPCG(n, k)`，所以种子是$n$。测验检查下面这些：均值、中位数和离散程度，离散程度除以$n^{1/4}$会下降，离散程度除以$n^{1/6}$介于$0.7$和$1$之间。

| $n$ | 平均数 | 中位数 | 标准差 | 标准差$/n^{1/4}$ | 标准差$/n^{1/6}$ |
| --- | --- | --- | --- | --- | --- |
| $10^3$ | 57.875 | 58 | 2.52 | 0.448 | 0.796 |
| $10^4$ | 192.2425 | 192 | 4.14 | 0.414 | 0.892 |
| $10^5$ | 621.245 | 621 | 6.34 | 0.356 | 0.930 |

与$n^{1/4}$的比值下降，与$n^{1/6}$的比值保持在$0.79$和$0.93$之间。因此，巴伊克、德伊夫特和约哈恩的尺度$n^{1/6}$与样本相符，而@thm:expo-lis的窗口过大。均值低于$2\sqrt{n}$，即$63.25$、$200$和$632.46$。
:::

::: solution exr:expo-lean-azuma
Mathlib 在每一步用一个参数$c_i$证明这个不等式。取常数$c_i = c$时，参数之和为$nc$，而`simp`会化简这个和。

```lean
import Mathlib.Probability.Moments.SubGaussian

open MeasureTheory ProbabilityTheory Real
open scoped NNReal

/-- Azuma-Hoeffding with the same parameter `c` at each step: if `Y 0` and each later increment,
given the past, have a sub-Gaussian mgf with parameter `c`, then the sum of the first `n` terms is
at least `ε` with probability at most `exp (-ε ^ 2 / (2 * (n * c)))`. -/
example {Ω : Type*} {mΩ : MeasurableSpace Ω} [StandardBorelSpace Ω] {μ : Measure Ω}
    [IsProbabilityMeasure μ] {ℱ : Filtration ℕ mΩ} {Y : ℕ → Ω → ℝ} {c : ℝ≥0}
    (h_adapted : StronglyAdapted ℱ Y) (h0 : HasSubgaussianMGF (Y 0) c μ) (n : ℕ)
    (h_subG : ∀ i < n - 1, HasCondSubgaussianMGF (ℱ i) (ℱ.le i) (Y (i + 1)) c μ)
    {ε : ℝ} (hε : 0 ≤ ε) :
    μ.real {ω | ε ≤ ∑ i ∈ Finset.range n, Y i ω} ≤ exp (-ε ^ 2 / (2 * ((n : ℝ) * c))) := by
  have h := measure_sum_ge_le_of_hasCondSubgaussianMGF (cY := fun _ ↦ c) h_adapted h0 n h_subG hε
  simpa [Finset.sum_const, Finset.card_range, nsmul_eq_mul] using h
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

::: solution exr:expo-cube-half
映射$x \mapsto (1 - x_1, \dots, 1 - x_n)$把含 1 的个数多于$n/2$的点映到含 1 的个数少于$n/2$的点，所以这些点至多占立方体的一半，$A$至少有$2^{n-1}$个点。从$x$到$A$，在$|x| > n/2$成立的条件下，至少有$|x| - n/2$个 1 要变成 0，而这么多个也确实足够。所以由$d_H(\xi, A) \ge r$和$r > 0$可得$|\xi| - n/2 \ge r$，再由@thm:hoeffding得到$e^{-2r^2/n}$。当$r = \sqrt{n \ln(1/\varepsilon)/2}$时，这个值至多为$\varepsilon$。对$\varepsilon \le 1/2$，@thm:expo-cube适用，得到$\sqrt{2n \ln(1/\varepsilon)}$，是其两倍。对$\varepsilon = 1/2$和$n = 100, 400, 10^4$，两个半径分别为$11.77$和$5.89$、$23.55$和$11.77$以及$117.74$和$58.87$。
:::

::: hint exr:expo-five-values
一个不能被$k$染色的最小集合$T$有$t \ge k + 1$个顶点，最小度至少为$k$，所以至少有$kt/2$条边。仿照@lem:expo-three-colorable的证明。$t$次幂的底数至多是常数倍的$n t^{k/2 - 1} p^{k/2} \le c' n^{1/2 + k/4 - \alpha k/2}$，且指数对$\alpha > 1/2 + 1/k$为负。当$k = 4$时，在@thm:expo-shamir-spencer的证明中用 4 种新颜色。
:::

::: hint exr:expo-talagrand-hamming
在$a_i = 1/\sqrt{N}$下使用@lem:expo-weights。于是$\mathbb{P}(A) \, \mathbb{P}(d_H(\xi, A) \ge r) \le e^{-r^2/(4N)}$。对$\mathbb{P}(A) \ge \varepsilon$，当$r = \sqrt{8N \ln(1/\varepsilon)}$时，这个值至多为$\varepsilon$，是@thm:expo-cube的半径的两倍。
:::

::: hint exr:expo-lcs-talagrand
在@thm:expo-certifiable的证明中，由$|I| \le rb$和$k \ge t\sqrt{rb}$得到$k/\sqrt{|I|} \ge t$。长度为$s$的公共子序列由其$2s$个字母确定，改动一个字母会使长度至多变化 1。长度的量级为$n$，所以尺度$\sqrt{rb}$的量级也是$\sqrt{n}$，与 P3 中相同。
:::

::: hint exr:expo-matching
$s$对$s$条不相交边证明了$\nu \ge s$。当$p = n^{-3/2}$时，边数的均值约为$\sqrt{n}/2$，且其中很少有边相交。所以$\nu$的中位数具有$\sqrt{n}$的量级，而@cor:expo-median的窗口具有$n^{1/4}$的量级，与之相对的是$\sqrt{N}$，其量级为$n$。
:::

::: hint exr:expo-bounded-values
该论文给出了依赖于$\alpha$的取值个数的一个界。把给小集合$S$着色的步骤与@exr:expo-five-values作比较。
:::

::: hint exr:expo-talagrand-general
该论文用同样的对维度的归纳法证明了这个不等式。找出到凸包的距离，以及归纳法所用的微积分引理。
:::
