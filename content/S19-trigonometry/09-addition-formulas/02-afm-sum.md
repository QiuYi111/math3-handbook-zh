---
title: 四个公式
---

有了$\cos(a - b)$的公式，其他公式每个只需几行就能推出。我们把$b$换成$-b$，或把一个角换成它的余角，再用@prop:afm-even-complement中的对称性。

## 正弦是奇函数

我们先需要$\sin(-x)$的规则。第5章是从关于$x$轴的镜像得到它的。这里则从公式推出。

::: proposition prop:afm-sine-odd (正弦是奇函数)
对每一个角$x$，都有$\sin(-x) = -\sin x$。
:::

::: proof
由@prop:afm-even-complement(b)，把$x$换成$-x$，得$\sin(-x) = \cos\left(\frac{\pi}{2} + x\right) = \cos\left(x - \left(-\frac{\pi}{2}\right)\right)$。由@eq:afm-cos-difference，这等于$\cos x \cos\left(-\frac{\pi}{2}\right) + \sin x \sin\left(-\frac{\pi}{2}\right)$。角$-\frac{\pi}{2}$对应的点是$(0, -1)$，所以$\cos\left(-\frac{\pi}{2}\right) = 0$且$\sin\left(-\frac{\pi}{2}\right) = -1$。因此$\sin(-x) = -\sin x$。
:::

## 公式

::: theorem thm:afm-addition (加法公式)
对于所有角度 $a$ 和 $b$，
$$ \begin{aligned} \cos(a + b) &= \cos a \cos b - \sin a \sin b , \\ \cos(a - b) &= \cos a \cos b + \sin a \sin b , \\ \sin(a + b) &= \sin a \cos b + \cos a \sin b , \\ \sin(a - b) &= \sin a \cos b - \cos a \sin b . \end{aligned} $$ {#eq:afm-addition}
:::

::: proof
第二行就是@thm:afm-cos-difference。要得到第一行，写$a + b = a - (-b)$，并把第二行中的$-b$取为：
$$ \cos(a + b) = \cos a \cos(-b) + \sin a \sin(-b) = \cos a \cos b - \sin a \sin b , $$
再结合@prop:afm-even-complement(a) 和@prop:afm-sine-odd。第三行用到@prop:afm-even-complement(b) 两次：
$$ \sin(a + b) = \cos\left(\left(\tfrac{\pi}{2} - a\right) - b\right) = \cos\left(\tfrac{\pi}{2} - a\right)\cos b + \sin\left(\tfrac{\pi}{2} - a\right)\sin b = \sin a \cos b + \cos a \sin b . $$
最后一行用到第三行，把$b$换成$-b$，再用一次那两个对称性。
:::

这四个公式叫作**加法公式**。要成对记。余弦公式把余弦与余弦放在一起，正弦与正弦放在一起，中间的符号与角里的符号相反。正弦公式把一个正弦与一个余弦配在一起，中间的符号与角里的符号相同。

::: example ex:afm-sin-75 ($75^\circ$的正弦)
根据第三个公式，
$$ \sin 75^\circ = \sin 45^\circ \cos 30^\circ + \cos 45^\circ \sin 30^\circ = \frac{\sqrt2}{2} \cdot \frac{\sqrt3}{2} + \frac{\sqrt2}{2} \cdot \frac12 = \frac{\sqrt6 + \sqrt2}{4} \approx 0.966 . $$
这个数与@ex:afm-cos-15中的$\cos 15^\circ$相同，这是必然的，因为$75^\circ$和$15^\circ$互为余角。开篇的问题有了答案。
:::

::: example ex:afm-shift-pi (平移$\pi$与平移$\frac{\pi}{2}$)
对于每一个 $x$，
$$ \sin(x + \pi) = \sin x \cos\pi + \cos x \sin\pi = -\sin x , \qquad \cos\left(x + \tfrac{\pi}{2}\right) = \cos x \cdot 0 - \sin x \cdot 1 = -\sin x . $$
第二条规则是说：把余弦的图像向左平移$\frac{\pi}{2}$后得到的图像，就是正弦的图像关于$x$轴反射后得到的图像。你可以在第7章的图里检验它。
:::

::: example ex:afm-from-values (由已知值求和)
设$a$和$b$为锐角，且满足$\sin a = \frac35$和$\cos b = \frac{5}{13}$。求$\sin(a + b)$和$\cos(a + b)$。

对锐角来说，正弦和余弦都是正的。所以$\cos a = \sqrt{1 - \frac{9}{25}} = \frac45$，$\sin b = \sqrt{1 - \frac{25}{169}} = \frac{12}{13}$。于是
$$ \sin(a + b) = \frac35 \cdot \frac{5}{13} + \frac45 \cdot \frac{12}{13} = \frac{63}{65} , \qquad \cos(a + b) = \frac45 \cdot \frac{5}{13} - \frac35 \cdot \frac{12}{13} = -\frac{16}{65} . $$
余弦为负，所以$a + b$大于$90^\circ$。验证：$\left(\frac{63}{65}\right)^2 + \left(\frac{16}{65}\right)^2 = \frac{3969 + 256}{4225} = 1$。
:::

## 锐角情形的图形

上面的证明对所有角都成立。对于两个锐角且它们的和也是锐角的情况，还有一个图形能一眼看出$\sin(a + b)$的公式。它在@fig:afm-rectangle中。

::: figure fig:afm-rectangle {fig=s19-afm-rectangle width=0.8}
直角三角形$OPQ$的斜边是$OQ = 1$，$O$处的角是$b$，它放在直角三角形$ORP$上，$O$处的角是$a$。那么$OP = \cos b$，$PQ = \sin b$。$Q$的高度是$\sin(a + b)$，它是两个高度$\sin a \cos b$和$\cos a \sin b$之和。
:::

在三角形$OPQ$中，$OP = \cos b$，$PQ = \sin b$。点$P$的高度是$OP \sin a = \sin a \cos b$。线段$PQ$与竖直方向成$a$角，因为$PQ$垂直于$OP$，而竖直方向垂直于$x$轴。所以$Q$比$P$高$PQ \cos a = \cos a \sin b$。$Q$的高度是$\sin(a + b)$，因为$OQ = 1$与$OQ$和$x$轴成$a + b$角。这样又得到这个公式。

::: check chk:afm-sum
1. 求出$\cos 75^\circ$和$\sin 15^\circ$的精确值。
2. 化简 $\sin 50^\circ \cos 10^\circ + \cos 50^\circ \sin 10^\circ$ 和 $\cos 80^\circ \cos 20^\circ + \sin 80^\circ \sin 20^\circ$。
3. 证明 $\sin\left(x + \frac{\pi}{2}\right) = \cos x$ 和 $\cos(x + \pi) = -\cos x$。
:::
