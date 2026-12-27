---
title: 增长速度
---

当$x$很大时，$e^x$和$x^{10}$哪个更大？在$x = 10$处，幂函数占绝对优势：$e^{10} = 22026$，而$10^{10}$是一百亿。在$x = 20$处它仍然占优，$e^{20}/20^{10} = 4.7 \times 10^{-5}$。但最终指数函数会胜出，它战胜任何幂函数。本节证明这一点，同时也证明对应的事实：$\ln x$会输给$x$的任何正次幂。

::: proposition prop:exp-dominates-polynomials (exp 胜过任何幂函数)
对每个整数$n \ge 0$，
$$ \lim_{x \to \infty} \frac{x^n}{e^x} = 0 . $$
:::

::: proof
当$x > 0$时，级数@eq:elem-exp-series的各项都为正，所以$e^x$大于其中任何一项。取次数为$n + 1$的那一项，
$$ 0 < \frac{x^n}{e^x} < \frac{x^n (n + 1)!}{x^{n+1}} = \frac{(n + 1)!}{x} , $$
当$x \to \infty$时，右边趋于0。
:::

::: lean prop:exp-dominates-polynomials
:::

这个证明很短，但得到的界限很粗糙。取$n = 10$时，它给出$x^{10}/e^x < 11!/x = 39916800/x$，只有在$x > 39916800$时才小于1。实际情况要早得多。@fig:elem-exp-growth用对数刻度画出这两个函数，其中$e^x$是一条直线。两条曲线在$x = 1.1183$和$x = 35.7715$处相交，第二次相交之后，$e^x$一直领先：$e^{35}/35^{10} = 0.575$和$e^{40}/40^{10} = 22.4$。

::: figure fig:elem-exp-growth {fig=n1-exp-growth width=0.8}
函数$e^x$（彩色）和$x^{10}$（虚线）在$0 < x \le 50$上的图像，纵轴采用对数刻度，所以$e^x$是一条直线。在$x = 1.12$和$x = 35.77$之间，幂函数较大；此后指数函数较大，并且差距无限增大。
:::

次数为$n$的多项式$p$是$1, x, \dots, x^n$的倍数之和，所以由@prop:exp-dominates-polynomials和@thm:limit-algebra也能得到$p(x)/e^x \to 0$。第2章对数列证明了同样的事实：$b > 1$时$n^k/b^n \to 0$（@prop:seq-power-over-exp）。

## 对数输给任何幂函数

::: proposition prop:elem-log-slow (ln 输给任何幂函数)
对每个实数$a > 0$，
$$ \lim_{x \to \infty} \frac{\ln x}{x^a} = 0 \qquad\text{and}\qquad \lim_{x \to 0^+} x^a \ln x = 0 . $$
:::

::: proof
当$x > 1$时，令$t = a \ln x$，于是$t > 0$，$x^a = e^t$，且当$x \to \infty$时$t \to \infty$。于是
$$ \frac{\ln x}{x^a} = \frac{t}{a e^t} , $$
由@prop:exp-dominates-polynomials（取$n = 1$），它趋于0。对第二个极限，令$x = 1/y$。于是$x^a \ln x = -(\ln y)/y^a$，且当$x \to 0^+$时$y \to \infty$。
:::

所以$\ln x$比$\sqrt x$增长得慢，也比$x^{0.01}$增长得慢。同样，极限出现得很晚。在$x = 10^{100}$处，$\ln x = 230.3$，而$x^{0.01} = 10$。两者在$x = 1.3 \times 10^{281}$附近相遇，此时$\ln x = 647.3$。当$x \to 0^+$时极限$x \ln x \to 0$成立，这给出了$x^x = e^{x \ln x}$在$0^+$处的值：它趋于$e^0 = 1$。

## exp 的一个极限

第3章把$e$作为$(1 + 1/n)^n$的极限引入，即年利率为100%、每年付息$n$次时，一单位钱一年后的价值。在利率$x$下，一年后账户里有$(1 + x/n)^n$。

::: proposition prop:elem-exp-limit (exp 作为极限)
对每个实数$x$，
$$ \lim_{n \to \infty} \Bigl( 1 + \frac{x}{n} \Bigr)^n = e^x . $$
:::

::: proof
当$x = 0$时，两边都等于1。设$x \ne 0$且$n > |x|$，使得$1 + x/n > 0$。于是
$$ \Bigl( 1 + \frac{x}{n} \Bigr)^n = \exp\Bigl( n \ln\Bigl(1 + \frac xn\Bigr) \Bigr) , \qquad n \ln\Bigl(1 + \frac xn\Bigr) = x \cdot \frac{\ln(1 + h_n) - \ln 1}{h_n} , $$
其中$h_n = x/n \to 0$，且$h_n \ne 0$。由@thm:elem-log-derivative，这个商趋于$\ln' 1 = 1$，所以指数趋于$x$。因为$\exp$是连续的，@cor:cont-sequential就给出极限$e^x$。
:::

当$x = 1$时，只要我们知道$\ln$是可导的，这就是@prop:elem-exp-one的一个新证明。当$x = -1$时，它说的是$(1 - 1/n)^n \to 1/e = 0.367879$。收敛很慢：取$n = 100$时，结果是$0.366032$。

::: check chk:elem-growth
1. 求$\lim_{x \to \infty} x^3 e^{-x/2}$。令$x = 2t$。
2. 求$\lim_{x \to \infty} (\ln x)^2/\sqrt x$。
3. 求$\lim_{n \to \infty} (1 + 2/n)^{3n}$。
:::
