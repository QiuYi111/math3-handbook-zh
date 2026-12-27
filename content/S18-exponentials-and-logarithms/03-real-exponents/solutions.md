---
title: 答案与解法
---

## 自我检测

::: answer chk:rexp-order
1. $0.6 < 0.65 < \frac{2}{3}$ 和 $3 > 1$，所以 $3^{0.6} < 3^{0.65} < 3^{2/3}$。
2. 底数$0.8$小于1且$\frac{1}{3} < \frac{1}{2}$，所以$0.8^{1/3} > 0.8^{1/2}$。
3. $9^r = 3^{2r} = 3^{-1/2}$，所以 $2r = -\frac{1}{2}$ 和 $r = -\frac{1}{4}$。
4. 设 $c = b^{1/3}$。若 $c \le 1$，则 $c^3 \le 1$。但 $c^3 = b > 1$。所以 $c > 1$。
:::

::: answer chk:rexp-squeeze
1. $2^{1.7} < 2^{\sqrt{3}} < 2^{1.8}$，即 $3.249 < 2^{\sqrt{3}} < 3.482$。
2. $9^{1/2} - 1 = 2$ 和 $\frac{9 - 1}{2} = 4$，以及 $2 \le 4$。
3. 小于 $\frac{3}{10^6} = 0.000003$。
4. 如果$u < v$同时落在所有这些区间里，那么每个区间的宽度都至少是$v - u$。但这些区间的宽度会小于任何正数。
:::

::: answer chk:rexp-laws
1. $5^{\sqrt{3} + 2 - \sqrt{3}} = 5^2 = 25$ 和 $7^{\sqrt{2} \cdot \sqrt{8}} = 7^{4} = 2401$。
2. $4^{\pi} = 2^{2\pi}$，所以 $\frac{4^{\pi}}{2^{\pi}} = 2^{2\pi - \pi} = 2^{\pi}$。
3. $\left(3^{\sqrt{2}}\right)^2 = 3^{2\sqrt{2}}$，根据幂的法则。
4. 例如$1.4143$和$1.4145$。由于$1.4143^2 = 2.00024\ldots > 2$，两者都在$\sqrt{2}$的上方。
:::

::: answer chk:rexp-bases
1. $\left(\frac{1}{3}\right)^{\pi} = 3^{-\pi}$。底数$\frac{1}{3}$小于1且$\pi > 3$，所以$\left(\frac{1}{3}\right)^{\pi} < \left(\frac{1}{3}\right)^3$。
2. $(0, 1)$和$(-1, 2)$位于图像上。点$(1, 2)$不在图像上，因为$\left(\frac{1}{2}\right)^1 = \frac{1}{2}$。
3. $\sqrt[3]{-2} \approx -1.26$，在轴下方。$\left(\sqrt[3]{-2}\right)^2 \approx 1.59$，在轴上方。$(-2)^1 = -2$，在轴下方。
4. 在指数$\sqrt{2}$附近，底数为$-3$、指数分母为奇数的幂，取值接近$3^{\sqrt{2}}$，也接近$-3^{\sqrt{2}}$，因此无法夹逼。指数法则也会失效，例如@prop:rexp-no-negative。
:::

::: answer chk:rexp-compare
1. $5^{30} = 125^{10}$和$2^{70} = 128^{10}$，所以$2^{70}$较大。
2. $0.5^{-\sqrt{2}} = 2^{\sqrt{2}}$和$0.5^{-1.5} = 2^{1.5}$。由于$\sqrt{2} < 1.5$，数$0.5^{-1.5}$较大。
3. $\sqrt{2}^{\,2} = 2 = 2^1$，且$\sqrt{2} > 1$，所以$2^{\sqrt{2}}$较大。
4. $4 < 5 < 9$给出$2 < \sqrt{5} < 3$，所以$3^2 < 3^{\sqrt{5}} < 3^3$。
:::

## 练习题

::: solution exr:rexp-order-list
指数满足$-0.5 < \frac{1}{4} < 0.3 < \frac{1}{3}$，而底数4大于1。所以$4^{-0.5} < 4^{1/4} < 4^{0.3} < 4^{1/3}$。
:::

::: solution exr:rexp-order-small
底数小于1，因此较大的指数对应较小的幂：$\left(\frac{2}{3}\right)^{1.5} < \left(\frac{2}{3}\right)^{0.5} < \left(\frac{2}{3}\right)^{0} < \left(\frac{2}{3}\right)^{-1}$。
:::

::: solution exr:rexp-solve-rational
把两边化成同底数，再用@prop:rexp-equal。(a) $2^{2r} = 2^3$，所以$r = \frac{3}{2}$。(b) $3^{3r} = 3^{-1}$，所以$r = -\frac{1}{3}$。(c) $2^{-r} = 2^4$，所以$r = -4$。(d) $10^{2r} = 10^{-3}$，所以$r = -\frac{3}{2}$。
:::

::: solution exr:rexp-squeeze-three
$5^{1.7} \approx 15.43$和$5^{1.8} \approx 18.12$，宽度为$2.69$。接着，$5^{1.73} \approx 16.19$和$5^{1.74} \approx 16.45$，宽度为$0.26$。
:::

::: solution exr:rexp-simplify
(a) $4^0 = 1$. (b) $3^{5} = 243$. (c) $\left(\frac{6}{2}\right)^{\pi} = 3^{\pi}$. (d) $2^{(\sqrt{2} + 1)(\sqrt{2} - 1)} = 2^{2 - 1} = 2$.
:::

::: solution exr:rexp-graph-points
$\left(\frac{1}{3}\right)^{-1} = 3$、$\left(\frac{1}{3}\right)^{2} = \frac{1}{9}$和$\left(\frac{1}{3}\right)^{1/2} = \frac{1}{\sqrt{3}} = \frac{\sqrt{3}}{3}$。所以除$(0, 0)$外的所有点都在图像上。在0处，函数值是1。
:::

::: solution exr:rexp-same-exponent
(a) $4^{\sqrt{2}}$，因为$\sqrt{2} > 0$且$4 > 3$。(b) $0.7^{-\pi}$，因为指数为负且$0.7 < 0.8$。(c) $5^{0.3}$，因为底数大于1且$0.3 > -0.3$。
:::

::: solution exr:rexp-races
(a) $2^{300} = 8^{100}$和$3^{200} = 9^{100}$，所以$3^{200}$较大。(b) $5^{40} = 25^{20}$和$3^{60} = 27^{20}$，所以$3^{60}$较大。(c) $2^{\sqrt{8}} = 2^{2\sqrt{2}}$和$4^{\sqrt{2}} = 2^{2\sqrt{2}}$。它们相等。
:::

::: solution exr:rexp-roots-bases
$\sqrt{2}^{\,\sqrt{3}} = 2^{\sqrt{3}/2}$和$\sqrt{3}^{\,\sqrt{2}} = 3^{\sqrt{2}/2}$。它们的平方分别是$2^{\sqrt{3}}$和$3^{\sqrt{2}}$，且$3^{\sqrt{2}}$比@ex:rexp-roots-race大。对于正数，平方大的数本身也大。所以$\sqrt{3}^{\,\sqrt{2}}$较大。
:::

::: solution exr:rexp-bound-check
(a) 当$n = 1, 2, 3, 4$时，左边依次为$2$、$0.732$、$0.442$和$0.316$，右边依次为$2$、$1$、$0.667$和$0.5$。(b) $10^{1/100} - 1 \le \frac{10 - 1}{100} = 0.09$。
:::

::: solution exr:rexp-width
一行的两个指数为$r$和$s = r + \frac{1}{10^k}$，且$r < 1.5$。由@prop:rexp-root-bound知，它的宽度是$3^r\left(3^{1/10^k} - 1\right) \le 3^{1.5} \cdot \frac{2}{10^k}$。由于$3^{1.5} = 3\sqrt{3} < 5.2$，宽度小于$\frac{10.4}{10^k} < \frac{11}{10^k}$。当$k = 5$时，这是$0.00011 < 0.001$，所以5位小数就够了。
:::

::: solution exr:rexp-solve-real
由@prop:rexp-order-real知，不同的指数对应不同的幂。 (a) $4 \cdot 2^{\sqrt{3}} = 2^{2 + \sqrt{3}}$，所以$x = 2 + \sqrt{3}$。 (b) $3^{-x} = 3^{2\sqrt{2}}$，所以$x = -2\sqrt{2}$。 (c) $x^2 = 4$，所以$x = 2$或$x = -2$。
:::

::: solution exr:rexp-base-order
设 $q = \frac{1}{n}$，且设 $p = u^{1/n}$ 和 $w = v^{1/n}$。若 $p \ge w$，则 $p^n \ge w^n$，这是 $n$ 个正数之间的不等式乘积。这说明 $u \ge v$，这是错误的。所以 $p < w$。对于 $q = \frac{m}{n}$，将 $m$ 个 $p < w$ 相乘：$u^q = p^m < w^m = v^q$。
:::

::: solution exr:rexp-estimate-pi
$3 < \pi < 3.5$，所以 $8 = 2^3 < 2^{\pi} < 2^{3.5} = 8\sqrt{2} < 8 \cdot 1.5 = 12$。由 $3.1 < \pi < 3.2$得 $8.57 < 2^{\pi} < 9.19$。
:::

::: solution exr:rexp-minus-27
(a) $\sqrt[3]{-27} = -3$和$(-3)^2 = 9$。(b) $\sqrt[6]{(-27)^2} = \sqrt[6]{729} = 3$。指数$\frac{1}{3}$等于$\frac{2}{6}$，但两种读法分别给出$-3$和$3$。所以符号$(-27)^{1/3}$将有两个值。
:::

::: hint exr:rexp-irrational-power
如果$c$是有理数，取$a = b = \sqrt{2}$。如果$c$是无理数，取$a = c$和$b = \sqrt{2}$：则$a^b = \sqrt{2}^{\,\sqrt{2} \cdot \sqrt{2}} = \sqrt{2}^{\,2} = 2$。
:::

::: hint exr:rexp-product-bases
对于有理数$r \le x \le s$，当$s - r \le \frac{1}{n}$时，$(ab)^x$和$a^x b^x$都在$(ab)^r = a^r b^r$与$(ab)^s = a^s b^s$之间。由@prop:rexp-root-bound知，宽度至多为$(ab)^s \cdot \frac{ab - 1}{n}$。
:::

::: hint exr:rexp-near-zero
对于$0 \le x \le \frac{1}{n}$使用$1 \le 2^x \le 2^{1/n}$和@prop:rexp-root-bound。对于$x < 0$使用$2^x \ge 2^{-1/n} = \frac{1}{2^{1/n}} \ge \frac{n}{n + 1}$。
:::
