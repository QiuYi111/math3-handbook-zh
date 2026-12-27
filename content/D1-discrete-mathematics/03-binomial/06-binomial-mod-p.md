---
title: 二项式系数模一个素数
---

把帕斯卡三角形中的奇数项染成深色，偶数项染成浅色。结果如@fig:sierpinski-pascal所示，是三角形套三角形的图案。第 0 到 3 行组成一个小三角形，第 0 到 7 行在空心的中心周围有三个它的副本，第 0 到 15 行有三个这样的副本，依此类推。本节解释这一规律，并给出 E. Lucas 的规则，它给出了每一项模任意素数后的结果。

::: figure fig:sierpinski-pascal {fig=d1-sierpinski-pascal width=0.8}
帕斯卡三角形模 2 的第 0 到第 63 行。奇数项为深色单元格，偶数项为空白。第 $2^j$ 到 $2^{j+1} - 1$ 行包含第 0 到 $2^j - 1$ 行的两份副本，分别位于两侧，中间是偶数项。第 63 行全为奇数，第 64 行仅在两端为奇数。
:::

## 素数的一行

我们使用 F1 第 9 章中的模素数$p$同余。两个整系数多项式模$p$同余，记作$f(x) \equiv g(x) \pmod{p}$，如果对每个$k$，它们$x^k$项的系数模$p$同余。和与积保持这一关系，因为$f g$的每个系数是$f$和$g$的系数的乘积之和。

::: proposition prop:bin-prime-row (素数的一行)
设$p$为素数。那么对于$0 < k < p$，$p$整除$\binom{p}{k}$，因此
$$ (1 + x)^p \equiv 1 + x^p \pmod{p} . $$
更一般地，$(1 + x)^{p^j} \equiv 1 + x^{p^j} \pmod{p}$对每个$j \ge 0$成立。
:::

::: proof
设$0 < k < p$。由@eq:bin-factorial-formula，$\binom{p}{k}\,k!\,(p-k)! = p!$，且$p$整除$p!$。$k!$和$(p-k)!$的所有因子都小于$p$，所以由欧几里得引理，$p$不整除其中任何一个，因此$p$不整除$k!\,(p-k)!$。再由欧几里得引理，$p$整除$\binom{p}{k}$。又由@prop:bin-expansion得到$(1 + x)^p \equiv 1 + x^p$，因为所有中间系数模$p$都为$0$。

一般情形对$j$用归纳法；$j = 0$的情形是$1 + x \equiv 1 + x$。若$(1 + x)^{p^j} \equiv 1 + x^{p^j}$，则两边同时取$p$次幂仍保持同余，而上面已证的$j = 1$的情形，把$x^{p^j}$换成$x$后，得到
$$ (1 + x)^{p^{j+1}} = \bigl((1 + x)^{p^j}\bigr)^p \equiv \bigl(1 + x^{p^j}\bigr)^p \equiv 1 + x^{p^{j+1}} \pmod{p} . $$
:::

::: lean prop:bin-prime-row
:::

第 7 行是$1, 7, 21, 35, 35, 21, 7, 1$，它的所有内部项都是 7 的倍数。但$n$不是素数时，一行不一定如此：第 4 行有项 6，而 4 不整除它。

## 模 2 的三角形

::: proposition prop:pascal-mod-2 (帕斯卡三角形模 2)
设 $j \ge 0$。

1. 当$0 < k < 2^j$时，$\binom{2^j}{k}$为偶数。
2. 当$0 \le k \le 2^j - 1$时，所有$\binom{2^j - 1}{k}$都是奇数。
3. 当$0 \le r < 2^j$时，对所有$k$，有$\binom{2^j + r}{k} \equiv \binom{r}{k} + \binom{r}{k - 2^j} \pmod{2}$。
:::

::: proof
第 1 部分就是取$p = 2$时的@prop:bin-prime-row：多项式$(1 + x)^{2^j}$与$1 + x^{2^j}$同余，所以它的中间系数是偶数。

第二部分中，帕斯卡法则给出$\binom{2^j}{k} = \binom{2^j - 1}{k - 1} + \binom{2^j - 1}{k}$。对于$0 < k < 2^j$，由第一部分可知，左边是偶数，因此两个项$\binom{2^j - 1}{k-1}$和$\binom{2^j - 1}{k}$同为奇数或同为偶数。所以第$2^j - 1$行的所有项与第一个项奇偶性相同，而第一个项是1。

第3部分中，写出$(1 + x)^{2^j + r} = (1 + x)^{2^j}(1 + x)^r$。由第1部分，这与下面的式子模2同余：
$$ (1 + x^{2^j})(1 + x)^r = \sum_k \binom{r}{k} x^k + \sum_k \binom{r}{k} x^{k + 2^j} . $$
右边$x^k$的系数是$\binom{r}{k} + \binom{r}{k - 2^j}$，左边的系数是$\binom{2^j + r}{k}$。
:::

::: lean prop:pascal-mod-2
:::

第三部分就是@fig:sierpinski-pascal中的模式。由$r < 2^j$可知，当$k > r$时，项$\binom{r}{k}$为0；当$k < 2^j$时，项$\binom{r}{k - 2^j}$为0。因此，第$2^j + r$行左端是第$r$行，右端是第$r$行的副本，中间是偶数项。这样，第$2^j$行到第$2^{j+1} - 1$行就是把顶部$2^j$行左右并排重复两次，中间围出一个由偶数项组成的三角形。

::: corollary cor:bin-odd-entries (一行中的奇数项)
设$s(n)$为$n$的二进制表示中数字1的个数。帕斯卡三角形的第$n$行恰好有$2^{s(n)}$个奇数项。
:::

::: proof
对$n$用强归纳法。第0行只有一个项1，且$s(0) = 0$。对$n \ge 1$，设$2^j$是满足$2^j \le n$的最大的2的幂，把$n = 2^j + r$写成$0 \le r < 2^j$。$n$的二进制就是把1后面接上$r$的二进制，因此$s(n) = s(r) + 1$。由@prop:pascal-mod-2的第3部分及其后的说明，第$n$行的奇数项，是第$r$行的奇数项以及它们平移$2^j$后的副本，这两组不重叠。所以第$n$行的奇数项个数是第$r$行的两倍，即$2 \cdot 2^{s(r)} = 2^{s(n)}$。
:::

::: lean cor:bin-odd-entries
:::

例如，$10 = 1010$，在二进制中；因此第10行有$2^2 = 4$个奇数项：$\binom{10}{0} = 1$、$\binom{10}{2} = 45$、$\binom{10}{8} = 45$和$\binom{10}{10} = 1$。

## 兰兰定理

同样的想法适用于每个素数：它根据$n$和$k$在$p$进制中的各位数字，给出每个项模$p$的余数。

::: theorem thm:lucas (兰兰定理)
设$p$为质数，将$n$和$k$以$p$为底写出：
$$ n = n_0 + n_1 p + \dots + n_r p^r , \qquad k = k_0 + k_1 p + \dots + k_r p^r , $$
其中所有数字$n_i, k_i$都在$\{0, 1, \dots, p - 1\}$中。于是
$$ \binom{n}{k} \equiv \binom{n_0}{k_0} \binom{n_1}{k_1} \cdots \binom{n_r}{k_r} \pmod{p} . $$
:::

::: lean thm:lucas
:::

我们像证明@prop:pascal-mod-2的第3部分那样，由@prop:bin-prime-row证明@exr:bin-lucas中的定理。当$k_i > n_i$时，因子$\binom{n_i}{k_i}$为0。因此，$p$整除$\binom{n}{k}$，当且仅当$k$的某一位数字大于$n$同一位置上的数字。当$p = 2$时，各位数字是0和1；除非$k_i = 1$且$n_i = 0$，每个因子都是1。因此，$\binom{n}{k}$是奇数，当且仅当$k$中为1的数字所在的位置上，$n$的数字也是1；这样的$k$共有$2^{s(n)}$个。这正是@cor:bin-odd-entries。

::: example ex:bin-lucas (模3和模5的项)
在三进制中，$10 = 101_3$，$4 = 011_3$。4的中间一位是1，10的中间一位是0，所以3整除$\binom{10}{4}$；确实$\binom{10}{4} = 210 = 3 \cdot 70$。在五进制中，$47 = 142_5$，$12 = 022_5$，所以
$$ \binom{47}{12} \equiv \binom{1}{0}\binom{4}{2}\binom{2}{2} = 6 \equiv 1 \pmod{5} , $$
无需计算$\binom{47}{12} = 52\,251\,400\,851$。
:::

程序逐位应用这个定理。它需要每个满足$a, b < p$的小系数$\binom{a}{b}$模$p$的值，这些值取自三角形的前$p$行模$p$的结果：

```go file=examples/D1/binomial/binomial.go region=lucas
small := PascalMod(p-1, p) // C(a, b) mod p for digits a, b < p
r := 1
for n > 0 || k > 0 {
    a, b := n%p, k%p
    if b > a {
        return 0 // a digit of k exceeds the digit of n
    }
    r = r * small[a][b] % p
    n, k = n/p, k/p
}
return r
```

循环对$n$在$p$进制下每位数字各运行一次，所以大约需要$\log_p n$步；而三角形要算到第$n$行，大约需要$n^2/2$次加法。测试比较两种方法在$p = 2, 3, 5, 7$和直到第80行各行的表现，并检查@cor:bin-odd-entries在直到第255行各行是否成立。这个程序包还会用文本画出三角形模$p$的图案，用的就是@exr:bin-pascal-image中的程序。

::: check chk:bin-mod-p
1. $\binom{100}{37}$是奇数还是偶数？（$100 = 1100100$和$37 = 100101$用二进制表示。）
2. 第31行有多少个奇数项？第32行呢？
3. 用卢卡斯定理求$\binom{14}{5}$模3的值。
:::
