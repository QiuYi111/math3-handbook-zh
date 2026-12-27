---
title: 分类
---

由@thm:ipl-three-reflections可知，每个等距变换最多可表示为三个反射的乘积。我们首先找出所有两个反射的乘积。

::: proposition prop:ipl-two-reflections (两次反射) {lean="none: the proof is long and is left to a later pass"}
设$\ell$和$m$为直线。

1. 如果$\ell$与$m$平行，设$\mathbf{w}$是从$\ell$上一点到$m$上最近点的向量。那么$\sigma_m \sigma_\ell = \tau_{2\mathbf{w}}$，即沿从$\ell$到$m$的向量的两倍平移。
2. 若$\ell$与$m$相交于$P$，且$\theta$是将$\ell$绕$P$旋转至$m$的角，则$\sigma_m \sigma_\ell = \rho_{P, 2\theta}$。
:::

@fig:ipl-two-reflections展示这两种情形。

::: proof
(1) 设$\mathbf{n}$为两条直线的单位法向量，$p$为$\ell$上的一个点，$q = p + \mathbf{w}$是$m$上的最近点，因此$\mathbf{w} = ((q - p) \cdot \mathbf{n}) \mathbf{n}$。对于$y = \sigma_\ell(x)$，有$y \cdot \mathbf{n} = -x \cdot \mathbf{n} + 2 p \cdot \mathbf{n}$。然后
$$\sigma_m(y) = y - 2 (y \cdot \mathbf{n} - q \cdot \mathbf{n}) \mathbf{n} = x + 2 \big( (q - p) \cdot \mathbf{n} \big) \mathbf{n} = x + 2\mathbf{w}.$$

(2) 设$\ell_0$和$m_0$分别平行于$\ell$和$m$且都经过$O$。将点$P$代入@def:ipl-reflection的公式得$\sigma_\ell(x) = P + \sigma_{\ell_0}(x - P)$，对$m$同理。所以有$\sigma_m \sigma_\ell(x) = P + \sigma_{m_0} \sigma_{\ell_0}(x - P)$，因此只需讨论$P = O$的情形。设$\ell$和$m$的方向分别是$\varphi$和$\varphi + \theta$。由@prop:ipl-o2，乘积为$S_{\varphi + \theta} S_\varphi$。展开并运用角的加法公式：$S_\beta S_\alpha = R_{2(\beta - \alpha)}$。所以乘积为$R_{2\theta}$。
:::

::: figure fig:ipl-two-reflections {fig=g2-ipl-two-reflections width=1}
两次反射。虚线轮廓是灰色三角形在$\ell$中的像，彩色三角形是虚线三角形在$m$中的像。(a) 在相距$d$的平行线$\ell$与$m$中，三角形平移了$2d$。(b) 在交于$P$且夹角为$\theta$的直线$\ell$与$m$中，三角形绕$P$旋转了$2\theta$。
:::

起作用的是两条直线的夹角和它们之间的距离。所以对经过$P$、夹角为$\alpha/2$的任意两条直线，旋转$\rho_{P, \alpha}$都可写成$\sigma_m \sigma_\ell$，并且其中一条直线可以任取。同样，对垂直于$\mathbf{v}$、距离为$\lVert \mathbf{v} \rVert / 2$的任意两条直线，平移$\tau_{\mathbf{v}}$都可写成$\sigma_m \sigma_\ell$。我们在@sec:ipl-composition中利用了这种自由。

三个反射的乘积产生了一种新类型。

::: definition def:ipl-glide (滑移反射)
**滑移反射**是一个形如$\tau_{\mathbf{v}} \sigma_\ell$的映射，其中$\ell$是一条直线，$\mathbf{v} \ne 0$是平行于$\ell$的向量。直线$\ell$称为它的 [反射轴]{.idx sub="of a glide reflection"}。
:::

::: lean def:ipl-glide
:::

反射与平移可交换，因为当$\mathbf{v}$平行于$\ell$时$\sigma_\ell(x + \mathbf{v}) = \sigma_\ell(x) + \mathbf{v}$成立。滑移反射没有不动点，因为它把$\ell$上的每一点沿$\mathbf{v}$的方向移动，而把其他每一点映射到关于$\ell$的对称点。它的平方是平移$\tau_{2\mathbf{v}}$。沙滩上的一串脚印就像滑移反射形成的图案，见@fig:ipl-glide。

::: figure fig:ipl-glide {fig=g2-ipl-glide width=0.85}
滑移反射$g$的轴$\ell$上的脚印。映射$g$把每只左脚移到下一只右脚，把每只右脚移到下一只左脚。映射$g^2$是把每只脚平移到同侧下一只脚的平移。
:::

::: theorem thm:ipl-chasles (平面等距变换的分类) {lean="none: the proof is long and is left to a later pass"}
平面上的每个等距变换恰为下列类型之一：

1. 恒等变换；
2. 平移$\tau_{\mathbf{v}}$，其中$\mathbf{v} \ne 0$；
3. 旋转$\rho_{P, \theta}$，其中$\theta$不是$2\pi$的整数倍；
4. 反射$\sigma_\ell$；
5. 滑移反射。
:::

::: proof
由@thm:ipl-affine，把该等距变换写成$f(x) = Ax + b$。

设$f$是保向的。由@prop:ipl-o2得$A = R_\theta$。若$R_\theta = I$，则$f$是恒等变换或平移。否则$\det(I - R_\theta) = 2 - 2\cos\theta > 0$，所以方程$x = R_\theta x + b$恰有一个解$c$。于是$b = c - R_\theta c$，且$f(x) = c + R_\theta(x - c) = \rho_{c, \theta}(x)$。

设$f$是反向的。由@prop:ipl-o2得$A = S_\varphi$，它固定方向$\varphi$的单位向量$\mathbf{u}$，并把单位法向量$\mathbf{n}$变为其相反向量。记$b = s\mathbf{u} + t\mathbf{n}$。设$\ell$是由点$a\mathbf{u} + (t/2)\mathbf{n}$构成的直线，其中$a$属于$\mathbb{R}$。点$(t/2)\mathbf{n}$在$\ell$上，且$\mathbf{n}$是$\ell$的单位法向量。因此由@def:ipl-reflection
$$\sigma_\ell(x) = x - 2 (x \cdot \mathbf{n}) \mathbf{n} + t\mathbf{n} = Ax + t\mathbf{n},$$
因为$x \mapsto x - 2(x \cdot \mathbf{n})\mathbf{n}$是关于过$O$、方向为$\mathbf{u}$的直线的反射。于是$f = \tau_{s\mathbf{u}} \sigma_\ell$。当$s = 0$时，它是一次反射；当$s \ne 0$时，它是轴为$\ell$的滑移反射。

这五种类型的区别在于不动点以及$\det A$的符号。恒等变换固定每一点，平移没有不动点，旋转有一个不动点，反射固定一条直线上的点，滑移反射没有不动点。在没有不动点的两种类型中，平移是保向的，滑移反射是反向的。
:::

这个定理以米歇尔·夏尔的名字命名，他于1830年对空间中刚体的运动作了分类[@chasles1830]。下表列出每种类型所需的反射个数。由@cor:ipl-orientation，保向等距变换需要偶数个反射，反向等距变换需要奇数个反射。滑移反射没有不动点，所以不是单个反射，需要三个反射。

| 类型 | 不动点 | $\det A$ | 最少反射个数 |
| --- | --- | --- | --- |
| 恒等变换 | 所有点 | $1$ | $0$ |
| 平移 | 无 | $1$ | $2$ |
| 旋转 | 一点 | $1$ | $2$ |
| 反射 | 一条直线 | $-1$ | $1$ |
| 滑动反射 | 无 | $-1$ | $3$ |

::: check chk:ipl-classification
1. 直线$x = 1$和$x = 4$分别是$\ell$和$m$。求$\sigma_m \sigma_\ell$和$\sigma_\ell \sigma_m$。
2. 求$(x, y) \mapsto (-x + 2, y + 3)$是哪种变换，并求它的轴。
3. 四个反射的乘积能是滑移反射吗？能是旋转吗？
:::
