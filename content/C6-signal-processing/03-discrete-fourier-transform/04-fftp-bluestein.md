---
title: 任意长度，阶为 N log N
---

对于素数长度，@thm:fftp-cooley-tukey无法再分解。但有时长度是给定的：1009个样本可能恰好是机器旋转的整数圈，而更长的记录会泄漏。1970年，布莱斯廷发现了一种只用一行代数就可实现的方法：
$$ 2kn = k^2 + n^2 - (k - n)^2 . $$ {#eq:fftp-square}
它把指数中的乘积$kn$变成差$k - n$，而对差求和就是卷积。

::: theorem thm:fftp-bluestein (布莱斯廷) {lean="none: the chirp identity with a circular convolution of length L needs a reindexing of sums modulo L that has no short proof from Mathlib"}
设$N \ge 1$且对$n \in \mathbb{Z}$有$c[n] = e^{-\pi i n^2/N}$。设$L \ge 2N - 1$，并设$a$和$b$为长度为$L$的信号，其中
$$ a[n] = x[n]\, c[n] \ (0 \le n < N) , \qquad b[n] = \overline{c[n]} \ (0 \le n < N) , \qquad b[L - n] = \overline{c[n]} \ (0 < n < N) $$
其余值均为$0$。则
$$ X[k] = c[k]\, (a \circledast b)[k] , \qquad 0 \le k < N , $$ {#eq:fftp-bluestein}
其中$\circledast$是长度为$L$的循环卷积。因此，任意长度$N$的变换，其运算量约为$N \log N$次运算。
:::

::: proof
由@eq:fftp-square，$e^{-2\pi i kn/N} = c[k]\, c[n]\, \overline{c[k - n]}$。因此
$$ X[k] = c[k] \sum_{n=0}^{N-1} a[n]\, \overline{c[k - n]} . $$
这里$k - n$位于$-(N-1)$与$N - 1$之间。$b$的两部分不重叠，因为$L - (N - 1) \ge N$。由于$c[-m] = c[m]$，在$m$的其余部分中，$b$对$L$取模的值对每一个$\lvert m \rvert \le N - 1$都是$\overline{c[m]}$。因此，总和为$(a \circledast b)[k]$。

关于代价，取$L$为满足$L \ge 2N - 1$的最小的2的幂。则$L < 4N$。由@thm:tgi-convolution，卷积需要三次长度为$L$的变换和$L$次乘法，此外$a$以及因子$c[k]$还需要$2N$次乘法。
:::

信号$c$是一个[啁啾]{.idx}：它的频率随时间增大。它是否每$N$步重复一次，从而长度为$N$的卷积就够了吗？我们有
$$ c[n + N] = e^{-\pi i (n^2 + 2nN + N^2)/N} = (-1)^N c[n] . $$
对于偶数$N$，啁啾的周期是$N$，而且@eq:fftp-bluestein在$L = N$和$b = \overline{c}$时也成立。对于奇数$N$，它只有周期$2N$。长度为$N$的卷积并不比变换更简单。这个方法的关键在于：$L \ge 2N - 1$让我们可以选择2的幂。

::: algorithm alg:fftp-bluestein (布莱斯廷算法)
输入：$x[0], \dots, x[N-1]$，其中$N \ge 1$任意。

1. $L \leftarrow$满足$L \ge 2N - 1$的最小的2的幂
2. 对于$n = 0, \dots, N - 1$：$c[n] \leftarrow e^{-2\pi i s/(2N)}$，其中$s$是$n^2$除以$2N$的余数。
3. 填入$a$和$b$，长度为$L$，如@thm:fftp-bluestein所示。
4. $A, B \leftarrow$用基数为2的变换计算$a$和$b$的变换
5. $y \leftarrow$对$A[k] B[k]$做逆变换
6. 返回 $X[k] = c[k]\, y[k]$ 用于 $k = 0, \dots, N - 1$
:::

```go file=examples/C6/fft/fft.go region=bluestein
N := len(x)
L := PowerOfTwo(2*N - 1)
c := make([]complex128, N)
a, b := make([]complex128, L), make([]complex128, L)
for n := range c {
    c[n] = root(n*n, 2*N)
    a[n] = x[n] * c[n]
    b[n] = cmplx.Conj(c[n])
    b[(L-n)%L] = b[n]
}
X := CircularConvolve(a, b)[:N]
for k := range X {
    X[k] *= c[k]
}
return X
```

这就是**布莱斯廷算法**。对于$N = 1009$，它取$L = 2048$。如果变换$B$已预先算好并存储，那么要做两次变换，每次$\frac L2 \log_2 L = 11264$次乘法，然后$AB$乘$2048$次，啁啾乘$2018$次。总和为$26594$，而按定义直接计算需$1018081$次。这里，长度为2的变换中乘以$\pm 1$的乘法不计。按@eq:fftp-cost的规则，总和为$135138$。

::: figure fig:fftp-costs {fig=c6-fftp-costs width=1}
长度$N = 2, \dots, 200$的复数乘法次数，纵轴为对数刻度。点：混合基变换，公式@eq:fftp-cost。虚线：按定义计算，$N^2$，点线在素数长度以及6和8处与此线相遇，在4处越过此线。实线：布莱斯廷算法，预先存储$B$，每次变换做$\frac L2 \log_2 L$次乘法。它在$L$翻倍处跳变。对于素数199，它需要5518次乘法，而不是39601次。
:::

::: example ex:fftp-length-five (长度 5)
设 $x = (0, 1, 2, 3, 4)$。平方数 $0, 1, 4, 9, 16$ 对 10 取模的余数为 $0, 1, 4, 9, 6$，因此该啁啾是
$$ c = \big( 1,\ e^{-\pi i/5},\ e^{-4\pi i/5},\ e^{-9\pi i/5},\ e^{-6\pi i/5} \big) . $$
我们取$L = 16 \ge 9$。信号$b$在位置$0, \dots, 4$处有$\overline{c[0]}, \dots, \overline{c[4]}$，然后是七个零，再在位置$12, \dots, 15$处有$\overline{c[4]}, \dots, \overline{c[1]}$。对于$k = 1$，卷积是
$$ (a \circledast b)[1] = a[0]\, \overline{c[1]} + a[1]\, \overline{c[0]} + a[2]\, \overline{c[1]} + a[3]\, \overline{c[2]} + a[4]\, \overline{c[3]} , $$
第一项使用了$b[1]$，第三项使用了$b[15]$。乘以$c[1]$得$X[1] = -2.5 + 3.4410\, i$。定义给出相同数值，即$-\frac52 + \frac52 \cot(\frac\pi5)\, i$。无需长度为5的变换。
:::

::: pitfall pit:fftp-chirp-angle (啁啾的角度)
对于$N = 10^6$，数$\frac{\pi n^2}{N}$增长到约$3 \cdot 10^6$。其舍入误差大小为$3 \cdot 10^6\, u$，并全部进入角度中。因此，先以整数方式将$n^2$对$2N$取模，如第2步所示。不要对$N$取模：当$\lfloor n^2/N \rfloor$为奇数时，这会改变$c[n]$的符号。
:::

对于素数长度还有第二种方法，由拉德早两年发现。它按一个原根的幂来排列频点；原根的幂恰好给出模$N$的全部非零类（除$0$外）。这种方法最终也归结为卷积（@exr:fftp-rader）。

::: check chk:fftp-bluestein
1. 对于$N = 500$和$N = 520$，算法分别取怎样的$L$？
2. 写出$N = 3$的啁啾信号。$c[3] = c[0]$吗？
3. 既然可以自由选择长度，为什么还要把记录补零到长度$2^t$？
:::
