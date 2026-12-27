---
title: 形式洛朗级数
---

## 无进位的域

设$k$为任意域。$k$上的**形式洛朗级数**是一个和式
$$ x = \sum_{i \geq m} a_it^i , \qquad m \in \mathbb{Z}, \; a_i \in k , $$
由其系数给出。不要求$k$中任何收敛性。我们按系数相加两个级数，乘积的系数为$\sum_{i + j = n} a_ib_j$，这些都是有限和。这类级数的集合是环$k((t))$，其中$k[[t]]$是满足$m = 0$的那些级数构成的环（@prop:acmp-power-series）。对$x \neq 0$，令$v(x)$是最小的$i$，使得$a_i \neq 0$。于是$v(xy) = v(x) + v(y)$，因为最低次系数之积不为 0。另外还有$v(x + y) \geq \min(v(x), v(y))$。我们固定一个数$c > 1$，并令$\lvert x \rvert = c^{-v(x)}$和$\lvert 0 \rvert = 0$。

::: proposition prop:lcmp-laurent-field (形式洛朗级数域)
$k((t))$是带有离散赋值的完备域。它的整数环是$k[[t]]$，剩余域是$k$，$t$是一个一致化元。它是有理函数域$k(t)$在$t$处的完备化。
:::

::: proof
*完备性。* 设$(x_n)$是$k((t))$中的柯西序列。对每个$i$，$x_n$中$t^i$的系数在$n$充分大时保持不变，因为$\lvert x_n - x_m \rvert < c^{-i}$说明直到$t^i$的系数都一致。令$a_i$为该常数。值$\lvert x_n \rvert$有界，所以存在$m$，使得$t^m$以下的所有系数都为 0。于是$x_n \to \sum_{i \geq m} a_it^i$。

*可逆性。* 于是$k[[t]]$是完备的，并且@prop:lcmp-series和公式@eq:lcmp-geometric在其中成立，因为它们的证明只用到关于$\lvert x \rvert$的规则。设$x \neq 0$。则$x = at^m(1 - h)$，其中$a \in k^\times$且$\lvert h \rvert < 1$，并且$x^{-1} = a^{-1}t^{-m}\sum_{n \geq 0} h^n$。所以$k((t))$是域。关于$k[[t]]$、$k$和$t$的论断由$v$的定义推出。

*完备化。* $g \neq 0$中的多项式$k[t]$在 0 处的阶，作为多项式与作为级数是相同的。因此包含映射$k[t] \to k((t))$可延拓为$k(t)$的嵌入，并保持$t$处的绝对值。和式$\sum_{m \leq i \leq n} a_it^i$都在$k(t)$中，且收敛于$\sum_{i \geq m} a_it^i$。所以$k(t)$是稠密的，@cor:lcmp-recognize便给出结论。
:::

::: lean prop:lcmp-laurent-field
:::

这里$S = k$是一个构成域的代表集。@thm:lcmp-expansion在$\pi = t$中的展开就是该级数本身，各位数字进行加法和乘法运算时不会产生进位。

## 其他地方

对$a \in k$，代换$t \mapsto t - a$是$k(t)$在$k$上的自同构。它把$t$处的位点映到$t - a$处的位点。所以$t - a$处的完备化是$k((t - a))$，即变量为$t - a$的级数域。同样地，$t \mapsto \frac1t$把$t$处的位点映到无穷远位点，那里的完备化是$k((\frac1t))$。

::: example ex:lcmp-three-places (一个函数在三个位置)
设$x = \frac{1}{1 - t}$属于$k(t)$。在$t = 0$处它是$1 + t + t^2 + \cdots$。在$t = 1$处它是$-(t - 1)^{-1}$，这是一个只有一项且$v = -1$的级数。在无穷远处令$u = \frac1t$。则$x = \frac{u}{u - 1} = -(u + u^2 + u^3 + \cdots)$，并且$v = 1$。阶 0、$-1$、1 的和为 0，这正是@prop:labs-product-formula所要求的乘积公式。
:::

在首一不可约多项式$P$的位点处（次数为$d > 1$），各位数字是次数小于$d$的多项式，而且确实会有进位，如@ex:lcmp-f9所示。在那个例子中可以选取更好的数字。

::: example ex:lcmp-better-digits (完备域内部的域$\mathbb{F}_9$)
设$K$是$\mathbb{F}_3(t)$在$P = t^2 + 1$处的完备化。由@sec:lcmp-opening的规则，可以找到$1 - P$的一个平方根$w \in \mathbb{F}_3[[P]]$，其常数项为 1，因为 2 在$\mathbb{F}_3$中可逆。它的前几项是$w = 1 + P + P^2 + 2P^3 + \cdots$。令$\iota = \frac tw$。则
$$ \iota^2 = \frac{t^2}{w^2} = \frac{P - 1}{1 - P} = -1 . $$
所以$K$包含域$\mathbb{F}_3(\iota) = \mathbb{F}_9$。它的九个元素$a + b\iota$构成一组代表元，因为$\iota \equiv t \pmod P$。用这些数字不会产生进位，并且$K = \mathbb{F}_9((P))$。第四章证明，对每个特征为$p$、带有离散赋值且剩余域有限的完备域，这样的选择都存在。
:::

## 哪些级数是有理函数？

有理数的各位数字从某一位开始是周期的（@prop:padl-periodic）。对有限域上的级数也成立，而且证明更短。

::: proposition prop:lcmp-rational (有理级数) {lean="none: Mathlib has no criterion for rational power series by linear recurrences"}
设$k$为域，且$x = \sum_{i \geq 0} a_it^i \in k[[t]]$。

1. $x \in k(t)$ 当且仅当存在 $d \geq 1$、$c_1, \ldots, c_d \in k$ 和 $N \geq d$ 时成立。
$$ a_n = c_1a_{n - 1} + c_2a_{n - 2} + \cdots + c_da_{n - d} \qquad \text{for all } n \geq N . $$ {#eq:lcmp-recursion}
2. 若$k$有限，则$x \in k(t)$当且仅当序列$(a_i)$从某一位开始是周期的。
:::

::: proof
1. 设@eq:lcmp-recursion成立，令$h = 1 - c_1t - \cdots - c_dt^d$。对于$n \geq N$，$hx$中$t^n$的系数为$a_n - c_1a_{n - 1} - \cdots - c_da_{n - d} = 0$。因此$hx$是多项式，且$x \in k(t)$。

反之，设$x = \frac gh$，其中$g$和$h$是互素的多项式。若$t$整除$h$，则它不能整除$g$，从而$v(x) < 0$。所以$h(0) \neq 0$。将$g$和$h$除以$h(0)$。于是$h = 1 - c_1t - \cdots - c_dt^d$，其中$d \geq 1$，并且某些$c_i$可能为 0。对$n > \deg g$和$n \geq d$，$hx = g$中$t^n$的系数为 0，正因如此@eq:lcmp-recursion成立。

2. 若$a_{n + m} = a_n$对所有$n \geq N$成立，则@eq:lcmp-recursion以$d = m$、$c_m = 1$及其他$c_i = 0$成立。反之，设@eq:lcmp-recursion成立。$d$个元素$(a_{n - d}, \ldots, a_{n - 1})$决定了$a_n$，从而决定了所有后续的系数。$d$个元素的列表只有有限多种，属于$k$。因此，两个数$n$具有相同的列表，此后序列呈周期性。
:::

对无限$k$，第 2 条可以不成立：$\frac{1}{1 - 2t} = \sum 2^nt^n$在$\mathbb{Q}$上不是周期的。

::: example ex:lcmp-fibonacci (斐波那契数列模 $p$)
$x = \frac{1}{1 - t - t^2}$的系数满足$a_n = a_{n - 1} + a_{n - 2}$，其中$a_0 = a_1 = 1$。它们是$k$中的斐波那契数。在$\mathbb{F}_2$上它们为$1, 1, 0, 1, 1, 0, \ldots$，周期为 3。于是
$$ \frac{1}{1 - t - t^2} = (1 + t)(1 + t^3 + t^6 + \cdots) = \frac{1 + t}{1 + t^3} , $$
而且确实有$1 + t^3 = (1 + t)(1 + t + t^2)$在$\mathbb{F}_2[t]$中成立。在$\mathbb{F}_3$上的周期是 8，在$\mathbb{F}_5$上是 20（@fig:lcmp-laurent）。

反之，设$x$在$\mathbb{F}_2$中的系数为$1, 0, 1, 1, 0, 1, 1, \ldots$，其中$0, 1, 1$重复出现。第一个 1 之后的部分是$t(t + t^2)(1 + t^3 + \cdots)$。所以
$$ x = 1 + \frac{t^2(1 + t)}{1 + t^3} = 1 + \frac{t^2}{1 + t + t^2} = \frac{1 + t}{1 + t + t^2} . $$
:::

::: figure fig:lcmp-laurent {fig=t5-lcmp-laurent width=0.95}
$\frac{1}{1 - t - t^2}$在$\mathbb{F}_2$、$\mathbb{F}_3$和$\mathbb{F}_5$上的前24个系数。单元格的颜色表示其数字，括号标示一个周期。周期分别为3、8和20。
:::

## 两个看似相同的空间

::: example ex:lcmp-homeomorphic ($\mathbb{Z}_2$和$\mathbb{F}_2[[t]]$)
在两个环中，数字都是 0 和 1。映射
$$ \mathbb{Z}_2 \to \mathbb{F}_2[[t]] , \qquad \sum s_i2^i \mapsto \sum s_it^i $$
由@thm:lcmp-expansion知，它是一个双射。根据定理的第 3 部分，它把模$2^n$的等价类映到模$t^n$的等价类，所以它是同胚。若对第二个环取$c = 2$，它还保持距离。T2 证明了$\mathbb{Z}_2$同胚于 Cantor 集（@prop:padl-cantor），因此$\mathbb{F}_2[[t]]$也同胚于 Cantor 集。

但不存在环同构。在$\mathbb{F}_2[[t]]$中，有$1 + 1 = 0$；而在$\mathbb{Z}_2$中，有$1 + 1 = 2 \neq 0$。这两个加法群也不同构，因为$x + x = 0$只对其中一个群的所有元素成立。
:::

所以$\mathcal{O}_K$的拓扑几乎说明不了$K$。如何用进位的公式从$\mathbb{F}_p$构造出$\mathbb{Z}_p$，是第九章的主题。

::: check chk:lcmp-laurent
1. 求$\frac{1}{t^2 - t}$在$k$关于 0 和无穷远点的展开式。
2. $1 + t + t^4 + t^9 + t^{16} + \cdots$是否在$\mathbb{F}_2(t)$中？
3. $\mathbb{F}_3(t)$中哪个元素的系数是$1, 2, 1, 2, 1, 2, \ldots$？
:::
