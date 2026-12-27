---
title: 复指数
---

N1 用级数（@def:exp）在实轴上定义了指数函数。该级数有无限收敛半径，所以它对每个复数也收敛。

::: definition def:cps-exp (复指数)
**复指数函数**是函数 $\exp \colon \mathbb{C} \to \mathbb{C}$ 与
$$ \exp z = e^z = \sum_{n=0}^{\infty} \frac{z^n}{n!} = 1 + z + \frac{z^2}{2} + \frac{z^3}{6} + \cdots . $$ {#eq:cps-exp-series}
:::

::: lean def:cps-exp
:::

在实轴上，复指数函数与实指数函数一致。由@thm:cps-holomorphic可知，它在$\mathbb{C}$上是全纯的，其导数级数就是该级数本身：
$$ \frac{d}{dz} e^z = \sum_{n=1}^{\infty} \frac{n z^{n-1}}{n!} = \sum_{m=0}^{\infty} \frac{z^m}{m!} = e^z . $$
系数是实数，所以在$z$处部分和的共轭等于在$\bar z$处的部分和，从而$\overline{e^z} = e^{\bar z}$。

## 加法法则

::: theorem thm:cps-exp-add (加法公式)
对所有复数$z$和$w$，都有$e^{z + w} = e^z e^w$。特别地，$e^z \ne 0$，且$e^{-z} = 1/e^z$。
:::

::: proof
两个级数都绝对收敛，因此其柯西乘积收敛于 $e^z e^w$（@thm:cauchy-product）。其次数为 $n$的项，由二项式公式得，
$$ \sum_{k=0}^{n} \frac{z^k}{k!} \cdot \frac{w^{n-k}}{(n - k)!} = \frac{1}{n!} \sum_{k=0}^{n} \binom{n}{k} z^k w^{n-k} = \frac{(z + w)^n}{n!} . $$
所以柯西乘积是级数$e^{z+w}$。对于$w = -z$我们得到$e^z e^{-z} = e^0 = 1$，因此得到$e^z \ne 0$和$e^{-z} = 1/e^z$。
:::

::: lean thm:cps-exp-add
:::

@exr:cps-exp-unique给出了一个使用导数的第二证明。

## 欧拉公式

虚数的指数与正弦和余弦的级数相联系（@def:sin，@def:cos）。

::: proposition prop:cps-euler-formula (欧拉公式)
对于实数 $y$, $e^{iy} = \cos y + i \sin y$。对于 $z = x + iy$，其具有实数 $x$ 和 $y$。
$$ e^{x + iy} = e^x (\cos y + i \sin y) . $$ {#eq:cps-euler}
所以 $|e^z| = e^{\operatorname{Re} z}$，而 $\operatorname{Im} z$是 $e^z$的一个辐角。
:::

::: proof
$i$的幂是$i^{2k} = (-1)^k$和$i^{2k+1} = (-1)^k i$。$e^{iy}$的级数绝对收敛，因此可以将其拆分为偶次项和奇次项（@prop:ser-rearrange-absolute）：
$$ e^{iy} = \sum_{k=0}^{\infty} \frac{(-1)^k y^{2k}}{(2k)!} + i \sum_{k=0}^{\infty} \frac{(-1)^k y^{2k+1}}{(2k + 1)!} = \cos y + i \sin y . $$
然后@eq:cps-euler由@thm:cps-exp-add得出。由于$\cos^2 y + \sin^2 y = 1$（@prop:sin-sq-add-cos-sq），我们得到$|e^{iy}| = 1$和$|e^{x+iy}| = e^x$。
:::

::: lean prop:cps-euler-formula
:::

所以对任意 $w \ne 0$，都存在 $w$的一个辐角 $\theta$，使得 $w = |w| e^{i\theta}$，且 $e^{i\pi} = -1$。

@fig:cps-exp-grid展示了$e^z$对直线的作用。一条水平线$y = b$变为从$0$出发、夹角为$b$的射线。一条垂直线$x = a$变为半径为$e^a$的圆。

::: figure fig:cps-exp-grid {fig=n5-cps-exp-grid width=0.75}
(a) 平面的网格：直线 $y = k\pi/4$（$k = -3, \dots, 4$）和直线 $x = -1, -1/2, 0, 1/2, 1$。(b) 它们在 $e^z$ 作用下的像。水平线变为角度为 $k\pi/4$ 的射线，垂直线变为半径为 $e^{-1} = 0.368$、$0.607$、$1$、$1.649$ 和 $e = 2.718$ 的圆。这些直线及其像成直角相交。
:::

## 周期 $2\pi i$

::: theorem thm:cps-exp-periodic (指数函数的周期)
对所有 $z$，$e^{z + 2\pi i} = e^z$。此外，$e^z = 1$当且仅当 $z = 2\pi i k$对某个整数 $k$成立。因此，$e^z = e^w$当且仅当 $z - w \in 2\pi i \mathbb{Z}$。
:::

::: proof
由@eq:cps-euler、$e^{2\pi i} = \cos 2\pi + i \sin 2\pi = 1$及加法法则得$e^{z + 2\pi i} = e^z$。令$e^{x + iy} = 1$。则$e^x = 1$，所以$x = 0$，且$\cos y = 1$，$\sin y = 0$。正弦函数的零点是数$k\pi$（@prop:elem-periodic），以及$\cos k\pi = (-1)^k$，因此$y = k\pi$且$k$为偶数。最后的结论成立，因为$e^z = e^w$意味着$e^{z - w} = 1$。
:::

::: lean thm:cps-exp-periodic
:::

::: proposition prop:cps-exp-strip (基本条带)
设 $S = \{ z : -\pi < \operatorname{Im} z \le \pi \}$。指数映射将 $S$ 一一映满 $\mathbb{C} \setminus \{0\}$。它将开条带 $-\pi < \operatorname{Im} z < \pi$ 映到去掉射线 $(-\infty, 0]$ 的平面。
:::

::: proof
$0$的值从未被取到，由@thm:cps-exp-add可知。设$w \ne 0$，令$\theta \in (-\pi, \pi]$为$w$（@def:hol-argument）的主值辐角。则$z = \ln |w| + i\theta$位于$S$内，且$e^z = |w| e^{i\theta} = w$成立。若$z, z' \in S$具有$e^z = e^{z'}$，则$z - z' = 2\pi i k$由@thm:cps-exp-periodic得出。$z$与$z'$的虚部之差小于$2\pi$，因此$k = 0$成立。直线$\operatorname{Im} z = \pi$的像为开放射线$(-\infty, 0)$，这给出了第二个结论。
:::

::: lean prop:cps-exp-strip
:::

@fig:cps-exp-strip展示了条带及其像。条带中的一个矩形$a < \operatorname{Re} z < b$映射到环$e^a < |w| < e^b$。

::: figure fig:cps-exp-strip {fig=n5-cps-exp-strip width=0.75}
(a) 条带 $-\pi < \operatorname{Im} z \le \pi$，其中含有矩形 $-1 < \operatorname{Re} z < 1$。(b) 指数映射将条带一一映满去掉 $0$ 的平面，并将矩形映到环形区域 $0.368 < |w| < 2.718$。实轴映到正实轴，上边界 $\operatorname{Im} z = \pi$ 映到负实轴。
:::

## 计算指数

级数@eq:cps-exp-series对所有$z$收敛，但当$|z|$较大时，计算$e^z$这种方法很差。对于$z = 100i$，最大项的模约为$10^{42}$，而级数的和的模为$1$。加法法则提供了一种更好的方法：$e^z = (e^{z/2^k})^{2^k}$。

::: algorithm alg:cps-exp (二分法与平方的指数运算)
1. 给定 $z$
2. 设定$u = z$和$k = 0$；当$|u| > 1/2$时，设定$u = u/2$和$k = k + 1$
3. 对 $e^u$ 的级数求和，直到尾项的上界 $2|u|^{n+1}/(n + 1)!$ 小于单位舍入误差
4. 将$w$设为这个和，再对$w$进行$k$次平方。
5. 返回 $w$，以及其相对误差的上界 $(1 + \delta)^{2^k} - 1$，其中 $\delta$ 是求和结果的相对误差上界
:::

当 $|u| \le 1/2$ 时，最多取 $17$ 项后，尾项就低于单位舍入误差 $2^{-53}$。每次平方会使相对误差加倍，所以误差约增长 $2^k < 4|z|$ 倍。@exr:cps-exp-compute 表明，没有方法能好很多。

当 $z = 100i$ 时，程序将变量减半 $8$ 次，并累加 $14$ 项，相对误差为 $1.1 \times 10^{-14}$。普通级数取同样多的项时给出 $1.2 \times 10^{26}$。

::: check chk:cps-exponential
1. 将$e^{2 + i\pi/3}$写成$a + bi$的形式。
2. 求所有满足 $e^z = -2$ 的 $z$。
3. 证明 $|e^{iz}| = e^{-\operatorname{Im} z}$，并推得 $e^{iz}$在上半平面有界。
:::
