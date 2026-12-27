---
title: 快速乘法
---

设$a(x) = \sum_{i=0}^{r-1} a_i x^i$和$b(x) = \sum_{j=0}^{s-1} b_j x^j$是系数分别属于$r$和$s$的多项式。它们的乘积有$r + s - 1$个系数：
$$ c_l = \sum_{i + j = l} a_i b_j , \qquad l = 0, \dots, r + s - 2 . $$ {#eq:fagr-coefficients}
直接计算需要$rs$次乘法。但@eq:fagr-coefficients看起来像卷积，而变换可以把卷积变成乘积。

用零把两个列表补到长度$N$，并令$A_k$和$B_k$分别为它们在$\mathbb{Z}/N\mathbb{Z}$上的普通和。将这两个和相乘：
$$ A_k B_k = \sum_{i, j} a_i b_j \, \omega_N^{-(i + j)k} . $$
所以，数$A_k B_k$是列表中项$\sum a_i b_j$对所有满足$i + j \equiv l \pmod N$的$i, j$的普通和。这是第9.3节中卷积的$N$倍。如果没有和$i + j$达到或超过$N - 1$，即若$N \ge r + s - 1$，它就与$c_l$一致。若$N$更小，则最后的系数会加到前面的系数上。

::: corollary cor:fagr-multiplication (用三个变换做乘法) {lean="none: Mathlib has no fast Fourier transform and no fast multiplication"}
设$N = 2^n \ge r + s - 1$。则$a(x) b(x)$的系数为
$$ c_l = \frac1N \sum_{k=0}^{N-1} A_k B_k \, \omega_N^{lk} , \qquad 0 \le l \le r + s - 2 . $$ {#eq:fagr-product-coefficients}
三个基2变换和$N$个乘积$A_k B_k$计算这些系数，需要$\frac{3N}{2} \log_2 N + N$次复数乘法和$N$次除以$N$。对于两个次数为$d \ge 2$的多项式，这些共需$O(d \log d)$次运算。
:::

::: proof
对于$0 \le i < r$和$0 \le j < s$，有$i + j \le r + s - 2 < N$。所以$i + j \equiv l \pmod N$与$0 \le l < N$一起意味着$i + j = l$，而数$A_k B_k$是列表$c_0, \dots, c_{r+s-2}, 0, \dots, 0$的普通和。求逆得到@eq:fagr-product-coefficients。由@thm:fagr-fft，$a$的变换、$b$的变换和逆变换各需$\frac N2 \log_2 N$次乘法。次数为$d$时，有$r = s = d + 1$，满足$N \ge 2d + 1$的$2$的最小幂满足$N < 2(2d + 1) \le 6d$。
:::

::: algorithm alg:fagr-multiply (多项式的乘积)
1. 输入：系数$a_0, \dots, a_{r-1}$和$b_0, \dots, b_{s-1}$。
2. 设$N$是满足$N \ge r + s - 1$的$2$的最小幂。用零把两个列表都补到长度$N$。
3. 利用@alg:fagr-fft计算变换$A$和$B$，并将$A_k$替换为$A_k B_k$。
4. 输出：这个逆变换的前$r + s - 1$项：$A$的逆变换。
:::

```go file=examples/N8/fft/fft.go region=multiply
size := len(a) + len(b) - 1
N := 1
for N < size {
    N *= 2
}
A, B := make([]complex128, N), make([]complex128, N)
copy(A, a)
copy(B, b)
InPlace(A)
InPlace(B)
for k := range A {
    A[k] *= B[k]
}
return Inverse(A)[:size]
```

::: example ex:fagr-multiply (两个多项式和两个整数的乘积)
设$a(x) = 1 + 2x + 3x^2$和$b(x) = 4 + 5x + x^2$。乘积有五个系数，因此$N = 8$。$A_k B_k$的逆变换给出$4, 13, 23, 17, 3$和三个零（@fig:fagr-multiplication）。若$N = 4$，最后一个系数$3$会加到第一个系数上，结果会是$7, 13, 23, 17$。

现在令$x = 10$。于是$a(10) = 321$和$b(10) = 154$，而$a(10) b(10)$从右往左的“数字”是$4, 13, 23, 17, 3$。进位十位：$4$；$13$得$3$，进位$1$；$24$得$4$，进位$2$；$19$得$9$，进位$1$；$4$。所以$321 \cdot 154 = 49434$。
:::

::: figure fig:fagr-multiplication {fig=n8-fagr-multiplication width=1.0}
$1 + 2x + 3x^2$和$4 + 5x + x^2$在$N = 8$下的乘积。上方：两个因式及乘积的系数。下方：两个变换及其乘积$A_k B_k$的模，其逆变换是上方的列表$c_j$。
:::

## 1000位的整数

整数的各位数字是多项式在$x = 10$处的系数。两个有$1000$位的整数，其乘积多项式有$1999$个系数，因此$N = 2048$。三个变换需要$3 \cdot 11264 = 33792$次复数乘法，乘积$A_k B_k$又需要$2048$次。小学方法需要$10^6$次数字相乘。

计算机用舍入后的数计算变换。系数$c_l$是整数，所以只要每个误差都小于$\frac12$，舍入到最近的整数就能精确得到它们。这里$c_l \le 81 \cdot 1000$。我们测试了二十个这样的乘积，所有误差都低于$10^{-9}$，所用数的二进制位数都是$53$位。基2变换一般都很精确。如果$\omega_N$的各次幂算得足够准，那么所算出的向量$A$在欧几里得范数下的相对误差至多是常数乘以$u \log_2 N$，其中$u = 2^{-53}$是舍入单位[@higham2002第24.1节]。

::: check chk:fagr-multiplication
1. @alg:fagr-multiply 为两个次数为 $100$ 的多项式选择哪个 $N$？
2. 若误用$N = 2$，该方法对$(1 + x)(1 - x)$返回什么？
3. 为什么必须先舍入结果，再进位？
:::
