---
title: 公因数
---

开头的瓷砖需要一条边长既能整除12，又能整除18的边。列出每个数的因数。12的因数是1、2、3、4、6和12。18的因数是1、2、3、6、9和18。两个列表中都有的数是1、2、3和6。这些是12和18的公因数，其中最大的是6。@fig:gcl-divisors把两个列表分别画在两个相交的圆中。

::: figure fig:gcl-divisors {fig=s10-gcl-divisors width=0.55}
12的因数和18的因数。公因数在重叠部分，其中最大的是6。
:::

::: definition def:gcl-gcd (最大公约数) {lean="none: the school definition as the largest common divisor; Mathlib defines Nat.gcd by Euclid's method and proves Nat.dvd_gcd"}
两个数的公因数，是能同时整除这两个数的数。两个数$a$和$b$的**最大公约数**，是它们所有公因数中最大的一个。我们把它记作$\gcd(a, b)$。
:::

所以 $\gcd(12, 18) = 6$。任意两个数都有公因数1，因此最大公因数总是至少为1。当它恰好是1时，这两个数有一个特别的名称。

::: definition def:gcl-coprime (互质) {lean="none: the school definition; Mathlib has Nat.Coprime a b, which means Nat.gcd a b = 1"}
当$\gcd(a, b) = 1$时，两个数$a$和$b$**互质**。换句话说，它们唯一的公因数只有1。
:::

::: example ex:gcl-gcd (最大公约数)
1. $\gcd(8, 12) = 4$：公因数是1、2和4。
2. $\gcd(15, 25) = 5$.
3. $\gcd(7, 21) = 7$，因为7整除21。当$a$整除$b$时，$\gcd(a, b) = a$。
4. $\gcd(8, 9) = 1$，所以 8 和 9 互质。
5. 两个不同的质数总是互质的。例如，$\gcd(5, 7) = 1$。
:::

::: example ex:gcl-gcd-non (一个反例)
兰兰说 8 和 9 不互质，因为它们都不是质数。但“互质”是关于数对的，而不是关于每个数的。8 的因数是 1、2、4、8，9 的因数是 1、3、9。它们的公因数只有 1，所以 8 和 9 是互质的。另一方面，6 和 15 不互质，因为 3 同时整除它们两个。
:::

## 最简分数形式

一个分数的分子和分母互质时，这个分数就是最简分数。要把分数化成最简分数，就把分子和分母同时除以它们的最大公约数。例如，$\gcd(12, 18) = 6$，所以$\tfrac{12}{18} = \tfrac{12 \div 6}{18 \div 6} = \tfrac{2}{3}$。

::: proposition prop:gcl-simplest (除以最大公约数，就能得到最简分数)
设 $g = \gcd(a, b)$。那么 $a \div g$ 和 $b \div g$ 互质。
:::

::: proof
假设$a \div g$和$b \div g$有一个大于1的公因数$d$。那么对于数$m$和$n$，$a \div g = d \times m$和$b \div g = d \times n$。所以$a = (d \times g) \times m$和$b = (d \times g) \times n$。于是$d \times g$是$a$和$b$的公因数，而且大于$g$。这是不可能的，因为$g$是最大的。所以$a \div g$和$b \div g$互质。
:::

## 把分数化成最简分数的方法

::: example ex:gcl-method-simplest (化简分数)
将$\tfrac{84}{126}$化为最简形式。

第一步：列出 84 的所有因数：1，2，3，4，6，7，12，14，21，28，42 和 84。

第2步：找出其中最大的一个，它还能整除126。从最大的开始试：84不能整除126，但$126 = 3 \times 42$。所以$\gcd(84, 126) = 42$。

第3步：相除：$84 \div 42 = 2$ 和 $126 \div 42 = 3$。

第4步：所以$\tfrac{84}{126} = \tfrac{2}{3}$，并且2和3互质。
:::

::: pitfall pit:gcl-greatest (要最大的，不只是公有的)
3是12和18的公因数，但不是最大的。如果用3去除$\tfrac{12}{18}$，得到$\tfrac{4}{6}$，这还不是最简分数。要找最大的公因数，或者继续约分，直到分子和分母互质。
:::

::: check chk:gcl-common-divisors
1. 列出 24 和 36 的公因数，并求 $\gcd(24, 36)$。
2. 14与25互质吗？14与21互质吗？
3. 将$\tfrac{24}{36}$和$\tfrac{45}{60}$化为最简形式。
4. 一个长20、宽30（单位相同）的长方形，用同样大小的正方形地砖铺满。地砖最大可能是多少？
:::
