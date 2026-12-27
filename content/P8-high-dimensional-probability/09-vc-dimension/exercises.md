---
title: 练习
---

::: exercise exr:vcu-unit-intervals {level=1}
求区间类$[a, a + 1]$（其中$a \in \mathbb{R}$）的VC维。
:::

::: exercise exr:vcu-seven {level=1}
证明一个包含$7$个集合的类的VC维至多为$2$。找出一个包含$7$个集合且VC维为$1$的类。
:::

::: exercise exr:vcu-three-points {level=1}
有界区间$\mathbb{R}$（连同空集）切出$\{1, 2, 3\}$的哪些子集？这些子集构成的类破碎$\{1, 2, 3\}$的多少个子集？与@lem:vcu-pajor比较。
:::

::: exercise exr:vcu-one-function {level=1}
1. 设$f$可积。计算$R_N(\{f\})$。
2. 对常数函数$f = 1$，计算$R_2(\{0, f\})$。
:::

::: exercise exr:vcu-pajor {level=2}
对$F$的大小作归纳，证明@lem:vcu-pajor。
:::

::: exercise exr:vcu-powers {level=2}
1. 设 $1 \le d \le N$。证明 $\binom Nd \ge (N/d)^d$。因此 @eq:vcu-sauer中的和介于 $(N/d)^d$ 和 $(eN/d)^d$ 之间。
2. 设$N \ge 1$，$d \ge 0$。证明$\sum_{k \le d} \binom Nk \le (N + 1)^d$。提示：把至多含$d$个点的子集写成有$d$个有序位置的列表，每个位置或者为空，或者是一个点。
:::

::: exercise exr:vcu-discs {level=2}
证明平面中开圆盘构成的类的VC维为$3$。上界提示：对四个点，找权重$v_i$，使$\sum_i v_i = 0$和$\sum_i v_i x_i = 0$成立。
:::

::: exercise exr:vcu-complement {level=2}
设$\mathcal{A}^c$为$\mathcal{A}$中各集合的补集构成的类。

1. 证明$\mathcal{A}$和$\mathcal{A}^c$破碎相同的集合，并具有相同的增长函数。
2. 求半直线$(-\infty, t]$的$\mathcal{A} \cup \mathcal{A}^c$的VC维。
:::

::: exercise exr:vcu-tail {level=2}
证明 @prop:vcu-tail。
:::

::: exercise exr:vcu-k-intervals {level=2}
设$k \ge 1$。求$\mathbb{R}$中至多$k$个有界区间的所有并构成的类的VC维。
:::

::: exercise exr:vcu-linear {level=3}
证明 @prop:vcu-linear。为得到下界，找出 $k$ 个点，在这些点上可以自由选择 $f \in L$ 的值。
:::

::: exercise exr:vcu-radon {level=3}
1. 证明拉多引理：任意$n + 2$个不同的$\mathbb{R}^n$点可以被分为两部分，其凸包有公共点。
2. 不借助@prop:vcu-linear，用它证明半空间$\{x : \langle a, x \rangle \le b\}$不能破碎任何$n + 2$个点的集合。
3. 证明它们能破碎由$0$和$n$个标准基向量$e_1, \ldots, e_n$组成的集合。
:::

::: exercise exr:vcu-sine {level=3}
1. 证明@ex:vcu-sine的结论。
2. 当$N = 3$和$B = \emptyset$时，公式给出的$m$是多少？检查三种符号情形。
:::

::: exercise exr:vcu-lower {level=3}
设$\mathcal{A}$的VC维有限，为$d \ge 2$，并设$N \ge d$。设$P$是$d$个点的被破碎集合$F$上的均匀分布，并设$N_j$是在$F$的点$j$处的样本数。

1. 证明 $\sup_{A \in \mathcal{A}} \lvert P_N(A) - P(A) \rvert \ge \frac12 \sum_{j=1}^d \lvert \frac{N_j}{N} - \frac1d \rvert$。
2. 设 $Y = N_1 - \frac Nd$。证明 $\mathbb{E} \lvert Y \rvert \ge (\mathbb{E} Y^2)^{3/2} / (\mathbb{E} Y^4)^{1/2}$ 和 $\mathbb{E} Y^4 \le 5 (\mathbb{E} Y^2)^2$。
3. 由此得出，最大误差的平均值至少为$\frac{1}{2\sqrt{10}} \sqrt{d/N}$。
4. 找出一个VC维为$1$的类，对任意分布和任意样本，其最大误差都是$0$。
:::

::: exercise exr:vcu-net {level=3}
证明@prop:vcu-net。设$X$为样本，$X'$为另一个含$N$个点的样本。设$\mathcal{C}$为上确界法则的可数子类。

1. 设事件$E_1$为$X$遗漏某个满足$P(C) > \frac\varepsilon2$的$C \in \mathcal{C}$。证明只需证$\mathbb{P}(E_1) \le \frac12$。
2. 设事件$E_2$为$X$遗漏某个$C \in \mathcal{C}$，而其中$X'$至少有$\varepsilon N/4$个点。证明$\mathbb{P}(E_2) \ge \frac12 \mathbb{P}(E_1)$。
3. 以概率 $\frac12$交换 $X_i$ 和 $X_i'$，对每个 $i$ 独立进行，证明 $\mathbb{P}(E_2) \le \Pi(2N) \, 2^{-\varepsilon N/4}$。
4. 填入$N$的大小。
:::

::: exercise exr:vcu-haussler {level=4 source=haussler1995}
设$\mathcal{A}$的有限VC维为$d \ge 1$，设$P$为一个分布，且$0 < \varepsilon \le 1$。证明$P(\mathcal{A}, d_P, \varepsilon) \le 2 (4e/\varepsilon^2)^d$。

1. 设$V \subset \{0, 1\}^m$为一个非空集合。作为$\{1, \ldots, m\}$的子集类，其VC维至多为$d$。若两个$V$中的向量在恰好一个位置上不同，则用一条边连接它们。证明这样的边数至多为$d \lvert V \rvert$。
2. 每个$v \in V$都有一个权重$w(v) \ge 0$，每条边的权重为其两个端点中较小的那个权重。所有边的权重之和至多为$d \sum_v w(v)$。
3. 设$A_1, \ldots, A_k \in \mathcal{A}$的距离至少为$\varepsilon$。取$s = \lceil 4d/\varepsilon^2 \rceil$个独立点$Y_1, \ldots, Y_s$，服从分布$P$。设$V$是向量$(\mathbf{1}_{A_i}(Y_1), \ldots, \mathbf{1}_{A_i}(Y_s))$构成的集合，设$w(v)$是满足向量$v$的指标$i$的个数。固定$Y_1, \ldots, Y_{s-1}$，求最后一个坐标处的边的平均权重的下界。
4. 得出结论。为什么这个证明中没有$\log k$？
:::

::: exercise exr:vcu-table {level=2 compute=true}
设$P$是$\mathbb{R}^2$上的标准高斯分布。`examples/P8/vc/`中的函数`HalfPlaneError`对样本给出所有半平面上的最大误差。

1. 估计当$N = 10, 30, 100, 300$、$1{,}000$时最大误差的平均值，并与@thm:vcu-uniform的界作比较，比较时用$c(N)$代替$\Pi(N)$。
2. 把那些均数乘以$\sqrt N$。你有没有看到因子$\sqrt{\log N}$？
:::

::: exercise exr:vcu-lean-line {level=2 lean=true}
证明@prop:vcu-half-spaces在 Lean 中对$n = 1$成立：集合族$\{x : ax \le b\}$能打碎$\{0, 1\}$，并且不能打碎任何三点的集合。

```lean
example :
    (∀ B ⊆ ({0, 1} : Finset ℝ), ∃ a b : ℝ, ∀ x ∈ ({0, 1} : Finset ℝ), x ∈ B ↔ a * x ≤ b) ∧
    ∀ F : Finset ℝ, F.card = 3 → ∃ B ⊆ F, ¬ ∃ a b : ℝ, ∀ x ∈ F, x ∈ B ↔ a * x ≤ b := by
  sorry
```
:::

## 谈谈它

- **教一位同学。** 结合“所有有限集合组成的集合族”这一例子，解释为什么一个在样本上没出错的规则，在新点上却可能毫无用处。这与 VC 维有什么关系？
- **讨论。** 一家公司对相同的测试数据应用 $1{,}000$ 规则，并报告最佳规则的误差。这个数值与真实值之间可能相差多远？
- **项目。** 编写一个程序，通过在随机点上搜索，求出三角形的VC维，或边与坐标轴平行的正方形的VC维。搜索永远无法证明答案的哪一部分？
