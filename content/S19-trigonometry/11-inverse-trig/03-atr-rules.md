---
title: 反函数的规则
---

反函数的规则来自正弦、余弦和正切的规则。本节我们证明其中两条规则，并学习化简诸如$\cos(\arcsin x)$这样的表达式。

## 反正弦与反余弦

当$x = \frac12$时，有$\arcsin\frac12 = \frac{\pi}{6}$和$\arccos\frac12 = \frac{\pi}{3}$。两者的和是$\frac{\pi}{2}$。这对每一个$x$都成立。

::: theorem thm:atr-complement (互余角)
对于$[-1, 1]$中的每一个$x$，
$$ \arcsin x + \arccos x = \frac{\pi}{2} . $$ {#eq:atr-complement}
:::

::: proof
设$a = \arcsin x$，则$-\frac{\pi}{2} \le a \le \frac{\pi}{2}$，且$\sin a = x$。于是$0 \le \frac{\pi}{2} - a \le \pi$，由@thm:uci-symmetry可得$\cos\left(\frac{\pi}{2} - a\right) = \sin a = x$。因此$\frac{\pi}{2} - a$是$[0, \pi]$中余弦为$x$的角。即$\arccos x = \frac{\pi}{2} - a$。
:::

对于$0 < x < 1$，规则有图示。在直角三角形中，两个锐角之和为$\frac{\pi}{2}$。一个角的正弦等于另一个角的余弦。

## 一个关于组合的三角形

我们如何求出$\cos(\arcsin x)$？设$\theta = \arcsin x$，则$\sin\theta = x$。对于$0 < x < 1$，画一个斜边为1、与角$\theta$相对的直角边为$x$的直角三角形，如图@fig:atr-triangle所示。根据勾股定理，另一条直角边是$\sqrt{1 - x^2}$。

::: figure fig:atr-triangle {fig=s19-atr-triangle width=0.5}
直角三角形中斜边为 1 时的角$\theta = \arcsin x$。对边是$x$，邻边是$\sqrt{1 - x^2}$。
:::

从三角形中我们读出
$$ \cos(\arcsin x) = \sqrt{1 - x^2} , \qquad \tan(\arcsin x) = \frac{x}{\sqrt{1 - x^2}} . $$ {#eq:atr-cos-arcsin}

三角形仅展示了情况$0 < x < 1$。第一条规则适用于$[-1, 1]$中的每一个$x$。证明：由第8章的规则$\sin^2\theta + \cos^2\theta = 1$得$\cos^2\theta = 1 - \sin^2\theta = 1 - x^2$。由于$\theta$在$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$中，故有$\cos\theta \ge 0$，因此我们取正值。第二条规则适用于$-1 < x < 1$。

::: proposition prop:atr-compositions (组合)
$$ \sin(\arccos x) = \sqrt{1 - x^2} \quad (-1 \le x \le 1), \qquad \cos(\arctan x) = \frac{1}{\sqrt{1 + x^2}} , \qquad \sin(\arctan x) = \frac{x}{\sqrt{1 + x^2}} . $$
:::

::: proof
设 $\phi = \arccos x$。则 $\sin^2\phi = 1 - x^2$，且 $\sin\phi \ge 0$因为 $0 \le \phi \le \pi$。这给出了第一条规则。

设$\theta = \arctan x$，结合$-\frac{\pi}{2} < \theta < \frac{\pi}{2}$，得$\cos\theta > 0$。将$\sin^2\theta + \cos^2\theta = 1$除以$\cos^2\theta$，得到$\tan^2\theta + 1 = \frac{1}{\cos^2\theta}$。因此$\cos^2\theta = \frac{1}{1 + x^2}$和$\cos\theta = \frac{1}{\sqrt{1 + x^2}}$。最后$\sin\theta = \tan\theta \cos\theta = \frac{x}{\sqrt{1 + x^2}}$。
:::

::: example ex:atr-compose (两个复合式)
求 $\sin\left(\arccos\frac35\right)$ 和 $\cos\left(2\arcsin\frac13\right)$。

由@prop:atr-compositions，$\sin\left(\arccos\frac35\right) = \sqrt{1 - \frac{9}{25}} = \frac45$。这是边长为3、4和5的三角形。

对于第二个问题，设 $a = \arcsin\frac13$。第10章的倍角公式（@eq:dha-double）给出 $\cos 2a = 1 - 2\sin^2 a = 1 - \frac29 = \frac79$。这里我们不需要 $\cos a$。
:::

::: pitfall pit:atr-sign (根的符号)
在$\sin(\arccos x) = \sqrt{1 - x^2}$中，即使$x$为负数，根也为正；例如$\sin\left(\arccos\left(-\frac35\right)\right) = \frac45$，因为$\arccos\left(-\frac35\right)$是第二象限的角。用负数边画出的三角形不能告诉我们符号。反函数的取值范围是这样确定的。
:::

## 倒数的反正切

对于$x > 0$，画一个直角三角形，两条直角边分别为1和$x$。它的锐角是$\arctan x$和$\arctan\frac1x$，它们相加等于$\frac{\pi}{2}$。所以
$$ \arctan x + \arctan\frac1x = \frac{\pi}{2} \qquad (x > 0) . $$ {#eq:atr-reciprocal}
对于$x < 0$，和为$-\frac{\pi}{2}$，因为反正切函数是奇函数。@exr:atr-reciprocal-pair要求不用三角形来证明。

::: check chk:atr-rules
1. 不用计算器，求$\arcsin\frac{2}{7} + \arccos\frac{2}{7}$。
2. 化简$\tan\left(\arccos\frac{5}{13}\right)$和$\cos\left(\arctan\frac{3}{4}\right)$。
3. 证明 $\cos(2\arctan x) = \frac{1 - x^2}{1 + x^2}$。
:::
