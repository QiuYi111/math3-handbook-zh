---
title: 无穷等比级数的和
---

第5章中，我们求过等比数列的前$n$项之和。现在我们将所有项相加，其含义为@def:inf-sum。若数$S$是级数的和，则对每个$\varepsilon > 0$，都存在一个$N$，使得对每个$n \ge N$都有$|S_n - S| < \varepsilon$成立，其中$S_n$是部分和。

::: definition def:igs-series (无穷等比级数)
**无穷等比级数**是无穷级数$a + ar + ar^2 + \dots$，它的各项构成首项为$a$、公比为$r$的等比数列。它的部分和是$S_n = a + ar + \dots + ar^{n-1}$。
:::

芝诺级数$\frac12 + \frac14 + \frac18 + \dots$是@thm:inf-halves，其中$a = \frac12$、$r = \frac12$，其和为1。它的间隔$1 - S_n = \frac{1}{2^n}$每一步都减半。同样的想法对任意介于$-1$和1之间的比值都成立。

## 公式

::: theorem thm:igs-sum (无穷等比级数的和)
设 $|r| < 1$。则级数 $a + ar + ar^2 + \dots$ 有和，且
$$ a + ar + ar^2 + \dots = \frac{a}{1 - r}. $$
:::

::: proof
设 $S = \frac{a}{1 - r}$。由于 $r \ne 1$，由 @thm:gsm-sum 得
$$ S_n = \frac{a(1 - r^n)}{1 - r} = S - \frac{a}{1 - r}\,r^n, \quad\text{so}\quad S - S_n = \frac{a}{1 - r}\,r^n. $$
若$a = 0$，则每个$S_n$都是0，$S$也为0。设$a \ne 0$。间隔$b_n = \frac{ar}{1 - r}\,r^{n-1}$构成公比为$r$的等比数列。由于$|r| < 1$，根据@thm:gsq-size的第2部分，对每个$\varepsilon > 0$，都存在一个$N$，使得对每个$n \ge N$都有$|b_n| < \varepsilon$成立。因此对每个$n \ge N$都有$|S_n - S| < \varepsilon$成立，$S$就是该级数的和。
:::

用文字表述：和等于首项除以1减公比。这个证明不仅给出了和，还给出了$n$项之后的精确差：
$$ S - S_n = \frac{ar^n}{1 - r}. $$
这就是被舍去的第一个项$ar^n$，除以$1 - r$。若$0 < r < 1$且$a > 0$，则每个差都是正的，所以部分和不断增大，趋近$S$，但永远不超过它。若$r < 0$，则差的符号会不断改变，所以部分和在$S$的两侧来回跳动。@fig:igs-partial展示了这两种情况。

::: figure fig:igs-partial {fig=s20-igs-partial width=1}
部分和$S_1$到$S_8$以点的形式表示，首项为1。（a）当$r = \frac12$时，它们逐渐上升到虚线2处。（b）当$r = -\frac12$时，它们在虚线$\frac23$的上下跳动，而且跳动幅度越来越小。（c）当$r = -1$时，它们是$1, 0, 1, 0, \dots$，不会趋于稳定。
:::

::: example ex:igs-alternate (正负号交替)
对于$1 - \frac12 + \frac14 - \frac18 + \dots$，我们有$a = 1$和$r = -\frac12$，和为$\frac{1}{1 + \frac12} = \frac23$。部分和依次为$1$、$0.5$、$0.75$、$0.625$、$0.6875$、……，每个到$\frac23$的差都是前一个差的一半，且符号相反。
:::

## 多少项就够了？

@thm:gsq-size的证明给出了一个不用计算器就能求出的$N$。写出$\frac{1}{|r|} = 1 + h$。伯努利不等式（@prop:dbl-bernoulli）给出$(1 + h)^n \ge 1 + nh$，所以$|r|^n \le \frac{1}{1 + nh}$。

::: example ex:igs-how-many (公比0.9)
对于$1 + 0.9 + 0.81 + \dots$，和是$\frac{1}{0.1} = 10$，$n$项之后的差是$\frac{0.9^n}{0.1} = 10 \cdot 0.9^n$。什么时候这个差小于$0.01$？这里$\frac{1}{0.9} = 1 + \frac19$，所以$h = \frac19$，并且
$$ 10 \cdot 0.9^n \le \frac{10}{1 + \frac{n}{9}} = \frac{90}{9 + n}. $$
当$9 + n > 9000$时，这个值小于$0.01$，所以$n = 8992$项就够了。计算器显示$0.9^{65} \approx 0.00106$和$0.9^{66} \approx 0.00096$，所以66项已经够了。这个界虽然粗略，但证明了这样的$N$确实存在。
:::

## 没有和的情况

::: proposition prop:igs-no-sum (公比很大时没有和)
设$a \ne 0$且$|r| \ge 1$。则级数$a + ar + ar^2 + \dots$发散。
:::

::: proof
每一项都满足$|ar^{n-1}| = |a| \cdot |r|^{n-1} \ge |a|$。因此取$\varepsilon = |a| > 0$时，无论从哪一项开始，每一项都不小于$\varepsilon$，各项不会趋于0。由@thm:inf-term-test知，该级数没有和。
:::

对于$r = 1$，部分和$na$无限增大。对于$r = -1$，部分和是$a, 0, a, 0, \dots$，如@prop:inf-jump和@fig:igs-partial(c)所示，它们永远在跳动。

::: pitfall pit:igs-minus-one ($1 + 2 + 4 + 8 + \dots$等于$-1$吗？)
汤姆将$a = 1$和$r = 2$代入公式，得到$\frac{1}{1 - 2} = -1$。正数之和不可能为负。部分和是$2^n - 1$，它们无限增大。由@prop:igs-no-sum知，该级数没有和，公式@thm:igs-sum对$r = 2$不成立。
:::

用一个快速技巧可以得到公式。若$S = a + ar + ar^2 + \dots$，则$S = a + r(a + ar + \dots) = a + rS$，所以$S = \frac{a}{1 - r}$。当$r = 2$时，同样的技巧给出$S = 1 + 2S$和$S = -1$。错误出在第一步：这个技巧把$S$当作一个数，但当$r = 2$时并不存在这样的数。所以要先证明和存在，用@thm:igs-sum。然后这个技巧就是记住公式的好方法。

::: check chk:igs-formula
1. 求$6 + 2 + \frac23 + \dots$。
2. 求$5 - \frac54 + \frac{5}{16} - \dots$。
3. $1 - 1.1 + 1.21 - \dots$有和吗？
4. 对于$1 + \frac13 + \frac19 + \dots$，求出差$S - S_n$，以及使这个差小于$0.001$的第一个$n$。
:::
