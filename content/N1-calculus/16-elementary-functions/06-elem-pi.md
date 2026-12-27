---
title: 圆周率
---

在学校，$\pi$是圆的周长与其直径的比值。这需要曲线的长度，而我们目前没有。但$\pi$也出现在正弦和余弦中：在学校，$\cos(\pi/2) = 0$，而$\pi/2$是余弦的第一个正零点。我们将这一点反过来，用它作为定义。首先我们必须证明余弦确实有第一个正零点。

::: theorem thm:pi-well-defined (余弦的第一个零点)
余弦函数在区间$[0, 2]$内恰好有一个零点$z$，并且当$0 \le x < z$时$\cos x > 0$。此外$\sqrt 2 < z < 1.5925$。
:::

::: proof
由@eq:elem-sin-cos-bounds得$\cos 2 \le 1 - 2 + \tfrac{16}{24} = -\tfrac13 < 0$，而$\cos 0 = 1 > 0$。余弦函数连续，所以由@thm:intermediate-value可知它在$(0, 2)$内有一个零点。

对于$0 < x \le 2$，@eq:elem-sin-cos-bounds给出$\sin x \ge x - x^3/6 = x(1 - x^2/6) \ge x(1 - \tfrac46) > 0$。所以$\cos' = -\sin < 0$在$(0, 2]$上成立，且由@prop:derivative-sign-monotone可知余弦函数在$[0, 2]$上严格递减。因此它在$z$处仅有唯一零点，且在$[0, z)$上为正。

对于界限，$\cos \sqrt 2 \ge 1 - \tfrac22 = 0$，事实上$\cos \sqrt 2 > 0$，因为在交错级数中，项$x^4/24$大于下一项。余弦函数递减，所以$z > \sqrt 2$。四次式$1 - x^2/2 + x^4/24$在$[0, 2]$内的零点是$x^2 = 6 - 2\sqrt 3$，即$x = 1.59245$，它是$\cos$的一个上界。因此$\cos 1.5925 < 0$，且$z < 1.5925$。
:::

::: lean thm:pi-well-defined
:::

::: definition def:pi (圆周率)
圆周率 **pi** 是$\pi = 2z$，其中$z$是余弦函数在$[0, 2]$内的零点（由@thm:pi-well-defined保证）。因此$\cos(\pi/2) = 0$，且$2.828 < \pi < 3.185$。
:::

@fig:elem-first-zero-cos展示了证明过程：余弦级数的两个部分和将其零点夹在中间。级数再增加两项，同样可得$1.56990 < \pi/2 < 1.57083$，因此$3.1398 < \pi < 3.1417$。真实值为$\pi = 3.14159265\dots$。

::: figure fig:elem-first-zero-cos {fig=n1-first-zero-cos width=0.8}
在$[0, 2]$上，余弦（颜色）位于其级数的部分和$1 - x^2/2$（虚线）与$1 - x^2/2 + x^4/24$（点线）之间。它们的零点$\sqrt 2 = 1.41421$和$1.59245$夹住了余弦的零点$\pi/2 = 1.57080$。
:::

## 周期性

由余弦的零点，我们得到所有熟悉的值。由@prop:sin-sq-add-cos-sq，$\sin^2(\pi/2) = 1$，再由上述证明及$\sin(\pi/2) > 0$，得$\sin(\pi/2) = 1$。取$y = \pi/2$的和角公式给出
$$ \sin\Bigl(x + \frac\pi2\Bigr) = \cos x , \qquad \cos\Bigl(x + \frac\pi2\Bigr) = -\sin x . $$ {#eq:elem-quarter-turn}
应用两次和四次：
$$ \sin(x + \pi) = -\sin x , \quad \cos(x + \pi) = -\cos x , \quad \sin(x + 2\pi) = \sin x , \quad \cos(x + 2\pi) = \cos x . $$ {#eq:elem-periodic}

::: proposition prop:elem-periodic (周期与零点)
1. $\sin$和$\cos$具有周期$2\pi$，且没有更小的正周期。
2. $\sin x = 0$当且仅当 $x = k\pi$对某个整数 $k$成立，且 $\cos x = 0$当且仅当 $x = \pi/2 + k\pi$。
3. $\sin \pi = 0$，$\cos \pi = -1$，$\sin(3\pi/2) = -1$和$\cos(3\pi/2) = 0$。
:::

::: proof
第三部分由@eq:elem-quarter-turn取$x = \pi/2$和$x = \pi$得到。对于第二部分：余弦是偶函数，且在$[0, \pi/2)$上为正，所以在$(-\pi/2, \pi/2)$上也为正。由于由@eq:elem-quarter-turn得$\sin x = \cos(x - \pi/2)$，正弦在$(0, \pi)$上为正。由$\sin(x + \pi) = -\sin x$，它在$(\pi, 2\pi)$上为负。所以在$[0, 2\pi)$内，正弦仅在0和$\pi$处为零，由周期性可知，它的零点是$k\pi$。$\cos x = \sin(x + \pi/2)$的零点由此得出。对于第一部分，周期$2\pi$在@eq:elem-periodic内。若$p > 0$是$\sin$的周期，则$\sin p = \sin 0 = 0$，因此$p = k\pi$且$k \ge 1$。对于$p = \pi$，$\sin(x + \pi) = -\sin x$与$\sin x$在$x = \pi/2$处不同；所以$p \ge 2\pi$。余弦同理。
:::

@fig:elem-sin-cos展示了这两个函数在两个周期内的图像。$\cos$的图像是将$\sin$的图像向左平移$\pi/2$得到的，即@eq:elem-quarter-turn。

::: figure fig:elem-sin-cos {fig=n1-sin-cos width=1}
$\sin x$（实线）和$\cos x$（虚线）在$[-2\pi, 2\pi]$上的图像，由它们的级数算出。正弦的零点是$\pi$的倍数，余弦的零点是$\pi/2$的奇数倍。
:::

## 圆

点$(\cos t, \sin t)$位于单位圆$x^2 + y^2 = 1$上，由@prop:sin-sq-add-cos-sq可知。当$t$从0变化到$2\pi$时，该点绕圆周运行一周。

::: proposition prop:elem-circle (单位圆)
对于满足$a^2 + b^2 = 1$的每个点$(a, b)$，恰有一个$t \in [0, 2\pi)$使$(\cos t, \sin t) = (a, b)$。
:::

::: proof
在$[0, \pi]$上，余弦函数连续且严格递减，因为在$(0, \pi)$上$\cos' = -\sin < 0$，并且它从$\cos 0 = 1$降到$\cos \pi = -1$。所以恰有一个$s \in [0, \pi]$使$\cos s = a$，且$\sin s = \sqrt{1 - a^2} = |b|$，因为$\sin s \ge 0$。若$b \ge 0$，取$t = s$。若$b < 0$，则$s \ne 0, \pi$；取$t = 2\pi - s \in (\pi, 2\pi)$，其中$\cos t = \cos s = a$且$\sin t = -\sin s = b$。关于唯一性：$t \in [0, \pi]$满足$\sin t \ge 0$，并且是$\cos t = a$的不动点；$t \in (\pi, 2\pi)$满足$\sin t < 0$，而$2\pi - t \in (0, \pi)$是$\cos(2\pi - t) = a$的不动点。
:::

@fig:elem-unit-circle展示了$t = 1$取$(\cos 1, \sin 1) = (0.5403, 0.8415)$时的点。在 N2 中，我们计算从$(1, 0)$到$(\cos t, \sin t)$的圆弧长度，得到$t$。于是$t$是以弧度计的角度，单位圆的周长是$2\pi$，学校中$\pi$的定义与我们的定义一致。在此之前，角度就是$t$对@prop:elem-circle的值。

::: figure fig:elem-unit-circle {fig=n1-unit-circle width=0.5}
单位圆上的点$(\cos t, \sin t)$，其中$t = k\pi/6$，$k = 0, \dots, 11$，以及$t = 1$对应的点。它的水平直角边长为$\cos 1$，竖直直角边长为$\sin 1$。
:::

## 计算正弦

@alg:exp-series的方法对正弦同样适用，只需把周期换成$\ln 2$。写出$x = k\pi/2 + r$，其中$k$是整数，且$|r| \le \pi/4$。于是把@eq:elem-quarter-turn应用$k$次，可得$\sin x$等于$\sin r$、$\cos r$、$-\sin r$、$-\cos r$之一，取决于$k$除以4的余数。

::: algorithm alg:sin-series (用范围缩减和级数计算正弦)
1. 输入：一个实数$x$
2. 设$k$为最接近$x/(\pi/2)$的整数，并设$r = x - k\pi/2$，于是$|r| \le \pi/4$。
3. 用各自级数的前12项计算$\sin r$和$\cos r$，从最小项加到最大项。
4. 由$k$除以4的余数，返回$\sin r$、$\cos r$、$-\sin r$或$-\cos r$。
:::

当$|r| \le \pi/4$时，被舍去的首项不超过$(\pi/4)^{24}/24! = 4.9 \times 10^{-27}$。Go 函数`Sin`把$\pi/2$存成三个`float64`数之和，理由与$\ln 2$相同。

```go file=examples/N1/elementary/elementary.go region=sin
k := math.Round(x / (math.Pi / 2)) // x = k pi/2 + r with |r| <= pi/4
r := ((x - k*pio2A) - k*pio2B) - k*pio2C
s, c := sinCosSeries(r)
switch int(math.Mod(k, 4)+4) % 4 {
case 0:
    return s // sin(r)
case 1:
    return c // sin(r + pi/2) = cos r
case 2:
    return -s // sin(r + pi) = -sin r
default:
    return -c // sin(r + 3pi/2) = -cos r
}
```

测试在$[-10^5, 10^5]$中约200000个点上比较`Sin`与`math.Sin`，最大误差为最后一位的1个单位。部分数值如下：

| $x$ | $k$ | $k \bmod 4$ | `Sin(x)` | 单位偏移 `math.Sin` |
| ------ | ------ | -------- | ------------------------- | -------------- |
| 1 | 1 | 1 | $0.8414709848078965$ | 0 |
| 2 | 1 | 1 | $0.90929742682568171$ | 1 |
| 10 | 6 | 2 | $-0.54402111088936989$ | 0 |
| 100 | 64 | 0 | $-0.50636564110975879$ | 0 |
| 1000 | 637 | 1 | $0.82687954053200263$ | 0 |

::: check chk:elem-pi
1. 使用@eq:elem-quarter-turn求$\sin(5\pi/2)$和$\cos(7\pi/2)$。
2. 为什么$\sin x > 0$成立于$0 < x \le 2$？证明中哪一个不等式表明了这一点？
3. 对于$x = 10$，求@alg:sin-series的$r$，并检验$\sin 10 = -\sin r$。
:::
