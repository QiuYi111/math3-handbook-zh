---
title: 反正切之和
---

正切的和角公式是第九章的@eq:afm-tan-sum：
$$ \tan(a + b) = \frac{\tan a + \tan b}{1 - \tan a \tan b} . $$
若令$a = \arctan x$，$b = \arctan y$，就得到两个反正切之和的法则。我们必须检查一点：反正切给出的角在$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$内，但$a + b$可能超出这个区间。

## 和的法则

::: theorem thm:atr-arctan-sum (反正切之和)
设$x$和$y$为实数，且满足$xy < 1$。则
$$ \arctan x + \arctan y = \arctan\frac{x + y}{1 - xy} . $$ {#eq:atr-arctan-sum}
:::

::: proof
令$a = \arctan x$，$b = \arctan y$。则$-\pi < a + b < \pi$，且$\cos a > 0$，$\cos b > 0$。由第九章的加法公式，
$$ \cos(a + b) = \cos a \cos b - \sin a \sin b = \cos a \cos b \,(1 - \tan a \tan b) = \cos a \cos b \,(1 - xy) . $$
由于$xy < 1$，这个值是正数。一个在$(-\pi, \pi)$中的角，其余弦为正，位于$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$。由@thm:afm-tangent可知，$\tan(a + b) = \frac{x + y}{1 - xy}$。因此，$a + b$是位于$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$中且具有该正切值的角，即它的反正切。
:::

::: example ex:atr-grid (方格纸上的和)
由@thm:atr-arctan-sum，结合$xy = \frac16 < 1$，
$$ \arctan\frac12 + \arctan\frac13 = \arctan\frac{\frac12 + \frac13}{1 - \frac16} = \arctan 1 = \frac{\pi}{4} . $$
@fig:atr-grid在方格纸上说明了这一点。从$O$到点$P = (6, 2)$的角$a$是$\arctan\frac13$。在$P$处，我们转过直角到$Q = (5, 5)$。于是$PQ = \frac12 OP$，所以$OP$与$OQ$在$O$处所成的角$b$是$\arctan\frac12$。点$Q$在直线$y = x$上，所以$a + b = \frac{\pi}{4}$。
:::

::: figure fig:atr-grid {fig=s19-atr-grid width=0.55}
角$a = \arctan\frac13$和$b = \arctan\frac12$的顶点都在$O$处。三角形$OPQ$在$P$处是直角，且$Q$在直线$y = x$上。所以$a + b = \frac{\pi}{4}$。
:::

::: pitfall pit:atr-sum-branch (检查条件)
公式得出$\arctan 2 + \arctan 3 = \arctan\frac{5}{1 - 6} = \arctan(-1) = -\frac{\pi}{4}$。这是错误的：两个反正切都是正数，因此它们的和为正数。此处$xy = 6 > 1$，且定理不适用。真正的和是$\pi - \frac{\pi}{4} = \frac{3\pi}{4}$，如@exr:atr-arctan-sum-cases所示。
:::

## 马钦公式

1706年，约翰·马钦用反正切之和计算出了$\pi$的100位数字。他的公式是
$$ \frac{\pi}{4} = 4\arctan\frac15 - \arctan\frac{1}{239} . $$ {#eq:atr-machin}
在第十章的@exr:dha-double-tan中，我们找到了主要步骤。令$a = \arctan\frac15$。则$\tan 2a = \frac{5}{12}$，$\tan 4a = \frac{120}{119}$，且$\tan\left(4a - \frac{\pi}{4}\right) = \frac{1}{239}$。

只有当角在$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$内时，才能由正切值求出这个角。由于$0 < a < \arctan 1 = \frac{\pi}{4}$，我们有$0 < 4a < \pi$，从而$-\frac{\pi}{4} < 4a - \frac{\pi}{4} < \frac{3\pi}{4}$。$4a - \frac{\pi}{4}$的正切值为正，而且它大于$-\frac{\pi}{4}$，所以它在$\left(0, \frac{\pi}{2}\right)$内。因此$4a - \frac{\pi}{4} = \arctan\frac{1}{239}$，这就是该公式。计算器给出$4a - \frac{\pi}{4} \approx 0.00418$。

为什么这有用？当$x$很小时，$x$的反正切接近$x$，而N1给出了计算它的级数。当$x$很小时，例如$\frac15$和$\frac{1}{239}$，这个级数算得很快。在计算机出现之前，这类公式是计算$\pi$的主要方法[@maor1998]。

::: check chk:atr-sums
1. 证明$\arctan\frac14 + \arctan\frac35 = \frac{\pi}{4}$。
2. 把$\arctan\frac{1}{2} + \arctan\frac{1}{4}$表示成一个反正切。
3. @thm:atr-arctan-sum是否适用于$\arctan(-2) + \arctan(-3)$？求和。
:::
