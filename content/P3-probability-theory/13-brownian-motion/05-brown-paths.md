---
title: 二次变分与粗糙路径
---

取 Lévy 构造在$[0, 1]$上第$16$层的一条路径（Go，随机种子$5$）。沿网格为$2^{-j}$的二进制划分，把增量的平方相加，也把增量的绝对值相加。

| 网格 | $2^{-4}$ | $2^{-8}$ | $2^{-12}$ | $2^{-16}$ |
| --- | --- | --- | --- | --- |
| $\sum (\Delta B)^2$ | $1.2740$ | $0.9553$ | $1.0112$ | $0.9957$ |
| $\sum \lvert \Delta B \rvert$ | $3.36$ | $12.52$ | $51.06$ | $204.11$ |
| $\sqrt{2/\pi} \, 2^{j/2}$ | $3.19$ | $12.77$ | $51.06$ | $204.26$ |

平方和收敛到$1$，即区间的长度。网格每缩小$4$倍，绝对值和就加倍，并遵循$\sqrt{2/\pi} \, 2^{j/2}$。光滑函数的表现正好相反。@fig:brown-quadratic-variation画出了三条路径。

::: figure fig:brown-quadratic-variation {fig=p3-brown-quadratic-variation width=1.0 panels=2}
取自 Lévy 构造第$16$层的三条路径，numpy 随机种子$5$。(a) 沿网格为$2^{-j}$的二进制划分的增量平方和，其中$j = 0, \ldots, 16$。这些和收敛到$1$。(b) 绝对增量之和的以$2$为底的对数，虚线为$\log_2\big(\sqrt{2/\pi} \, 2^{j/2}\big)$。
:::

::: definition def:brown-quadratic-variation (二次变差)
设$f : [0, t] \to \mathbb{R}$。设$\pi$是【0, t】的一个划分，即一个从【0, t】到【0, t】的递增序列$0 = t_0 < t_1 < \cdots < t_m = t$，其网格为$\lvert \pi \rvert = \max_k (t_k - t_{k-1})$。定义
$$ Q(f, \pi) = \sum_{k=1}^{m} \big(f(t_k) - f(t_{k-1})\big)^2 . $$
若沿一列满足$\lvert \pi_n \rvert \to 0$的划分有$Q(f, \pi_n) \to q$，则称$q$为$f$在$[0, t]$上沿$(\pi_n)$的**二次变差**。
:::

导数连续的函数，其二次变差为$0$：由中值定理，$Q(f, \pi) \le \max \lvert f' \rvert^2 \sum_k (t_k - t_{k-1})^2 \le \max \lvert f' \rvert^2 \, \lvert \pi \rvert \, t$。

::: theorem thm:brown-quadratic-variation (布朗运动的二次变差)
设$B$为布朗运动，$t > 0$。又设$(\pi_n)$是$[0, t]$的一列划分，满足$\lvert \pi_n \rvert \to 0$。则
$$ \mathbb{E}\big[(Q(B, \pi_n) - t)^2\big] = 2 \sum_k (t_k - t_{k-1})^2 \le 2 \lvert \pi_n \rvert \, t \to 0 . $$
若$\sum_n \lvert \pi_n \rvert < \infty$（例如对二进制划分如此），则几乎必然有$Q(B, \pi_n) \to t$。
:::

::: proof
记$\Delta_k = B_{t_k} - B_{t_{k-1}}$，并记$h_k = t_k - t_{k-1}$。则$Q(B, \pi) - t = \sum_k (\Delta_k^2 - h_k)$。这些项相互独立，均值均为$0$；又因$\mathbb{E} \Delta_k^4 = 3 h_k^2$，每一项的方差为$3h_k^2 - h_k^2 = 2h_k^2$。总和的方差为$2 \sum_k h_k^2 \le 2 \lvert \pi \rvert \sum_k h_k = 2 \lvert \pi \rvert \, t$。对于第二个结论，切比雪夫不等式给出$\mathbb{P}\big(\lvert Q(B, \pi_n) - t \rvert > \varepsilon\big) \le 2 \lvert \pi_n \rvert t / \varepsilon^2$。这些界之和有限，由博雷尔-坎泰利引理（P1，@thm:borel-cantelli-first）可得几乎必然极限。
:::

Go 测试检验这个方差。把$[0, 1]$均匀分成$64$段时，它是$2 \cdot 64 \cdot 64^{-2} = 0.03125$。在随机种子$6$产生的$20\,000$条路径上，$Q$的均值为$0.9984$，样本方差为$0.03171$。

::: algorithm alg:brown-quadratic-variation (沿二进制划分的二次变差)
```go file=examples/P3/brownian/brownian.go region=qv
// QuadVar returns the sums of squared increments of a path given at the
// times k 2^-L, k = 0, ..., 2^L, along the dyadic partitions of mesh 2^-j
// for j = 0, ..., L. Entry j uses every 2^(L-j)-th point.
func QuadVar(b []float64) []float64 {
    m := len(b) - 1
    var out []float64
    for step := m; step >= 1; step /= 2 {
        q := 0.0
        for k := step; k <= m; k += step {
            d := b[k] - b[k-step]
            q += d * d
        }
        out = append(out, q)
    }
    return out
}

```
:::

::: proposition prop:brown-unbounded-variation (无界变差)
几乎必然地，对每个满足$s < t$的区间$[s, t]$，$B$在其上的总变差为无穷大。
:::

::: proof
固定有理数$s < t$，令$\pi_n$为$[s, t]$的二进制划分。设$V(B, \pi) = \sum_k \lvert \Delta_k \rvert$。则
$$ Q(B, \pi_n) \le \max_k \lvert \Delta_k \rvert \cdot V(B, \pi_n) . $$
对平移后的@thm:brown-invariance运动应用@thm:brown-quadratic-variation，可得几乎必然$Q(B, \pi_n) \to t - s > 0$。路径在$[s, t]$上一致连续，故$\max_k \lvert \Delta_k \rvert \to 0$。因此$V(B, \pi_n) \to \infty$。有理数对是可数的，且每个区间都包含其中一对。
:::

表中平均增量为：把$\mathbb{E} \lvert \Delta_k \rvert = \sqrt{2 h / \pi}$在$2^j$个长度为$h = 2^{-j}$的区间上求和，得$\sqrt{2/\pi} \, 2^{j/2}$。因此，对一般的连续被积函数（如$f = B$），斯蒂尔杰斯积分$\int f \, dB$无法逐条路径定义。P6 中的伊藤积分改用@thm:brown-quadratic-variation，借助规则$(dB_t)^2 = dt$。

## 任何地方都没有导数

@fig:brown-zoom显示了三条窗格中的一条路径。它在时间上两次放大，每次放大因子为$16$。这种放大并未使曲线变得平直，而一个可导函数的曲线在放大时会呈现平直趋势。

::: figure fig:brown-zoom {fig=p3-brown-zoom width=1.0 panels=3}
从 numpy 随机种子$6$得到、取自 Lévy 构造第$18$层的一条路径，画在以$t = 0.4$为中心、宽度为$1$、$\frac1{16}$、$\frac1{256}$的三个窗口上，每个窗口取$1024$步。前两个面板中的方框标出下一个窗口。宽度为$h$的窗口上的范围约为$\sqrt{h}$的量级，所以每次放大时纵轴刻度缩小$4$倍。
:::

::: theorem thm:brown-nowhere-differentiable (处处不可微)
几乎必然地，路径$t \mapsto B_t$在$[0, \infty)$中的任意一点都没有有限导数。
:::

::: proof
由@thm:brown-invariance的平移不变性，只需考虑点$t \in [0, 1)$。假设$B$在$t$处可导。则存在$M$和$m$，使得对所有$s \in [t, t + 4/m]$有$\lvert B_s - B_t \rvert \le M (s - t)$。对给定的$M$和$m$，把这些在$t$处满足上式的路径组成的集合记为$A_{M,m}$。我们将证明，$A_{M,m}$属于概率可以任意小的事件。

设$n \ge m$。取整数$k$，使$(k - 1)/n \le t < k/n$，于是$1 \le k \le n$。对$j = k + 1, k + 2, k + 3$，$j/n$和$(j - 1)/n$都在$[t, t + 4/n]$中。所以
$$ \lvert B_{j/n} - B_{(j-1)/n} \rvert \le \lvert B_{j/n} - B_t \rvert + \lvert B_t - B_{(j-1)/n} \rvert \le \frac{8M}{n} . $$
因此，$A_{M,m}$属于事件
$$ \Omega_{M,n} = \bigcup_{k=1}^{n} \bigcap_{j=k+1}^{k+3} \Big\{ \lvert B_{j/n} - B_{(j-1)/n} \rvert \le \frac{8M}{n} \Big\} . $$
这三个增量相互独立，都服从$N(0, 1/n)$分布，而$N(0, 1)$的密度至多为$1/\sqrt{2\pi}$。所以
$$ \mathbb{P}(\Omega_{M,n}) \le n \, \mathbb{P}\Big( \lvert Z \rvert \le \frac{8M}{\sqrt{n}} \Big)^3 \le n \Big( \frac{16 M}{\sqrt{2\pi n}} \Big)^3 \to 0 . $$
所以$A_{M,m}$属于一个概率为$0$的事件。可数多个事件$A_{M,m}$的并集包含了每条在$[0, 1)$中某处有导数的路径。
:::

该证明由 Dvoretzky、Erdős 和 Kakutani 给出 [@dvoretzky1961]。需要三个增量：只有两个时，界为$n \cdot (16M)^2 / (2\pi n)$，不趋于$0$。该证明甚至表明，任何点处都没有$\limsup_{s \downarrow t} \lvert B_s - B_t \rvert / (s - t) < \infty$。Paley、Wiener 和 Zygmund 最早于 1933 年证明了该定理 [@paley1933b]。

与 N3 第 9 章比较。Weierstrass 函数（N3，@def:baire-weierstrass-function）是一个明确给出的连续但处处不可导的函数（N3，@prop:baire-weierstrass-function）。Baire 定理表明，这类函数在$C[0, 1]$中构成剩余集（N3，@thm:baire-nowhere-differentiable）。@thm:brown-nowhere-differentiable表明它们具有满 Wiener 测度。两种“典型”概念在这里一致。

::: check chk:brown-paths
1. 对$f(s) = s$以及把$[0, 1]$均匀分成$n$段的划分，求$Q(f, \pi)$。其极限是什么？
2. 对$[0, 1]$的划分$0 < \frac14 < 1$，求$\mathbb{E}\, Q(B, \pi)$和$\operatorname{Var} Q(B, \pi)$。
3. 求$B_t / t$的分布。当$t \downarrow 0$时，$\mathbb{P}(\lvert B_t / t \rvert > 1)$是否趋于$0$？这对$B$在$0$处的导数说明了什么？
:::
