---
title: 快速傅里叶变换
---

$\omega_N = e^{2\pi i/N}$。本节计算普通的和。
$$ A_k = \sum_{j=0}^{N-1} a_j \, \omega_N^{-jk} , \qquad k = 0, \dots, N - 1 , $$ {#eq:fagr-plain}
所以$\hat a(k) = \frac1N A_k$采用第9.3节的记号。其思想是，一半的指数会重复。如果$N = 2m$，则$\omega_N^2 = \omega_m$和$\omega_N^m = -1$。因此，偶数索引$j$仅看到$\mathbb{Z}/m\mathbb{Z}$的波，奇数索引在提取了因子$\omega_N^{-k}$后也如此。A2将这一步设为练习题，@exr:cip-fft，并使用单位缩放。

::: theorem thm:fagr-fft (基 2 变换) {lean="none: Mathlib has no fast Fourier transform"}
设$N = 2m$，设$E_k$和$O_k$分别为$(a_0, a_2, \dots, a_{N-2})$和$(a_1, a_3, \dots, a_{N-1})$的长度为$m$的平和。则对$0 \le k < m$
$$ A_k = E_k + \omega_N^{-k} O_k , \qquad A_{k + m} = E_k - \omega_N^{-k} O_k . $$ {#eq:fagr-step}
对于$N = 2^n$，重复使用这一步骤可计算所有$A_k$，需进行$\frac N2 \log_2 N$次复数乘法和$N \log_2 N$次复数加法与减法。
:::

::: proof
将@eq:fagr-plain拆分为含有$j = 2r$和$j = 2r + 1$的项，用于$0 \le r < m$。由于$\omega_N^{-2rk} = \omega_m^{-rk}$，
$$ A_k = \sum_{r=0}^{m-1} a_{2r} \, \omega_m^{-rk} + \omega_N^{-k} \sum_{r=0}^{m-1} a_{2r+1} \, \omega_m^{-rk} . $$
对于$0 \le k < m$这是第一个公式。在$k + m$处，两个和具有相同的值，因为$\omega_m^{-rm} = 1$，且因子是$\omega_N^{-k-m} = -\omega_N^{-k}$。这是第二个公式。

设$M(N)$为$N = 2^n$所需的乘法次数。对于$N = 1$，有$A_0 = a_0$和$M(1) = 0$。每一步使用两个长度为$m$的变换，以及$m$个$\omega_N^{-k} O_k$乘积，因此得到$M(2m) = 2M(m) + m$。若$M(m) = \frac m2 \log_2 m$，则$M(2m) = m \log_2 m + m = m \log_2(2m)$，由$n$上的归纳法可得该公式。此步骤还使用了$2m$次加法与减法，同样的归纳法可得$N \log_2 N$次。
:::

该方法是**库利-图基算法**用于$2$的场合。我们对@eq:fagr-step中的每一对计一次乘法，即使因子为$1$或$-i$时本不需要乘法运算也如此计数。依此规则，$N = 8$需要$12$次乘法，$N = 1024$需要$5120$次，而直接求和需要$1024^2 = 1048576$次，约为$205$倍之多。对于$N = 2^{20}$，商约为$10^5$（@fig:fagr-count）。

::: figure fig:fagr-count {fig=n8-fagr-count width=0.85}
$N = 2^n$个点的复数乘法次数对数刻度。实心点：直接求和。空心点：基数为2的变换。虚线段位于$N = 1024$。
:::

::: algorithm alg:fagr-fft (基 2 变换)
通过递归：

1. $a_0, \dots, a_{N-1}$与$N = 2^n$。若$N = 1$，则返回$a_0$。
2. 计算具有偶数索引和奇数索引的数值的变换$E$和$O$，采用此算法。
3. 对于$0 \le k < \frac N2$计算$t = \omega_N^{-k} O_k$，并设$A_k = E_k + t$和$A_{k + N/2} = E_k - t$。
4. 输出：$A_0, \dots, A_{N-1}$。

就地：

1. 一个长度为$N = 2^n$的数组$a$。交换$a_j$和$a_{r(j)}$，对于所有$j$与$j < r(j)$，其中$r(j)$具有$j$的相反顺序的$n$位二进制数字。
2. 对于 $m = 1, 2, 4, \dots, \frac N2$，将 $a$ 分成长度为 $2m$ 的块。在每个块中，对于 $0 \le k < m$，设 $u$ 和 $v$ 为第 $k$ 和 $k + m$ 个位置上的元素，设 $t = \omega_{2m}^{-k} v$，并将 $u, v$ 替换为 $u + t, u - t$。
3. 输出数组 $a$，目前包含 $A_0, \dots, A_{N-1}$。
:::

```go file=examples/N8/fft/fft.go region=recursion
if N == 1 {
    return []complex128{a[0]}, 0
}
m := N / 2
even, odd := make([]complex128, m), make([]complex128, m)
for j := range m {
    even[j], odd[j] = a[2*j], a[2*j+1]
}
E, c1 := FFT(even)
O, c2 := FFT(odd)
A := make([]complex128, N)
for k := range m {
    t := root(k, N) * O[k]
    A[k], A[k+m] = E[k]+t, E[k]-t
}
return A, c1 + c2 + m
```

递推首先按索引的最后一位二进制数字进行划分，然后将每一半再按倒数第二位二进制数字划分，依此类推。在最底层，数字为$j_{n-1} \dots j_1 j_0$的索引位于位置$j_0 j_1 \dots j_{n-1}$。这是第一步的交换。交换之后，相邻的配对是长度为$1$的变换，需先进行组合，如@fig:fagr-butterfly所示。

```go file=examples/N8/fft/fft.go region=inplace
for j := range N {
    r := int(bits.Reverse64(uint64(j)) >> (64 - n))
    if j < r {
        a[j], a[r] = a[r], a[j]
    }
}
for m := 1; m < N; m *= 2 {
    for s := 0; s < N; s += 2 * m {
        for k := range m {
            t := w[k*(N/(2*m))] * a[s+m+k]
            a[s+k], a[s+m+k] = a[s+k]+t, a[s+k]-t
            count++
        }
    }
}
return count
```

::: figure fig:fagr-butterfly {fig=n8-fagr-butterfly width=0.95}
原地变换在$8$点上，从左到右进行三次传递，每次传递使用$m = 1, 2, 4$。每一次交叉通过$(u, v) \mapsto (u + t, u - t)$连接两条导线，其中$t$等于下侧导线因子的$v$倍。共有$12$个交叉。较重的交叉计算$A_1$和$A_5$。
:::

::: example ex:fagr-fft-four (手算四个点)
对于$a = (1, 2, 3, 4)$，偶部$(1, 3)$具有$E = (4, -2)$，奇部$(2, 4)$具有$O = (6, -2)$。以$\omega_4^{-1} = -i$为步长得到$A_0 = 4 + 6 = 10$、$A_2 = 4 - 6 = -2$、$A_1 = -2 + (-i)(-2) = -2 + 2i$和$A_3 = -2 - 2i$。除以$\sqrt 4$后，得到第9.1节中的向量$X$。
:::

逆运算无需新程序。由@eq:fagr-inversion，$a_j = \frac1N \sum_k A_k \omega_N^{jk}$。这个和的共轭就是数字$\overline{A_k}$的普通变换。因此对$A_k$取共轭，进行变换，再取共轭，除以$N$。

## 其他长度

同样的分解适用于$N = pm$中的任意$p \ge 2$。将$j = pr + s$表示为$0 \le s < p$。然后
$$ A_k = \sum_{s=0}^{p-1} \omega_N^{-sk} \sum_{r=0}^{m-1} a_{pr+s} \, \omega_m^{-rk} , $$ {#eq:fagr-general-step}
内层求和是长度为$m$的$p$变换。因子$\omega_N^{-sk}$位于两层求和之间。当长度是两个互素数的乘积时，可以避免这些因子。

设 $N = pq$ 与 $\gcd(p, q) = 1$。对于 $u$ 模 $p$ 和 $v$ 模 $q$，令 $j = qu + pv$ 模 $N$。不同的数对给出不同的 $j$：模 $p$，$j$ 的类是 $qu$，且 $q$ 在模 $p$ 下有逆元，因此 $j$ 决定 $u$，同样地，$v$ 也如此。所以所有 $N$ 类恰好出现一次。由于 $\frac{jk}{N} = \frac{uk}{p} + \frac{vk}{q}$，
$$ A_k = \sum_{u=0}^{p-1} \omega_p^{-uk} \sum_{v=0}^{q-1} a_{qu+pv} \, \omega_q^{-vk} . $$ {#eq:fagr-coprime-step}
内层求和仅依赖于$u$和$k$对$q$取模，外层求和则使用$k$对$p$取模。因此，先进行$p$次长度为$q$的变换，再进行$q$次长度为$p$的变换，得到一个由配对$(k \bmod p, k \bmod q)$索引的数组。根据中国剩余定理（@thm:chinese-remainder），每一对恰好对应一个$k$对$N$取模的类。在第9.2节的语言中，$\mathbb{Z}/pq\mathbb{Z}$同构于$\mathbb{Z}/p\mathbb{Z} \times \mathbb{Z}/q\mathbb{Z}$，而@eq:fagr-coprime-step是作用在乘积上的变换。在直接和内部，它需要$pq^2 + qp^2 = N(p + q)$次乘法运算，对于$N = 15$而言，即为$120$代替$225$的情况。

D12卷讲算法，以基2变换为例说明分治。

::: check chk:fagr-fft
1. radix-2 变换计算 $N = 16$ 需要多少次乘法？
2. 就地版本第1步之后，对$N = 8$，$a_3$位于何处？
3. 为什么@eq:fagr-coprime-step需要$\gcd(p, q) = 1$？
:::
