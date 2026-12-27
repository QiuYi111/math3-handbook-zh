---
title: 练习
---

::: exercise exr:bpth-time-change {level=1}
设$B$为布朗运动。

1. 设 $W_0 = 0$ 和 $W_t = t B_{1/t}$ 对于 $t > 0$。计算 $\operatorname{Cov}(W_s, W_t)$。哪些值的 $B$ 决定 $W$ 在 $[0, 1]$ 上的路径？
2. 设$X_t = (1 - t) \, B_{t/(1 - t)}$，其中$0 \le t < 1$。计算$\operatorname{Cov}(X_s, X_t)$，并证明当$t \uparrow 1$时，几乎必然有$X_t \to 0$。
3. 证明 $U_s = e^{-s/2} B_{e^s}$、$s \in \mathbb{R}$具有协方差 $e^{-\lvert s - t \rvert/2}$。
:::

::: exercise exr:bpth-level-sets {level=1}
1. 设 $a$ 为一个实数。证明集合 $\{t \ge 0 : B_t = a\}$ 几乎处处具有勒贝格测度 $0$。
2. 设 $\varepsilon > 0$。证明 $\{t \le 1 : \lvert B_t \rvert \le \varepsilon\}$ 的期望勒贝格测度至多为 $4 \varepsilon / \sqrt{2 \pi}$。
:::

::: exercise exr:bpth-absolute-increments {level=1}
将 $[0, t]$ 分成 $n$ 个长度为 $h_1, \ldots, h_n$ 的区间，令 $V$ 为这些区间上的 $\lvert B_v - B_u \rvert$ 之和 $[u, v]$。

1. 证明$\mathbb{E}[V] = \sqrt{2/\pi} \, \sum_k \sqrt{h_k}$，以及$\operatorname{Var}(V) = (1 - \frac2\pi) \, t$。
2. 当$n$固定时，各段长度取什么值时均值最大？
3. 对$t = 1$和$n = 2^{20}$的等长区间，计算均值和标准差。
:::

::: exercise exr:bpth-germ-past {level=2}
设$s \ge 0$，且$A \in \mathcal{F}_{s+}$。证明存在一个事件$A' \in \mathcal{F}_s$，满足$\mathbb{P}(A \mathbin{\triangle} A') = 0$。求事件@ex:bpth-instant所对应的$A'$。*提示：*检验$\mathbf{1}_A - \mathbb{P}(A \mid \mathcal{F}_s)$与乘积$G H$之间的正交性，其中$G$只依赖于$s$之前的路径，而$H$依赖于$s$之后的增量。
:::

::: exercise exr:bpth-sqrt-crossings {level=2}
1. 证明：几乎必然地，对所有实数$c$和所有$\varepsilon > 0$同时成立，方程$B_t = c \sqrt t$在$(0, \varepsilon)$中都有解。
2. 设$\alpha > 0$。对$B_t = c \, t^\alpha$，回答同样的问题。
:::

::: exercise exr:bpth-add-function {level=2}
1. 设$f \colon [0, \infty) \to \mathbb{R}$在每个$[0, T]$上都是有界变差函数。证明几乎必然地，$B + f$在任何正长度区间上都不单调。
2. 对任意函数$f \colon [0, \infty) \to \mathbb{R}$证明同样的结论。*提示：*设$B'$是$B$的独立副本，考察$B - B'$。
:::

::: exercise exr:bpth-exceptional-set {level=2}
设$E$为第一次上界不等于$1$的时刻$s > 0$的随机集合@cor:bpth-local-lil。

1. 几乎必然地，$E$具有勒贝格测度$0$且在$(0, \infty)$中稠密。
2. 设$s > 0$为定值。求$(B_s - B_{s-h}) / \sqrt{2 h \log \log (1/h)}$当$h \downarrow 0$时的上极限。
:::

::: exercise exr:bpth-p-variation {level=2}
设$p > 0$。设$V^p_n(t)$为$\lvert B_{k 2^{-n}} - B_{(k-1) 2^{-n}} \rvert^p$在$1 \le k \le 2^n t$上的和。证明：几乎必然地，对所有$t \ge 0$都有$2^{n(p/2 - 1)} V^p_n(t) \to t \, \mathbb{E} \lvert Z \rvert^p$，其中$Z \sim N(0, 1)$。$V^p_n(1)$在$p < 2$、$p = 2$和$p > 2$时分别会怎样？
:::

::: exercise exr:bpth-tail {level=3}
设 $\mathcal{T} = \bigcap_{t > 0} \sigma(B_u : u \ge t)$。

1. 证明$\mathcal{T}$中的每个事件，其概率都是$0$或$1$。
2. 推导（不使用 @thm:bpth-lil）可知几乎必然地 $\limsup_{t \to \infty} B_t / \sqrt t = \infty$ 成立，且 $B$ 有任意大的零点。
3. $\{B_n > 0 \text{ for infinitely many whole } n\}$是否在$\mathcal{T}$中？求其概率。
:::

::: exercise exr:bpth-modulus-intervals {level=3}
对于$0 \le a < b$，设$\omega_{a,b}(h)$为$\lvert B_t - B_s \rvert$在$s, t \in [a, b]$上的最大值，满足$\lvert t - s \rvert \le h$。

1. 证明对固定的 $a < b$，几乎必然成立 $\omega_{a,b}(h) / g(h) \to 1$。
2. 证明：几乎必然地，这对所有满足$0 \le a < b$的实数同时成立。
3. $\sup_{t \ge 0} \lvert B_{t+h} - B_t \rvert / g(h)$是否趋近于$1$？
:::

::: exercise exr:bpth-lil-plane {level=3}
设$B = (B^1, \ldots, B^d)$的坐标是独立的布朗运动，且$\psi$如@eq:bpth-psi所述。

1. 证明：几乎必然地有$\limsup_{t \to \infty} \lvert B_t \rvert / \psi(t) = 1$，其中范数为欧几里得范数。
2. 几乎必然地，对所有单位向量$v$同时成立。$\limsup_{t \to \infty} \langle v, B_t \rangle / \psi(t) = 1$
:::

::: exercise exr:bpth-distinct-maxima {level=3}
证明下列结论几乎必然成立：

1. 路径的两个不同局部最大值取不同的值；
2. 没有局部最大值也没有局部最小值，其值为$0$；
3. 在每个零点$t > 0$处，路径在$t$的每个邻域内都取到正值和负值。
:::

::: exercise exr:bpth-dvoretzky1961 {level=4 source=dvoretzky1961}
设$S$为简单随机游走，若$S_i \le S_k \le S_j$对所有$i \le k \le j$成立，则称$k$为$S_0, \ldots, S_N$的一个上升点。设$u_n = \mathbb{P}(S_1 \ge 0, \ldots, S_n \ge 0)$。

1. 证明 $1 / \sqrt{2(n+1)} \le u_n \le 1 / \sqrt{n + 1}$。
2. 设$f$和$g$是$n$个独立且等概率的符号的递增函数。证明$\mathbb{E}[fg] \ge \mathbb{E}[f] \, \mathbb{E}[g]$，并推出$\mathbb{P}(0 \le S_j \le S_l \text{ for } 0 \le j \le l) \ge u_l^2$。
3. 设$p_n$是$S_0, \ldots, S_{2n}$在某个$k \le n$处有上升点的概率。证明：当$n \ge 2$时，$p_n \le 8 / \log n$。*提示*：看第一个上升点。
4. 设 $T_0 = 0$，设 $T_{m+1}$为第一个 $t > T_m$，且满足 $\lvert B_t - B_{T_m} \rvert = r$。接受强马尔可夫性质（第12章）的一个推论：值 $B_{T_m}/r$构成一个简单随机游走，差值 $T_{m+1} - T_m$相互独立且服从同一分布。证明 @prop:bpth-no-increase。
:::

::: exercise exr:bpth-levy1948 {level=4 source=levy1948}
设$0 < \lambda < 1$，设$J \subseteq [0, 1]$为二进区间，设$N_n$为满足$\lvert B_{(k+1) 2^{-n}} - B_{k 2^{-n}} \rvert \ge \lambda \, g(2^{-n})$的步$[k 2^{-n}, (k+1) 2^{-n}] \subseteq J$的个数。

1. 几乎必然地 $\frac1n \log_2 N_n \to 1 - \lambda^2$。
2. 证明：几乎必然地，存在由满足$\limsup_{h \downarrow 0} \lvert B_{t+h} - B_t \rvert / g(h) = 1$的时刻$t \in [0, 1]$组成的稠密集。*提示*：找一列嵌套的区间。
3. 在这些时刻，迭代对数定律的局部形式说了什么？
:::

::: exercise exr:bpth-compute {level=2 compute=true}
在$[0, 1]$上模拟五条布朗路径，每条有$2^{20}$步。

1. 对$h = 2^{-k}$、$k = 4, \ldots, 20$，在网格时间上计算$M(h) / g(h)$。
2. 对$k = 20$，求商大于$1$的精确概率。将结果与你的路径比较。
:::

::: exercise exr:bpth-lean {level=2 lean=true}
在 Mathlib `IsBrownianReal B P`中指出，过程 `B`在时间区间 `ℝ≥0`上是一个具有几乎处处连续路径的布朗运动。证明 $c^{-1/2} B_{ct}$在 $c > 0$上是一个布朗运动，且 $3 B_{t/9}$也是一个布朗运动。

```lean
import Mathlib.Probability.BrownianMotion.Basic
open MeasureTheory ProbabilityTheory
open scoped NNReal

variable {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω}

example (B : ℝ≥0 → Ω → ℝ) (hB : IsBrownianReal B P) (c : ℝ≥0) (hc : c ≠ 0) :
    IsBrownianReal (fun t ω ↦ (√c)⁻¹ * B (c * t) ω) P := by
  sorry

example (B : ℝ≥0 → Ω → ℝ) (hB : IsBrownianReal B P) :
    IsBrownianReal (fun t ω ↦ 3 * B (t / 9) ω) P := by
  sorry
```
:::

::: exercise exr:bpth-median {level=2}
设$m_n$为$n$个独立的随机变量$\lvert Z_k \rvert$（其中$Z_k \sim N(0, 1)$）中最大者的中位数。

1. 证明 $n \, \mathbb{P}(\lvert Z_1 \rvert > m_n) \to \log 2$。
2. 证明 $m_n^2 = 2 \log n - \log \log n + O(1)$，并推导出 $m_n / \sqrt{2 \log n} = 1 - \frac{\log \log n}{4 \log n} + O(\frac{1}{\log n})$。
3. 将$n = 2^{20}$时的结果与@ex:bpth-disjoint中的数值比较。
:::

::: exercise exr:bpth-sparse-lil {level=3}
设 $t_n = 2^{2^n}$。

1. 几乎必然地 $\limsup_{n \to \infty} B_{t_n} / \sqrt{2 t_n \log n} = 1$。
2. 推导出$B_{t_n} / \psi(t_n) \to 0$几乎必然成立。为何这不与@thm:bpth-lil相矛盾？
:::
