---
title: 答案与解法
---

## 自我检测

::: answer chk:are-rectangles
1. $\Delta x = \frac12$，所以$L_4 = \frac12(0 + \frac12 + 1 + \frac32) = 1.5$，$R_4 = \frac12(\frac12 + 1 + \frac32 + 2) = 2.5$。三角形的面积是 2，正好是两个和的平均值。
2. $\Delta x = 1$，因此$L_2 = f(0) + f(1) = 1 + 2 = 3$和$R_2 = f(1) + f(2) = 2 + 9 = 11$。函数递增，所以$R_2$大于面积。
3. 差距是$\frac{(8 - 0) \cdot 2}{n} = \frac{16}{n}$，对于$n \ge 1600$而言，最多为$0.01$。
4. $\frac1x$减少，因此左和较大：$L_2 = 1 + \frac12 = 1.5$和$R_2 = \frac12 + \frac13 = 0.833$。
:::

::: answer chk:are-sums
1. $\frac{27}{3} = 9$，于是$\frac{27 - 8}{3} = \frac{19}{3}$。
2. $\frac{16 - 1}{4} = \frac{15}{4}$.
3. $x^2 = 2x + 3$给出$x = -1$和$x = 3$。宽是4，所以面积是$\frac{4^3}{6} = \frac{32}{3}$。
4. 在@prop:are-stretch中取$c = 3$和$t = 2$：从 3 到 6 的面积等于从 1 到 2 的面积。
:::

::: answer chk:are-midpoint-trapezoid
1. $\Delta x = 1$，中点是$\frac12$和$\frac32$，所以$M_2 = \frac18 + \frac{27}{8} = 3.5$。$T_2 = \frac02 + 1 + \frac82 = 5$。$M_2$比面积 4 小，差$0.5$；$T_2$比面积 4 大，多$1$。
2. $T_4 = 1 \cdot \left(\frac32 + 5 + 6 + 6 + \frac42\right) = 20.5$.
3. $\frac{1}{12n^2} < 10^{-6}$ 当且仅当 $n^2 > 83\,333.3$，所以 $n \ge 289$。
4. 图像是一条直线，所以可用@prop:are-lines。按公式$M_1 = 5 \cdot f(2.5) = 5 \cdot 6 = 30$，面积等于梯形$\frac{1 + 11}{2} \cdot 5$的面积。
:::

::: answer chk:are-distance
1. $20 \cdot 30 + 25 \cdot 40 = 1600$米。图像有两个平坦的部分，高度分别为20和25。
2. 利用$\Delta t = 5$、$L_3 = 5(2 + 3 + 5) = 50$和$R_3 = 5(3 + 5 + 6) = 70$。距离在50米到70米之间。
3. 在$t = 2$之前速度为负，轴下方是一个面积为$\frac12 \cdot 2 \cdot 2 = 2$的三角形；之后速度为正，轴上方是一个面积为$\frac12 \cdot 4 \cdot 4 = 8$的三角形。位置变化是$8 - 2 = 6$米，行驶的路程是$8 + 2 = 10$米。
4. 速度在$t = 2$处为0，因此球上升了$\frac12 \cdot 2 \cdot 20 = 20$米。从$t = 2$到$4$期间，速度为负，面积为$\frac12 \cdot 2 \cdot 20 = 20$。在$t = 4$时，球又回到起始高度。
:::

::: answer chk:are-area-function
1. $A(x) = 3(x - 1)$对于$x \ge 1$，是一个矩形。$A(x) = x^2$是一个底边为$x$、高为$2x$的三角形。
2. $\frac{81}{4} - \frac{16}{4} = \frac{65}{4}$.
3. $\frac{(x + h)^2 - x^2}{2h} = \frac{2xh + h^2}{2h} = x + \frac{h}{2}$，它趋近于$x$。
4. $A(2) = 12 - 8 = 4$，因此物体在起点前方4个单位处。从2到$2 + h$的弦的斜率是$\frac{A(2 + h) - 4}{h} = -3h - h^2$，它趋近于0。所以$x = 2$处的速度为0：物体暂停一瞬间，然后$A$减小，因此它开始反向运动。
:::

## 练习题

::: solution exr:are-four-sums
$\Delta x = \frac12$，在$0, \frac12, 1, \frac32, 2$处的值为$1, 1.25, 2, 3.25, 5$。所以$L_4 = \frac12(1 + 1.25 + 2 + 3.25) = 3.75$，$R_4 = \frac12(1.25 + 2 + 3.25 + 5) = 5.75$。$T_4 = 4.75$；用中点值$\frac14, \frac34, \frac54, \frac74$，得$M_4 = \frac12(1.0625 + 1.5625 + 2.5625 + 4.0625) = 4.625$。面积是$\frac83 + 2 = \frac{14}{3} = 4.667$。函数递增且图像向下凸，所以$L_4$和$M_4$小于面积，$R_4$和$T_4$大于面积。
:::

::: solution exr:are-line
$R_n = \frac{b}{n} \sum_{k=1}^{n} \frac{kb}{n} = \frac{b^2}{n^2} \cdot \frac{n(n + 1)}{2} = \frac{b^2}{2}\left(1 + \frac1n\right)$，其中用到@prop:gau-first-n。左和就是右和去掉最后一项$\frac{b}{n} \cdot b$，所以$L_n = \frac{b^2}{2}\left(1 + \frac1n\right) - \frac{b^2}{n} = \frac{b^2}{2}\left(1 - \frac1n\right)$。两者都趋近于$\frac{b^2}{2}$，即底为$b$、高为$b$的三角形的面积。
:::

::: solution exr:are-how-many
(a) 差值是$\frac{e - 1}{n} \le 0.001$；要求$n \ge 1719$。 (b) 函数递减，差值是$\frac{(1 - 0.1) \cdot 9}{n} = \frac{8.1}{n}$，所以取$n \ge 8100$。 (c) 差值是$\frac{(8 - 1) \cdot 1}{n} = \frac7n$，所以取$n \ge 7000$。
:::

::: solution exr:are-areas
(a) $\frac{6^3}{3} = 72$。 (b) $\frac{2^4}{4} = 4$。 (c) $y = x$ 下的三角形减去$x^2$ 下的区域：$\frac12 - \frac13 = \frac16$。 (d) $3x^2 + 2$ 的每个和等于$x^2$ 的对应和的 3 倍再加上$2 \cdot 1$，因为项$2\,\Delta x$加起来等于 2。由@thm:sql-rules知这些和趋近于$3 \cdot \frac13 + 2 = 3$，再用夹逼定理得到面积为 3。
:::

::: solution exr:are-segment
(a) $x^2 = x + 2$ 给出 $x = -1$ 和 $x = 2$，因此宽度为 3，面积是 $\frac{27}{6} = \frac92$。 (b) $x^2 = 4$ 给出 $x = \pm 2$，因此面积是 $\frac{4^3}{6} = \frac{32}{3}$。
:::

::: solution exr:are-braking
速度减小，所以在每2秒的区间内，速度介于两端读数之间。因此距离介于 $R_4 = 2(26 + 20 + 12 + 0) = 116$ 米 和 $L_4 = 2(30 + 26 + 20 + 12) = 176$ 米 之间。梯形和得到 $T_4 = 146$ 米。只有当速度在读数之间始终减小时，这些界限才成立。
:::

::: solution exr:are-negative
设 $a < 0 < b$。关于 $y$轴的反射将位于 $x^2$下方、从 $a$到 0 的区域映射到从 0 到 $-a$的区域，因此其面积为 $\frac{(-a)^3}{3} = -\frac{a^3}{3}$。加上从 0 到 $b$的面积，得到 $\frac{b^3}{3} - \frac{a^3}{3}$。设 $a < b \le 0$。反射将从 $a$到 $b$的区域映射到从 $-b$到 $-a$的区域，其宽度为 $0 \le -b < -a$。其面积为 $\frac{(-a)^3 - (-b)^3}{3} = \frac{b^3 - a^3}{3}$。
:::

::: solution exr:are-sqrt-exact
矩形$[0, 4] \times [0, 2]$的面积为8。函数$y = \sqrt x$的图像将其分割为两部分：图像下方的区域，以及满足$0 \le y \le 2$和$0 \le x \le y^2$的点构成的区域。当交换$x$与$y$的角色时，第二部分变为从0到2在$y^2$下方的区域，其面积为$\frac83$。因此，函数$\sqrt x$下方的面积为$8 - \frac83 = \frac{16}{3}$。
:::

::: solution exr:are-signed-cube
图像在$-1$到0区间位于轴下方，在0到2区间位于轴上方。位于下方的部分是区间0到1内函数$x^3$下方区域关于原点的对称部分，因此其面积为$\frac14$。位于上方的部分面积为$\frac{16}{4} = 4$。有向面积为$4 - \frac14 = \frac{15}{4}$，等于$\frac{16 - 1}{4}$。总面积为$4 + \frac14 = \frac{17}{4}$。
:::

::: solution exr:are-sketch
对于 $0 \le x \le 2$，该区域是一个梯形，其平行边为 2 和 $2 - x$，宽度为 $x$，因此面积为 $A(x) = \frac{(2 + 2 - x)\,x}{2} = 2x - \frac{x^2}{2}$。对于 $2 < x \le 4$，位于轴下方的三角形面积为 $\frac{(x - 2)^2}{2}$，因此面积为 $A(x) = 2 - \frac{(x - 2)^2}{2} = 2x - \frac{x^2}{2}$。图形是一段抛物线的拱形。$A$ 在 $[0, 2]$ 上递增，此时 $f > 0$ 增加面积，而在 $[2, 4]$ 上递减，此时 $f < 0$ 减去面积。它在 $x = 2$ 处达到最大值，面积为 $A(2) = 2$，且为 $A(4) = 0$。
:::

::: hint exr:are-simpson
对四个幂次分别计算左右两边。在最后一部分，注意面积、各项的和与规则，都满足函数的倍数与和的规律。
:::

::: solution exr:are-simpson
对于$f = 1$：$\frac b6(1 + 4 + 1) = b$。对于$f = x$：$\frac b6\left(0 + 2b + b\right) = \frac{b^2}{2}$。对于$f = x^2$：$\frac b6\left(0 + b^2 + b^2\right) = \frac{b^3}{3}$。对于$f = x^3$：$\frac b6\left(0 + \frac{b^3}{2} + b^3\right) = \frac{b^4}{4}$。四者均与@thm:are-powers一致。对于$f = px^3 + qx^2 + rx + s$，$f$的每一个左和或右和，都等于$p$倍的$x^3$之和，加上$q$倍的$x^2$之和，依此类推。由@thm:sql-rules可知，$f$的面积为$p\frac{b^4}{4} + q\frac{b^3}{3} + r\frac{b^2}{2} + sb$。规则$\frac b6\left(f(0) + 4f\left(\frac b2\right) + f(b)\right)$也按同样方式拆分，因此得到相同的数值。
:::

::: hint exr:are-fourth
把右和写成$\frac{b^5}{n^5}$乘以四次方之和，再把公式中的每一项都除以$n$。
:::

::: solution exr:are-fourth
$R_n = \frac{b}{n} \sum_{k=1}^{n} \frac{k^4 b^4}{n^4} = \frac{b^5}{30}\left(1 + \frac1n\right)\left(2 + \frac1n\right)\left(3 + \frac3n - \frac{1}{n^2}\right)$，它趋近于$\frac{b^5}{30} \cdot 1 \cdot 2 \cdot 3 = \frac{b^5}{5}$。左和为$L_n = R_n - \frac{b^5}{n}$，极限相同。由@prop:are-between和夹逼定理，面积为$\frac{b^5}{5}$。代入$b = 2$和$b = 1$，就得到@ex:are-fourth-power的面积$\frac{31}{5}$。
:::

::: hint exr:are-log3
$\frac1x$的图像向上弯曲，因此由@sec:are-midpoint-trapezoid可知哪个和偏小。
:::

::: solution exr:are-log3
$\Delta x = \frac12$。中点为$1.25, 1.75, 2.25, 2.75$，所以$M_4 = \frac12(0.8 + 0.5714 + 0.4444 + 0.3636) = 1.0898$。两端点给出$T_4 = \frac12\left(\frac12 + \frac23 + \frac12 + \frac25 + \frac16\right) = 1.1167$。图像向上弯曲，所以$M_4 \le \ln 3 \le T_4$，而确实$\ln 3 = 1.0986$。从1到9的区域由从1到3的区域和从3到9的区域组成。由@prop:are-stretch，取$c = 3$和$t = 3$，第二块与第一块面积相同。
:::

::: hint exr:are-harmonic
$H_n$是$\frac1x$在$[1, n + 1]$上、每个条带宽为1的左和，$H_n - 1$是$[1, n]$上的右和。
:::

::: solution exr:are-harmonic
函数$\frac1x$递减，因此由@prop:are-between可知，$[1, n + 1]$上的左和至少等于面积：$H_n \ge \ln(n + 1)$。它严格更大，因为第一个矩形高出曲线。右和$[1, n]$上至多等于面积：$\frac12 + \dots + \frac1n \le \ln n$，所以$H_n \le 1 + \ln n$。给定水平$M$，当$\ln(n + 1) > M$时，有$n + 1 > e^M$，所以$H_n \to \infty$。对于$n = 1000$：$6.909 < H_{1000} \le 7.908$。事实上$H_{1000} = 7.485$。
:::

::: hint exr:are-circle
该函数在$[0, 1]$上从1递减到0，所以左和与右和的差为$\frac1n$；对于$\pi$，这个差为$\frac4n$。
:::

::: solution exr:are-circle
$\frac14, \frac12, \frac34, 1$处的值为$0.9682, 0.8660, 0.6614, 0$。所以$R_4 = \frac14 \cdot 2.4956 = 0.6239$，$L_4 = R_4 + \frac14 = 0.8739$。乘以4得$2.496 < \pi < 3.496$。$\pi$的差为$\frac4n \le 0.01$，这要求$n \ge 400$。图像向下弯曲，因此中点和偏大，但更接近：$4M_4 = 3.184$和$4M_{20} = 3.1454$。这里它的误差比$\frac{1}{n^2}$缩小得更慢，因为圆在$x = 1$处有竖直切线。
:::

::: hint exr:are-exp
右和为$h\left(e^h + e^{2h} + \dots + e^{nh}\right)$，是公比为$e^h$的等比数列。@prop:enum-chord夹在$e^h$和$\frac{e^h - 1}{h}$之间。
:::

::: solution exr:are-exp
取$h = \frac1n$，则$R_n = h \sum_{k=1}^{n} e^{kh} = h\,e^h \cdot \frac{e^{nh} - 1}{e^h - 1} = (e - 1) \cdot \frac{h\,e^h}{e^h - 1}$，因为$e^{nh} = e$。由@prop:enum-chord，当$n \ge 2$时，$1 + h < e^h < \frac{1}{1 - h}$，所以由夹逼定理得$e^h \to 1$。又$1 < \frac{e^h - 1}{h} < \frac{1}{1 - h}$，所以$\frac{e^h - 1}{h} \to 1$。由@thm:sql-rules，$R_n \to (e - 1) \cdot \frac{1}{1} = e - 1$。左和为$R_n - (e - 1)h$，极限相同，所以面积为$e - 1$。从0起的面积函数为$e^x - 1$，由@thm:are-slope-height，它在$x$处的斜率为$e^x$，即曲线的高度。
:::
