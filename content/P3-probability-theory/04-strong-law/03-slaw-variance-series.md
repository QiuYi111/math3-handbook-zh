---
title: 方差可和的级数
---

极大不等式一次性控制$m$之后的所有部分和。如果$m$之后的方差之和很小，那么这些小部分和都以接近$1$的概率停留在$S_m$附近。这是高概率事件上的级数柯西准则。

## 欣钦-柯尔莫哥洛夫定理

::: theorem thm:slaw-variance-series (方差可和的级数)
设$X_1, X_2, \ldots$相互独立，均值为$0$，且假设$\sum_n \operatorname{Var}(X_n) < \infty$。则$\sum_n X_n$几乎必然收敛。其和$S$的均值为$0$，方差为$\sum_n \operatorname{Var}(X_n)$，并且$S_n \to S$在$L^2$中成立。
:::

::: proof
固定$m$和$\varepsilon > 0$，并令$M_m = \sup_{k > m} |S_k - S_m|$。将@thm:slaw-maximal应用于$X_{m+1}, \ldots, X_n$，可得
$$ \mathbb{P}\Big( \max_{m < k \le n} |S_k - S_m| > \varepsilon \Big) \le \frac{1}{\varepsilon^2} \sum_{m < k \le n} \operatorname{Var}(X_k) \le \frac{1}{\varepsilon^2} \sum_{k > m} \operatorname{Var}(X_k) . $$
左边的事件随$n$增大而增大，且它们的并集为$\{M_m > \varepsilon\}$。由下连续性，$\mathbb{P}(M_m > \varepsilon) \le \varepsilon^{-2} \sum_{k > m} \operatorname{Var}(X_k)$。

令$W_m = \sup_{j, k > m} |S_j - S_k|$。则$W_m \le 2 M_m$，且$W_m$随$m$增大而递减，趋于极限$W$。对每个$m$，
$$ \mathbb{P}(W > 2 \varepsilon) \le \mathbb{P}(W_m > 2 \varepsilon) \le \mathbb{P}(M_m > \varepsilon) \le \frac{1}{\varepsilon^2} \sum_{k > m} \operatorname{Var}(X_k) , $$
右边当$m \to \infty$时趋于$0$，因为方差的级数收敛。所以对每个$\varepsilon$有$\mathbb{P}(W > 2\varepsilon) = 0$，且几乎必然地有$W = 0$，正如对$\varepsilon = 1/j$的可数并所示。在$\{W = 0\}$上，序列$(S_n)$是实数域上的柯西序列，因此收敛。

对于第二部分，对$m < n$有$\mathbb{E}[(S_n - S_m)^2] = \sum_{m < k \le n} \operatorname{Var}(X_k)$。因此$(S_n)$是$L^2$中的柯西序列，并在$L^2$中有极限。由切比雪夫不等式，$L^2$中的收敛推出依概率收敛。因此，一个子列几乎必然收敛于这个极限（@prop:pexp-subsequence），且该极限是$S$。于是$\mathbb{E}[S] = \lim \mathbb{E}[S_n] = 0$，且$\operatorname{Var}(S) = \lim \operatorname{Var}(S_n) = \sum_n \operatorname{Var}(X_n)$。
:::

该定理回答了本章的第一个问题：带符号的调和级数几乎必然收敛，因为$\sum_k 1/k^2 < \infty$。其和的方差为$\pi^2/6$，如@ex:slaw-harmonic-law所示。如果各项的均值不为$0$，则对该定理应用于$X_n - \mathbb{E}[X_n]$。因此，当$\sum_n \mathbb{E}[X_n]$收敛且$\sum_n \operatorname{Var}(X_n) < \infty$时，$\sum_n X_n$几乎必然收敛。

::: example ex:slaw-uniform-terms (均匀项)
设$X_n$在$[-1/n, 1/n]$上均匀分布，且相互独立。则$\mathbb{E}[X_n] = 0$且$\operatorname{Var}(X_n) = 1/(3n^2)$，其和为$\pi^2/18 = 0.548$。因此$\sum_n X_n$几乎必然收敛，其和的标准差为$0.740$。对于$X_n$在$[-n^{-0.51}, n^{-0.51}]$上均匀分布的情形，同样成立，其方差为$n^{-1.02}/3$，尽管各项大得多。
:::

## 带符号的级数

对于各项$\varepsilon_n a_n$，方差条件也是必要的。证明使用了@lem:slaw-lower-maximal给出的下界。

::: proposition prop:slaw-rademacher (带随机符号的级数)
设$\varepsilon_1, \varepsilon_2, \ldots$为独立的公平符号，设$a_1, a_2, \ldots$为实数。若$\sum_n a_n^2 < \infty$，则$\sum_n \varepsilon_n a_n$几乎必然收敛。若$\sum_n a_n^2 = \infty$，则它几乎必然发散。
:::

::: proof
第一部分是@thm:slaw-variance-series，因为$\operatorname{Var}(\varepsilon_n a_n) = a_n^2$。

对于第二部分，级数收敛的事件$C$是尾事件，因此由@thm:indep-kolmogorov-01，$\mathbb{P}(C)$为$0$或$1$。假设$\mathbb{P}(C) = 1$。收敛级数的项趋于$0$，且$|\varepsilon_n a_n| = |a_n|$，所以$a_n \to 0$；因此存在某个$c$，使得对所有$n$都有$|a_n| \le c$。收敛级数的部分和有界，所以几乎必然有$\sup_n |S_n| < \infty$。选取$\lambda$满足$\mathbb{P}(\sup_n |S_n| \le \lambda) \ge \frac12$。对每个$n$，由@lem:slaw-lower-maximal可得
$$ \frac12 \le \mathbb{P}\Big( \max_{k \le n} |S_k| \le \lambda \Big) \le \frac{(\lambda + c)^2}{\sum_{k \le n} a_k^2} . $$
右边在$\sum_k a_k^2 = \infty$时趋近于$0$。这是矛盾，所以$\mathbb{P}(C) = 0$。
:::

::: example ex:slaw-power-signs (项为$\pm n^{-a}$的级数)
由@prop:slaw-rademacher，当$a > \frac12$时$\sum_n \varepsilon_n n^{-a}$几乎必然收敛，而当$a \le \frac12$时几乎必然发散。程序计算了方差和$\sum_{n \le N} n^{-2a}$在$N = 10^6$以内的值：当$a = 0.4$时为$74.8071$，当$a = 0.6$时为$5.2761$，当$a = 1$时为$1.6449$。当$a = 0.4$时，它按$N^{0.2}/0.2$增长。当$a = 0.6$时，它趋于$\zeta(1.2) = 5.5916$，但很慢：$N$之后的余项约为$N^{-0.2}/0.2 = 0.32$。

当$a = \frac12$时，方差按$\log N$增长，而@fig:slaw-opening显示路径的分散程度按$\sqrt{\log N}$增长。模拟到$10^6$项无法确定地区分$a = 0.5$与$a = 0.6$，但该定理可以做到。
:::

::: algorithm alg:slaw-random-series (随机级数的路径与尾部)
第一部分沿一条路径计算$\sum_k \varepsilon_k a_k$，并在指定位置记录部分和。第二部分在多条路径上估算$\mathbb{P}(\max_{m < k \le n} |S_k - S_m| \ge \lambda)$，并返回其值及@thm:slaw-maximal的界$\sum_{m < k \le n} a_k^2 / \lambda^2$。@ex:slaw-tail-harmonic的表格来自这一部分。

```go file=examples/P3/series/series.go region=paths
out := make([]float64, 0, len(ns))
s, k := 0.0, 0
for _, n := range ns {
    for k < n {
        k++
        s += Sign(rng) * a(k) // the next term eps_k a_k
    }
    out = append(out, s)
}
return out
```

```go file=examples/P3/series/series.go region=tail
hits := 0
for range paths {
    s := 0.0
    for k := m + 1; k <= n; k++ {
        s += Sign(rng) * a(k)
        if math.Abs(s) >= lambda { // the path leaves the band
            hits++
            break
        }
    }
}
v := 0.0
for k := m + 1; k <= n; k++ {
    v += a(k) * a(k)
}
return float64(hits) / float64(paths), v / (lambda * lambda)
```
:::

::: check chk:slaw-variance-series
1. $\sum_n \varepsilon_n / (\sqrt{n} \log n)$几乎必然收敛吗？$\sum_n \varepsilon_n / \sqrt{n \log n}$呢？
2. 在@thm:slaw-variance-series的证明中，为什么只证明当$m, n \to \infty$时$\mathbb{P}(|S_n - S_m| > \varepsilon) \to 0$仍不够？
3. 设$X_n$与$\mathbb{E}[X_n] = 1/n$及$\operatorname{Var}(X_n) = 1/n^2$相互独立。$\sum_n X_n$几乎必然收敛吗？
:::
