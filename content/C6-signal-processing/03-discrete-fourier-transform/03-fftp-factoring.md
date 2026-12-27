---
title: 按长度分解
---

@eq:fftp-dft需要$N^2$次乘法。@thm:fagr-fft的快速变换把记录分成偶数样本和奇数样本，因此长度必须是偶数。同样的思路适用于$N$的每个因子。

设$N = N_1 N_2$。把时间和频点各用两位数写出，但顺序相反：
$$ n = n_1 + N_1 n_2 , \qquad k = k_2 + N_2 k_1 , \qquad 0 \le n_1, k_1 < N_1 , \quad 0 \le n_2, k_2 < N_2 . $$ {#eq:fftp-digits}
带余除法表明，每个$n$以及从$0$到$N - 1$的每个$k$，都恰有一种这样的形式。

::: theorem thm:fftp-cooley-tukey (库利和图基)
设$N = N_1 N_2$，其中$N_1, N_2 \ge 1$为任意整数，并使用数字@eq:fftp-digits。于是
$$ X[k_2 + N_2 k_1] = \sum_{n_1 = 0}^{N_1 - 1} e^{-2\pi i n_1 k_1/N_1} \bigg( e^{-2\pi i n_1 k_2/N} \sum_{n_2 = 0}^{N_2 - 1} x[n_1 + N_1 n_2]\, e^{-2\pi i n_2 k_2/N_2} \bigg) . $$ {#eq:fftp-split}
因此，一个长度为$N$的变换由以下部分组成：先做$N_1$个长度为$N_2$的变换，再乘以$e^{-2\pi i n_1 k_2/N}$中的数，共$N$次，最后做$N_2$个长度为$N_1$的变换。
:::

::: proof
两个下标之积除以N后，
$$ nk = (n_1 + N_1 n_2)(k_2 + N_2 k_1) = n_1 k_2 + N_2 n_1 k_1 + N_1 n_2 k_2 + N n_2 k_1 . $$
除以$N$。最后一项变为整数，并贡献因子1。其余三项分别给出$\frac{n_1 k_2}{N}$、$\frac{n_1 k_1}{N_1}$和$\frac{n_2 k_2}{N_2}$。将此结果代入@eq:fftp-dft，先对$n_2$求和。对于每一个$n_1$，内层求和是长度为$N_2$的变换，在$k_2$中进行。对于每一个$k_2$，外层求和是长度为$N_1$的变换，在$k_1$中进行。
:::

::: lean thm:fftp-cooley-tukey
:::

因子$e^{-2\pi i n_1 k_2/N}$是[旋转因子]{.idx}。该定理不要求$N_1$和$N_2$互质，因此它也能把$1024$和$9$分解，而不仅是$12$。去掉旋转因子，就得到两组互不相关的变换，其结果是错的，对所有$N_1, N_2 \ge 2$都是如此。@thm:fagr-fft就是$N_1 = 2$的情形。@fig:fftp-factoring展示了$N = 12$的两种顺序。

::: figure fig:fftp-factoring {fig=c6-fftp-factoring width=0.95}
$N = 12 = 3 \cdot 4$的下标。左：时间$n = n_1 + 3n_2$。每一行做长度为4的变换。中：旋转因子$e^{-2\pi i n_1 k_2/12}$的指数$n_1 k_2$。右：列变换后得到的频点$k = k_2 + 4k_1$，列变换长度为3。阴影：结果中的一行和一列。
:::

在图中，时间沿列向下，频点沿行排列。

::: example ex:fftp-length-six (用长度2和3得到长度6)
设$x = (0, 1, 2, 3, 4, 5)$，$N_1 = 2$，$N_2 = 3$。偶数样本$(0, 2, 4)$的变换是$E = (6, -3 + \sqrt3\, i, -3 - \sqrt3\, i)$。奇数样本比偶数样本大1，所以只有第0个频点改变：$O = (9, -3 + \sqrt3\, i, -3 - \sqrt3\, i)$。

$n_1 = 1$的旋转因子是$1$、$e^{-\pi i/3} = \frac{1 - \sqrt3\, i}{2}$和$e^{-2\pi i/3} = \frac{-1 - \sqrt3\, i}{2}$。与$O$相乘得到$9$和
$$ (-3 + \sqrt3\, i)\, \tfrac{1 - \sqrt3\, i}{2} = 2\sqrt3\, i , \qquad (-3 - \sqrt3\, i)\, \tfrac{-1 - \sqrt3\, i}{2} = 2\sqrt3\, i . $$
长度为2的变换就是一个和与一个差。因此$X[k_2]$和$X[k_2 + 3]$分别是$6 \pm 9$、$-3 + \sqrt3\, i \pm 2\sqrt3\, i$和$-3 - \sqrt3\, i \pm 2\sqrt3\, i$。按顺序写为
$$ X = (15,\ -3 + 3\sqrt3\, i,\ -3 + \sqrt3\, i,\ -3,\ -3 - \sqrt3\, i,\ -3 - 3\sqrt3\, i) . $$
$k$和$6 - k$互为共轭，正如@prop:fftp-bins(c)所要求的那样。
:::

## 全部质因数

长度为$N_2$的变换可以继续分解，如此一直分到质数。这就是**混合基快速傅里叶变换**：各个因子（基数）可以不同。

::: algorithm alg:fftp-mixed (混合基变换)
输入：$x[0], \dots, x[N-1]$，其中$N \ge 1$。

1. 若$N$是$1$或质数，返回和@eq:fftp-dft；令$p$为$N$的最小质因数
2. $m \leftarrow N/p$
3. 对$a = 0, \dots, p - 1$：用本算法变换$x[a], x[a + p], \dots, x[a + p(m-1)]$，结果是$Y_a$
4. 对$k = 0, \dots, m - 1$
5. | $c_a \leftarrow e^{-2\pi i ak/N}\, Y_a[k]$，对$a = 0, \dots, p - 1$
6. | $X[k], X[k + m], \dots, X[k + (p-1)m] \leftarrow$ 把@eq:fftp-dft变换为 $c_0, \dots, c_{p-1}$
7. 返回$X$
:::

```go file=examples/C6/fft/fft.go region=mixed
N, p := len(x), factor(len(x))
if p == N {
    return DFT(x)
}
m := N / p
parts := make([][]complex128, p)
for a := range parts {
    s := make([]complex128, m)
    for b := range s {
        s[b] = x[a+p*b]
    }
    parts[a] = Mixed(s)
}
X, c := make([]complex128, N), make([]complex128, p)
for k := range m {
    for a := range c {
        c[a] = root(a*k, N) * parts[a][k]
    }
    for j, v := range DFT(c) {
        X[k+m*j] = v
    }
}
return X
```

代价是多少？设$C(N)$为复乘法的次数，包括乘以因子1。质数长度的代价是$C(p) = p^2$。分解给出$C(N) = p\, C(m) + N + m p^2$，因此$\frac{C(N)}{N} = \frac{C(m)}{m} + 1 + p$。对$N = p_1 p_2 \cdots p_r$，其中质数为$p_i$，得到
$$ C(N) = N (p_1 + p_2 + \dots + p_r + r - 1) . $$ {#eq:fftp-cost}
由同样的递推关系可知，加法次数为$N \sum_i (p_i - 1)$。因此，代价的量级为$N(p_1 + \dots + p_r)$。对于$N = 1000 = 2^3 \cdot 5^3$，只需$26000$次乘法，而不是一百万次。对于素数$1009$，其值为$1009^2 = 1018081$，没有任何改善。@fig:fftp-costs展示了代价从一个长度到下一个长度时如何跳变。

## 实信号与分裂基

一个实数记录中的数值个数是复数记录的一半，工作量也可以减半。

::: proposition prop:fftp-real (实信号) {lean="none: the two half-length transforms for a real signal need the discrete Fourier transform on Fin N with a split into even and odd indices, which Mathlib does not have in this form"}
设$N$为偶数，$x$为实数。对$0 \le n < \frac N2$，令$z[n] = x[2n] + i\, x[2n+1]$，其中变换$Z$的长度为$\frac N2$，且$Z[\frac N2] = Z[0]$。对于$0 \le k < \frac N2$，设
$$ E[k] = \tfrac12 \big( Z[k] + \overline{Z[\tfrac N2 - k]} \big) , \qquad O[k] = \tfrac{1}{2i} \big( Z[k] - \overline{Z[\tfrac N2 - k]} \big) . $$
然后 $X[k] = E[k] + e^{-2\pi i k/N}\, O[k]$ 和 $X[k + \frac N2] = E[k] - e^{-2\pi i k/N}\, O[k]$。
:::

你将在@exr:fftp-real中证明这一点。只需一次长度为原长一半的复变换，再进行$N$次运算就足够了。

对于2的幂，运算次数还可以进一步减少。计算实数运算量：一次复数乘法算六次运算，一次复数加法算两次运算。基数为2的变换有$\frac N2 \log_2 N$次乘法和$N \log_2 N$次加法，共需$5N \log_2 N$次运算，当$N = 1024$时为$51200$。有些乘法是乘以$1$或$-i$，不需要任何运算；乘以$\frac{\pm 1 \pm i}{\sqrt2}$的乘法需要四次运算。利用这些节省，基数为2的变换对$N \ge 4$需要$5N \log_2 N - 10N + 16$次运算，此处为$40976$。

分裂基{.idx}变换将偶数样本单独作为一部分，将奇数样本分成两个长度为$\frac N4$的部分。对$N = 2^t \ge 2$个样本进行变换，需要$4N \log_2 N - 6N + 8$次运算[@duhamelhollmann1984]。对于$N = 1024$，这是$34824$，比做了同样节省的基数为2的变换少15%。推导见@exr:fftp-split-radix。

::: check chk:fftp-factoring
1. @eq:fftp-cost对$N = 12$给出多少个复数乘法？与$N^2$比较。
2. 在@eq:fftp-split中设$N_1 = 4$和$N_2 = 2$。哪些旋转因子不是$1$？
3. 一条记录有 $N = 1009$ 个样本。如果你去掉最后一个样本并使用 $N = 1008 = 2^4 \cdot 3^2 \cdot 7$ 代替，变换会显示什么？需要多少个乘积？
:::
