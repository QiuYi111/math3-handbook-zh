---
title: 卷积
---

将$a(x) = 1 + 2x + 3x^2$乘以$b(x) = 4 + 5x$。乘积中$x^{j}$的系数是$\sum_m a_m b_{j - m}$，即所有将$j$表示为$m + (j - m)$的方式之和：
$$ (1 + 2x + 3x^2)(4 + 5x) = 4 + 13x + 22x^2 + 15x^3 . $$
以核$b = (\frac{1}{4}, \frac{1}{4}, \frac{1}{4}, \frac{1}{4})$而言，同样的求和是信号$a$的滑动平均。它是$a$与$b$的卷积。对于长度分别为$L$和$M$的列表，结果长度为$L + M - 1$，需要$LM$次乘法。本节用三次快速傅里叶变换来计算它。

## 循环卷积

变换把输入当作周期函数，因此与之自然配套的是这个求和的周期形式。

::: definition def:tgi-circular-convolution (循环卷积)
$a, b \in \mathbb{C}^{N}$的**循环卷积**是向量$a \circledast b \in \mathbb{C}^{N}$，其分量为
$$ (a \circledast b)_j = \sum_{m = 0}^{N - 1} a_m \, b_{(j - m) \bmod N}, \qquad j = 0, \dots, N - 1 . $$
:::

::: lean def:tgi-circular-convolution
:::

$b$的索引绕到向量末尾。对于$N = 4$，$(a \circledast b)_0 = a_0 b_0 + a_1 b_3 + a_2 b_2 + a_3 b_1$。乘积是可交换的，因为代换$m \mapsto j - m$交换了$a$与$b$的角色。以矩阵形式表示为$a \circledast b = C b$，其中$C$是循环矩阵，其第$m$列是$a$循环下移$m$个位置得到的。

我们用$\hat{a}$表示$a$的未缩放变换，如@eq:tgi-coefficients所示。

::: theorem thm:tgi-convolution (卷积定理)
对于$a, b \in \mathbb{C}^{N}$，圆周卷积的变换是变换值的逐点乘积：
$$ \widehat{a \circledast b}_k = \hat{a}_k \, \hat{b}_k, \qquad k = 0, \dots, N - 1 . $$ {#eq:tgi-convolution}
:::

::: proof
放入$l = (j - m) \bmod N$。当$j$在$0, \dots, N - 1$上变动，而$m$固定时，$l$也随之变动，且$\omega^{-jk} = \omega^{-mk} \omega^{-lk}$因为$j \equiv m + l \pmod N$。所以
$$ \widehat{a \circledast b}_k = \sum_{j} \sum_{m} a_m b_{(j - m) \bmod N} \, \omega^{-jk} = \sum_{m} a_m \omega^{-mk} \sum_{l} b_l \, \omega^{-lk} = \hat{a}_k \hat{b}_k . $$
:::

::: lean thm:tgi-convolution
:::

这个结果就是**卷积定理**。借助@prop:tgi-inverse，它给出一个算法：先变换$a$和$b$，把两个变换逐项相乘，再变换回来。若$N = 2^{p}$，则需要三次 FFT 和$N$次乘法，约$\frac{3}{2} N \log_2 N + N$次复数乘法；直接求和则需要$N^{2}$次。用矩阵来说，傅里叶基使每个循环矩阵对角化，$\hat{a}$列出了特征值。

## 线性卷积通过零填充实现

多项式乘积是线性卷积，不发生环绕；循环卷积会把结果的末尾混到开头。@fig:tgi-convolution比较了一个16个采样点的信号和移动平均的这两种结果。

::: figure fig:tgi-convolution {fig=c1-tgi-convolution width=0.95}
(a) 长度为16的信号$a$，其中$a_j = 1$在$j = 10, \dots, 15$处，核$b = (\frac{1}{4}, \frac{1}{4}, \frac{1}{4}, \frac{1}{4})$（带重音）。(b) 长度为16的循环卷积：平滑信号的最后三个值$\frac{3}{4}, \frac{1}{2}, \frac{1}{4}$环绕到了$j = 0, 1, 2$。(c) 长度为19的线性卷积，先补零到32再计算：同样的值出现在$j = 16, 17, 18$。
:::

解决办法是让向量足够长，使运算结果碰不到末端。

::: proposition prop:tgi-zero-padding (零填充)
设$a$的长度为$L$，$b$的长度为$M$，且设$N \ge L + M - 1$。将两者均用零扩展至长度$N$；这称为**零填充**。则填充后向量的圆周卷积的前$L + M - 1$项等于$a$与$b$的线性卷积$\sum_m a_m b_{j - m}$，其余项为零。
:::

::: proof
修正 $j$ 与 $0 \le j \le N - 1$。一个项 $a_m b_{(j - m) \bmod N}$ 与 $m \ge L$ 的乘积为零。对于 $m < L$ 和 $m > j$，索引 $(j - m) \bmod N = N + j - m$ 至少为 $N - L + 1 \ge M$，因此填充的 $b$ 在这些位置为零。其余项具有 $0 \le j - m$，无环绕，它们是线性卷积的项。对于 $j \ge L + M - 1$，每一项都具有 $j - m \ge M$，因此全部消失。
:::

::: lean prop:tgi-zero-padding
:::

Go函数将长度扩展至不小于$L + M - 1$的最小2的幂，并调用循环卷积：

```go file=examples/C1/fourier/fourier.go region=convolve
m := len(a) + len(b) - 1
n := 1
for n < m {
    n *= 2 // the padded length: a power of 2 that is at least m
}
pa, pb := make([]float64, n), make([]float64, n)
copy(pa, a)
copy(pb, b)
return Circular(pa, pb)[:m]
```

对于两个长度为1000的列表，直接求和需要$10^{6}$次乘法，用 FFT 约需$3.6 \cdot 10^{4}$次。核只有4个值时，直接求和开销更小。

## 长整数

一个整数就是一个多项式在基数处的取值：$123 = 3 + 2 \cdot 10 + 1 \cdot 10^{2}$。整数相乘时，先从最低位开始对各位数字做卷积，再进位。对于$123 \times 45$，$(3, 2, 1)$和$(5, 4)$的卷积是$(15, 22, 13, 4)$。从高位向低位进位，得到各位数字$5$、$22 + 1 = 23 \to 3$、$13 + 2 = 15 \to 5$和$4 + 1 = 5$，因此$123 \times 45 = 5535$。

Go 函数`Multiply`把数字每3位分成一组，以1000为基数，用 FFT 对各级块做卷积，把各项四舍五入到最近的整数后进位。对于$n$位数，传统笔算需要$O(n^{2})$次数字乘法，FFT 方法则需要$O(n \log n)$次浮点运算。测试时，程序包将其与 Go 的`math/big`包在最多10,000位数时进行比较。Schönhage 和 Strassen[@schonhage1971]用模$2^{K} + 1$的算术代替复数，使该方法精确，代价是$O(n \log n \log \log n)$次位运算。Harvey 和 van der Hoeven[@harvey2021]将其降到$O(n \log n)$。

::: pitfall pit:tgi-convolution-rounding
快速傅里叶变换（FFT）以浮点数计算整数的卷积，该方法仅在每项误差小于$\frac{1}{2}$时才精确。各项的增长趋势约为$n B^{2}$，对应于以$B$为底的$n$个块，其舍入误差也随之增长。对于两个各含$3334$个块、共10,000位的随机十进制数，在基底1000下，各项达到约$8 \cdot 10^{8}$，测得的误差约为$2 \cdot 10^{-7}$。在基底$10^{6}$下，相同数值的项接近$4 \cdot 10^{14}$，误差为$0.14$，已非常接近$\frac{1}{2}$，较长的数字会使舍入失效。选择基底前，请先检查数值规模。
:::

::: check chk:tgi-convolution
1. 对$b = (b_0, b_1, b_2, b_3)$计算$(1, 0, 0, 0) \circledast b$和$(0, 1, 0, 0) \circledast b$。
2. $(1, 0, \dots, 0)$的变换是什么？@eq:tgi-convolution对此有何说明？
3. 兰兰的 Go 函数对于长度为 100 和 29 的列表分别选择哪个 $N$？
:::
