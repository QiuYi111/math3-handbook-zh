---
title: 指数运算法则
---

$2^3 \cdot 2^4$是多少？我们可以计算$8 \cdot 16 = 128$。但也可以数因子的个数。幂$2^3$有3个因子2，幂$2^4$有4个因子2。合起来就是$3 + 4 = 7$个因子2的乘积（@fig:exp-product）。所以$2^3 \cdot 2^4 = 2^7 = 128$，我们不必把8乘以16。

::: figure fig:exp-product {fig=s15-exp-product width=0.9}
$2^3 \cdot 2^4$的乘积展开如下。$2^3$的3个因数和$2^4$的4个因数排成一行，共$3 + 4 = 7$个因子，所以乘积是$2^7$。
:::

这类规则称为**指数定律**。共有五条。在本节中，指数$m$和$n$是整数且$m, n \ge 1$，而$a$和$b$是任意数。每条证明都计数因数，并使用乘法的交换律和结合律：在若干因数的乘积中，我们可以改变因数的顺序和括号的位置。

## 乘积与幂的幂

::: proposition prop:exp-product (同底数的幂相乘)
对所有整数$m, n \ge 1$，
$$ a^m \cdot a^n = a^{m+n}. $$
:::

::: proof
由@def:exp-power可知，$a^m$是$m$个因子$a$的乘积，而$a^n$是$n$个因子$a$的乘积。因此，$a^m \cdot a^n$是$m$个因子$a$接着$n$个因子$a$的乘积。根据结合律，我们可以去掉两组括号，得到一个$m + n$个因子$a$的乘积。再由@def:exp-power可知，这等于$a^{m+n}$。
:::

::: proposition prop:exp-power (幂的乘方)
对所有整数$m, n \ge 1$，
$$ \left(a^m\right)^n = a^{mn}. $$
:::

::: proof
幂$\left(a^m\right)^n$是$n$个因数的乘积，每个因数都是$a^m$，它是由$m$个因数$a$相乘得到的。将$n$组写成$n$行，每行有$m$个因数$a$（@fig:exp-power-grid）。这些行共有$n \cdot m$个因数$a$，根据结合律，整个乘积是$a^{mn}$。
:::

::: figure fig:exp-power-grid {fig=s15-exp-power-grid width=0.9}
（a）幂$\left(a^4\right)^3$：三行，每行是一个因数$a^4$。格子里有$3 \cdot 4 = 12$个因数$a$。（b）幂$(ab)^3$：因数$a$和$b$成对出现，我们把$a$归在一行，把$b$归在另一行，所以$(ab)^3 = a^3 b^3$。
:::

::: proposition prop:exp-product-base (积的乘方)
对于每一个正整数$n \ge 1$，
$$ (ab)^n = a^n b^n. $$
:::

::: proof
幂$(ab)^n$是$n$个因数$ab$的乘积。它有$n$个因数$a$和$n$个因数$b$。根据交换律和结合律，我们把所有因数$a$放在前面，把所有因数$b$放在后面（@fig:exp-power-grid，图（b））。$n$个因数$a$的乘积是$a^n$，$n$个因数$b$的乘积是$b^n$。所以$(ab)^n = a^n b^n$。
:::

::: example ex:exp-laws-use
（a）$x^5 \cdot x^3 = x^8$，根据@prop:exp-product。

（b）$\left(y^3\right)^4 = y^{12}$，根据@prop:exp-power。

（c）$(2x)^3 = 2^3 x^3 = 8x^3$，根据@prop:exp-product-base。

（d）$\left(3a^2 b\right)^2 = 3^2 \left(a^2\right)^2 b^2 = 9a^4 b^2$。这里我们把三个因数$3$、$a^2$和$b$用@prop:exp-product-base，然后@prop:exp-power。

（e）$2^{10} \cdot 5^{10} = (2 \cdot 5)^{10} = 10^{10}$。@prop:exp-product-base也可以从右向左用。
:::

::: pitfall pit:exp-multiply-bases ($2^3 \cdot 2^4$等于$4^7$吗？)
不对。在$a^m \cdot a^n = a^{m+n}$中，底数保持不变：$2^3 \cdot 2^4 = 2^7 = 128$，而$4^7 = 16\,384$。此外，指数相加，而不是相乘：$2^3 \cdot 2^4$不是$2^{12}$。指数仅在幂的幂的情况下相乘，例如$\left(2^3\right)^4 = 2^{12}$。
:::

## 除法

同底数幂相除时，约去相同的因数。

::: proposition prop:exp-quotient (同底数幂的商)
设$a \ne 0$，并设$m > n \ge 1$为整数。则
$$ \frac{a^m}{a^n} = a^{m-n}. $$
:::

::: proof
因为$m > n$，所以数$m - n$是整数，且$m - n \ge 1$。根据@prop:exp-product，$a^{m-n} \cdot a^n = a^{(m-n)+n} = a^m$。因为$a \ne 0$，所以$a^n \ne 0$，因为非零数的乘积不等于0。因此，我们可以把$a^{m-n} \cdot a^n = a^m$的两边同时除以$a^n$，得到$a^{m-n} = \frac{a^m}{a^n}$。
:::

证明没有去数因数，但@fig:exp-quotient以数因数的形式显示了同样的结果：我们把分母中的$n$个因数$a$与分子中的$n$个因数约去，剩下$m - n$个因数。

::: figure fig:exp-quotient {fig=s15-exp-quotient width=0.8}
商$\frac{2^5}{2^3}$。分母中的3个因数2，每个都和分子中的一个因数2约去，剩下$5 - 3 = 2$个因数：$\frac{2^5}{2^3} = 2^2$。
:::

::: proposition prop:exp-quotient-base (商的乘方)
设$b \ne 0$，并设$n \ge 1$为整数。则
$$ \left(\frac{a}{b}\right)^n = \frac{a^n}{b^n}. $$
:::

::: proof
幂$\left(\frac{a}{b}\right)^n$是$n$个分数$\frac{a}{b}$的乘积。分数相乘时，分子乘分子，分母乘分母。分子部分是$n$个因数$a$的乘积，即$a^n$；分母部分是$n$个因数$b$的乘积，即$b^n$。所以乘积是$\frac{a^n}{b^n}$。
:::

::: example ex:exp-quotients
(a) $\frac{7^9}{7^7} = 7^2 = 49$.

（b）当$x \ne 0$时，$\frac{x^{10}}{x^4} = x^6$。

(c) $\left(\frac{2}{5}\right)^3 = \frac{2^3}{5^3} = \frac{8}{125}$.

（d）当$a, b \ne 0$时，$\frac{12 a^5 b^3}{4 a^2 b} = \frac{12}{4} \cdot \frac{a^5}{a^2} \cdot \frac{b^3}{b} = 3 a^3 b^2$。
:::

## 五条法则汇总

我们把五条法则汇总在一起。对于正整数$m, n \ge 1$：

| 法则 | 名称 | 条件 |
| --- | --- | --- |
| $a^m a^n = a^{m+n}$ | 同底数幂相乘 | 无 |
| $\left(a^m\right)^n = a^{mn}$ | 幂的乘方 | 无 |
| $(ab)^n = a^n b^n$ | 积的乘方 | 无 |
| $\frac{a^m}{a^n} = a^{m-n}$ | 同底数幂相除 | $a \ne 0$，$m > n$ |
| $\left(\frac{a}{b}\right)^n = \frac{a^n}{b^n}$ | 商的乘方 | $b \ne 0$ |

幂的运算每一步都用到这些法则之一。化简时，至少在前几道练习中写明你用的法则。在接下来的证明中，我们把理由写在第二列。

::: example ex:exp-two-column
当$x \ne 0$时，化简$\frac{\left(2x^3\right)^2 \cdot x}{4x^5}$。

| 步骤 | 原因 |
| --- | --- |
| $\left(2x^3\right)^2 = 2^2 \left(x^3\right)^2$ | 积的乘方 |
| $= 4x^6$ | 幂的乘方，$3 \cdot 2 = 6$ |
| $4x^6 \cdot x = 4x^7$ | 同底数幂相乘，$x = x^1$ |
| $\frac{4x^7}{4x^5} = \frac{4}{4} \cdot \frac{x^7}{x^5} = x^2$ | 同底数幂相除，$7 - 5 = 2$ |

所以，对于每个$x \ne 0$，这个式子都等于$x^2$。
:::

## 两个错误的"法则"

没有指数法则涉及和。以下是两个看似正确的错误规则。

::: pitfall pit:exp-sum-power ($(a + b)^2$等于$a^2 + b^2$吗？)
不相等。法则$(ab)^2 = a^2 b^2$说的是乘积。对和来说，它不成立：取$a = 3$和$b = 4$，可得$(3 + 4)^2 = 49$，而$3^2 + 4^2 = 25$。第四章会说明$(a + b)^2 = a^2 + 2ab + b^2$。举一个数的例子，就足以说明一条规则不成立。这样的例子叫作反例。
:::

::: pitfall pit:exp-sum-same-base ($2^3 + 2^4$等于$2^7$吗？)
不相等。法则$a^m a^n = a^{m+n}$说的是乘积。这里$2^3 + 2^4 = 8 + 16 = 24$，而$2^7 = 128$。正确的是$2^3 + 2^4 = 2^3 + 2^3 \cdot 2 = 2^3(1 + 2) = 3 \cdot 2^3$，这是根据分配律。
:::

::: example ex:exp-sum-power-of-two
说明：对每个整数$2^n + 2^n = 2^{n+1}$都有$n \ge 1$。由分配律，$2^n + 2^n = 2 \cdot 2^n$。由@prop:exp-product（取$2 = 2^1$），这等于$2^{n+1}$。所以$2^{10} + 2^{10} = 2^{11}$。这里，指数的和仍然是幂，但这只是因为这两个幂相等。
:::

::: check chk:exp-laws
1. 写成一个幂：$a^4 \cdot a^6$，$\left(b^5\right)^3$，$\frac{c^{12}}{c^{4}}$（其中$c \ne 0$）和$3^5 \cdot 3$。
2. 化简$(-2a^3)^3$和$\left(\frac{x^2}{3}\right)^2$。
3. 哪条法则说明了$5^7 \cdot 2^7 = 10^7$？
4. $3^2 + 3^2 + 3^2 = 3^3$是否成立？$3^2 + 3^2 = 3^4$是否成立？
:::
