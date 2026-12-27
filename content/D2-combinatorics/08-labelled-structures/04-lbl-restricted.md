---
title: 受限结构
---

对部分大小的限制，就是对指数公式类 $\mathcal{C}$ 的限制。要计算无长度为1的循环的排列，或分成对的集合划分，我们仅取允许的部分类，公式其余部分自动完成。引入第二个变量表示部分的数量，可将两种斯特林数统一在一个级数中表达。

## 限定尺寸的部分

::: proposition prop:lbl-restricted-blocks (受限循环与受限块) {lean="none: rests on the exponential formula"}
设$R$为一组正整数。

1. $[n]$的每个循环长度属于$R$的排列，其指数生成函数为$\exp \bigl( \sum_{k \in R} x^k/k \bigr)$。
2. 将$[n]$划分成若干块，使每块的大小属于$R$，这类划分的指数生成函数为$\exp \bigl( \sum_{k \in R} x^k/k! \bigr)$。
:::

::: proof
定义在$[k]$上的长度为$k$的循环有$(k - 1)!$个，其级数为$x^k/k$。因此，长度属于$R$的循环的级数为$\sum_{k \in R} x^k/k$，由@thm:lbl-exponential-formula可得第1部分。在第2部分中，定义在$[k]$上的块有一个，其级数为$x^k/k!$。
:::

在第1部分中取$R = \{1, 2\}$，此时排列只含不动点和2-循环。这些排列称为对合，即在$\sigma$中满足$\sigma \circ \sigma$为恒等置换的排列。

::: proposition prop:lbl-involutions (对合（Involutions）依赖于指数公式；递推关系需要在 `Perm (Fin n)` 上的一个双射。)`"}
设$t_n$为$[n]$上的对合数量。则
$$ \sum_{n \ge 0} t_n \frac{x^n}{n!} = \exp \Bigl( x + \frac{x^2}{2} \Bigr) , \qquad t_n = \sum_{j \ge 0} \frac{n!}{j! \, 2^j \, (n - 2j)!} , $$ {#eq:lbl-involutions}
且$t_n = t_{n-1} + (n - 1) t_{n-2}$，其中$n \ge 2$。
:::

::: proof
这个级数就是@prop:lbl-restricted-blocks的第1部分中的级数。由@lem:smb-exp-log的第2部分可知它等于$\exp x \cdot \exp(x^2/2) = \sum_i \frac{x^i}{i!} \sum_j \frac{x^{2j}}{2^j j!}$。$x^n$的系数是$i + 2j = n$各情形的和，由此得到$t_n$的求和式。设$T(x)$为该级数。则$T' = (1 + x) T$，取$x^{n-1}/(n-1)!$的系数可得$t_n = t_{n-1} + (n - 1) t_{n-2}$。
:::

前几个值是$1, 1, 2, 4, 10, 26, 76, 232$。这完成了D1中的@exr:gf-involutions，那里绕了更长的路得到了同一个级数。@eq:lbl-involutions中含有$j$对的那一项也有直观含义：选出被移动的$2j$个点，再把它们两两配对。

::: corollary cor:lbl-derangements-egf (错位排列)
错位排列的指数生成函数为
$$ D(x) = \exp \Bigl( \log \frac{1}{1 - x} - x \Bigr) = \frac{\exp(-x)}{1 - x} . $$
:::

::: proof
错排就是不含长度为1的循环的排列。因此$R = \{2, 3, \dots\}$，而@prop:lbl-restricted-blocks的第1部分中的和为$\log \frac{1}{1 - x} - x$。@lem:smb-exp-log的第1部分将指数拆成了两个因子的乘积。
:::

::: lean cor:lbl-derangements-egf
:::

这是D1中的级数@eq:gf-derangement-egf，那里是由不动点得到的。这里则从循环出发得到。奇数长度的循环给出一个含平方根的级数，以及一个比该级数更便于使用的递推式。

::: proposition prop:lbl-odd-cycles (奇循环) {lean="none: rests on the exponential formula"}
设$a_n$为$[n]$上所有循环长度都为奇数的排列数。其级数$A(x) = \exp \sum_{k \text{ odd}} x^k/k$满足$A(x)^2 = \frac{1 + x}{1 - x}$，且
$$ a_{2m} = \bigl( 1 \cdot 3 \cdots (2m - 1) \bigr)^2 , \qquad a_{2m+1} = (2m + 1) \, a_{2m} . $$ {#eq:lbl-odd-cycles}
:::

::: proof
设$L = \sum_{k \text{ odd}} x^k/k$。则$L' = \sum_{j \ge 0} x^{2j} = 1/(1 - x^2)$，所以由@lem:smb-exp-log的第2部分可知$A' = A/(1 - x^2)$。将其写成$(1 - x^2) A' = A$的形式，取$x^n/n!$的系数可得
$$ a_{n+1} = a_n + n (n - 1) \, a_{n-1} \qquad (n \ge 1) , $$
其中$a_0 = a_1 = 1$。设$d_m = 1 \cdot 3 \cdots (2m - 1)$。若$a_{2m} = d_m^2$且$a_{2m-1} = (2m - 1) d_{m-1}^2$，则$a_{2m+1} = d_m^2 + 2m (2m - 1)^2 d_{m-1}^2 = (2m + 1) d_m^2$。同理可得$a_{2m+2} = (2m + 1) d_m^2 + (2m + 1)(2m) d_m^2 = d_{m+1}^2$，由归纳法即得@eq:lbl-odd-cycles。

考虑平方，$2L = \log \frac{1}{1 - x} - \log \frac{1}{1 + x}$，因为偶数项相消，奇数项相加。所以由@lem:smb-exp-log的第1部分和第3部分可得$A^2 = \exp(2L) = \frac{1}{1 - x} (1 + x)$。
:::

取$n = 4$，由@eq:lbl-odd-cycles可得$a_4 = 9$。这里包括恒等置换，以及由一个3循环和一个不动点组成的8个置换。

## 在一个级数中看两类斯特林数

@eq:lbl-exp-bivariate中的第二个变量用来统计部分的数量。对排列而言，部分是循环；对集合划分而言，部分是块。因此，D1中的两类斯特林数分别是两个二元级数的系数。

::: theorem thm:lbl-stirling-bgf (斯特林级数) {lean="none: this library has only the rising factorial formula, not the two series"}
设$c(n, k)$和$S(n, k)$为第一类斯特林数与第二类斯特林数。则
$$ \sum_{n, k \ge 0} c(n, k) \, u^k \frac{x^n}{n!} = \exp \Bigl( u \log \frac{1}{1 - x} \Bigr) , \qquad \sum_{n, k \ge 0} S(n, k) \, u^k \frac{x^n}{n!} = \exp \bigl( u (\exp x - 1) \bigr) . $$ {#eq:lbl-stirling-bgf}
此外，第一个级数中$x^n/n!$的系数是上阶乘$u^{\overline{n}} = u (u + 1) \cdots (u + n - 1)$。
:::

::: proof
这两个级数分别是置换的循环和集合划分的块在@thm:lbl-exponential-formula第4部分中的级数。设$F$为第一个级数，$f_n(u)$为$x^n/n!$的系数。由@lem:smb-exp-log的第2部分可知$F' = \frac{u}{1 - x} F$，因此$(1 - x) F' = u F$。取$x^n/n!$的系数可得$f_{n+1} - n f_n = u f_n$，于是$f_{n+1} = (u + n) f_n$，其中$f_0 = 1$，从而$f_n = u^{\overline{n}}$。
:::

最后一个结论是D1中的@eq:ptn-rising，第二个级数中$u^k$的系数是D1中的级数@eq:gf-stirling-egf。二元级数还能给出平均值。$[n]$上排列的平均循环数，等于$u^{\overline{n}}$关于$u$求导后在$u = 1$处的值，再除以$n!$，如@thm:smb-mean-variance所示。这个平均值就是调和数$1 + \frac12 + \dots + \frac1n$，@exr:lbl-mean-cycles要求你证明这一点。

## 多宾斯基公式

当$u = 1$时，第二组@eq:lbl-stirling-bgf是$\exp(\exp x - 1)$。如果把$\exp$看作实数的函数，那么$\exp(\exp x - 1) = e^{-1} \sum_m \exp(mx)/m!$，而$x^n/n!$在$\exp(mx)$中的系数是$m^n$。这提示了一个把$B_n$表示为无穷和的公式。证明需要小心一点，因为形式级数与实数求和处在不同的世界中。

::: theorem thm:lbl-dobinski (多宾斯基公式）需要贝尔级数 `exp(e^x - 1`)`, not in Mathlib"}
对于每一个$n \ge 0$，
$$ B_n = \frac{1}{e} \sum_{m \ge 0} \frac{m^n}{m!} . $$ {#eq:lbl-dobinski}
:::

::: proof
由二项式定理，作为形式级数，$(\exp x - 1)^k = \sum_{j=0}^{k} \binom{k}{j} (-1)^{k-j} \exp(jx)$；而$\exp(jx)$的系数是$j^n/n!$。因此，$(\exp x - 1)^k/k!$中$x^n/n!$的系数是
$$ S(n, k) = \sum_{j=0}^{k} \frac{j^n}{j!} \cdot \frac{(-1)^{k-j}}{(k - j)!} . $$
当$k > n$时，这个值是0。对$k \le K$求和，其中$K \ge n$，再令$i = k - j$：
$$ B_n = \sum_{k=0}^{K} S(n, k) = \sum_{j + i \le K} \frac{j^n}{j!} \cdot \frac{(-1)^i}{i!} . $$
右边是级数$\sum_j j^n/j!$和$\sum_i (-1)^i/i!$的柯西乘积的前$K + 1$项之和。两个级数都绝对收敛，它们的和分别是$\sum_j j^n/j!$和$e^{-1}$。根据 N1 微积分中的柯西乘积梅尔滕斯定理，当$K \to \infty$时，这些部分和趋于两个和的乘积。左边与$K$无关，所以它等于这个乘积。
:::

对于$n = 3$，和式$\sum_m m^3/m!$等于$1 + 4 + 4.5 + 2.667 + 1.042 + \dots$，即$5e$，所以$B_3 = 5$。这就完成了D1中@exr:ptn-dobinski的证明。这个公式还说明，$B_n$是均值为1的泊松分布的$n$阶矩，它以概率$e^{-1}/m!$取值$m$。

::: check chk:lbl-restricted
1. 使用递推关系式@prop:lbl-involutions计算$t_8$。
2. 写出将集合划分为大小为2的块的划分序列，并求出$n = 6$的数值。
3. 从$u (u + 1)(u + 2)(u + 3)$中$u^2$的系数读出$c(4, 2)$。
:::
