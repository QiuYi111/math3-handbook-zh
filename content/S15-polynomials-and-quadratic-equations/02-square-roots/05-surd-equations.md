---
title: 方程 $x^2 = c$
---

一块正方形地砖的面积是 20 平方厘米。它的边长 $s$满足 $s^2 = 20$，因此为 $s = \sqrt{20} = 2\sqrt{5} \approx 4.47$ 厘米。现在将地砖放下，提出一个仅关于数字的问题：哪些数 $x$ 满足 $x^2 = 20$？数 $2\sqrt{5}$ 满足，$-2\sqrt{5}$ 也满足，因为 $\left(-2\sqrt{5}\right)^2 = 4 \cdot 5 = 20$。还有其他这样的数吗？

## 两个、一个或没有解

::: proposition prop:surd-square-equation (方程 $x^2 = c$)
设$c$是一个数。

1. 若$c > 0$，方程$x^2 = c$有且仅有两个解，$x = \sqrt{c}$和$x = -\sqrt{c}$。
2. 如果$c = 0$，则有且仅有一个解，$x = 0$。
3. 如果$c < 0$，则无解。
:::

::: proof
第三种情况：每个数的平方要么是0，要么是正数（第一章），因此它不可能等于负数$c$。

第一种情况：首先，两个数都是解：$\left(\sqrt{c}\right)^2 = c$；由偶次幂的符号法则，也有$\left(-\sqrt{c}\right)^2 = \left(\sqrt{c}\right)^2 = c$。它们不同，因为$\sqrt{c} > 0$。接下来，设$x$为任一解。则$|x| \ge 0$，且$|x|^2 = x^2 = c$。由@lem:surd-unique得$|x| = \sqrt{c}$。所以$x = \sqrt{c}$或$x = -\sqrt{c}$，没有其他解。

情况2：0 是一个解。如果 $x^2 = 0$，则 $|x|^2 = 0$；由 @lem:surd-unique 得 $|x| = \sqrt{0} = 0$，且 $x = 0$。
:::

情况1中的两个解只差一个符号。我们把它们合起来写成$x = \pm\sqrt{c}$，读作“正负根号$c$”。符号$\pm$是一种简写，表示两个数：一个带$+$，一个带$-$。

@fig:surd-parabola展示了三种情况。方程$x^2 = c$的解，是$y = x^2$的图像与水平线$y = c$的交点的横坐标。

::: figure fig:surd-parabola {fig=s15-surd-parabola width=0.8}
$y = x^2$的图像与三条水平线。直线$y = 5$与图像交于两点，两点的横坐标分别是$x = \pm\sqrt{5} \approx \pm 2.24$。直线$y = 0$与它在一点相切，该点的横坐标是$x = 0$。直线$y = -2$与它不相交。
:::

::: example ex:surd-square-equation
解方程。

（a）$x^2 = 49$。这里 $c = 49 > 0$，所以 $x = \pm 7$。

（b）$x^2 = 12$。所以 $x = \pm\sqrt{12} = \pm 2\sqrt{3}$。

（c）$3x^2 = 15$。两边都除以 3：$x^2 = 5$，所以 $x = \pm\sqrt{5}$。

（d）$x^2 + 9 = 0$。然后$x^2 = -9$，无解。

（e）$4x^2 - 1 = 0$。然后 $x^2 = \frac{1}{4}$，所以 $x = \pm\frac{1}{2}$。
:::

::: pitfall pit:surd-plus-minus ($\sqrt{9} = \pm 3$？)
不对。数字$\sqrt{9}$是1个数，3，因为平方根永远不为负数。方程$x^2 = 9$有两个解，$x = 3$和$x = -3$。$\pm$来自方程，而不是来自根。写$x = \pm\sqrt{9} = \pm 3$，而不是$\sqrt{9} = \pm 3$。
:::

::: pitfall pit:surd-lose-root ($x = \sqrt{c}$是最终答案吗？)
不对。方程$x^2 = 16$还有一个解$x = -4$。对$x^2 = c$两边开方时，根据@prop:surd-sqrt-square得到的是$|x| = \sqrt{c}$，不是$x = \sqrt{c}$。只有当已知$x \ge 0$时（例如它表示正方形的边长），才舍去负解。
:::

## 移项后的数的平方

同样的方法可以解$(x - h)^2 = c$。我们把$x - h$看作一个未知数$u$。

::: example ex:surd-shifted
解 $(x - 3)^2 = 5$。

令 $u = x - 3$。则 $u^2 = 5$，由 @prop:surd-square-equation 得 $u = \pm\sqrt{5}$。因此 $x - 3 = \sqrt{5}$或 $x - 3 = -\sqrt{5}$。所以 $x = 3 + \sqrt{5}$或 $x = 3 - \sqrt{5}$，记作 $x = 3 \pm \sqrt{5}$。

检验$x = 3 + \sqrt{5}$：$(x - 3)^2 = \left(\sqrt{5}\right)^2 = 5$。检验$3 - \sqrt{5}$的方法相同。

以小数表示，$x \approx 5.24$或$x \approx 0.76$。两个解位于3的两侧，距离均为$\sqrt{5}$（@fig:surd-shifted）。
:::

::: figure fig:surd-shifted {fig=s15-surd-shifted width=0.85}
方程$(x - 3)^2 = 5$的解$3 - \sqrt{5}$和$3 + \sqrt{5}$在数轴上的位置。两者到 3 的距离都是$\sqrt{5} \approx 2.24$，分别在 3 的两侧。
:::

::: example ex:surd-shifted-more
（a）$(x + 2)^2 = 18$。然后 $x + 2 = \pm\sqrt{18} = \pm 3\sqrt{2}$，所以 $x = -2 \pm 3\sqrt{2}$。

（b）$(2x - 1)^2 = 9$。然后 $2x - 1 = \pm 3$。所以 $2x = 4$ 或 $2x = -2$，从而 $x = 2$ 或 $x = -1$。

（c）$(x - 4)^2 + 7 = 0$。然后 $(x - 4)^2 = -7$，无解。

（d）$2(x + 1)^2 = 6$。然后 $(x + 1)^2 = 3$，所以 $x = -1 \pm \sqrt{3}$。
:::

有些方程一开始看起来不像$(x - h)^2 = c$。方程$x^2 - 6x + 9 = 5$其实就是@ex:surd-shifted，因为$x^2 - 6x + 9 = (x - 3)^2$。第七章说明，每个形如$x^2 + bx + c = 0$的方程都能这样化成$(x - h)^2 = k$。第七、八章就是用这种方法解所有二次方程的。

## 表示无理数的长度

方程$x^2 = c$出现在几何中，其中舍去负解。

::: example ex:surd-diagonal
一个正方形的对角线是10厘米。它的边长是多少？设边长为$s$厘米，有$s > 0$。根据勾股定理，$s^2 + s^2 = 10^2$，所以$2s^2 = 100$且$s^2 = 50$。因此边长为$s = \sqrt{50} = 5\sqrt{2} \approx 7.07$厘米。方程的解$-5\sqrt{2}$不是长度。
:::

::: example ex:surd-triangle-height
一个等边三角形的边长为 6 厘米。它的高把三角形分成两个直角三角形，其中直角边一边是 6，另一边是 3。对于高 $h > 0$，我们得到 $h^2 + 3^2 = 6^2$，因此 $h^2 = 27$，$h = \sqrt{27} = 3\sqrt{3} \approx 5.20$ 厘米。该三角形的面积是 $\frac{1}{2} \cdot 6 \cdot 3\sqrt{3} = 9\sqrt{3} \approx 15.6$ 平方厘米。
:::

@fig:surd-line把本章的一些无理数标在数轴上，并标出它们的第一位小数。

::: figure fig:surd-line {fig=s15-surd-line width=1}
数轴上的无理数：$\sqrt{2} \approx 1.41$，$\sqrt{3} \approx 1.73$，$\sqrt{5} \approx 2.24$，$2\sqrt{2} = \sqrt{8} \approx 2.83$，$\sqrt{10} \approx 3.16$和$2\sqrt{3} = \sqrt{12} \approx 3.46$。每个数都介于两个整数之间，如@prop:surd-increasing所示。
:::

::: check chk:surd-equations
1. 解$x^2 = 81$、$x^2 = 32$和$x^2 = -4$。
2. 解$(x + 5)^2 = 7$和$(3x - 2)^2 = 16$。
3. 朋友写下了$\sqrt{25} = \pm 5$。哪里错了？
4. 一个正方形的面积是 72 cm²。求它的边长，结果写成最简根式。
:::
