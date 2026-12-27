---
title: 整数的快速乘法
---

一个$n$位的$B$进制整数是$x = \sum_{j<n} x_j B^j$，各位数字为$0 \le x_j < B$。学校算法把$x$的每一位与$y$的每一位相乘，共得到$n^2$个数字乘积，然后逐行相加。D1 第16.5节介绍了卡拉茨巴的想法，并用主定理证明了它的界。本节把这个想法变成在数字数组上运行的算法，并精确计算其乘积次数。

## 三种乘积代替四种

把各位数字看作多项式的系数：$x = a(B)$对应$a(t) = \sum_j x_j t^j$。先把多项式相乘，最后再进位。乘积$c = ab$的系数为$c_k = \sum_{i+j=k} x_i y_j$，它们可能超过$B$。进位步骤再把$c(B)$写成以$B$为基的形式，共需$O(n)$步。在Go包中，$B = 10^4$，并且对于我们测试的每种规模，每个系数都能放进一个机器字。

把$a = a_0 + t^h a_1$和$b = b_0 + t^h b_1$拆分，写成$a_0$和$b_0$的形式，其中$h = \lfloor n/2 \rfloor$是低次系数的个数。学校算法需要四个乘积，在
$$
ab = a_0 b_0 + t^h (a_0 b_1 + a_1 b_0) + t^{2h} a_1 b_1 .
$$
中间项是 $(a_0 + a_1)(b_0 + b_1) - a_0 b_0 - a_1 b_1$，因此只需三个半大小的乘积。

::: algorithm alg:dac-karatsuba (卡拉茨巴乘法)
1. 给定$a$和$b$的系数，它们是两个各含$n$个系数的多项式，再给定一个规模$s \ge 1$
2. 如果$n \le s$，就返回$a$与$b$按学校算法得到的乘积。
3. 令$h = \lfloor n/2 \rfloor$，并把$a = a_0 + t^h a_1$和$b = b_0 + t^h b_1$拆分
4. 通过两次调用，令$z_0 = a_0 b_0$和$z_2 = a_1 b_1$
5. 通过一次调用，令$z_1 = (a_0 + a_1)(b_0 + b_1)$
6. 返回 $z_0 + t^h (z_1 - z_0 - z_2) + t^{2h} z_2$
:::

拆分得到的$a_1$和$b_1$以及和式$a_0 + a_1$和$b_0 + b_1$各有$n - h$个系数，所以每次调用得到的两个多项式长度相同。结果$z_1 - z_0 - z_2 = a_0 b_1 + a_1 b_0$是精确的，因为这时还没有进位。规模小于$s$时，学校算法比继续调用更快，这一点在习题中测量过。

```go file=examples/D12/divide/karatsuba.go region=karatsuba
func Karatsuba(a, b []int, cut int) []int {
    n := len(a)
    if n <= max(cut, 1) {
        return School(a, b)
    }
    h := n / 2
    a0, a1, b0, b1 := a[:h], a[h:], b[:h], b[h:]
    z0 := Karatsuba(a0, b0, cut)
    z2 := Karatsuba(a1, b1, cut)
    z1 := Karatsuba(addPoly(a0, a1), addPoly(b0, b1), cut)
    c := make([]int, 2*n-1)
    for i, v := range z0 { // z0 + (z1 - z0 - z2) B^h + z2 B^2h
        c[i] += v
        c[i+h] -= v
    }
    for i, v := range z2 {
        c[i+2*h] += v
        c[i+h] -= v
    }
    for i, v := range z1 {
        c[i+h] += v
    }
    return c
}
```

**卡拉茨巴算法**是@alg:dac-karatsuba加上进位步骤。它的代价以数字乘积的个数计算。

::: theorem thm:dac-karatsuba (卡拉茨巴的界)
取$s = 1$时，@alg:dac-karatsuba对$n = 2^k$恰好产生$3^k = n^{\log_2 3}$个数字乘积。对每个$n$，它需要$\Theta(n^{\log_2 3})$步，并且$\log_2 3 \approx 1.585$。
:::

::: proof
该算法的正确性由关于$n$的强归纳法证明，依据是中项的恒等式。设$K(n)$为$n = 2^k$时数字乘积的个数。则$K(1) = 1$且$K(2^k) = 3K(2^{k-1})$，所以$K(2^k) = 3^k$，并且$3^k = 2^{k \log_2 3} = n^{\log_2 3}$。对每个$n$，步数满足$T(n) = T(\lfloor n/2 \rfloor) + 2T(\lceil n/2 \rceil) + \Theta(n)$，因为求和、求差和移位共需$\Theta(n)$步。这是带向上取整的 Akra-Bazzi 递推式，其中$\sum_i a_i b_i^p = 3 \cdot 2^{-p}$。所以$p = \log_2 3$，且@thm:dac-akra-bazzi的积分有界，如@ex:dac-master-case所示。
:::

::: lean thm:dac-karatsuba
:::

@fig:dac-karatsuba比较了两种方法的乘积次数。在$n = 1024$时，学校算法产生 1,048,576 个数字乘积，卡拉茨巴方法产生 59,049 个，大约相差 18 倍。每次调用还会做加法，因此实际代价比乘积个数更大。在取$s = 32$的 Go 包中，从$10^4$进制约 256 位开始，该方法胜过学校算法。

::: figure fig:dac-karatsuba {fig=d12-dac-karatsuba width=0.7}
学校算法$n^2$与卡拉茨巴方法$3^k$（$n = 2^k$）的数字乘积，用对数坐标表示。两条直线的斜率分别为 2 和$\log_2 3 \approx 1.585$，在$n = 1024$处相差约 18 倍。
:::

## 超过三个乘积

A. L. Toom 在1963年将每个数分成三部分[@knuth1997，第4.3.3节]。这些部分是两个二次多项式的系数，其乘积是四次多项式。乘积的五个值就能确定它，如@sec:dac-point-value所示，每个值都是若干大小为$n/3$的数的乘积。所以$T(n) = 5T(n/3) + O(n)$，而$T(n) = \Theta(n^{\log_3 5})$，其中$\log_3 5 \approx 1.465$。分成$k$部分时，$2k - 1$个乘积给出指数$\log_k(2k - 1)$；当$k$增大时，该指数趋于1，但加法的代价随$k$增大。

A. Schönhage 和 V. Strassen 于1971年用$O(n \log n \log \log n)$次位运算完成了乘法[@schonhage1971]。他们的方法使用了@sec:dac-fft的快速傅里叶变换。D. Harvey 和 J. van der Hoeven 在2021年达到了$O(n \log n)$次位运算[@harvey2021]。@fig:dac-multiplication-history按年份展示了各方法的指数。

::: figure fig:dac-multiplication-history {fig=d12-dac-multiplication-history width=0.8}
截至2021年，已知最好的两个$n$位数字相乘方法的指数随年份的变化。学校算法的指数为2，卡拉茨巴方法（1962）为$\log_2 3$，Toom 方法（1963）为$\log_3 5$。1971年的方法带有因子$\log n \log \log n$，2021年的方法带有因子$\log n$，它们的指数都是1。虚线曲线表示 Toom 方法分成$k$部分时的指数$\log_k(2k - 1)$，该曲线没有标注年份。
:::

::: check chk:dac-karatsuba
1. 在十进制下用卡拉茨巴方法的三个乘积计算$12 \cdot 34$。
2. 用$s = 1$的方法计算$n = 64$时，会产生多少个数字乘积？取$s = 8$时又如何？在规模8以下，学校算法产生64个乘积，这是怎么回事？
3. 为什么卡拉茨巴方法要先把多项式相乘再进位？
:::
