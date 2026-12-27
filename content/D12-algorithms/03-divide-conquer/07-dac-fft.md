---
title: 快速傅里叶变换
---

本节用$O(n \log n)$次运算，求出次数小于$n$的多项式在$n$次单位根处的值，并以同样的运算量从这些值插值。这里$n$是 2 的幂，向量的下标从 0 开始编号，与多项式系数的下标一致。运算指复数的加法和乘法，每一运算算作一步。

## 变换

设$\omega = e^{2\pi i/n}$（@def:uni-primitive）。它是本原$n$次单位根，它的幂$\omega^0, \omega^1, \dots, \omega^{n-1}$就是全部$n$个互不相同的$n$次单位根（@thm:uni-roots-of-unity）。

::: definition def:dac-transform (单位根处的变换)
设$a = (a_0, \dots, a_{n-1})$为复数向量，$\omega = e^{2\pi i/n}$。$a$的变换是向量$y = (y_0, \dots, y_{n-1})$，其
$$
y_k = \sum_{j=0}^{n-1} a_j \omega^{jk} = A(\omega^k) , \qquad 0 \le k < n ,
$$
其中$A(x) = \sum_j a_j x^j$。它也称为$a$的离散傅里叶变换。
:::

::: lean def:dac-transform
:::

用霍纳法则，该变换需要$\Theta(n^2)$次运算。因为下面的引理，单位根使每一层都可以拆分@sec:dac-point-value。@fig:dac-roots-of-unity以$n = 8$为例说明了这一点。

::: lemma lem:dac-halving (二分引理)
设$n$为偶数，$\omega$是本原$n$次单位根。则$\omega^{n/2} = -1$，且$\omega^2$是本原$(n/2)$次单位根。因此，$n$个幂$\omega^k$的平方是$\omega^2$的$n/2$个幂，并且$\omega^k$和$\omega^{k + n/2} = -\omega^k$的平方相同。
:::

::: proof
数$z = \omega^{n/2}$满足$z^2 = \omega^n = 1$，所以$z = \pm 1$；又因$\omega$是本原的，且$0 < n/2 < n$，所以$z \ne 1$。因此$z = -1$。其次，$(\omega^2)^j = 1$当且仅当$n$整除$2j$，也就是当且仅当$n/2$整除$j$。所以$\omega^2$是本原$(n/2)$次单位根。
:::

::: lean lem:dac-halving
:::

::: figure fig:dac-roots-of-unity {fig=d12-dac-roots-of-unity width=0.8}
左图：$\omega^k$是八个 8 次单位根，其中$\omega = e^{2\pi i/8}$。相对的两个根$\omega^1$和$\omega^5 = -\omega^1$用虚线相连。右图：它们的平方是四个 4 次单位根$1, \omega^2, \omega^4, \omega^6$，每个 4 次单位根都是两个相对的 8 次单位根的平方。
:::

## 算法

拆分$A(x) = A_e(x^2) + x A_o(x^2)$，其中$A_e$的系数是$a_0, a_2, \dots, a_{n-2}$，$A_o$的系数是$a_1, a_3, \dots, a_{n-1}$。对$0 \le k < n/2$，设$e_k = A_e(\omega^{2k})$，$d_k = A_o(\omega^{2k})$。这两个分别是两部分长度为$n/2$的变换，所用单位根为$\omega^2$。由@lem:dac-halving，对$0 \le k < n/2$有：
$$
y_k = e_k + \omega^k d_k , \qquad y_{k + n/2} = e_k - \omega^k d_k .
$$

::: algorithm alg:dac-fft (快速傅里叶变换)
1. 给定 $a_0, \dots, a_{n-1}$，其中 $n$ 是 2 的幂，$n$ 次本原单位根为 $\omega$
2. 如果 $n = 1$，则返回 $(a_0)$
3. 递归调用，设$e$为$(a_0, a_2, \dots, a_{n-2})$以$\omega^2$为单位根的变换
4. 递归调用，设$d$为$(a_1, a_3, \dots, a_{n-1})$以$\omega^2$为单位根的变换
5. 对于$k = 0$到$n/2 - 1$
6. | 设 $t = \omega^k d_k$、$y_k = e_k + t$ 和 $y_{k+n/2} = e_k - t$
7. 返回 $(y_0, \dots, y_{n-1})$
:::

Go函数`FFT`接受一个符号$s$，并使用根$e^{2\pi i s/n}$，因此$s = 1$给出变换，$s = -1$给出带有$\omega^{-1}$的变换：

```go file=examples/D12/divide/fft.go region=fft
func FFT(a []complex128, s float64) []complex128 {
    n := len(a)
    if n == 1 {
        return []complex128{a[0]}
    }
    h := n / 2
    even, odd := make([]complex128, h), make([]complex128, h)
    for j := range h {
        even[j], odd[j] = a[2*j], a[2*j+1]
    }
    ye, yo := FFT(even, s), FFT(odd, s)
    y := make([]complex128, n)
    for k := range h {
        t := cmplx.Rect(1, s*2*math.Pi*float64(k)/float64(n)) * yo[k]
        y[k], y[k+h] = ye[k]+t, ye[k]-t
    }
    return y
}
```

**快速傅里叶变换**是@alg:dac-fft，或一个通过相同划分计算相同值的算法。

::: theorem thm:dac-fft (快速傅里叶变换)
当$n = 2^k$时，@alg:dac-fft计算$a$的变换，其中乘以$\omega$的幂$\frac{n}{2} \log_2 n$次，加法与减法共$n \log_2 n$次。因此共需$O(n \log n)$次运算。
:::

::: proof
正确性可通过关于$k$的归纳法从上述两个公式得出。两半是根为$\omega^2$的变换，该根是$(n/2)$次本原单位根，依据@lem:dac-halving。设$M(n)$和$S(n)$分别表示乘法和加法的次数。则有$M(1) = S(1) = 0$，且$M(n) = 2M(n/2) + n/2$和$S(n) = 2S(n/2) + n$。每层递归树执行$n/2$次乘法和$n$次加法，共有$k = \log_2 n$层。因此有$M(n) = \frac{n}{2} \log_2 n$和$S(n) = n \log_2 n$。
:::

::: lean thm:dac-fft
:::

## 不使用递归

递归树的叶子按新的顺序存放输入。对$n = 8$，第一次拆分把$a_0, a_2, a_4, a_6$放在左边，第二次把$a_0, a_4$放在$a_2, a_6$前面。叶子上依次是$a_0, a_4, a_2, a_6, a_1, a_5, a_3, a_7$。项$a_j$被放到这样的位置：该位置的 3 位二进制数，是$j$的二进制数的倒序：$a_1 = a_{001}$被放到$100 = 4$。程序可以把数组重新排成这种位逆序，然后从叶子向上，原地合并长度为$2, 4, \dots, n$的块。第 6 行对两个元素做的步骤，因其在@fig:dac-butterfly中的画图形状而叫作蝴蝶。Go 包中的函数`FFTIter`就是这样做的，下面的@alg:dac-ntt有同样的循环。

::: figure fig:dac-butterfly {fig=d12-dac-butterfly width=0.95}
$n = 8$时 FFT 的蝴蝶网络。输入按位逆序进入，三个阶段依次合并长度为 2、4、8 的块。每个蝴蝶把它下方的输入乘以标在它上面的$\omega_m^k$所表示$\omega_m = e^{2\pi i/m}$的幂，并输出和与差。输出$y_0, \dots, y_7$按自然顺序排列。
:::

## 反变换

::: proposition prop:dac-inverse-transform (反变换)
设$y$为$a$以$\omega$为根的变换。则
$$
a_j = \frac{1}{n} \sum_{k=0}^{n-1} y_k \omega^{-jk} , \qquad 0 \le j < n .
$$
所以 $a$等于 $\frac{1}{n}$乘以 $y$的变换，其根为 $\omega^{-1}$，这也是一个原始的 $n$次单位根。
:::

::: proof
将$y_k$的定义代入求和式：
$$
\sum_{k=0}^{n-1} y_k \omega^{-jk} = \sum_{l=0}^{n-1} a_l \sum_{k=0}^{n-1} \omega^{(l-j)k} .
$$
内层求和当$n$整除$l - j$时为$n$，否则为 0（@prop:uni-power-sums）。对$0 \le j, l < n$，$n$整除$l - j$只可能在$l = j$时成立。因此该和为$n a_j$。
:::

::: lean prop:dac-inverse-transform
:::

逆变换也是一种变换，因此快速傅里叶变换在$O(n \log n)$次运算中完成它。

::: theorem thm:dac-convolution (用 FFT 计算乘积)
设$A$和$B$是次数小于$n$的多项式，$N$是满足$N \ge 2n - 1$的最小 2 的幂。把$a$和$b$补零到长度$N$，并设$\hat a$和$\hat b$是它们长度为$N$的变换。则多项式$C = AB$的系数，是向量$(\hat a_k \hat b_k)_{k<N}$以$\omega^{-1}$为单位根变换后的$\frac{1}{N}$倍。这些系数需要$O(n \log n)$次运算。
:::

::: proof
向量$\hat a$包含值$A(\omega^k)$，向量$\hat b$包含$B(\omega^k)$，它们的乘积包含$C(\omega^k)$，共$0 \le k < N$个值。$C$的次数最多为$2n - 2 < N$，因此这些值是$C$的系数的变换，补零至长度$N$。@prop:dac-inverse-transform可还原出原始系数。这三个变换共需$O(N \log N)$次运算，以及乘积$N$和$N < 4n$。
:::

::: lean thm:dac-convolution
:::

Go 包中的函数`PolyMulFFT`实现定理`FFTIter`。两个各有$10^6$个元素的向量，按卷积公式需要约$10^{12}$次乘法。取$N = 2^{21}$时，三次变换共需约$2 \cdot 10^8$次运算。

## 模一个素数的精确乘积

`cmplx.Rect`的值和乘积都带有舍入误差。Go 包的测试表明，当$n \le 1024$时误差小于$10^{-9}$，与按定义进行的变换一致。整数的乘积需要精确的系数，因此舍入误差必须保持在$\frac12$以下；但输入较长时，这一点无法满足。解决办法是模一个素数$P$，在 F1 中的整数模$P$里（即同余）进行计算。

上述证明只用了关于$\omega$的三个事实：$\omega^n = 1$、$\omega^{n/2} = -1$，以及当$\omega^j \ne 1$时的$\sum_k \omega^{jk} = 0$。令$P = 998244353 = 119 \cdot 2^{23} + 1$，它是素数，用不超过$\sqrt{P}$的所有数逐一去除可验证这一点。它的单位群阶数为$P - 1 = 2^{23} \cdot 7 \cdot 17$。计算可得$3^{(P-1)/q} \not\equiv 1 \pmod P$对$q = 2, 7, 17$成立。因此 3 模$P$的阶为$P - 1$，用数论的话说，3 是模$P$的原根。对每个幂$m = 2^r$（$r \le 23$），数$\omega_m = 3^{(P-1)/m} \bmod P$的阶恰好为$m$。模一个素数时，由$z^2 \equiv 1$得$z \equiv \pm 1$，所以$\omega_m^{m/2} \equiv -1$。若$\omega^j \ne 1$，则$(\omega^j - 1) \sum_k \omega^{jk} = \omega^{jn} - 1 \equiv 0$，而$\omega^j - 1$有模逆元，所以其和为 0。由费马小定理（@thm:fermat-little），除以$n$等于乘以$n^{P-2}$。

::: algorithm alg:dac-ntt (在模$P$意义下的变换)
1. 给定 $a_0, \dots, a_{n-1}$ 模 $P$，其中 $n = 2^r$ 和 $r \le 23$
2. 将$a$重新排列为位反序。
3. 对于$m = 2, 4, \dots, n$
4. | 让 $w = 3^{(P-1)/m} \bmod P$
5. | 每个块 $a_b, \dots, a_{b+m-1}$ 与 $b = 0, m, 2m, \dots$
6. | | 对 $k = 0$ 到 $m/2 - 1$
7. | | | 设 $u = a_{b+k}$ 和 $t = w^k a_{b+k+m/2} \bmod P$
8. | | | 设 $a_{b+k} = (u + t) \bmod P$ 和 $a_{b+k+m/2} = (u - t) \bmod P$
:::

求逆时，程序在第 4 行使用$w^{-1} \equiv w^{P-2}$，然后把每个元素乘以$n^{P-2}$：

```go file=examples/D12/divide/fft.go region=ntt
func NTT(a []uint64, invert bool) {
    n := len(a)
    BitReverse(a)
    for m := 2; m <= n; m *= 2 {
        w := PowMod(G, (P-1)/uint64(m))
        if invert {
            w = PowMod(w, P-2)
        }
        for b := 0; b < n; b += m {
            x := uint64(1)
            for k := range m / 2 {
                u, t := a[b+k], x*a[b+k+m/2]%P
                a[b+k], a[b+k+m/2] = (u+t)%P, (u+P-t)%P
                x = x * w % P
            }
        }
    }
    if invert {
        inv := PowMod(uint64(n), P-2)
        for i := range a {
            a[i] = a[i] * inv % P
        }
    }
}
```

函数`MulNTT`将两个各有$n$位十进制数字的整数相乘。乘积的每个系数至多为$81n$，而当$n < 1.2 \cdot 10^7$时，这小于$P$。因此，模$P$的系数就是真实系数，再做一次进位处理即可得到各位数字。长度$N$必须整除$2^{23}$，所以该方法适用于约 400 万位以内的数，需要$O(n \log n)$次字运算。该软件包的测试将`MulNTT`与`math/big`进行比较。

::: check chk:dac-fft
1. 计算$(1, 2, 3, 4)$的变换，使用$\omega = i$。
2. 写出$a_0, \dots, a_{15}$的位反序。
3. FFT 对 $n = 1024$进行多少次复数乘法？按定义进行变换需要多少次复数乘法？
:::
