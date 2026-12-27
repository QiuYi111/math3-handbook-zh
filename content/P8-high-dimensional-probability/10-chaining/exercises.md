---
title: 练习
---

::: exercise exr:chn-two-points {level=1}
设$T$有两个点，距离为$a > 0$，并设$(X_t)$是以规范度量$d$为中心化的高斯过程。计算$\mathbb{E} \sup_t X_t$，以及@thm:chn-dudley用因子$4 \sqrt2$得到的两个界。
:::

::: exercise exr:chn-line {level=1}
1. 对于$\varepsilon = \frac12$，求@eq:chn-line-cover中所需球的最少个数对应的球心。
2. 对于$d(s, t) = \lvert s - t \rvert^b$（其中$A > 0$和$0 < b \le 1$），求$N([0, A], d, \varepsilon)$。证明对每个$b$，熵积分都有限。
:::

::: exercise exr:chn-zero {level=1}
设$(X_t)$对$d$具有亚高斯增量。

1. 若$d(s, t) = 0$，证明几乎必然有$X_s = X_t$。
2. 设对所有$s, t \in T$都有$d(s, t) = 0$。是否几乎必然对所有$s, t \in T$都有$X_s = X_t$？
:::

::: exercise exr:chn-diameter {level=1}
证明若$T$有界，则$\int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon \le 2 \int_0^{\Delta(T)/2} \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon$。再证明对任意含两点的集合$T$，等号成立。
:::

::: exercise exr:chn-sum-integral {level=2}
设$\varepsilon_k = 2^{-k} \Delta(T)$，$S = \sum_{k \ge 1} \varepsilon_k \sqrt{\log N(T, d, \varepsilon_k)}$和$J = \int_0^{\Delta(T)/2} \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon$。

1. 证明$J \le S \le 2J$。
2. 取固定$q \in (0, 1)$的半径为$q^k \Delta(T)$的网。在@thm:chn-dudley的证明中，哪个因子替代了$4 \sqrt2$，以及哪一个$q$最优？
:::

::: exercise exr:chn-separable {level=2}
证明@prop:chn-separable。对于$t \in T$和结果$\omega$，设$C_t(\omega)$为$[-\infty, \infty]$中所有由满足$s_k \in D$和$s_k \to t$的序列$X_{s_k}(\omega)$构成的极限组成的集合。

1. 证明$C_t(\omega)$是闭集且非空，且$X_t \in C_t$几乎必然成立。
2. 若$X_t \in C_t$，则令$\tilde X_t = X_t$；否则令$\tilde X_t$为$C_t$的最大元素。证明这是可分离的版本。
3. 证明关于上确界的期望的命题。
:::

::: exercise exr:chn-lipschitz-lower {level=2}
证明@prop:chn-lipschitz-entropy中的下界。在满足$m = \lfloor \frac{1}{4 \varepsilon} \rfloor$的$\frac1m$个等长区间中，每个区间上放置一个高度为$\frac{1}{2m}$的帐篷，或者什么都不放。
:::

::: exercise exr:chn-cross {level=2}
设$K = \{ x \in \mathbb{R}^n : \sum_i \lvert x_i \rvert \le 1 \}$，且$n \ge 2$。证明$K$的熵积分至多为$C (\log n)^{3/2}$。当$\varepsilon \ge \frac1n$时用@lem:gcp-maurey，当$\varepsilon$更小时用@prop:rmn-volume。将结果与$w(K)$比较。
:::

::: exercise exr:chn-monotone {level=2}
设$\mathcal{M}$为不减函数$f : [0, 1] \to [0, 1]$的类。

1. 证明 $N(\mathcal{M}, \lVert \cdot \rVert_\infty, \varepsilon) = \infty$ 对于 $\varepsilon \le \frac12$。
2. 写出$f(x) = \int_0^1 \mathbf{1}\{f(x) > u\} \, du$，并对$[0, 1]$上的任意法则$P$证明$\mathbb{E} \sup_{f \in \mathcal{M}} \lvert P_N f - Pf \rvert \le 1.26/\sqrt N$。
:::

::: exercise exr:chn-two-sided {level=3}
证明@prop:chn-two-sided中的右不等式。设$\Delta = \Delta(T) > 0$。

1. 证明 $S \ge \frac12 \Delta \sqrt{\log 2}$。
2. 将$(0, \Delta/n)$上的熵积分用常数乘以$\Delta$来界住，将$(\Delta/n, \Delta/2)$上的熵积分用$S \log n$来界住。
:::

::: exercise exr:chn-cube {level=3}
证明@prop:chn-higher-dimension中关于$n = 3$的第2部分。

1. 将立方体切成$m^3$个单位格，并把格心处的值取整。证明：当$0 < \varepsilon \le \sqrt3$时，$\log N(\mathcal{F}_3, \lVert \cdot \rVert_\infty, \varepsilon) \le C \varepsilon^{-3}$成立。
2. 证明@eq:chn-truncated，并推导出$E_N \le C N^{-1/3}$。
3. 设$P$为均匀分布。证明$E_N \ge \frac15 N^{-1/3}$。
:::

::: exercise exr:chn-psi1 {level=3}
设$(X_t)_{t \in T}$是中心化过程，满足$\lVert X_s - X_t \rVert_{\psi_1} \le K d(s, t)$，且$T$有界。

1. 用@prop:sgv-orlicz-maximum证明$\mathbb{E} \sup_t X_t \le 4 K \int_0^{\Delta(T)/2} \log ( 1 + N(T, d, \varepsilon) ) \, d\varepsilon$。
2. 设 $\log N(T, d, \varepsilon) \le C \varepsilon^{-a}$。对于哪些 $a > 0$，该积分是有限的？
3. 找出一个例子，说明$\log$不能被$\sqrt{\log}$替代。
:::

::: exercise exr:chn-moments {level=3}
设$p \ge 1$和$\mathbb{E} \lvert X_s - X_t \rvert^p \le d(s, t)^p$对所有$s, t \in T$成立。设$T$有界，且$N(T, d, \varepsilon) \le A \varepsilon^{-a}$对$0 < \varepsilon \le \Delta(T)$成立，其中$0 < a < p$。

1. 设$\mathbb{E} \lvert Z_i \rvert^p \le r^p$对$i \le M$成立。证明$\mathbb{E} \max_i \lvert Z_i \rvert \le M^{1/p} r$。
2. 设$F \subseteq T$为有限值且$0 < \eta \le \delta \le \Delta(T)$。证明存在仅依赖于$A$、$a$和$p$的常数$C$，使得
$$ \mathbb{E} \max_{s, t \in F, \; d(s, t) < \eta} \lvert X_s - X_t \rvert \le C \big( \delta^{1 - a/p} + \eta \, \delta^{-2a/p} \big) . $$
从半径为$\delta$的网开始。对每一对出现的末端点，选出一对$(s, t)$。
3. 由此推出，存在路径连续的版本。
:::

::: exercise exr:chn-cosines {level=3}
设$\delta > 0$且$\sum_{k \ge 2} a_k^2 (\log k)^{1+\delta} < \infty$，并设$X_t = \sum_{k \ge 1} a_k g_k \cos kt$对$t \in [0, 2\pi]$。

1. 证明当$k \ge 1$且$0 < h \le \frac12$时，$\min(4, k^2 h^2) \le C_\delta \big( \frac{\log(k+1)}{\log(1/h)} \big)^{1+\delta}$成立。
2. 给出$d(s, t)$的界和覆盖数的界，并证明$(X_t)$有路径连续的版本。
3. 对哪些$b \ge 0$，这适用于$a_k = k^{-1/2} (\log k)^{-b}$、$k \ge 2$？
:::

::: exercise exr:chn-ellipsoid {level=3}
设$\mathcal{E}$为由@eq:chn-ellipsoid和$n \ge 2$确定的椭球。

1. 证明当$1 \le m \le n$时，$N(\mathcal{E}, \varepsilon) \ge \varepsilon^{-m} (m!)^{-1/2}$成立。利用到前$m$个坐标的投影。
2. 证明$\log N(\mathcal{E}, \frac{1}{2 \sqrt m}) \ge m \log 2$，且熵积分至少为$\frac17 \log n$。
:::

::: exercise exr:chn-stationary {level=4 source=fernique1975}
设$T$为有限交换群，$(X_t)_{t \in T}$为中心化高斯过程，且对所有$s, t, v$有$d(s + v, t + v) = d(s, t)$。我们证明$T$的熵积分至多为$C \, \mathbb{E} \sup_t X_t$。设$B(r) = \{ t : d(t, 0) < r \}$，$F(r) = \mathbb{E} \sup_{t \in B(r)} X_t$，$L(r) = \log N(T, d, r)$。

1. 设$0 < \sigma \le \frac14$，且$t_1, \ldots, t_M \in B(r/2)$中任意两点之间的距离至少为$a$，其中$a \le r$。利用@thm:gcp-sudakov和@thm:lsi-herbst证明$F(r) \ge c \, a \sqrt{\log M} - 2 \sigma a \sqrt{\log M} + F(\sigma a)$。
2. 证明$\log N(B(r/2), d, a) \ge L(a) - L(r/2)$。由此推出：存在通用的$\sigma$和常数$c' > 0$，使得当$a \le r/2$时，$F(r) \ge c' a \sqrt{L(a) - L(r/2)} + F(\sigma a)$成立。
3. 取$a = \frac14 \sigma r$并迭代。差值$L(a) - L(r/2)$会留下空隙。用第二轮迭代填补这些空隙，并证明该结论。
4. 设$X_t = \sum_k a_k ( g_k \cos kt + g_k' \sin kt )$，其中只有有限项非零。证明这一过程在$T = [0, 2\pi)$上的命题成立，常数相同，至多相差因子$2$。
:::

::: exercise exr:chn-compute {level=2 compute=true}
设$T_n$由@prop:chn-gap的前$n$个点组成，并令$a_k = (1 + \log k)^{-1/2}$。

1. 证明$N(T_n, d, \varepsilon) = 1 + \lvert \{ k < n : a_k^2 + a_n^2 \ge \varepsilon^2 \} \rvert$，并将熵积分写成有限和。
2. 将$\mathbb{E} \max_{k \le n} X_k$表示为正态分布函数乘积的积分。
3. 对$n = 10, 10^2, \ldots, 10^6$中的各个值计算这两个数值。
:::

::: exercise exr:chn-lean-link {level=2 lean=true}
证明 Lean 中链的一步：若$A$是有限集$B$的网，则$B$上的最大值不超过$A$上的最大值加上最大的连接项。

```lean
example {α : Type*} [MetricSpace α] (x : α → ℝ) (A B : Finset α)
    (hA : A.Nonempty) (hB : B.Nonempty) (ε : ℝ)
    (h : ∀ s ∈ B, ∃ t ∈ A, dist s t < ε) :
    ∃ p : α → α, (∀ s ∈ B, p s ∈ A ∧ dist s (p s) < ε) ∧
      B.sup' hB x ≤ A.sup' hA x + B.sup' hB (fun s => x s - x (p s)) := by
  sorry
```
:::

## 谈谈看

- **讨论。** 一家公司在同一批访客上测试$1{,}000$个相似的网页版本。链式方法对最大误差给出了什么说法？距离又是多少？
- **项目。** 在一个圆、一个正方形和$\mathbb{R}^{10}$中的一个球里各取$200$个点。哪些尺度贡献了@alg:chn-dudley中总和的大部分？
