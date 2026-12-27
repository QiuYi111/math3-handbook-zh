---
title: 答案与解法
---

## 自我检测

::: answer chk:elem-exp
1. $P_4(1) = 1 + 1 + \tfrac12 + \tfrac16 + \tfrac1{24} = 2.70833$，即比$e$小$0.00995$。$P_4(-1) = 1 - 1 + \tfrac12 - \tfrac16 + \tfrac1{24} = 0.375$，即比$1/e$大$0.0071$。
2. 由@thm:exp-add和$\exp(x - y) \exp y = \exp x$得$\exp y \ne 0$，所以$\exp(x - y) = \exp x / \exp y$。
3. 由链式法则和@thm:exp-derivative得$6x \exp(3x^2)$。
:::

::: answer chk:elem-log
1. $\ln(e^3 \sqrt e) = \ln e^{7/2} = 3.5$ 和 $\exp(2 \ln 3) = (\exp \ln 3)^2 = 9$。
2. 由链式法则，$(\ln \ln x)' = \dfrac{1}{\ln x} \cdot \dfrac1x = \dfrac{1}{x \ln x}$。
3. 令$u = e^x$，则$u^2 - 3u + 2 = (u - 1)(u - 2) = 0$，所以$u = 1$或$u = 2$，进而$x = 0$或$x = \ln 2$。
:::

::: answer chk:elem-powers
1. $\log_2 1024 = 10$，$\log_{10} 0.001 = -3$，和$\log_3 2 = \ln 2 / \ln 3 = 0.6309$。
2. $(x^x)' = \exp(x \ln x) (\ln x + 1) = x^x (\ln x + 1)$.
3. $5/\ln 2 = 7.2135$，所以$k = 7$，且$r = 5 - 7 \ln 2 = 0.147970$。
:::

::: answer chk:elem-growth
1. 令$x = 2t$，由@prop:exp-dominates-polynomials得$x^3 e^{-x/2} = 8 t^3 e^{-t} \to 0$。
2. 令$x = e^t$，则$(\ln x)^2/\sqrt x = t^2 / e^{t/2}$，且如第1部分所示，它趋于0。
3. 由@prop:elem-exp-limit和$y \mapsto y^3$的连续性得$(1 + 2/n)^{3n} = \big((1 + 2/n)^n\big)^3 \to (e^2)^3 = e^6 = 403.43$。
:::

::: answer chk:elem-sin-cos
1. $(\sin^2 x)' = 2 \sin x \cos x$ 和 $(\cos x^2)' = -2x \sin x^2$。
2. $\tfrac12 - \tfrac1{48} = 0.4791667 \le \sin \tfrac12 \le \tfrac12$。真实值为$0.4794255$。
3. 由@eq:elem-addition取$y = x$得$\cos 2x = \cos^2 x - \sin^2 x$，再由$\sin^2 x = 1 - \cos^2 x$得$2 \cos^2 x - 1$。
:::

::: answer chk:elem-pi
1. $\sin(5\pi/2) = \sin(\pi/2 + 2\pi) = \sin(\pi/2) = \cos 0 = 1$. $\cos(7\pi/2) = \cos(3\pi/2) = -\sin \pi = 0$.
2. 由@eq:elem-sin-cos-bounds，当$0 < x \le 2$时$\sin x \ge x - x^3/6 = x(1 - x^2/6) \ge x/3 > 0$。
3. $10/(\pi/2) = 6.366$，所以 $k = 6$ 和 $r = 10 - 3\pi = 0.575222$。然后 $\sin 10 = \sin(r + 3\pi) = \sin(r + \pi) = -\sin r = -0.5440211$。
:::

::: answer chk:elem-tan
1. $\big(\arctan(1/x)\big)' = \dfrac{1}{1 + 1/x^2} \cdot \Bigl(-\dfrac1{x^2}\Bigr) = -\dfrac{1}{1 + x^2}$是$\pi/2 - \arctan x$的导数。这两个函数在$(0, \infty)$上相差一个常数，而在$x = 1$处两者都等于$\pi/4$，所以$\arctan(1/x) = \pi/2 - \arctan x$。
2. 我们需要$1/(2n + 1) < 10^{-4}$，所以$n \ge 5000$。
3. $\tfrac12 - \tfrac1{24} + \tfrac1{160} = 0.4645833$。该级数交错，且各项递减，所以误差小于下一项$(1/2)^7/7 = 0.0011161$。真实值为$0.4636476$，误差为$0.00094$。
:::

::: answer chk:elem-hyperbolic
1. $\tanh' = (\cosh^2 - \sinh^2)/\cosh^2 = 1/\cosh^2 = 1 - \tanh^2$。因为$\tanh x = (1 - e^{-2x})/(1 + e^{-2x})$，当$x \to \infty$时它趋于1，当$x \to -\infty$时它趋于$-1$，原因是它是奇函数。
2. $\cosh(\ln 2) = (2 + \tfrac12)/2 = \tfrac54$ 和 $\sinh(\ln 2) = (2 - \tfrac12)/2 = \tfrac34$。
3. $\dfrac{d}{dy} \ln\big(y + \sqrt{y^2 + 1}\big) = \dfrac{1 + y/\sqrt{y^2 + 1}}{y + \sqrt{y^2 + 1}} = \dfrac{1}{\sqrt{y^2 + 1}}$由@thm:inverse-derivative可知，它等于$1/\cosh(\operatorname{arsinh} y) = 1/\sqrt{1 + y^2}$，因为$\cosh = \sqrt{1 + \sinh^2}$。
:::

::: answer chk:elem-irrational
1. 我们需要$1/(n!\,n) < 10^{-10}$。对于$n = 12$，其上界是$1.7 \times 10^{-10}$，对于$n = 13$，其上界是$1.2 \times 10^{-11}$。因此$n = 13$：14项$1/k!$与$k = 0, \dots, 13$。
2. $\cos(\pi/12) = \sqrt{(1 + \sqrt3/2)/2} = 0.9659258$和$\sin(\pi/12) = (1/2)/(2 \cdot 0.9659258) = 0.2588190$。然后$12 \sin(\pi/12) = 3.1058285$。
3. $f(x) = x(\pi - x)$、$f'' = -2$和$F(x) = x(\pi - x) + 2$。所以$F(0) + F(\pi) = 4$。用两次分部积分也可得到$\int_0^\pi x(\pi - x) \sin x \, dx = 4$。
:::

## 练习题

::: solution exr:elem-derivatives
1. $\cos x \, e^{\sin x}$，对所有$x$成立。
2. $-\sin x / \cos x = -\tan x$，其中$\cos x > 0$，即在区间$(-\pi/2 + 2k\pi, \pi/2 + 2k\pi)$上成立。
3. $(2^x)' = 2^x \ln 2$对所有$x$成立，且$(x^{\sqrt2})' = \sqrt2\, x^{\sqrt2 - 1}$对$x > 0$成立。
4. $e^x / (1 + e^{2x})$，对所有$x$成立。
5. $\ln x + 1 - 1 = \ln x$，对$x > 0$成立。
:::

::: solution exr:elem-series-values
1. $1 + 0.1 + 0.005 + 0.0001667 = 1.1051667$。余项至多为$\frac{0.1^4}{4!}(1 + 0.1 + 0.1^2 + \cdots) = 4.63 \times 10^{-6}$。真值为$1.1051709$，误差为$4.25 \times 10^{-6}$。
2. $1 - 0.125 + 0.0026042 = 0.8776042$。下一项是$0.5^6/6! = 2.17 \times 10^{-5}$，所以误差比它小。真值为$0.8775826$。
3. $0.2 + 0.008/6 = 0.2013333$。真值为$0.2013360$；误差约为下一项$0.2^5/120 = 2.7 \times 10^{-6}$。
:::

::: solution exr:elem-log-rules
1. $\ln 8 / \ln 2 = 3 \ln 2 / \ln 2 = 3$，以及$e^{3 \ln 2 - \ln 4} = 8/4 = 2$。
2. $(3/2)^x = 7$，所以$x = \ln 7 / \ln 1.5 = 4.7992$。
3. $\ln\big(x(x - 1)\big) = \ln 6$，且$\ln$是单射，因此$x^2 - x - 6 = (x - 3)(x + 2) = 0$。只有$x = 3$满足$x > 1$。
4. $\log_{10} 2^{100} = 30.103 > 30$，所以$2^{100}$较大。
:::

::: solution exr:elem-limits
1. 1. 这是$\exp$在 0 处的导数；由@eq:elem-exp-near-zero可直接得到。
2. 1. 这是$\ln(1 + x)$在 0 处的导数。
3. 0. 令$x = e^{-t}$，由@prop:exp-dominates-polynomials得$x \ln x = -t e^{-t} \to 0$，当$t \to \infty$时。
4. 1. $n^{1/n} = \exp(\ln n / n)$，且由@prop:elem-log-slow得$\ln n/n \to 0$；$\exp$在 0 处连续。
5. 0. 令$t = x \ln 1.01$，商为$(t/\ln 1.01)^{100} e^{-t}$，是常数乘以$t^{100} e^{-t}$。
:::

::: solution exr:elem-special-values
1. $\cos(\pi/6) = \sqrt{1 - 1/4} = \sqrt3/2$，因为它为正数。然后得$\sin(\pi/3) = 2 \sin(\pi/6) \cos(\pi/6) = \sqrt3/2$和$\cos(\pi/3) = 1 - 2 \sin^2(\pi/6) = 1/2$。
2. 由@eq:elem-quarter-turn得$\sin(3\pi/4) = \cos(\pi/4) = 1/\sqrt2$。$\cos(-2\pi/3) = \cos(\pi/6 + \pi/2) = -\sin(\pi/6) = -1/2$。由周期$\pi$得$\tan(5\pi/6) = \tan(-\pi/6) = -1/\sqrt3$。
3. $\tan(\pi/3) = \sqrt3$，且$\pi/3 \in (-\pi/2, \pi/2)$，所以$\arctan \sqrt3 = \pi/3$。同样地，$\arctan(-1) = -\pi/4$。
:::

::: solution exr:elem-exp-inequalities
1. 设$g(x) = e^x - 1 - x$。则$g(0) = 0$，且$g'(x) = e^x - 1$在$x > 0$时为正，在$x < 0$时为负。所以$g$在$[0, \infty)$上严格递增，在$(-\infty, 0]$上严格递减，且$g(x) > g(0) = 0$对$x \ne 0$成立。
2. 设$y = \ln(1 + x)$，所以$y \ne 0$。由第一部分得$1 + x = e^y > 1 + y$，所以$\ln(1 + x) < x$。第一部分取$-y$得$1/(1 + x) = e^{-y} > 1 - y$，所以$y > 1 - 1/(1 + x) = x/(1 + x)$。
3. 将$x = 1/n$代入第2部分。则$n \ln(1 + 1/n) < 1$，且$(n + 1) \ln(1 + 1/n) > (n + 1) \cdot \frac{1}{n + 1} = 1$。再作用递增函数$\exp$。
:::

::: solution exr:elem-double-angle
1. $\cos 3x = \cos 2x \cos x - \sin 2x \sin x = (2\cos^2 x - 1)\cos x - 2(1 - \cos^2 x)\cos x = 4\cos^3 x - 3\cos x$。由$\cos 2x = 1 - 2\sin^2 x$得$\sin^2 x = (1 - \cos 2x)/2$。
2. $\tan 2x = \dfrac{2 \sin x \cos x}{\cos^2 x - \sin^2 x}$；分子和分母同除以$\cos^2 x$。
3. $\int_0^\pi \frac{1 - \cos 2x}{2}\,dx = \Big[\frac x2 - \frac{\sin 2x}{4}\Big]_0^\pi = \frac\pi2$.
:::

::: solution exr:elem-arcsin
1. $\sin' = \cos > 0$在$(-\pi/2, \pi/2)$上成立，由@prop:elem-periodic，所以由@prop:derivative-sign-monotone，正弦在$[-\pi/2, \pi/2]$上严格递增。两端值为$-1$和$1$，由@thm:intermediate-value得值域$[-1, 1]$。
2. 由@thm:inverse-derivative，得$\arcsin' y = 1/\cos(\arcsin y)$。这里$\arcsin y \in (-\pi/2, \pi/2)$，所以$\cos(\arcsin y) > 0$，由$\cos^2 = 1 - \sin^2$得$\cos(\arcsin y) = \sqrt{1 - y^2}$。
3. 在$y = \pm 1$处，$\cos(\arcsin y) = \cos(\pm \pi/2) = 0$。函数$\sin$的图像在那里有水平切线，所以函数$\arcsin$的图像有垂直切线，且$\arcsin$的差商趋于$\infty$。
:::

::: solution exr:elem-exp-unique
1. 设$g(x) = f(x) e^{-x}$。则$g' = f' e^{-x} - f e^{-x} = 0$，所以由@prop:zero-derivative-constant，$g$为常数，且$g = g(0) = 1$。因此$f(x) = e^x$。
2. 设$g(x) = f(x) e^{-cx}$。则$g' = (f' - cf) e^{-cx} = 0$，所以$g = g(0) = f(0)$。
3. 设$u = f - \sin$。则$u'' = -u$，且$u(0) = u'(0) = 0$。对$E = u^2 + u'^2$，$E' = 2uu' + 2u'u'' = 0$，所以$E = E(0) = 0$，且$u = 0$。
:::

::: solution exr:elem-ln2-series
1. $L(t) = \ln(1 + t) - \ln(1 - t)$，所以$L'(t) = \frac{1}{1 + t} + \frac{1}{1 - t} = \frac{2}{1 - t^2}$。级数$M(t) = 2\sum t^{2k+1}/(2k + 1)$的收敛半径为 1，由@thm:power-series-differentiable得$M'(t) = 2 \sum t^{2k} = 2/(1 - t^2)$。所以$(L - M)' = 0$在$(-1, 1)$上成立，且$L(0) = M(0) = 0$，由@prop:zero-derivative-constant得$L = M$。
2. $(1 + \tfrac13)/(1 - \tfrac13) = 2$。满足$k \ge n$的项有$2k + 1 \ge 2n + 1$，所以余项至多为$\frac{2 (1/3)^{2n+1}}{2n + 1} \sum_{j \ge 0} 9^{-j} = \frac{9}{8} \cdot \frac{2 (1/3)^{2n+1}}{2n + 1}$。
3. 部分和 0.6666667、0.6913580、0.6930041 对应$n = 1, 2, 3$，然后 0.6931460474 对应$n = 5$（误差$1.1 \times 10^{-6}$），0.693147180550 对应$n = 10$（误差$1.0 \times 10^{-11}$）。第2部分的界为$1.13 \times 10^{-15}$（对应$n = 14$）和$1.18 \times 10^{-16}$（对应$n = 15$），所以 15 项的误差低于$10^{-15}$。在`float64`中，该和与$\ln 2$最后一位也一致。
4. $t = (m - 1)/(m + 1)$。对$m \in [1/\sqrt2, \sqrt2)$，$|t| \le (\sqrt2 - 1)/(\sqrt2 + 1) = 3 - 2\sqrt2 = 0.172$，所以每一项都比前一项小一个因子$t^2 < 0.03$。
:::

::: solution exr:elem-hyperbolic
1. 将$y = x$代入@prop:elem-hyperbolic的第3部分。
2. $\tanh' = 1/\cosh^2 > 0$，如@chk:elem-hyperbolic，所以$\tanh$严格递增。$|\sinh x| < \cosh x$，所以$|\tanh x| < 1$，且当$x \to \pm\infty$时$\tanh x \to \pm 1$；由@thm:intermediate-value得值域$(-1, 1)$。解$\tanh x = y$，令$u = e^{2x}$：则$y = (u - 1)/(u + 1)$，所以$u = (1 + y)/(1 - y)$，从而$x = \tfrac12 \ln \frac{1 + y}{1 - y}$。
3. $\operatorname{artanh} y = L(y)/2 = y + y^3/3 + y^5/5 + \cdots$，对$|y| < 1$成立。
:::

::: solution exr:elem-tan-addition
1. 将@eq:elem-addition中的两个公式相除：$\tan(x + y) = \dfrac{\sin x \cos y + \cos x \sin y}{\cos x \cos y - \sin x \sin y}$，分子和分母同除以$\cos x \cos y$。
2. 设$a = \arctan \tfrac12$和$b = \arctan \tfrac13$。两者都在$(0, \pi/4)$中，因为$\arctan$递增，且$\arctan 1 = \pi/4$，所以$a + b \in (0, \pi/2)$。则$\tan(a + b) = \frac{1/2 + 1/3}{1 - 1/6} = 1$，且$\tan$在$(-\pi/2, \pi/2)$上为单射，所以$a + b = \pi/4$。
3. 设$a = \arctan \tfrac15$和$b = \arctan \tfrac1{239}$。则$\tan 2a = \frac{2/5}{1 - 1/25} = \frac5{12}$，且$\tan 4a = \frac{10/12}{1 - 25/144} = \frac{120}{119}$。因为$\tan 2a < 1$，$2a < \pi/4$，所以$4a \in (0, \pi/2)$，且$4a - b \in (-\pi/2, \pi/2)$。最后$\tan(4a - b) = \frac{120/119 - 1/239}{1 + 120/(119 \cdot 239)} = \frac{120 \cdot 239 - 119}{119 \cdot 239 + 120} = \frac{28561}{28561} = 1$。
:::

::: hint exr:elem-addition-series
两个级数都绝对收敛，所以可用@thm:cauchy-product。$\sin x \cos y$中次数为$2n + 1$的项，当$m$为奇数时是$(-1)^n x^{m} y^{2n+1-m}/(m!\,(2n + 1 - m)!)$；$\cos x \sin y$中的项在$m$为偶数时与之相同。合起来是$\frac{(-1)^n}{(2n + 1)!} \sum_{m=0}^{2n+1} \binom{2n+1}{m} x^m y^{2n+1-m} = \frac{(-1)^n (x + y)^{2n+1}}{(2n + 1)!}$。
:::

::: hint exr:elem-log-integral-route
1. 由@thm:ftc-first及链式法则，$x \mapsto L(xy)$的导数为$y/(xy) = 1/x = L'(x)$，所以$L(xy) - L(x)$为常数；取$x = 1$。2. $L' = 1/x > 0$；$L(2) > 0$和$L(1/x) = -L(x)$，所以$L$在两个方向上都能取到超出任一界的值，再由@thm:intermediate-value完成。3. @thm:inverse-derivative给出$E' = 1/L'(E) = E$。
:::

::: hint exr:elem-functional-equation
1. $f(x) = f(x/2)^2 \ge 0$，且若$f(x_0) = 0$，则$f(x) = f(x_0) f(x - x_0) = 0$对所有$x$成立。则$f(0) = f(0)^2$给出$f(0) = 1$。2. 由归纳法得$f(n) = a^n$，且$f(p/q)^q = f(p)$。3. 两个连续函数若在有理数上相等，则处处相等，因为每个实数都是有理数的极限。4. $h(t) = g(e^t)$满足$h(s + t) = h(s) + h(t)$；对$\exp \circ h$用第3部分。答案为$g = c \ln$，其中$c$为常数。
:::

::: hint exr:elem-e-bounds
1. $e - (1 + 1/n)^n < (1 + 1/n)^{n+1} - (1 + 1/n)^n = (1 + 1/n)^n / n < e/n$。2. $n \ln(1 + 1/n) = 1 - \frac{1}{2n} + \varepsilon_n$，且$|\varepsilon_n| \le 1/n^2$，所以$(1 + 1/n)^n = e \cdot e^{-h_n}$，其中$n h_n \to \tfrac12$；利用$(1 - e^{-h})/h \to 1$。3. 十项$1/k!$，$k \le 9$，而$n$约为$1.4 \times 10^6$。
:::

::: hint exr:elem-pi-three
1. 取$x = \pi/n$：$\frac{2 s_n t_n}{s_n + t_n} = \frac{2n \sin x \tan x}{\sin x + \tan x} = 2n \frac{\sin x}{1 + \cos x} = t_{2n}$，且$s_n t_{2n} = 2n^2 \sin x \tan(x/2) = 4 n^2 \sin^2(x/2) = s_{2n}^2$。2. $s_{12} = 3.1058285$，$t_{12} = 3.2153903$，$s_{24} = 3.1326286$，$t_{24} = 3.1596599$。3. $s_{2n} > s_n$，且$t_{2n} - s_n = s_n (t_n - s_n)/(s_n + t_n) < (t_n - s_n)/2$。
:::

::: hint exr:elem-float-cos-tan
1. 用$\cos(r + k\pi/2)$：四种情况分别返回$\cos r$、$-\sin r$、$-\cos r$、$\sin r$。2. $1/(6.123 \times 10^{-17}) = 1.633 \times 10^{16}$；Go 输出`1.6331239353195392e+16`。3. $\cos(\pi/2 - h) = \sin h \approx h$；Go 输出`6.123233995736757e-17`。
:::
