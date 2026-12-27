---
title: 离散变换再次出现
---

A2 把$\mathbb{C}^N$中向量$x$的离散傅里叶变换（@def:cip-dft）定义为：
$$ X_k = \frac{1}{\sqrt N} \sum_{j=0}^{N-1} e^{-2\pi i jk/N} x_j , \qquad k = 0, \dots, N - 1 . $$ {#eq:fagr-unitary}
加上因子$\frac{1}{\sqrt N}$后，它是酉映射（@prop:cip-dft-unitary）。对于$x = (1, 2, 3, 4)$，它给出$X = (5, -1 + i, -1, -1 - i)$，且两个向量的平方长度都是$30$（@ex:cip-dft-four）。

把$j$索引成模$N$的剩余类最好，因为当$j$或$k$增加$N$时，$e^{-2\pi i jk/N}$不变。所以$\mathbb{C}^N$中的向量是$\mathbb{Z}/N\mathbb{Z}$上的函数，而@eq:fagr-unitary将其与波$e^{2\pi i jk/N}$作比较。这类波在本书中已出现三次：

- 在圆上，$e^{in\theta}$对每个整数$n$；
- 在直线上，对每个实数$\xi$定义$e^{2\pi i x\xi}$；
- 在$\mathbb{Z}/N\mathbb{Z}$上，对每个类$k$定义$e^{2\pi i jk/N}$。

每种情况下，波的模都是$1$，并且把和变成积，如$e^{in(\theta + \eta)} = e^{in\theta} e^{in\eta}$所示。本章的第一个问题是这种性质能走多远。第9.2节把它作为任意有限阿贝尔群上波的定义，第9.3节证明总有足够多的波。第9.5节讲解JPEG格式所用的余弦，A1 在第13.7节提到过它们。

第二个问题是如何计算。定义@eq:fagr-unitary要对$N$个$k$值各做$N$个乘积。

::: algorithm alg:fagr-dft (直接变换)
1. 输入：复数$a_0, \dots, a_{N-1}$。
2. 储存$w_r = e^{-2\pi i r/N}$的幂值用于$r = 0, \dots, N - 1$。
3. 对每个$k = 0, \dots, N - 1$，把$a_j w_r$与$r = jk \bmod N$的乘积相加，其中$j = 0, \dots, N - 1$，并将和记为$A_k$。
4. 输出：$A_0, \dots, A_{N-1}$，共做$N^2$次复数乘法。
:::

```go file=examples/N8/fft/fft.go region=dft
A := make([]complex128, N)
for k := range N {
    for j := range N {
        A[k] += a[j] * w[j*k%N]
        count++
    }
}
return A, count
```

对于包含$44100$个样本的一秒声音，这大约需要$1.9 \cdot 10^9$次乘法。第9.6节提出了一种更快的方法。

求和式前有三个因子因子，因此我们现在确定自己的约定。算法和 Mathlib 一样，计算普通的和$A_k$。A2 取$X_k = \frac{1}{\sqrt N} A_k$。从第9.3节起，函数的变换是平均值$\frac1N A_k$，和圆上的傅里叶系数一样。

::: check chk:fagr-examples
1. 对于$x = (1, 2, 3, 4)$，普通的和$A_k$与平均值$\frac14 A_k$分别是多少？
2. 哪些性质是圆上的波、直线上的波和$\mathbb{Z}/N\mathbb{Z}$上的波共有的？
3. @alg:fagr-dft对$N = 1024$需要多少次乘法？
:::
