---
title: 答案与解法
---

## 自我检测

::: answer chk:cont-function-limits
1. $|(5 - 3x) - (-7)| = 3|x - 4|$，所以$\delta = \varepsilon/3$成立，而$\varepsilon = 0.03$得出$\delta = 0.01$。
2. 左极限为$-1$，因为$|x|/x = -1$在$x < 0$时成立。右极限为$1$。两者不同，因此极限不存在（@prop:cont-two-sides）。
3. $\left|\dfrac{x}{x + 3} - 1\right| = \dfrac{3}{x + 3}$对于$x > -3$。当$x + 3 > 300$时，这小于$0.01$，所以$M = 297$成立。
:::

::: answer chk:cont-sequential
1. 沿$x_n = 1/n$的值为$1$，沿$y_n = -1/n$的值为$-1$。由@cor:cont-no-limit-test可知极限不存在。
2. 数列$3 + (-1)^n/n$趋于3，但从不等于3，所以$f(3 + (-1)^n/n) \to 9$。
3. 定义只考察满足$0 < |x - a|$的$x$，所以值$f(a)$不能参与。若没有$x_n \ne a$，准则会失败：对$f(x) = 0$，当$x \ne 0$且$f(0) = 1$时，在0处的极限是0，但常数列$x_n = 0$给出$f(x_n) = 1$。证明用$x_n \ne a$得到$0 < |x_n - a|$。
:::

::: answer chk:cont-limit-algebra
1. 当$x \ne -1$时，$\dfrac{x^2 + 3x + 2}{x + 1} = x + 2$，所以极限为1。第二个有分母，其极限为$2 \ne 0$，所以商法则给出$10/2 = 5$。
2. 除以$x^3$：$\dfrac{2 - 1/x^2}{5 + 4/x} \to \dfrac25$。除以$x^2$：$\dfrac{1/x + 1/x^2}{1 + 1/x^2} \to 0$。
3. 令$f(x) = g(x) = 1$（当$x \ge 0$时），$-1$（当$x < 0$时）。两者在0处都没有极限，但对所有$x$，$f(x) g(x) = 1$。
:::

::: answer chk:cont-continuity
1. $|x^2 - 9| = |x - 3|\,|x + 3|$，且$|x - 3| < 1$给出$|x + 3| < 7$。所以$\delta = \min(1, 0.1/7) = 1/70$成立。
2. 在每个$a$处，当$a^2 \ne 4$时，即$a \ne \pm 2$，由@prop:polynomials-continuous得出，这使用了@thm:continuity-algebra的商部分。在$\pm 2$处，该函数未定义。
3. 数列$x_n = -1/n$趋于0，且对所有$n$，$H(x_n) = 0$，但它不趋于$H(0) = 1$。
:::

::: answer chk:cont-discontinuities
1. 对于$f$，单侧极限是$-1$和$1$：跳跃大小为2。对于$x \ne 0$，$g(x) = |x|$，所以0处的极限是0，但$g(0) = 1$：这是可去间断点。
2. 在$[0, 2]$上，函数在$\tfrac12$、$1$和$\tfrac32$处不连续，每处均有1的跳跃。在端点2处，左极限为3，函数值为4，因此该点也不连续。
3. 不能。如果$a$处的极限存在，那么$f(a^-) = f(a^+)$成立。由于$f(a)$介于另两个极限值之间，它就等于该极限，因此$f$在$a$处连续。
:::

::: answer chk:cont-gallery
1. $T(0.75) = T(\tfrac34) = \tfrac14$。化为最简形式是$\tfrac69 = \tfrac23$，因此$T(\tfrac69) = \tfrac13$。$\sqrt2 - 1$是无理数，所以$T(\sqrt2 - 1) = 0$。
2. 不小于$\tfrac14$的值出现在满足$q \le 4$的分数处。在$0.7071$附近，其中最近的是$\tfrac23 \approx 0.6667$和$\tfrac34 = 0.75$，距离分别是$0.0404$和$0.0429$。所以$\delta = 0.04$成立。
3. 在0处，可以：$0 \le x^2 D(x) \le x^2$，而@prop:cont-squeeze给出极限$0 = 0^2 D(0)$。在1处，不可以：有理点$x_n \to 1$给出值$x_n^2 \to 1$，无理点给出0。
:::

## 练习题

::: solution exr:cont-linear-limits
$|(3x - 1) - 5| = 3|x - 2|$，所以对于$0 < |x - 2| < \delta = \varepsilon/3$，距离小于$\varepsilon$。对于$\varepsilon = 0.01$，$\delta = 0.0033$成立。同样地，$|(4 - 2x) - 6| = 2|x + 1|$，且$\delta = \varepsilon/2$成立，这等于$0.005$对于$\varepsilon = 0.01$。
:::

::: solution exr:cont-quadratic-limit
$|x^2 - 9| = |x - 3|\,|x + 3|$。若$|x - 3| < 1$，则$2 < x < 4$和$|x + 3| < 7$。已知$\varepsilon > 0$，取$\delta = \min(1, \varepsilon/7)$。当$0 < |x - 3| < \delta$时，得$|x^2 - 9| < 7\delta \le \varepsilon$。当$\varepsilon = 0.1$时，$\delta = 1/70 \approx 0.0143$。在$x = 3 + 1/70$处，$x^2 - 9 = 6/70 + 1/4900 \approx 0.0859$；在$x = 3 - 1/70$处，$9 - x^2 = 6/70 - 1/4900 \approx 0.0855$。两者都小于$0.1$。
:::

::: solution exr:cont-rational-limit
$\left|\dfrac{1}{x + 1} - \dfrac12\right| = \dfrac{|x - 1|}{2|x + 1|}$。若$|x - 1| < 1$，则$x + 1 > 1$，该式小于$|x - 1|/2$。所以$\delta = \min(1, 2\varepsilon)$成立。对于第二个极限，当$x \ne 2$时$\dfrac{x^2 - 4}{x - 2} = x + 2$，且$|(x + 2) - 4| = |x - 2|$，因此$\delta = \varepsilon$成立。
:::

::: solution exr:cont-one-sided-compute
1. 从左侧趋近为$-1$，从右侧趋近为$1$；极限不存在。
2. 在2处，从左侧趋近为$1$，从右侧趋近为$2$；极限不存在。在$2.5$处，函数在$(2, 3)$上恒为2，所以左右极限都是2，极限是2。
3. 对于$x > 0$函数是$x + 1$，对于$x < 0$它是$-(x + 1)$。单侧极限是$1$和$-1$；无极限。
4. 只有右极限有意义，其值为0，因为当$1 \le x < 1 + \varepsilon^2$时$\sqrt{x - 1} < \varepsilon$。由于定义域在1左侧没有点，@def:function-limit也给出$\lim_{x \to 1} \sqrt{x - 1} = 0$。
:::

::: solution exr:cont-infinity-compute
对于$x > 1$，$\left|\dfrac{3x + 2}{x - 1} - 3\right| = \dfrac{5}{x - 1}$，当$x > 1 + 5/\varepsilon$时它小于$\varepsilon$。所以$M = 1 + 5/\varepsilon$成立，$\varepsilon = 0.01$给出$M = 501$。其次，$\dfrac{x^2}{x^2 + 1} = \dfrac{1}{1 + 1/x^2} \to 1$。最后，当$x \to -\infty$时，$\dfrac{x^3 + 1}{2x^3 - x} = \dfrac{1 + 1/x^3}{2 - 1/x^2} \to \dfrac12$。
:::

::: solution exr:cont-classify-ex
1. 在每个整数$n$处，左极限为1，右极限为$0 = f(n)$：跳跃量为$-1$。其余各点连续。
2. 对于$x \ne 3$该函数是$x + 3$，在3处极限为6，但$f(3) = 0$：一个可去间断点。
3. 在1处，函数在两侧都无界，所以两侧极限都不存在：这是本性间断点。
4. 两段都是多项式，且在 1 处左右极限均为 1，等于 $f(1) = 1$。因此 $f$处处连续，无间断点。
:::

::: solution exr:cont-one-point
在0处，$|f(x) - f(0)| = |f(x)| \le |x|$，所以$\delta = \varepsilon$成立。设$a \ne 0$。由@thm:reals-rationals-dense和@ex:cont-sequential-no-limit，存在有理数$x_n \to a$和无理数$y_n \to a$。则$f(x_n) = x_n \to a$且$f(y_n) = 0$。由于$a \ne 0$，这两个极限至多有一个等于$f(a)$，而@cor:cont-sequential表明$f$在$a$处不连续。函数$(x - 1)(x - 2) D(x)$（$D$为狄利克雷函数）恰在1和2处连续，理由相同。
:::

::: solution exr:cont-sequential-infinity
假设$\lim_{x \to \infty} f(x) = L$，令$x_n \to \infty$。已知$\varepsilon$，从定义中取$M$。由于$x_n \to \infty$，存在$N$，使得当$n \ge N$时$x_n > M$，于是$|f(x_n) - L| < \varepsilon$。反之，假设极限不是$L$。那么对某个$\varepsilon > 0$，没有$M$成立，尤其$M = n$不成立。因此对每个$n$，定义域中都有点$x_n > n$满足$|f(x_n) - L| \ge \varepsilon$。于是$x_n \to \infty$，但$f(x_n)$不趋于$L$。这些点$x_n$就是这样选取的，每个$n$对应一个。
:::

::: solution exr:cont-max-min
对于数$u$和$v$，$\tfrac12(u + v + |u - v|)$较大，$\tfrac12(u + v - |u - v|)$较小。所以$\max(f, g) = \tfrac12\big(f + g + |f - g|\big)$。函数$f - g$在$a$处连续，由@thm:continuity-algebra，$|f - g|$由@thm:composition-continuous和@ex:cont-sqrt，以及和由@thm:continuity-algebra再次得出。同样的结论也适用于$\min(f, g) = \tfrac12\big(f + g - |f - g|\big)$。
:::

::: solution exr:cont-cancellation
1. 第一个公式对$k = 6$到$11$在6位上与$\tfrac12$一致；对于更小的$k$，精确值本身就与$\tfrac12$有差别（在$k = 1$处为$0.48809$）。在$k = 12$处它给出$0.500044$，在$k = 15$处给出$0.444$，对$k \ge 16$给出0。
2. 数字$1 + 10^{-k}$舍入到最近的`float64`数时，误差可达约$10^{-16}$。于是差值$\sqrt{1 + x} - 1 \approx x/2$的绝对误差约为$10^{-16}$，相对误差约为$10^{-16}/x$。对$x = 10^{-12}$，这等于$10^{-4}$。对$x = 10^{-16}$，和$1 + x$舍入为1，差值为0。
3. 对$x \ne 0$，两个公式相等（@ex:cont-limit-algebra），第二个公式趋于$1/(1 + 1) = \tfrac12$，因为由@ex:cont-sqrt和@thm:composition-continuous可得$\sqrt{1 + x} \to 1$。第二个公式只把两个正数相加再相除，所以每一步的相对误差都很小，对每个$k$都能给出$0.5$的完整精度。
:::

::: solution exr:cont-lipschitz
已知$\varepsilon > 0$，取$\delta = \varepsilon/K$（若$K = 0$，则$\delta$可任取）。当$|x - a| < \delta$时，$|f(x) - f(a)| \le K|x - a| < \varepsilon$。$\delta$与$a$无关。对$|x|$，由$\big||x| - |y|\big| \le |x - y|$得$K = 1$。对$\sqrt{x^2 + 1}$，
$$ \left|\sqrt{x^2 + 1} - \sqrt{y^2 + 1}\right| = \frac{|x - y|\,|x + y|}{\sqrt{x^2 + 1} + \sqrt{y^2 + 1}} \le |x - y| , $$
因为$|x + y| \le |x| + |y|$小于底边。所以$K = 1$。对$1/x$在$[1, \infty)$上，$|1/x - 1/y| = |x - y|/(xy) \le |x - y|$，所以$K = 1$。
:::

::: solution exr:cont-limit-composition
设$\varepsilon > 0$。由$f$在$b$处连续，存在$\eta > 0$，使得当$|y - b| < \eta$时$|f(y) - f(b)| < \varepsilon$。由$g$的极限，存在$\delta > 0$，使得当$0 < |x - a| < \delta$时$|g(x) - b| < \eta$。对这样的$x$，$|f(g(x)) - f(b)| < \varepsilon$。这也包括$g(x) = b$的点，因为$b$处连续包括$y = b$。所以$\lim_{x \to 0} \sqrt{4 + x^2} = \sqrt4 = 2$，而$\dfrac{9x + 1}{x + 2} \to 9$给出极限$\sqrt9 = 3$。在@pit:cont-limit-of-composition中，外层函数在0处不连续，所以结论不适用。
:::

::: hint exr:cont-monotone-jumps
第1部分，取点$t_0 = a < c_1 < t_1 < c_2 < \dots < c_k < t_k = b$。由@prop:cont-monotone-one-sided，$j_i \le f(t_i) - f(t_{i-1})$，求和相消。第2部分，若有更多跳跃大于$1/n$，第1部分对它们就会不成立。第3部分，$(a, b)$中的间断点是$n$上有限集的并集，因此可以列出。开区间是可数个闭区间的并集$[a_k, b_k]$。
:::

::: hint exr:cont-additive
第1部分，取$x = y = 0$，再取$y = -x$，然后对$n$归纳。第2部分，写出$c = f(1) = f(q \cdot \tfrac1q) = q f(\tfrac1q)$。第3部分，取有理数$r_n \to x$。则$f(r_n) = c r_n \to cx$，由@cor:cont-sequential也得$f(r_n) \to f(x)$。
:::

::: hint exr:cont-jumps-at-rationals
级数的部分和至多为$\sum 2^{-n} = 1$，因此由第四章可知其收敛。对于$x < y$，$f(y) - f(x)$是$2^{-n}$在$n$上的和，其中$x \le r_n < y$。固定$N$。在点$c$附近存在一个区间，该区间内除了可能包含$c$本身外，不包含$r_1, \dots, r_N$。在此区间上，其余$n$的和至多为$\sum_{n > N} 2^{-n} = 2^{-N}$。
:::

::: hint exr:cont-doubling
反复使用公式$n$次，得$f(x) = f(x/2^n)$，并令$n \to \infty$，用@cor:cont-sequential。没有连续性结论不成立：令$x = 2^k$时$f(x) = 1$（$k$为整数），其他情况$f(x) = 0$。
:::

::: hint exr:cont-thomae-volterra
第3部分中，每个$G_n$包含所有有理数，第2部分表明它在每个有理数周围都含一个开区间。在$I_{n-1}$中构造$I_n$：$I_{n-1}$的内部含一个有理数，所以在$G_n$内含一个开区间，其中又含一个避开$r_n$的闭区间。落在所有$I_n$中的点对每个$n$都满足要求，所以$f$在该点连续；但它不是任何$r_n$，因此是无理数。
:::
