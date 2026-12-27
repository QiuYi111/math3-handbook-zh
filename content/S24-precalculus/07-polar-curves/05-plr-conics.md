---
title: 以极点为焦点的圆锥曲线
---

在第5章中，圆锥曲线是满足$PF = e \cdot d(P, \ell)$的点$P$的集合，其中$F$是焦点，$\ell$是准线，$e > 0$是离心率（@def:fdx-conic）。若把极点放在$F$，距离$PF$就是极坐标。@sec:fdx-eccentricity求出了方程$r = \frac{ep}{1 - e\cos\theta}$。现在$r$可以为负，我们就能确切地说出它给出哪些点。

## 三个曲线，一个方程

::: theorem thm:plr-conic (圆锥曲线的极坐标方程)
设焦点为极点$O$，准线为直线$x = -p$，其中$p > 0$，并设$e > 0$。以该点为焦点、以该直线为准线、离心率为 e 的圆锥曲线是极坐标曲线
$$ r = \frac{ep}{1 - e\cos\theta}, $$
其中角度$\theta$满足$e\cos\theta \neq 1$。若$e \le 1$，则半径$r$对这些角度都为正。若$e > 1$，则满足$r > 0$的点构成双曲线靠近焦点的一支，满足$r < 0$的点构成另一支。
:::

::: proof
设$P = (x, y)$，设$(s, \varphi)$是$P$的任意一个名称。则$PF = |s|$，$x = s\cos\varphi$，且从$P$到准线的距离是$|x + p|$。该名称满足方程，当且仅当$s(1 - e\cos\varphi) = ep$，即
$$ s = e(s\cos\varphi + p) = e(x + p). $$
若此式成立，则$PF = |s| = e|x + p|$，因此$P$在二次曲线上。反之，设$P$在二次曲线上，则$|s| = e|x + p|$。焦点不在二次曲线上，因此$s \neq 0$，进而$x + p \neq 0$。$P$的两个名称$(s, \varphi)$和$(-s, \varphi + \pi)$给出相同的$x$，其中一个的半径符号与$x + p$相同。该名称满足$s = e(x + p)$，因此满足方程。

该证明还表明，$r$的符号与$x + p$的符号相同。因此，满足$r > 0$的点位于准线的$x > -p$一侧，即焦点所在的一侧；满足$r < 0$的点位于另一侧。设$e \le 1$，并设二次曲线上一点满足$x + p < 0$。则$x < -p < 0$，且
$$ PF = e|x + p| \le |x + p| = -x - p < -x \le PF, $$
这是不可能的。因此，当$e \le 1$时，每个点都满足$r > 0$。当$e > 1$时，两种符号都会出现，分别在$\theta = \pi$和$\theta = 0$处。由@thm:fdx-eccentricity可知，该二次曲线是双曲线，其两支位于准线的两侧。
:::

@fig:plr-conic-derive展示了证明中对椭圆上一点所用的两个距离。

::: figure fig:plr-conic-derive {fig=s24-plr-conic-derive width=0.6}
椭圆$r = \frac{3/2}{1 - \frac{1}{2}\cos\theta}$，焦点$F$在极点，准线为$x = -3$。当$P$位于$\theta = \frac{\pi}{3}$时，$PF = r = 2$。它到准线的距离为$r\cos\theta + p = 1 + 3 = 4$，是前者的两倍。
:::

::: example ex:plr-half (第五章的椭圆)
在@ex:fdx-half中，焦点是$(0, 0)$，准线是$x = -3$，且$e = \frac{1}{2}$。因此$ep = \frac{3}{2}$，椭圆是
$$ r = \frac{3/2}{1 - \frac{1}{2}\cos\theta} = \frac{3}{2 - \cos\theta}. $$
在$\theta = 0$处，$r = 3$；在$\theta = \pi$处，$r = 1$。顶点为$(3, 0)$和$(-1, 0)$，因此$2a = 4$，与前面所得一致。在$\theta = \frac{\pi}{2}$处，$r = \frac{3}{2}$。过焦点且垂直于轴的弦长为$2ep = 3$。
:::

该方程包含三种圆锥曲线。@fig:plr-conics以同一条准线画出它们。分母$1 - e\cos\theta$至少为$1 - e$。当$e < 1$时，分母永远不为0，因此$r$始终介于$\frac{ep}{1 + e}$与$\frac{ep}{1 - e}$之间，曲线是闭合的。当$e = 1$时，分母只在$\theta = 0$处为0，抛物线向右延伸。当$e > 1$时，分母在两个满足$\cos\theta = \frac{1}{e}$的角度处为0。在这两个角度附近，$|r|$无限增大，而@exr:plr-asymptotes说明这两个角度给出了渐近线的方向。

::: figure fig:plr-conics {fig=s24-plr-conics width=0.95}
圆锥曲线$r = \frac{ep}{1 - e\cos\theta}$，焦点$F$在极点，准线为$x = -1$。（a）椭圆$e = \frac{1}{2}$和抛物线$e = 1$。（b）双曲线$e = 2$。围绕$F$的一支来自$r > 0$，较深的一支来自$r < 0$，因为$-\frac{\pi}{3} < \theta < \frac{\pi}{3}$。虚线是渐近线。
:::

::: pitfall pit:plr-directrix-side (准线在哪里？)
许多书把准线放在右边，即$x = p$，此时方程为$r = \frac{ep}{1 + e\cos\theta}$。准线$y = \pm p$时，用$\sin\theta$代替$\cos\theta$。使用公式前，先在某个角度验证它。在我们的形式中，$\theta = \pi$给出焦点与准线之间的顶点。
:::

## 轨道

根据开普勒第一定律，行星沿椭圆轨道运动，太阳位于椭圆的一个焦点上。把太阳放在极点，用半长轴$a$和离心率$e$写出轨道。

::: proposition prop:plr-orbit (极坐标下的轨道方程)
半长轴为$a$、离心率为$e < 1$、一个焦点在极点、准线在左侧的椭圆是
$$ r = \frac{a(1 - e^2)}{1 - e\cos\theta}. $$
到焦点的距离在$\theta = \pi$处最小，为$a(1 - e)$；在$\theta = 0$处最大，为$a(1 + e)$。
:::

::: proof
由@thm:plr-conic可知椭圆是$r = \frac{ep}{1 - e\cos\theta}$，当$r$最小时，$\cos\theta$也最小，出现在$\theta = \pi$，最大时出现在$\theta = 0$。这两个点是位于轴上的顶点，分别在焦点两侧，因此轴的长度为
$$ 2a = \frac{ep}{1 + e} + \frac{ep}{1 - e} = \frac{2ep}{1 - e^2}. $$
因此 $ep = a(1 - e^2)$，两个距离分别为 $\frac{a(1 - e^2)}{1 + e} = a(1 - e)$ 和 $\frac{a(1 - e^2)}{1 - e} = a(1 + e)$。
:::

::: example ex:plr-halley (哈雷彗星何时接近太阳？)
哈雷彗星的半长轴为$a = 17.8$天文单位，离心率为$e = 0.967$，因此$a(1 - e^2) \approx 17.8 \times 0.0649 \approx 1.155$，其轨道是
$$ r = \frac{1.155}{1 - 0.967\cos\theta}. $$
当彗星比距太阳1天文单位的地球更近时，即$r < 1$，也就是$1 - 0.967\cos\theta > 1.155$，或$\cos\theta < -0.160$。这适用于$99.2^\circ < \theta < 260.8^\circ$。因此，彗星绕太阳转过约$162^\circ$时，位于地球轨道以内，几乎是其轨道的一半。然而，在它75年的周期中，它在那里停留不到三个月。
:::

最后一点来自开普勒第二定律：太阳到行星的线段在相等时间内扫过相等的面积。在很短的时间内，行星转过一个小角$\Delta\theta$，该线段扫过一个面积约为$\frac{1}{2}r^2\Delta\theta$的窄扇形。若扫过的面积相等，则当$r$较大时，所转过的角就较小。因此，行星离太阳最近时绕太阳转得最快，如@fig:plr-kepler所示。地球的$e = 0.0167$，其公转速度在一月初比七月初快，倍数为$\left(\frac{1 + e}{1 - e}\right)^2 \approx 1.07$。

::: figure fig:plr-kepler {fig=s24-plr-kepler width=0.45}
适用于$e = \frac{1}{2}$的轨道上的开普勒第二定律，太阳$S$在极点。两个阴影扇形的面积相等，因此行星穿过它们所用时间相同。靠近太阳时，扇形短而宽；远离太阳时，扇形长而窄。
:::

::: check chk:plr-conics
1. 将$r = \frac{6}{2 - \cos\theta}$写成@thm:plr-conic的形式。求$e$和$p$，并给出该圆锥曲线的名称。
2. 求双曲线$r = \frac{4}{1 - 3\cos\theta}$在直角坐标系中的顶点。其中哪个顶点的$r$为负？
3. 火星的半长轴为$a = 227.9$百万千米，离心率为$e = 0.093$。把它的轨道写成@prop:plr-orbit的形式。
:::
