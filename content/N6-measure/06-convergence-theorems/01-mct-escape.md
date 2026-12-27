---
title: 失去质量的三种方式
---

本章中$(X, \mathcal{A}, \mu)$是一个测度空间；在$\mathbb{R}$或$[0, \infty)$上，测度是勒贝格测度$m$。当测度明确时，我们把$\int f \, d\mu$写成$\int f$。

## 三个序列

再取@fig:mct-opening中的三个序列：
$$ s_n = \mathbf{1}_{[n, n + 1]}, \qquad t_n = n \mathbf{1}_{(0, 1/n)}, \qquad w_n = \tfrac1n \mathbf{1}_{[0, n]} \qquad (n \ge 1). $$
每一项的积分都是$1$：一个宽$1$、高$1$的矩形，一个宽$\frac1n$、高$n$的矩形，以及一个宽$n$、高$\frac1n$的矩形。对每个点$x \ge 0$，每一项都趋于$0$：

- 只要$n > x$，就有$s_n(x) = 0$；
- $t_n(0) = 0$，以及对于$x > 0$，$t_n(x) = 0$一旦$\frac1n \le x$；
- $0 \le w_n(x) \le \frac1n$.

所以$\int \lim_n f_n = 0$，但每一项都有$\lim_n \int f_n = 1$。质量在三个不同的方向上趋于无穷。凸起向右跑走，尖峰向上攀升，而平台摊薄到没有任何一点保留它。第三个序列甚至一致收敛，因为$\sup w_n = \frac1n$。因此，一致收敛对$[a, b]$（@prop:nsp-integral-limit）上的黎曼积分足够，但对无限测度集却不够。

## 包络

如果对所有$n$都有$|f_n| \le g$，则称函数$g$是序列$(f_n)$的包络。最小的包络是$\sup_n |f_n|$。如果某个包络可积，那么最小的包络也可积，并且@sec:mct-dominated表明这时不会丢失质量。下一例中的三个包络都不可积，@fig:mct-no-envelope在@sec:mct-dominated中画出了第三个。

::: example ex:mct-envelopes
1. 这些凸起覆盖$[0, \infty)$，因此在$[0, \infty)$上有$\sup_n s_n = 1$，其积分为$\infty$。
2. 对$x \in (\frac{1}{k + 1}, \frac1k)$，当$n \le k$时$t_n(x) = n$，当$n > k$时$t_n(x) = 0$。所以那里有$\sup_n t_n = k$，并且
$$ \int_{1/(K + 1)}^{1} \sup_n t_n \, dm = \sum_{k=1}^{K} k \Big(\frac1k - \frac1{k + 1}\Big) = \sum_{k=1}^{K} \frac{1}{k + 1}. $$
3. 对$x \in (k - 1, k]$，当$n \ge k$时$w_n(x) = \frac1n$，当$n < k$时$0$。所以那里有$\sup_n w_n = \frac1k$，并且
$$ \int_0^K \sup_n w_n \, dm = \sum_{k=1}^{K} \frac1k. $$
:::

在第2和第3部分中，这些积分是调和级数的部分和，因此当$K \to \infty$趋近于无穷大时，它们趋于$\infty$。每个序列的最小包络的积分是$\infty$。

::: algorithm alg:mct-escape (三个序列的包络积分)
1. 给定一个截止水平 $K$
2. 设定$A = 0$和$B = 0$
3. 对于$k = 1, 2, \dots, K$
4. | $A = A + \frac1k$，$(k - 1, k]$ 上平台的包络线
5. | 集合 $B = B + k \big(\frac1k - \frac1{k + 1}\big)$，$(\frac1{k + 1}, \frac1k)$上尖峰的包络线
6. 返回$K$、$A$和$B$，它们分别是凸起在$[0, K]$上、平台在$[0, K]$上和尖峰在$(\frac1{K + 1}, 1]$上的包络积分。
:::

第3至5步对应 Go 包中的这些代码行，使用精确分数。

```go file=examples/N6/limits/limits.go region=escape
spread, spike = new(big.Rat), new(big.Rat)
for j := int64(1); j <= int64(k); j++ {
    spread.Add(spread, big.NewRat(1, j))
    width := new(big.Rat).Sub(big.NewRat(1, j), big.NewRat(1, j+1))
    spike.Add(spike, width.Mul(width, big.NewRat(j, 1)))
}
```

当$K = 4$时，它返回$4$、$\frac{25}{12}$和$\frac{77}{60}$；当$K = 1000$时，后两个约为$7.49$和$6.49$。它们像$\ln K$一样缓慢但无界地增长。

## 定理排除了什么

本章每条定理都禁止三种逃逸中的某些情况。最后一行使用了统一可积性，这由@sec:mct-uniform-integrability定义。

| 定理 | 假设 | 兰兰 | 本 | 小金 |
| --- | --- | --- | --- | --- |
| 单调收敛 | $0 \le f_1 \le f_2 \le \cdots$ | 不是递增的 | 不是递增的 | 不是递增的 |
| 占优收敛 | 可积包络 | 包络不可积 | 包络不可积 | 包络不可积 |
| 兰兰 | 一致可积，$\mu(X) < \infty$ | $\mu(X) = \infty$ | 不一致可积 | $\mu(X) = \infty$ |

Fatou引理允许所有三种情况。它指出，质量在极限过程中可能减少，但绝不会产生。

::: check chk:mct-escape
1. 求$\int \lim_n f_n$和$\lim_n \int f_n$在$f_n = \mathbf{1}_{[n, 2n]}$上的$[0, \infty)$，并求最小包络。
2. $t_n = n \mathbf{1}_{(0, 1/n)}$在$(0, 1]$上是否一致收敛？
3. 设 $f_n = n^2 \mathbf{1}_{(0, 1/n)}$。求 $\lim_n \int f_n$。质量会往哪个方向移动？
:::
