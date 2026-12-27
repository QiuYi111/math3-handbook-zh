---
title: 长卷积
---

具有$M + 1$个抽头的滤波器通过$y[n] = \sum_{m=0}^{M} h[m]\, x[n - m]$作用于信号。每个样本需要$M + 1$次乘法。对整个信号做一次变换代价更小，但电话通话还没有最后一个样本。于是我们把信号分成块。

::: proposition prop:fftp-overlap-add (重叠加法) {lean="none: the block decomposition of a convolution with the overlaps of the blocks is a bookkeeping of finite sums with no short proof from Mathlib"}
设$h$为一个滤波器，对$n < 0$和$n > M$满足$h[n] = 0$。设$x$为一个信号，对$n < 0$满足$x[n] = 0$，设$B \ge 1$，并设
$$ x_j[n] = \begin{cases} x[n] & \text{if } jB \le n < (j+1)B , \\ 0 & \text{otherwise,} \end{cases} \qquad j = 0, 1, 2, \dots $$

(a) $y = h * x$等于$\sum_{j \ge 0} h * x_j$，且对于每个$n$，其中只有有限多项不为零。

(b) 在$jB \le n < (j+1)B + M$之外，$h * x_j$为零。

(c) 设$L \ge B + M$。那么$h * x_j$在$n = jB$到$jB + L - 1$处的值，就是滤波器$h[0], \dots, h[M]$与块$x[jB], \dots, x[jB + B - 1]$（两者都补零）的长度为$L$的循环卷积。
:::

::: proof
(a) $x = \sum_j x_j$中，对每个$n$至多有一项不为零，且$y[n]$是$h[m]\, x[n - m]$的有限和。

(b) 若 $h[m]\, x_j[n - m] \ne 0$，则 $0 \le m \le M$ 和 $jB \le n - m \le (j+1)B - 1$。将两者相加。

(c) 这是两个有限长度信号（长度分别为$M + 1$和$B$）的@prop:tgi-zero-padding，其卷积长度为$B + M \le L$。
:::

两个相邻块的输出在$M$个位置上有重叠，我们在那里把它们相加。这就是**重叠相加法**，@fig:fftp-overlap展示了三个块的情形。

::: algorithm alg:fftp-overlap-add (重叠相加法)
输入：信号$x$，其中对$n < 0$有$x[n] = 0$；滤波器$h[0], \dots, h[M]$；长度$L > M$。

1. $B \leftarrow L - M$，以及$H \leftarrow$将$h$补零至长度$L$后的变换
2. $y \leftarrow 0$
3. 对$j = 0, 1, 2, \dots$，只要信号还没结束，就重复以下步骤
4. | $V \leftarrow$将$x[jB], \dots, x[jB + B - 1]$补零至长度$L$后的变换
5. | $v \leftarrow$ $H[k] V[k]$ 的反变换
6. | $y[jB + n] \leftarrow y[jB + n] + v[n]$ 用于 $n = 0, \dots, L - 1$
7. | 值$y[jB], \dots, y[jB + B - 1]$已经确定
:::

```go file=examples/C6/fft/overlap.go region=overlap
B := L - len(h) + 1
H := Mixed(complexes(h, L))
y := make([]float64, len(x)+len(h)-1)
for s := 0; s < len(x); s += B {
    Y := Mixed(complexes(x[s:min(s+B, len(x))], L))
    for k := range Y {
        Y[k] *= H[k]
    }
    for n, v := range Inverse(Y) {
        if s+n < len(y) {
            y[s+n] += real(v)
        }
    }
}
return y
```

::: figure fig:fftp-overlap {fig=c6-fftp-overlap width=1}
一个60个样本的信号，用9个抽头$h[n] = \frac19$的滤波器按每块$B = 20$个样本进行滤波。上部：信号及分块位置。中部：三个输出$h * x_j$，各有28个值，从上到下排列（实线、虚线、点线）。下部：它们的和，即$h * x$。阴影处有两个输出重叠。
:::

块应该多长？每个块需要两次长度为$L$的变换，共$L$次乘法，并给出$B = L - M$个最终值。用基数为2的变换时，每个输出样本所需的复数乘法次数是
$$ \frac{L \log_2 L + L}{L - M} . $$ {#eq:fftp-block-cost}
一个小$L$浪费了重叠部分，一个大$L$则承担对数成本。对于一个有129个抽头的滤波器，即如此$M = 128$，计数如下：

| $L$ | 256 | 512 | 1024 | 2048 | 4096 |
| --- | --- | --- | --- | --- | --- |
| $B$ | 128 | 384 | 896 | 1920 | 3968 |
| 每样本产品数 | 18.00 | 13.33 | 12.57 | 12.80 | 13.42 |

最好的2的幂是$L = 1024$，最小值是平坦的。一个复数乘积有四个实数结果，因此每样本有$50.3$个实数乘积，而直接相加只有$129$个。信号和滤波器都是实数，因此一个复数变换可以携带两个块，一个在实部，一个在虚部。于是数量减少到$25.1$。

价格是一种延迟。价值$y[jB]$必须等到整个数据块$j$全部到达后才能释放。在每秒8000个样本的速率下，896个样本的数据块需要$0.112$秒。对于一次通话来说，这是一段很长的时间，使用更短的数据块可能更好，尽管这样会增加成本。

::: check chk:fftp-overlap
1. 一个滤波器有3个抽头和$B = 4$。哪些输出$y[n]$会受到两个块的贡献？
2. 如果你在第4步使用$L = B$会出什么问题？
3. $129$个采样点和$L = 4096$在每秒8000个采样点下的延迟时间是多少？
:::
