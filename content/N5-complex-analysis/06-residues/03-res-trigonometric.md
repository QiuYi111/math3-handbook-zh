---
title: 三角积分
---

一个有理函数$\cos \theta$和$\sin \theta$在整个周期上的积分，本质上是单位圆上的围道积分。在圆$z = e^{i\theta}$上，
$$ \cos \theta = \frac12 \Big( z + \frac1z \Big) , \qquad \sin \theta = \frac{1}{2i} \Big( z - \frac1z \Big) , \qquad d\theta = \frac{dz}{iz} . $$ {#eq:res-circle-substitution}

::: proposition prop:res-trigonometric (三角积分) {lean="none: rests on thm:res-residue-theorem"}
设$R(x, y)$是两个变量的有理函数，且在圆$x^2 + y^2 = 1$上无极点。设
$$ F(z) = \frac1z R\Big( \frac12 \Big( z + \frac1z \Big), \frac{1}{2i} \Big( z - \frac1z \Big) \Big) . $$
于是
$$ \int_0^{2\pi} R(\cos \theta, \sin \theta) \, d\theta = 2\pi \sum_{|a| < 1} \operatorname{Res}(F, a) , $$ {#eq:res-trigonometric}
其中求和遍历$F$在开单位圆盘内的极点。
:::

::: proof
由@eq:res-circle-substitution及围道积分的定义（@def:cint-contour-integral），左边是$\oint_{C(0, 1)} \frac{1}{i} F(z) \, dz$。函数$F$是有理函数，所以只有有限个极点，且根据关于$R$的假设，这些极点都不在圆上。由@eq:res-inside，该积分等于圆内留数之和的$\frac{1}{i} \cdot 2\pi i$倍。
:::

::: example ex:res-two-plus-cos ($1/(2 + \cos \theta)$的积分)
这里 $F(z) = \frac1z \cdot \frac{1}{2 + \frac12 (z + 1/z)} = \frac{2}{z^2 + 4z + 1}$。极点是根 $a = -2 + \sqrt3 \approx -0.268$ 和 $b = -2 - \sqrt3 \approx -3.732$，其中只有 $a$ 位于单位圆盘内。由 @eq:res-simple-pole，得 $\operatorname{Res}(F, a) = \frac{2}{2a + 4} = \frac{2}{2\sqrt3} = \frac{1}{\sqrt3}$。所以
$$ \int_0^{2\pi} \frac{d\theta}{2 + \cos \theta} = \frac{2\pi}{\sqrt3} \approx 3.6276 . $$
:::

@fig:res-trigonometric展示了两个极点和这个圆。方程$z^2 + 4z + 1$的根之积为$1$，所以一个根在圆内，另一个根在圆外。对任意$a > 1$，这对$\frac{1}{a + \cos \theta}$也同样成立，见@exr:res-trig-a。

::: figure fig:res-trigonometric {fig=n5-res-trigonometric width=0.9 panels=2}
(a) 单位圆以及$F(z) = \frac{2}{z^2 + 4z + 1}$的极点：极点$-2 + \sqrt3 \approx -0.268$位于圆内，贡献其留数$\frac{1}{\sqrt3}$；极点$-2 - \sqrt3 \approx -3.732$位于圆外。(b) 被积函数$\frac{1}{2 + \cos \theta}$在$[0, 2\pi]$上，介于$\frac13$和$1$之间。图象下的面积是$\frac{2\pi}{\sqrt3} \approx 3.628$。
:::

如果被积函数中含有因子$\cos n\theta$，通过$\frac12 (z^n + z^{-n})$的写法，就会在$0$处产生阶数为$n + 1$的极点。更好的做法是写成$\cos n\theta = \operatorname{Re} e^{in\theta}$，改为对$z^n$积分。

::: example ex:res-cos-two-theta (一个傅里叶系数)
我们计算$I = \int_0^{2\pi} \frac{\cos 2\theta}{5 - 4\cos \theta} \, d\theta$。积分$J = \int_0^{2\pi} \frac{e^{2i\theta}}{5 - 4\cos \theta} \, d\theta$满足$I = \operatorname{Re} J$。对于$J$，该函数为
$$ F(z) = \frac1z \cdot \frac{z^2}{5 - 2(z + 1/z)} = \frac{-z^2}{2z^2 - 5z + 2} = \frac{-z^2}{(2z - 1)(z - 2)} . $$
极点 $\frac12$ 位于圆内，留数为 $\frac{-1/4}{2 \, (\frac12 - 2)} = \frac{1}{12}$。因此 $J = \frac{2\pi}{12} = \frac{\pi}{6}$。这个数是实数，所以 $I = \frac{\pi}{6}$，并且 $\int_0^{2\pi} \frac{\sin 2\theta}{5 - 4\cos \theta} \, d\theta = 0$。
:::

该方法需要一个完整周期。在$[0, \pi]$上为偶函数的被积函数，例如$\frac{1}{2 + \cos \theta}$，通过变量替换$\theta \mapsto 2\pi - \theta$（在$[\pi, 2\pi]$上），可以得出它在$[0, 2\pi]$上的积分为整个周期积分的一半。

::: check chk:res-trigonometric
1. 将$\int_0^{2\pi} \frac{d\theta}{3 + \sin \theta}$表示为在$C(0, 1)$上的有理函数的积分。
2. 用@prop:res-trigonometric来计算它。
3. 计算 $\int_0^{\pi} \frac{d\theta}{2 + \cos \theta}$。
:::
