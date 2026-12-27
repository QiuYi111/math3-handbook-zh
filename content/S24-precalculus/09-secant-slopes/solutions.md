---
title: 答案与解法
---

## 自我检测

::: answer chk:sec-average-rate
1. 1到3之间：$\frac{27 - 1}{2} = 13$。$-1$到1之间：$\frac{1 - (-1)}{2} = 1$。
2. 这些点是 $(1, 1)$ 和 $\left(4, \frac14\right)$，所以斜率是 $\frac{1/4 - 1}{3} = -\frac14$。这条直线是 $y = 1 - \frac14(x - 1)$，即 $y = \frac{5 - x}{4}$。
3. $\frac{30\,000 - 24\,000}{2020 - 2005} = \frac{6000}{15} = 400$ 人每年。
4. $\frac{(a + h)^2 - a^2}{h} = \frac{2ah + h^2}{h} = 2a + h$.
:::

::: answer chk:sec-shrinking
1. 割线斜率是$6 + h$：表格给出$6.1$、$5.9$、$6.01$和$5.99$，这些值提示斜率为 6。当步骤$h_n \to 0$时，$6 + h_n \to 6$，因此斜率是$6 = 2 \cdot 3$。
2. $\frac{5(2 + h)^2 - 20}{h} = \frac{20h + 5h^2}{h} = 20 + 5h$，趋近于20。石头以每秒20米的速度下落。
3. 斜率是 $-4$，切线是 $y = 4 - 4(x + 2)$，即 $y = -4x - 4$。
4. 在$(2, 0)$处，割线斜率为$\frac{|h|}{h} = \pm 1$，与$|x|$在 0 处的情形一样，所以没有斜率。在$(5, 3)$处，当$|h| < 3$时，数$5 + h - 2$为正，并且所有割线斜率都是 1。斜率为 1。
:::

::: answer chk:sec-powers
1. $x^5$的斜率是$5a^4$：在$a = -1$处为 5，在$a = 2$处为 80。
2. 斜率是$3a^2 - 4a$，在$a = 2$处等于4。点是$(2, 4)$，切线是$y = 4 + 4(x - 2) = 4x - 4$。
3. $-\frac{1}{2^2} = -\frac14$，以及$\frac{1}{2\sqrt9} = \frac16$。
4. 斜率是$3a^2 - 12$，在$a = \pm 2$处为0。在$(2, -16)$和$(-2, 16)$处切线水平。
:::

::: answer chk:sec-exp-sin
1. $e^2 \approx 7.389$，以及$e^{\ln 5} = 5$。
2. $\ln 3 \approx 1.099$。对于底$\frac12$，斜率为$\ln\frac12 = -\ln 2 \approx -0.693$：图像下降。
3. $\sin$ 在 $\pi$ 处的斜率为 $\cos\pi = -1$，因此切线为 $y = -(x - \pi) = \pi - x$。$\cos$ 在 $\frac{\pi}{2}$ 处的斜率为 $-\sin\frac{\pi}{2} = -1$，因此切线为 $y = \frac{\pi}{2} - x$。
4. 当$\sin a = 1$时斜率为$-\sin a = -1$，即只在$a = \frac{\pi}{2}$处，该点为$\left(\frac{\pi}{2}, 0\right)$。
:::

::: answer chk:sec-slope-function
1. $20x^4 - 2x$; $3e^x - \sin x$; $(\ln 10)\, 10^x \approx 2.303 \cdot 10^x$.
2. 斜率函数在 2 的左侧为正，在$x = 2$处穿过 0，在 2 的右侧为负。
3. 斜率函数是$3x^2 - 12 = 3(x - 2)(x + 2)$。它在$x < -2$时为正，在$-2$与 2 之间为负，在$x > 2$时为正。因此在$(-2, 16)$处有峰值，在$(2, -16)$处有谷值。
4. 对每个$x$都有$x^4 \ge 0 = f(0)$，所以原点是谷值。
:::

## 习题

::: solution exr:sec-rates
(a) $f(0) = 0$ 和 $f(2) = -4$ 得到 $\frac{-4}{2} = -2$。$f(1) = -3$ 和 $f(4) = 0$ 得到 $\frac{3}{3} = 1$。 (b) $\frac{3 - 1}{8} = \frac14$。 (c) $\frac{1 - 0}{\pi/2} = \frac{2}{\pi} \approx 0.637$。
:::

::: solution exr:sec-units
第一段是 6 公里，用$\frac16$小时，所以速度为 36 公里/小时。第二段是 15 公里，用$\frac14$小时，所以速度为 60 公里/小时。第三段是 9 公里，用$\frac14$小时，所以速度为 36 公里/小时。全程是 30 公里，用$\frac23$小时，所以速度为 45 公里/小时。
:::

::: solution exr:sec-cube-table
$(1 + h)^3 - 1 = 3h + 3h^2 + h^3$，除以$h$得$3 + 3h + h^2$。表格给出了$3.31$和$2.71$对应$h = \pm 0.1$，以及$3.0301$和$2.9701$对应$h = \pm 0.01$。在步骤$h_n \to 0$中，斜率趋近于3。
:::

::: solution exr:sec-polys
斜率是 $6a^2 - 5$：$-5$在0处，$1$在1处，$19$在2处。由于 $f(1) = -2$，在 $x = 1$ 处的切线是 $y = -2 + (x - 1) = x - 3$。
:::

::: solution exr:sec-train
前60公里用时$\frac{60}{80} = 0.75$小时，接下来的60公里用时$0.5$小时。平均速度为$\frac{120}{1.25} = 96$千米/小时。列车在低速段花费的时间更多，因此低速部分的贡献更大，正如@pit:sec-average-of-rates所示。
:::

::: solution exr:sec-reciprocal-square
$$ \frac{1}{h}\left(\frac{1}{(a + h)^2} - \frac{1}{a^2}\right) = \frac{a^2 - (a + h)^2}{h\,a^2 (a + h)^2} = -\frac{2a + h}{a^2 (a + h)^2}. $$
当步骤$h_n \to 0$时，分子趋于$2a$，分母趋于$a^4 \ne 0$，所以斜率是$-\frac{2a}{a^4} = -\frac{2}{a^3}$。这是$n a^{n-1}$取$n = -2$的情形。
:::

::: solution exr:sec-root-tangent
斜率是$\frac{1}{2\sqrt4} = \frac14$，切线是$y = 2 + \frac14(x - 4)$。在$x = 4.1$处它给出$2.025$，而$\sqrt{4.1} = 2.024\,85\ldots$。误差小于$0.000\,2$。
:::

::: solution exr:sec-e-tangent
在$(0, 1)$处，斜率为1，切线是$y = 1 + x$。在$(1, e)$处，斜率为$e$，切线是$y = e + e(x - 1) = ex$，经过$(0, 0)$。
:::

::: solution exr:sec-sin-cos
斜率函数是 $\cos x - \sin x$。它在 $\tan x = 1$时为 0，即在 $x = \frac{\pi}{4}$和 $x = \frac{5\pi}{4}$处。在 $\left[0, \frac{\pi}{4}\right)$上为正，在两个零点之间为负（在 $\pi$处为 $-1$），在 $\frac{5\pi}{4}$之后为正。因此，$f$在 $\frac{\pi}{4}$处有峰值，其值为 $f = \sqrt2$，在 $\frac{5\pi}{4}$处有谷值，其值为 $f = -\sqrt2$。
:::

::: solution exr:sec-sketch
(a) 斜率函数在$x < 0$时为$-1$，在$x > 0$时为$1$，是两条水平射线，在 0 处有空缺。(b) 它是$\frac{1}{2\sqrt x}$：在 0 附近很大，然后下降到趋近 0，始终为正。(c) 道路爬坡时它为正且几乎不变，在$x = 3$处降到 0，然后越来越负。
:::

::: solution exr:sec-chord-midpoint
$\frac{b^2 - a^2}{b - a} = a + b$，且在$\frac{a + b}{2}$处的斜率为$2 \cdot \frac{a + b}{2} = a + b$。对于$px^2 + qx + r$，割线斜率为$\frac{p(b^2 - a^2) + q(b - a)}{b - a} = p(a + b) + q$，中点处的斜率为$2p \cdot \frac{a + b}{2} + q$，两者相同。
:::

::: solution exr:sec-ball
斜率函数是 $20 - 10t$。在 $t = 1$时，球以 10 米/秒的速度上升；在 $t = 3$时，球以 10 米/秒的速度下落。在 $t = 2$处斜率为 0，此处是抛物线的顶点，所以最大高度为 $40 - 20 = 20$ 米。当 $20t - 5t^2 = 0$时，球落地，此时 $t = 4$，下落速度为 20 米/秒。
:::

::: solution exr:sec-symmetric
$\frac{f(a + h) - f(a - h)}{2h} = \frac12\left(\frac{f(a + h) - f(a)}{h} + \frac{f(a - h) - f(a)}{-h}\right)$. 对于 $x^2$，它是 $\frac{4ah}{2h} = 2a$，对每一个 $h$ 都是精确的。对于 $x^3$，它是 $\frac{6a^2 h + 2h^3}{2h} = 3a^2 + h^2$。对于 $2^x$ 在 0 处，表格给出 $\frac{0.7177 + 0.6697}{2} = 0.6937$ 和 $\frac{0.6956 + 0.6908}{2} = 0.6932$。精确值为 $0.693\,70$ 和 $0.693\,153$，误差为 $0.000\,6$ 和 $0.000\,006$，远小于单侧斜率的误差。
:::

::: hint exr:sec-factor
展开右边：除$b^n$和$-a^n$外，其余各项两两抵消。当$b = a + h$时，割线斜率是$n$项之和。
:::

::: solution exr:sec-factor
相乘后，当$j = 1, \dots, n - 1$时，$b \cdot b^{n-1-j} a^j$与$a \cdot b^{n-j} a^{j-1}$抵消，剩下$b^n - a^n$。由$b = a + h$可知，割线斜率为$\sum_{j=0}^{n-1} (a + h)^{n-1-j} a^j$。当步长$h_k \to 0$时，按乘积法则，这$n$项每一项都趋于$a^{n-1}$，所以它们的和趋于$n a^{n-1}$。对于$0 < a < b$，每一项$b^{n-1-j} a^j$都介于$a^{n-1}$和$b^{n-1}$之间；当$n \ge 2$时，首项$b^{n-1}$大于$a^{n-1}$，末项$a^{n-1}$小于$b^{n-1}$。把这$n$项相加，就得到两个严格不等式。
:::

::: hint exr:sec-tan
将$\tan(a + h) - \tan a$写成一个分数，并在分子中使用正弦的减法公式。
:::

::: solution exr:sec-tan
$$ \tan(a + h) - \tan a = \frac{\sin(a + h)\cos a - \cos(a + h)\sin a}{\cos(a + h)\cos a} = \frac{\sin h}{\cos(a + h)\cos a}. $$
所以割线斜率是 $\frac{\sin h}{h} \cdot \frac{1}{\cos(a + h)\cos a}$。对于步骤 $h_n \to 0$，第一个因子由 @lem:sec-sin-zero趋近于 1，且由 @prop:sql-inside得 $\cos(a + h_n) \to \cos a \ne 0$。斜率是 $\frac{1}{\cos^2 a}$，在原点处为 1。
:::

::: hint exr:sec-hyperbola-triangle
切线是 $y = \frac1a - \frac{1}{a^2}(x - a)$。求它与两个坐标轴的交点。
:::

::: solution exr:sec-hyperbola-triangle
切线是 $y = \frac{2}{a} - \frac{x}{a^2}$。它与 $x$轴相交于 $(2a, 0)$，与 $y$轴相交于 $\left(0, \frac2a\right)$。三角形的面积是 $\frac12 \cdot 2a \cdot \frac2a = 2$。这两个交点的中点是 $\left(a, \frac1a\right)$，即切点。
:::

::: hint exr:sec-fermat
商是 $10 - 2x - e$。对于罐子，使用 @thm:sec-power、@prop:sec-reciprocal 和 @prop:sec-sum-rule。
:::

::: solution exr:sec-fermat
$\frac{(x + e)(10 - x - e) - x(10 - x)}{e} = \frac{10e - 2xe - e^2}{e} = 10 - 2x - e$. 令 $e = 0$，得 $10 - 2x = 0$，所以 $x = 5$，乘积为 25。对于罐子，斜率函数为 $4\pi r - \frac{2000}{r^2}$，当 $r^3 = \frac{500}{\pi}$，即 $r \approx 5.42$ 厘米时为 0。这时高为 $\frac{1000}{\pi r^2} \approx 10.84$ 厘米 $= 2r$，且 $S \approx 553.6$ 厘米$^2$，如 @ex:ieq-can 所示。
:::

::: hint exr:sec-cube-root
令 $u = \sqrt[3]{a + h}$，$v = \sqrt[3]{a}$。于是 $h = u^3 - v^3 = (u - v)(u^2 + uv + v^2)$，且 $u^2 + uv + v^2 = \left(u + \frac{v}{2}\right)^2 + \frac{3v^2}{4} \ge \frac{3v^2}{4}$。
:::

::: solution exr:sec-cube-root
由提示可知，割线斜率为$\frac{u - v}{h} = \frac{1}{u^2 + uv + v^2}$，并且 $|u - v| = \frac{|h|}{u^2 + uv + v^2} \le \frac{4|h|}{3v^2}$。当$h_n \to 0$且$a \ne 0$时，夹逼定理给出$u_n \to v$。分母趋于$3v^2 > 0$，所以斜率为$\frac{1}{3v^2} = \frac{1}{3\sqrt[3]{a^2}}$。这等于 $n a^{n-1}$，其中 $n = \frac13$。在原点处，割线斜率为$\frac{\sqrt[3]{h}}{h} = \frac{1}{\sqrt[3]{h^2}}$，且无界增大，所以没有斜率：切线是竖直的$y$轴。
:::

::: hint exr:sec-product
在$fg$的割线斜率的分子中加上并减去$f(a + h)\,g(a)$。对于第一个结论，把$f(a + h_n) - f(a)$写成$h_n$乘以一个割线斜率。
:::

::: solution exr:sec-product
$f(a + h_n) - f(a) = h_n \cdot \frac{f(a + h_n) - f(a)}{h_n} \to 0 \cdot p = 0$。于是
$$ \frac{f(a + h)g(a + h) - f(a)g(a)}{h} = f(a + h)\,\frac{g(a + h) - g(a)}{h} + g(a)\,\frac{f(a + h) - f(a)}{h}, $$
当步长$h_n \to 0$时，由运算法则得$f(a)\,q + g(a)\,p$。$x \sin x$ 的斜率函数是$\sin x + x\cos x$，$x e^x$ 的斜率函数是$e^x + x e^x = (1 + x)e^x$。这个斜率函数仅在 $x = -1$ 为 0，左侧为负，右侧为正，所以$x e^x$在$\left(-1, -\frac1e\right)$处有一个谷点。
:::
