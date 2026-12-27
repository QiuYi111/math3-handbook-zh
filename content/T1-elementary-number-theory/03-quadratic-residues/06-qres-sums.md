---
title: 勒让德符号的和与最小非二次剩余
---

模 $p$ 的单位中有一半是二次剩余，但是哪一半？@fig:qres-runs 用条形码形式展示了模 101 的二次剩余。它们看起来是随机的，数论中有很大一部分内容就是在设法把这一点说清楚。本节用初等工具证明两个精确的计数结果和一个界。

::: figure fig:qres-runs {fig=t1-qres-runs width=0.95}
模 101 的二次剩余：从 1 到 100，每个二次剩余的 $a$ 处都有一根竖条。这个图案是对称的，因为 $-1$ 是模 101 的二次剩余。最长的连续二次剩余段是 $19, \dots, 25$。
:::

## 一条抛物线上的求和

::: proposition prop:qres-quadratic-sum (对抛物线求和)
设 $p$ 为奇素数，且 $p \nmid a$。那么
$$
\sum_{x=0}^{p-1} \left(\frac{x^2 + a}{p}\right) = -1.
$$
:::

::: proof
对每个 $x$，满足 $y^2 \equiv x^2 + a$ 的模 $p$ 的 $y$ 的个数是 $1 + \left(\frac{x^2 + a}{p}\right)$。所以，满足 $y^2 - x^2 \equiv a$ 的数对 $(x, y)$ 的个数 $N$ 是 $p + S$，其中 $S$ 是那个和。换一种方式数这些数对。令 $u = y - x$，$v = y + x$。因为 2 是单位，数对 $(x, y)$ 和 $(u, v)$ 一一对应，条件变成 $uv \equiv a$。在 $p - 1$ 个单位 $u$ 中，每一个都给出一个 $v$，而 $u = 0$ 一个也给不出。所以 $N = p - 1$，且 $S = -1$。
:::

$p$ 个项 $\pm 1$（至多有两个零）的和已经小到不能再小。所以 $x^2 + a$ 的值中几乎恰好有一半是二次剩余，一半是非二次剩余。@exr:qres-consecutive 用这个和来数相邻二次剩余对 $a, a + 1$ 的个数。这样的对共有 $(p - 4 - \left(\frac{-1}{p}\right))/4$ 个，从而得到 $p = 101$ 时为 24 个，如 @fig:qres-runs 所示。

## 圆上的点

::: proposition prop:qres-circle-count (圆上的点)
设 $p$ 为奇素数，且 $p \nmid a$。同余式 $x^2 + y^2 \equiv a \pmod p$ 恰好有 $p - \left(\frac{-1}{p}\right)$ 个解 $(x, y)$。
:::

::: proof
每个$x$对应$1 + \left(\frac{a - x^2}{p}\right)$个$y$的值。由@prop:qres-multiplicative可知，$\left(\frac{a - x^2}{p}\right) = \left(\frac{-1}{p}\right) \left(\frac{x^2 - a}{p}\right)$。因此解的个数是
$$
p + \left(\frac{-1}{p}\right) \sum_{x=0}^{p-1} \left(\frac{x^2 - a}{p}\right) = p - \left(\frac{-1}{p}\right),
$$
由 @prop:qres-quadratic-sum 可得，其中用 $-a$ 代替 $a$。
:::

当 $p = 13$、 $a = 1$ 时，有 $13 - 1 = 12$ 个点，如 @fig:qres-circle-points 所示。当 $p = 7$ 时，有 $7 + 1 = 8$ 个点。实圆 $x^2 + y^2 = 1$ 有无穷多个点，但它模 $p$ 的点数接近 $p$，也就是一条直线上的点数。

::: figure fig:qres-circle-points {fig=t1-qres-circle-points width=0.6}
$x^2 + y^2 \equiv 1 \pmod{13}$ 的十二个解，它们来自 169 个数对 $(x, y)$。在 $x \mapsto -x$、$y \mapsto -y$ 以及交换 $x$ 和 $y$ 下，这个图案是对称的。
:::

每个剩余类 $a$ 都是模 $p$ 下两个平方的和，因为 $p - \left(\frac{-1}{p}\right) > 0$。第 6 章对整数提出一个更难的问题：哪些 $n$ 能写成两个平方 $x^2 + y^2$ 的和，其中 $x, y \in \mathbb{Z}$？

## 最小非剩余

设 $n_p$ 是模奇素数 $p$ 的最小非二次剩余。@sec:qres-roots 需要一个非二次剩余来启动 Tonelli-Shanks 算法，依次搜索 $2, 3, 4, \dots$，找到 $n_p$ 就停止。$n_p$ 能有多大？

::: proposition prop:qres-least-nonresidue (最小非二次剩余很小)
设 $p$ 为奇素数。最小非二次剩余 $n_p$ 是素数，且 $n_p < \sqrt{p} + 1$。
:::

::: proof
令 $n = n_p$。则 $n > 1$。如果 $n = bc$，且 $1 < b, c < n$，那么 $b$ 和 $c$ 都是二次剩余，由 @prop:qres-multiplicative 可知 $n$ 也是二次剩余。所以 $n$ 是素数。

设 $m$ 是满足 $mn > p$ 的最小整数。则 $(m - 1) n < p < mn$，所以 $0 < mn - p < n$。所有小于 $n$ 的正数都是二次剩余，所以 $mn - p$ 是二次剩余，$mn \equiv mn - p$ 也是二次剩余。因为 $n$ 是非二次剩余，所以 $m$ 是非二次剩余，且 $m \geq n$。因此 $p > (m - 1) n \geq (n - 1) n > (n - 1)^2$，且 $n - 1 < \sqrt{p}$。
:::

这个界很弱。当 $p < 200$ 时，最小非二次剩余的最大值是 7，首先出现在 $p = 71$；小于 1000 时，最大值是 13，出现在 $p = 479$。@exr:qres-least-nonresidue-compute 的值会达到 $10^6$。维诺格拉多夫在 1919 年证明：对每个 $c > 1/(2\sqrt{e}) \approx 0.303$ 和所有足够大的 $p$，$n_p$ 小于 $p^{c}$。伯格斯在 1957 年把指数改进为 $1/(4\sqrt{e}) \approx 0.152$[@burgess1957]；截至 2026 年 12 月，还没有经过同行评审的证明能得到更好的指数。在广义黎曼假设下，巴赫证明了 $n_p < 2 (\ln p)^2$[@bach1990]。

另一方面，$n_p$ 无界。设 $q_1, \dots, q_r$ 是前 $r$ 个素数。第 4 章证明，每个 $q_i$ 都是模每个素数 $p \equiv 1 \pmod{8 q_1 \cdots q_r}$ 的二次剩余；第 10 章证明这样的素数存在。对于这些素数，有 $n_p > q_r$。

::: check chk:qres-sums
1. 逐项计算$\sum_{x=0}^{6} \left(\frac{x^2 + 1}{7}\right)$，并与@prop:qres-quadratic-sum进行比较。
2. $x^2 + y^2 \equiv 3 \pmod{11}$有多少个解？
3. 求$n_{23}$和$n_{41}$，并检验@prop:qres-least-nonresidue的界。
:::
