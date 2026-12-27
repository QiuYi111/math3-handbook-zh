---
title: 答案与解法
---

## 自我检测

::: answer chk:mvt-fermat
1. $f'(x) = 3x^2 - 3$，临界点为$(0, 2)$中的 1。三个值为$f(0) = 0$、$f(1) = -2$和$f(2) = 2$。最大值是 2，在 2 处取到；最小值是$-2$，在 1 处取到。
2. $f'(x) = 4x^3 - 4x = 4x(x - 1)(x + 1)$，临界点为$-1$、0 和 1。由于$f(x) + 1 = (x^2 - 1)^2 \ge 0$，函数在$-1$和 1 处取得最小值，而且是全局最小值，其值为$-1$。对于$|x| < \sqrt2$，有$f(x) = x^2(x^2 - 2) \le 0 = f(0)$，所以 0 是局部最大值。
3. 费马法则要求定义域中有一个包含$c$的开区间，而 1 是$[0, 1]$的端点。证明用到了$c$两侧的点。
:::

::: answer chk:mvt-rolle
1. 这个多项式既连续又可导，且$f(0) = 0 = f(2)$。于是$f'(x) = 2x - 2$仅在$c = 1$处为 0。
2. 设 $f(x) = x^3 + 2x + 1$。则 $f(-1) = -2 < 0 < 1 = f(0)$，所以 @thm:intermediate-value在 $(-1, 0)$内有一个根。由于 $f'(x) = 3x^2 + 2 > 0$，罗尔定理表明根至多有一个。
3. 对于$x \ne 0$，$f'(x) = -\tfrac23 x^{-1/3} \ne 0$。在 0 处，商为$-h^{2/3}/h = -h^{-1/3}$，它无界，所以$f'(0)$不存在。因此不存在$c$；不成立的假设是函数在$(-1, 1)$上可导。
:::

::: answer chk:mvt-mean-value
1. 弦的斜率是 $(27 - 0)/3 = 9$，而 $3c^2 = 9$得 $c = \sqrt3$，在 $(0, 3)$中仅有唯一解。
2. 对于$x > 0$，对$\sqrt{1 + t}$在$[0, x]$上应用该定理，得$\sqrt{1 + x} - 1 = x/\big(2\sqrt{1 + c}\big)$，其中$0 < c < x$。由于$\sqrt{1 + c} > 1$，这小于$x/2$。
3. 设$f(t)$为行驶$t$小时后在$[0, \tfrac76]$上的距离（单位：千米）。平均速度为$100/\tfrac76 = \tfrac{600}7 > 85.7$。由中值定理，在某个时刻$c$处，$f'(c) = \tfrac{600}7$。
:::

::: answer chk:mvt-consequences
1. 导数$3x^2 + 1$为正，因此由@prop:derivative-sign-monotone可知该函数严格递增。
2. $f'(x) = 3x^2 - 12 = 3(x - 2)(x + 2)$。函数在$(-\infty, -2]$和$[2, \infty)$上递增，在$[-2, 2]$上递减。它有极大值$f(-2) = 16$和极小值$f(2) = -16$。
3. $(x^2 + x)' = 2x + 1$，所以由@cor:mvt-same-derivative$f(x) = x^2 + x + C$，且$f(0) = 3$得$f(x) = x^2 + x + 3$。
:::

::: answer chk:mvt-darboux
1. 不能。在$[-1, 1]$上，我们会有$f'(-1) = 0$和$f'(1) = 1$，由@prop:darboux可知，值$\tfrac12$会在它们之间取得。但实际上并非如此。
2. 对于$x > 0$，有$f'(x) = 3x^2$；对于$x < 0$，有$f'(x) = -3x^2$。当$x \to 0$时，两者都趋于 0，且$f$在 0 处连续。由@prop:mvt-derivative-limit分别从两侧可得$f'(0) = 0$。
3. 数 0 严格位于$f'(0) = -1$和$f'(2) = 3$之间。对$[0, 2]$应用@prop:darboux。
:::

::: answer chk:mvt-lhopital
1. 导数之比为$\tfrac13 (1 + x)^{-2/3}$，它趋于$\tfrac13$。
2. 导数之比为$4x^3/(3x^2)$，它趋于$\tfrac{32}{12} = \tfrac83$。
3. 令$f(x) = (1 + x)^{1/2} - 1 - x/2 + x^2/8$，$g(x) = x^3$。则$f'(x) = \tfrac12 (1 + x)^{-1/2} - \tfrac12 + \tfrac x4$，$f''(x) = -\tfrac14 (1 + x)^{-3/2} + \tfrac14$，$f'''(x) = \tfrac38 (1 + x)^{-5/2}$。函数$f$，$f'$，$f''$当x趋于0时都趋于0，而且对$x \ne 0$，$g' = 3x^2$，$g'' = 6x$都不为0。最后一个商$f'''/g''' = \tfrac38 (1 + x)^{-5/2}/6$趋于$\tfrac1{16}$，第一个商也趋于这个值。
:::

::: answer chk:mvt-convex
1. 是的。二阶导数为$12x^2 \ge 0$，所以由@prop:convex-second-derivative可知该函数是凸函数。
2. 二阶导数是 $6x$。所以 $x^3 - 3x$在 $(0, \infty)$上是凸的，在 $(-\infty, 0)$上是凹的。
3. 对$x^2$用权$\tfrac13$的詹森不等式，得$\big((a + b + c)/3\big)^2 \le (a^2 + b^2 + c^2)/3$。两边乘 9。
:::

::: answer chk:mvt-sketch
1. $f'(x) = 4x^3 - 12x^2 = 4x^2(x - 3)$。对于$x \le 3$，它为$\le 0$；对于$x > 3$，它为$> 0$。所以$f$在$(-\infty, 3]$上递减，在$[3, \infty)$上递增，最小值为$f(3) = -27$。接下来，$f''(x) = 12x^2 - 24x = 12x(x - 2)$。所以$f$在$(-\infty, 0]$和$[2, \infty)$上为凸，在$[0, 2]$上为凹，拐点为 0 和 2，且$f(0) = 0$，$f(2) = -16$。当$x \to \pm\infty$时，$f(x) \to \infty$。
2. 不能。由于$f(x) = x^3(x - 4)$，对于$x < 0$，有$f(x) > 0$；对于$0 < x < 4$，有$f(x) < 0$。点 0 是拐点，切线水平。
:::

## 练习题

::: solution exr:mvt-extrema-practice
1. $f'(x) = 3x^2 - 12x + 9 = 3(x - 1)(x - 3)$。各值为$f(0) = 0$、$f(1) = 4$、$f(3) = 0$和$f(4) = 4$。最大值是 4，在 1 和 4 处取得；最小值是 0，在 0 和 3 处取得。
2. $f'(x) = 1 - 4/x^2$，它在 2 处为 0。各值为$f(1) = 5$、$f(2) = 4$和$f(4) = 5$。最大值是 5，在 1 和 4 处取得；最小值是 4，在 2 处取得。
3. 在$(-1, 1)$上，$f'(x) = \sqrt{1 - x^2} - x^2/\sqrt{1 - x^2} = (1 - 2x^2)/\sqrt{1 - x^2}$，它在$\pm 1/\sqrt2$处为 0。各值为$f(\pm 1/\sqrt2) = \pm\tfrac12$和$f(\pm 1) = 0$。最大值是$\tfrac12$，在$1/\sqrt2$处取得；最小值是$-\tfrac12$，在$-1/\sqrt2$处取得。
:::

::: solution exr:mvt-rolle-practice
1. $f(1) = 0 = f(3)$ 和 $f'(x) = 2x - 4$，所以 $c = 2$。
2. 弦的斜率为$(6 - 0)/2 = 3$，而$3c^2 - 1 = 3$得出$c = 2/\sqrt3 \approx 1.155$。
3. 弦的斜率为$(\tfrac13 - 1)/2 = -\tfrac13$，由$-1/c^2 = -\tfrac13$得$c = \sqrt3$。
4. 弦的斜率为$(2 - 1)/3 = \tfrac13$，但$f'$是$-1$或$1$。不存在$c$。该定理不适用，因为$|x|$在$0 \in (-1, 2)$处不可导。
:::

::: solution exr:mvt-bounds
1. 在$[1, \infty)$上，导数$1/(2\sqrt x)$至多为$\tfrac12$。取$M = \tfrac12$应用@prop:mvt-lipschitz。
2. 对$\sqrt[3]{x}$在$[27, 28]$上应用中值定理，得$\sqrt[3]{28} - 3 = \tfrac13 c^{-2/3}$，其中$27 < c < 28$。这里$9 = 27^{2/3} < c^{2/3} < 28^{2/3} < 64^{2/3} = 16$。因此$\tfrac1{48} < \tfrac13 c^{-2/3} < \tfrac1{27}$。
3. 对于$x \ne y$，存在一个$c$介于它们之间，满足$|\sin x - \sin y| = |\cos c|\,|x - y| \le |x - y|$。
:::

::: solution exr:mvt-monotone-practice
1. $f'(x) = 3x^2 - 6x - 9 = 3(x - 3)(x + 1)$。函数在$(-\infty, -1]$和$[3, \infty)$上递增，在$[-1, 3]$上递减，有极大值$f(-1) = 6$和极小值$f(3) = -26$。
2. $f'(x) = 4x^3 - 16x = 4x(x - 2)(x + 2)$。函数在$(-\infty, -2]$和$[0, 2]$上递减，在$[-2, 0]$和$[2, \infty)$上递增。它有极小值$f(\pm 2) = -16$和极大值$f(0) = 0$。
3. $f'(x) = (4 - x^2)/(x^2 + 4)^2$。函数在$(-\infty, -2]$和$[2, \infty)$上递减，在$[-2, 2]$上递增，有极小值$f(-2) = -\tfrac14$和极大值$f(2) = \tfrac14$。
4. 导数$5x^4 + 3x^2 + 1 \ge 1$为正，所以可用@prop:derivative-sign-monotone。
:::

::: solution exr:mvt-lhopital-practice
1. 该法则给出$(3x^2 - 3)/(2x - 2)$，仍是$0/0$型，再用一次得$6x/2 \to 3$。所以极限是 3。作为检验，商为$(x - 1)^2(x + 2)/(x - 1)^2 = x + 2$。
2. 导数之比为$\tfrac12 (1 + x)^{-1/2} + \tfrac12 (1 - x)^{-1/2}$，它趋于 1。
3. 导数之比为$\tfrac13 x^{-2/3}$，它趋于$\tfrac13 \cdot \tfrac14 = \tfrac1{12}$。
4. 导数之比为$3\cos 3x/(5\cos 5x)$，它趋于$\tfrac35$。
:::

::: solution exr:mvt-poly-roots
1. 对于$n = 0$，多项式是非零常数，没有根。假设命题对$n$成立，设$p$的次数为$n + 1$。假设$p$有$n + 2$个根$r_0 < r_1 < \dots < r_{n+1}$。对每个$[r_{i-1}, r_i]$应用@thm:rolle，导数$p'$在$n + 1$个开区间$(r_{i-1}, r_i)$中各有一个根，且这些根互不相同。但$p'$的次数为$n$，当$a$是$p$的首项系数时，其首项系数为$(n + 1)a \ne 0$。这与对$n$的命题矛盾。
2. 设$f(x) = x^4 + 4x + c$。则$f'(x) = 4x^3 + 4 = 4(x + 1)(x^2 - x + 1)$，且$x^2 - x + 1 = (x - \tfrac12)^2 + \tfrac34 > 0$。所以$f'$有唯一的根$-1$。若$f$有三个根，由罗尔定理，$f'$就有两个根。
:::

::: solution exr:mvt-exp-unique
1. 函数$f$连续，所以由@thm:extreme-value可知，$|f|$在$[0, \tfrac12]$上有最大值$M$。对于$0 < x \le \tfrac12$，中值定理给出一个$\xi \in (0, x)$，使$f(x) = f(x) - f(0) = f'(\xi) x = f(\xi) x$。因此$|f(x)| \le M \cdot \tfrac12$。取左侧的最大值，得$M \le M/2$，所以$M = 0$。
2. 假设$f = 0$在$[0, k/2]$上成立。在$[k/2, (k + 1)/2]$上，用$f(k/2) = 0$代替$f(0) = 0$做同样的论证，可得该处$f = 0$。由归纳法，在$[0, \infty)$上$f = 0$。在$[-\tfrac12, 0]$上，同样用定理得$|f(x)| = |f(\xi)|\,|x| \le M/2$，再向左归纳，在$(-\infty, 0]$上得$f = 0$。
3. 若$f' = f$且$g' = g$，又有$f(0) = g(0)$，则$h = f - g$满足$h' = h$和$h(0) = 0$。由第 2 部分，$h = 0$。
:::

::: solution exr:mvt-inequalities
1. 设$g(x) = 1 + \tfrac x2 - \sqrt{1 + x}$。则$g(0) = 0$和$g'(x) = \tfrac12 - \tfrac1{2\sqrt{1 + x}} \ge 0$对$x \ge 0$成立，所以$g \ge 0$在$[0, \infty)$上成立。设$h(x) = \sqrt{1 + x} - 1 - \tfrac x2 + \tfrac{x^2}8$。则$h(0) = 0$，$h'(x) = \tfrac1{2\sqrt{1 + x}} - \tfrac12 + \tfrac x4$且$h'(0) = 0$，$h''(x) = \tfrac14 - \tfrac14 (1 + x)^{-3/2} \ge 0$对$x \ge 0$成立。所以$h'$递增，且$h' \ge 0$；然后$h$递增，且$h \ge 0$。
2. 对$\sqrt x$在$[a, b]$上应用中值定理，得$\sqrt b - \sqrt a = (b - a)/(2\sqrt c)$，其中$a < c < b$，且$\sqrt a < \sqrt c < \sqrt b$。
3. 设$g(x) = (1 + x)^r - 1 - rx$在$(-1, \infty)$上。由@cor:der-rational-power和链式法则，$g'(x) = r\big((1 + x)^{r - 1} - 1\big)$。当$r = 1$时，$g = 0$。当$r > 1$时，函数$t^{r - 1}$在$(0, \infty)$上的导数为$(r - 1)t^{r - 2} > 0$，所以它严格递增，在 1 处取值为 1。因此$g' < 0$在$(-1, 0)$上成立，$g' > 0$在$(0, \infty)$上成立，且$g(x) \ge g(0) = 0$。
:::

::: solution exr:mvt-cauchy-practice
1. 该定理要求$(8 - 1) \cdot 2c = (4 - 1) \cdot 3c^2$，即$14c = 9c^2$，所以$c = \tfrac{14}9 \approx 1.556$。
2. 对于$f$，由$3c_1^2 = 7$得$c_1 = \sqrt{7/3} \approx 1.528$。对于$g$，由$2c_2 = 3$得$c_2 = 1.5$。用$f(2) - f(1) = f'(c_1)$除$g(2) - g(1) = g'(c_2)$得$\tfrac73 = 3c_1^2/(2c_2)$。两点不同，再结合$c_1 = c_2 = c$，方程$3c/2 = \tfrac73$给出第 1 部分的点$\tfrac{14}9$，而两个定理分别应用都得不到这个点。
:::

::: solution exr:mvt-convex-practice
1. $(x^4 - 6x^2)'' = 12x^2 - 12 = 12(x - 1)(x + 1)$。函数在$(-\infty, -1]$和$[1, \infty)$上为凸，在$[-1, 1]$上为凹，拐点为$\pm 1$。对于$f(x) = 1/(1 + x^2)$，$f'(x) = -2x(1 + x^2)^{-2}$，且
$$ f''(x) = \frac{-2(1 + x^2) + 8x^2}{(1 + x^2)^3} = \frac{6x^2 - 2}{(1 + x^2)^3} . $$
所以$f$在$|x| \ge 1/\sqrt3$上为凸，在$[-1/\sqrt3, 1/\sqrt3]$上为凹，拐点为$\pm 1/\sqrt3$。
2. 将不等式@eq:mvt-convex对于$f$和对于$g$相加，得到对于$f + g$的不等式。设$m = \max(f, g)$和$z = tx + (1 - t)y$。则$f(z) \le t f(x) + (1 - t) f(y) \le t m(x) + (1 - t) m(y)$，且对$g(z)$同样成立。所以$m(z) \le t m(x) + (1 - t) m(y)$。
3. 设 $f(x) \ge f(c)$ 对于 $|x - c| < \delta$，且设 $y \in I$。对于一个小的 $t \in (0, 1)$，点 $z = (1 - t)c + t y$ 满足 $|z - c| < \delta$。则 $f(c) \le f(z) \le (1 - t) f(c) + t f(y)$，所以 $t f(c) \le t f(y)$，且 $f(c) \le f(y)$。
:::

::: solution exr:mvt-cancellation
1. 在 Python 中，`math.sqrt`的$q(10^{-k})$对于$k = 1, \dots, 10$的值大约是$-0.119115$、$-0.124379$、$-0.124938$、$-0.124994$、$-0.1249997$、$-0.124941$、$-0.119205$、$-0.303874$、$41.37$和$413.70$。这些值趋近于$-0.125$直到$k = 5$，然后远离它。
2. 计算出的$\sqrt{1 + x}$绝对误差约为$10^{-16}$。将近似相等的两个数$\sqrt{1 + x}$和$1 + x/2$相减会保留这个误差，再除以$x^2 = 10^{-2k}$会使误差乘以$10^{2k}$。因此，$q$中的误差约为$10^{2k - 16}$：对$k = 6$约为$10^{-4}$，对$k = 7$约为$10^{-2}$，对$k = 8$为1，对$k = 9$为100，如观察所示。
3. 设 $s = \sqrt{1 + x}$，所以 $s - 1 = x/(s + 1)$。然后
$$ s - 1 - \frac x2 = \frac{x}{s + 1} - \frac x2 = \frac{x(1 - s)}{2(s + 1)} = -\frac{x^2}{2(s + 1)^2} . $$
除以$x^2$。新公式避免了近似相等的数相减。对$k = 1$和$k = 10$，它分别给出$-0.11911518298484527$和$-0.12499999999375$，精确到所示的所有数字。
:::

::: hint exr:mvt-positive-at-point
1. 在0处的商是$1 + 2h\sin(1/h)$，且$|2h\sin(1/h)| \le 2|h|$。
2. 对$x \ne 0$，有$f'(x) = 1 + 4x\sin(1/x) - 2\cos(1/x)$。在$x_n = 1/(2\pi n)$处，这个值是$1 - 2 = -1$。函数$f'$在$x_n \ne 0$附近连续，所以在$x_n$附近的区间上有$f' < 0$，而在这个区间上$f$递减。并且$x_n \to 0$。
:::

::: hint exr:mvt-darboux-monotone
1. 若$f'(x) < 0 < f'(y)$对$I$中的两点成立，则@prop:darboux说明$f'$在两点之间有根。因此$f'$在$I$上同号；然后使用@prop:derivative-sign-monotone。
2. 若$f'$取这两个值，则@prop:darboux说明存在一点使$f' = \tfrac12$。因此$f' = 0$在$I$上或$f' = 1$在$I$上。然后使用@cor:mvt-same-derivative。
:::

::: hint exr:mvt-jensen-amgm
1. 因为$\ln'' (x) = -1/x^2 < 0$，由@prop:convex-second-derivative知函数$-\ln$是凸函数，因此$\ln$是凹函数。对$-\ln$应用权重为$1/n$的詹森不等式，得到$\ln\big(\tfrac1n \sum x_i\big) \ge \tfrac1n \sum \ln x_i = \ln \sqrt[n]{x_1 \cdots x_n}$。因为$\ln$严格递增，所以结论成立。
2. 因为$(-\ln)'$严格递增，@prop:convex-second-derivative的证明在@lem:mvt-three-chords中得到严格不等式。所以@eq:mvt-convex对$-\ln$在$x \ne y$和$0 < t < 1$时是严格的。用这个严格形式，按@prop:jensen-finite的归纳法做。
:::

::: hint exr:mvt-lhopital-infinity
1. 设$\varepsilon > 0$，取$y$接近$a$，且当$a < t < y$时成立$|f'(t)/g'(t) - L| < \varepsilon$。对$a < x < y$，柯西定理在$[x, y]$上给出一点$c$，使得$\big(f(x) - f(y)\big)/\big(g(x) - g(y)\big) = f'(c)/g'(c)$。写成
$$ \frac{f(x)}{g(x)} = \frac{f(x) - f(y)}{g(x) - g(y)} \Big(1 - \frac{g(y)}{g(x)}\Big) + \frac{f(y)}{g(x)} , $$
并设$x \to a^+$，其中$y$固定。则$g(y)/g(x) \to 0$且$f(y)/g(x) \to 0$。
2. 写成$x^r \ln x = \ln x / x^{-r}$。导数的商是$(1/x)/(-r x^{-r-1}) = -x^r/r$，它趋于0。
:::

::: hint exr:mvt-contraction
1. 若$f(u) = u$且$f(v) = v$，则由@prop:mvt-lipschitz得$|u - v| = |f(u) - f(v)| \le q|u - v|$，所以$u = v$。
2. $|x_{n+1} - x_n| = |f(x_n) - f(x_{n-1})| \le q|x_n - x_{n-1}|$。然后用@prop:cpl-geometric-steps和@thm:cauchy-criterion。对于极限$p$，$f$的连续性给出$f(p) = \lim f(x_n) = \lim x_{n+1} = p$。
3. $|f'(x)| = 2|x|/(2 + x^2)^2$，且$(2 + x^2)^2 \ge 4(1 + x^2) \ge 8|x|$，所以$q = \tfrac14$可行。迭代值为$x_1 = 0.5$，$x_2 = 0.4444$，$x_3 = 0.4551$，$x_4 = 0.4531$。不动点是$x^3 + 2x - 1$的根$0.45340$。
:::

::: hint exr:mvt-convex-continuous
1. 对$c < x' < x$，由@lem:mvt-three-chords得$s(c, x') \le s(c, x)$。对$w < c < x$，它给出$s(w, c) \le s(c, x)$。单调的有界函数有单侧极限，如@prop:cont-monotone-one-sided中所述。左导数是递增斜率$s(w, c)$当$w \to c^-$时的极限，而其中每个斜率都不超过任意一个$s(c, x)$。
2. 若在$c$处左右导数均存在，则$f(c + h) - f(c)$在小的$h$下是$h$倍有界商，因此趋于0。
3. 当$0 \le x < 1$时$f(x) = 0$，且当$f(1) = 1$时。
:::

::: hint exr:mvt-landau
1. 由@prop:convex-second-derivative，对所有$x$和$c$有$f(x) \ge f(c) + f'(c)(x - c)$。若$f'(c) \ne 0$，则右边没有上界。
2. 这里$\varphi(0) = \psi(0) = 0$，且$\psi'(t) = 2t \ne 0$在$(0, 2h)$上。柯西定理给出一个$s \in (0, 2h)$，满足$\varphi(2h)/(4h^2) = \big(f'(x + s) - f'(x)\big)/(2s)$；而$f'$在$[x, x + s]$上的中值定理把右边化为$f''(\xi)/2$。
3. 由第2部分，$2h|f'(x)| \le |f(x + 2h)| + |f(x)| + 2h^2 M_2 \le 2M_0 + 2h^2 M_2$。若$M_2 > 0$，取$h = \sqrt{M_0/M_2}$。若$M_2 = 0$，令$h \to \infty$。
:::
