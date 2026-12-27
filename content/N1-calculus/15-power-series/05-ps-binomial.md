---
title: 二项式级数
---

对于自然数$m$，二项式定理给出$(1 + x)^m = \sum_{n=0}^m \binom{m}{n} x^n$，其中
$$ \binom{m}{n} = \frac{m(m - 1) \cdots (m - n + 1)}{n!} . $$
分子对每个实数$m$都有意义。当$m = -1$时，商是$(-1)^n$；当$|x| < 1$时，$\sum (-1)^n x^n = (1 + x)^{-1}$。所以这个公式作为无穷级数对指数$-1$成立。本节证明它对每个有理数指数都成立。

::: definition def:ps-binomial-series (二项式级数)
对于一个实数$\alpha$和一个整数$n \ge 0$，二项式系数是
$$ \binom{\alpha}{n} = \frac{\alpha(\alpha - 1) \cdots (\alpha - n + 1)}{n!} , \qquad \binom{\alpha}{0} = 1 . $$
指数为$\alpha$的**二项式级数**是幂级数$\sum_{n=0}^\infty \binom{\alpha}{n} x^n$。
:::

当$\alpha = \frac12$时，系数为$1, \frac12, -\frac18, \frac{1}{16}, -\frac{5}{128}, \frac{7}{256}, \dots$；当$\alpha = -\frac12$时，系数为$\binom{-1/2}{n} = (-1)^n \binom{2n}{n}/4^n$，即$1, -\frac12, \frac38, -\frac{5}{16}, \dots$。当$\alpha = m$是自然数时，因子$m - m$使所有$n > m$的系数都为零，级数就是二项式定理中的多项式。

::: lemma lem:ps-binomial-radius (二项式级数的半径)
如果$\alpha$不是自然数，二项式级数的收敛半径为1。
:::

::: proof
没有因子$\alpha - k$为零，所以所有系数都$\ne 0$，并且
$$ \frac{\bigl|\binom{\alpha}{n+1}\bigr|}{\bigl|\binom{\alpha}{n}\bigr|} = \frac{|\alpha - n|}{n + 1} \to 1 . $$
@prop:ps-ratio-radius给出$R = 1$。
:::

::: lean lem:ps-binomial-radius
:::

对有理数$\alpha = p/q$，其中$p$、 $q \ge 1$都是整数，且$x > -1$，把$(1 + x)^{p/q}$记作$(1 + x)^p$的正$q$次方根，如@sec:int-inverse所示。

::: theorem thm:binomial-series (二项式级数)
设$\alpha = p/q$是有理数，其中$p$、 $q \ge 1$都是整数。则
$$ (1 + x)^{\alpha} = \sum_{n=0}^\infty \binom{\alpha}{n} x^n \qquad\text{for } |x| < 1 . $$ {#eq:ps-binomial}
:::

::: proof
若$\alpha$是自然数，这就是二项式定理。否则令$B(x)$为级数在$(-1, 1)$上的和；由@lem:ps-binomial-radius知这个和存在。

第一步：$(1 + x) B'(x) = \alpha B(x)$。由@thm:power-series-differentiable、$B'(x) = \sum_{n \ge 0} (n + 1) \binom{\alpha}{n+1} x^n$和$x B'(x) = \sum_{n \ge 0} n \binom{\alpha}{n} x^n$。把两个级数相加，$x^n$的系数为
$$ (n + 1) \binom{\alpha}{n+1} + n \binom{\alpha}{n} = (\alpha - n) \binom{\alpha}{n} + n \binom{\alpha}{n} = \alpha \binom{\alpha}{n} , $$
因为按定义有$(n + 1)\binom{\alpha}{n+1} = (\alpha - n)\binom{\alpha}{n}$。

第二步：$B(x)^q = (1 + x)^p$。在$(-1, 1)$上设$u(x) = B(x)^q (1 + x)^{-p}$。当$-p < 0$时，整数指数的幂$(1 + x)^{-p}$的导数为$-p(1 + x)^{-p-1}$，这由@thm:derivative-rules和商法则可得。由乘积法则、链式法则（@thm:chain-rule）和第一步，
$$ u'(x) = B(x)^{q-1} (1 + x)^{-p-1} \bigl( q (1 + x) B'(x) - p B(x) \bigr) = B(x)^{q-1} (1 + x)^{-p-1} (q\alpha - p) B(x) = 0 , $$
因为$q\alpha = p$。由@prop:zero-derivative-constant，$u$在$(-1, 1)$上是常数，且$u(0) = B(0)^q = 1$。所以$B(x)^q = (1 + x)^p$。

第三步：$B(x) > 0$。因为$(1 + x)^p > 0$，第二步给出$B(x) \ne 0$，对$(-1, 1)$成立。由@thm:ps-uniform知函数$B$连续，且$B(0) = 1 > 0$。若在某点$x$有$B(x) < 0$，则@thm:intermediate-value会在 0 与$x$之间给出$B$的一个零点。所以$B(x) > 0$，而$B(x)$是$(1 + x)^p$的正$q$次方根。
:::

该定理对每一个实数$\alpha$成立，其中$(1 + x)^\alpha$是第16章中的实数幂，同样的证明在$u(x) = B(x)(1 + x)^{-\alpha}$处也适用。@fig:ps-binomial画出了$\alpha = \frac12$的部分和。

::: figure fig:ps-binomial {fig=n1-binomial-series width=1}
$\sqrt{1 + x}$的二项式级数。1阶、2阶、5阶和10阶部分和在$(-1, 1)$上趋近于$\sqrt{1 + x}$，在$x = -1$附近逼近较慢，该点处图像有竖直切线。对于$x > 1$，部分和会偏离该函数，而函数在此处是光滑的。
:::

::: example ex:ps-sqrt2 (2 的平方根)
在$x = 1$处，$\sqrt 2$的级数收敛缓慢。更好的起点是$2 = \frac{49}{25} \cdot \frac{50}{49}$，它给出
$$ \sqrt 2 = \frac75 \sqrt{1 + \tfrac{1}{49}} = \frac75 \Bigl(1 + \frac{1}{2 \cdot 49} - \frac{1}{8 \cdot 49^2} + \frac{1}{16 \cdot 49^3} - \cdots\Bigr) . $$
从$n = 1$开始，各项符号交替，且绝对值递减，因为任意两项的比值为$\frac{|1/2 - n|}{n + 1} \cdot \frac{1}{49} < 1$。所以根据@thm:alternating-series-test，在$n$次项之后的误差最多不超过下一项的绝对值乘以$\frac75$。

| $n$ | $\frac75 S_n$ | 误差 | 误差界 |
| --- | --- | --- | --- |
| 1 | $1.414285714\dots$ | $7.2 \times 10^{-5}$ | $7.3 \times 10^{-5}$ |
| 2 | $1.414212827\dots$ | $7.3 \times 10^{-7}$ | $7.4 \times 10^{-7}$ |
| 3 | $1.414213571\dots$ | $9.4 \times 10^{-9}$ | $9.5 \times 10^{-9}$ |
| 4 | $1.414213562\dots$ | $1.3 \times 10^{-10}$ | $1.4 \times 10^{-10}$ |

每加一项，大约多出两位数字，因为每一项多一个因子$\frac{1}{49}$。
:::

在$[-1, 1]$之外，级数由@lem:ps-binomial-radius可知发散，除非$\alpha$是自然数，尽管$(1 + x)^\alpha$对所有$x > -1$都是光滑的。要求一个大数的根，先把该数缩放到接近1，如@ex:ps-sqrt2所示。

::: pitfall pit:ps-binomial-coefficient
如果$\alpha$不是自然数，则$\binom{\alpha}{n}$不是子集的个数，且可以为负数。依照规则$\binom{\alpha}{n+1} = \binom{\alpha}{n} \frac{\alpha - n}{n + 1}$来计算，而不是使用阶乘。
:::

::: check chk:ps-binomial
1. 写出$(1 + x)^{1/3}$的二项式级数的前四项。
2. 使用$(1 + x)^{-1/2}$的级数，给出$1/\sqrt{1 - x^2}$的幂级数的前三项。
3. 为什么$\sqrt{1 + x}$的级数不能给出$x = 9$处的$\sqrt{10}$？怎样改写$\sqrt{10}$，使它能够做到？
:::
