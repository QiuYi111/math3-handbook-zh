---
title: 一位就够了
---

一位量化器只知道两个值：$1$ 和 $-1$。但也有很好的转换器，每个样本只用一位。它们会大幅过采样，并且会记住自己的误差。

## 把误差往后带

你每天欠朋友 $0.4$ 枚硬币，而你只有整枚硬币。如果欠款至少为 $0$，你就付出一枚；否则就拿回一枚。没有一天是正好付清的，但欠款不会变得很大，所以许多天的平均值是 $0.4$。sigma delta 转换器对信号的样本也这样做。

::: definition def:smpl-sigma-delta (sigma-delta 转换器)
设 $x$ 为满足 $|x[n]| \le 1$ 的实信号。**Sigma-delta 调制**按下面的规则由它产生比特 $q[n] \in \{1, -1\}$ 和作为状态的累计误差 $u[n]$：
$$ q[n] = \begin{cases} 1 & \text{if } u[n-1] + x[n] \ge 0 , \\ -1 & \text{if } u[n-1] + x[n] < 0 , \end{cases} \qquad u[n] = u[n-1] + x[n] - q[n] . $$ {#eq:smpl-sigma-delta}
:::

::: lean def:smpl-sigma-delta
:::

::: example ex:smpl-sigma-delta-constant (常数 0.4)
设对所有 $n$ 都有 $x[n] = 0.4$，初始状态为 $u[0] = 0$。前十个步骤如下：

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $q[n]$ | 1 | -1 | 1 | 1 | 1 | -1 | 1 | 1 | -1 | 1 |
| $u[n]$ | -0.6 | 0.8 | 0.2 | -0.4 | -1 | 0.4 | -0.2 | -0.8 | 0.6 | 0 |

比特的平均值是 $\frac{7 - 3}{10} = 0.4$，恰好等于输入。状态又回到 $0$，所以从现在起这十个比特会不断重复。
:::

状态从未离开 $[-1, 1]$。这不是偶然的。

::: lemma lem:smpl-sigma-delta-state (状态保持较小)
设 $|x[n]| \le 1$ 对所有整数 $n$ 成立，且设 $|u[0]| \le 1$。

1. 由规则 @eq:smpl-sigma-delta 可得：对 $n = 1, 2, 3, \dots$ 有 $|u[n]| \le 1$，对所有 $n \ge 0$ 成立。
2. 对所有 $n \le 0$，比特 $q[n]$ 和状态 $u[n]$ 也存在，且满足 $|u[n]| \le 1$ 和 $u[n] = u[n-1] + x[n] - q[n]$。
:::

::: lean lem:smpl-sigma-delta-state
:::

若$0 \le u[n-1] + x[n] \le 2$，则减去$1$；若$-2 \le u[n-1] + x[n] < 0$，则加上$1$。两者均落入$[-1, 1]$。第二部分我们逆向时间运行该规则。@exr:smpl-sigma-delta-state要求证明。

## 对比特进行滤波

把差分 $x[n] - q[n] = u[n] - u[n-1]$ 在一个含 $L$ 个样本的块上求和。状态成对抵消，和的绝对值至多为 $2$。所以比特的平均值与信号的平均值相差至多 $\frac2L$。低通滤波器就是一个平滑的平均，效果相同。下一个定理使用 @prop:smpl-fast-kernel 中的那种核。

::: theorem thm:smpl-sigma-delta (滤波后比特的误差) {lean="none: the error bound for the filtered bits needs the sampling formula with a smooth kernel and a summation by parts against the bounded state, which has no short proof from Mathlib"}
设 $g_1$ 是 $\mathbb{R}$ 上的连续可微函数，使 $g_1$ 和 $g_1'$ 可积，满足 $\hat g_1(\xi) = 1$（$|\xi| \le \frac12$）和 $\hat g_1(\xi) = 0$（$|\xi| \ge \frac32$）。设 $f$ 是实值、连续且带限于 $[-\frac W2, \frac W2]$ 的函数，又设 $F = \lambda W$，其中 $\lambda \ge 2$。设样本 $x[n] = f(\frac nF)$ 满足 $|x[n]| \le 1$，并设比特 $q[n]$ 和状态 $u[n]$ 按 @lem:smpl-sigma-delta-state 对所有 $n \in \mathbb{Z}$ 给出。那么对每个实数 $t$，
$$ \Big| f(t) - \frac1\lambda \sum_n q[n]\, g_1\Big( Wt - \frac n\lambda \Big) \Big| \le \frac C\lambda \quad \text{with } C = \int_{-\infty}^{\infty} |g_1'(s)| \, ds . $$ {#eq:smpl-sigma-delta-error}
:::

::: proof
设 $g(t) = W g_1(Wt)$。则 $\hat g(\xi) = \hat g_1(\frac \xi W)$ 在 $|\xi| \le \frac W2$ 上等于 $1$，在 $|\xi| \ge \frac{3W}{2}$ 上等于 $0$。由于 $\lambda \ge 2$，有 $F - \frac W2 \ge \frac{3W}{2}$，所以 $g$ 是 @prop:smpl-fast-kernel 的一个核。记 $G_n = g_1(Wt - \frac n\lambda)$。那么 @eq:smpl-kernel-series 表明 $f(t) = \frac1\lambda \sum_n x[n]\, G_n$。

设 $I_n$ 为 $Wt - \frac{n+1}{\lambda}$ 与 $Wt - \frac n\lambda$ 之间的区间。将 $G_n$ 与 $g_1$ 在 $I_n$ 上的平均值比较，得到 $\sum_n |G_n| \le \lambda \int |g_1| + \int |g_1'| < \infty$，所以下面的级数绝对收敛。由 @eq:smpl-sigma-delta，误差等于 $\frac1\lambda \sum_n (u[n] - u[n-1])\, G_n$ 的大小。将 $u[n-1]\, G_n$ 的求和指标移动一位。此时误差等于 $\frac1\lambda \sum_n u[n]\, (G_n - G_{n+1})$ 的大小。又因为 $|u[n]| \le 1$，而 $|G_n - G_{n+1}|$ 至多为 $|g_1'|$ 在 $I_n$ 上的积分。这些区间恰好覆盖整条直线一次，所以这些积分之和为 $C$。
:::

这个常数只依赖于核，与其他都无关。我们使用核 $g_1(s) = 2 \operatorname{sinc}(2s) \operatorname{sinc}(s)$，它是在 $W = 1$ 和 $F = 2$ 时 @prop:smpl-fast-kernel 的第 2 部分。$g_1$ 和 $g_1'$ 都按 $\frac{1}{s^2}$ 的速度衰减，因此可积。数值积分给出 $C = 5.298$。

::: algorithm alg:smpl-sigma-delta (转换为比特及还原)
1. 输入：样本 $x[n]$，满足 $|x[n]| \le 1$，按奈奎斯特速率的 $\lambda \ge 2$ 倍采样；初始状态 $u$，满足 $|u| \le 1$。
2. 依次对每个 $n$，计算 $v = u + x[n]$，令 $q[n]$ 为其符号（当 $v = 0$ 时取 $1$），并把 $u$ 换成 $v - q[n]$。
3. 要得到时刻 $t$ 的信号，把 $q[n]\, g_1(Wt - \frac n\lambda)$ 相加，再除以 $\lambda$。
4. 输出：比特，以及误差至多为 $\frac C\lambda$ 再加上被省略的那部分和的数值。
:::

```go file=examples/C6/sampling/sigmadelta.go region=sigmadelta
q = make([]float64, len(f))
u = make([]float64, len(f))
state := u0
for n, x := range f {
    v := state + x
    q[n] = 1
    if v < 0 {
        q[n] = -1
    }
    state = v - q[n]
    u[n] = state
}
return q, u
```

@fig:smpl-sigma-delta 展示了该方法用于函数 $f(t) = 0.8 \operatorname{sinc}(t) - 0.5 \operatorname{sinc}(t - 2)$ 的情形，该函数带限于 $[-\frac12, \frac12]$，且满足 $|f| < 0.82$。我们的程序在 $[-30, 30]$ 上以速率 $\lambda$ 对它采样，从 $t = -30$ 处的状态 $0$ 开始，并在 $[-4, 4]$ 上测量最大误差：

| $\lambda$ | 8 | 16 | 32 | 64 | 128 |
| --- | --- | --- | --- | --- | --- |
| 最大误差 | 0.2126 | 0.0832 | 0.0264 | 0.0081 | 0.0051 |
| 上界 $C/\lambda$ | 0.6623 | 0.3311 | 0.1656 | 0.0828 | 0.0414 |

误差远低于这个上界，因为状态经常变号，误差大部分相互抵消。

::: figure fig:smpl-sigma-delta {fig=c6-smpl-sigma-delta width=0.95}
(a) 函数 $f$ 及其在 $\lambda = 16$ 时的样本比特，用 $1$ 和 $-1$ 处的点表示。(b) 函数（虚线）和滤波后的比特（实线）。
:::

## 引入记忆带来了什么好处

白噪声，如@thm:smpl-dither所示，其能量均匀分布在所有频率上，直至$\frac F2$。滤波器保留其中的$\frac1\lambda$部分，因此噪声幅度随$\frac{1}{\sqrt\lambda}$衰减。sigma-delta转换器仅用一位即可达到$\frac1\lambda$。其误差谱$u[n] - u[n-1]$等于$u$乘以$1 - e^{-i\omega}$，在低频处数值很小，而低频正是信号所在之处。第二个状态引入因子$(1 - e^{-i\omega})^2$，并产生阶为$\lambda^{-2}$的误差（@exr:smpl-second-order）。

::: pitfall pit:smpl-idle-tones
sigma-delta转换器的误差不是随机的。当常数为$0.4$时，比特每$10$步重复一次，因此包含频率为$\frac{F}{10}$的纯音。其他常数会在低频处产生纯音，滤波器无法去除这些纯音。
:::

::: check chk:smpl-sigma-delta
1. 取$u[0] = 0$，计算常数为$\frac12$时的前八个比特。它们的平均值是多少？
2. 如果对所有$n$都有$x[n] = 1.1$，引理为什么会失效？
:::
