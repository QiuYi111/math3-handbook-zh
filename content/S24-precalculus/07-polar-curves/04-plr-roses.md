---
title: 玫瑰
---

方程$r = \cos 2\theta$画出四片花瓣，方程$r = \cos 3\theta$只画出三片花瓣。本节借助对称性和负半径来解释花瓣的数量，并通过把一片花瓣切成细窄的扇形来求它的面积。

## 对称性检验

如果事先知道一种对称性，极坐标曲线的表格长度可以缩短为原来的一半。

::: proposition prop:plr-symmetry (对称性检验)
设$C$为曲线$r = f(\theta)$，其中$f$对所有实数$\theta$均有定义。

1. 若$f(-\theta) = f(\theta)$对所有$\theta$成立，则$C$关于$x$轴对称。
2. 若$f(\pi - \theta) = f(\theta)$对所有$\theta$成立，则$C$关于$y$轴对称。
3. 若$f(\theta + \pi) = f(\theta)$对所有$\theta$成立，则$C$关于极点对称：绕极点$O$旋转半圈后，曲线与自身重合。
:::

::: proof
名为$(r, \theta)$的点是$(r\cos\theta, r\sin\theta)$。它关于$x$轴的对称点是
$$ (r\cos\theta, -r\sin\theta) = \big(r\cos(-\theta), r\sin(-\theta)\big), $$
名为$(r, -\theta)$的点。若$f(-\theta) = f(\theta)$，则名为$\big(f(\theta), \theta\big)$的点的对称点是$\big(f(-\theta), -\theta\big)$，因此它位于$C$上。同样地，它关于$y$轴的对称点是$(-r\cos\theta, r\sin\theta)$，名为$(r, \pi - \theta)$；将它旋转半圈得到$(-r\cos\theta, -r\sin\theta)$，名为$(r, \theta + \pi)$。
:::

心形线通过第一个检验，圆$r = 2\sin\theta$通过第二个检验。

::: pitfall pit:plr-tests (检验失败不能说明什么)
这些检验是充分条件，而不是必要条件，因为同一个点可以有别的名称。对于$r = \sin 2\theta$，第一个检验不成立：$f(-\theta) = -f(\theta)$。但该曲线关于$x$轴对称。点$(r, \theta)$的对称点也可以写成$(-r, \pi - \theta)$，并且$f(\pi - \theta) = \sin(2\pi - 2\theta) = -\sin 2\theta = -f(\theta)$。因此，$\big(f(\theta), \theta\big)$的对称点可以写成$\big(f(\pi - \theta), \pi - \theta\big)$，它是曲线上的一点。
:::

## 玫瑰线

::: definition def:plr-rose (玫瑰线)
设$k \ge 2$为正整数。极坐标曲线$r = \cos k\theta$称为**玫瑰线**，也称参数为$k$的玫瑰线。
:::

玫瑰线$r = \sin k\theta$是旋转后的同一条曲线：$\sin k\theta = \cos\left(k\theta - \frac{\pi}{2}\right) = \cos k\left(\theta - \frac{\pi}{2k}\right)$，所以由@prop:plr-turn可知，它就是玫瑰线$r = \cos k\theta$旋转$\frac{\pi}{2k}$得到的。而$r = a\cos k\theta$是同一条玫瑰线放大$|a|$倍得到的。

@fig:plr-roses画出了四条玫瑰线。在$\cos k\theta$的两个相邻零点之间，点从极点出发，到距离为1处，再回到极点。它画出的弧线就是一片花瓣。$\cos k\theta$的零点是角度$\frac{\pi}{2k} + \frac{j\pi}{k}$，相邻两点相距$\frac{\pi}{k}$，因此一整圈$0 \le \theta < 2\pi$被分成$2k$个区间，每个区间画出一片花瓣。但图中偶数$k$时只画出$2k$片花瓣。

::: figure fig:plr-roses {fig=s24-plr-roses width=0.95}
玫瑰线$r = \cos k\theta$，对应$k = 2, 3, 4, 5$。当$k$为偶数时有$2k$片花瓣，当$k$为奇数时只有$k$片花瓣。当$r < 0$时画出的弧线颜色较深。当$k$为偶数时，这些弧线填满其余弧线之间的空隙。当$k$为奇数时，只画出$0 \le \theta \le \pi$，因为再转半圈会走回原来的玫瑰线。
:::

::: theorem thm:plr-petals (花瓣的数量)
玫瑰线$r = \cos k\theta$在$k$为偶数时有$2k$片花瓣，在$k$为奇数时有$k$片花瓣。当$k$为奇数时，$\theta$从0变到$\pi$就画完整条玫瑰线，而且只画一次。
:::

::: proof
对$j = 0, 1, \dots, 2k - 1$，设$I_j$是角度$\theta$的区间$\frac{(2j - 1)\pi}{2k} < \theta < \frac{(2j + 1)\pi}{2k}$，宽度为$\frac{\pi}{k}$，中心为$\frac{j\pi}{k}$。在$I_j$上，角度$k\theta$介于$j\pi - \frac{\pi}{2}$和$j\pi + \frac{\pi}{2}$之间，所以$\cos k\theta$在这区间内不为0，且符号与$\cos j\pi = (-1)^j$相同。设$P_j$是在$I_j$内对$\theta$画出的花瓣。它位于极点为顶点、顶角为$\frac{\pi}{k}$的扇形内，而它的尖端到极点距离为1，位于该扇形的中心方向。

如果$j$是偶数，则$I_j$上$r > 0$，所以$P_j$位于方向$I_j$的扇形内，尖端指向$\frac{j\pi}{k}$。如果$j$是奇数，则$I_j$上$r < 0$，所以$P_j$位于相反的扇形内，尖端指向$\frac{j\pi}{k} + \pi = \frac{(j + k)\pi}{k}$。

设$k$为偶数。则当$j$为奇数时，$j + k$为奇数。偶数$j$的花瓣尖端指向方向$\frac{m\pi}{k}$中$m$为偶数的方向，奇数$j$的花瓣尖端指向方向$\frac{m\pi}{k}$中$m$为奇数的方向。所以$2k$个尖端指向$2k$个不同的方向$\frac{m\pi}{k}$（$0 \le m < 2k$）。这些扇形的宽度为$\frac{\pi}{k}$，中心相距$\frac{\pi}{k}$，所以互不重叠，$2k$片花瓣各不相同。

设$k$为奇数。则$\cos(k\theta + k\pi) = -\cos k\theta$，所以名为$\big(r(\theta + \pi), \theta + \pi\big)$的点也名为$\big(-r(\theta), \theta + \pi\big)$，后者由@prop:plr-names就是名为$\big(r(\theta), \theta\big)$的点。对$\pi \le \theta < 2\pi$，点会再次沿$0 \le \theta < \pi$所画的曲线走一遍。在$[0, \pi)$上，我们依次遇到花瓣$P_0, P_1, \dots, P_{k-1}$，直到区间端点；而$[0, \pi)$的最后一段属于$P_k$，它重走了$P_0$。对$j < k$，尖端指向方向$\frac{m\pi}{k}$，其中$j$为偶数时是$m = j$，$j$为奇数时是$m = j + k$；这些$m$是0到$2k$之间$k$个不同的偶数。所以$k$个尖端指向$k$个不同的方向，相邻方向相距$\frac{2\pi}{k}$，共有$k$片不同的花瓣。
:::

::: example ex:plr-rose3 (描画三瓣玫瑰线)
对$r = \cos 3\theta$，下表
$$ \begin{array}{c|ccccccc} \theta & 0 & \frac{\pi}{6} & \frac{\pi}{3} & \frac{\pi}{2} & \frac{2\pi}{3} & \frac{5\pi}{6} & \pi \\ \hline r & 1 & 0 & -1 & 0 & 1 & 0 & -1 \end{array} $$
给出了顺序。到$\frac{\pi}{6}$为止，点画出在方向0处的花瓣的上半部分。到$\frac{\pi}{2}$为止，此时$r \le 0$，它画出在方向$\frac{\pi}{3} + \pi = \frac{4\pi}{3}$处的花瓣。到$\frac{5\pi}{6}$为止，它画出在方向$\frac{2\pi}{3}$处的花瓣；最后一段此时$r < 0$，画出在方向0处的花瓣的下半部分。
:::

## 一朵花瓣的面积

半径为$r$、圆心角为$\Delta\theta$的扇形面积为$\frac{1}{2}r^2\Delta\theta$，依据@prop:rad-arc-sector。把角度区间$0 \le \theta < 2\pi$分成$N$个等长的小段，步长$\Delta\theta = \frac{2\pi}{N}$，分点为角度$\theta_i = \frac{2\pi i}{N}$。在每一小段上，用半径为$|f(\theta_i)|$的细窄扇形代替曲线$r = f(\theta)$，如@fig:plr-sectors所示。这些扇形的面积之和，
$$ S_N = \sum_{i = 0}^{N - 1} \frac{1}{2}f(\theta_i)^2\,\Delta\theta, $$
会随着$N$增大而接近曲线扫过的面积。N1 将这一点精确化，并把极限写成积分$\int \frac{1}{2}r^2\,d\theta$。对于玫瑰线，这些和甚至与$N$无关。

::: figure fig:plr-sectors {fig=s24-plr-sectors width=0.45}
$r = \cos 2\theta$在$-\frac{\pi}{4} \le \theta \le \frac{\pi}{4}$上的一片花瓣，用12个圆心角为$\frac{\pi}{24}$的细窄扇形覆盖。每个扇形的面积为$\frac{1}{2}r^2\Delta\theta$，其中$r$是曲线在该扇形第一条边处的半径。
:::

::: proposition prop:plr-rose-area (玫瑰线的扇形和)
设$k \ge 1$和$N > 2k$为整数。对$f(\theta) = \cos k\theta$，扇形和为$S_N = \frac{\pi}{2}$。
:::

::: proof
根据倍角公式，$\cos^2 k\theta_i = \frac{1}{2}(1 + \cos 2k\theta_i)$。所以
$$ S_N = \frac{1}{2} \cdot \frac{2\pi}{N} \sum_{i = 0}^{N - 1} \frac{1 + \cos 2k\theta_i}{2} = \frac{\pi}{2N}\left(N + \sum_{i = 0}^{N - 1} \cos\left(i \cdot \frac{4\pi k}{N}\right)\right). $$
最后一个和是@thm:moivre-cos-sum中角度$\varphi = \frac{4\pi k}{N}$对应的和。由于$0 < 2k < N$，数$\frac{\varphi}{2\pi} = \frac{2k}{N}$不是整数，所以该定理适用，其因子$\sin\frac{N\varphi}{2} = \sin 2\pi k$等于0。因此该和为0，从而$S_N = \frac{\pi}{2N} \cdot N = \frac{\pi}{2}$。
:::

由于所有扇形面积之和等于 $\frac{\pi}{2}$，它们的极限也是如此。对于偶数 $k$，一整圈恰好把 $2k$ 片花瓣各描画一次，因此这些花瓣的总面积为 $\frac{\pi}{2}$：即玫瑰线所在半径为 1 的圆盘的一半。对于奇数 $k$，一整圈把 $k$ 片花瓣各描画两次，因此它们的总面积为 $\frac{\pi}{4}$。在这两种情况下，单片花瓣的面积为 $\frac{\pi}{4k}$。

::: check chk:plr-roses
1. $r = \cos 6\theta$、$r = \sin 7\theta$和$r = 3\cos 2\theta$各有几片花瓣？
2. @prop:plr-symmetry的三条检验中，$r = 1 + \sin\theta$满足哪几条？
3. 求$r = \cos 3\theta$的一片花瓣的面积，以及$r = 2\cos 2\theta$的一片花瓣的面积。
4. $r = \cos 3\theta$要旋转多大角度才能得到$r = \sin 3\theta$？
:::
