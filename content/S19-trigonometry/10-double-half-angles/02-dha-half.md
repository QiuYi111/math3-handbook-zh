---
title: 平方与半角
---

公式$\cos 2a = 2\cos^2 a - 1$由$\cos a$得出$\cos 2a$。把公式反过来看，就由$\cos 2a$得出$\cos^2 a$。这把平方化成了第一项幂，并给出了半角的余弦。

## 降幂公式

::: proposition prop:dha-power (正弦与余弦的平方)
对于每一个角$a$，
$$ \cos^2 a = \frac{1 + \cos 2a}{2} , \qquad \sin^2 a = \frac{1 - \cos 2a}{2} . $$ {#eq:dha-power}
:::

::: proof
解$\cos 2a = 2\cos^2 a - 1$，求出$\cos^2 a$；再解$\cos 2a = 1 - 2\sin^2 a$，求出$\sin^2 a$。
:::

把正弦或余弦的平方用余弦的二倍角来代替，叫做**降幂**。这样$\cos^2 x$和$\sin^2 x$的图像就容易画了。由@eq:dha-power，$\cos^2 x$是波形$\cos 2x$，高度减半，再向上平移$\frac12$。所以它是一个周期为$\pi$、介于0和1之间的波，如@fig:dha-squares所示。

::: figure fig:dha-squares {fig=s19-dha-squares width=1}
$y = \cos^2 x$与$y = \sin^2 x$的图像。两者都是关于虚线$y = \frac12$、周期为$\pi$的波。它们的和在每一个$x$上都等于1。
:::

::: example ex:dha-fourth (四次方的和)
求$\sin^4 x + \cos^4 x$的最大值和最小值。

和的平方等于$\left(\sin^2 x + \cos^2 x\right)^2 = \sin^4 x + \cos^4 x + 2\sin^2 x \cos^2 x$。左边是1，另有$2\sin^2 x \cos^2 x = \frac12 \sin^2 2x$。用@eq:dha-power，取$a = 2x$，得
$$ \sin^4 x + \cos^4 x = 1 - \frac12 \sin^2 2x = 1 - \frac{1 - \cos 4x}{4} = \frac{3 + \cos 4x}{4} . $$
$\cos 4x$的值从$-1$变到1。所以这个式子从$\frac12$变到1。它在$x = 0$时等于1，在$x = \frac{\pi}{4}$时等于$\frac12$。
:::

## 半角公式

现在把$a = \frac{x}{2}$代入@eq:dha-power。于是得到$\cos^2 \frac{x}{2} = \frac{1 + \cos x}{2}$。要求$\cos\frac{x}{2}$，就要开平方，而且必须选择符号。

::: theorem thm:dha-half (半角公式)
对于每一个角$x$，
$$ \cos\frac{x}{2} = \pm\sqrt{\frac{1 + \cos x}{2}} , \qquad \sin\frac{x}{2} = \pm\sqrt{\frac{1 - \cos x}{2}} . $$ {#eq:dha-half}
符号取$\cos\frac{x}{2}$或$\sin\frac{x}{2}$的符号。它取决于角$\frac{x}{2}$落在圆的哪一象限。
:::

::: proof
把$a = \frac{x}{2}$代入@eq:dha-power，得到两边平方相等。平方相等的两个数，要么相等，要么互为相反数。
:::

这些就是**半角公式**。只要知道一个角的余弦，就能由此求出其一半的正弦、余弦的精确值。

::: example ex:dha-15 (再看$15^\circ$的余弦)
角$15^\circ$是$30^\circ$的一半，而且是锐角，所以它的余弦为正：
$$ \cos 15^\circ = \sqrt{\frac{1 + \frac{\sqrt3}{2}}{2}} = \sqrt{\frac{2 + \sqrt3}{4}} = \frac{\sqrt{2 + \sqrt3}}{2} . $$
第二章（@prop:spa-fifteen）和第九章（@ex:afm-cos-15）都得出了$\cos 15^\circ = \frac{\sqrt6 + \sqrt2}{4}$。这两个数相等：$\frac{\sqrt6 + \sqrt2}{4}$的平方是$\frac{6 + 2\sqrt{12} + 2}{16} = \frac{2 + \sqrt3}{4}$，而且这两个数都是正数。
:::

::: example ex:dha-sign (选择符号)
设$\cos x = -\frac{7}{25}$，且$\pi < x < \frac{3\pi}{2}$。求$\sin\frac{x}{2}$和$\cos\frac{x}{2}$。

把界限减半：$\frac{\pi}{2} < \frac{x}{2} < \frac{3\pi}{4}$。所以$\frac{x}{2}$在第二象限，那里正弦为正，余弦为负：
$$ \sin\frac{x}{2} = \sqrt{\frac{1 + \frac{7}{25}}{2}} = \sqrt{\frac{16}{25}} = \frac45 , \qquad \cos\frac{x}{2} = -\sqrt{\frac{1 - \frac{7}{25}}{2}} = -\sqrt{\frac{9}{25}} = -\frac35 . $$
检验：$2\cos^2\frac{x}{2} - 1 = \frac{18}{25} - 1 = -\frac{7}{25}$。
:::

::: pitfall pit:dha-half-sign (半角的符号)
$\cos x$的值不能决定$\cos\frac{x}{2}$的符号。当$x = 60^\circ$和当$x = 300^\circ$时，都有$\cos x = \frac12$。但$\cos 30^\circ = \frac{\sqrt3}{2}$，而$\cos 150^\circ = -\frac{\sqrt3}{2}$。你需要知道$x$在哪里，而不只是它的余弦。
:::

## 半角的正切

半角正切有一个不含平方根且无需选择符号的公式。

::: proposition prop:dha-tan-half (半角的正切)
如果$\cos\frac{x}{2} \ne 0$，那么
$$ \tan\frac{x}{2} = \frac{\sin x}{1 + \cos x} . $$ {#eq:dha-tan-half}
如果还有$\sin x \ne 0$，那么$\tan\frac{x}{2} = \frac{1 - \cos x}{\sin x}$。
:::

::: proof
令$b = \frac{x}{2}$。由@eq:dha-double得$\sin x = 2\sin b \cos b$，并得$1 + \cos x = 2\cos^2 b$和$1 - \cos x = 2\sin^2 b$。所以
$$ \frac{\sin x}{1 + \cos x} = \frac{2\sin b \cos b}{2\cos^2 b} = \frac{\sin b}{\cos b} = \tan b , \qquad \frac{1 - \cos x}{\sin x} = \frac{2\sin^2 b}{2\sin b \cos b} = \tan b . $$
在第一个商中，$\cos b \ne 0$；在第二个商中，同样$\sin b \ne 0$，因为$\sin x \ne 0$。
:::

@fig:dha-half在单位圆中展示了第一个公式，其中$0 < x < \pi$。设$P$是角$x$所对的点，并设$A = (-1, 0)$。三角形$AOP$是等腰三角形，因为$OA = OP = 1$。在$O$处的角$x$是这个三角形的一个外角，所以它等于在$A$和$P$处两个相等的角之和。所以线段$AP$与$x$轴成$\frac{x}{2}$的角。它的斜率等于高度$\sin x$除以水平距离$1 + \cos x$。这就是第2章中@lem:spa-half的作图法，现在放到单位圆中，对大于$90^\circ$的角也同样适用。

::: figure fig:dha-half {fig=s19-dha-half width=0.7}
角$x$上的点$P$和点$A = (-1, 0)$。线段$AP$与$x$轴成$\frac{x}{2}$的角。在直角三角形$AHP$中，两条直角边是$AH = 1 + \cos x$和$PH = \sin x$。
:::

::: example ex:dha-tan-15 (两条切线)
取$x = 30^\circ$并用第二个公式，得$\tan 15^\circ = \frac{1 - \frac{\sqrt3}{2}}{\frac12} = 2 - \sqrt3 \approx 0.268$。取$x = 45^\circ$，得$\tan 22.5^\circ = \frac{1 - \frac{\sqrt2}{2}}{\frac{\sqrt2}{2}} = \sqrt2 - 1 \approx 0.414$。两者都与第二章（@eq:spa-tan-22）一致，而且这里不用画任何三角形。
:::

::: check chk:dha-half
1. 把$\sin^2 3x$和$\cos^2\frac{x}{2}$写成余弦的一次幂。
2. 求$\sin 22.5^\circ$和$\cos 22.5^\circ$的精确值。
3. 设$\cos x = \frac{1}{9}$，且$\frac{3\pi}{2} < x < 2\pi$。求$\sin\frac{x}{2}$和$\cos\frac{x}{2}$。
:::
