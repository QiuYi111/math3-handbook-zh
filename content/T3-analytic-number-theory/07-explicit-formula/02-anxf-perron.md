---
title: 佩隆公式
---

我们想找一个积分：当$n < x$时它是$1$，当$n > x$时它是$0$。有了$y = \frac xn$，我们需要一个关于$y$的函数，它在$y = 1$处跳变。$\frac{y^s}{s}$沿从$1 - iT$到$1 + iT$的竖直线段的积分，除以$2\pi i$，在$T$很大时具有这个性质。下面是一些数值。

| $T$ | $y = 0.5$ | $y = 0.9$ | $y = 1$ | $y = 1.1$ | $y = 2$ |
| --- | --- | --- | --- | --- | --- |
| $5$ | $-0.0402$ | $0.2804$ | $0.4372$ | $0.5943$ | $1.1671$ |
| $20$ | $0.0044$ | $-0.0183$ | $0.4841$ | $1.0027$ | $0.9867$ |
| $80$ | $0.0012$ | $-0.0145$ | $0.4960$ | $0.9850$ | $0.9948$ |

这些行趋向于$0, 0, \frac12, 1, 1$，在$y = 1$附近收敛较慢（@fig:anxf-perron-kernel）。所以令
$$ \delta(y) = 0 \ \text{ for } 0 < y < 1 , \qquad \delta(1) = \tfrac12 , \qquad \delta(y) = 1 \ \text{ for } y > 1 . $$ {#eq:anxf-step}

::: figure fig:anxf-perron-kernel {fig=t3-anxf-perron-kernel width=0.95}
$I(y, T)$的积分：@eq:anxf-kernel沿$\log y$取值$b = 1$，分别对应$T = 5$（点线）、$T = 20$（虚线）和$T = 80$（实线）。灰线是阶跃函数$\delta(y)$。波形变得更短，但在跳跃附近并不变低。
:::

::: lemma lem:anxf-perron-kernel (佩隆公式的核)
设$b > 0$、$T > 0$、$y > 0$，并令
$$ I(y, T) = \frac{1}{2\pi i} \int_{b - iT}^{b + iT} \frac{y^s}{s} \, ds . $$ {#eq:anxf-kernel}

1. 当$y \neq 1$时，有$|I(y, T) - \delta(y)| \le y^b \min\big( 1, \frac{1}{\pi T |\log y|} \big)$。
2. 当$y = 1$时，有$I(1, T) = \frac1\pi \arctan \frac Tb$，且$|I(1, T) - \frac12| \le \frac{b}{\pi T}$。
:::

::: proof
*第二部分。* 在线段上，有$s = b + it$和$\frac1s = \frac{b - it}{b^2 + t^2}$。奇部相互抵消，得到$\frac{1}{2\pi} \int_{-T}^T \frac{b}{b^2 + t^2} \, dt = \frac1\pi \arctan \frac Tb$。另外，$\frac\pi2 - \arctan \frac Tb = \arctan \frac bT \le \frac bT$。

*第一部分，含$T$的界。* 设$y > 1$。取一个矩形：右边在$\sigma = b$上，左边在$\sigma = -U$上，两条水平边的高度为$\pm T$。它包含极点$s = 0$，其留数为$1 = \delta(y)$。在左边上，被积函数的绝对值至多为$\frac{y^{-U}}{U}$，所以当$U \to \infty$时，这一边趋于$0$。每条水平边至多贡献
$$ \frac{1}{2\pi} \int_{-\infty}^b \frac{y^\sigma}{T} \, d\sigma = \frac{y^b}{2\pi T \log y} . $$
两边相加可得该结论。对于$0 < y < 1$，我们在线段右侧取一个矩形。该矩形内没有极点，$\delta(y) = 0$，且$y^\sigma$适用于$\sigma \to \infty$。该估计结果相同。

*第一部分，界$y^b$。* 线段两端在圆$|s| = R$上，圆的半径为$R = \sqrt{b^2 + T^2}$。设$y > 1$。把线段换成这个圆在直线$\sigma = b$左侧的弧。两条路径之间有极点$s = 0$，它给出$1$。在弧上，有$|y^s| \le y^b$和$\frac{1}{|s|} = \frac1R$，弧长至多为$2\pi R$。所以除以$2\pi$后，弧上的积分至多为$y^b$。当$0 < y < 1$时，取右侧的弧。那里同样有$|y^s| \le y^b$，但没有极点。
:::

::: pitfall pit:anxf-principal-value (沿整条直线的积分)
$\frac{y^s}{s}$沿直线$\sigma = b$的积分不绝对收敛，因为$\int \frac{dt}{|b + it|}$发散。这个积分只作为对称线段从$b - iT$到$b + iT$的极限才有值。本章中，$\int_{b - i\infty}^{b + i\infty}$就表示这个极限。
:::

## 带误差项的公式

对于一个序列$a_n$和一个实数$x > 0$，令
$$ A_0(x) = \sum_{n < x} a_n + \tfrac12 a_x , $$ {#eq:anxf-half-sum}
其中，当$x$不是整数时，取$a_x = 0$。所以$x$处的跳跃只算一半。如果$a_n = \Lambda(n)$，就用$\psi_0(x)$表示这个和。

::: theorem thm:anxf-perron (佩隆公式及其误差项)
设$F(s) = \sum a_n n^{-s}$在$s = b > 0$处绝对收敛。对于$x > 0$和$T > 0$，
$$ A_0(x) = \frac{1}{2\pi i} \int_{b - iT}^{b + iT} F(s) \, \frac{x^s}{s} \, ds + R , $$ {#eq:anxf-perron}
$$ |R| \le \sum_{n \neq x} |a_n| \Big( \frac xn \Big)^b \min\Big( 1, \frac{1}{\pi T |\log\frac xn|} \Big) + \frac{b \, |a_x|}{\pi T} . $$ {#eq:anxf-perron-error}
如果还满足$b \le 3$，那么存在一个绝对常数，使得
$$ R = O\Big( \frac{x^b}{T} \sum_{n = 1}^\infty \frac{|a_n|}{n^b} + \sum_{\substack{x/2 < n < 2x \\ n \neq x}} |a_n| \min\Big( 1, \frac{x}{T|x - n|} \Big) + \frac{|a_x|}{T} \Big) . $$ {#eq:anxf-perron-clean}
:::

::: proof
在$|a_n n^{-s}| = |a_n| n^{-b}$上，该级数在此区间上一致收敛，因此可以逐项积分。@eq:anxf-perron中的积分是$\sum_n a_n I(\frac xn, T)$。由定义得$A_0(x) = \sum_n a_n \delta(\frac xn)$。现在@lem:anxf-perron-kernel与$y = \frac xn$相乘得到@eq:anxf-perron-error。

对于第二个界，先看$n \le \frac x2$或$n \ge 2x$的情形。此时$|\log\frac xn| \ge \log 2$，这些项至多为$\frac{x^b}{\pi T \log 2} \cdot \frac{|a_n|}{n^b}$。再看$\frac x2 < n < 2x$且$n \neq x$的情形。此时$(\frac xn)^b \le 2^b \le 8$。由中值定理，$|\log x - \log n| = \frac{|x - n|}{u}$，其中$u$介于$x$和$n$之间，所以$u < 2x$。最小值至多为$\min\big( 1, \frac{2x}{\pi T |x - n|} \big)$，并且$\frac2\pi < 1$。最后一项至多为$\frac{3 |a_x|}{\pi T}$。
:::

固定$x$，当$T \to \infty$时，@eq:anxf-perron-error的每一项都趋于$0$，并且至多为$|a_n| (\frac xn)^b$。这些界之和收敛，所以$R \to 0$。由此得到**佩隆公式**
$$ A_0(x) = \frac{1}{2\pi i} \int_{b - i\infty}^{b + i\infty} F(s) \, \frac{x^s}{s} \, ds . $$ {#eq:anxf-perron-limit}

这个误差有自然的解释。一段高度为$T$的线段，仅在清晰度为$\frac xT$时，才能看到靠近$x$的数字$n$。如果$n$比$x$更近，那么积分就无法判断它位于哪一侧。

::: example ex:anxf-psi-perron (Λ 之和的误差)
设$a_n = \Lambda(n)$，$x \ge 2$和$T > 0$。设$\langle x \rangle$为$x$到除$x$以外最近的素数幂的距离。例如$\langle 97 \rangle = 4$，因为素数$101$和$\langle 100.5 \rangle = 0.5$。我们选择$b = 1 + \frac{1}{\log x}$，所以$b < 3$和$x^b = ex$。我们声称
$$ \psi_0(x) = \frac{1}{2\pi i} \int_{b - iT}^{b + iT} -\frac{\zeta'}{\zeta}(s) \, \frac{x^s}{s} \, ds + O\Big( \frac{x \log^2 x}{T} + \log x \, \min\Big( 1, \frac{x}{T \langle x \rangle} \Big) \Big) $$ {#eq:anxf-psi-perron}
其中有一个绝对常数。@eq:anxf-perron-clean中的第一个和是$-\frac{\zeta'}{\zeta}(b) = O\big( \frac{1}{b - 1} \big) = O(\log x)$，因为$\frac{\zeta'}{\zeta}$在$1$处有简单极点。所以第一项是$O\big( \frac{x \log x}{T} \big)$。

在第二个和式中，$\Lambda(n) \le \log 2x \le 2 \log x$。设$n_1$是不超过$x$的最大素数幂，它的项至多为$2 \log x \min\big( 1, \frac{x}{T \langle x \rangle} \big)$。其他小于$x$的素数幂到$x$的距离至少为$1, 2, 3, \dots$，因为$x - n > n_1 - n$。它们至多贡献$2 \log x \cdot \frac xT \sum_{j \le x} \frac1j = O\big( \frac{x \log^2 x}{T} \big)$。大于$x$的数也这样处理。
:::

## 光滑的权重

佩隆公式收敛性很差，因为求和$\sum_{n \le x} a_n$在某处出现跳跃。现在将跳跃替换为光滑权重$w(n)$。

::: proposition prop:anxf-mellin-inversion (梅林反演用于光滑权重)
设$0 < A < B$，设$w \colon (0, \infty) \to \mathbb{C}$属于类$C^2$，并且在$[A, B]$之外有$w(u) = 0$。令
$$ W(s) = \int_0^\infty w(u) \, u^{s - 1} \, du , \qquad C(\sigma) = \int_A^B |w''(u)| \, u^{\sigma + 1} \, du . $$ {#eq:anxf-mellin}

1. $W$是整函数，并且当$s \neq 0, -1$时，$|W(s)| \le \frac{C(\sigma)}{|s (s + 1)|}$。
2. 对每一个实数$c$和每一个$u > 0$
$$ w(u) = \frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} W(s) \, u^{-s} \, ds , $$ {#eq:anxf-mellin-inversion}
且该积分绝对收敛。
3. 如果$F(s) = \sum a_n n^{-s}$在$s = c$处绝对收敛，则
$$ \sum_{n = 1}^\infty a_n w(n) = \frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} F(s) \, W(s) \, ds . $$ {#eq:anxf-smooth-perron}
:::

::: proof
*第一部分。* 一个函数在$(u, s)$上连续、$s$上是整函数时，它沿$[A, B]$的积分也是整函数（@prop:cif-integral-holomorphic）。函数$w$及其导数在$A$和$B$处为$0$。两次分部积分得到
$$ s \, W(s) = - \int_A^B w'(u) \, u^s \, du , \qquad s (s + 1) \, W(s) = \int_A^B w''(u) \, u^{s + 1} \, du . $$ {#eq:anxf-mellin-parts}

*第二部分，对$c > 0$。* 把@eq:anxf-mellin-parts的第一式代入沿从$c - iT$到$c + iT$的线段的积分中。被积函数在矩形上连续，所以可以交换两个积分：
$$ \frac{1}{2\pi i} \int_{c - iT}^{c + iT} W(s) \, u^{-s} \, ds = - \int_A^B w'(v) \, I\Big( \frac vu, T \Big) \, dv \qquad \text{with } b = c . $$
设$T \to \infty$。在小区间$|v - u| < \varepsilon$之外，核一致趋于$\delta(\frac vu)$。在小区间内，核的绝对值不超过@lem:anxf-perron-kernel，所以这一部分是$O(\varepsilon)$。因此极限是$-\int w'(v) \, \delta(\frac vu) \, dv$。这就是$-w'$沿$[A, B]$中位于$u$右侧部分的积分，其值为$w(u)$。

*第二部分，对所有$c$。* 函数$W(s) u^{-s}$是整函数。沿直线$\sigma = c$和$\sigma = c'$的积分之差，等于高度为$\pm T$的两条水平线段积分的极限。由第一部分，这些积分是$O(T^{-2})$。第一部分也说明了绝对收敛，因为$W$在$t = 0$附近连续。

*第三部分.* 左边的和是有限的。把@eq:anxf-mellin-inversion（取$u = n$）代入。在$\sigma = c$这一行上，$F(s)$的部分和一致收敛到$F(s)$，且$\int |W(c + it)| \, dt < \infty$。因此，求和与积分可以交换。
:::

函数$W(s)$是$w$的*梅林变换*，而@eq:anxf-mellin-inversion是**梅林反演**公式。对于$(0, x]$上的跳跃$w(u) = 1$，其变换为$\frac{x^s}{s}$。它只以$\frac{1}{|s|}$的速度衰减；而当权重属于$C^2$类时，我们得到$\frac{1}{|s|^2}$。

::: check chk:anxf-perron
1. 对于$b = 1$，用@lem:anxf-perron-kernel估计$|I(2, 80) - 1|$。与表格对比。
2. 当$F(s) = \zeta(s)$、$b = 2$和$x = 7$时，你从@eq:anxf-perron-limit得到哪个和？
3. 设$w$为@prop:anxf-mellin-inversion中的权重。求$w_x(u) = w(\frac ux)$在$x > 0$下的梅林变换。
:::
