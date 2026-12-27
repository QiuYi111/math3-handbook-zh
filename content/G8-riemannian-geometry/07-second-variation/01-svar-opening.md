---
title: 过长的弧段
---

## 球面上的计算

设对$0 \le t \le L$中的$\gamma(t) = (\cos t, \sin t, 0)$是$S^2$赤道上的一段弧。按高度$u(t) = \varepsilon \sin\frac{\pi t}{L}$把它向北推，该高度在两端都是$0$。这就是曲线$c_\varepsilon = \cos u \, \gamma + \sin u \, e_3$。其导数有一部分$u'$沿经线方向，有一部分$\cos u$沿纬线方向。所以
$$ L(c_\varepsilon) = \int_0^L \sqrt{u'^2 + \cos^2 u} \, dt = L + \frac12 \int_0^L (u'^2 - u^2) \, dt + O(\varepsilon^4) . $$ {#eq:svar-pushed-length}
$\sin^2$和$\cos^2$在$[0, L]$上的平均值在这里是$\frac12$，所以
$$ L(c_\varepsilon) = L + \frac{\varepsilon^2 L}{4} \Big( \frac{\pi^2}{L^2} - 1 \Big) + O(\varepsilon^4) . $$ {#eq:svar-sphere-length}
对于$L > \pi$，$\varepsilon^2$的系数为负；当$\varepsilon \ne 0$很小时，曲线$c_\varepsilon$比这段弧短。对于$L = 4$，系数为$\frac{\pi^2}{16} - 1 = -0.383$。

在@eq:svar-pushed-length中有两种效应相互竞争。项$u'^2$是离开测地线的代价。在长弧上，推动是平缓的，代价很小。项$-u^2$是收益，因为纬线比赤道短。它来自球面的曲率$1$。

## 各维数中的同样计算

在流形上，推沿场$V(t) = \sin\frac{\pi t}{L} E(t)$进行，其中$E$是与$\gamma$正交的平行单位场。$u^2$中的因子$1$变为截面曲率$K(E, \gamma')$。若在长度为$L > \pi/\sqrt{k}$的测地线上该曲率至少为$k > 0$，则推会缩短曲线。在维数$n$中，有$n - 1$个正交方向$E$，它们的曲率之和为$\operatorname{Ric}(\gamma', \gamma')$。若该和至少为$(n - 1)k$，则推至少在一个方向上缩短曲线。

因此，在满足$\operatorname{Ric} \ge (n-1)k > 0$的完备流形中，任何最短测地线的长度都不超过$\pi/\sqrt{k}$。由@thm:hori-hopf-rinow，任意两点总可由一条最短测地线连接。所以直径至多为$\pi/\sqrt{k}$。这就是@sec:svar-bonnet-myers的定理。相关公式见@sec:svar-second。

二阶变分给出更多信息。测地线经过第一个共轭点后，在邻近曲线中不再最短（@sec:svar-jacobi）。缩短它的独立方式数等于内部的共轭点数（@sec:svar-index）。@sec:svar-cut问它在所有曲线中从哪里开始不再最短。@sec:svar-synge用闭测地线代替长测地线。

::: check chk:svar-opening
1. 分别对$L = 2$和$L = 2\pi$，计算$\varepsilon^2$在@eq:svar-sphere-length中的系数。
2. 对于长度为$L$的弧上的推$\varepsilon \sin\frac{2\pi t}{L}$，$L(c_\varepsilon) - L$在$O(\varepsilon^4)$的误差范围内等于多少？从$L$多大起，它会使弧缩短？
3. 在平面中，将线段$(t, 0)$、$0 \le t \le L$按$u(t) = \varepsilon \sin\frac{\pi t}{L}$推动。@eq:svar-sphere-length由什么来代替？
:::
