---
title: 利萨如曲线
---

悬挂一个能朝任意方向摆动的单摆，把它拉到一边，再推一下让它松手。它会同时在两个方向上来回摆动，轨迹是一个椭圆。现在让两个方向以不同的速率摆动，例如把单摆挂在另一个单摆下面。轨迹就变成一条在矩形内来回缠绕的曲线。每个坐标都是一列波，曲线是两列相互垂直的波的叠加。

::: definition def:pmc-lissajous (利萨如曲线)
设$a > 0$、$b > 0$和$\varphi$为实数。频率为$a$和$b$、相位为$\varphi$的**利萨如曲线**是
$$ x = \sin(at + \varphi), \qquad y = \sin(bt). $$
:::

两个坐标都在$-1$和1之间，所以曲线始终在正方形$-1 \le x \le 1$、$-1 \le y \le 1$内。数$a$表示$x$来回摆动的次数，$b$表示$y$摆动的次数。通过@sec:nfo-transformations中的伸缩，其他尺寸和其他平移也能得到同样形状的矩形内的曲线。

## 频率相等

当$a = b = 1$时，曲线$x = \sin(t + \varphi)$，$y = \sin t$是线段、椭圆或圆，取决于$\varphi$。当$\varphi = 0$时，它是$x = y$：点在正方形的对角线上来回移动。当$\varphi = \frac{\pi}{2}$时，它是$x = \cos t$，$y = \sin t$，即单位圆。介于两者之间时，得到椭圆。

::: proposition prop:pmc-equal (相等的频率形成一个椭圆。)
点$x = \sin(t + \varphi)$，$y = \sin t$在这条曲线上
$$ x^2 - 2xy\cos\varphi + y^2 = \sin^2\varphi. $$
:::

::: proof
由和角公式，$x = \sin t\cos\varphi + \cos t\sin\varphi = y\cos\varphi + \cos t\sin\varphi$。所以$x - y\cos\varphi = \cos t\sin\varphi$，且$y\sin\varphi = \sin t\sin\varphi$。两式平方后相加：
$$ (x - y\cos\varphi)^2 + y^2\sin^2\varphi = \sin^2\varphi. $$
展开第一个平方，并利用$\cos^2\varphi + \sin^2\varphi = 1$，就得到结果。
:::

当$\varphi = \frac{\pi}{4}$时，这是$x^2 - \sqrt{2}\,xy + y^2 = \frac{1}{2}$。其中含有一个$xy$项，且$B^2 - 4AC = 2 - 4 < 0$，所以根据@sec:con-general末尾的规则，它是一个倾斜$45^\circ$的椭圆。它是@fig:pmc-lissajous中的第一条曲线。

::: figure fig:pmc-lissajous {fig=s24-pmc-lissajous width=0.95}
正方形$-1 \le x, y \le 1$中的四条利萨如曲线$x = \sin(at + \varphi)$、$y = \sin(bt)$。(a) $a = b = 1$，$\varphi = \frac{\pi}{4}$：椭圆。(b) $a = 1$，$b = 2$，$\varphi = 0$：8字形。(c) $a = 3$，$b = 2$，$\varphi = 0$。(d) $a = 3$，$b = 4$，$\varphi = \frac{\pi}{4}$。每条曲线接触左边和右边各$a$次，接触顶部和底部各$b$次。
:::

## 比值 1 : 2

当$b = 2a$时，竖直波的速度是水平波的两倍。相位会大大改变形状。为了便于使用倍角公式，把曲线写成$x = \cos t$，$y = \cos(2t + \varphi)$。这相当于把时钟的起点改在另一时刻，是同一种曲线。图@fig:pmc-phases展示了三个相位。

当$\varphi = 0$时，曲线是$x = \cos t$，$y = \cos 2t$，是@ex:pmc-double中抛物线$y = 2x^2 - 1$上的一段弧，来回描出。当$\varphi = \frac{\pi}{2}$时，它是$y = \cos\left(2t + \frac{\pi}{2}\right) = -\sin 2t = -2\sin t\cos t$。平方得
$$ y^2 = 4x^2(1 - x^2), $$
这是8字形曲线，在原点处自交。在两者之间的相位，曲线是一个自交一次的闭合环。

::: figure fig:pmc-phases {fig=s24-pmc-phases width=0.95}
曲线$x = \cos t$、$y = \cos(2t + \varphi)$在三个相位下的形状。(a) $\varphi = 0$：抛物线$y = 2x^2 - 1$的一段弧，来回描出。(b) $\varphi = \frac{\pi}{4}$。(c) $\varphi = \frac{\pi}{2}$：8字形曲线$y^2 = 4x^2(1 - x^2)$。
:::

## 曲线什么时候闭合？

如果点以同样的方式回到起点，并且从那时起不断重复，曲线$x = \sin(at + \varphi)$，$y = \sin(bt)$就闭合了。每个坐标都是周期的：由@thm:wav-sinusoid可知，$x$的周期是$\frac{2\pi}{a}$，$y$的周期是$\frac{2\pi}{b}$。当$T$同时是两者的周期时，曲线在时间$T > 0$处重复。

::: proposition prop:pmc-closed (有理比值使曲线闭合)
设$\frac{a}{b} = \frac{p}{q}$，其中$p$和$q$是互质的正整数。那么利萨如曲线重复出现，周期为
$$ T = \frac{2\pi p}{a} = \frac{2\pi q}{b}. $$
在一个周期内，$x$恰好$p$次取值1，恰好$p$次取值$-1$；$y$对1和$-1$这两个值各恰好取$q$次。
:::

::: proof
由$\frac{a}{b} = \frac{p}{q}$得$qa = pb$，所以$\frac{2\pi p}{a} = \frac{2\pi q}{b}$。时间$T$是$x$的$p$个周期，也是$y$的$q$个周期。所以两个坐标在$t$和$t + T$处取相同的值。

在时间区间$t_0 \le t < t_0 + T$内，角$at + \varphi$经过一个长度为$aT = 2\pi p$的区间，其中恰好有$p$个形如$\frac{\pi}{2} + 2\pi k$的数，以及$p$个形如$-\frac{\pi}{2} + 2\pi k$的数。在这些点上，正弦为1和$-1$。同理，$bt$经过一个长度为$bT = 2\pi q$的区间。
:::

这个命题说明了利萨如曲线的用途。示波器用一个电信号让光点左右移动，用另一个电信号让它上下移动，从而画出曲线。如果两个信号都是波，屏幕上就显示一条利萨如曲线。数一数它接触矩形一个竖直边和一个水平边的次数：次数之比就是频率之比$a : b$。

::: example ex:pmc-oscilloscope (比较两个频率)
示波器的水平信号频率是300赫兹。屏幕上的曲线触及右边3次，触及顶部4次。所以$\frac{a}{b} = \frac{3}{4}$，竖直信号的频率是$300 \cdot \frac{4}{3} = 400$赫兹。这是图@fig:pmc-lissajous中的曲线 (d)。
:::

::: pitfall pit:pmc-retraced (来回描出的曲线，接触次数更少)
对某些相位，曲线沿着一段弧来回运动，如@fig:pmc-phases(a) 所示。这时弧的两端位于正方形的角上，接触一条边也同时接触顶边或底边，所以在图上数接触次数可能得到错误的比值。把相位稍微改变一点，曲线就会张开成一个环，环上的接触次数就可以数清了。
:::

若$\frac{a}{b}$是无理数，则不存在时间$T > 0$同时是两个坐标的周期，曲线永不闭合。它一直缠绕下去，填满正方形越来越多的部分。@exr:pmc-never-closes证明了其中一部分。

::: check chk:pmc-lissajous
1. 哪条曲线是$x = \sin\left(t + \frac{\pi}{2}\right)$，$y = \sin t$？
2. 求$x = \sin 4t$，$y = \sin 6t$的周期。
3. $x = \sin 2t$，$y = \sin 5t$在一个周期内各接触其正方形的右边和顶部多少次？
4. 示波器显示的曲线触及右边4次，触及顶部3次。水平信号的频率是200赫兹。竖直信号的频率是多少？
:::
