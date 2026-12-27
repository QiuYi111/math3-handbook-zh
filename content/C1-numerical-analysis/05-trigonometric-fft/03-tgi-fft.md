---
title: 基2算法
---

一张照片有数百万个像素。对$N = 2^{20}$个样本，直接计算@eq:tgi-coefficients需要$10^{12}$次复数乘法，而本节的快速傅里叶变换只需约$10^{7}$次：前者要数小时，后者只需几秒。

## 拆分为偶数样本和奇数样本

设$N$为偶数，并把$F_k$的求和拆成$j = 2l$为偶数和$j = 2l + 1$为奇数的两项。由于$\omega_N^{2} = \omega_{N/2}$，
$$ F_k = \sum_{l = 0}^{N/2 - 1} f_{2l} \, \omega_{N/2}^{-lk} + \omega_N^{-k} \sum_{l = 0}^{N/2 - 1} f_{2l + 1} \, \omega_{N/2}^{-lk} = E_k + \omega_N^{-k} O_k , $$ {#eq:tgi-split}
其中$E$和$O$分别是偶数样本和奇数样本的长度为$N/2$的变换。对$k$而言，两者的周期都是$N/2$，且$\omega_N^{-(k + N/2)} = -\omega_N^{-k}$。因此，对$k = 0, \dots, N/2 - 1$，
$$ F_k = E_k + \omega_N^{-k} O_k, \qquad F_{k + N/2} = E_k - \omega_N^{-k} O_k . $$ {#eq:tgi-butterfly}
每个乘积$\omega_N^{-k} O_k$可供两个输出共用。

::: definition def:tgi-butterfly (蝴蝶)
以旋转因子$w$定义的**蝶形运算**是$\mathbb{C}^{2}$中的映射$(a, b) \mapsto (a + wb, \; a - wb)$。它需要一次复数乘法和两次复数加法。
:::

::: lean def:tgi-butterfly
:::

这个名字来自它的图示形状：两条交叉的线。Go 函数`FFTRecursive`按@eq:tgi-butterfly实现：

```go file=examples/C1/fourier/fourier.go region=fft-recursive
n := len(f)
if n == 1 {
    return []complex128{f[0]}
}
even := make([]complex128, n/2)
odd := make([]complex128, n/2)
for j := 0; j < n/2; j++ {
    even[j], odd[j] = f[2*j], f[2*j+1]
}
E, O := FFTRecursive(even), FFTRecursive(odd)
F := make([]complex128, n)
for k := 0; k < n/2; k++ {
    t := cmplx.Rect(1, -2*math.Pi*float64(k)/float64(n)) * O[k]
    F[k], F[k+n/2] = E[k]+t, E[k]-t // the butterfly
}
return F
```

::: theorem thm:tgi-fft-count (基2快速傅里叶变换的代价)
设$N = 2^{p}$。把递推@eq:tgi-butterfly一直用到长度为 1 的变换，就得到$f$的变换$F$，共用了$\frac{N}{2} \log_2 N$个蝶形运算，即$\frac{N}{2} \log_2 N$次复数乘法和$N \log_2 N$次复数加法。
:::

::: proof
长度为 1 的变换就是$F_0 = f_0$，不需要任何运算。对$N = 2^{p}$且$p \ge 1$，由@eq:tgi-split可知@eq:tgi-butterfly成立，它用了两个长度为$N/2$的变换和$N/2$个蝶形运算。因此蝶形运算的个数$B(N)$满足$B(1) = 0$和$B(N) = 2B(N/2) + N/2$。于是$B(N)/N = B(N/2)/(N/2) + \frac{1}{2}$，从而$B(N)/N = p/2$，并有$B(N) = \frac{N}{2} p$。
:::

::: lean thm:tgi-fft-count
:::

这个计数包括$w = 1$的蝶形运算。这样的蝶形运算共有$N - 1$个，即递归中$N - 1$个长度至少为 2 的变换里各有一个，所以非平凡乘法的个数是$\frac{N}{2} \log_2 N - N + 1$。一次复数乘法需要 4 次实数乘法和 2 次实数加法，因此快速傅里叶变换约需$5 N \log_2 N$次实数运算。@fig:tgi-cost比较了这些计数。

::: figure fig:tgi-cost {fig=c1-tgi-cost width=0.95}
复数乘法次数随$N = 2, 4, \dots, 2^{21}$的变化，采用以十为底的幂的对数刻度：$N^{2}$是直接计算（黑色），$\frac{N}{2} \log_2 N$是基2快速傅里叶变换（强调色）。两者的比值$2N/\log_2 N$在$N = 1024$处为 205，在$N = 2^{21}$处为$2 \cdot 10^{5}$。
:::

测量时间与计数相对应。在一台服务器的一个核心上，Go 函数`DFT`和`FFT`在$N = 1024$中分别耗时$27.5$毫秒和$0.31$毫秒，在$N = 16384$中分别耗时$6.94$秒和$14.7$毫秒，比值分别为89和472。

## 迭代形式

递归在每一层都要分配新数组，而实际程序改为原地计算。把递归展开，得到$N = 8$的情形。第一次分割按下标的最低位对样本分组：$(f_0, f_2, f_4, f_6)$和$(f_1, f_3, f_5, f_7)$。第二次分割把每半再按倒数的下一位分组，依此类推。到最后，样本的排列顺序是$f_0, f_4, f_2, f_6, f_1, f_5, f_3, f_7$。用二进制写时，$4 = 100_2$排在位置$1 = 001_2$，$6 = 110_2$排在位置$3 = 011_2$：每个下标都排在它的二进制位倒过来读所表示的位置。

::: definition def:tgi-bit-reversal (位逆序排列)
设$N = 2^{p}$，把$j = b_{p - 1} 2^{p - 1} + \dots + b_1 2 + b_0$写成各位为$b_i \in \{0, 1\}$的二进制数。它的位反转是$r(j) = b_0 2^{p - 1} + b_1 2^{p - 2} + \dots + b_{p - 1}$。长度为$N$的向量的**位反序置换**把下标为$j$的元素移到下标$r(j)$的位置。
:::

::: lean def:tgi-bit-reversal
:::

由于$r(r(j)) = j$，这个置换是自身的逆。它通过交换$j < r(j)$中每一对$f_j$和$f_{r(j)}$，在原数组上直接完成。@fig:tgi-bit-reversal展示了$N = 16$的情形。

::: figure fig:tgi-bit-reversal {fig=c1-tgi-bit-reversal width=0.95}
$N = 16$的位反序置换。上排每个带四位二进制的下标$j$与下排的$r(j)$相连。对$1 \leftrightarrow 8$、$3 \leftrightarrow 12$等成对的数进行交换；下标$0$、$6$、$9$和$15$从两边读都一样，留在原位（强调色）。
:::

置换之后，算法从下往上逐层执行递归。在第$s = 1, \dots, p$阶段，它用因子$\omega_m^{-k}$、$k = 0, \dots, m/2 - 1$的蝶形运算把相邻的长度为$m/2$的块合并起来，即$m = 2^{s}$，得到长度为$m$的变换。@fig:tgi-butterfly画出了$N = 8$的整个计算过程。

::: figure fig:tgi-butterfly {fig=c1-tgi-butterfly width=0.95}
长度 8 的快速傅里叶变换的蝶形图。样本以位反序从左侧输入，变换结果$F_0, \dots, F_7$以自然顺序从右侧输出。第 1 阶段合并相邻的行，第 2 阶段用因子$1$和$w_4^{1} = \omega_4^{-1}$合并相距两行的行，第 3 阶段合并相距四行的行。第 3 阶段中用因子$w_8^{1} = \omega_8^{-1}$合并第 1 行与第 5 行的蝶形运算以强调色标出。
:::

这些 Go 函数先用机器字的位反转完成置换，再依次执行各阶段：

```go file=examples/C1/fourier/fourier.go region=bit-reverse
n := len(f)
shift := 64 - bits.Len(uint(n-1))
for j := 0; j < n; j++ {
    r := int(bits.Reverse64(uint64(j)) >> shift)
    if j < r {
        f[j], f[r] = f[r], f[j]
    }
}
```

```go file=examples/C1/fourier/fourier.go region=fft-iterative
n := len(f)
if n <= 1 {
    return
}
BitReverse(f)
for m := 2; m <= n; m *= 2 { // the length of the transforms built in this stage
    for k := 0; k < m/2; k++ {
        w := cmplx.Rect(1, -2*math.Pi*float64(k)/float64(m))
        for s := 0; s < n; s += m {
            t := w * f[s+k+m/2]
            f[s+k], f[s+k+m/2] = f[s+k]+t, f[s+k]-t
        }
    }
}
```

逆变换是函数`IFFT`。由@prop:tgi-inverse，它先对输入取共轭，再调用`FFT`，接着再次取共轭并除以$N$，因此要多一次快速傅里叶变换和$O(N)$次运算。程序包的测试将`FFT`与`DFT`比较，并检查`IFFT`能否还原`FFT`。

## 其他长度

分裂@eq:tgi-split对$N$的任意因子都成立。若$N = N_1 N_2$，则求和拆成$N_1$个长度为$N_2$的变换，再用长度为$N_1$的小变换和旋转因子合并。这就是 Cooley 和 Tukey [@cooley1965] 的一般算法，@exr:tgi-radix-3推导了$N_1 = 3$的情形。当$N$为素数时，其他方法把变换化为卷积，因此程序库能在$O(N \log N)$次运算内完成任意长度的变换，当$N$只含小的素因子时最快。

反例：把$N$分成两半、每半的输出都用自己的直接求和来计算的算法，仍然需要$2 \cdot N \cdot \frac{N}{2} = N^{2}$次乘法。快速傅里叶变换的节省来自@eq:tgi-butterfly，其中每个乘积$\omega_N^{-k} O_k$被用了两次，并且每一层都重复这一点。

::: pitfall pit:tgi-pad-length
如果想得到插值函数或傅里叶系数，就不要用零把样本补齐到 2 的幂。补齐后的向量对应不同的变换，频率不同，而且在数据末端会出现跳跃。零填充适用于卷积，如@sec:tgi-convolution所示。
:::

::: check chk:tgi-fft
1. 写出$N = 8$时每个下标的位反转，并列出不动点。
2. 长度 16 的基2快速傅里叶变换用多少个蝶形运算？其中多少个满足$w = 1$？
3. 将@eq:tgi-butterfly应用一次，由$(1, 3)$和$(2, 4)$的变换计算$(1, 2, 3, 4)$的变换。
:::
