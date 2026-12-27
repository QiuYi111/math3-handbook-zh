---
title: 倍角
---

加法公式对所有角$a$和$b$都成立，包括$b = a$的情形。于是有$a + b = 2a$，$\sin(a + b)$和$\cos(a + b)$的公式也就变成关于$\sin 2a$和$\cos 2a$的公式。

## 公式

::: theorem thm:dha-double (倍角公式)
对于每一个角 $a$，
$$ \sin 2a = 2\sin a \cos a , \qquad \cos 2a = \cos^2 a - \sin^2 a = 2\cos^2 a - 1 = 1 - 2\sin^2 a . $$ {#eq:dha-double}
如果$\tan a$和$\tan 2a$都存在，则
$$ \tan 2a = \frac{2\tan a}{1 - \tan^2 a} . $$ {#eq:dha-tan-double}
:::

::: proof
将$b = a$代入@eq:afm-addition：
$$ \sin 2a = \sin a \cos a + \cos a \sin a = 2\sin a \cos a , \qquad \cos 2a = \cos a \cos a - \sin a \sin a = \cos^2 a - \sin^2 a . $$
把$\sin^2 a$换成$1 - \cos^2 a$，得到$2\cos^2 a - 1$；或把$\cos^2 a$换成$1 - \sin^2 a$，得到$1 - 2\sin^2 a$。对于正切，把$b = a$代入@thm:afm-tangent的$\tan(a + b)$公式。
:::

这些就是**倍角公式**。本章开头用面积证明了第一个公式，但只对$0 < 2a < \pi$成立。这里的证明对任意角都成立，包括负角和超过一整圈的角。

余弦的二倍角有三种形式。根据已知数据选择合适的公式。如果只知道$\cos a$，则使用$2\cos^2 a - 1$；如果只知道$\sin a$，则使用$1 - 2\sin^2 a$。无需使用其他三角函数，也不需要其符号。

::: example ex:dha-from-sine (由正弦推出二倍角)
设$\sin a = \frac35$，且$\frac{\pi}{2} < a < \pi$。求$\sin 2a$、$\cos 2a$和$\tan 2a$。

角$a$在第二象限，所以$\cos a < 0$且$\cos a = -\sqrt{1 - \frac{9}{25}} = -\frac45$。于是
$$ \sin 2a = 2 \cdot \frac35 \cdot \left(-\frac45\right) = -\frac{24}{25} , \qquad \cos 2a = 1 - 2 \cdot \frac{9}{25} = \frac{7}{25} , \qquad \tan 2a = \frac{\sin 2a}{\cos 2a} = -\frac{24}{7} . $$
检验符号：$\pi < 2a < 2\pi$，所以$\sin 2a$应为负。用第三个公式检验：$\tan a = -\frac34$，且$\frac{2 \cdot (-3/4)}{1 - 9/16} = \frac{-3/2}{7/16} = -\frac{24}{7}$。
:::

::: example ex:dha-square-sum (和的平方)
对于每一个 $x$，
$$ (\sin x + \cos x)^2 = \sin^2 x + 2\sin x \cos x + \cos^2 x = 1 + \sin 2x . $$
所以如果$\sin x + \cos x = \frac12$，那么$1 + \sin 2x = \frac14$，$\sin 2x = -\frac34$。我们不求出$x$，也求得了$\sin 2x$。
:::

::: example ex:dha-four (四倍角的余弦)
写 $c = \cos a$。使用倍角公式两次：
$$ \cos 4a = 2\cos^2 2a - 1 = 2\left(2c^2 - 1\right)^2 - 1 = 8c^4 - 8c^2 + 1 . $$
用$a = 60^\circ$检验：此时$c = \frac12$，$8 \cdot \frac{1}{16} - 8 \cdot \frac14 + 1 = -\frac12$等于$\cos 240^\circ$。
:::

同样地，对每个整数$n$，$\cos na$都是关于$\cos a$的多项式。第3节求$n = 3$时的多项式。

::: pitfall pit:dha-double (将角度加倍)
规则$\sin 2x = 2\sin x$和$\cos 2x = 2\cos x$是错误的。用$x = 90^\circ$检验：$\sin 180^\circ = 0$，但$2\sin 90^\circ = 2$。因子2应置于乘积$\sin x \cos x$之前，而不是置于$\sin x$之前。
:::

::: check chk:dha-double
1. 设 $\cos a = \frac{5}{13}$ 与 $0 < a < \frac{\pi}{2}$。求 $\sin 2a$ 和 $\cos 2a$。
2. 求$2\sin 75^\circ \cos 75^\circ$和$\cos^2 15^\circ - \sin^2 15^\circ$的值。
3. 证明对每一个$x$，都有$(\cos x - \sin x)(\cos x + \sin x) = \cos 2x$。
:::
