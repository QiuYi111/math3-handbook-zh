---
title: 答案与解法
---

## 自我检测

::: answer chk:tech-table
1. $\int_0^1 \frac{dx}{2x + 1} = \big[ \tfrac12 \ln(2x + 1) \big]_0^1 = \tfrac12 \ln 3 \approx 0.5493$，和 $\int_0^{\pi/2} \cos 2x \, dx = \big[ \tfrac12 \sin 2x \big]_0^{\pi/2} = 0$。
2. $\ln(1 + e^x)$，依照$g'/g$法则，结合$g = 1 + e^x > 0$。
3. 函数$1/x$在0处无定义，函数$\ln \lvert x \rvert$在0处也无定义。第二基本定理需要在整个闭区间上存在原函数。积分$\int_{-1}^1 dx/x$不存在于黎曼积分的意义下，因为$1/x$在0附近无界。
:::

::: answer chk:tech-partial-fractions
1. $\frac{1}{x^2 - 4} = \frac{1/4}{x - 2} - \frac{1/4}{x + 2}$。遮盖法在$x = 2$处给出$\frac{1}{2 + 2}$，在$x = -2$处给出$\frac{1}{-2 - 2}$。
2. $\tfrac14 \big[ \ln(x - 2) - \ln(x + 2) \big]_3^5 = \tfrac14 (\ln 3 - \ln 7 + \ln 5) = \tfrac14 \ln \tfrac{15}{7} \approx 0.1905$.
3. 它已经是一个包含$\frac{Bx + C}{(x^2 + 1)^2}$、$B = 1$和$C = 0$的简单部分。$g^r g'$与$g = x^2 + 1$和$r = -2$的规则给出原函数$-\frac{1}{2 (x^2 + 1)}$。
:::

::: answer chk:tech-trigonometric
1. $\cos^2 x = \tfrac12 (1 + \cos 2x)$给出$\frac\pi4$。利用$\sin x \cos x = \tfrac12 \sin 2x$，第二个积分是$\big[ -\tfrac14 \cos 2x \big]_0^{\pi/2} = \tfrac12$。
2. $\sin 2x \sin 3x = \tfrac12 (\cos x - \cos 5x)$，且两个余弦函数在$[0, \pi]$上的积分均为 0。所以该积分等于 0，正如@eq:tech-orthogonality所述。
3. 以$x = \sin \theta$代入$\theta \in [0, \pi/6]$，并结合$dx = \cos \theta \, d\theta$与$\sqrt{1 - \sin^2 \theta} = \cos \theta$，由于$\cos \theta > 0$存在，因此该积分等于$\int_0^{\pi/6} d\theta = \frac\pi6$。表格也提供了$\arcsin \tfrac12 - \arcsin 0 = \frac\pi6$。
:::

::: answer chk:tech-improper
1. $\int_0^b x e^{-x^2} \, dx = \tfrac12 (1 - e^{-b^2}) \to \tfrac12$. 对于 $c < 1$, $\int_0^c \frac{dx}{\sqrt{1 - x}} = 2 - 2 \sqrt{1 - c} \to 2$.
2. 是的，在$\infty$：$0 < \frac{1}{x^3 + x} \le \frac{1}{x^3}$，且@prop:improper-comparison成立。否在0：在$(0, 1]$、$\frac{1}{x^3 + x} = \frac{1}{x (1 + x^2)} \ge \frac{1}{2x}$和$\int_0^1 \frac{dx}{x}$上发散。
3. 没有。第1问@exr:tech-tail-not-zero给出了一个连续的非负函数$f \ge 0$，它的积分收敛，且对每个$n \ge 2$都有$f(n) = 1$。如果$f$递减，或者$f(x)$有极限，则极限为0（第2问和第3问）。
:::

::: answer chk:tech-integral-test
1. 设 $f(x) = \frac{x}{x^2 + 1}$。则 $f'(x) = \frac{1 - x^2}{(x^2 + 1)^2} \le 0$对 $x \ge 1$成立，所以 $f$在 $[1, \infty)$上递减。由于 $\int_1^b f = \tfrac12 \ln \frac{b^2 + 1}{2} \to \infty$，级数发散。
2. 部分和是 $1 + \tfrac18 + \tfrac{1}{27} + \tfrac{1}{64} + \tfrac{1}{125} \approx 1.18566$。余项介于 $\int_6^\infty x^{-3} \, dx = \tfrac{1}{72}$ 和 $\int_5^\infty x^{-3} \, dx = \tfrac{1}{50}$ 之间。所以 $1.19955 < \sum 1/k^3 < 1.20567$。和约为 $1.20206$。
3. $H_{1000} \approx \ln 1000 + \gamma + \frac{1}{2000} \approx 6.9078 + 0.5772 + 0.0005 = 7.4855$.
:::

::: answer chk:tech-gaussian
1. 将$u = 2x$代入$[-b, b]$（@cor:ftc-linear-substitution）。积分结果为$\tfrac12 \int_{-\infty}^\infty e^{-u^2} \, du = \frac{\sqrt \pi}{2}$。
2. $-\tfrac12 e^{-x^2}$是一个原函数，因此积分是$\tfrac12$。因子$x$在常数$-2$范围内等于内层函数$-x^2$的导数，所以适用$e^{g} g'$的法则。没有因子$x$，就无法用闭式表达原函数。
3. 该引理应用于$J = (-T, T)$，这是一个包含 0 的开区间，且@prop:zero-derivative-constant应用于$\mathbb{R}$。两者都需要在 0 两侧满足$t$。证明可以避免负的$t$：在$[0, T]$中，函数$G$和$H$连续，且它们在$(0, T)$上的导数之和为 0，因此中值定理给出$G(t) + H(t) = G(0) + H(0)$对$t \in [0, T]$成立。
:::

::: answer chk:tech-gamma-stirling
1. $\Gamma(4) = 3! = 6$代入$u = 2t$得$\int_0^\infty t^3 e^{-2t} \, dt = \frac{1}{16} \int_0^\infty u^3 e^{-u} \, du = \frac{6}{16} = \frac38$。
2. $W_4 = \frac\pi2 \cdot \frac{1 \cdot 3}{2 \cdot 4} = \frac{3\pi}{16}$ 和 $W_5 = \frac{2 \cdot 4}{3 \cdot 5} = \frac{8}{15}$。
3. $\sqrt{40\pi} \, (20/e)^{20} \approx 2.4228 \times 10^{18}$与$20!$的比值约为$1.0042$，因此误差约为$0.4$百分比，接近$\frac{1}{12 \cdot 20} \approx 0.0042$。
:::

## 练习题

::: solution exr:tech-table-practice
1. $\big[ e^x + x^2 \big]_0^1 = e + 1 - 1 = e$.
2. $\big[ \tfrac12 \sin 2x \big]_0^{\pi/4} = \tfrac12$.
3. $\big[ \tfrac12 (\ln x)^2 \big]_1^e = \tfrac12$，依照$g^r g'$法则，结合$g = \ln$。
4. $\big[ e^{x^2} \big]_0^1 = e - 1$.
5. $\big[ 2 \sqrt{1 + x} \big]_0^3 = 4 - 2 = 2$.
:::

::: solution exr:tech-parts-practice
1. $\int_0^1 x e^x \, dx = \big[ x e^x \big]_0^1 - \int_0^1 e^x \, dx = e - (e - 1) = 1$.
2. 由$f = \ln x$和$g = x^2/2$得：$\big[ \tfrac12 x^2 \ln x \big]_1^e - \int_1^e \tfrac12 x \, dx = \tfrac{e^2}{2} - \tfrac{e^2 - 1}{4} = \tfrac{e^2 + 1}{4} \approx 2.0973$。
3. 两步得到原函数 $-x^2 \cos x + 2x \sin x + 2 \cos x$。它在 $\pi$ 处的值为 $\pi^2 - 2$，在 0 处的值为 $2$，因此积分值为 $\pi^2 - 4 \approx 5.8696$。
4. 如同@ex:tech-exp-sine，两步可得原函数$\tfrac12 e^x (\sin x + \cos x)$。积分是$\tfrac12 e^{\pi/2} - \tfrac12 = \frac{e^{\pi/2} - 1}{2} \approx 1.9052$。
:::

::: solution exr:tech-pf-practice
1. $\frac{1}{x^2 - 1} = \frac12 \big( \frac{1}{x - 1} - \frac{1}{x + 1} \big)$，所以积分是 $\tfrac12 \big[ \ln \frac{x - 1}{x + 1} \big]_2^3 = \tfrac12 \big( \ln \tfrac12 - \ln \tfrac13 \big) = \tfrac12 \ln \tfrac32 \approx 0.2027$。
2. 先进行除法：$\frac{x^2}{x + 1} = x - 1 + \frac{1}{x + 1}$。积分是 $\tfrac12 - 1 + \ln 2 = \ln 2 - \tfrac12 \approx 0.1931$。
3. $\frac{1}{x^2 (x + 1)} = \frac{1}{x^2} - \frac1x + \frac{1}{x + 1}$. 积分是 $\tfrac12 - \ln 2 + (\ln 3 - \ln 2) = \tfrac12 + \ln \tfrac34 \approx 0.2123$。
4. $x^2 + x + 1 = (x + \tfrac12)^2 + \tfrac34$，因此原函数是 $\frac{2}{\sqrt 3} \arctan \frac{2x + 1}{\sqrt 3}$。积分是 $\frac{2}{\sqrt 3} \big( \frac\pi3 - \frac\pi6 \big) = \frac{\pi}{3 \sqrt 3} \approx 0.6046$。
:::

::: solution exr:tech-improper-practice
1. $\int_1^b x^{-3} \, dx = \tfrac12 (1 - b^{-2}) \to \tfrac12$它收敛。
2. $\int_c^1 \ln x \, dx = \big[ x \ln x - x \big]_c^1 = -1 - c \ln c + c \to -1$，因为$c \ln c \to 0$由@prop:elem-log-slow得出。它收敛于$-1$。
3. 分部积分得 $\int_0^b x e^{-x} \, dx = 1 - (b + 1) e^{-b} \to 1$。它收敛于 $1 = \Gamma(2)$。
4. $\int_2^b \frac{dx}{x \ln x} = \ln \ln b - \ln \ln 2 \to \infty$它发散。
5. $\int_c^1 x^{-2} \, dx = \frac1c - 1 \to \infty$等于$c \to 0^+$。超过$[0, 1]$的部分发散，因此整个积分发散。公式$\big[ -\frac1x \big]_{-1}^{1} = -2$是错误的，因为被积函数为正。
:::

::: solution exr:tech-trig-powers
1. $\sin^4 x = \tfrac14 (1 - \cos 2x)^2 = \tfrac14 \big( 1 - 2 \cos 2x + \tfrac12 + \tfrac12 \cos 4x \big)$. 在$[0, \pi/2]$上余弦的积分是0，因此该积分是$\tfrac14 \cdot \tfrac32 \cdot \tfrac\pi2 = \tfrac{3\pi}{16}$。
2. 用$s = \sin x$，$g^r g'$的法则得到$\big[ s - \tfrac23 s^3 + \tfrac15 s^5 \big]_0^1 = 1 - \tfrac23 + \tfrac15 = \tfrac{8}{15}$。
3. $\sin^2 x \cos^2 x = \tfrac14 \sin^2 2x = \tfrac18 (1 - \cos 4x)$。在$[0, \pi]$上的积分是$\tfrac\pi8$。
:::

::: solution exr:tech-weierstrass
1. 设 $\theta = \arctan t$，所以 $\tan \theta = t$ 和 $\cos \theta > 0$。由 $\cos^2 \theta + \sin^2 \theta = 1$ 得到 $\cos^2 \theta = \frac{1}{1 + t^2}$。加法公式给出 $\cos 2\theta = \cos^2 \theta - \sin^2 \theta = \cos^2 \theta \, (1 - t^2) = \frac{1 - t^2}{1 + t^2}$ 和 $\sin 2\theta = 2 \sin \theta \cos \theta = 2t \cos^2 \theta = \frac{2t}{1 + t^2}$。
2. $g(0) = 0$、$g(1) = \frac\pi2$和$g'(t) = \frac{2}{1 + t^2}$。由于$2 + \cos g(t) = \frac{3 + t^2}{1 + t^2}$，@thm:substitution得出$\int_0^1 \frac{2 \, dt}{3 + t^2} = \frac{2}{\sqrt 3} \big[ \arctan \frac{t}{\sqrt 3} \big]_0^1 = \frac{2}{\sqrt 3} \cdot \frac\pi6 = \frac{\pi}{3 \sqrt 3} \approx 0.6046$。
3. 函数$\cos g$、$\sin g$和$g'$是关于$t$的有理函数，有理函数的和、积与商仍是有理函数。因此新的被积函数是有理函数，且@cor:tech-rational-antiderivative适用。
:::

::: solution exr:tech-quadratic-recursion
1. 由$f = (1 + x^2)^{-k}$和$g = x$得：$J_k = \big[ x (1 + x^2)^{-k} \big]_0^1 + 2k \int_0^1 \frac{x^2}{(1 + x^2)^{k+1}} \, dx$。写出$x^2 = (1 + x^2) - 1$。然后$J_k = 2^{-k} + 2k (J_k - J_{k+1})$，这就是公式。
2. $J_1 = \arctan 1 = \frac\pi4$。于是，如@ex:tech-tan-substitution中那样，有$J_2 = \frac{1/2 + \pi/4}{2} = \frac14 + \frac\pi8 \approx 0.6427$，以及$J_3 = \frac{1/4 + 3 J_2}{4} = \frac14 + \frac{3\pi}{32} \approx 0.5445$。
3. 乘积法则给出 $\big( x (1 + x^2)^{-k} \big)' = (1 + x^2)^{-k} - 2k x^2 (1 + x^2)^{-k-1} = (1 - 2k)(1 + x^2)^{-k} + 2k (1 + x^2)^{-k-1}$。解出 $(1 + x^2)^{-k-1}$。
:::

::: solution exr:tech-sin-over-x
1. $\int_1^b \frac{\sin x}{x} \, dx = \big[ -\frac{\cos x}{x} \big]_1^b - \int_1^b \frac{\cos x}{x^2} \, dx$. 边界项趋于 $\cos 1$，因为 $\lvert \cos b / b \rvert \le 1/b$。最后一个积分绝对收敛，因为 $\lvert \cos x \rvert / x^2 \le 1/x^2$（@prop:tech-absolute-convergence）。所以该积分收敛。
2. $\lvert \sin x \rvert \le 1$给出$\lvert \sin x \rvert \ge \sin^2 x$。然后$\int_1^b \frac{\lvert \sin x \rvert}{x} \, dx \ge \frac12 \int_1^b \frac{dx}{x} - \frac12 \int_1^b \frac{\cos 2x}{x} \, dx$。最后一个积分当$b \to \infty$时有极限，由第1部分的方法可得，且$\frac12 \ln b \to \infty$。因此该积分发散。
3. 设$f(0) = 1$和$f(x) = \frac{\sin x}{x}$对于$x > 0$。则$f$在$[0, 1]$上连续，因此$\int_0^1 f$是普通积分，且由积分函数的连续性可知，$(0, 1]$上的反常积分具有相同的值。在$[1, \infty)$上，积分由第1部分可知收敛。而$\lvert f \rvert$的积分由第2部分可知发散。其值为$\frac\pi2$，此结果将在后续卷中证明。
:::

::: solution exr:tech-gamma-recursion
1. 在$[c, b]$，$\int_c^b t^x e^{-t} \, dt = \big[ -t^x e^{-t} \big]_c^b + x \int_c^b t^{x-1} e^{-t} \, dt$。因为$c \to 0^+$，$c^x e^{-c} \to 0$，由于$x > 0$。因为$b \to \infty$，$b^x e^{-b} \le b^n e^{-b} \to 0$，对整数$n \ge x$和$b \ge 1$成立。所以$\Gamma(x + 1) = x \Gamma(x)$。
2. $\Gamma(\tfrac52) = \tfrac32 \cdot \tfrac12 \sqrt \pi = \tfrac34 \sqrt \pi \approx 1.3293$ 和 $\Gamma(\tfrac72) = \tfrac52 \Gamma(\tfrac52) = \tfrac{15}{8} \sqrt \pi \approx 3.3234$。
3. 由归纳法可知，$\Gamma(n + \tfrac12) = (n - \tfrac12)(n - \tfrac32) \cdots \tfrac12 \sqrt \pi = \frac{1 \cdot 3 \cdots (2n - 1)}{2^n} \sqrt \pi$。将分子和分母同乘以$2 \cdot 4 \cdots (2n) = 2^n n!$。
:::

::: solution exr:tech-which-converge
1. 它收敛，因为被积函数最多为 $x^{-3/2}$。由 $u = \sqrt{1 + x}$可知，该积分等于 $\int_{\sqrt 2}^\infty \frac{2 \, du}{u^2 - 1} = \ln \frac{\sqrt 2 + 1}{\sqrt 2 - 1} = 2 \ln(1 + \sqrt 2) \approx 1.7627$。
2. 它发散，因为被积函数在$(0, 1]$上至少为$\frac{1}{2x}$。
3. 经由$x = u^2$，积分变为$\int_0^\infty \frac{2 \, du}{1 + u^2} = \pi$。它收敛。
4. 原函数是$2 \sqrt x \ln x - 4 \sqrt x$，且$\sqrt x \ln x \to 0$由$x \to 0^+$通过@prop:elem-log-slow得到。积分收敛于$-4$。
5. 原函数是$-\frac{\ln x + 1}{x}$，在$\infty$处趋于0。积分收敛到1。
6. 在$0 < \sin x \le x$上，有$(0, \pi/2]$，因此$\frac{1}{\sin x} \ge \frac1x$，且积分在0处发散。
:::

::: solution exr:tech-tail-not-zero
1. 对于$n \ge 2$，设$f$为在$[n - n^{-2}, n + n^{-2}]$上的高为1的帐篷，其余部分设为$f = 0$。帐篷之间不重叠，因为$n^{-2} \le \frac14$。位于$n$处的帐篷面积为$n^{-2}$。因此，对每个$b$都有$\int_1^b f \le \sum_{n \ge 2} n^{-2} < 1$。积分函数单调递增且有界，所以它存在极限。
2. 设 $F(x) = \int_a^x f$，其极限为 $I$。对于 $x > a$，令 $m = \frac{a + x}{2}$。由于 $f$递减，故 $f \ge f(x)$在 $[m, x]$上成立，因此 $0 \le f(x) \cdot \frac{x - a}{2} \le F(x) - F(m)$。当 $x \to \infty$时，$F(x) - F(m) \to I - I = 0$，所以 $f(x) \le \frac{2}{x - a} (F(x) - F(m)) \to 0$。
3. 假设 $L > 0$。则 $f \ge \frac L2$在某个 $[x_0, \infty)$上成立，所以 $\int_{x_0}^b f \ge \frac L2 (b - x_0) \to \infty$，这是一矛盾。情形 $L < 0$与 $-f$相同。
:::

::: solution exr:tech-zeta-tails
1. $n$项之后的余项介于$\frac{1}{n + 1}$与$\frac1n$之间。因此你需要大约一百万项：$n = 10^6$给出的余项略低于$10^{-6}$，而$n < 10^6 - 1$给出的余项高于$10^{-6}$。
2. 将部分和加上尾项的界限。宽度为 $\frac1n - \frac{1}{n + 1} = \frac{1}{n (n + 1)} \approx 10^{-6}$ 对于 $n = 1000$。结合 $\sum_{k=1}^{1000} 1/k^2 \approx 1.6439346$ 得到 $1.6449336 \le \sum 1/k^2 \le 1.6449346$。
3. $n$项之后的尾数介于$\frac{1}{3 (n + 1)^3}$与$\frac{1}{3n^3}$之间。对于$n = 70$，上界约为$9.7 \times 10^{-7}$；对于$n = 68$，下界约为$1.01 \times 10^{-6}$。因此70项足够，而68项不够。
:::

::: solution exr:tech-harmonic-compute
1. @sec:tech-integral-test的表格接着以$\varepsilon_n \approx 5.0 \times 10^{-6}$表示$n = 10^5$，以$\varepsilon_n \approx 5.0 \times 10^{-7}$表示$n = 10^6$。每行中$n \varepsilon_n$接近$\frac12$。
2. 最小值$n$是12367。由于$e^{10 - \gamma} \approx 12366.97$，估计值$H_n \approx \ln n + \gamma$预测了它，且项$\frac{1}{2n}$太小，无法使其改变。
3. 使用 32 位浮点数时，从 $k = 1$ 开始的累加在 $2097151$ 项之后停止于 $15.403683$。此后，$1/k$ 小于 15.4 附近相邻浮点数间距的一半，因此每次相加都会舍入回相同的数值。从 $k = 10^7$ 开始向下累加的结果约为 $16.68603$，接近真实值 $H_{10^7} \approx 16.69531$。当先相加小项时，它们的和会达到浮点数能够表示的范围。
:::

::: solution exr:tech-gaussian-moments
1. 在$[0, b]$上，利用$f = x$和$g = -\frac12 e^{-x^2}$：$\int_0^b x^2 e^{-x^2} \, dx = -\tfrac12 b e^{-b^2} + \tfrac12 \int_0^b e^{-x^2} \, dx \to \frac{\sqrt \pi}{4}$。由对称性，整个积分是$\frac{\sqrt \pi}{2}$。
2. 在$[c, b]$上，@thm:substitution与$g(x) = x^2$相乘得$\int_c^b x^{2n} e^{-x^2} \, dx = \frac12 \int_c^b (x^2)^{n - 1/2} e^{-x^2} \, 2x \, dx = \frac12 \int_{c^2}^{b^2} t^{n - 1/2} e^{-t} \, dt$。设$c \to 0^+$和$b \to \infty$。
3. 代入$x = \sqrt 2 \, u$。积分变为$\frac{1}{\sqrt{2\pi}} \int 2u^2 e^{-u^2} \sqrt 2 \, du = \frac{2 \sqrt 2}{\sqrt{2\pi}} \cdot \frac{\sqrt \pi}{2} = 1$。
:::

::: solution exr:tech-limit-comparison
1. 取$x_0$满足$\lvert f/g - L \rvert < \frac L2$，其中$x \ge x_0$。然后在$[x_0, \infty)$上考虑$\frac L2 g \le f \le \frac{3L}{2} g \le 2L g$，@prop:improper-comparison同时给出正反两个方向。在$[a, x_0]$上，两个积分均为普通积分。
2. $\frac{1}{\sqrt{x^3 + 1}} \big/ x^{-3/2} \to 1$，所以第一个积分收敛。$\frac{x + 1}{x^2 + 5} \big/ \frac1x \to 1$，所以第二个积分发散。
3. $\sqrt{x + 1} - \sqrt x = \frac{1}{\sqrt{x + 1} + \sqrt x}$，所以被积函数除以$\frac12 x^{-3/2}$趋近于1。积分收敛。
:::

::: solution exr:tech-euler-constant
1. $d_k - d_{k+1} = \ln(k + 1) - \ln k - \frac{1}{k + 1} = \int_k^{k+1} \frac{dx}{x} - \frac{1}{k + 1}$。代入$t_k$的定义。由于$d_k \to \gamma$、$\varepsilon_n = d_n - \gamma = \sum_{k \ge n} (d_k - d_{k+1})$，且前面各项相消后得到$\frac{1}{2n}$。
2. 函数$1/x$在$(0, \infty)$上是凸函数，因为它的二阶导数$2/x^3$为正。所以其图像位于过$[k, k + 1]$的弦之下，这得到$t_k \ge 0$，且位于过$m = k + \frac12$的切线之上，这得到$\int_k^{k+1} \frac{dx}{x} \ge \frac1m$，因为切线的线性部分的积分等于0。于是$t_k \le \frac{2k + 1}{2k (k + 1)} - \frac{2}{2k + 1} = \frac{1}{2k (k + 1)(2k + 1)}$。
3. 右边是$\frac{2k + 1}{8 k^2 (k + 1)^2}$。不等式化为$4k (k + 1) \le (2k + 1)^2$，这是成立的。对$k \ge n$求和：右边逐项相消，剩下$\frac{1}{8n^2}$。
4. $\varepsilon_{10}$位于$0.05 - 0.00125$与$0.05$之间，因此$\gamma = d_{10} - \varepsilon_{10}$位于$0.57638$与$0.57763$之间。
:::

::: solution exr:tech-central-binomial
1. 由$n W_n = (n - 1) W_{n-2}$得$n W_n W_{n-1} = (n - 1) W_{n-1} W_{n-2}$。所以$n W_n W_{n-1}$是常数，等于$1 \cdot W_1 W_0 = \frac\pi2$。
2. $1 \cdot 3 \cdots (2n - 1) = \frac{(2n)!}{2^n n!}$ 和 $2 \cdot 4 \cdots (2n) = 2^n n!$。所以 $W_{2n} = \frac\pi2 \cdot \frac{(2n)!}{4^n (n!)^2}$。
3. 设 $b = \binom{2n}{n} 4^{-n}$。则 $W_{2n}^2 \ge W_{2n} W_{2n+1} = \frac{\pi}{2 (2n + 1)}$ 和 $W_{2n}^2 \le W_{2n} W_{2n-1} = \frac{\pi}{4n}$。由 $W_{2n} = \frac\pi2 b$ 可得 $\frac{1}{\pi (n + 1/2)} \le b^2 \le \frac{1}{\pi n}$。
4. $182570 \le 184756 \le 187079$.
:::

::: solution exr:tech-dirichlet-test
1. 由于$F(a) = 0$，$\int_a^b f g = F(b) g(b) - \int_a^b F g'$。第一项趋于0，因为$\lvert F(b) \rvert \le M$和$g(b) \to 0$。由于$g' \le 0$，$\lvert F g' \rvert \le -M g'$，和$\int_a^b (-M g') = M (g(a) - g(b)) \le M g(a)$。所以$\int_a^\infty F g'$绝对收敛，且$\int_a^\infty f g$收敛。
2. 取$f = \sin$，结合$\lvert F(x) \rvert = \lvert \cos 1 - \cos x \rvert \le 2$，以及$g(x) = x^{-p}$。
3. 对于$p > 1$，$\lvert \sin x \rvert x^{-p} \le x^{-p}$，因此绝对收敛。对于$0 < p \le 1$，$\lvert \sin x \rvert x^{-p} \ge \lvert \sin x \rvert / x$在$[1, \infty)$上，因此不收敛，由@exr:tech-sin-over-x可知。
:::

::: hint exr:tech-stirling-bounds
1. $r_n = s_n / \sqrt{2\pi}$，以及$\ln s_n = 1 - \sum_{k < n} a_k$，而$\ln \sqrt{2\pi} = 1 - \sum_{k \ge 1} a_k$。
2. 设$u = \frac{1}{2k + 1}$。则$1 + \frac1k = \frac{1 + u}{1 - u}$和$k + \frac12 = \frac{1}{2u}$。在$[0, 1)$上设$\varphi(u) = \ln \frac{1 + u}{1 - u} - 2u - \frac23 \cdot \frac{u^3}{1 - u^2}$。证明$\varphi(0) = 0$和$\varphi'(u) = -\frac43 \cdot \frac{u^4}{(1 - u^2)^2} \le 0$。推出$a_k \le \frac{u^2}{3 (1 - u^2)} = \frac{1}{12 k (k + 1)}$。
3. 把$\sum_{k \ge n} \frac{1}{k (k + 1)} = \frac1n$逐项相消。
4. 这两个值约为 $3.0363 \times 10^{64}$ 和 $3.0414 \times 10^{64}$。
:::
