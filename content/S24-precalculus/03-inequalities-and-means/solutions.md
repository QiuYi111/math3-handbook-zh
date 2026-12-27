---
title: 答案与解法
---

## 自我检测

::: answer chk:ieq-rules
1. 相加得 $2 < x + y < 6$。由 $-1 < x < 2$ 得 $-2 < -x < 1$，所以 $1 < y - x < 5$。由 $-2 < 2x < 4$ 和 $-4 < -y < -3$ 得 $-6 < 2x - y < 1$。
2. 两个数都是正数，所以比较它们的平方：$\left(\sqrt{5} + \sqrt{7}\right)^2 = 12 + 2\sqrt{35}$和$\left(\sqrt{3} + 3\right)^2 = 12 + 6\sqrt{3} = 12 + 2\sqrt{27}$。由于$35 > 27$，$\sqrt{35} > \sqrt{27}$，而$\sqrt{5} + \sqrt{7}$较大。
3. $\frac{3}{x - 1} - 1 = \frac{4 - x}{x - 1} > 0$。当 x = 4 时分子为 0，当 x = 1 时分母为 0。这个分式$1 < x < 4$时恰为正。
4. 错误：$-3 < 1$，但$9 > 1$。当$0 \le a < b$时为真，依据@prop:ieq-squares。
:::

::: answer chk:ieq-absolute
1. $-7 < 3x + 2 < 7$给出$-9 < 3x < 5$，因此$-3 < x < \frac{5}{3}$。这是从$-3$到$\frac{5}{3}$的开区间。
2. 中心是中点 3，半径是长度 14 的一半，因此区间为 $|x - 3| \le 7$。
3. $x - 2 \le -5$ 或 $x - 2 \ge 5$，所以 $x \le -3$ 或 $x \ge 7$。
4. 两边都非负，所以平方：$x^2 - 8x + 16 \le x^2$，即$x \ge 2$。用文字说，$x$到 4 的距离至少和到 0 的距离一样近。
:::

::: answer chk:ieq-triangle
1. 对于$a = 1$和$b = -1$：$|a + b| = 0 < 2$。对于$a = 2$和$b = 3$：$|a + b| = 5 = |a| + |b|$。
2. $|x^2 - 9| = |x - 3|\,|x + 3|$，且$|x + 3| \le |x - 3| + 6 < 6.01$。所以$|x^2 - 9| < 0.01 \cdot 6.01 = 0.0601$。
3. 由三角不等式，$|x^2 + x - 1| \le |x|^2 + |x| + 1 \le 4 + 2 + 1 = 7$。
4. 由@cor:ieq-reverse，$\big||x| - 5\big| \le |x - 5| < 1$，所以$|x| - 5 > -1$，且$|x| > 4$。
:::

::: answer chk:ieq-am-gm
1. 对于 2 和 18：平均数是 10，几何平均数是 $\sqrt{36} = 6$。对于 3、9 和 27：平均数是 13，几何平均数是 $\sqrt[3]{729} = 9$。
2. $a^2 + b^2 - 2ab = (a - b)^2 \ge 0$.
3. 10 和 30 的调和平均数：$\frac{2 \cdot 10 \cdot 30}{40} = 15$ 千米/小时。
4. 由@thm:ieq-mean-three，乘积至多为$\left(\frac{12}{3}\right)^3 = 64$，当$4, 4, 4$时取到。
:::

::: answer chk:ieq-optimize
1. 由@prop:ieq-fixed，乘积至多为$\frac{14^2}{4} = 49$，当$7$和$7$时取到。
2. $4x + \frac{9}{x} \ge 2\sqrt{36} = 12$，当且仅当$4x = \frac{9}{x}$时取等号，即$x = \frac{3}{2}$。
3. 河两岸之间的边长为$x$，沿河岸的边长为$y$，其中$xy = 800$。围栏总长满足$2x + y \ge 2\sqrt{2xy} = 2\sqrt{1600} = 80$。取等号需要$2x = y$，所以$x = 20$，且$y = 40$。最短的围栏长 80 米。
4. 拆分：$x + \frac{4}{x^2} = \frac{x}{2} + \frac{x}{2} + \frac{4}{x^2} \ge 3\sqrt[3]{\frac{x^2}{4} \cdot \frac{4}{x^2}} = 3$。取等号需要$\frac{x}{2} = \frac{4}{x^2}$，所以$x = 2$。最小值为 3。
:::

## 练习题

::: solution exr:ieq-bounds
$-1 < x + y < 7$. 来自 $-3 < -y < 2$：$-2 < x - y < 6$。来自 $3 < 3x < 12$ 和 $-6 < -2y < 4$：$-3 < 3x - 2y < 16$。
:::

::: solution exr:ieq-compare-roots
注意$\sqrt{3} + \sqrt{12} = 3\sqrt{3}$，平方为27。以及$\left(\sqrt{6} + \sqrt{8}\right)^2 = 14 + 2\sqrt{48} = 14 + 8\sqrt{3}$。将$8\sqrt{3}$与13比较：平方分别为192和169。所以$8\sqrt{3} > 13$、$14 + 8\sqrt{3} > 27$和$\sqrt{6} + \sqrt{8}$更大。
:::

::: solution exr:ieq-abs-solve
(a) $1 < x < 7$. (b) $-1 \le 5 - 2x \le 1$给出$2 \le x \le 3$. (c) $x \le -6$或$x \ge 2$. (d) $x < -2$或$x > 2$.
:::

::: solution exr:ieq-intervals
(a) $|x - 5| < 4$. (b) $|x + 4| < 3$. (c) $|x - 1| < 0.02$.
:::

::: solution exr:ieq-means-compute
调和平均是$\frac{2 \cdot 16}{10} = 3.2$，几何平均是$\sqrt{16} = 4$，算术平均是5，二次平均是$\sqrt{34} \approx 5.83$。它们按此顺序递增。
:::

::: solution exr:ieq-fraction
$\frac{x + 1}{x - 2} - 2 = \frac{5 - x}{x - 2} \le 0$. 顶部在5处为0，底部在2处。对于$x < 2$，分数为负，对于$2 < x < 5$为正，对于$x > 5$为负。在$x = 5$处为0。答案是$x < 2$或$x \ge 5$。
:::

::: solution exr:ieq-two-abs
平方：$4x^2 - 4x + 1 < x^2 + 8x + 16$，即 $3x^2 - 12x - 15 < 0$，或 $(x - 5)(x + 1) < 0$。答案是 $-1 < x < 5$。
:::

::: solution exr:ieq-sum-abs
对于$0 \le x \le 4$，和为4。对于$x < 0$，它是$4 - 2x \le 10$，所以$x \ge -3$。对于$x > 4$，它是$2x - 4 \le 10$，所以$x \le 7$。答案是$-3 \le x \le 7$。由@cor:ieq-distances可知，$|0 - 4| \le |0 - x| + |x - 4|$，所以和始终至少为4，且永不小于4。
:::

::: solution exr:ieq-triangle-three
(a) 正好当 $a$、$b$ 和 $c$ 都是 $\ge 0$ 或都是 $\le 0$ 时成立。如果确实如此，则结论显然成立。如果其中两个，比如 $a$ 和 $b$，符号相反，则由 @thm:ieq-triangle 可得 $|a + b + c| \le |a + b| + |c| < |a| + |b| + |c|$。 (b) $|2x^2 - 3x + 5| \le 2 \cdot 9 + 3 \cdot 3 + 5 = 32$。
:::

::: solution exr:ieq-close-cube
由$|x - 1| < 0.05$得$|x| < 1.05$。然后$|x^2 + x + 1| \le 1.05^2 + 1.05 + 1 = 3.1525$。所以$|x^3 - 1| < 0.05 \cdot 3.1525 \approx 0.158 < 0.16$。
:::

::: solution exr:ieq-min-sum
(a) $9x + \frac{1}{x} \ge 2\sqrt{9} = 6$，当且仅当 $9x = \frac{1}{x}$ 时取等，即 $x = \frac{1}{3}$。 (b) 因子 $x$ 和 $8 - x$ 的和为 8，因此它们的乘积最多为 16，当且仅当 $x = 4$ 时达到。
:::

::: solution exr:ieq-fence-river
设河对岸的两边为 $x$ 和沿河的一边为 $y$，另一边为 $2x + y = 120$。面积为 $xy = \frac{1}{2}(2x)y \le \frac{1}{2} \cdot \frac{120^2}{4} = 1800$ m$^2$，由 @prop:ieq-fixed 得出。需满足 $2x = y = 60$，因此该地块为 30 米由 60 米。
:::

::: hint exr:ieq-reciprocal-sum
对每个因式使用均值不等式，并将两个结果相乘。
:::

::: solution exr:ieq-reciprocal-sum
由@thm:ieq-mean、$a + b \ge 2\sqrt{ab}$和$\frac{1}{a} + \frac{1}{b} \ge \frac{2}{\sqrt{ab}}$可知。两边均为正数，因此其乘积至少为$4$。对于三个数，@thm:ieq-mean-three给出$a + b + c \ge 3\sqrt[3]{abc}$和$\frac{1}{a} + \frac{1}{b} + \frac{1}{c} \ge \frac{3}{\sqrt[3]{abc}}$，且乘积至少为9。当且仅当三个数相等时取等号。
:::

::: hint exr:ieq-delta
从$d \le 1$开始，所以得到$|x + 3| < 7$，如@ex:ieq-bound-square所示。
:::

::: solution exr:ieq-delta
取$d = 0.001$。若$|x - 3| < 0.001$，则$|x + 3| \le |x - 3| + 6 < 6.001$，且$|x^2 - 9| < 0.001 \cdot 6.001 < 0.01$。对于目标$t$，取$d$为1与$\frac{t}{7}$中的较小值。则$|x + 3| < 7$且$|x^2 - 9| < 7d \le t$。
:::

::: hint exr:ieq-least-box
以底边$x$与高$h$，卡片的面积为$x^2 + 4xh$，且$h = \frac{32}{x^2}$。将第二项分成两个相等的部分。
:::

::: solution exr:ieq-least-box
面积是 $S = x^2 + \frac{128}{x} = x^2 + \frac{64}{x} + \frac{64}{x} \ge 3\sqrt[3]{64^2} = 3 \cdot 16 = 48$。相等需要 $x^2 = \frac{64}{x}$，所以 $x = 4$ 和 $h = 2$。这个盒子是 4 厘米 × 4 厘米 × 2 厘米，使用了 48 厘米$^2$的纸板。
:::

::: hint exr:ieq-reciprocal-close
将$\frac{1}{x} - \frac{1}{2}$写成一个分数，并找出$x$的一个下界。
:::

::: solution exr:ieq-reciprocal-close
由$|x - 2| < 1$得$1 < x < 3$，所以$2x > 2$。由于$|x - 2| > 0$，除以$2x$而非2会使结果更小：
$$ \left|\frac{1}{x} - \frac{1}{2}\right| = \frac{|2 - x|}{2x} < \frac{|x - 2|}{2}. $$
在没有条件$|x - 2| > 0$的情况下，不等式在$x = 2$处不成立，此时两边均为0。
:::

::: hint exr:ieq-cauchy-five
对于八个数，将其分成两组，每组四个数。对于五个数$a, \ldots, e$，平均值为$m$，使用这八个数$a, b, c, d, e, m, m, m$。
:::

::: solution exr:ieq-cauchy-five
对于八个数，平均数是四个数一组的两组平均数的平均值。由@prop:ieq-mean-four和@thm:ieq-mean可知，
$$ \frac{a_1 + \cdots + a_8}{8} \ge \frac{1}{2}\left(\sqrt[4]{a_1 \cdots a_4} + \sqrt[4]{a_5 \cdots a_8}\right) \ge \sqrt[8]{a_1 \cdots a_8}. $$
现在设$m$为$a$、$b$、$c$、$d$和$e$的平均值，且设$m > 0$（若$m = 0$，则这五个数均为0）。八个数$a, b, c, d, e, m, m, m$的平均值是$\frac{5m + 3m}{8} = m$。因此$abcde\, m^3 \le m^8$，且$abcde \le m^5$。当所有数相等时，等号成立。
:::

::: hint exr:ieq-two-products
展开两边并相减。差值是一个平方数。
:::

::: solution exr:ieq-two-products
$(a^2 + b^2)(c^2 + d^2) - (ac + bd)^2 = a^2 d^2 - 2abcd + b^2 c^2 = (ad - bc)^2 \ge 0$。等号成立当且仅当$ad = bc$。取$c = d = 1$，得到$(a + b)^2 \le 2(a^2 + b^2)$。当$a$和$b$都为正时，两边除以 4 再开平方，得$\frac{a + b}{2} \le \sqrt{\frac{a^2 + b^2}{2}}$。
:::
