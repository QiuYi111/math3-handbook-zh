---
title: 差的余弦
---

取角$a = 90^\circ$和$b = 30^\circ$。则$\cos(a - b) = \cos 60^\circ = \frac12$。但$\cos 90^\circ - \cos 30^\circ = 0 - \frac{\sqrt3}{2}$，是负数。所以差的余弦不等于余弦的差。本节我们将找出正确的公式。

## 等长的两条弦

设$a$和$b$为任意两个角。在单位圆上，角$a$对应的点是$P = (\cos a, \sin a)$，角$b$对应的点是$Q = (\cos b, \sin b)$。弦$PQ$连接这两个点。它的长度仅取决于射线$OP$与$OQ$之间的角$a - b$，而与这两个点在圆上的位置无关。@fig:afm-chords展示了这一想法。

::: figure fig:afm-chords {fig=s19-afm-chords width=1}
（a）角$a$对应的点$P$与角$b$对应的点$Q$，以及弦$PQ$。（b）绕$O$旋转$-b$，把$Q$转到$A = (1, 0)$，把$P$转到角$a - b$对应的点$P'$。这两条弦长度相同。
:::

把整幅图绕原点$O$旋转角$-b$。由第5章，这次旋转把角$b$对应的点转到角$b - b = 0$对应的点，即$A = (1, 0)$。它把角$a$对应的点转到角$a - b$对应的点，即$P' = \left(\cos(a - b), \sin(a - b)\right)$。旋转是刚体运动，所以保持距离（@def:mov-rigid）。因此弦$PQ$和弦$P'A$长度相同。

::: theorem thm:afm-cos-difference (差角的余弦)
对于所有角度 $a$ 和 $b$，
$$ \cos(a - b) = \cos a \cos b + \sin a \sin b . $$ {#eq:afm-cos-difference}
:::

::: proof
我们用距离公式@eq:pyt-distance计算$PQ^2$和$P'A^2$。首先，
$$ PQ^2 = (\cos a - \cos b)^2 + (\sin a - \sin b)^2 . $$
展开两个平方：
$$ PQ^2 = \cos^2 a + \sin^2 a + \cos^2 b + \sin^2 b - 2\cos a \cos b - 2\sin a \sin b . $$
由第8章，$\cos^2 a + \sin^2 a = 1$和$\cos^2 b + \sin^2 b = 1$。所以
$$ PQ^2 = 2 - 2(\cos a \cos b + \sin a \sin b) . $$
同样地，取$c = a - b$，
$$ P'A^2 = (\cos c - 1)^2 + (\sin c - 0)^2 = \cos^2 c + \sin^2 c - 2\cos c + 1 = 2 - 2\cos c . $$
两条弦长度相同，所以$PQ^2 = P'A^2$。由此得$2 - 2(\cos a \cos b + \sin a \sin b) = 2 - 2\cos(a - b)$。两边减去 2，再除以$-2$。
:::

证明没有看$a$和$b$的象限，也不需要$a > b$。它对所有角都成立，无论用度还是用弧度，因为旋转和距离公式都不关心角的大小。如果$P = Q$，两条弦的长度都是 0，公式给出$\cos 0 = \cos^2 a + \sin^2 a = 1$，这是成立的。

## 首先用

::: example ex:afm-cos-15 ($15^\circ$的余弦值)
因为$15^\circ = 45^\circ - 30^\circ$，由@thm:afm-cos-difference得
$$ \cos 15^\circ = \cos 45^\circ \cos 30^\circ + \sin 45^\circ \sin 30^\circ = \frac{\sqrt2}{2} \cdot \frac{\sqrt3}{2} + \frac{\sqrt2}{2} \cdot \frac12 = \frac{\sqrt6 + \sqrt2}{4} . $$
计算器在角度模式下给出$\cos 15^\circ \approx 0.9659$，而$\frac{\sqrt6 + \sqrt2}{4} \approx \frac{2.4495 + 1.4142}{4} \approx 0.9659$。
:::

这个公式也能重新得到第5章的对称性。我们用值$\cos 0 = 1$、$\sin 0 = 0$、$\cos\frac{\pi}{2} = 0$和$\sin\frac{\pi}{2} = 1$，它们来自点$(1, 0)$和$(0, 1)$。

::: proposition prop:afm-even-complement (从公式得到的两个对称性)
对于每一个角 $x$，

(a) $\cos(-x) = \cos x$;

（b）$\cos\left(\frac{\pi}{2} - x\right) = \sin x$和$\sin\left(\frac{\pi}{2} - x\right) = \cos x$。
:::

::: proof
将$a = 0$和$b = x$代入@eq:afm-cos-difference：$\cos(0 - x) = \cos 0 \cos x + \sin 0 \sin x = \cos x$。

（b）取$a = \frac{\pi}{2}$和$b = x$，得$\cos\left(\frac{\pi}{2} - x\right) = 0 \cdot \cos x + 1 \cdot \sin x = \sin x$。它对每一个$x$成立，所以把$x$换成$\frac{\pi}{2} - x$也成立：$\cos\left(\frac{\pi}{2} - \left(\frac{\pi}{2} - x\right)\right) = \sin\left(\frac{\pi}{2} - x\right)$。左边是$\cos x$。
:::

对锐角来说，(b) 中的式子是第1章的规则：一个角的正弦等于它的余角的余弦。现在它对所有角都成立。

::: pitfall pit:afm-open-bracket (正弦不是括号)
写$\sin(a + b) = \sin a + \sin b$或$\cos(a - b) = \cos a - \cos b$是错的。正弦和余弦是函数，不是去乘括号的数。用两个你已知其函数值的角来检验这类规则。当$a = b = 45^\circ$时，$\sin(a + b) = \sin 90^\circ = 1$，而$\sin a + \sin b = \sqrt2 \approx 1.41$。
:::

::: check chk:afm-difference
1. 现在用$15^\circ = 60^\circ - 45^\circ$再求一次$\cos 15^\circ$。
2. 使用@eq:afm-cos-difference证明对每一个$x$都有$\cos(x - \pi) = -\cos x$。
3. 设$a = 100^\circ$，$b = 40^\circ$。用计算器检验@eq:afm-cos-difference。
:::
