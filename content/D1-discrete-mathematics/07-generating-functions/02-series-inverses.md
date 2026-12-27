---
title: 等比级数及其相关级数
---

本章中的大多数生成函数都是这样的分数，例如$\frac{1}{1 - 2x}$或$\frac{x}{1 - x - x^2}$。本节说明形式幂级数的分数的含义，并给出最简单的分数的级数。它们来自一个恒等式。

## 等比级数

::: theorem thm:geometric-series-formal (形式等比级数)
对于每个数 $c$，
$$ (1 - cx) \sum_{n \ge 0} c^n x^n = 1 . $$
特别地，$(1 - x)(1 + x + x^2 + \dots) = 1$。
:::

::: proof
由@eq:gf-convolution，取$a_0 = 1$、$a_1 = -c$和$a_k = 0$（对$k \ge 2$）。乘积中$x^n$的系数在$n \ge 1$时为$c^n - c \cdot c^{n-1} = 0$，在$n = 0$时为$1$。
:::

::: lean thm:geometric-series-formal
:::

对有限和，这就是中学公式$(1 - c)(1 + c + \dots + c^{n-1}) = 1 - c^n$。在形式级数中，项$c^n x^n$移到$x$的越来越高次幂上，不出现在任何固定的系数中，所以右边恰好是1。

## 逆

若级数$B(x)$满足$A(x) B(x) = 1$，则它是$A(x)$的逆。由@thm:geometric-series-formal，$\sum c^n x^n$是$1 - cx$的逆。级数$x$没有逆，因为对每个$B(x)$，$x B(x)$的常数项都是0。

::: proposition prop:gf-inverse (哪些级数具有逆级数)
形式幂级数$A(x) = \sum a_n x^n$有逆，当且仅当$a_0 \ne 0$。这时逆是唯一的。它的系数是$b_0 = 1/a_0$，且对$n \ge 1$，
$$ b_n = -\frac{1}{a_0} \sum_{k=1}^{n} a_k b_{n-k} . $$ {#eq:gf-inverse}
:::

::: proof
$A(x) B(x)$的常数项是$a_0 b_0$，所以需要$a_0 b_0 = 1$和$a_0 \ne 0$。设$a_0 \ne 0$。方程$A(x) B(x) = 1$表示$a_0 b_0 = 1$，且对$n \ge 1$有$\sum_{k=0}^{n} a_k b_{n-k} = 0$。第二个方程是$a_0 b_n = -\sum_{k=1}^n a_k b_{n-k}$。所以这些方程依次确定$b_0, b_1, b_2, \dots$，如@eq:gf-inverse所示，由这些数构成的级数就是一个逆。若$B$和$B^*$是两个逆，则由@prop:convolution-product得$B = B (A B^*) = (B A) B^* = B^*$。
:::

::: lean prop:gf-inverse
:::

我们把逆记作$\frac{1}{A(x)}$，并记$\frac{B(x)}{A(x)}$为$B(x) \cdot \frac{1}{A(x)}$。用这种记法，只要每个分母的常数项非零，形式幂级数的分数就遵循数的分数法则。例如$\frac{1}{A(x) B(x)} = \frac{1}{A(x)} \cdot \frac{1}{B(x)}$，因为右边与$A(x) B(x)$的乘积是1。等比级数现在可以写成
$$ \frac{1}{1 - cx} = \sum_{n \ge 0} c^n x^n . $$ {#eq:gf-geometric}

## 两个代换

设$A(x) = \sum a_n x^n$。对每个数$c$，级数$A(cx) = \sum a_n c^n x^n$把$x^n$的系数乘以$c^n$。对每个整数$m \ge 1$，级数$A(x^m) = \sum a_n x^{mn}$把$x^n$的系数移到$x^{mn}$，中间都是零。两种代换都保持和与积：对$x \mapsto cx$，$A(cx) B(cx)$中$x^n$的系数是$\sum_k a_k c^k b_{n-k} c^{n-k} = c^n \sum_k a_k b_{n-k}$；对$x \mapsto x^m$，各项乘积的指数也同步变化。所以它们也保持逆。由$\frac{1}{1 - x} = \sum x^n$得到
$$ \frac{1}{1 + x} = \sum_{n \ge 0} (-1)^n x^n , \qquad \frac{1}{1 - x^m} = \sum_{n \ge 0} x^{mn} = 1 + x^m + x^{2m} + \dots . $$

::: pitfall pit:gf-substitute
并非每个代换都有意义。表达式$\sum_{n \ge 0} (1 + x)^n$不是形式幂级数：它的常数项会是$1 + 1 + 1 + \dots$，即无穷多项之和。只有当$B$的常数项为0时，才能把级数$B(x)$代入$\sum a_n x^n$中的$x$。这时$B(x)^n$中低于$x^n$的项都没有，且$\sum a_n B(x)^n$的每个系数都是有限和。
:::

## 几何级数的幂

$k$个等比级数的乘积，计数的是和为给定值时，选取$k$个数$e_1, \dots, e_k \ge 0$的方法数。

::: proposition prop:gf-negative-powers ($1/(1 - x)$的幂)
对每个整数$k \ge 1$和每个数$c$，
$$ \frac{1}{(1 - cx)^k} = \sum_{n \ge 0} \binom{n + k - 1}{k - 1} c^n x^n . $$ {#eq:gf-negative-powers}
:::

::: proof
先取$c = 1$。由@prop:convolution-product，$k$个$\sum_{e \ge 0} x^e$的乘积中$x^n$的系数，是满足$e_1 + \dots + e_k = n$的整数$e_i \ge 0$组成的元组$(e_1, \dots, e_k)$的个数。由隔板法（@thm:stars-and-bars），这个数是$\binom{n + k - 1}{k - 1}$。对一般的$c$，把$x$换成$cx$。
:::

::: lean prop:gf-negative-powers
:::

对于$k = 2$，公式写成$\frac{1}{(1 - x)^2} = \sum (n + 1) x^n$。导数得出相同结果：由@prop:gf-derivative可知，$(1 - x) \cdot \frac{1}{1 - x} = 1$的导数是$-\frac{1}{1 - x} + (1 - x) \bigl( \frac{1}{1 - x} \bigr)' = 0$，所以$\bigl( \frac{1}{1 - x} \bigr)' = \frac{1}{(1 - x)^2}$，而$\sum x^n$的导数是$\sum (n + 1) x^n$。

## 一个级数表

几何级数、代换、$x^m$的平移以及求导，可得到许多分数的级数表示。其中一些会反复出现。

| 数列 $a_n$ | 生成函数 $\sum a_n x^n$ |
| --- | --- |
| $1$ | $\frac{1}{1 - x}$ |
| $c^n$ | $\frac{1}{1 - cx}$ |
| $1$ 若 $m$ 能整除 $n$，否则 $0$ | $\frac{1}{1 - x^m}$ |
| $n + 1$ | $\frac{1}{(1 - x)^2}$ |
| $n$ | $\frac{x}{(1 - x)^2}$ |
| $\binom{n + k - 1}{k - 1}$ | $\frac{1}{(1 - x)^k}$ |
| $\binom{m}{n}$ | $(1 + x)^m$ |
| $a_0 + a_1 + \dots + a_n$ | $\frac{A(x)}{1 - x}$ |

最后一行成立是因为$A(x) \cdot \sum x^j$中$x^n$的系数是$\sum_{k \le n} a_k \cdot 1$。它将和转化为积，如下一例所示。

::: example ex:gf-sum-integers (和 $1 + 2 + \dots + n$)
序列$a_n = n$的生成函数是$\frac{x}{(1 - x)^2}$。所以部分和$s_n = 0 + 1 + \dots + n$的生成函数是$\frac{x}{(1 - x)^3}$。由@eq:gf-negative-powers取$k = 3$，它的$x^n$的系数就是$\frac{1}{(1 - x)^3}$中$x^{n-1}$的系数，即$\binom{n + 1}{2} = \frac{n(n + 1)}{2}$。@fig:gf-convolution再次显示了同样的和，下标移动了一位。
:::

::: check chk:gf-inverses
1. 用@eq:gf-inverse求$1 - x - x^2$的逆的前四个系数。
2. 写出$\frac{1}{(1 + 2x)^2}$中$x^n$的系数。
3. $2 + x$、$x + x^2$和$-1$中哪些有反函数？
:::
