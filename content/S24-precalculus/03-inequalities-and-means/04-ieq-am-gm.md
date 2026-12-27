---
title: 平均值不等式
---

两个数有自然的两种平均值。平均数$\frac{a + b}{2}$，也叫算术平均数，是这样一个数：用它代替两个数，和不变：$\frac{a + b}{2} + \frac{a + b}{2} = a + b$。几何平均数$\sqrt{ab}$使乘积不变：$\sqrt{ab} \cdot \sqrt{ab} = ab$。对于 4 和 9，算术平均数是 6.5，几何平均数是 6。S15 已在@prop:mm-mean中证明：算术平均数绝不会小于两者中较小的那个。本节给这个事实命名，给出两幅图，并给出适用于更多数的版本。

## 两个数

::: theorem thm:ieq-mean (两个数的平均不等式)
设 $a \ge 0$ 和 $b \ge 0$。则
$$ \sqrt{ab} \le \frac{a + b}{2}, $$
等号成立当且仅当 $a = b$。
:::

::: proof
两边之差是一个完全平方：
$$ \frac{a + b}{2} - \sqrt{ab} = \frac{a - 2\sqrt{a}\sqrt{b} + b}{2} = \frac{\left(\sqrt{a} - \sqrt{b}\right)^2}{2} \ge 0. $$
它等于 0，当且仅当$\sqrt{a} = \sqrt{b}$，也就是$a = b$。
:::

我们称这为**均值不等式**。许多书籍称之为算术平均-几何平均不等式（AM-GM）。还有两种形式更为方便。两边乘以2：$a + b \ge 2\sqrt{ab}$。或两边平方后再乘以4：$(a + b)^2 \ge 4ab$，这对所有实数$a$和$b$都成立，因为$(a + b)^2 - 4ab = (a - b)^2$。

## 两幅图画

希腊人从圆中看到了均值不等式。画出一条长度为$a + b$的线段$AB$，在其上标出点$P$，并标记$AP = a$和$PB = b$。以$AB$为直径作半圆，过点$P$作垂直于$AB$的直线，交半圆于点$C$。图@fig:ieq-semicircle展示了这个图形。

::: figure fig:ieq-semicircle {fig=s24-ieq-semicircle width=0.8}
以直径 $AB$ 为直径的半圆，直径长为 $a + b$，这里 $a = 4$，$b = 1$。点 $P$ 处的垂线高为 $PC = \sqrt{ab} = 2$，半径为 $\frac{a + b}{2} = 2.5$。半弦绝不会比半径长。
:::

::: proposition prop:ieq-semicircle (半圆中的高度)
在半圆@fig:ieq-semicircle中，高度$PC$是$\sqrt{ab}$。
:::

::: proof
角$ACB$是直角，因为它对着直径。在直角三角形$ACB$中，线段$CP$是斜边上的高，所以三角形$APC$和$CPB$相似。它们都在$P$处有直角，而且角$PAC$等于角$PCB$，因为两者都等于$90^\circ$减去角$PCA$。所以$\frac{AP}{PC} = \frac{PC}{PB}$，即$PC^2 = ab$。
:::

半圆的半径是$\frac{a + b}{2}$。高$PC$是一条半弦，所以它不超过半径；只有当$P$是圆心时，即当$a = b$时，它才等于半径。这就是均值不等式，是从圆里“读”出来的。

第二幅图用面积。把四个边长分别为$a$和$b$的矩形围着一个正方形摆放，如@fig:ieq-four-rectangles所示。它们正好放进一个边长为$a + b$的正方形，中间空出一个边长为$a - b$的小正方形（这里要求$a \ge b$）。所以
$$ (a + b)^2 = 4ab + (a - b)^2 \ge 4ab, $$
等号成立当且仅当中间的空洞消失，也就是当$a = b$时。

::: figure fig:ieq-four-rectangles {fig=s24-ieq-four-rectangles width=0.45}
四个 $a$×$b$ 的矩形围着一个边长为$a - b$的正方形空洞，放在边长为$a + b$的正方形里。由面积得到$(a + b)^2 = 4ab + (a - b)^2$。
:::

## 三个和四个数字

$n$个数的平均数和几何平均数分别是
$$ \frac{a_1 + a_2 + \cdots + a_n}{n} \qquad \text{and} \qquad \sqrt[n]{a_1 a_2 \cdots a_n}. $$
均值不等式对任意项数都成立。我们先证明四项的情况，再证明三项的情况。柯西提出的三项的技巧适用于每一个$n$。

::: proposition prop:ieq-mean-four (四个数)
设$a$、$b$、$c$和$d$都是非负数。则
$$ \sqrt[4]{abcd} \le \frac{a + b + c + d}{4}, $$
当且仅当$a = b = c = d$时取等。
:::

::: proof
把@thm:ieq-mean用三次：先用$a$和$b$，再用$c$和$d$，最后用在两个平均值上。
$$ \frac{a + b + c + d}{4} = \frac{1}{2}\left(\frac{a + b}{2} + \frac{c + d}{2}\right) \ge \frac{1}{2}\left(\sqrt{ab} + \sqrt{cd}\right) \ge \sqrt{\sqrt{ab}\sqrt{cd}} = \sqrt[4]{abcd}. $$
最后一步取等需要$\sqrt{ab} = \sqrt{cd}$，第一步取等需要$a = b$和$c = d$。合起来得到$a = b = c = d$。
:::

::: theorem thm:ieq-mean-three (三个数的平均不等式)
设$a$、$b$和$c$为非负数。则
$$ \sqrt[3]{abc} \le \frac{a + b + c}{3}, $$
当且仅当$a = b = c$时取等。
:::

::: proof
设 $m = \frac{a + b + c}{3}$。若 $m = 0$，则 $a = b = c = 0$，此时两边都是 0。设 $m > 0$。对四个数 $a$、$b$、$c$ 和 $m$ 用 @prop:ieq-mean-four。它们的平均数是
$$ \frac{a + b + c + m}{4} = \frac{3m + m}{4} = m, $$
所以 $\sqrt[4]{abcm} \le m$。两边同取四次方：$abcm \le m^4$。再除以 $m > 0$，得$abc \le m^3$，然后开立方。等号成立当且仅当$a = b = c = m$，也就是当$a = b = c$时。
:::

用同样的两步，可以证明均值不等式对任意项数$n$都成立。第一步通过折半，先对$n = 2, 4, 8, 16, \ldots$这些项数证明。第二步对介于这些数之间的项数，用补上若干个平均数的方法来证明，这和@thm:ieq-mean-three的证明一样。@exr:ieq-cauchy-five要求补充$n = 5$的情形。

::: example ex:ieq-cube (一个盒子和一个立方体)
一个盒子的三条边长是 $a$、$b$ 和 $c$，三边之和为 30 厘米。由@thm:ieq-mean-three，体积$abc$不超过$\left(\frac{30}{3}\right)^3 = 1000$ 厘米$^3$，且只有边长为 10 的立方体取到这个最大体积。
:::

## 四个平均数的链

除了算术平均数和几何平均数，实践中还用到两个正数的另外两种平均数$a$和$b$。如下例所示，调和平均数$\frac{2ab}{a + b}$适用于求速率。平方平均数$\sqrt{\frac{a^2 + b^2}{2}}$适用于平方的平均。

::: proposition prop:ieq-four-means (四种平均数)
对于正数$a$和$b$，
$$ \frac{2ab}{a + b} \le \sqrt{ab} \le \frac{a + b}{2} \le \sqrt{\frac{a^2 + b^2}{2}}, $$
当且仅当$a = b$时，每处都取等号。
:::

::: proof
中间的不等式是@thm:ieq-mean。对于左边的不等式，把中间的不等式乘以$\frac{2\sqrt{ab}}{a + b} > 0$：$\frac{2ab}{a + b} \le \sqrt{ab}$。对于右边的不等式，两边都是正数，所以依据@prop:ieq-squares比较它们的平方：
$$ \frac{a^2 + b^2}{2} - \frac{(a + b)^2}{4} = \frac{2a^2 + 2b^2 - a^2 - 2ab - b^2}{4} = \frac{(a - b)^2}{4} \ge 0. $$
每个差值恰好为0当且仅当 $a = b$。
:::

::: example ex:ieq-round-trip (往返行程的平均速度)
一辆车以每小时60公里的速度行驶120公里到一个城镇，然后以每小时40公里的速度返回。去程耗时2小时，返程耗时3小时。因此，往返240公里共耗时5小时，平均速度为每小时48公里，而不是50公里。一般地，对于路程每段为$s$、速度分别为$u$和$v$的情况，平均速度为
$$ \frac{2s}{\frac{s}{u} + \frac{s}{v}} = \frac{2uv}{u + v}, $$
这就是调和平均数。由@prop:ieq-four-means可知，它小于$\frac{u + v}{2}$，除非$u = v$。行程中慢速的部分用的时间更长，因此影响更大。
:::

::: pitfall pit:ieq-mean-negative (仅适用于非负数。)
均值不等式需要非负数。对于$a = b = -1$，几何平均值$\sqrt{1} = 1$大于算术平均值$-1$。同样，$x + \frac{1}{x} \ge 2$对$x > 0$成立，但在$x = -1$处不成立，此时和为$-2$。使用不等式前需检查符号。
:::

::: check chk:ieq-am-gm
1. 求 2 和 18 的平均数与几何平均数，以及 3、9 和 27 的平均数与几何平均数。
2. 证明对所有实数$a$和$b$，成立$a^2 + b^2 \ge 2ab$。
3. 小金骑自行车上坡，速度是每小时10公里；沿同一段路下坡，速度是每小时30公里。她的平均速度是多少？
4. 三个非负数的和为12。它们乘积的最大可能值是多少？
:::
