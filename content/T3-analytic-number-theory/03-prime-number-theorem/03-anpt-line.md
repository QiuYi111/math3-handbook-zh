---
title: 一条没有零点的直线
---

对于$\sigma > 1$，级数$\sum \Lambda(n) n^{-s}$等于$-\frac{\zeta'(s)}{\zeta(s)}$，由@eq:ands-mu-lambda可知。本节的问题是：这个函数向左能延伸多远。函数$\zeta'$没有问题，但$\zeta$的每个零点都是商式的极点。

## 延拓

由@thm:gz-zeta-continuation可知，函数$h(s) = \zeta(s) - \frac{1}{s - 1}$在$\sigma > 0$上全纯。我们需要它在1处的值。公式@eq:gz-zeta-minus-pole在$s = 1$处给出
$$ h(1) = \sum_{n = 1}^\infty \int_n^{n + 1} \Big( \frac1n - \frac1x \Big)\, dx = \lim_{N \to \infty} \Big( \sum_{n = 1}^N \frac1n - \log(N + 1) \Big) = \gamma , $$ {#eq:anpt-zeta-gamma}
由@cor:euler-constant可知。例如$\zeta(1.01) = 100.5779\ldots$，而$100 + \gamma = 100.5772\ldots$。

::: lemma lem:anpt-log-derivative (直线上的对数导数)
存在一个开集$U$，它包含所有满足$\sigma \ge 1$的$s$，使得$\frac{\zeta'(s)}{\zeta(s)} + \frac{1}{s - 1}$在$U$上全纯。它在$s = 1$处的值是$\gamma$。所以$-\frac{\zeta'(s)}{\zeta(s)} - \zeta(s)$也在$U$上全纯，且在$s = 1$处的值是$-2\gamma$。
:::

::: proof
设$g(s) = (s - 1)\, \zeta(s) = 1 + (s - 1)\, h(s)$。它在$\sigma > 0$上全纯。我们有$g(1) = 1$。当$\sigma > 1$时，欧拉乘积给出$\zeta(s) \ne 0$（@prop:ands-first-series）；当$\sigma = 1$且$t \ne 0$时，由@thm:gz-no-zeros-line可知$\zeta(1 + it) \ne 0$。所以$g$在$\sigma \ge 1$上没有零点。设$U$为所有满足$\sigma > 0$且$g(s) \ne 0$的$s$组成的集合。它是开集，因为$g$连续。

在$U$上，函数$\frac{g'(s)}{g(s)}$全纯；当$s \ne 1$时，它等于$\frac{1}{s - 1} + \frac{\zeta'(s)}{\zeta(s)}$。在$s = 1$处，它等于$g'(1) = h(1) = \gamma$。最后一条结论成立，因为$-\frac{\zeta'(s)}{\zeta(s)} - \zeta(s) = -\frac{g'(s)}{g(s)} - h(s)$。
:::

证明没有给出$U$在直线左侧部分的宽度。随着$\lvert t \rvert$增大，$\zeta(s)$的零点可能越来越靠近这条直线，如@fig:anpt-line所示。第六章给出宽度，它依赖于$t$；第七章把它转化为$\psi(x)$的误差项。

::: figure fig:anpt-line {fig=t3-anpt-line width=0.66}
函数$\frac{\zeta'(s)}{\zeta(s)}$在叉号处有极点。当$\sigma > 1$（深色）时，级数给出这个函数。引理把它沿直线$\sigma = 1$（粗线）延拓到一个开集（浅色），其左边界（虚线）只是示意。直线上的叉号是$s = 1$处的极点，其他叉号是$\zeta(s)$的零点。
:::

## 一个零点会使摆动出现

引理用到了$\zeta(1 + it) \ne 0$这一点。素数定理本身就排除了这条直线上的零点。

::: proposition prop:anpt-converse (逆命题)
假设$\psi(x) \sim x$。那么对每个实数$t \ne 0$，都有$\zeta(1 + it) \ne 0$。
:::

::: proof
这里不用@thm:gz-no-zeros-line。由@prop:ands-integral-formula可知，当$\sigma > 1$时$-\frac{\zeta'(s)}{\zeta(s)} = s \int_1^\infty \psi(x)\, x^{-s - 1}\, dx$成立。另外$s \int_1^\infty x \cdot x^{-s - 1}\, dx = \frac{s}{s - 1}$。两式相减：
$$ \Phi(s) = -\frac{\zeta'(s)}{\zeta(s)} - \frac{s}{s - 1} = s \int_1^\infty \frac{\psi(x) - x}{x^{s + 1}}\, dx . $$ {#eq:anpt-phi}
设$\varepsilon > 0$，选取$X \ge 1$，使得当$x \ge X$时$\lvert \psi(x) - x \rvert \le \varepsilon x$成立。当$\sigma > 1$时，积分到$X$的那部分绝对值至多为$C_X = \int_1^X \lvert \psi(x) - x \rvert\, x^{-2}\, dx$。其余部分绝对值至多为$\varepsilon \int_X^\infty x^{-\sigma}\, dx \le \frac{\varepsilon}{\sigma - 1}$。所以
$$ (\sigma - 1)\, \lvert \Phi(\sigma + it) \rvert \le \lvert \sigma + it \rvert\, \big( (\sigma - 1)\, C_X + \varepsilon \big) . $$
固定$t$，令$\sigma \to 1$。对每个$\varepsilon > 0$，左端至多为$\varepsilon \lvert 1 + it \rvert$，所以$(\sigma - 1)\, \Phi(\sigma + it) \to 0$。

现在设$t \ne 0$，并设$m \ge 0$是数$1 + it$作为$\zeta$的零点的重数。若它不是零点，就取$m = 0$。在$1 + it$附近，函数$\frac{\zeta'(s)}{\zeta(s)}$等于$\frac{m}{s - 1 - it}$加一个全纯函数，而$\frac{s}{s - 1}$有界。所以$(\sigma - 1)\, \Phi(\sigma + it) \to -m$。这两个极限相等，于是$m = 0$。
:::

如果$1 + i\tau$是零点，素数会是什么样？$1 - i\tau$也会是零点，因为$\zeta(\bar s) = \overline{\zeta(s)}$。若为零点重数为1的情形，函数$-\frac{\zeta'(s)}{\zeta(s)}$会在$\frac{1}{s - 1}$、$\frac{-1}{s - 1 - i\tau}$和$\frac{-1}{s - 1 + i\tau}$处有极点。公式$s \int_1^\infty \frac{x^{1 + i\tau}}{1 + i\tau}\, x^{-s - 1}\, dx = \frac{s}{(1 + i\tau)(s - 1 - i\tau)}$表明，关于$x$的什么函数在这些点处有留数为1的极点。因此我们预期
$$ \frac{\psi(x)}{x} \approx 1 - \frac{x^{i\tau}}{1 + i\tau} - \frac{x^{-i\tau}}{1 - i\tau} = 1 - 2 \operatorname{Re} \frac{x^{i\tau}}{1 + i\tau} . $$ {#eq:anpt-swing}
右边作为变量$\log x$的函数，周期为$\frac{2\pi}{\tau}$，并且永不趋于稳定（@fig:anpt-swing）。

::: figure fig:anpt-swing {fig=t3-anpt-swing width=0.95}
当$\tau = 5$时（粗线），由@eq:anpt-swing给出的关于$1 \le x \le 10^4$的函数，以及真正的$\frac{\psi(x)}{x}$（细线）。对所有的$x$，波的振幅都是$\frac{2}{\sqrt{26}} = 0.392$。横轴采用对数刻度。
:::

::: check chk:anpt-line
1. $-\frac{\zeta'(s)}{\zeta(s)}$在$s = 1$处的留数是多少？在重数为$m$的零点处的留数又是多少？
2. 在@prop:anpt-converse的证明中，我们在哪里用到了$t \ne 0$？该论证对于$t = 0$给出什么结论？
3. 假设对大$x$，只有$\lvert \psi(x) - x \rvert \le \frac{x}{10}$成立。关于位于$1 + it$且满足$\lvert t \rvert < 9$的零点，证明说了什么？
:::
