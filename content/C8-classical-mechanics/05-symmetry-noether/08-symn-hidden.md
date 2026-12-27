---
title: 一种隐藏的对称性
---

开普勒问题有对称群 $SO(3)$，其动量映射给出 $\mathbf{M}$。时间给出 $E$。第一章还发现了一个守恒量，即龙格-楞次矢量 $\mathbf{A} = \mathbf{x}' \times \mathbf{M} - k\mathbf{x}/\lvert\mathbf{x}\rvert$（@def:nwtn-runge-lenz，@thm:nwtn-runge-lenz）。它来自哪种对称性？

## 空间的任何映射都给不出它

::: proposition prop:symn-not-from-space (龙格-楞次矢量不是来自空间的诺特积分)
设$L = \frac12m\lvert\mathbf{v}\rvert^2 + k/\lvert\mathbf{x}\rvert$在$Q = \mathbb{R}^3 \setminus \{\mathbf{0}\}$上，其中$k > 0$，并设$\mathbf{w} \ne \mathbf{0}$。在$Q$上，不存在光滑向量场$X$，也不存在光滑函数$f$，使得在$TQ$上有$\mathbf{A} \cdot \mathbf{w} = I_X - f$。
:::

::: proof
这里 $I_X - f = m\mathbf{v} \cdot X(\mathbf{x}) - f(\mathbf{x})$。对于固定的 $\mathbf{x}$，这是关于 $\mathbf{v}$ 的至多 $1$ 次多项式。根据二重叉积的法则，
$$ \mathbf{A} \cdot \mathbf{w} = m\bigl( \lvert\mathbf{v}\rvert^2(\mathbf{x} \cdot \mathbf{w}) - (\mathbf{x} \cdot \mathbf{v})(\mathbf{v} \cdot \mathbf{w}) \bigr) - \frac{k\,\mathbf{x} \cdot \mathbf{w}}{\lvert\mathbf{x}\rvert} . $$ {#eq:symn-a-quadratic}
将$\mathbf{x} = \mathbf{w}$代入，令$\mathbf{v} = s\mathbf{n}$，其中单位向量$\mathbf{n}$与$\mathbf{w}$正交。右边是$ms^2\lvert\mathbf{w}\rvert^2 - k\lvert\mathbf{w}\rvert$，在$s$中次数为$2$。因此这两个函数不同。
:::

::: lean prop:symn-not-from-space
:::

陈述中的函数$f$也涵盖那些使$L$保持到时间导入的场，例如@prop:symn-up-to-derivative。其中$X$和$f$也可能依赖于$t$，且在每个固定时间下同样的证明成立。该命题仅涉及$Q$上的场。$\mathbf{A}$的对称性混合了位置与速度，第七章为此提供了相关工具。第八章表明$\mathbf{M}$和$\mathbf{A}$在泊松括号下封闭，如同更大的群的生成元一样。

## 同一能量的轨道

我们无需借助这些工具，也能看到隐藏对称性的影响。空间的旋转会保持轨道的形状。在开普勒问题中，不同形状的轨道也属于同一类。

::: proposition prop:symn-same-axis (同一能量的轨道)
考虑开普勒问题中满足$\mathbf{M} \ne \mathbf{0}$且具有固定能量$E < 0$的运动。所有轨道具有相同的半长轴$a = -k/(2E)$和相同的周期。每种偏心率$0 \le e < 1$都会出现。对于$\mathbf{D} = \sqrt{m/(-2E)}\,\mathbf{A}$我们有
$$ \mathbf{M} \cdot \mathbf{D} = 0 , \qquad \lvert\mathbf{M}\rvert^2 + \lvert\mathbf{D}\rvert^2 = \frac{mk^2}{-2E} . $$ {#eq:symn-spheres}
:::

::: proof
轴由@thm:nwtn-kepler-orbit给出，周期$2\pi\sqrt{ma^3/k}$在@prop:nwtn-third-law中仅取决于$a$。对于$0 \le e < 1$，可以从距离$r = a(1 - e)$处以垂直于$\mathbf{x}$和$\frac12mv^2 = E + k/r$的速度开始，因为$E + k/r = \frac{k(1 + e)}{2a(1 - e)} > 0$。于是得到$M^2 = m^2r^2v^2 = mka(1 - e^2)$，而@eq:nwtn-p-e给出偏心率$e$。向量$\mathbf{A}$和$\mathbf{M}$由@thm:nwtn-runge-lenz相互垂直。由@cor:nwtn-orbit-from-a和@eq:nwtn-p-e可知$\lvert\mathbf{A}\rvert^2 = k^2e^2 = k^2 + 2E\lvert\mathbf{M}\rvert^2/m$。将此式乘以$m/(-2E)$。
:::

::: lean prop:symn-same-axis
:::

这样的一组轨道见@fig:symn-same-axis。

::: figure fig:symn-same-axis {fig=c8-symn-same-axis width=0.8}
四条约化克勒轨道，能量为$-0.28$，围绕同一个太阳，取$m = k = 1$。它们的偏心率分别为$0$、$0.272$、$0.44$和$0.72$。它们都有半长轴$1.785714$和周期$14.993321$。
:::

由@eq:symn-spheres可知，向量$\mathbf{M} + \mathbf{D}$和$\mathbf{M} - \mathbf{D}$长度相等，其长度仅取决于$E$。空间的旋转会同时将这两个向量转动。一个逐个转动这两个向量的对称操作会改变轨道的形状，但保持其能量。此图属于四维空间旋转群。

::: check chk:symn-hidden
1. $\mathbf{M} \cdot \mathbf{w}$是关于$\mathbf{v}$的次数为$1$的多项式吗？在$Q$上的哪个域中成立？
2. 两颗卫星以相同的速率经过同一点，方向不同，并沿椭圆轨道运行。它们是否经过相同的时间回到该点？
3. 对于运行轨道，计算$\lvert\mathbf{M}\rvert^2$、$\lvert\mathbf{D}\rvert^2$，并验证@eq:symn-spheres。
:::
