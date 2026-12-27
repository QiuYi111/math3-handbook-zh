---
title: 证明恒等式
---

在S11中，恒等式是指对所有数都成立的方程，例如$2(x + 3) = 2x + 6$。包含正切或分式的方程存在问题：某些数不在它们的定义域内。本节我们将明确三角恒等式的含义，并学习如何证明一个恒等式，以及如何说明一个方程不是恒等式。

## 什么是恒等式

::: definition def:idn-identity (三角恒等式)
考虑由正弦、余弦、正切和代数运算构成的、含变量$x$的两个表达式之间的方程。如果它对于每一个使两边都有定义的实数$x$都成立，那么它就是一个**三角恒等式**。
:::

所以$\sin^2 x + \cos^2 x = 1$是三角恒等式，两边对每一个$x$都有定义。方程$1 + \tan^2 x = \frac{1}{\cos^2 x}$也是三角恒等式。两边恰好当$\cos x \ne 0$时有定义，此时它由@cor:idn-tangent成立。写恒等式时，我们常加上定义域：“对每一个满足$\cos x \ne 0$的$x$”。

一个方程如果不是恒等式，意味着存在一个数$x$，使得两边都有定义但值不同。这样的数称为反例。只要有一个反例，就能驳斥一个方程。

::: example ex:idn-not (不是恒等式)
$\sin 2x = 2\sin x$ 是恒等式吗？

在$x = \frac{\pi}{2}$处，左边是$\sin\pi = 0$，右边是$2\sin\frac{\pi}{2} = 2$。所以它不是恒等式。@fig:idn-sample画出了两条曲线。它们在0、$\pi$和$2\pi$处相交，因此只检验这三个数不会发现差别。
:::

::: figure fig:idn-sample {fig=s19-idn-sample width=0.7}
$y = \sin 2x$（实线）和$y = 2\sin x$（虚线）的图像。它们在$0$、$\pi$和$2\pi$处相等，在$(0, 2\pi)$内除这三处外都不等。
:::

用计算器检验几个数值，可以说明一个方程不恒成立。但它永远不能说明一个方程是恒等式，因为需要检验的数有无穷多个。不过，开始证明前检验一下有用：如果方程在$x = 1$处不成立，就没什么可证的了。

## 如何证明一个恒等式

恒等式的证明是一条从一边到另一边的等式链。每一步都用到代数，或一个已知的恒等式，如@eq:idn-pythagorean或@prop:rad-symmetry的规则。有三种常用思路：

1. 从较复杂的一边出发，逐步把它化为另一边；
2. 将两边分别化为相同的第三个表达式；
3. 证明两边之差为 0。

每一步都要说明用了哪条法则。把分数通分；如果看不出其他办法，就把$\tan x$换成$\frac{\sin x}{\cos x}$。

::: example ex:idn-square (从一边化为另一边)
证明对每一个$x$，都有$(\sin x + \cos x)^2 = 1 + 2\sin x\cos x$。

从左边开始，用两数和的平方公式@thm:sp-square-sum：
$$ (\sin x + \cos x)^2 = \sin^2 x + 2\sin x\cos x + \cos^2 x = 1 + 2\sin x\cos x . $$
最后一步是 @eq:idn-pythagorean。
:::

::: example ex:idn-fourth-power (平方差)
证明对每一个$x$，都有$\sin^4 x - \cos^4 x = \sin^2 x - \cos^2 x$。

由平方差公式，左边为
$$ (\sin^2 x - \cos^2 x)(\sin^2 x + \cos^2 x) = (\sin^2 x - \cos^2 x) \cdot 1 . $$
:::

::: example ex:idn-fraction (分式及其定义域)
证明
$$ \frac{1 - \cos x}{\sin x} = \frac{\sin x}{1 + \cos x} $$
对每一个满足$\sin x \ne 0$的$x$。

先看定义域。左边需要$\sin x \ne 0$。右边需要$\cos x \ne -1$。若$\sin x \ne 0$，则$\cos^2 x = 1 - \sin^2 x < 1$，所以$\cos x \ne -1$。因此，两边恰好当$\sin x \ne 0$时有定义。对这样的$x$，把左边乘以$\frac{1 + \cos x}{1 + \cos x}$，它等于1：
$$ \frac{1 - \cos x}{\sin x} = \frac{(1 - \cos x)(1 + \cos x)}{\sin x\,(1 + \cos x)} = \frac{\sin^2 x}{\sin x\,(1 + \cos x)} = \frac{\sin x}{1 + \cos x} . $$
中间步骤是勾股恒等式的第三种形式。最后一步除以$\sin x \ne 0$。
:::

::: example ex:idn-tan-sum (用正切)
证明对每一个$x$，当满足$\sin x \ne 0$和$\cos x \ne 0$时，都有$\tan x + \frac{1}{\tan x} = \frac{1}{\sin x\cos x}$。

把正切换成正弦与余弦之比，再通分：
$$ \frac{\sin x}{\cos x} + \frac{\cos x}{\sin x} = \frac{\sin^2 x + \cos^2 x}{\sin x\cos x} = \frac{1}{\sin x\cos x} . $$
:::

::: pitfall pit:idn-backwards (不要从要证的结论出发)
一个错误的“证明”：要证$\sin x = \sqrt{1 - \cos^2 x}$，两边平方，得到$\sin^2 x = 1 - \cos^2 x$，这个式子成立，所以原命题成立。但原命题在$x = -\frac{\pi}{2}$处不成立，此时左边是$-1$，右边是1。平方是不可逆的，一条以真命题结尾的推理链，并不能证明它的起点。要从一边出发，化到另一边。
:::

::: check chk:idn-proving
1. $\cos(x + \pi) = \cos x + 1$是恒等式吗？找出一个反例，或证明它是恒等式。
2. 证明对每一个$x$，都有$\cos^2 x - \sin^2 x = 1 - 2\sin^2 x$。
3. 恒等式$\frac{\sin x}{\tan x} = \cos x$的定义域是什么？
:::
