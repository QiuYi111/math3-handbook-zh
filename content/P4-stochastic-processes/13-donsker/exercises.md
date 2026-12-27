---
title: 练习
---

::: exercise exr:dnsk-separable {level=1}
不借助 Stone–Weierstrass 定理，证明 $C[0, 1]$ 可分。使用分段线性函数，其节点 $\frac kn$ 取有理值。
:::

::: exercise exr:dnsk-continuous {level=1}
这些泛函在 $C[0, 1]$ 中的哪些路径上连续？$B$ 几乎必然是这样的路径吗？

1. $h(x) = \int_0^1 x(t)^2 \, dt$
2. $h(x) = \mathbf{1}\{\max_t x(t) \ge 1\}$
3. $h(x) = \mathbf{1}\{x(t) = 0 \text{ for some } t \in [\frac12, 1]\}$
:::

::: exercise exr:dnsk-minimum {level=1}
步长在$[-\sqrt 3, \sqrt 3]$上均匀分布。求$\mathbb{P}(\min_{k \le n} S_k \ge -\sqrt n)$和$\mathbb{P}(\min_{k \le n} S_k \le -2 \sqrt n)$的极限。
:::

::: exercise exr:dnsk-converse {level=2}
1. 设 $X_n \Rightarrow X$ 在 $C[0, 1]$ 上成立。利用映射定理和 @thm:dnsk-tightness，证明 $X_n$ 的分布是紧的。
2. 设 $T$ 在 $[0, 1]$ 上服从均匀分布，且设 $X_n(t) = \max(0, 1 - n \lvert t - T \rvert)$。证明有限维分布收敛于路径 $0$ 的分布。该序列是否紧？
:::

::: exercise exr:dnsk-half {level=2}
设 $\widetilde{W}_n$ 如 @thm:dnsk-donsker 中所述。

1. 证明 $\mathbb{P}(S_n > 0, \, S_{2n} > 0) \to \frac38$。
2. 证明 $\frac{1}{\sigma^2 n^2} \sum_{k=1}^n S_k^2 \Rightarrow \int_0^1 B_t^2 \, dt$，并求极限的均值。
:::

::: exercise exr:dnsk-etemadi {level=2}
设$\xi_1, \ldots, \xi_n$相互独立，且对矩无任何条件。Etemadi不等式指出，对于$\lambda > 0$
$$ \mathbb{P}\big(\max_{k \le n} \lvert S_k \rvert \ge 3 \lambda\big) \le 3 \max_{k \le n} \mathbb{P}(\lvert S_k \rvert \ge \lambda) . $$

1. 证明它。按满足 $\lvert S_k \rvert \ge 3 \lambda$ 的第一个 $k$ 分情况讨论。
2. 由@lem:dnsk-maximal推导出第二部分。
:::

::: exercise exr:dnsk-joint {level=2}
设 $\sigma = 1$ 和 $M_n = \max_{k \le n} S_k$。证明 $(M_n, S_n) / \sqrt n$ 依分布收敛，并求 $\mathbb{P}(M_n \ge \sqrt n, \, S_n \le 0)$ 的极限。
:::

::: exercise exr:dnsk-uniform-embedding {level=2}
将均匀分布的规律嵌入$[-1, 1]$，如@thm:dnsk-skorokhod-embedding所示。

1. 求$(U, V)$的密度，并验证其积分等于$1$。
2. 计算 $\mathbb{P}(V > \frac12)$。为什么它大于 $\frac12$？
3. 证明 $\tau$ 不超过从 $(-1, 1)$ 出发的退出时间。求 $\mathbb{E}[\tau]$。
:::

::: exercise exr:dnsk-last-zero {level=2}
设$S$为步长为$\pm 1$的简单游走。

1. 用@lem:dnsk-simple-walk证明$\mathbb{P}(S_1 \ge 0, \ldots, S_{2m} \ge 0) = u_{2m}$，并证明$\mathbb{P}(S_1 \ne 0, \ldots, S_{2m} \ne 0) = u_{2m}$。
2. 设$2k$为$S$在时间$2n$之前的最后一个零点时刻。证明其分布律为$u_{2k} u_{2n-2k}$、$0 \le k \le n$。
:::

::: exercise exr:dnsk-bounded-steps {level=3}
1. 设$X_n$为$C[0, 1]$中的随机元素，满足$X_n(0) = 0$，对每个$\varepsilon > 0$都成立。
$$ \lim_{\delta \to 0} \limsup_{n \to \infty} \ \sup_{0 \le s \le 1 - \delta} \frac1\delta \, \mathbb{P}\big(\max_{s \le t \le s + \delta} \lvert X_n(t) - X_n(s) \rvert \ge \varepsilon\big) = 0 . $$
证明它们的分布族是紧的。
2. 设$\xi_1, \xi_2, \ldots$相互独立，可以服从不同的分布，均值为$0$，方差为$1$，且$\lvert \xi_k \rvert \le c$。按@def:dnsk-rescaled-walk中的方式用它们的和定义$\widetilde{W}_n$，其中$\sigma = 1$。证明$\widetilde{W}_n \Rightarrow B$。
:::

::: exercise exr:dnsk-exponential-ks {level=3}
设$E_1, E_2, \ldots$为相互独立的指数随机变量，均值为$1$，并设$T_k = E_1 + \cdots + E_k$。

1. 证明$(T_1, \ldots, T_n) / T_{n+1}$的分布与$n$个相互独立的$[0, 1]$上均匀分布点的顺序统计量$(U_{(1)}, \ldots, U_{(n)})$相同。
2. 设$F_n$为这些点的经验分布函数，且$D_n = \sup_t \lvert F_n(t) - t \rvert$。证明$\lvert D_n - \max_{i \le n} \lvert U_{(i)} - \frac{i}{n+1} \rvert \rvert \le \frac{1}{n+1}$。
3. 由@thm:dnsk-donsker推得$\sqrt n \, D_n \Rightarrow \max_{t \le 1} \lvert B_t - t B_1 \rvert$。
:::

::: exercise exr:dnsk-embedding-rate {level=3}
设$\mathbb{E}[\xi_1^4] < \infty$且$\sigma = 1$，并设$\tau_n$如@thm:dnsk-skorokhod-embedding所述。

1. 证明$\mathbb{E}[\tau_1^2] \le 4 \, \mathbb{E}[\xi_1^4]$。利用鞅$B_t^4 - 6 t B_t^2 + 3 t^2$和柯西-施瓦茨不等式。
2. 对每一个$\eta > 0$，都存在一个$C$，使得对所有$n$都有$\mathbb{P}(\lvert B_{\tau_n} - B_n \rvert > C n^{1/4}) \le \eta$。
:::

::: exercise exr:dnsk-limit-points {level=3}
几乎必然地，$S_n / (\sigma \psi(n))$的极限点集合是区间$[-1, 1]$。
:::

::: exercise exr:dnsk-donsker-paper {level=4 source=donsker1951}
阅读 Donsker 的论文 @donsker1951。

1. 他在哪些条件下、对哪些泛函陈述了他的定理？与@cor:dnsk-functionals比较。
2. 他用到紧性了吗？他论文中的哪一步起到了@lem:dnsk-maximal的作用？
:::

::: exercise exr:dnsk-strassen {level=4 source=strassen1964}
1. 设 $\sigma = 1$ 和 $S_k = B_{\tau_k}$。证明 $\max_{k \le n} \lvert S_k - B_k \rvert / \psi(n) \to 0$ 几乎必然成立。
2. 设$x_n$为路径$x_n(t) = \sqrt n \, \widetilde{W}_n(t) / \psi(n)$，取值于$C[0, 1]$。阅读 Strassen 的论文@strassen1964。在@exr:dnsk-limit-points中，哪一族路径代替了那个区间？
:::

::: exercise exr:dnsk-distance {level=2 compute=true}
计算$a$中$\mathbb{P}(\max_{k \le n} S_k \le a \sqrt n)$与$2 \Phi(a) - 1$之间的最大距离，对$n = 10, 100, 1000$分别计算。步长为$\pm 1$时精确计算，步长为$E - 1$时用模拟计算。这个距离以多快的速度减小？在哪里取到？
:::

::: exercise exr:dnsk-lean {level=2 lean=true}
在 Lean 中证明$C[0, 1]$上概率分布的 Prokhorov 定理：一族分布是紧的，当且仅当它的闭包是紧的。Mathlib 中已有一般空间情形下两个方向的证明。

```lean
import Mathlib.MeasureTheory.Measure.Prokhorov
import Mathlib.MeasureTheory.Constructions.BorelSpace.ContinuousMap
import Mathlib.Topology.ContinuousMap.Compact
open MeasureTheory

example [MeasurableSpace C(unitInterval, ℝ)] [BorelSpace C(unitInterval, ℝ)]
    (S : Set (ProbabilityMeasure C(unitInterval, ℝ))) :
    IsTightMeasureSet {((μ : ProbabilityMeasure C(unitInterval, ℝ)) :
      Measure C(unitInterval, ℝ)) | μ ∈ S} ↔ IsCompact (closure S) := by
  sorry
```
:::

::: exercise exr:dnsk-change-point {level=2 compute=true}
设$x_1, \ldots, x_n$独立同分布，方差为$\sigma^2 \in (0, \infty)$，$S_k$为其部分和。设$R_n = \max_{k \le n} \lvert S_k - \frac kn S_n \rvert / (\hat\sigma \sqrt n)$，其中$\hat\sigma^2 = \frac1n \sum_{k \le n} \big(x_k - \frac1n S_n\big)^2$。

1. 证明$R_n \Rightarrow \max_{t \le 1} \lvert B_t - t B_1 \rvert$。均值不必是$0$。
2. 取@ex:ppp-coal中煤矿事故之间的$190$个间隔。计算$R_n$以及最大值对应的指标$k$。这些间隔服从同一种分布吗？
:::
