---
title: 三倍角与36度角
---

第二章借助黄金三角形求出了$\cos 36^\circ$。在本节中，我们用一个三倍角公式再次求出它，而且不用图。同一个公式也说明了$\cos 20^\circ$为什么不一样。

## 三倍角公式

::: proposition prop:dha-triple (三倍角公式)
对于每一个角$a$，
$$ \sin 3a = 3\sin a - 4\sin^3 a , \qquad \cos 3a = 4\cos^3 a - 3\cos a . $$ {#eq:dha-triple}
:::

::: proof
写出$3a = 2a + a$，用和角公式，再用@eq:dha-double：
$$ \sin 3a = \sin 2a \cos a + \cos 2a \sin a = 2\sin a \cos^2 a + \left(1 - 2\sin^2 a\right)\sin a . $$
把$\cos^2 a$换成$1 - \sin^2 a$，就得到$2\sin a - 2\sin^3 a + \sin a - 2\sin^3 a = 3\sin a - 4\sin^3 a$。$\cos 3a$的公式也可以用$\cos 3a = \cos 2a \cos a - \sin 2a \sin a$同样推出，其中要用$\cos 2a = 2\cos^2 a - 1$和$\sin^2 a = 1 - \cos^2 a$。
:::

我们把这些叫做**三倍角公式**。用$a = 30^\circ$来检验它们：$\sin 90^\circ = 3 \cdot \frac12 - 4 \cdot \frac18 = 1$，$\cos 90^\circ = 4 \cdot \frac{3\sqrt3}{8} - 3 \cdot \frac{\sqrt3}{2} = 0$。两个都正确。

## 36度的角

::: theorem thm:dha-cos36 ($36^\circ$的余弦)
$$ \cos 36^\circ = \frac{1 + \sqrt5}{4} , \qquad \sin 18^\circ = \frac{\sqrt5 - 1}{4} . $$ {#eq:dha-cos36}
:::

::: proof
设$a = 36^\circ$，并记$s = \sin a$，$c = \cos a$。那么$3a = 180^\circ - 2a$。两个角之和为$180^\circ$时，它们的正弦相等（@thm:uci-symmetry），所以$\sin 3a = \sin 2a$。用三倍角和二倍角公式，
$$ 3s - 4s^3 = 2sc . $$
除以$s$，它不为0，并把$s^2$换成$1 - c^2$。这得到$3 - 4\left(1 - c^2\right) = 2c$，所以$4c^2 - 2c - 1 = 0$。方程的根是$c = \frac{2 \pm \sqrt{4 + 16}}{8} = \frac{1 \pm \sqrt5}{4}$。由于$36^\circ$是锐角，$c > 0$，所以$c = \frac{1 + \sqrt5}{4}$。最后，$\sin 18^\circ = \cos 72^\circ = 2c^2 - 1$，于是
$$ 2c^2 - 1 = \frac{2\left(6 + 2\sqrt5\right)}{16} - 1 = \frac{6 + 2\sqrt5 - 8}{8} = \frac{\sqrt5 - 1}{4} . $$
:::

这些就是@cor:spa-golden-values的值。比较一下两种证明。第二章需要黄金三角形、角平分线和相似三角形。这里我们只需要事实$3 \cdot 36^\circ + 2 \cdot 36^\circ = 180^\circ$和一个二次方程。黄金比例$\frac{1 + \sqrt5}{2}$等于$2\cos 36^\circ$，它是方程$4c^2 - 2c - 1 = 0$的根。

同样的想法适用于其他角$a$，只要$a$的某个倍数是已知角。@exr:dha-golden-again只用到二倍角公式。

## 一个没有平方根的角度

::: example ex:dha-cubic (关于$\cos 20^\circ$的方程)
把$a = 20^\circ$代入$\cos 3a$的公式。由于$\cos 60^\circ = \frac12$，数$c = \cos 20^\circ$满足$4c^3 - 3c = \frac12$，也就是
$$ 8c^3 - 6c - 1 = 0 . $$
这是一个三次方程。它的根不能用整数、四则运算和平方根表示出来。所以$\cos 20^\circ$没有像$\cos 15^\circ$和$\cos 36^\circ$那样的公式。注释中有更多介绍。
:::

同样的道理，半角公式和和角公式只能得到$3^\circ$的倍数，正如第二章所说，但永远得不到$1^\circ$或$20^\circ$。

::: check chk:dha-triple
1. 设$\sin a = \frac13$。求$\sin 3a$。
2. 用$a = 45^\circ$代入余弦的三倍角公式，并检验结果。
3. 使用@eq:dha-cos36和$\sin 54^\circ = \cos 36^\circ$证明$\sin 54^\circ - \sin 18^\circ = \frac12$。
:::
