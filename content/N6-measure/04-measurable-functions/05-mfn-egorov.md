---
title: 叶戈罗夫定理
---

逐点收敛要求弱，一致收敛（@def:uniform-convergence）要求强。叶戈罗夫定理说明：在有限测度集上，两者差别很小；去掉一个测度很小的集合后，逐点收敛的序列就一致收敛。

## 一个实例解析

设 $f_n(x) = x^n$ 定义在 $[0, 1]$ 上。在每个 $x < 1$ 处，$f_n(x) \to 0$，且 $f_n(1) = 1$。在 $[0, 1)$ 上的收敛不一致：对每个 $n$，点 $x = 2^{-1/n}$ 满足 $f_n(x) = \frac12$。这些坏点都向 $1$ 聚拢。

去掉靠近$1$的一个短区间。在$[0, 1 - \delta]$上，
$$ \sup_{0 \le x \le 1 - \delta} |f_n(x)| = (1 - \delta)^n \to 0 , $$
所以该处的收敛是一致的。我们去掉的集合 $(1 - \delta, 1]$ 长度为 $\delta$，可以任意小。@fig:mfn-egorov 说明了这一点。

::: figure fig:mfn-egorov {fig=n6-mfn-egorov width=0.8}
函数$x^n$在$[0, 1]$上对于$n = 1, 2, 4, 8, 16, 32$。点标出$0.9^n$在$x = 0.9$处的值。在阴影区间$(0.9, 1]$之外，每个函数至多为$0.9^n$，因此对于$n \ge 22$，它始终低于虚线的高度$0.1$。
:::

我们不能改用一个零测集来去掉。对任意零测集 $Z$，对每个 $\delta > 0$，$(1 - \delta, 1)$ 中都有点保留下来。因此对每个 $n$ 都有 $\sup_{x \notin Z, x < 1} x^n = 1$ 成立，而该处的收敛不一致。

## 定理

::: definition def:mfn-almost-uniform (几乎一致收敛)
设 $(X, \mathcal{A}, \mu)$ 为测度空间。若对每个 $\varepsilon > 0$，存在集合 $E \in \mathcal{A}$，满足 $\mu(E) < \varepsilon$，且 $f_n \to f$ 在 $X \setminus E$ 上一致成立，则称函数 $f_n$ 几乎一致收敛于 $f$。这就是**几乎一致收敛**。
:::

几乎一致收敛蕴含几乎处处收敛。取集合 $E_k$，满足 $\mu(E_k) < 1/k$，在其外 $f_n \to f$ 一致成立。则在 $Z = \bigcap_k E_k$ 外的每一点处 $f_n \to f$，且 $\mu(Z) = 0$。Egorov 定理在有限测度空间上给出了逆命题。

::: theorem thm:mfn-egorov (埃戈罗夫)
设 $(X, \mathcal{A}, \mu)$ 为测度空间，且 $\mu(X) < \infty$。设 $f_n$ 和 $f$ 是 $X$ 上的可测实值函数，且几乎处处有 $f_n \to f$。则 $f_n \to f$ 几乎一致成立。
:::

::: proof
对于整数 $k, N \ge 1$ 设
$$ E_{k, N} = \bigcup_{n \ge N} \big\{ |f_n - f| \ge 1/k \big\} , $$
满足下述条件的点的集合：存在某个 $f_n$，其中 $n \ge N$，它与 $f$ 的距离不小于 $1/k$。这些集合可测，且对固定的 $k$，随 $N$ 增大而递减。若一个点属于所有这些集合，则有无穷多个 $n$ 使 $|f_n(x) - f(x)| \ge 1/k$，因此 $f_n(x) \not\to f(x)$。所以 $\bigcap_N E_{k, N}$ 是零测集。由 $\mu(X) < \infty$，@thm:salg-continuity 给出：当 $N \to \infty$ 时，$\mu(E_{k, N}) \to 0$。

固定 $\varepsilon > 0$。对每个 $k$，选取 $N_k$ 满足 $\mu(E_{k, N_k}) < \varepsilon 2^{-k}$，并令 $E = \bigcup_k E_{k, N_k}$。则 $\mu(E) < \sum_k \varepsilon 2^{-k} = \varepsilon$。不在 $x \notin E$ 中的点（x∉E）都不属于任何 $E_{k, N_k}$，因此对所有 $n \ge N_k$ 有 $|f_n(x) - f(x)| < 1/k$。这个界与 $x$ 无关，故在 $X \setminus E$ 上一致有 $f_n \to f$。
:::

对于 $x^n$，证明中的集合可以明确写出：对某个 $n \ge N$，$x^n \ge 1/k$ 成立当且仅当 $x^N \ge 1/k$ 成立，因此 $E_{k, N} = [k^{-1/N}, 1]$。

## 计算不良集合

证明需要的是测度 $\mu(E_{k, N})$。程序包 `examples/N6/simple` 在划分成 $M$ 个网格单元的网格上估计它，每个单元的测度为 $1/M$。

::: algorithm alg:mfn-egorov (一个序列仍远离其极限的集合)
1. 给定 $f_k$ 和 $f$，$x_1, \dots, x_M$ 是 $[0, 1]$ 的 $M$ 个单元的中点，再给定容差 $\varepsilon$ 和指标 $N \le K$
2. 计算满足$|f_k(x_i) - f(x_i)| \ge \varepsilon$的点$x_i$，其中$k$满足$N \le k \le K$
3. 返回 $M$ 上的计数。
:::

```go file=examples/N6/simple/simple.go region=slow
bad := 0
for _, x := range Midpoints(m) {
    for k := n; k <= kmax; k++ {
        if math.Abs(fk(k, x)-f(x)) >= eps {
            bad++
            break
        }
    }
}
return float64(bad) / float64(m)
```

对于$f_k(x) = x^k$、$\varepsilon = 0.1$和$M = 100\,000$，它返回$0.9$、$0.206$和$0.023$对应于$N = 1$、$10$和$100$。这些结果与$1 - 0.1^{1/N}$精确到小数点后三位相符。

## 无限测度

该定理需要 $\mu(X) < \infty$。在 $\mathbb{R}$ 上取勒贝格测度，设 $f_n = \mathbf{1}_{[n, n + 1]}$，即 @fig:mfn-sliding-bump 中的滑动凸块。在每个 $x$ 处，一旦 $n > x$，就有 $f_n(x) = 0$，因此 $f_n \to 0$ 处处成立。设 $E$ 为任一满足 $m(E) < 1$ 的可测集。则对每个 $n$ 有 $[n, n + 1] \not\subseteq E$，所以存在某个 $x \notin E$ 满足 $f_n(x) = 1$。在 $E$ 外，收敛不一致。在证明中，每个集合 $E_{1, N} = [N, \infty)$ 的测度都是无穷。

::: figure fig:mfn-sliding-bump {fig=n6-mfn-sliding-bump width=0.85}
凸起$f_n = \mathbf{1}_{[n, n + 1]}$对应$n = 0, 1, 2, 3, 4$，每个凸起颜色不同。每个凸起的高度为$1$，但在固定$x$处，一旦出现$n > x$，就有$f_n(x) = 0$。
:::

::: check chk:mfn-egorov
1. 对于$f_n(x) = x^n$在$[0, 1]$上，求$N$，使得$x^n < 0.01$对所有$n \ge N$和$x \le 0.95$成立。
2. 设 $f_n = n \mathbf{1}_{(0, 1/n)}$ 在 $[0, 1]$ 上。证明 $f_n \to 0$ 处处成立，并找出测度很小的集合 $E$，使得在其外收敛一致。
:::
