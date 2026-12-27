---
title: 反余弦与反正切
---

对于余弦和正切，我们用同样的方法。唯一的问题是保留定义域的哪一部分。

## 反余弦函数

余弦在$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$上不是递增的：它在$-\frac{\pi}{3}$和$\frac{\pi}{3}$处取值为$\frac12$。在$[0, \pi]$上，余弦从1递减到$-1$（@exr:wav-cos-decreasing）。因此，在那里每个值$[-1, 1]$恰好出现一次。

::: definition def:atr-arccosine (反余弦函数)
设$y$是满足$-1 \le y \le 1$的数。$y$的**反余弦**记作$\arccos y$，是满足下列条件的角$x$：
$$ 0 \le x \le \pi \qquad \text{and} \qquad \cos x = y . $$
函数$\arccos$的定义域是$[-1, 1]$，值域是$[0, \pi]$。
:::

角$\arccos y$是方程$\cos x = y$各解中的主值。其图像为@fig:atr-graphs(a)。

::: example ex:atr-arccos (反余弦函数的值)
$\arccos\frac12 = \frac{\pi}{3}$和$\arccos 0 = \frac{\pi}{2}$。又因为$\frac{5\pi}{6}$在$[0, \pi]$中，且其余弦为$-\frac{\sqrt3}{2}$，所以$\arccos\left(-\frac{\sqrt3}{2}\right) = \frac{5\pi}{6}$。负数的反余弦是钝角，绝不是负角。
:::

这就是为什么计算器在求三角形的钝角时使用余弦，而不是正弦。第四章的余弦定理给出了三角形一个角的余弦值，其反余弦即为该角（锐角或钝角）。而钝角的正弦值与对应锐角的正弦值相同，因此反正弦无法区分两者。

::: proposition prop:atr-arccos-neg (负数的反余弦值)
对于$[-1, 1]$中的每一个$y$，都有$\arccos(-y) = \pi - \arccos y$。
:::

::: proof
设 $x = \arccos y$，且 $0 \le x \le \pi$。则 $0 \le \pi - x \le \pi$，且 $\cos(\pi - x) = -\cos x = -y$（@thm:uci-symmetry）。所以 $\pi - x$是 $-y$的反余弦。
:::

## 反正切

正切函数在开区间$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$上递增，并且在此区间内取遍所有实数值，依据第七章的@thm:wav-tangent。因此，每一个实数都恰好是此区间内某个角的正切。

::: definition def:atr-arctan (反正切函数)
设$y$是实数。$y$的反正切记作$\arctan y$，是满足下列条件的角$x$：
$$ -\frac{\pi}{2} < x < \frac{\pi}{2} \qquad \text{and} \qquad \tan x = y . $$
函数$\arctan$的定义域是$\mathbb{R}$，值域是$\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$。
:::

反正切函数的图像为@fig:atr-graphs(b)。正切函数的竖直渐近线变成了水平直线$y = \pm\frac{\pi}{2}$。反正切函数的图像越来越接近这两条直线，但永远达不到。和反正弦一样，反正切也是奇函数：$\arctan(-y) = -\arctan y$。

::: figure fig:atr-graphs {fig=s19-atr-graphs width=1}
（a）函数$y = \arccos x$的图像。它从$x = -1$处的$\pi$递减到$x = 1$处的0。（b）函数$y = \arctan x$的图像。它递增，并且始终位于虚线$y = -\frac{\pi}{2}$和$y = \frac{\pi}{2}$之间。
:::

::: example ex:atr-arctan (反正切的值)
$\arctan 1 = \frac{\pi}{4}$、$\arctan\sqrt3 = \frac{\pi}{3}$和$\arctan\left(-\frac{1}{\sqrt3}\right) = -\frac{\pi}{6}$。用计算器可得，$\arctan 100 \approx 1.5608$，略小于$\frac{\pi}{2} \approx 1.5708$。
:::

::: example ex:atr-slope (道路的夹角)
路标显示，道路每水平前进100 m就升高12 m。坡度是$0.12$，所以道路与水平线的夹角是$\arctan 0.12 \approx 6.84^\circ$。对于斜率为$m$的直线，第五章给出它的倾斜角$\alpha$满足$\tan\alpha = m$（@prop:uci-slope）。当$m \ge 0$时，这个角是$\arctan m$。当$m < 0$时，它是$\pi + \arctan m$，因为倾斜角在$[0, \pi)$内。
:::

::: check chk:atr-arccos-arctan
1. 求 $\arccos\left(-\frac12\right)$、$\arccos\frac{\sqrt2}{2}$ 和 $\arctan(-1)$。
2. 为什么$\arccos\left(\cos\left(-\frac{\pi}{3}\right)\right)$不等于$-\frac{\pi}{3}$？求它的值。
3. 一个三角形的三条边长为4、5和7。用余弦定理和反余弦求它的最大角。
:::
