---
title: 方向导数还不够
---

假设一个多元函数在某点沿每一条过该点的直线都有导数，它在该点可微吗？

::: example ex:lipf-slopes (并不线性的斜率)
设$g(x, y) = \frac{x^2 y}{x^2 + y^2}$，且$g(0, 0) = 0$。对每个实数$t$和每个向量$v$，都有$g(tv) = t \, g(v)$。因此，$g$在每条过$0$的直线上的限制是线性的；在$0$处沿方向$v$的方向导数也存在，且等于$g(v)$。

这些数关于$v$不是线性的。在方向$(1, 0)$和$(0, 1)$上的斜率是$0$，所以在$0$处的导数必须是零映射。但$g(1, 1) = \frac12$。因此，该函数在$0$处不可微。

$g$是否过于奇异，以至于不能用微积分研究？在$0$以外，它的偏导数是
$$ \partial_x g = \frac{2xy^3}{(x^2 + y^2)^2} , \qquad \partial_y g = \frac{x^2 (x^2 - y^2)}{(x^2 + y^2)^2} . $$ {#eq:lipf-slopes-gradient}
由$2|xy| \le x^2 + y^2$可知，两者的绝对值都不超过$1$。因此，在$0$以外有$|\nabla g| \le \sqrt2$。由中值定理，当从$p$到$q$的线段不含$0$时，有$|g(p) - g(q)| \le \sqrt2 \, |p - q|$。其他点对是这类点对的极限，且$g$连续。因此，该界对所有$p$和$q$成立。
:::

数 $\sqrt2$ 不是可能的最小常数。由 @exr:lipf-opening-constant，它是 $1$。@fig:lipf-opening 画出了这个函数及其斜率。

::: definition def:lipf-constant (利普希茨常数)
设$A$是度量空间中一个子集，其距离为$d$。映射$f \colon A \to \mathbb{R}^N$是*利普希茨*的，如果存在一个数$L \ge 0$，使得
$$ |f(a) - f(b)| \le L \, d(a, b) \qquad \text{for all } a, b \in A . $$ {#eq:lipf-constant}
我们称$f$具有常数$L$。最小的这样的$L$是$\operatorname{Lip}(f)$，即商$\frac{|f(a) - f(b)|}{d(a, b)}$（对所有$a \ne b$）的上确界。若$A$至多有一个点，则$\operatorname{Lip}(f) = 0$。
:::

N3 研究了度量空间之间的利普希茨映射。这里我们要问：它们与线性映射有多接近？

一个坏点对积分无害。但坏点也可能稠密。

::: example ex:lipf-sum (稠密的尖角)
设$q_1, q_2, \dots$为$[0, 1]$中的有理数，每个数仅出现一次，且
$$ f(x) = \sum_{j=1}^{\infty} 2^{-j} |x - q_j| . $$ {#eq:lipf-sum}
每一项都含有常数$2^{-j}$，所以$f$具有常数$\sum_j 2^{-j} = 1$。当$x > 1$时，斜率为$1$，所以$\operatorname{Lip}(f) = 1$。

商$\frac{f(x+h) - f(x)}{h}$是若干项之和，每一项的大小至多为$2^{-j}$，所以可以逐项取极限（对计数测度，用@thm:mct-dominated）。若$x$不是任何$q_j$，则$f$在$x$处可微，且$f'(x) = \sum_{j=1}^{\infty} 2^{-j} \operatorname{sign}(x - q_j)$。在$x = q_k$处，指标为$k$的那一项在右侧的斜率为$2^{-k}$，在左侧为$-2^{-k}$。所以$f$在左右两侧的导数相差$2 \cdot 2^{-k}$，且$f$在$[0, 1]$的每个有理数点处都有一个尖角。@fig:lipf-sum展示了这一点。
:::

::: figure fig:lipf-sum {fig=n20-lipf-sum width=0.95}
@ex:lipf-sum给出的函数，其阶为$0, 1, \frac12, \frac13, \frac23, \frac14, \frac34, \frac15, \dots$。（a）前$1$、$3$和$11$项之和；最后一条曲线在$[0, 1]$上与$f$相差至多$2^{-11}$。（b）前$11$项之和的导数在每个$11$点处跳跃，在$q_k$处跳跃量为$2 \cdot 2^{-k}$。
:::

$f$的尖角稠密，但它们构成可数集。利普希茨函数的坏点能更多吗？由@sec:lipf-rademacher中的拉德马赫定理，坏点集的测度为$0$。在直线上，每个零测集都可包含在这样一个集合中（@sec:lipf-null-sets）。

::: check chk:lipf-opening
1. 哪个线性映射是$g$在$0$处的导数（如果存在）？哪个点说明它不存在？
2. $x \mapsto \sqrt{|x|}$在$[-1, 1]$上是利普希茨的吗？在$[1, \infty)$上呢？
3. 当$x < 0$时，$f'(x)$在@ex:lipf-sum中是什么？
:::
