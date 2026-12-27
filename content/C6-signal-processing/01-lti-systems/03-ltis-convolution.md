---
title: 序列的卷积
---

## 滑动，相乘，相加

::: definition def:ltis-convolution (序列的卷积)
设 $x$ 和 $h$ 是信号，且对每个 $n \in \mathbb{Z}$ 都有 $\sum_k \lvert x[k]\, h[n-k] \rvert < \infty$。序列 $x$ 与 $h$ 的**卷积**定义为信号
$$ (x * h)[n] = \sum_{k \in \mathbb{Z}} x[k]\, h[n-k] . $$ {#eq:ltis-convolution}
若对某些$n$条件不成立，则说$x * h$不存在。
:::

::: lean def:ltis-convolution
:::

形如 $x \mapsto x * h$ 的系统称为滤波器，$h$ 是它的脉冲响应。滤波器在每个使和式收敛的信号空间上都是线性时不变的。

在 @fig:ltis-impulse 中，输出是 $h$ 的移位副本之和。也可以一次算一个输出值：把 $h$ 倒过来，使原点位于时刻 $n$，与输入样本逐项相乘再相加。算下一个输出值时，把反转后的响应向右移一步（@fig:ltis-convolution）。

::: figure fig:ltis-convolution {fig=c6-ltis-convolution width=1}
单个输出值是乘积之和。上图：输入 $x$。中图：反转后的响应 $h[n-k]$ 作为 $k$ 的函数，左边是 $n = 2$，右边是 $n = 5$。下图：输出，其中标出了时刻 $n$ 的值。
:::

## 规则

::: proposition prop:ltis-convolution-rules (卷积的规则) {lean="none: this library has only that the convolution is commutative and that the unit impulse does not change a signal, not Young's inequality and the other rules"}
设 $1 \le p \le \infty$、$g, h \in \ell^1$ 和 $x \in \ell^p$。

（a）$h * x$ 存在，它属于 $\ell^p$，且 $\lVert h * x \rVert_p \le \lVert h \rVert_1\, \lVert x \rVert_p$（杨不等式）。

（b）$h * x = x * h$，$\delta * x = x$，且 $h * x$ 对 $h$ 和 $x$ 都是线性的。

（c）$S(h * x) = (Sh) * x = h * (Sx)$，且 $S^k x = (S^k\delta) * x$。

（d）$(g * h) * x = g * (h * x)$，且 $g * h \in \ell^1$。
:::

::: proof
（a）样本 $\lvert x[n-k] \rvert$ 至多为 $\lVert x \rVert_\infty \le \lVert x \rVert_p$，所以对每个 $n$ 有 $\sum_k \lvert h[k]\, x[n-k] \rvert \le \lVert h \rVert_1 \lVert x \rVert_p$，且 $h * x$ 存在。为估计范数，考虑部分和 $\sum_{\lvert k \rvert \le K} \lvert h[k] \rvert\, \lvert S^k x \rvert$，其中 $\lvert S^k x \rvert$ 是模信号。每个 $S^k$ 不改变范数。由闵可夫斯基不等式，部分和的范数至多为 $\lVert h \rVert_1 \lVert x \rVert_p$。它们在每个 $n$ 处随 $K$ 增大，所以极限有同样的上界：当 $p < \infty$ 时由单调收敛定理得到，当 $p = \infty$ 时直接得到。在每个 $n$ 处，极限至少为 $\lvert h * x \rvert$。

（b）将$j = n - k$代入求和式中。其他结论由定义得出。

（c）三个信号在时刻 $n$ 的值都是 $\sum_k h[k]\, x[n-1-k]$。最后一个公式是取 $h = \delta$、应用 $\lvert k \rvert$ 次得到的。

（d）由 （a） 取 $p = 1$ 得 $g * h \in \ell^1$。对每个 $n$，两边都是同一个双和 $\sum_{j, k} g[j]\, h[k]\, x[n-j-k]$，只是求和顺序不同。绝对值之和至多为 $\lVert g \rVert_1 \lVert h \rVert_1 \lVert x \rVert_\infty$。所以由计数测度的 @thm:fub-fubini，两种顺序都成立。
:::

（a）是带和式的 @prop:lsp-young-convolution。由（d），两个滤波器串联等于一个脉冲响应为 $g * h$ 的滤波器；由（b），它们的顺序无关。

::: pitfall pit:ltis-associativity (三个不满足结合律的信号)
设 $\mathbf 1$ 为常值信号 $1$，设 $d = \delta - S\delta$ 为差分 $x[n] - x[n-1]$ 的响应，设 $u$ 为单位阶跃，当 $n \ge 0$ 时 $u[n] = 1$，当 $n < 0$ 时 $u[n] = 0$。则 $\mathbf 1 * d = \mathbf 1 - S \mathbf 1 = 0$，所以 $(\mathbf 1 * d) * u = 0$。但 $d * u = u - Su = \delta$，所以 $\mathbf 1 * (d * u) = \mathbf 1$。四个乘积都存在，因为每个和至多只有两项不是 $0$。由于双重求和不绝对收敛，该规则失效。乘积 $\mathbf 1 * u$ 根本不存在。
:::

## 因果的，有限的，无限的

三个相邻点的平均需要时刻 $n$ 的样本 $x[n+1]$。记录还在陆续到达时，机器还没有这个样本。

::: definition def:ltis-causal (因果系统，有限响应与无限响应)
**因果系统**是系统 $T$，满足：对每个 $n$，只要对所有 $k \le n$ 都有 $x[k] = z[k]$，就有 $(Tx)[n] = (Tz)[n]$。若滤波器的 $h$ 是有限信号，则称它有**有限脉冲响应**（FIR）；否则称它有**无限脉冲响应**（IIR）。FIR 滤波器的 $h[k]$ 称为[抽头]{.idx}。
:::

::: lean def:ltis-causal
:::

滤波器是因果的，当且仅当对所有 $n < 0$ 都有 $h[n] = 0$。这时 @eq:ltis-convolution 中只有 $k \le n$ 起作用。反之，对 $n < 0$，信号 $\delta$ 和 $0$ 在所有时刻 $k \le n$ 都相同，所以因果系统有 $h[n] = 0$。阶数为 $M$ 的因果 FIR 滤波器有 $M + 1$ 个抽头 $h[0], \dots, h[M]$。每个 FIR 滤波器只要延迟得足够多就是因果的：$\frac13(x[n] + x[n-1] + x[n-2])$ 是三个值的平均，晚一步。

::: example ex:ltis-polynomial (有限滤波器作为多项式的乘积)
给有限信号$(h[0], \dots, h[M])$赋予多项式$H(t) = h[0] + h[1] t + \dots + h[M] t^M$。$X(t) H(t)$中$t^n$的系数是$\sum_k x[k] h[n-k]$。因此，有限信号的卷积等于其多项式的乘积。例如$(1 + 2t + 3t^2)(1 + t) = 1 + 3t + 5t^2 + 3t^3$得到$(1, 2, 3) * (1, 1) = (1, 3, 5, 3)$。

因果权重 $\frac14, \frac12, \frac14$ 给出 $\frac14 + \frac12 t + \frac14 t^2 = \big(\frac{1 + t}{2}\big)^2$。因此，这个平滑器是相邻两点取平均做两次。由代数基本定理，每个阶数 $M \ge 1$ 的 FIR 滤波器都是 $M$ 个两抽头滤波器的串联。
:::

## 运行一个滤波器

我们的递推具有无限响应，但每一步需要两次乘法。一般形式使用输入的$b_0, \dots, b_M$和早期输出的$a_1, \dots, a_N$系数。

::: algorithm alg:ltis-filter (运行有限或递归滤波器)
一个信号$x[0], \dots, x[K-1]$，抽头$b_0, \dots, b_M$和系数$a_1, \dots, a_N$（对于FIR滤波器，有$N = 0$）。
1. 对于$n = 0, 1, \dots, K - 1$：
2. | 计算 $y[n] = \sum_{k} b_k\, x[n-k]$，对满足 $0 \le k \le \min(M, n)$ 的 $k$ 求和
3. | 将 $\sum_j a_j\, y[n-j]$ 对满足 $1 \le j \le \min(N, n)$ 的 $j$ 求和，加到 $y[n]$ 上
4. 返回 $y[0], \dots, y[K-1]$
:::

函数`Filter`在`examples/C6/lti/`中遵循该算法。条目`a[j-1]`保存$a_j$。

```go file=examples/C6/lti/lti.go region=filter
y := make([]float64, len(x))
for n := range x {
    for k := 0; k < len(b) && k <= n; k++ {
        y[n] += b[k] * x[n-k]
    }
    for j := 1; j <= len(a) && j <= n; j++ {
        y[n] += a[j-1] * y[n-j]
    }
}
return y
```

::: remark rem:ltis-many-solutions (一个方程，多种输出)
如果$y$对所有$y[n] = 0.9\,y[n-1] + 0.1\,x[n]$满足$n \in \mathbb{Z}$，那么$y[n] + c \cdot 0.9^n$对每个常数$c$也满足。当$n \to -\infty$时，这些项无界增长。因此，对于有界的$x$，恰好有一个有界解，即$h * x$。我们用递推的输出表示这个解。对于从某一时刻开始的输入，它指的是从静止开始的解。
:::

::: check chk:ltis-convolution
1. 计算$(1, 0, 2) * (1, 1, 1)$，分别按时间$0$、按反向响应和按多项式三种方法。
2. @eq:ltis-three中三个平滑器中哪些是因果的？哪些是FIR的？
:::
