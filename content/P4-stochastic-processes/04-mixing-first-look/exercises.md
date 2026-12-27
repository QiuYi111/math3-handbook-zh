---
title: 练习
---

::: exercise exr:mixt-three-values {level=1}
设 $\mu = (\frac12, \frac13, \frac16)$ 在 $\{1, 2, 3\}$ 上，$\nu$ 为均匀分布。求 $d_{TV}(\mu, \nu)$，求 @eq:mixt-tv 中最大值在哪一事件上取到，并求 $\mu$ 与 $\nu$ 的一个耦合 $(X, Y)$，使 $\mathbb{P}(X \ne Y) = d_{TV}(\mu, \nu)$。
:::

::: exercise exr:mixt-lazy-weight {level=1}
设 $P$ 不可约，$0 < \delta < 1$ 且 $P_\delta = \delta I + (1 - \delta) P$。

1. 证明 $P_\delta$ 不可约且非周期，平稳分布为 $P$ 的。
2. 设 $P$ 是 $\{0, 1\}$ 上每步都改变状态的链。求 $P_\delta$ 时的 $d(t)$。哪个 $\delta$ 最好？
:::

::: exercise exr:mixt-two-states {level=1}
设 $S = \{0, 1\}$，$P(0, 1) = a$，$P(1, 0) = b$，其中 $a, b \in (0, 1]$。求 $d(t)$ 和 $\bar d(t)$。对哪些 $a, b$，$d$ 严格递减？对哪些保持不变？
:::

::: exercise exr:mixt-not-submultiplicative {level=2}

1. 证明对每条链都有 $d(2t) \le 2 d(t)^2$。
2. 用 @exr:mixt-two-states 找出这样的链：对每个 $t$ 上式都取等号。所以 $d(s + t) \le d(s) \, d(t)$ 一般不成立。
:::

::: exercise exr:mixt-biased-cube {level=2}
设 $0 < p < 1$。每步从 $\{0, 1\}^n$ 的一个状态中均匀选 $n$ 个坐标之一，以概率 $p$ 把它的值换成 $1$，以概率 $1 - p$ 换成 $0$。求平稳分布，并证明 $d(t) \le s(t) \le n (1 - \frac1n)^t$。这条链是懒散的吗？
:::

::: exercise exr:mixt-odd-cycle {level=2}
考虑 $\mathbb{Z}_n$ 上的游走，$n \ge 3$ 为奇数时它每步都动。求其特征值 $\gamma$ 和 $\gamma_*$。将它的弛豫时间与 $n = 21$ 时懒散游走的弛豫时间比较。哪个更小？为什么？
:::

::: exercise exr:mixt-tree {level=2}
取一棵二叉树：根有两个子节点，最底层以上的每个顶点都有两个子节点，共 $n \ge 7$ 个顶点。证明其上的懒散游走满足 $t_{\mathrm{mix}}(\frac14) \ge \frac{n - 2}{2}$。将此与任意两顶点间的最大距离比较。
:::

::: exercise exr:mixt-cliques {level=2}
用一条边连接两个各有 $n \ge 2$ 个顶点的完全图。证明懒散游走有 $\Phi_* = \frac{1}{2(n^2 - n + 1)}$。把切分单个完全图的集合分开处理。
:::

::: exercise exr:mixt-depth {level=2}
在@ex:mixt-two-modes中，将目标中的常数$6$替换为$\beta > 0$。证明$t_{\mathrm{mix}}(\frac14) \ge \frac12 e^\beta$。
:::

::: exercise exr:mixt-eulerian {level=2}
证明递推式 @eq:mixt-eulerian。在一副 $n - 1$ 张牌的最底下加一张新牌，编号为 $c \in \{1, \ldots, n\}$，原来的牌中编号从 $c$ 起的各增一。对多少个 $c$，上升序列的个数不变？
:::

::: exercise exr:mixt-torus {level=3}
设 $n \ge 3$，$m \ge 1$。在 $\mathbb{Z}_n^m$ 上的游走中，每步均匀选 $m$ 个坐标之一，让它走一步 $\mathbb{Z}_n$ 上的懒散游走。证明
$$ t_{\mathrm{mix}}(\tfrac14) \le \Big\lceil \frac{m n^2}{2} \Big\rceil \lceil \log_2 (4m) \rceil . $$
看每块 $\lceil m n^2/2 \rceil$ 步。
:::

::: exercise exr:mixt-separation {level=3}

1. 设对所有 $x, y$，有 $P(x, y) \ge c \, \pi(y)$，其中 $0 < c < 1$。对每个起点构造一个强平稳时间，使 $\mathbb{P}_x(\tau > t) = (1 - c)^t$。
2. 设链可逆。证明 $s(2t) \le 1 - (1 - \bar d(t))^2$。把 $P^{2t}(x, y)/\pi(y)$ 写成对时刻 $t$ 所处状态的求和。
:::

::: exercise exr:mixt-random-to-top {level=3}
顶部随机洗牌的逆操作是：取一张均匀随机选的牌，放到最上面。从顺序 $1, \ldots, n$ 开始，设 $M$ 为 $t$ 步中选到的不同牌数。

1. 对顺序 $\sigma$，设 $\ell(\sigma)$ 为最大的 $\ell$，使 $\sigma$ 的最后 $\ell$ 张牌编号递增。证明经 $t$ 步后，$\sigma$ 的概率为 $\frac{1}{n!} q_{\ell(\sigma)}$，其中 $q_\ell = \sum_{m \ge n - \ell} \mathbb{P}(M = m) \, (n - m)!$。
2. 由此推出顶部随机洗牌有
$$ d(t) = \frac12 \sum_{\ell = 1}^{n - 1} \Big( \frac{1}{\ell!} - \frac{1}{(\ell + 1)!} \Big) |q_\ell - 1| + \frac{1}{2 \, n!} |q_n - 1| . $$
对 $n = 52$，程序算出 $d(178) \approx 0.251$ 和 $d(179) \approx 0.246$。
:::

::: exercise exr:mixt-l2 {level=3}
设$P$不可约且可逆。

1. 证明 $4 \, d_{TV}(P^t(x, \cdot), \pi)^2 \le \sum_{j = 2}^N \lambda_j^{2t} f_j(x)^2$。
2. 由此对 $\{0, 1\}^n$ 上的懒散游走得 $d(t) \le \frac12 \sqrt{\exp(n e^{-2t/n}) - 1}$。在 $t = \frac12 n \log n + \frac34 n$ 处求值，并与耦合界比较，也与 $n = 20$ 时的精确值 $39$ 和 $n = 100$ 时的精确值 $275$ 比较。
:::

::: exercise exr:mixt-test-function {level=3}
设$P$不可约且可逆。

1. 证明：对所有非常数函数 $f$，$\gamma = \min \frac{\mathcal{E}(f)}{\pi(f^2) - \pi(f)^2}$。
2. 对于在$\mathbb{Z}_n$上的懒惰随机游走，设$n$为偶数，令$f(x)$表示从$x$到$0$的距离。证明$\gamma \le \frac{12}{n^2 + 8}$。将$n = 20$时的这个值与真实差距以及上界$2 \Phi_*$比较。
:::

::: exercise exr:mixt-bayer-diaconis {level=4 source=bayerdiaconis1992}
证明@prop:mixt-bayer-diaconis中关于排列概率的公式。设$a = 2^k$。

1. 证明：进行$k$次逆洗牌，其分布与以下一步操作相同：为每张牌独立地赋予一个在$\{0, \ldots, a - 1\}$中的均匀编号，并按编号对牌进行排序。编号相同的牌保持原有顺序。
2. 设$\sigma$是一个排列，有$e$个位置$i < n$，其中位置$i$上的牌大于位置$i + 1$上的牌。数出能给出$\sigma$的数字列表的个数。
3. $e$如何体现在逆排列的上升序列个数中？完成证明。
:::

::: exercise exr:mixt-cheeger-sharp {level=4 source=levin2017}
设$P$不可约且可逆。

1. 再读一遍@thm:mixt-cheeger的证明，得到更紧的界$\gamma \ge 1 - \sqrt{1 - \Phi_*^2}$。
2. 证明：不存在对所有链都成立的界$\gamma \ge c \, \Phi_*^\alpha$，其中$c > 0$且$\alpha < 2$。
3. 考虑在连通图上的懒惰随机游走，图有$m$条边且无自环。证明$\Phi_* \ge \frac{1}{2m}$和$t_{\mathrm{mix}}(\frac14) \le \lceil 8 m^2 \log(8m) \rceil$。因此，任何图的混合速度都不会慢于其规模的多项式级别。
:::

::: exercise exr:mixt-compute {level=2 compute=true}
用精确分数计算 @eq:mixt-bd-distance。

1. 求 $d(k)$ 对于 $n = 52$ 和 $k = 1, \ldots, 12$ 的值。在最后几步中，它缩小了多少倍？
2. 对于一副32张的牌，多少次洗牌能使$d$降到$\frac14$或以下？对于一副有$104$张不同牌的牌呢？
:::

::: exercise exr:mixt-lean-tv {level=2 lean=true}
Mathlib 中总变差距离表示为 `MeasureTheory.tvDist`。在 Lean 中证明其具有对称性，并且若两个分布分别与第三个分布的总变差距离不超过 $\varepsilon$，则它们之间的总变差距离不超过 $2 \varepsilon$。第二个结论即为不等式 $\bar d(t) \le 2 d(t)$。

```lean
import Mathlib.MeasureTheory.Measure.TotalVariation.Defs
open MeasureTheory

example {S : Type*} [MeasurableSpace S] (μ ν : Measure S) :
    tvDist μ ν = tvDist ν μ := by
  sorry

example {S : Type*} [MeasurableSpace S] (μ ν π : Measure S) [IsProbabilityMeasure π]
    (ε : ℝ) (hμ : tvDist μ π ≤ ε) (hν : tvDist ν π ≤ ε) : tvDist μ ν ≤ 2 * ε := by
  sorry
```
:::
