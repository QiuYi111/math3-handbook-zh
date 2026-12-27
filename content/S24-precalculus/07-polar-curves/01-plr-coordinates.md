---
title: 距离与方向
---

港湾的雷达屏显示，一艘船在 5 km 外，方向为东偏北$20^\circ$。屏幕没有给出船的笛卡尔坐标，而是给出距离和方向，因为转动的雷达波束测量的就是这两样。S19 在@prop:uci-point中求出了这种点的笛卡尔坐标，S23 用模和辐角描述了一个复数。本节把距离和方向变成它自己的坐标系。

## 极坐标

::: definition def:plr-coordinates (极坐标)
固定原点$O$，称为极点，以及正$x$轴，称为极轴。当$r = OP$且$\theta$是一个以弧度为单位的角度、其终边是射线$OP$时，点$P \neq O$的**极坐标**为$(r, \theta)$。对每一个$\theta$，极点$(0, \theta)$。
:::

角度从极轴开始，逆时针测量，如同S19所示；负角则顺时针转动。在纸上我们绘制极坐标网格，而不是方格网：以$O$为圆心画出对应$r$值的圆圈，从$O$发出对应$\theta$值的射线。@fig:plr-grid展示了一个例子，包含三个点。

::: figure fig:plr-grid {fig=s24-plr-grid width=0.45}
一个极坐标网格：以极点为中心、半径为1到5的圆$O$，以及每隔$\frac{\pi}{6}$的射线。点$A$的极坐标是$\left(4, \frac{2\pi}{3}\right)$，点$B = (-3, 4)$的$r = 5$和$\theta \approx 2.21$，以及$C = (0, -2)$的$r = 2$和$\theta = -\frac{\pi}{2}$。
:::

两种坐标通过正弦和余弦相互关联。

::: proposition prop:plr-convert (从极坐标到直角坐标，再返回)
若$P$的极坐标为$(r, \theta)$，则其直角坐标为
$$ x = r\cos\theta, \qquad y = r\sin\theta. $$
反之，若$P = (x, y) \neq O$，则$r = \sqrt{x^2 + y^2}$，且$\theta$是满足$\cos\theta = \frac{x}{r}$和$\sin\theta = \frac{y}{r}$的任意数。其中一个这样的数是复数$x + iy$的主辐角。
:::

::: proof
对于$P \neq O$，第一个命题是@prop:uci-point。对于$P = O$，我们有$r = 0$，且对每一个$\theta$，两边都等于0。对于逆命题，@prop:uci-point给出$r = \sqrt{x^2 + y^2}$以及关于$\theta$的两个条件。由@def:polar-argument可知，具有$\theta$且满足$\cos\theta = \frac{x}{r}$和$\sin\theta = \frac{y}{r}$的数恰好是$z = x + iy$的辐角，因为$|z| = r$。主辐角是其中之一。
:::

所以$P$的极坐标是$x + iy$的模和一个辐角。要找$\theta$，使用@prop:polar-arg-formula：先确定象限，再求反正切。

::: example ex:plr-convert (三次转换)
(a) $A$具有$r = 4$和$\theta = \frac{2\pi}{3}$，它的坐标为
$$ x = 4\cos\frac{2\pi}{3} = 4 \cdot \left(-\frac{1}{2}\right) = -2, \qquad y = 4\sin\frac{2\pi}{3} = 4 \cdot \frac{\sqrt{3}}{2} = 2\sqrt{3}. $$
(b) 点$B = (-3, 4)$有$r = \sqrt{9 + 16} = 5$。它位于第二象限，所以$\theta = \arctan\left(-\frac{4}{3}\right) + \pi \approx -0.927 + 3.142 = 2.214$，大约为$126.9^\circ$。

点$C = (0, -2)$位于负$y$轴上，因此$r = 2$且$\theta = -\frac{\pi}{2}$。角$\frac{3\pi}{2}$同样适用。
:::

::: pitfall pit:plr-arctan (反正切给出错误的半平面)
反正切只给出$-\frac{\pi}{2}$到$\frac{\pi}{2}$之间的角度，所以$\theta = \arctan\frac{y}{x}$仅对位于$y$轴右侧的点成立。对于$B = (-3, 4)$，它给出$\theta \approx -0.927$，而具有$r = 5$和$\theta = -0.927$的点是$(3, -4)$，它是$B$关于$O$的对称点。始终先画出点，并确定它的象限。
:::

## 距离

两点中点在$r$和$\theta$中没有简单的公式，但它们之间的距离有。

::: proposition prop:plr-distance (极坐标中的距离)
极坐标为$(r_1, \theta_1)$和$(r_2, \theta_2)$的点$P_1$和$P_2$相距$d$，其中
$$ d^2 = r_1^2 + r_2^2 - 2r_1r_2\cos(\theta_1 - \theta_2). $$
:::

::: proof
由@prop:plr-convert及距离公式，
$$ d^2 = (r_1\cos\theta_1 - r_2\cos\theta_2)^2 + (r_1\sin\theta_1 - r_2\sin\theta_2)^2. $$
展开乘法。平方项以相同方式得到$r_1^2(\cos^2\theta_1 + \sin^2\theta_1) = r_1^2$和$r_2^2$。其他项得到$-2r_1r_2(\cos\theta_1\cos\theta_2 + \sin\theta_1\sin\theta_2)$，括号由加法公式得到$\cos(\theta_1 - \theta_2)$。
:::

当$O$、$P_1$和$P_2$构成一个三角形时，这就是它的余弦定理。

::: example ex:plr-radar (两艘船在雷达上)
雷达显示一艘船位于$r = 5$公里，$\theta = \frac{\pi}{9}$（即$20^\circ$），另一艘船位于$r = 3$公里，$\theta = \frac{4\pi}{9}$。两方向间的夹角为$\frac{3\pi}{9} = \frac{\pi}{3}$，所以
$$ d^2 = 25 + 9 - 2 \cdot 5 \cdot 3 \cdot \cos\frac{\pi}{3} = 34 - 15 = 19, $$
船之间的距离是$\sqrt{19} \approx 4.36$公里。
:::

::: check chk:plr-coordinates
1. 求极坐标为$\left(2, \frac{\pi}{6}\right)$、$(3, \pi)$和$\left(\sqrt{2}, -\frac{3\pi}{4}\right)$的点的直角坐标。
2. 求点$(1, -1)$、$(-\sqrt{3}, 1)$和$(0, 5)$的极坐标，其中$-\pi < \theta \le \pi$。
3. 求极坐标为$\left(2, \frac{\pi}{6}\right)$和$\left(2, \frac{5\pi}{6}\right)$的两点之间的距离。
:::
