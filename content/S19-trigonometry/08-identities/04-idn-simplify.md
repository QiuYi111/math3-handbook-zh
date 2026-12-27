---
title: 运用恒等式
---

恒等式是工具。用它们可以把一个表达式写得更简洁，也可以求函数的最大值和最小值。它们还能把含参数的曲线描述，化为关于$x$和$y$的方程。本节将分别做这些事。

## 化简

化简表达式时，尽量只保留少数几个三角函数，并运用已知的恒等式。@prop:rad-symmetry中的规则可以把函数内部的$-x$、$\pi - x$、$\frac{\pi}{2} - x$等去掉。

::: example ex:idn-simplify (三个化简例子)
(a) 对$\cos x \ne 0$：$\dfrac{1 - \sin^2 x}{\cos x} = \dfrac{\cos^2 x}{\cos x} = \cos x$。

(b) 对每一个$x$：$\sin(\pi - x)\sin x + \cos(-x)\cos(2\pi - x) = \sin x \cdot \sin x + \cos x \cdot \cos x = 1$。这里$\sin(\pi - x) = \sin x$，$\cos(-x) = \cos x$，$\cos(2\pi - x) = \cos(-x) = \cos x$。

(c) 对$\cos x \ne 0$：$\cos^2 x\,(1 + \tan^2 x) = \cos^2 x \cdot \dfrac{1}{\cos^2 x} = 1$，由@eq:idn-tangent。
:::

## 函数的值域

::: proposition prop:idn-fourth (四次方之和)
对每一个$x$，
$$ \sin^4 x + \cos^4 x = 1 - 2\sin^2 x\cos^2 x , $$
$\sin^4 x + \cos^4 x$的值介于$\frac12$与1之间。$\frac12$的值在$x = \frac{\pi}{4}$处达到，1在$x = 0$处达到。
:::

::: proof
把勾股恒等式两边平方：
$$ 1 = (\sin^2 x + \cos^2 x)^2 = \sin^4 x + 2\sin^2 x\cos^2 x + \cos^4 x . $$
由此得到公式。现在令$s = \sin^2 x$，则$\cos^2 x = 1 - s$，其中$0 \le s \le 1$。于是$\sin^2 x\cos^2 x = s(1 - s)$。它不为负，且
$$ \frac14 - s(1 - s) = s^2 - s + \frac14 = \left(s - \frac12\right)^2 \ge 0 . $$
所以$0 \le \sin^2 x\cos^2 x \le \frac14$，$\frac12 \le 1 - 2\sin^2 x\cos^2 x \le 1$。在$x = \frac{\pi}{4}$处，$s = \frac12$，值为$\frac12$。在$x = 0$处，$s = 0$，值为1。
:::

@fig:idn-fourth画出了图像。它是介于$\frac12$与1之间的波，周期为$\frac{\pi}{2}$。用第十章的公式，它可化为正弦型函数$\frac34 + \frac14\cos 4x$。

::: figure fig:idn-fourth {fig=s19-idn-fourth width=0.75}
$y = \sin^4 x + \cos^4 x$的图像。它位于虚线$y = \frac12$和$y = 1$之间。
:::

## 消去参数

平面上运动的点，可以用关于时间$t$的两个函数来描述：$x = f(t)$和$y = g(t)$。变量$t$是参数。通常可以用一个恒等式消去$t$，得到关于$x$和$y$的一个方程，用来表示路径。

::: example ex:idn-ellipse (一条椭圆形路径)
一个点运动，在时刻$t$位于$(3\cos t, 2\sin t)$。求它的轨迹方程。

我们有$\frac{x}{3} = \cos t$和$\frac{y}{2} = \sin t$。由@eq:idn-pythagorean得，
$$ \frac{x^2}{9} + \frac{y^2}{4} = \cos^2 t + \sin^2 t = 1 . $$
反过来，设$(x, y)$满足这个方程。则$\left(\frac{x}{3}\right)^2 + \left(\frac{y}{2}\right)^2 = 1$，而@prop:idn-converse给出一个$t$，其中$\frac{x}{3} = \cos t$且$\frac{y}{2} = \sin t$。因此，这条路径恰好是满足$\frac{x^2}{9} + \frac{y^2}{4} = 1$的点的集合。它就是把单位圆沿$x$轴方向拉伸3倍、沿$y$轴方向拉伸2倍得到的，如@fig:idn-ellipse所示。这条曲线是椭圆，你在学习圆锥曲线时会再次见到它。
:::

::: figure fig:idn-ellipse {fig=s19-idn-ellipse width=0.55}
点$(3\cos t, 2\sin t)$的轨迹，其中含单位圆。
:::

## 一个方程

恒等式也能将包含两个函数的方程转化为仅含一个函数的方程。第12章研究一般三角方程。以下是一个例子。

::: example ex:idn-equation (一个函数而不是两个)
求所有满足$0 \le x < 2\pi$且使$2\sin^2 x + \cos x = 1$成立的$x$。

将$\sin^2 x$替换为$1 - \cos^2 x$：$2 - 2\cos^2 x + \cos x = 1$，即$2\cos^2 x - \cos x - 1 = 0$。由$c = \cos x$可知，这是$(2c + 1)(c - 1) = 0$，所以$\cos x = 1$或$\cos x = -\frac12$。在$[0, 2\pi)$中，由@prop:wav-zeros可知，$\cos x = 1$仅在$x = 0$处成立。余弦在圆上第一坐标为$-\frac12$的两个点处为$-\frac12$：$x = \frac{2\pi}{3}$和$x = \frac{4\pi}{3}$。所以解为0、$\frac{2\pi}{3}$和$\frac{4\pi}{3}$。
:::

::: check chk:idn-simplify
1. 在$\cos x \ne 1$的条件下，化简$\dfrac{\sin^2 x}{1 - \cos x}$。
2. 化简 $\cos\left(\frac{\pi}{2} - x\right)\sin x - \cos(\pi - x)\cos x$。
3. 一个点在时间$t$时位于$(\cos t, 5\sin t)$。求它的轨迹方程。
:::
