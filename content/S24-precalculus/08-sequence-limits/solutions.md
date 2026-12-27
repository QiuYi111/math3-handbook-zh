---
title: 答案与解法
---

## 自我检测

::: answer chk:sql-tables
1. 各项为$1, \frac32, \frac53, \frac74, \frac95$。由于$a_n = 2 - \frac1n$，这些点向高度2上升，但永远达不到2。
2. 这些项是$0$、$\sqrt2 = 1.414$、$1.848$、$1.962$和$1.990$。它们似乎趋近于2。
3. $x_1 = \frac12\left(2 + \frac32\right) = 1.75$和$x_2 = \frac12\left(1.75 + \frac{3}{1.75}\right) = 1.732\,14$。它们近似于$\sqrt3 = 1.732\,05\ldots$。
4. 路径趋近于点$(L, L)$。它的拐角交替落在图像和直线上，所以它们趋近的点同时在这两者上：$L = g(L)$。
:::

::: answer chk:sql-tends
1. 当$n > 300$时$\frac3n < 0.01$，所以$N = 301$。
2. $\left|\frac{n}{n + 1} - 1\right| = \frac{1}{n + 1}$，当$n + 1 > \frac{1}{\varepsilon}$成立时它小于$\varepsilon$。任何满足这一条件的整数$N > \frac1\varepsilon - 1$都可以。对于$\varepsilon = 0.05$，我们需要$n + 1 > 20$，所以最小的$N$是20。
3. 不是。如果它趋近于$L$，那么取$\varepsilon = \frac12$，从第$N$项起1和0都会出现，所以$|1 - L| < \frac12$和$|L - 0| < \frac12$。于是$1 \le |1 - L| + |L| < 1$，这是不可能的。
4. $(-1)^n$有界，界为1，且没有极限。$a_n = n$无界。
:::

::: answer chk:sql-rules
1. 除以$n^3$得$\frac{5 - 1/n^2}{2 + 7/n^3} \to \frac52$。除以$n^2$得$\frac{4/n + 1/n^2}{1 + 1/n^2} \to \frac01 = 0$。
2. $-\frac{1}{\sqrt n} \le \frac{\cos(n^2)}{\sqrt n} \le \frac{1}{\sqrt n}$，且由@sec:sql-tends得$\frac{1}{\sqrt n} \to 0$。由夹逼准则得极限为0。
3. $\sqrt{n + 1} - \sqrt n = \frac{(n + 1) - n}{\sqrt{n + 1} + \sqrt n} = \frac{1}{\sqrt{n + 1} + \sqrt n}$，它介于0与$\frac{1}{\sqrt n}$之间。由夹逼准则得极限为0。
4. $L = \frac{L}{2} + 3$给出$L = 6$。
:::

::: answer chk:sql-growth
1. 当$n^2 - 10n > 1000$时，因为$n^2 - 10n$在$n \ge 5$上递增，所以$n > 5 + \sqrt{1025} = 37.02\ldots$。因此$N = 38$：$38^2 - 380 = 1064$，而$37^2 - 370 = 999$。
2. 比值为$\frac{(n + 1)^3}{3^{n+1}} \cdot \frac{3^n}{n^3} = \frac13\left(1 + \frac1n\right)^3 \to \frac13 < 1$。
3. $1.01^n$增长得更快，这由@prop:sql-ladder与$k = 100$和$b = 1.01$的比较可知。不过当$n = 100$时，$n^{100} = 10^{200}$，而$1.01^{100} = 2.70\ldots$。
4. 这个数列有极限$L$。由@ex:sql-fixed可知，$L = 2$。
:::

::: answer chk:sql-e
1. $\left(1 + \frac{1}{2n}\right)^{2n} = a_{2n}$，它是同一数列的一项，所以它趋于$e$。并且$\left(1 + \frac1n\right)^{n+5} = a_n\left(1 + \frac1n\right)^5 \to e \cdot 1 = e$。
2. 误差约为$\frac{e}{2n}$，而保留四位小数要求误差小于$0.000\,05$。所以$n > \frac{e}{0.0001} \approx 27\,000$。
3. $\frac{1}{8! \cdot 8} = 3.1 \cdot 10^{-6}$太大，$\frac{1}{9! \cdot 9} = 3.1 \cdot 10^{-7}$已经足够小。所以$n = 9$。
4. $p_4 = 4 \cdot \frac{\sqrt2}{2} = 2\sqrt2 = 2.828$和$p_8 = 8\sin\frac{\pi}{8} = 3.061$。下界分别是$\pi - \frac{\pi^3}{32} = 2.173$和$\pi - \frac{\pi^3}{128} = 2.899$，两个值都介于下界与$\pi$之间。
:::

## 练习题

::: solution exr:sql-terms
(a) $0, \frac13, \frac12, \frac35, \frac23$。由于$a_n = 1 - \frac{2}{n + 1}$，这些点向1上升。(b) $-2, 4, -8, 16, -32$这些点在两侧来回跳动并且越来越大，所以没有极限。(c) $-1, 1, -1, 1, -1$这就是$(-1)^n$，没有极限。(d) $d_n = 1 + \frac{(-1)^n}{n}$得到$0, \frac32, \frac23, \frac54, \frac45$，这些点在1附近上下跳动，并逐渐靠拢1。
:::

::: solution exr:sql-find-n
当$n > 200$时，$|a_n - 1| = \frac{2}{n} < 0.01$，所以$N = 201$。对任意$\varepsilon > 0$，取一个$N > \frac{2}{\varepsilon}$，使得对所有$n \ge N$都有$\frac2n \le \frac2N < \varepsilon$。所以$a_n \to 1$。
:::

::: solution exr:sql-rational
(a) 除以$n$：$\frac{7 - 2/n}{3 + 4/n} \to \frac73$。(b) 除以$n^3$：$\frac{1/n + 1/n^3}{2 - 1/n^2} \to 0$。(c) $\frac{4n^2 + 4n + 1}{n^2 + 5} \to 4$。(d) $\frac{n^3}{n^2 + 1} = n - \frac{n}{n^2 + 1} > n - 1$，它超过任何界，所以没有极限。
:::

::: solution exr:sql-cobweb-draw
从 0 出发：$0, 1, 1.5, 1.75, 1.875$。从 4 出发：$4, 3, 2.5, 2.25, 2.125$。两者都趋近于 2，即直线$y = \frac{x}{2} + 1$与$y = x$的交点。第一个蛛网图从下方沿阶梯上升，第二个从上方沿阶梯下降。由于$x_{n+1} - 2 = \frac{x_n}{2} - 1 = \frac{x_n - 2}{2}$，得到$x_n - 2 = \frac{x_0 - 2}{2^n}$，而它由@thm:gsq-size趋于 0。
:::

::: solution exr:sql-heron5
$x_1 = 2.25$、$x_2 = 2.236\,111$和$x_3 = 2.236\,067\,978$。它们分别正确地得到 1、3 和 9 位小数。误差$0.014$、$4.3 \cdot 10^{-5}$和$4 \cdot 10^{-10}$符合规律$x_{n+1} - \sqrt5 = \frac{(x_n - \sqrt5)^2}{2x_n}$。
:::

::: solution exr:sql-sign
假设$L < 0$，并设$\varepsilon = -L > 0$。从某个$N$起，有$|a_n - L| < -L$，因此$a_n < L + (-L) = 0$。这与$a_n \ge 0$矛盾。所以$L \ge 0$。对于第二部分，由@thm:sql-rules得$b_n - a_n \ge 0$和$b_n - a_n \to B - A$，所以$B - A \ge 0$。取$a_n = 0$和$b_n = \frac1n$，则对每一个$n$都有$a_n < b_n$，而两个极限都是 0。
:::

::: solution exr:sql-squeeze-use
(a) $\frac{1}{n^2} \le \frac{2 + \sin n}{n^2} \le \frac{3}{n^2}$，所以极限是 0。(b) 各项位于$-\frac{1}{\sqrt n}$和$\frac{1}{\sqrt n}$之间，所以极限是 0。(c) $1 - \frac1n \le \frac{n + \cos n}{n} \le 1 + \frac1n$，所以极限是 1。(d) $\frac{10n}{3} - 1 < \lfloor \frac{10n}{3} \rfloor \le \frac{10n}{3}$，所以各项位于$\frac{10}{3} - \frac1n$和$\frac{10}{3}$之间，极限为$\frac{10}{3}$。
:::

::: solution exr:sql-conjugate
$$ \sqrt{n^2 + n} - n = \frac{(n^2 + n) - n^2}{\sqrt{n^2 + n} + n} = \frac{n}{\sqrt{n^2 + n} + n} = \frac{1}{\sqrt{1 + \frac1n} + 1}. $$
由@prop:sql-inside，$\sqrt{1 + \frac1n} \to 1$，所以极限是$\frac12$。“两者都大约是$n$”的说法忽略了误差的大小。两个数都很大，因此即使误差相对$n$很小，仍然可能是$\frac12$。事实上，$\sqrt{n^2 + n}$接近$n + \frac12$。
:::

::: solution exr:sql-infinity
当$n \ge 4$时，$n^2 - 3n = n(n - 3) \ge n$。给定一个水平$M$，取整数$N$，使得$N \ge 4$且$N > M$。则对所有$n \ge N$，都有$n^2 - 3n \ge n \ge N > M$。对于第二个数列，$(n + 1)(n - 1) + 2 = n^2 + 1$，因此$\frac{n^2 + 1}{n + 1} = n - 1 + \frac{2}{n + 1} > n - 1$，对所有$n > M + 1$都大于$M$。
:::

::: solution exr:sql-geometric
$S_n = \frac{a}{1 - r} - \frac{a}{1 - r}\,r^n$. 由于 $|r| < 1$、$r^n \to 0$ 由 @thm:gsq-size 和夹逼准则得出。由 @thm:sql-rules 的第1和第2部分，得 $S_n \to \frac{a}{1 - r} - 0 = \frac{a}{1 - r}$。
:::

::: solution exr:sql-compare
(a) $\log_2 n$、$\sqrt n$、$n^3$、$1.5^n$、$3^n$、$n!$、$n^n$。对于第一对，取$k$，满足$2^k \le n < 2^{k+1}$：则$\frac{\log_2 n}{\sqrt n} < \frac{k + 1}{(\sqrt2)^k}$，它由@prop:sql-ladder（取$b = \sqrt2$）趋于 0。另外，$\frac{1.5^n}{3^n} = \left(\frac12\right)^n \to 0$。其余步骤见@prop:sql-ladder。(b) $\frac{n^5}{2^n} \to 0$，所以由@prop:sql-reciprocal得$\frac{2^n}{n^5} \to \infty$。$\frac{10^n}{n!} \to 0$。并且$\frac{n^2 \cdot 2^n}{3^n} = \frac{n^2}{1.5^n} \to 0$。
:::

::: hint exr:sql-nth-root
二项式展开式$(1 + d_n)^n$的所有项都至少为0。仅保留项$\binom{n}{2} d_n^2$。
:::

::: solution exr:sql-nth-root
当$n \ge 2$时，由二项式定理得$n = (1 + d_n)^n \ge \binom{n}{2} d_n^2 = \frac{n(n - 1)}{2}\,d_n^2$。所以$d_n^2 \le \frac{2}{n - 1}$且$0 \le d_n \le \sqrt{\frac{2}{n - 1}}$。右边由@prop:sql-inside趋于 0，因此由夹逼准则得$d_n \to 0$，且$n^{1/n} = 1 + d_n \to 1$。
:::

::: hint exr:sql-nested
若$a < b$，则$\sqrt{2 + a} < \sqrt{2 + b}$；并且当$b < 2$时，$\sqrt{2 + b} < 2$。
:::

::: solution exr:sql-nested
当$n = 1$时：$x_1 = 1$和$x_2 = \sqrt3 = 1.73$，所以$1 \le x_1 < x_2 < 2$。若$1 \le x_n < x_{n+1} < 2$，则$x_{n+2} = \sqrt{2 + x_{n+1}} > \sqrt{2 + x_n} = x_{n+1}$，且$x_{n+2} < \sqrt{2 + 2} = 2$。另外$x_{n+1} > x_n \ge 1$。由归纳法可知，该结论对每个$n$都成立。数列递增，且上界为 2，所以由@thm:sql-monotone可知它有极限；再由@ex:sql-fixed可知极限为 2。由$x_1 = 3$可知，各项$3, \sqrt5 = 2.236, 2.058, \dots$递减且始终大于 2，用不等号反向的同样归纳法可得。它们也趋于 2。
:::

::: hint exr:sql-e-squared
$\left(1 + \frac1n\right)^{2n} = a_n \cdot a_n$，以及$\left(1 + \frac{1}{2n}\right)^{n} = \sqrt{a_{2n}}$。
:::

::: solution exr:sql-e-squared
由乘积法则，$a_n^2 \to e^2$。对于第二部分，令$\varepsilon > 0$，取$N$，使得当$n \ge N$时$|a_n - e| < \varepsilon$。当$n \ge N$时也有$2n \ge N$，因此$|a_{2n} - e| < \varepsilon$。因此$a_{2n} \to e$。由于$\left(1 + \frac{1}{2n}\right)^{n} = \sqrt{a_{2n}}$，由@prop:sql-inside得到极限$\sqrt{e} = 1.648\ldots$。
:::

::: hint exr:sql-fibonacci
$\frac{F_{n+2}}{F_{n+1}} = \frac{F_{n+1} + F_n}{F_{n+1}}$。证明不等式时，把$r_{n+1} - \varphi = \frac{1}{r_n} - \frac{1}{\varphi}$通分。
:::

::: solution exr:sql-fibonacci
$r_{n+1} = \frac{F_{n+1} + F_n}{F_{n+1}} = 1 + \frac{F_n}{F_{n+1}} = 1 + \frac{1}{r_n}$，且由$F_{n+1} \ge F_n$可知$r_n \ge 1$。于是
$$ |r_{n+1} - \varphi| = \left|\frac{1}{r_n} - \frac{1}{\varphi}\right| = \frac{|\varphi - r_n|}{r_n\varphi} \le \frac{|r_n - \varphi|}{\varphi}. $$
由归纳法可得$|r_n - \varphi| \le \frac{|r_1 - \varphi|}{\varphi^{n-1}}$。由于$\frac{1}{\varphi} = 0.618 < 1$，右边由@thm:gsq-size趋于 0，且$r_n \to \varphi$。
:::

::: hint exr:sql-outside
写出$\tan\frac{\pi}{n} = \frac{\sin(\pi/n)}{\cos(\pi/n)}$，使得$q_n = \frac{p_n}{\cos(\pi/n)}$。
:::

::: solution exr:sql-outside
$q_6 = 6\tan\frac{\pi}{6} = \frac{6}{\sqrt3} = 2\sqrt3 = 3.464$和$q_{96} = 3.142\,71$，它小于$3\frac17 = 3.142\,857$。由于$\frac{\pi}{n} \to 0$，由@prop:sql-inside得$\cos\frac{\pi}{n} \to \cos 0 = 1$。由@prop:sql-pi得$p_n \to \pi$，再由商法则得$q_n = \frac{p_n}{\cos(\pi/n)} \to \frac{\pi}{1} = \pi$。
:::

::: hint exr:sql-cesaro
给定$\varepsilon$，取$N$，使得当$n > N$时$|a_n| < \frac{\varepsilon}{2}$。把和分成前$N$项（其和为一个固定的数）和其余各项。
:::

::: solution exr:sql-cesaro
设$\varepsilon > 0$，按提示取$N$，并设$C = |a_1| + \dots + |a_N|$。当$n > N$时，
$$ |m_n| \le \frac{C}{n} + \frac{|a_{N+1}| + \dots + |a_n|}{n} < \frac{C}{n} + \frac{n - N}{n} \cdot \frac{\varepsilon}{2} < \frac{C}{n} + \frac{\varepsilon}{2}. $$
当$n > \frac{2C}{\varepsilon}$时，也有$\frac{C}{n} < \frac{\varepsilon}{2}$，所以$|m_n| < \varepsilon$。若$a_n \to L$，把它用于$a_n - L \to 0$：$a_k - L$的平均值为$m_n - L$，所以$m_n \to L$。对于$a_n = (-1)^n$，$m_n$为$-\frac1n$或 0，所以$m_n \to 0$，而$a_n$没有极限。
:::

::: hint exr:sql-sine-button
按一次后，$x_1$位于$[-1, 1]$。对于$0 < x_1 \le 1$，证明各项递减且保持为正，再用@thm:sql-monotone。对于$x_1 < 0$，用$\sin(-x) = -\sin x$。
:::

::: solution exr:sql-sine-button
$x_1 = \sin x_0$属于$[-1, 1]$。若$x_1 = 0$，则后面的项都为 0。若$0 < x_1 \le 1$，则由归纳法得$0 < x_{n+1} = \sin x_n < x_n \le 1$。各项递减，下界为 0，所以在$[0, 1]$中有极限$L$，且与@ex:sql-fixed一样满足$\sin L = L$。若$L > 0$，则$\sin L < L$，所以$L = 0$。若$x_1 < 0$，则各项是$-x_1$起各项的相反数，它们也趋于 0。

对于余弦键，每按一次，误差最多乘以$\sin 1 < 1$，所以误差像等比数列一样减小。对于正弦键，由@thm:nfo-sinc可知，$\frac{x_{n+1}}{x_n} = \frac{\sin x_n}{x_n}$位于$\cos x_n$和 1 之间，所以它趋于 1。不存在小于 1 的固定因子，各项缓慢地趋近于 0：按 100 次后，其大小仍有$0.17$。
:::
