---
title: 变差与随机积分
---

P3 证明了几乎必然地，路径在每个区间上的总变差都是无穷的（@prop:brown-unbounded-variation）。利用各步的独立性，我们得到了这些和的精确增长。对$t \ge 0$，令
$$ V_n(t) = \sum_{1 \le k \le 2^n t} \big\lvert B_{k 2^{-n}} - B_{(k-1) 2^{-n}} \big\rvert . $$

::: proposition prop:bpth-infinite-variation (变差和的增长) {lean="none: the limit of the variation sums needs the strong law along dyadic levels, a long argument that is not in Lean yet"}
几乎必然地
$$ 2^{-n/2} \, V_n(t) \to \sqrt{\tfrac{2}{\pi}} \; t \qquad \text{for all } t \ge 0 . $$
特别地，几乎必然地，路径在每个正长度区间上的总变差都是无穷的。
:::

::: proof
设$t$为$2^{-m}$的整数倍，且$n \ge m$。$2^{-n/2} V_n(t)$展开后的$2^n t$项为$2^{-n} \lvert Z \rvert$，其中$Z \sim N(0, 1)$是独立的。此时$\mathbb{E} \lvert Z \rvert = \sqrt{2/\pi}$、$\operatorname{Var} \lvert Z \rvert = 1 - \frac2\pi$。因此该和的均值为$\sqrt{2/\pi} \, t$，方差为$2^{-n} t (1 - \frac2\pi)$。由切比雪夫不等式，它与均值相差超过$\varepsilon$的概率至多为$2^{-n} t / \varepsilon^2$。这些界对$n$求和后是有限的，于是第一 Borel-Cantelli 引理给出该$t$的极限。

几乎必然地，该极限对所有二进$t$同时成立。对任意$t \ge 0$以及满足$r \le t \le r'$的二进数，有$V_n(r) \le V_n(t) \le V_n(r')$。因此$2^{-n/2} V_n(t)$的所有子列极限都介于$\sqrt{2/\pi} \, r$和$\sqrt{2/\pi} \, r'$之间。令$r$和$r'$趋于$t$。

一个区间包含二进时刻，$r < r'$。从$r$到$r'$各步增量的和为$V_n(r') - V_n(r)$，它按$2^{n/2} \sqrt{2/\pi} \, (r' - r)$的量级增长，并且无界。
:::

对每个$n$，$V_n(1)$的标准差都为$\sqrt{1 - 2/\pi} \approx 0.60$，而均值按$2^{n/2}$的量级增长。这就是@fig:bpth-variation中的五条曲线会聚到一起的原因。

::: figure fig:bpth-variation {fig=p4-bpth-variation width=1.0 panels=2}
在$[0, 1]$上，五条模拟路径的绝对增量之和，每条路径有$2^{20}$步，使用 numpy 种子$1$到$5$。（a）以对数坐标画出$V_n(1)$随$n$的变化，虚线为$\sqrt{2/\pi} \, 2^{n/2}$。（b）商$2^{-n/2} V_n(1)$。当$n \ge 14$时，所有值都在$0.791$与$0.805$之间，极限为$0.7979$。
:::

这对积分意味着什么？若$f$连续，$\alpha$是有界变差函数，则 Riemann–Stieltjes 积分$\int f \, d\alpha$存在（N3，@def:bv-rs-integral；@thm:bv-rs-exists）。它是和式$\sum_k f(x_k) (\alpha(t_k) - \alpha(t_{k-1}))$的极限，无论点$x_k \in [t_{k-1}, t_k]$如何选取。路径$B$的变差是无穷的，最简单的积分就已经失效。

::: example ex:bpth-stieltjes (B 关于 B 的积分)
设$t > 0$，$t_k = k t 2^{-n}$，其中$0 \le k \le 2^n$，并记$\Delta_k = B_{t_k} - B_{t_{k-1}}$。把采用左端点的和与采用右端点的和进行比较，
$$ L_n = \sum_{k=1}^{2^n} B_{t_{k-1}} \Delta_k , \qquad R_n = \sum_{k=1}^{2^n} B_{t_k} \Delta_k . $$
它们的和是$\sum_k (B_{t_k}^2 - B_{t_{k-1}}^2) = B_t^2$，它们的差是$R_n - L_n = \sum_k \Delta_k^2 \to t$几乎必然地（@thm:brown-quadratic-variation）。因此几乎必然地
$$ L_n \to \tfrac12 (B_t^2 - t) , \qquad R_n \to \tfrac12 (B_t^2 + t) . $$
这两个极限不同，所以几乎必然地，$\int_0^t B \, dB$不能作为 Riemann–Stieltjes 积分存在。无论剖分多细，取点的位置都有影响。
:::

如果函数$f$的导数连续，这个困难就消失了。由 N3（@thm:bv-parts）的分部积分，几乎必然有$\int_0^t f \, dB = f(t) B_t - \int_0^t B_s f'(s) \, ds$。当$f$像$B$一样粗糙时，麻烦就开始了。P6 构造了随机函数关于$B$的积分。它使用左端点，于是网格上的左端点和$L_n$关于$t$构成鞅；它用有限的二次变差代替变差。

::: check chk:bpth-variation
1. 几乎必然地，求$\lim_n 2^{-n/2} (V_n(3) - V_n(1))$。
2. 这条路径在$[0, t]$上的二次变差是有限的，等于$t$。为什么这会使变差为无穷大？
3. 计算$\mathbb{E}[L_n]$和$\mathbb{E}[R_n]$。
:::
