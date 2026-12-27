---
title: 两种分布的检验
---

一家工厂有两台机器。一台按照分布$p$生产物品，另一台按照分布$q$生产物品。我们从其中一台机器拿到了$n$件物品，必须判断是哪台机器生产的。可能犯两种错误，而且常常其中一种严重得多。如果我们允许另一种错误有固定的概率，那么这种严重错误最小能有多小？

一个检验是一个集合 $A \subseteq \mathcal{X}^n$。对于$A$中的词，我们说“$p$”；对于其他所有词，我们说“$q$”。在$p$下的误差是$p^n(A^c)$，在$q$下的误差是$q^n(A)$。对于$0 < \varepsilon < 1$，设
$$ \beta_n(\varepsilon) = \min \{ q^n(A) : A \subseteq \mathcal{X}^n, \ p^n(A) \ge 1 - \varepsilon \} $$ {#eq:mutu-beta}
是当$p$下的误差不超过$\varepsilon$时，$q$下的最小误差。

哪些词应该放进$A$？那些在$p$下比在$q$下大得多的词。所以一个词的重要数值是
$$ \ell(x^n) = \log \frac{p^n(x^n)}{q^n(x^n)} = \sum_{i=1}^n \log \frac{p(x_i)}{q(x_i)} . $$ {#eq:mutu-log-ratio}
在$p$下，它是$n$个独立项之和，均值为$D(p \,\Vert\, q)$。所以，在$p$下，我们预期$\ell(x^n)$接近$n D(p \,\Vert\, q)$；而这样的词在$q$下出现的可能性大约要小$2^{n D(p \,\Vert\, q)}$倍。除了“接近”的界限之外，这就是证明的全部。

::: theorem thm:mutu-stein (斯坦因引理) {lean="none: not in Mathlib"}
设$p$和$q$是$\mathcal{X}$上的分布，满足$D = D(p \,\Vert\, q) < \infty$。设$\sigma^2$是$\log \frac{p(X)}{q(X)}$在$X$服从分布$p$时的方差。对所有$n \ge 1$和$0 < \varepsilon < 1$，
$$ nD - \sigma \sqrt{\frac n\varepsilon} \ \le \ \log \frac1{\beta_n(\varepsilon)} \ \le \ nD + \sigma \sqrt{\frac{2n}{1 - \varepsilon}} + \log \frac2{1 - \varepsilon} . $$ {#eq:mutu-stein}
所以，对每个固定的 $\varepsilon$，有 $-\frac1n \log \beta_n(\varepsilon) \to D(p \,\Vert\, q)$。这就是**检验的斯坦因引理**。
:::

::: proof
设$X_1, \ldots, X_n$相互独立，都服从分布$p$，且$L = \ell(X^n)$。由于$D < \infty$，$L$的每一项都以概率$1$取有限值。$L$的均值是$nD$。由@thm:variance-of-sum可知它的方差是$n \sigma^2$。因此，由@thm:chebyshev-inequality可得：对$s > 0$，有$\mathbb{P}(\lvert L - nD \rvert \ge s) \le n \sigma^2/s^2$成立。若$\sigma = 0$，则$L = nD$以概率$1$成立。在这种情况下，下面两部分分别在 $s = 0$ 和 $t = 0$ 时成立。

*好的检验。* 取 $s = \sigma \sqrt{n/\varepsilon}$，并令$A$为所有满足$p^n(x^n) > 0$和$\ell(x^n) \ge nD - s$的词构成的集合。则$p^n(A^c) \le n \sigma^2/s^2 = \varepsilon$。对$x^n \in A$，有$q^n(x^n) \le 2^{-(nD - s)} p^n(x^n)$。对$A$求和，得到$q^n(A) \le 2^{-(nD - s)}$。这就是@eq:mutu-stein的左半边。

*没有更好的检验。* 设$A$为任意集合，满足$p^n(A) \ge 1 - \varepsilon$。取 $t = \sigma \sqrt{2n/(1 - \varepsilon)}$，并令$B$为所有满足$p^n(x^n) > 0$和$\ell(x^n) \le nD + t$的词构成的集合。则$p^n(B^c) \le n \sigma^2/t^2 = \frac{1 - \varepsilon}2$，所以
$$ p^n(A \cap B) \ge (1 - \varepsilon) - \frac{1 - \varepsilon}2 = \frac{1 - \varepsilon}2 . $$
对$B$中的词，有$q^n(x^n) \ge 2^{-(nD + t)} p^n(x^n)$。因此有$q^n(A) \ge q^n(A \cap B) \ge 2^{-(nD + t)} \frac{1 - \varepsilon}2$。这对最好的$A$同样成立，这就是右半边。

除以 $n$。两个界都趋于 $D$。
:::

当$p = q$时，有$D = \sigma = 0$。定理于是说明，$\beta_n(\varepsilon)$不会变得很小，事实上它至少是$1 - \varepsilon$。定理是对固定的$\varepsilon$而言的。如果$\varepsilon$随$n$减小，左边的界可能没有意义，指数也可能小于$D$。

::: remark rem:mutu-infinite (无穷大的散度)
设$D(p \,\Vert\, q) = \infty$。则某个字母$x$满足$p(x) > 0 = q(x)$。设$A$为所有包含这个字母的词构成的集合。在$q$下，这种情况永远不会发生，所以在$q$下的误差是$0$。在$p$下的误差是$(1 - p(x))^n$，并且对所有足够大的$n$，它都不超过$\varepsilon$。因此，从某个$n$起，有$\beta_n(\varepsilon) = 0$。
:::

@fig:mutu-stein说明了这个检验为什么有效。$\frac1n \ell(X^n)$的两种分布，在$p$下和在$q$下，均值分别是$D(p \,\Vert\, q)$和$-D(q \,\Vert\, p)$。样本越多，这两个分布就越窄、越分开。

::: figure fig:mutu-stein {fig=p5-mutu-stein width=1.0 panels=2}
均数的对数比 $\frac1n \ell(X^n)$ 对硬币$0.5$（分布$p$）和$0.6$（分布$q$）的分布。左图：$n = 20$。两种分布大部分重叠。右图：$n = 200$。它们大部分已经分开。右图的水平刻度是左图的三倍。竖线是均值$D(p \,\Vert\, q) = 0.0294$和$-D(q \,\Vert\, p) = -0.0290$。
:::

## 两枚硬币和一千次抛掷

设$p$为均匀硬币，$q$为出现正面概率是$0.6$的硬币。则$D(p \,\Vert\, q) = 0.02945$且$\sigma = \frac12 \log \frac{0.6}{0.4} = 0.2925$。对于$n = 1000$，主要项是$nD = 29.4$，所以$q$下的误差的一个初步估计约为$2^{-29}$。

精确值是一个有限和。在$p$下，所有词的概率都相同，都是$2^{-n}$。所以最优集合$A$取在$q$下最不可能的$\lceil (1 - \varepsilon) 2^n \rceil$个词，也就是出现正面最少的词。程序用精确分数把二项式的项相加。表格显示了$\log \frac1{\beta_n(\varepsilon)}$以及@thm:mutu-stein中的两个界。

| $n$ | $nD$ | 精确值，$\varepsilon = 0.1$ | 界，$\varepsilon = 0.1$ | 精确值，$\varepsilon = 0.5$ | 界，$\varepsilon = 0.5$ |
| --- | --- | --- | --- | --- | --- |
| $100$ | $2.9$ | $2.11$ | $-6.3$到$8.5$ | $5.51$ | $-1.2$到$10.8$ |
| $1000$ | $29.4$ | $22.50$ | $0.2$到$44.4$ | $33.47$ | $16.4$到$49.9$ |
| $5000$ | $147.2$ | $126.95$ | $81.8$到$179.2$ | $152.39$ | $118.0$到$190.6$ |

所以，抛掷$1000$次、取$\varepsilon = 0.1$时，$q$下的误差是$2^{-22.5}$，即$1.7 \cdot 10^{-7}$。取$\varepsilon = 0.5$时，误差是$2^{-33.5}$。当$\varepsilon = 0.1$时，精确值低于$nD$，在表中三行分别低$0.8$、$6.9$和$20.3$，增长的数量级为$\sqrt n$。当$\varepsilon = 0.5$时，它高于$nD$，只高出$2.6$、$4.0$和$5.2$。所以，对$\varepsilon = 0.1$，单次抛掷的指数收敛得很慢：它分别是$0.0211$、$0.0225$和$0.0254$，而极限是$0.0294$。$\varepsilon$ 会改变差值的大小，但不改变极限。

## 数据处理给出一个快速的界

通往@eq:mutu-stein右半部分还有另一条路。设$a = p^n(A) \ge 1 - \varepsilon$和$b = q^n(A)$。由@thm:mutu-divergence-processing和@prop:mutu-divergence-chain，得$nD \ge d(a \,\Vert\, b)$。由于$d(a \,\Vert\, b) \ge a \log \frac1b - h(a) \ge a \log \frac1b - 1$，我们得到
$$ \log \frac1{\beta_n(\varepsilon)} \le \frac{nD + 1}{1 - \varepsilon} . $$ {#eq:mutu-weak-converse}
这只需两行，对$n = 1000$和$\varepsilon = 0.1$给出$33.8$，比$44.4$更好。但对大的$n$，它给出的指数是$D/(1 - \varepsilon)$，而不是$D$。当$\varepsilon = 0.5$时，这个界是真实值的两倍。这类界叫弱逆定理，而@eq:mutu-stein中的界是强逆定理。第 8 章在信道中也会遇到同样的差别。

如果两种错误同样严重呢？那么较大的那个误差的最优指数是另一个数，它同等对待$p$和$q$。@exr:mutu-chernoff会求出它。

::: check chk:mutu-testing
1. 在医学检验中，$p$是健康人测量值的分布，$q$是病人测量值的分布。我们允许$5$% 的误报，并希望尽可能少地漏掉病人。哪种散度给出指数？
2. 有两个分布，它们之间的$D(p \,\Vert\, q) = 0.5$。大约需要多少个样本才能做到$\beta_n(0.1) \approx 10^{-6}$？
3. 设 $p = (\frac12, \frac12, 0)$ 和 $q = (\frac14, \frac14, \frac12)$。求 $\beta_n(\varepsilon)$ 在 $\varepsilon = 0.01$ 时的值，精确到四舍五入的位数，并与 @eq:mutu-stein 比较。
:::
